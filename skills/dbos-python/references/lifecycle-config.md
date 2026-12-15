---
title: Configure and Launch DBOS Properly
impact: CRITICAL
impactDescription: Application won't function without proper setup
tags: configuration, launch, setup, initialization, migrate, conductor, enterprise, auto-upgrade
---

## Configure and Launch DBOS Properly

Every DBOS application must configure and launch DBOS inside the main function. (Exception: a FastAPI app that launches DBOS from a lifespan constructs `DBOS(config=...)` at module level; see [lifecycle-fastapi](lifecycle-fastapi.md).)

**Incorrect (configuration at module level):**

```python
from dbos import DBOS, DBOSConfig

# Don't configure at module level!
config: DBOSConfig = {
    "name": "my-app",
    "application_version": "0.1.0",
}
DBOS(config=config)

@DBOS.workflow()
def my_workflow():
    pass

if __name__ == "__main__":
    DBOS.launch()
    my_workflow()
```

**Correct (configuration in main):**

```python
import os
from dbos import DBOS, DBOSConfig

@DBOS.workflow()
def my_workflow():
    pass

if __name__ == "__main__":
    config: DBOSConfig = {
        "name": "my-app",
        "application_version": "0.1.0",
        "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    }
    DBOS(config=config)
    DBOS.launch()
    my_workflow()
```

For scheduled-only applications (no HTTP server), block the main thread:

```python
if __name__ == "__main__":
    DBOS(config=config)
    DBOS.launch()
    DBOS.apply_schedules([{
        "schedule_name": "my-task",
        "workflow_fn": scheduled_task,
        "schedule": "* * * * *",
    }])
    threading.Event().wait()  # Block forever
```

## DBOSConfig Reference

All fields except `name` are optional:

