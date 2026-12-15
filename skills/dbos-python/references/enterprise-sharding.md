---
title: Shard the System Database for Horizontal Scale
impact: MEDIUM
impactDescription: Scales DBOS past a single Postgres server, linearly to over 1M workflows or steps per second
tags: enterprise, sharding, shard_key, SetShardKey, citus, pgdog, scale, throughput
---

## Shard the System Database for Horizontal Scale

A single Postgres system database runs about 1,000 workflows or steps per second per vCPU (about 20K/s on 16 vCPUs). Sharding, a DBOS Enterprise Extensions feature that requires the **DBOS Enterprise plan**, spreads the system database across Postgres servers behind a Postgres-compatible sharding layer such as Citus or PgDog. Every workflow lives under a **shard key** you assign, and all its data lives on the shard that owns that key. Only suggest sharding when throughput needs exceed one Postgres server.

Set `sharding` and point `system_database_url` at the sharding router (a Citus coordinator or PgDog router):

```python
config: DBOSConfig = {
    "name": "dbos-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
    "sharding": True,
}
DBOS(config=config)
```

DBOS creates the sharded schema at launch; in production create it ahead of time with `dbos migrate --sharding`. Every DBOS table has a `shard_key` column, which the sharding engine may need to shard on (PgDog `pgdog.toml`: `[[sharded_tables]]` with `database = "dbos"`, `column = "shard_key"`, `data_type = "varchar"`). Connect a client with `DBOSClient(..., sharding=True)`.

### Assign a Shard Key to Every Workflow

**Incorrect (no shard key on a sharded system database):**

```python
handle = queue.enqueue(process_order, order)
```

**Correct:**

```python
from dbos import DBOS, SetShardKey

queue = DBOS.register_queue("orders")

with SetShardKey("orders"):
    handle = queue.enqueue(process_order, order)
```

From a `DBOSClient`, set `"shard_key"` in the enqueue options. Within a workflow, `DBOS.shard_key` is the current workflow's key.

**Workflow IDs are unique only within a shard key**, so identifying a workflow takes its ID and its shard key.

### Choosing Shard Keys

Queue flow control (global concurrency, rate limit, partition limits) is enforced separately per shard key: a global concurrency of 10 allows 10 workflows under each key. Worker concurrency still applies across all keys. So:

- On a partitioned queue, use the partition key as the shard key, so partition limits work as on an unsharded database.
- On an unpartitioned queue that needs queue-wide limits, use the queue name as the shard key.

### Child Workflows

Children don't inherit the caller's shard key. A child started or called directly must use the parent's key; an enqueued child can use any key:

```python
@DBOS.workflow()
def parent_workflow():
    with SetShardKey(DBOS.shard_key):
        child_workflow()
    with SetShardKey("reports"):
        handle = report_queue.enqueue(generate_report)
    return handle.get_result()
```

### Operating on Workflows by ID

Every method that takes a workflow ID (`DBOS.send`, `DBOS.get_event`, `DBOS.retrieve_workflow`, `DBOS.get_result`, and the workflow management methods) takes `shard_key=`, which is required on a sharded database:

```python
DBOS.send(workflow_id, message, "topic", shard_key="orders")
DBOS.cancel_workflow(workflow_id, shard_key="orders")
```

Bulk methods (`DBOS.cancel_workflows`, `DBOS.send_bulk`) accept workflows under one shard key per call. `DBOS.list_workflows` and `DBOS.list_queued_workflows` span all shards; each `WorkflowStatus` has `shard_key`, and they filter by `shard_key` or `parent_shard_key`. Scheduled workflows run under the schedule's key: set `shard_key` in `DBOS.create_schedule`.

### Not Supported on a Sharded System Database

- Queue deduplication and debouncing
- Kafka consumers
- Durable objects
- Auto-upgrade
- The `"reject"` workflow ID reuse policy, for workflows started inside another workflow
- Workflow archiving
- Renaming an application and `dbos reset`; of the CLI commands, only `dbos migrate` supports sharding
- SQLite: the system database must be Postgres-compatible

Reference: [Sharding](https://docs.dbos.dev/python/tutorials/sharding)
