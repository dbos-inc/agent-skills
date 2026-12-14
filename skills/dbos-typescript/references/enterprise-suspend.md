---
title: Suspend Workflows During Long Waits
impact: MEDIUM
impactDescription: Long sleeps and waits use no memory or queue capacity until they wake
tags: enterprise, suspend, suspendMode, sleep, recv, getResult, waitFirst, DBOSWorkflowSuspendedError
---

## Suspend Workflows During Long Waits

A waiting workflow normally stays in memory, possibly holding queue capacity until the wait ends. With suspension, a DBOS Enterprise Extensions feature, the workflow's execution exits and its status becomes `SUSPENDED`. When the wait ends, DBOS returns it to the queue it was running on, and it resumes from its last completed step, as after a crash. Use it when an application has many workflows with long waits.

Enable it with `suspendMode` (requires `@dbos-inc/dbos-enterprise` and an entitled key, see `enterprise-overview.md`), then pass `{ suspend: true }` to a wait:

```typescript
DBOS.setConfig({
  name: "my-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  suspendMode: true,
});
await DBOS.launch({ conductorKey: process.env.DBOS_CONDUCTOR_KEY });
```

**Incorrect (a 30-day wait held in memory the whole time):**

```typescript
async function sendReminderFunction(user: string) {
  await DBOS.sleep(30 * 24 * 60 * 60 * 1000);
  await DBOS.runStep(() => sendEmail(user), { name: "sendEmail" });
}
```

**Correct (suspended while sleeping):**

```typescript
async function sendReminderFunction(user: string) {
  // Sleep suspended for 30 days, then send the reminder
  await DBOS.sleep(30 * 24 * 60 * 60 * 1000, { suspend: true });
  await DBOS.runStep(() => sendEmail(user), { name: "sendEmail" });
}
const sendReminder = DBOS.registerWorkflow(sendReminderFunction);
```

Three kinds of wait can suspend, each with `{ suspend: true }`:

- **Sleeping**: `DBOS.sleep(ms, { suspend: true })`. A sleep of at most one second doesn't suspend.
- **Waiting for a message**: `DBOS.recv(topic, { timeoutSeconds, suspend: true })`, until a message arrives or the timeout passes (then it returns `null`).
- **Waiting for another workflow**: `handle.getResult({ suspend: true })`, `DBOS.getResult(workflowID, { suspend: true })`, or `DBOS.waitFirst(handles, { suspend: true })`, until the awaited workflow completes (succeeds, fails, or is cancelled); for `waitFirst`, the first of them; for `DBOS.getResult` with a timeout, also when it passes. If it has already completed, the call returns at once.

```typescript
async function processOrderFunction(order: Order) {
  // Suspend for up to a day waiting for payment confirmation
  const payment = await DBOS.recv<Payment>("payment", { timeoutSeconds: 24 * 60 * 60, suspend: true });
  if (payment === null) {
    await DBOS.runStep(() => cancelOrder(order), { name: "cancelOrder" });
  } else {
    await DBOS.runStep(() => shipOrder(order), { name: "shipOrder" });
  }
}

async function publishReportFunction(region: string) {
  const handle = await DBOS.startWorkflow(buildReport, { queueName: "reports" })(region);
  // Suspend until buildReport completes
  const report = await handle.getResult({ suspend: true });
  await DBOS.runStep(() => publish(report), { name: "publish" });
}
```

### Don't Swallow the Suspension

Suspending throws `DBOSWorkflowSuspendedError` to exit the execution. A `catch` around a suspending call must rethrow it, or the `catch` block runs even though nothing failed.

**Incorrect:**

```typescript
try {
  const message = await DBOS.recv("topic", { timeoutSeconds: 3600, suspend: true });
} catch (e) {
  DBOS.logger.error(e); // runs on every suspension
}
```

**Correct:**

```typescript
try {
  const message = await DBOS.recv("topic", { timeoutSeconds: 3600, suspend: true });
} catch (e) {
  if (e instanceof DBOSWorkflowSuspendedError) throw e;
  // Handle other errors
}
```

### Behavior

- **Queue limits apply upon wake.** A suspended workflow doesn't count against its queue's concurrency limits, but when it wakes it waits for capacity like any other enqueued workflow.
- **Workflow timeouts and cancellation still apply** while a workflow is suspended.
- **Every process reading the system database must know the `SUSPENDED` status** before suspend mode is turned on: DBOS TypeScript 5.5, Python 3.5.0, or Java 1.4 or later.
- Code before a suspending call re-runs on wake, as in recovery, so it must be deterministic and its side effects must be in steps (see `workflow-determinism.md`).

Reference: [Suspending Workflows](https://docs.dbos.dev/typescript/tutorials/workflow-tutorial#suspending-workflows)
