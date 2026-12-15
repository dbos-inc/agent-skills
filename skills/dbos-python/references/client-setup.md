---
title: Initialize DBOSClient for External Access
impact: HIGH
impactDescription: Enables external applications to interact with DBOS
tags: client, setup, initialization, external, schedule, debounce, version, conductor_key, cross-application, child workflow
---

## Initialize DBOSClient for External Access

Use `DBOSClient` to interact with a DBOS application from external code (API servers, CLI tools, etc.) or from another DBOS application, including from its workflows.

**Incorrect (no cleanup):**

```python
from dbos import DBOSClient

client = DBOSClient(system_database_url=db_url)
handle = client.enqueue(options, data)
# Connection leaked - no destroy()!
```

**Correct (with cleanup):**

```python
import os
from dbos import DBOSClient

client = DBOSClient(
    system_database_url=os.environ["DBOS_SYSTEM_DATABASE_URL"],
    application_name="my-app",  # the app that runs the workflows
)

try:
    handle = client.enqueue(options, data)
    result = handle.get_result()
finally:
    client.destroy()
```

Constructor parameters:
- `system_database_url`: Connection string to DBOS system database (required unless `system_database_engine` or `conductor_key` is given)
- `system_database_engine`: Custom SQLAlchemy engine (if provided, no engine is created)
- `dbos_system_schema`: Postgres schema for DBOS system tables (default: `"dbos"`)
- `serializer`: Must match the DBOS application's serializer (default: pickle)
- `application_name`: The application the client acts for. Enqueued workflows, registered queues, and created schedules are owned by it, and listing calls default to its rows. **Always set this if multiple applications share the system database.** See [advanced-shared-database](advanced-shared-database.md).
- `system_database_pool_size` (default 5), `system_database_polling_concurrency` (default half the pool)
- `use_listen_notify` (default `False`): use Postgres LISTEN to wake `get_event` / `read_stream` instead of polling. Only enable it if the app's system database is Postgres and was created with `use_listen_notify` enabled (the Postgres default)
- `lazy` (default `False`): don't connect until first use; check explicitly with `client.check_connection()`. Cannot be combined with `use_listen_notify`
- `retry_connection_errors` (default `True`): block and retry on lost connections; `False` raises instead
- `observability_query_timeout_sec` (default 30): statement timeout for listing queries on Postgres
- `sys_db_idle_transaction_timeout_sec` (default 60): Postgres `idle_in_transaction_session_timeout` set on the client's system database connections
- `sharding`, `external_stores`, `workflow_archive`: match the application's [sharding](enterprise-sharding.md), [external stores](enterprise-external-storage.md), and [workflow archive](enterprise-archiving.md) (Enterprise Extensions)
- `conductor_key`, `conductor_url`: connect through Conductor instead of the system database (see below)

### Using a Client from Workflow Code

A DBOS application can use a `DBOSClient` to call another DBOS application from its own workflows. Since 3.6, called from workflow code, each client method runs as a checkpointed step of the calling workflow, so a recovered workflow gets the recorded result instead of calling again:

- A workflow the client enqueues is recorded as a **child** of the calling workflow; without an explicit ID it gets `<application>:<parent workflow ID>-<step ID>`, so apps using the same workflow IDs don't collide
- `send` / `send_bulk` without an `idempotency_key` get one derived from the calling workflow and step, so the message is delivered exactly once
- `read_stream` checkpoints each value read, so a replayed workflow re-yields the same values
- `check_connection`, the `*_in_transaction` methods, `load_external_object`, `backfill_schedule`, and `trigger_schedule` may be called from a step or outside a workflow, but **not** from workflow code
- `retrieve_queue` is not checkpointed

```python
other_app = DBOSClient(
    system_database_url=os.environ["ORDERS_SYSTEM_DATABASE_URL"],
    application_name="order-service",
)

@DBOS.workflow()
def checkout(cart_id: str):
    # Checkpointed: recovery doesn't enqueue a second order
    handle = other_app.enqueue({"queue_name": "orders", "workflow_name": "process_order"}, cart_id)
    return handle.get_result()
```

### Connecting Through Conductor

With the Enterprise Extensions (`pip install "dbos[enterprise]"`, 3.8+), a client can reach the application through DBOS Conductor instead of its system database: useful when the client runs outside your network or shouldn't hold database credentials.

```python
client = DBOSClient(
    conductor_key=os.environ["DBOS_CONDUCTOR_KEY"],
    application_name="my-app",                      # required
    # conductor_url=os.environ["DBOS_CONDUCTOR_URL"],  # self-hosted Conductor only
)
handle = client.enqueue({"queue_name": "example_queue", "workflow_name": "process_task"}, task)
print(handle.get_result())
```

- The application must be connected to Conductor with at least one executor running a DBOS version that supports Conductor clients, and the API key needs `application.read` and `application.write` permissions on it
- Cannot be combined with `system_database_url`, `system_database_engine`, `use_listen_notify`, `sharding`, `external_stores`, or `workflow_archive`; `retry_connection_errors` has no effect and `lazy` applies to the Conductor connection
- Supported (with `_async` versions): `enqueue`, `retrieve_workflow`, `wait_first` and their handles' `get_result` / `get_status`; `send`, `send_bulk`, `get_event`; `list_workflows`, `list_queued_workflows`, `list_workflow_steps`; `cancel_workflow`, `resume_workflow`, `delete_workflow` (and plurals), `fork_workflow`, `rewind_workflow`, `set_workflow_delay`, `update_workflow_attributes`; `check_connection`, `destroy`. Other methods (such as streams, schedules, queues, and version management) are not supported through Conductor
- If the application runs in Conductor metadata-only mode, the client can't read inputs, outputs, errors, or events, so `get_result` fails
- A refused or unrelayable request (for example, no executor connected) raises `ConductorRequestError` (from `dbos_enterprise.conductor.client`, a `DBOSException`) with `code` and `retriable` attributes. The client never retries itself

