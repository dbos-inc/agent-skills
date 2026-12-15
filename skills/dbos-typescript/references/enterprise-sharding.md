---
title: Shard the System Database for Horizontal Scale
impact: MEDIUM
impactDescription: Scales DBOS past a single Postgres server, linearly to over 1M workflows or steps per second
tags: enterprise, sharding, shardKey, withShardKey, citus, pgdog, scale, throughput
---

## Shard the System Database for Horizontal Scale

A single Postgres system database runs about 1,000 workflows or steps per second per vCPU (about 20K/s on 16 vCPUs). Sharding, a DBOS Enterprise Extensions feature that requires the **DBOS Enterprise plan**, spreads the system database across Postgres servers behind a Postgres-compatible sharding layer such as Citus or PgDog. Every workflow lives under a **shard key** you assign, and all its data lives on the shard that owns that key. Only suggest sharding when throughput needs exceed one Postgres server.

Set `sharding` and point `systemDatabaseUrl` at the sharding router (a Citus coordinator or PgDog router):

```typescript
DBOS.setConfig({
  name: "dbos-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  sharding: true,
});
await DBOS.launch({ conductorKey: process.env.DBOS_CONDUCTOR_KEY });
```

DBOS creates the sharded schema at launch; in production create it ahead of time with `npx dbos schema --sharding`. Every DBOS table has a `shard_key` column, which the sharding engine may need to shard on (PgDog `pgdog.toml`: `[[sharded_tables]]` with `database = "dbos"`, `column = "shard_key"`, `data_type = "varchar"`). Connect a client with `DBOSClient.create({ ..., sharding: true })`.

### Assign a Shard Key to Every Workflow

**Incorrect (no shard key on a sharded system database):**

```typescript
await DBOS.startWorkflow(processOrder, { queueName: "orders" })(order);
```

**Correct:**

```typescript
await DBOS.withShardKey("orders", async () => {
  await DBOS.startWorkflow(processOrder, { queueName: "orders" })(order);
});
```

`DBOS.withShardKey(shardKey, callback)` sets the key of every workflow started, enqueued, or called within the callback. From a `DBOSClient`, set `shardKey` in the enqueue options. Within a workflow, `DBOS.shardKey` is the current workflow's key.

**Workflow IDs are unique only within a shard key**, so identifying a workflow takes its ID and its shard key.

### Choosing Shard Keys

Queue flow control (global concurrency, rate limit, partition limits) is enforced separately per shard key: a global concurrency of 10 allows 10 workflows under each key. Worker concurrency still applies across all keys. So:

- On a partitioned queue, use the partition key as the shard key, so partition limits work as on an unsharded database.
- On an unpartitioned queue that needs queue-wide limits, use the queue name as the shard key.

### Child Workflows

Children don't inherit the caller's shard key. A child started or called directly must use the parent's key; an enqueued child can use any key:

```typescript
async function parentWorkflow() {
  await DBOS.withShardKey(DBOS.shardKey!, () => childWorkflow());
  const handle = await DBOS.withShardKey("reports", () =>
    DBOS.startWorkflow(generateReport, { queueName: "reports" })(),
  );
  return await handle.getResult();
}
```

### Operating on Workflows by ID

Every method that takes a workflow ID (`DBOS.send`, `DBOS.getEvent`, `DBOS.retrieveWorkflow`, and the workflow management methods) takes a `shardKey` option, which is required on a sharded database:

```typescript
await DBOS.send(workflowID, message, "topic", undefined, { shardKey: "orders" });
await DBOS.cancelWorkflow(workflowID, { shardKey: "orders" });
```

Bulk methods such as `DBOS.cancelWorkflows` accept workflows under one shard key per call. `DBOS.listWorkflows` and `DBOS.listQueuedWorkflows` span all shards; each `WorkflowStatus` has `shardKey`, and they filter by `shardKey` or `parentShardKey`. Scheduled workflows run under the schedule's key: set `shardKey` in `DBOS.createSchedule`.

### Not Supported on a Sharded System Database

- Queue deduplication and debouncing
- Kafka consumers
- Durable objects
- Auto-upgrade
- The `'reject'` workflow ID reuse policy, for workflows started inside another workflow
- Workflow archiving
- Renaming an application and `npx dbos reset`; of the CLI commands, only `npx dbos schema` supports sharding

Reference: [Sharding](https://docs.dbos.dev/typescript/tutorials/sharding)
