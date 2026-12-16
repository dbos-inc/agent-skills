---
title: Follow Workflow Constraints
impact: CRITICAL
impactDescription: Calls that need a workflow fail inside a step, and recovery depends on the workflow body
tags: workflow, constraints, step, rules
---

## Follow Workflow Constraints

A step is a leaf: only its result is recorded. Starting or enqueueing a workflow, `dbos::recv`, `dbos::set_event`, `dbos::patch` and a debouncer's `debounce` inside a step fail with `Error::InsideStep`. Make those calls from the workflow body. Calls like `dbos::send`, `get_event`, `write_stream` and `list_workflows` run plainly inside a step, as part of it, so they happen again if the step is retried. `Client` calls follow the same split: steps of their own in a workflow body, plain calls inside a step. `dbos::load_external_object` is the reverse, and only works inside a step (see [enterprise-external-storage.md](enterprise-external-storage.md)).

**Incorrect (workflow operations inside a step):**

```rust
async fn my_workflow(
    other: WorkflowRef<String, String>,
    input: String,
) -> dbos::Result<String> {
    let data = step("fetch_and_start", || async {
        let data = fetch_data().await?;
        // WRONG: starting a workflow inside a step fails with Error::InsideStep.
        other.start(data.clone()).await?;
        // WRONG: recv and set_event inside a step fail with Error::InsideStep.
        dbos::set_event("status", &"fetched").await?;
        Ok(data)
    })
    .await?;
    Ok(data)
}
```

**Correct (workflow operations from the workflow body):**

```rust
async fn my_workflow(
    other: WorkflowRef<String, String>,
    input: String,
) -> dbos::Result<String> {
    // Steps only do external operations.
    let data = step("fetch_data", fetch_data).await?;
    // Start child workflows, receive messages and set events from the workflow body.
    let handle = other.start(data.clone()).await?;
    let msg: Option<String> = dbos::recv(Some("topic"), Duration::from_secs(60)).await?;
    dbos::set_event("status", &"done").await?;
    handle.result().await
}

fn register(dbos: &DBOS) -> dbos::Result<()> {
    // A WorkflowRef isn't serializable, so it can't be a workflow's input:
    // capture the child's WorkflowRef in the parent's closure instead.
    let other = dbos.register_workflow("other_workflow", other_workflow)?;
    dbos.register_workflow("my_workflow", move |input: String| {
        my_workflow(other.clone(), input)
    })?;
    Ok(())
}
```

- Register every workflow with `register_workflow` before `launch`; register queues and create schedules after it.
- A workflow takes exactly one input; use a struct or tuple for several, `()` for none.
- Do NOT mutate shared state in memory from workflows or steps.
- A panic in a workflow or its step doesn't crash the process: the workflow ends `ERROR` with `Error::WorkflowPanic` and isn't recovered, and the step isn't retried or recorded. After fixing the bug, `rewind` or `fork` the workflow. With `panic = "abort"` the process ends instead, and the workflow is recovered.
- DBOS recovers an interrupted workflow at most 100 times, then sets it `MAX_RECOVERY_ATTEMPTS_EXCEEDED`; `resume` starts it again. To change the limit, register it with `register_workflow_with` and `WorkflowOptions { max_recovery_attempts: Some(10), ..WorkflowOptions::default() }`. `Some(0)` never recovers it, `None` is no limit. Restarts and auto-upgrades that interrupt the workflow count too, so don't set a low limit on a workflow that outlives deployments.
- Outside a workflow, `dbos::step` and `dbos::sleep` run as plain calls; `set_event`, `recv` and `send` fail with `Error::NotInWorkflow`.
- A workflow's future must be `Send + 'static`: don't hold an `Rc`, a `std::sync::MutexGuard`, a `RefCell` borrow or a reference to a local across an `.await` in a workflow body. Clone what the body needs, or use `tokio::sync::Mutex`.
- A workflow's input must be `Serialize + Deserialize`, so it can't be a `WorkflowRef` or other handle: to start a child, capture the child's `WorkflowRef` in the parent's registered closure, as the correct example does.
