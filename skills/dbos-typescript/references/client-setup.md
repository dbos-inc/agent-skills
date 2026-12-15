---
title: Initialize DBOSClient for External Access
impact: MEDIUM
impactDescription: Enables external applications to interact with DBOS workflows
tags: client, external, setup, initialization, schedule, debounce, version, conductorKey, cross-application, child workflow
---

## Initialize DBOSClient for External Access

Use `DBOSClient` to interact with a DBOS application from external code like API servers, CLI tools, or separate services, or from another DBOS application, including from its workflows. `DBOSClient` connects directly to the DBOS system database, or through Conductor (see below).

**Incorrect (using DBOS directly from an external app):**

```typescript
// DBOS requires full setup with launch() - too heavy for external clients
DBOS.setConfig({ name: "my-app" });
await DBOS.launch();
```

**Correct (using DBOSClient):**

```typescript
import { DBOSClient } from "@dbos-inc/dbos-sdk";

const client = await DBOSClient.create({
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL!,
  applicationName: "my-app", // Set if multiple applications share the system database
});

try {
  // Send a message to a workflow
  await client.send(workflowID, "notification", "topic");

  // Get an event from a workflow.
  // getEvent, getResult, and waitFirst accept an optional pollingIntervalMs
  // to set the interval between system-database polls while waiting.
  const event = await client.getEvent<string>(workflowID, "status");

  // Read a stream from a workflow
  for await (const value of client.readStream(workflowID, "results")) {
    console.log(value);
  }

  // Retrieve a workflow handle
  const handle = client.retrieveWorkflow<string>(workflowID);
  const result = await handle.getResult();

  // List workflows
  const workflows = await client.listWorkflows({ status: "ERROR" });

  // Workflow management
  await client.cancelWorkflow(workflowID);
  const resumed = await client.resumeWorkflow<string>(workflowID); // returns a handle
  await client.forkWorkflow(workflowID, stepID, { applicationVersion: "2.0.0" });

  // Update queued workflows in place
  await client.setWorkflowPriority(workflowID, 1);
  await client.setWorkflowDelay(workflowID, { delaySeconds: 10 });

  // Manage database-backed queues
  await client.registerQueue("email", { globalConcurrency: 10 });
  const q = await client.retrieveQueue("email");
  await client.deleteQueue("email");

  // Wait for a workflow's result by ID, with an optional timeout (null if it times out) (5.8+)
  const value = await client.getResult<string>(workflowID, { timeoutSeconds: 60 });

  // Wait for first of multiple workflows, or for all of them
  const first = await client.waitFirst(handles);
  const all = await client.waitAll(handles);

  // Replace (or with merge: true, merge into) a workflow's custom attributes (5.8+)
  await client.updateWorkflowAttributes(workflowID, { phase: "review" }, { merge: true });
} finally {
  await client.destroy();
}
```

