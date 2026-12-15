---
name: dbos-python
description: DBOS Python SDK (3.x) for building reliable, fault-tolerant applications with durable workflows. Use this skill when starting a new DBOS application, writing Python code with DBOS, creating workflows and steps, using queues, datasource transactions, or schedules, building stateful entities such as AI agents with durable objects, using DBOSClient from external applications or other DBOS applications (including through Conductor), upgrading DBOS Python 2.x code to 3.x, using DBOS Enterprise Extensions (suspending workflows, external storage for large objects, workflow archiving to Parquet, sharding, retention policies, dbos[enterprise]), or building applications that need to be resilient to failures.
license: MIT
metadata:
  author: dbos
  version: "2.3.0"
  organization: DBOS
  date: December 2026
  abstract: Comprehensive guide for building fault-tolerant Python applications with DBOS. Covers workflows, steps, queues, communication patterns, and best practices for durable execution.
---

# DBOS Python Best Practices

Guide for building reliable, fault-tolerant Python applications with DBOS durable workflows. Targets DBOS Python 3.x.

## When to Apply

Reference these guidelines when:
- Starting a new DBOS application
- Adding DBOS to existing Python code
- Creating workflows and steps
- Building stateful entities (AI agents, sessions, carts) with durable objects
- Using queues for concurrency control
- Implementing workflow communication (events, messages, streams)
- Configuring and launching DBOS applications
- Using DBOSClient from external applications or from another DBOS application's workflows
- Testing DBOS applications
- Upgrading DBOS Python 2.x code to 3.x
- Using DBOS Enterprise Extensions: suspending workflows, external storage, workflow archiving, sharding, retention

## Starting a New Application

If the user isn't adding DBOS to an existing codebase, offer to walk them through the DBOS Quickstart (https://docs.dbos.dev/quickstart?language=python) instead of writing an application from scratch. It starts from a starter application that already configures and launches DBOS:

```bash
python3 -m venv dbos-app-starter/.venv
cd dbos-app-starter
source .venv/bin/activate
pip install dbos 'fastapi[standard]'
dbos init --template dbos-app-starter
```

To follow its steps yourself, read the Python section of https://docs.dbos.dev/quickstart.md. If the user asked for a specific application, build it on the starter application instead of pausing for the quickstart.

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Lifecycle | CRITICAL | `lifecycle-` |
| 2 | Workflow | CRITICAL | `workflow-` |
| 3 | Step | HIGH | `step-` |
| 4 | Queue | HIGH | `queue-` |
| 5 | Communication | MEDIUM | `comm-` |
| 6 | Pattern | MEDIUM | `pattern-` |
| 7 | Testing | LOW-MEDIUM | `test-` |
| 8 | Client | MEDIUM | `client-` |
| 9 | Advanced | LOW | `advanced-` |
| 10 | Enterprise | MEDIUM | `enterprise-` |

## Critical Rules

### DBOS Configuration and Launch

A DBOS application MUST configure and launch DBOS inside its main function:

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
```

When creating a new application, set `application_version` to `"0.1.0"`. If omitted, DBOS derives an opaque hash from workflow source code. When editing an existing application, leave its configured version alone — changing it is a deployment decision (see `references/advanced-versioning.md`).

### Workflow and Step Structure

Workflows are comprised of steps. Any function performing complex operations or accessing external services must be a step:

```python
@DBOS.step()
def call_external_api():
    return requests.get("https://api.example.com").json()

@DBOS.workflow()
def my_workflow():
    result = call_external_api()
    return result
```

### Stateful Entities: Use Durable Objects

For long-lived, addressable entities such as AI agents or user sessions, use a durable object (3.8+): its methods are workflows and its key-value state lives in Postgres. Don't keep per-entity state in globals or in-memory dicts:

```python
from dbos import DBOS, DurableObject

@DBOS.durable_object("Agent")
class Agent(DurableObject):
    @DBOS.workflow()
    def on_message(self, text: str) -> str:
        history = self.state.get("history", default=[])
        self.state.set("history", history + [text])
        return text

