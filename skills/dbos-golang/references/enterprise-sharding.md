---
title: Shard the System Database for Horizontal Scale
impact: MEDIUM
impactDescription: Scales DBOS past a single Postgres server, linearly to over 1M workflows or steps per second
tags: enterprise, sharding, WithShardKey, BindShardKey, GetShardKey, citus, pgdog, scale, throughput
---

## Shard the System Database for Horizontal Scale

A single Postgres system database runs about 1,000 workflows or steps per second per vCPU (about 20K/s on 16 vCPUs). Sharding, a DBOS Enterprise Extensions feature that requires the **DBOS Enterprise plan**, spreads the system database across Postgres servers behind a sharding layer such as Citus or PgDog. Every workflow lives under a **shard key** you assign, and all its data lives on the shard that owns that key. Only suggest sharding when throughput needs exceed one Postgres server.

Import the enterprise module, set `Sharding`, and point `DatabaseURL` (or `SystemDBPool`) at the sharding router (a Citus coordinator or PgDog router):

```go
import (
    "github.com/dbos-inc/dbos-transact-golang/dbos"
    _ "go.dbos.dev/dbos-enterprise-go"
)

dbosContext, err := dbos.NewContext(context.Background(), dbos.Config{
    AppName:         "dbos-app",
    DatabaseURL:     os.Getenv("DBOS_SYSTEM_DATABASE_URL"),
    ConductorAPIKey: os.Getenv("DBOS_CONDUCTOR_KEY"),
    Sharding:        true,
})
```

`NewContext` creates the sharded schema; in production create it ahead of time and start the application with `Config.SkipMigrations`:

```go
err := dbos.Migrate(ctx, os.Getenv("ADMIN_DATABASE_URL"), dbos.WithMigrateSharding())
```

Every DBOS table has a `shard_key` column, which the sharding engine may need to shard on (PgDog `pgdog.toml`: `[[sharded_tables]]` with `database = "dbos"`, `column = "shard_key"`, `data_type = "varchar"`). A standalone client sets `Sharding` in its `ClientConfig` (the import is required, but no enterprise key).

### Assign a Shard Key to Every Workflow

**Incorrect (no shard key on a sharded system database):**

```go
handle, err := dbos.RunWorkflow(ctx, processOrder, order, dbos.WithQueue(queue))
```

**Correct:**

```go
queue, err := dbos.RegisterQueue(ctx, "orders")

handle, err := dbos.RunWorkflow(ctx, processOrder, order,
    dbos.WithQueue(queue),
    dbos.WithShardKey("orders"),
)
```

When enqueueing by name with `dbos.Enqueue` (for example from a client), use `dbos.WithEnqueueShardKey("orders")`. Within a workflow, `dbos.GetShardKey(ctx)` returns the current workflow's key.

**Workflow IDs are unique only within a shard key**, so identifying a workflow takes its ID and its shard key.

### Choosing Shard Keys

Queue flow control (global concurrency, rate limit, partition limits) is enforced separately per shard key: a global concurrency of 10 allows 10 workflows under each key. Worker concurrency still applies across all keys. So:

- On a partitioned queue, use the partition key as the shard key, so partition limits work as on an unsharded database.
- On an unpartitioned queue that needs queue-wide limits, use the queue name as the shard key.

### Child Workflows

Children don't inherit the caller's shard key. A child started directly must use the parent's key; an enqueued child can use any key:

```go
func parentWorkflow(ctx dbos.Context, input string) (string, error) {
    shardKey, err := dbos.GetShardKey(ctx)
    if err != nil {
        return "", err
    }
    handle, err := dbos.RunWorkflow(ctx, childWorkflow, input, dbos.WithShardKey(shardKey))
    if err != nil {
        return "", err
    }
    return handle.GetResult()
}
```

### Operating on Workflows by ID

A `WorkflowHandle` carries its workflow's shard key, so `GetResult` and `GetStatus` work as usual. To operate on a workflow by ID (`GetEvent`, `RetrieveWorkflow`, the workflow management methods), bind the ID to its key with `dbos.BindShardKey` and call the method on the returned context; `dbos.BindShardKeys` binds several IDs. `Send` takes `dbos.WithSendShardKey`:

```go
keyed := dbos.BindShardKey(ctx, workflowID, "orders")
err := dbos.CancelWorkflow(keyed, workflowID)
handle, err := dbos.RetrieveWorkflow[string](keyed, workflowID)

err = dbos.Send(ctx, workflowID, message, "topic", dbos.WithSendShardKey("orders"))
```

Bulk methods (`CancelWorkflows`, `SendBulk`) accept workflows under one shard key per call. `ListWorkflows` spans all shards; each `WorkflowStatus` has `ShardKey`, and it filters with `WithFilterShardKeys` or `WithFilterParentShardKeys`. Scheduled workflows run under the schedule's key: set the `ShardKey` field of `ScheduleSpec`.

### Not Supported on a Sharded System Database

- Queue deduplication and debouncing
- Auto-upgrade
- `WorkflowIDReusePolicyReject`, for workflows started inside another workflow
- Renaming an application and `dbos reset`
- SQLite and CockroachDB: the system database must be Postgres

Reference: [Sharding](https://docs.dbos.dev/golang/tutorials/sharding)