Constructor options:
- `systemDatabaseUrl`: Connection string to the Postgres system database (required unless `conductorKey` is set)
- `systemDatabasePool`: Optional custom `node-postgres` connection pool
- `systemDatabasePoolSize`: Maximum size for the system database connection pool. Defaults to 10. Ignored if you pass a custom `systemDatabasePool`.
- `systemDatabasePollingConcurrency`: Maximum number of concurrent database-backed polling reads from wait operations. Defaults to half the pool size (minimum 1).
- `serializer`: Optional custom serializer (must match the DBOS application's serializer)
- `systemDatabaseSchemaName`: Optional Postgres schema name (default: `"dbos"`)
- `applicationName`: The application on whose behalf the client acts. Enqueued workflows, registered queues, and created schedules are owned by it, and listing operations default to its rows. Always set it if multiple applications share a system database (see `advanced-shared-database.md`)
- `observabilityQueryTimeoutMs`: Statement timeout for listing queries (default 30000); exceeding it throws `DBOSQueryTimeoutError`
- `systemDatabaseIdleTransactionTimeoutMs`: Postgres `idle_in_transaction_session_timeout` set on the client's system database connections (default 60000)
- `logger`: A custom logger implementing the `DLogger` interface, to which the client directs all its logging, replacing the built-in console logger.
- `sharding`, `externalStores`, `workflowArchive`: match the application's sharding, external stores (see `enterprise-external-storage.md`), and workflow archive (see `enterprise-archiving.md`); Enterprise Extensions
- `conductorKey`, `conductorURL`, `lazy`: connect through Conductor instead of the system database (see below)

`create` doesn't check the system database connection; call `await client.checkConnection()` (5.8+) at startup to verify it.

### Using a Client from Workflow Code

A DBOS application can use a `DBOSClient` to call another DBOS application from its own workflows. Since 5.8, called from workflow code, each client method runs as a checkpointed step named `DBOSClient.<method>`, so a recovered workflow gets the recorded result instead of calling again:

- A workflow the client enqueues is recorded as a **child** of the calling workflow; without an explicit ID it gets `<application>:<parent workflow ID>-<step ID>`, so apps using the same workflow IDs don't collide
- `send` without an idempotency key gets one derived from the calling workflow and step, so the message is delivered exactly once
- `readStream` checkpoints each value read
- `retrieveWorkflow` is not a step (it only builds a handle), but the handle's `getStatus` and `getResult` are
- `checkConnection`, `loadExternalObject`, `enqueueInTransaction`, `enqueuePortableInTransaction`, `sendInTransaction`, `triggerSchedule`, and `backfillSchedule` may be called from a step or outside a workflow, but not from workflow code

```typescript
const orders = await DBOSClient.create({
  systemDatabaseUrl: process.env.ORDERS_SYSTEM_DATABASE_URL!,
  applicationName: "order-service",
});

async function checkoutFn(cartID: string) {
  // Checkpointed: recovery doesn't enqueue a second order
  const handle = await orders.enqueue({ queueName: "orders", workflowName: "processOrder" }, cartID);
  return handle.getResult();
}
const checkout = DBOS.registerWorkflow(checkoutFn);
```

### Connecting Through Conductor

With the Enterprise Extensions (`npm install @dbos-inc/dbos-enterprise`, 5.8+), a client can reach the application through DBOS Conductor instead of its system database: useful when the client runs outside your network or shouldn't hold database credentials.

```typescript
const client = await DBOSClient.create({
  conductorKey: process.env.DBOS_CONDUCTOR_KEY!,
  applicationName: "my-app",                     // required
  // conductorURL: process.env.DBOS_CONDUCTOR_URL, // self-hosted Conductor only
});
const handle = await client.enqueue({ queueName: "example_queue", workflowName: "processTask" }, task);
console.log(await handle.getResult());
```

- The application must be connected to Conductor with at least one executor running a DBOS version that supports Conductor clients, and the API key needs `application.read` and `application.write` permissions on it
- Only `applicationName`, `conductorURL`, `lazy` (connect on first use instead of in `create`), `serializer`, and `logger` can be combined with `conductorKey`
- Supported: `enqueue`, `enqueuePortable`, `retrieveWorkflow`, `waitFirst`, `waitAll` and their handles' `getStatus` / `getResult`; `getResult` (no timeout or deadline), `send`, `getEvent`; `getWorkflow`, `listWorkflows`, `listQueuedWorkflows`, `listWorkflowSteps`; `cancelWorkflow`, `resumeWorkflow`, `deleteWorkflow` (and plurals), `forkWorkflow`, `rewindWorkflow`, `setWorkflowDelay`, `updateWorkflowAttributes`; `checkConnection`, `destroy`. Other methods (such as streams, schedules, queues, and version management) are not supported through Conductor
- If the application runs in Conductor metadata-only mode, the client can't read inputs, outputs, errors, or events, so getting a result fails
- A refused or unrelayable request (for example, no executor connected) throws `ConductorRequestError` (exported by `@dbos-inc/dbos-enterprise`, a `DBOSError`) with `code` and `retriable` properties. The client never retries itself

### Other Client Methods

- `client.storeExternalObject(value, { ownerWorkflowID, ... })` / `client.loadExternalObject(ref)`: external storage; the owner doesn't need to exist yet (see `enterprise-external-storage.md`)
- `client.importArchivedWorkflow(workflowID, completedAt)`: requires `workflowArchive` (see `enterprise-archiving.md`)
- `client.resumeWorkflow(id, { queueName, queuePartitionKey })`: move the resumed workflow to another queue or partition

**DBOS 5.0 compatibility:** Upgrade clients together with your DBOS processes. A 5.0 client requires the 5.0 system database schema, so launch a DBOS 5.0 process (or run `npx dbos schema`) before using it, and a 4.x client cannot read inputs or results of workflows created by 5.0.

## Schedule Management

Manage workflow schedules from outside the DBOS application. Uses workflow names as strings instead of function references:

```typescript
await client.createSchedule({
  scheduleName: "my-task",
  workflowName: "myPeriodicTask",
  schedule: "*/5 * * * *",
  context: "my context",
});

const schedules = await client.listSchedules({ status: "ACTIVE" });
const schedule = await client.getSchedule("my-task");
await client.pauseSchedule("my-task");
await client.resumeSchedule("my-task");
const start = new Date(Date.now() - 60 * 60 * 1000);
const handles = await client.backfillSchedule("my-task", start, new Date());
const handle = await client.triggerSchedule("my-task");
await client.deleteSchedule("my-task");

// Atomic batch create/update
await client.applySchedules([
  { scheduleName: "my-task", workflowName: "myPeriodicTask", schedule: "*/5 * * * *" },
]);
```

For a durable object method, pass `objectName` and `objectID` (not `workflowClassName`); on a partitioned queue, pass `queuePartitionKey` (in `options` for `createSchedule`).

## Debouncing

```typescript
import { DBOSClient, DebouncerClient } from "@dbos-inc/dbos-sdk";

const debouncer = new DebouncerClient(client, {
  workflowName: "processInput",
  debounceTimeoutMs: 120000,
});

async function onUserInput(userId: string, userInput: string) {
  await debouncer.debounce(userId, 60000, userInput);  // Wait 60s idle
}
```

To debounce a configured-instance or durable object method, set `workflowClassName` and `workflowConfigName`, or `objectName` and `objectID`.

## Version Management

```typescript
const versions = await client.listApplicationVersions();
const latest = await client.getLatestApplicationVersion();
await client.setLatestApplicationVersion("1.0.0");  // Rollback
```

Reference: [DBOS Client](https://docs.dbos.dev/typescript/reference/client)
