---
title: Cancel, Resume, Fork, and Rewind Workflows
impact: MEDIUM
impactDescription: Control running workflows and recover from failures
tags: workflow, cancel, resume, fork, rewind, recover, control, recover_workflows
---

## Cancel, Resume, Fork, and Rewind Workflows

Use these methods to control workflow execution: stop runaway workflows, retry failed ones, or restart from a specific step.

**Incorrect (expecting immediate cancellation):**

```python
DBOS.cancel_workflow(workflow_id)
# Wrong: assuming the workflow stopped immediately
cleanup_resources()  # May race with workflow still running its current step
```

**Correct (wait for cancellation to complete):**

```python
DBOS.cancel_workflow(workflow_id)
# Cancellation happens at the START of the next step
# Wait for workflow to actually stop
handle = DBOS.retrieve_workflow(workflow_id)
status = handle.get_status()
while status.status == "PENDING":
    time.sleep(0.5)
    status = handle.get_status()
# Now safe to clean up
cleanup_resources()
```

### Cancel

Stop a workflow (its status becomes `CANCELLED`; since 3.6 it keeps its queue assignment, so a later resume re-enqueues it there):

```python
DBOS.cancel_workflow(workflow_id)  # Cancels this workflow only, NOT its children

# Opt in to recursively cancel all child workflows
DBOS.cancel_workflow(workflow_id, cancel_children=True)
```

By default `cancel_workflow` cancels only the named workflow. Pass `cancel_children=True` to also recursively cancel every child workflow it started. The same `cancel_children` kwarg is available on `cancel_workflows(workflow_ids, *, cancel_children=False)`.

Cancellation interrupts the workflow at the **beginning of its next step**; a step that is already executing runs to completion first. To cancel an executing async step immediately, mark it [`preemptible`](step-basics.md) (`@DBOS.step(preemptible=True)`).

A workflow can't cancel, resume, or delete itself.

### Resume

Restart a stopped workflow from its last completed step:

```python
# Resume a cancelled workflow, or one that exceeded its max recovery attempts
handle = DBOS.resume_workflow(workflow_id)
result = handle.get_result()

# Move it to another queue (or partition) while resuming
handle = DBOS.resume_workflow(workflow_id, queue_name="retry_queue", queue_partition_key="user-42")
```

Since 3.6, resuming re-enqueues the workflow on its own queue (an internal queue if it had none), so that queue's limits apply; it does not bypass the queue (earlier versions started it immediately). `queue_name` / `queue_partition_key` move it instead. `resume_workflows(workflow_ids, ...)` takes the same options.

### Fork

Start a new workflow from a specific step of an existing one:

```python
# Get steps to find the right starting point
steps = DBOS.list_workflow_steps(workflow_id)
for step in steps:
    print(f"Step {step['function_id']}: {step['function_name']}")

# Fork from step 3 (skips steps 1-2, uses their saved results)
new_handle = DBOS.fork_workflow(workflow_id, start_step=3)

# Fork to run on a new application version (useful for patching bugs)
new_handle = DBOS.fork_workflow(
    workflow_id,
    start_step=3,
    application_version="2.0.0"
)
```

Since 3.6, the fork runs on the original workflow's queue and partition unless you pass `queue_name` / `queue_partition_key`.

### Rewind

`DBOS.rewind_workflow` re-executes a workflow from a step **in place, keeping its workflow ID**. Unlike fork, other code that refers to the ID (senders, event/stream readers, idempotency keys) keeps working, and child workflows keep their IDs.

**Incorrect (forking when callers depend on the original ID):**

```python
# The order's workflow ID is "order-123"; forking gives it a new ID,
# so webhooks sending to "order-123" never reach the new execution.
DBOS.fork_workflow("order-123", start_step=3)
```

**Correct (rewind in place):**

```python
# Only terminal workflows (SUCCESS, ERROR, CANCELLED, MAX_RECOVERY_ATTEMPTS_EXCEEDED)
# can be rewound; cancel a running workflow first.
handle = DBOS.rewind_workflow("order-123", start_step=3)
result = handle.get_result()

# Omit start_step to re-run from the beginning; optionally move to a fixed version
handle = DBOS.rewind_workflow("order-123", application_version="2.0.0")
```

Rewinding discards steps with ID >= `start_step`, clears the output/error, restores events to their values before `start_step`, deletes messages consumed at or after `start_step` (and unconsumed ones), and deletes datasource transaction checkpoints at or after `start_step`. Streams are not truncated (new values append; streams closed at or after `start_step` are reopened), and child workflows are not modified. The rewound workflow is re-enqueued on its own queue; `queue_name` / `queue_partition_key` move it to another queue or partition. Use `rewind_workflow_async` in async code.

`client.rewind_workflow` / `client.rewind_workflow_async` take the same arguments but do **not** delete datasource transaction checkpoints, so rewound datasource transactions are not re-executed. For workflows that use datasources, rewind with `DBOS.rewind_workflow` from a DBOS process.

### Recover Another Executor's Workflows

Each workflow is tagged with the executor ID of the process running it, and a launching process recovers only its own `PENDING` workflows. With Conductor, recovery of dead executors is automatic. Without it, give each process a unique, stable `executor_id` (see [lifecycle-config](lifecycle-config.md)); if an executor is gone for good (host failed, scaled down), recover its workflows from any live process:

```python
handles = DBOS.recover_workflows(["executor-1"])  # or await DBOS.recover_workflows_async([...])
```

Each recovered workflow is re-enqueued and resumes from its last completed step on an executor running its application version. Only this application's workflows are recovered, and calling it twice is safe. Not callable from a workflow or step. Requires DBOS Python 3.6+.

Reference: [Workflow Management](https://docs.dbos.dev/python/tutorials/workflow-management)