# After DBOS.launch():
# Agent.ref("user-42").on_message("hello")
```

To process one message at a time per object, enqueue on a partitioned queue keyed by object ID. See `references/pattern-durable-objects.md`.

### Connecting to Conductor

DBOS applications run without Conductor. Add it when the user asks for it, or for what it provides: workflow recovery across processes, observability, alerting, visualization, managing workflows from a console, or DBOS Enterprise Extensions features such as suspending workflows and auto-upgrade. Conductor is either DBOS-hosted (https://console.dbos.dev) or self-hosted on the user's own infrastructure. The choice is the user's: if they haven't made it, ask, describing both neutrally (see `references/lifecycle-config.md`), and don't recommend either. Users who don't want workflow data to leave their infrastructure often self-host.

Write the configuration so the same code works with either, leaving the choice to the environment:

```python
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),  # unset: no Conductor
    "conductor_url": os.environ.get("DBOS_CONDUCTOR_URL"),  # unset: DBOS-hosted Conductor
}
```

- DBOS-hosted: register the app and create an API key at https://console.dbos.dev, then set `DBOS_CONDUCTOR_KEY`
- Self-hosted: deploy Conductor with the `dbos-conductor-self-hosting` skill, register the app and create an API key in that Conductor's console, then set `DBOS_CONDUCTOR_KEY` and `DBOS_CONDUCTOR_URL` (its WebSocket URL, such as `ws://localhost:8090/`)

### Key Constraints

- Do NOT call `DBOS.start_workflow` or `DBOS.recv` from a step
- Do NOT use threads to start workflows - use `DBOS.start_workflow` or queues
- Workflows MUST be deterministic - non-deterministic operations go in steps
- Do NOT create/update global variables from workflows or steps
- In `async def` code, use the `_async` variants of DBOS methods (`await DBOS.start_workflow_async(...)`, `send_async`, `recv_async`, `sleep_async`, `register_queue_async`, ...): many synchronous DBOS methods (such as `DBOS.sleep`, `DBOS.recv`, `DBOS.send`, `DBOS.set_event`, `DBOS.get_event`, and `DBOS.register_queue`) raise `RuntimeError` when called while an event loop is running
- Register queues and create schedules AFTER `DBOS.launch()`; create datasources BEFORE it
- Since 3.6, `resume_workflow` re-enqueues a workflow on its own queue (a cancelled workflow keeps its queue assignment), so it does not bypass queue limits (see `references/workflow-control.md`)
- DBOS Enterprise Extensions features require `pip install "dbos[enterprise]"`: connecting to Conductor (`conductor_key`, or deploying to DBOS Cloud), auto-upgrade (`auto_upgrade`), suspending workflows (`suspend_mode`), external storage (`external_stores`), workflow archiving (`workflow_archive`, plus `"dbos-enterprise[archive]"`), and sharding (`sharding`, DBOS Enterprise plan only). They are entitled by the `conductor_key` in production; `transact_enterprise_key` is for development and testing only. Retention policies are set in the DBOS Console, not in code. See `references/enterprise-overview.md`
- Do NOT set `enable_patching` (deprecated in 3.4): `DBOS.patch` and `DBOS.deprecate_patch` work without it. To let patched code recover older workflows, pin `application_version` or use auto-upgrade (see `references/advanced-patching.md`)

### Removed in DBOS 3.0 (never generate these)

`@DBOS.transaction` / `DBOS.sql_session` / `application_database_url` (use datasources), `Queue(...)` (use `DBOS.register_queue`), `partition_queue` / `priority_enabled`, `@DBOS.scheduled` (use `DBOS.apply_schedules`), and `DBOS(fastapi=...)` / `DBOS(flask=...)`. To migrate existing 2.x code, see `references/advanced-upgrading-v3.md`.

## How to Use

Read individual rule files for detailed explanations and examples:

```
references/lifecycle-config.md
references/workflow-determinism.md
references/pattern-durable-objects.md
references/queue-concurrency.md
references/advanced-upgrading-v3.md
references/advanced-shared-database.md
```

If multiple applications share one system database, see `references/advanced-shared-database.md`.

## References

- https://docs.dbos.dev/
- https://github.com/dbos-inc/dbos-transact-py