| Field | Description | Default |
|-------|-------------|---------|
| **name** | Application name (see rules below) | (required) |
| **system_database_url** | System DB connection string (Postgres or SQLite). Postgres uses the psycopg (v3) driver, replacing any other driver in the URL, unless it begins with `postgresql+pg8000://` (see below) | `sqlite:///[name].sqlite` |
| **enable_patching** | Deprecated (3.4): `DBOS.patch` no longer needs it; it only pins `application_version` to `"PATCHING_ENABLED"` and logs a warning. Set `application_version` instead | `False` |
| **application_version** | Version tag for versioning strategy. Set to `"0.1.0"` in new applications | Auto-computed hash |
| **executor_id** | Unique, stable process ID for distributed environments: a process recovers the `PENDING` workflows tagged with its ID at launch (see [workflow-control](workflow-control.md) to recover a dead executor's workflows) | Auto-set by Conductor |
| **sys_db_pool_size** | System DB connection pool size | `20` |
| **sys_db_polling_concurrency** | Max concurrent DB-backed polling reads (`get_result`, `recv`, `get_event`, `read_stream`) so they can't starve the pool; non-positive disables | Half of pool size |
| **db_engine_kwargs** | Extra kwargs for SQLAlchemy `create_engine` | `None` |
| **dbos_system_schema** | Postgres schema for DBOS system tables | `"dbos"` |
| **system_database_engine** | Custom SQLAlchemy engine (skips engine creation) | `None` |
| **use_listen_notify** | Use Postgres LISTEN/NOTIFY vs polling (ignored on SQLite). Do not change after the system DB is created | `True` |
| **run_migrations** | Create/migrate the system DB on launch. Set `False` for roles that can't run DDL (migrate out of band with `dbos migrate` or `DBOS.migrate`); launch then only verifies the schema | `True` |
| **notification_listener_polling_interval_sec** | Polling interval when polling (min `0.001`); also default `read_stream` polling interval | `1.0` |
| **notification_coalesce_sec** | Batching interval for LISTEN/NOTIFY wakeups of event/stream readers (min `0.001`) | `0.01` |
| **observability_query_timeout_sec** | Statement timeout for `list_workflows`/`list_workflow_steps`-style queries on Postgres (raises `DBOSQueryTimeoutError`); <= 0 disables | `30` |
| **sys_db_idle_transaction_timeout_sec** | Postgres `idle_in_transaction_session_timeout` set on the system DB connections DBOS creates | `60` |
| **conductor_key** | API key for DBOS Conductor. Requires `pip install "dbos[enterprise]"` (see below) | `None` |
| **conductor_url** | WebSocket URL of a self-hosted Conductor; unset for DBOS-hosted Conductor | `None` |
| **conductor_executor_metadata** | JSON dict of metadata sent to Conductor (region, instance type, etc.) | `None` |
| **conductor_metadata_only_mode** | Send only workflow metadata (never inputs/outputs/events/etc.) to Conductor | `False` |
| **transact_enterprise_key** | Key entitling the app to the DBOS Enterprise Extensions without Conductor. Development only; in production, connect to Conductor (`conductor_key` stands in for it) | `None` |
| **auto_upgrade** | Auto-upgrade every workflow except those with `@DBOS.workflow(auto_upgrade=False)` (see [advanced-patching](advanced-patching.md)). Requires DBOS Enterprise Extensions | `False` |
| **auto_upgrade_interval_sec** | Seconds between auto-upgrade passes | `30` |
| **auto_upgrade_grace_sec** | Seconds the latest version must have been the latest before `PENDING` workflows on older versions are moved (`ENQUEUED`/`DELAYED`/`SUSPENDED` move without waiting) | `0` |
| **suspend_mode** | Let workflows suspend while waiting with `suspend=True` (see [enterprise-suspend](enterprise-suspend.md)). Requires DBOS Enterprise Extensions | `False` |
| **external_stores** | Stores for large objects (see [enterprise-external-storage](enterprise-external-storage.md)). Requires DBOS Enterprise Extensions | `None` |
| **workflow_archive** | Archive completed workflows, such as to a `ParquetArchive` (see [enterprise-archiving](enterprise-archiving.md)). Not supported with sharding or CockroachDB. Requires DBOS Enterprise Extensions | `None` |
| **sharding** | Use a sharded system database (see [enterprise-sharding](enterprise-sharding.md)). Requires DBOS Enterprise Extensions and the DBOS Enterprise plan | `False` |
| **enable_otlp** | Enable OpenTelemetry spans for workflows and steps | `False` |
| **otlp_traces_endpoints** | OTLP trace receiver URLs (built-in exporter) | `None` |
| **otlp_logs_endpoints** | OTLP log receiver URLs (built-in exporter) | `None` |
| **otlp_attributes** | Key-value pairs applied to all OTLP exports | `None` |
| **otel_attribute_format** | `"legacy"` (camelCase) or `"semconv"` (`dbos.*` namespace) | `"legacy"` |
| **log_level** | DBOS logger severity | `"INFO"` |
| **otlp_log_level** | OTLP-specific log level (>= `log_level`) | `log_level` |
| **console_log_level** | Console-specific log level (>= `log_level`) | `log_level` |
| **max_executor_threads** | Max threads for sync workflow/step execution | Unbounded |
| **scheduler_polling_interval_sec** | Scheduler polling interval for new schedules | `30.0` |
| **kafka_queue_polling_interval_sec** | Polling interval of the internal Kafka consumer queues (min `0.001`) | `1.0` |
| **serializer** | Custom serializer for system database | Default (pickle) |

The `application_database_url` and `database_url` fields were removed in 3.0.

### Connecting to Conductor

Conductor runs in one of two places. Which one is the user's choice: if they haven't said, ask, presenting both as below, and don't recommend either.

| | DBOS-hosted | Self-hosted |
|---|---|---|
| Who runs it | DBOS, at https://console.dbos.dev | The user, on their own infrastructure (see the `dbos-conductor-self-hosting` skill) |
| Setup | Register the app and create an API key in the DBOS Console | Deploy Conductor (to try it locally, with the Docker Compose file at https://docs.dbos.dev/conductor/docker-compose.yml), then register the app and create an API key in its console |
| Configuration | `conductor_key` | `conductor_key` and `conductor_url` |
| Workflow data | Workflow metadata goes to DBOS. Workflow data such as inputs and outputs is also sent, for display in the console, unless metadata-only mode is on (`conductor_metadata_only_mode`; DBOS Teams plan or above). Conductor never stores application data or connects to the app's database | Stays on the user's infrastructure. Conductor contacts DBOS only to validate its license at startup, and not at all with an offline license key (for air-gapped environments; the user requests one from contact@dbos.dev) |
| License | Covered by the user's DBOS plan | A trial key to evaluate, self-serve: `dbosctl license-key create --profile dbos`, after `dbosctl config set dbos --managed` and `dbosctl login --profile dbos`, or https://console.dbos.dev/settings/license-key. For production, a license key the user requests from contact@dbos.dev |

Either way, connecting requires the `dbos-enterprise` package. Without it, setting `conductor_key` (or deploying to DBOS Cloud, which always connects to Conductor) raises `DBOSInitializationError` at initialization:

```shell
pip install "dbos[enterprise]"   # pins dbos-enterprise to the same version as dbos
```

Read both settings from the environment so the same code serves either choice. With `DBOS_CONDUCTOR_URL` unset (or empty), the app connects to DBOS-hosted Conductor; with `DBOS_CONDUCTOR_KEY` unset (or empty), it doesn't connect at all:

```python
config: DBOSConfig = {
    "name": "my-app",
    "application_version": "0.1.0",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
    "conductor_url": os.environ.get("DBOS_CONDUCTOR_URL"),
}
```

For a self-hosted Conductor, `DBOS_CONDUCTOR_URL` is its WebSocket URL: `ws://localhost:8090/` for a local trial, or the `wss://` URL of its TLS proxy in production. The API key comes from that Conductor's console, not https://console.dbos.dev.

The same package provides the Enterprise Extensions feature auto-upgrade (`auto_upgrade`, see [advanced-patching](advanced-patching.md)). It also requires a key whose organization is entitled to it, which DBOS checks with Conductor at initialization: the `conductor_key` in production or, in development without Conductor, `transact_enterprise_key` (a Conductor API key from the DBOS Console). A missing package, key, or entitlement raises `DBOSInitializationError`. For the package's other features (suspending workflows, external storage, archiving, sharding, retention), see [enterprise-overview](enterprise-overview.md).

### Using pg8000 Instead of psycopg

For a pure-Python Postgres driver (3.8+), install the extra and start connection strings with `postgresql+pg8000://` (or pass a custom pg8000 engine):

```shell
pip install "dbos[pg8000]"
```

```python
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": "postgresql+pg8000://user:password@localhost:5432/my_app_dbos_sys",
}
```

`dbos` still depends on psycopg; to avoid installing it, exclude it in your package manager (uv: `[tool.uv] exclude-dependencies = ["psycopg", "psycopg-binary"]`). pg8000 has no async API, so an `AsyncSQLAlchemyDatasource` still uses psycopg unless you pass it an engine for another async driver.

### Application Name

- Must be 3-256 characters: lowercase letters, numbers, dashes, and underscores only.
- The name is the **ownership key** in the system database: workflows, queues, schedules, application versions, and durable object state belong to the application that created them, and an application only runs its own workflows. Applications sharing a system database must have distinct names.
- Renaming an application requires transferring ownership of its data; stop it and transfer ownership with `dbos rename-application --from old --to new` (or `DBOSClient.rename_application`).

## Lifecycle Methods

### Listening to Specific Queues

Use `DBOS.listen_queues` after constructing `DBOS(config=...)` and **before** `DBOS.launch()` to restrict a process to dequeuing from specific queues only (useful for heterogeneous worker pools). It takes queue **names** only (not `Queue` objects) and may be called at most once:

```python
if __name__ == "__main__":
    DBOS(config=config)
    DBOS.listen_queues(["gpu_queue"])   # GPU worker
    DBOS.launch()
    DBOS.register_queue("cpu_queue")
    DBOS.register_queue("gpu_queue")
```

A process can still **enqueue** to any queue; `listen_queues` only controls dequeueing. See [queue-listening](queue-listening.md) for details.

### Tearing Down DBOS

`DBOS.destroy` shuts down the singleton (stops queue polling and the scheduler, closes connections) so it can be re-initialized with a new `DBOS(config=...)` - primarily used in tests.

```python
DBOS.destroy(
    workflow_completion_timeout_sec=30,   # Wait up to 30s for active workflows
    destroy_registry=False,               # Keep decorator registrations across destroy
)
```

Workflows still running after the timeout are not interrupted, but likely can't continue (they rely on the system database and thread pool), and any errors they raise afterward are not persisted. In production with long-running workflows, exit the process shortly after `destroy`; its workflows recover from their last completed step. Set `destroy_registry=True` only if you also want to un-register all decorated functions.

`DBOS.reset_system_database(truncate=True)` empties the DBOS system tables (much faster than the default, which drops the whole system database). It must be called **before** `DBOS.launch()` and is **destructive, test-only**.

## Least-Privilege Deployments (Migrating Out of Band)

By default, `DBOS.launch()` creates and migrates the system database, which needs DDL privileges. In production, run migrations with a privileged role and run the app with a minimal role and `run_migrations=False`.

**Incorrect (app role can't run DDL, but DBOS tries to migrate on launch):**

```python
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": os.environ["DBOS_SYSTEM_DATABASE_URL"],  # restricted role
}
```

**Correct (migrate out of band, verify on launch):**

```shell
# As a privileged user: create/upgrade DBOS tables and grant the app role access
dbos migrate -s "$ADMIN_SYSTEM_DATABASE_URL" -r my_app_role   # add --schema if not "dbos"
```

Or run the same migration from code (for example, in a deployment migration script). `DBOS.migrate` creates the database if it does not exist and can be called without constructing a DBOS instance:

```python
from dbos import DBOS

# Run with a privileged role; application_role is Postgres only
DBOS.migrate(os.environ["ADMIN_SYSTEM_DATABASE_URL"], application_role="my_app_role")  # schema= defaults to "dbos"
```

```python
config: DBOSConfig = {
    "name": "my-app",
    "application_version": "0.1.0",
    "system_database_url": os.environ["DBOS_SYSTEM_DATABASE_URL"],  # my_app_role
    "run_migrations": False,
}
```

With `run_migrations=False`, launch only verifies the schema: missing DBOS tables (or a missing SQLite file) or a schema behind this DBOS version fail launch with `DBOSInitializationError`; a missing Postgres database fails with a connection error. A schema ahead of the required version is accepted, so older processes can run beside newer peers.

If a DBA must apply the SQL, print it instead of executing (`--print-migrations` is Postgres only; its output contains `CREATE/DROP INDEX CONCURRENTLY`, so run it outside a transaction block):

```shell
dbos migrate --print-migrations all -s "$DBOS_SYSTEM_DATABASE_URL" > migrations.sql  # or a number to upgrade from
dbos migrate --print-user-role -r my_app_role -s "$DBOS_SYSTEM_DATABASE_URL" > grants.sql
```

On Postgres, concurrent migrations are serialized with a lock: if another process holds it for more than 30 seconds, `dbos migrate` fails and `DBOS.migrate` raises `DBOSInitializationError` without migrating; retry once the other migration finishes. `DBOS.migrate` may not be called from a workflow.

`dbos migrate` and `DBOS.migrate` do not migrate datasource tables; use `SQLAlchemyDatasource.migrate` for those (see [step-transactions](step-transactions.md)).

## Connection Poolers (PgBouncer, PlanetScale, Supabase, Neon)

When connecting through a connection pooler in **transaction mode**, set `use_listen_notify` to `False`. Set it before the system database is first created; it determines which notification triggers are created, so do not change it afterward:

```python
config: DBOSConfig = {
    "name": "my-app",
    "application_version": "0.1.0",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "use_listen_notify": False,
}
```

**Why:** Postgres LISTEN is connection-scoped state — the registration lives in the backend process's memory and is tied to the TCP connection. Transaction-mode poolers (PgBouncer, PlanetScale, Supabase Supavisor, Neon) return server connections to the pool after each transaction, orphaning the LISTEN registration. Subsequent NOTIFY messages are delivered to the server connection, but the pooler has no client mapped to forward them to — so notifications are **silently discarded**.

**Symptom:** `DBOS.recv()` and `DBOS.get_event()` block indefinitely with no errors.

**Fallback behavior:** With `use_listen_notify: False`, DBOS polls the `dbos.notifications` table every 1 second (configurable via `notification_listener_polling_interval_sec`). This adds up to 1 second of latency to message/event delivery but has negligible impact on database load since the query hits an indexed lookup.

**Session-mode poolers** (PgBouncer in session mode) maintain a 1:1 client-to-server mapping for the connection lifetime, so LISTEN/NOTIFY works normally. Only transaction-mode and statement-mode poolers require this setting.

Reference: [DBOS Configuration](https://docs.dbos.dev/python/reference/configuration)
