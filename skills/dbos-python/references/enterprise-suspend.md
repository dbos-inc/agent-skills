---
title: Suspend Workflows During Long Waits
impact: MEDIUM
impactDescription: Long sleeps and waits use no memory, threads, or queue capacity until they wake
tags: enterprise, suspend, suspend_mode, sleep, recv, get_result, wait_first, DBOSWorkflowSuspendedError
---

## Suspend Workflows During Long Waits

A waiting workflow normally stays in memory, holding a thread and possibly queue capacity until the wait ends. With suspension, a DBOS Enterprise Extensions feature, the workflow's execution exits and its status becomes `SUSPENDED`. When the wait ends, DBOS returns it to the queue it was running on, and it resumes from its last completed step, as after a crash. Use it when an application has many workflows with long waits.

Enable it with `suspend_mode` (requires `pip install "dbos[enterprise]"` and an entitled key, see [enterprise-overview](enterprise-overview.md)), then pass `suspend=True` to a wait:

```python
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
    "suspend_mode": True,
}
DBOS(config=config)
```

**Incorrect (a 30-day wait holding a thread the whole time):**

```python
@DBOS.workflow()
def send_reminder(user):
    DBOS.sleep(30 * 24 * 60 * 60)
    send_email(user)
```

**Correct (suspended while sleeping):**

```python
@DBOS.workflow()
def send_reminder(user):
    # Sleep suspended for 30 days, then send the reminder
    DBOS.sleep(30 * 24 * 60 * 60, suspend=True)
    send_email(user)
```

Three kinds of wait can suspend; each takes `suspend=True`, and so does its `_async` variant (`sleep_async`, `recv_async`, `get_result_async`, `wait_first_async`):

- **Sleeping**: `DBOS.sleep(seconds, suspend=True)`. A sleep of at most one second doesn't suspend.
- **Waiting for a message**: `DBOS.recv(topic, timeout_seconds=..., suspend=True)`, until a message arrives or the timeout passes (then it returns `None`).
- **Waiting for another workflow**: `handle.get_result(suspend=True)`, `DBOS.get_result(workflow_id, suspend=True)`, or `DBOS.wait_first(handles, suspend=True)`, until the awaited workflow completes (succeeds, fails, or is cancelled); for `wait_first`, the first of them. If it has already completed, the call returns at once.

```python
@DBOS.workflow()
def process_order(order):
    # Suspend for up to a day waiting for payment confirmation
    payment = DBOS.recv("payment", timeout_seconds=24 * 60 * 60, suspend=True)
    if payment is None:
        cancel_order(order)
    else:
        ship_order(order)

@DBOS.workflow()
def publish_report(region):
    handle = DBOS.enqueue_workflow("reports", build_report, region)
    # Suspend until build_report completes
    report = handle.get_result(suspend=True)
    publish(report)
```

### Don't Swallow the Suspension

Suspending raises `DBOSWorkflowSuspendedError`, a `BaseException`, to exit the execution. `except Exception` doesn't catch it, but a bare `except:` or `except BaseException` does and must re-raise it.

**Incorrect:**

```python
try:
    payment = DBOS.recv("payment", timeout_seconds=3600, suspend=True)
except:
    payment = None  # swallows the suspension
```

**Correct:**

```python
try:
    payment = DBOS.recv("payment", timeout_seconds=3600, suspend=True)
except Exception:
    payment = None  # DBOSWorkflowSuspendedError passes through
```

### Behavior

- **Queue limits apply upon wake.** A suspended workflow doesn't count against its queue's concurrency limits, but when it wakes it waits for capacity like any other enqueued workflow.
- **Workflow timeouts and cancellation still apply** while a workflow is suspended.
- **Every process reading the system database must know the `SUSPENDED` status** before suspend mode is turned on: DBOS Python 3.5.0, TypeScript 5.5, or Java 1.4 or later.
- Code before a suspending call re-runs on wake, as in recovery, so it must be deterministic and its side effects must be in steps (see [workflow-determinism](workflow-determinism.md)).

Reference: [Suspending Workflows](https://docs.dbos.dev/python/tutorials/workflow-tutorial#suspending-workflows)