**Upgrading:** A DBOS 2.x client cannot read the inputs or results of workflows created by DBOS 3.0. Upgrade applications that use `DBOSClient` together with your DBOS processes (see [advanced-upgrading-v3](advanced-upgrading-v3.md)).

## API Reference

DBOSClient mirrors the DBOS API for workflow interaction:

| DBOSClient method | Same as DBOS method |
|-------------------|---------------------|
| `client.send()` | `DBOS.send()` - add `idempotency_key` for exactly-once |
| `client.send_bulk()` | `DBOS.send_bulk()` |
| `client.send_in_transaction()` / `client.send_bulk_in_transaction()` | Send atomically inside your own system-DB transaction (sync only) |
| `client.enqueue_in_transaction()` | Enqueue atomically inside your own system-DB transaction (sync only) |
| `client.get_event()` | `DBOS.get_event()` |
| `client.read_stream()` / `client.read_stream_offset()` | `DBOS.read_stream()` / `DBOS.read_stream_offset()` (checkpointed only when called from workflow code) |
| `client.list_workflows()` | `DBOS.list_workflows()` |
| `client.list_queued_workflows()` | `DBOS.list_queued_workflows()` |
| `client.list_workflow_steps()` | `DBOS.list_workflow_steps()` |
| `client.cancel_workflow()` / `cancel_workflows()` | `DBOS.cancel_workflow()` / `cancel_workflows()` |
| `client.resume_workflow()` / `resume_workflows()` | `DBOS.resume_workflow()` / `resume_workflows()` |
| `client.retrieve_workflow()` | `DBOS.retrieve_workflow()`; `existing_workflow=False` (3.8+) returns a handle without checking the workflow exists (its `get_result` waits for it to be created and complete) |
| `client.fork_workflow()` | `DBOS.fork_workflow()` |
| `client.rewind_workflow()` | `DBOS.rewind_workflow()` (does not delete datasource checkpoints; use `DBOS.rewind_workflow` for workflows using datasources) |
| `client.update_workflow_attributes()` | `DBOS.update_workflow_attributes()` |
| `client.delete_workflow()` / `delete_workflows()` | `DBOS.delete_workflow()` / `delete_workflows()` |
| `client.wait_first()` | `DBOS.wait_first()` |
| `client.set_workflow_delay()` | `DBOS.set_workflow_delay()` |
| `client.register_queue()` | `DBOS.register_queue()` |
| `client.retrieve_queue()` | `DBOS.retrieve_queue()` |
| `client.list_queues()` | `DBOS.list_queues()` |
| `client.delete_queue()` | `DBOS.delete_queue()` |
| `client.store_external_object()` / `load_external_object()` | `DBOS.store_external_object()` / `load_external_object()`; storing requires `owner_workflow_id` (see [enterprise-external-storage](enterprise-external-storage.md)) |
| `client.import_archived_workflow()` | `DBOS.import_archived_workflow()` (requires `workflow_archive`) |
| `client.check_connection()` | Raise if the system database (or Conductor) is unreachable |
| `client.rename_application(old_name, new_name)` | Transfer ownership of all rows after renaming an app (stop the app first) |

Most methods have `_async` variants (see the client reference); the `*_in_transaction` methods do not.

## Schedule Management

Manage workflow schedules from outside the DBOS application. Uses workflow names as strings instead of function references:

```python
client.create_schedule(
    schedule_name="my-task",
    workflow_name="my_periodic_task",
    schedule="*/5 * * * *",
    context="my context",
)

schedules = client.list_schedules(status="ACTIVE")
schedule = client.get_schedule("my-task")
client.pause_schedule("my-task")   # also pause_schedule_async
client.resume_schedule("my-task")  # also resume_schedule_async
client.delete_schedule("my-task")
client.apply_schedules([...])  # Atomic batch create/update
client.backfill_schedule("my-task", start, end)
handle = client.trigger_schedule("my-task")
```

`create_schedule` and `apply_schedules` also take `object_name` / `object_id` (durable object methods) and `queue_partition_key` (required on a partitioned `queue_name`).

## Debouncing

```python
from dbos import DBOSClient, DebouncerClient, EnqueueOptions

workflow_options: EnqueueOptions = {
    "workflow_name": "process_input",
    "queue_name": "process_input_queue",
}
debouncer = DebouncerClient(client, workflow_options)

def on_user_input(user_id, user_input):
    debouncer.debounce(user_id, 60, user_input)  # Wait 60s idle
```

`workflow_options` must not set `deduplication_id`, `delay_seconds`, `priority`, `duplication_policy="return-existing"`, or `workflow_id_reuse_policy="reject"`. To debounce a configured-instance or durable object method, set `class_name` and `instance_name`, or `object_name` and `object_id`.

## Version Management

```python
versions = client.list_application_versions()
latest = client.get_latest_application_version()
client.set_latest_application_version("1.0.0")  # Rollback
```

Reference: [DBOSClient](https://docs.dbos.dev/python/reference/client)
