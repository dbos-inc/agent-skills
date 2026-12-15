---
title: Suspend Workflows During Long Waits
impact: MEDIUM
impactDescription: Long waits use no memory or queue capacity until they end
tags: enterprise, suspend, suspend_mode, sleep_suspend, recv_suspend, result_suspend, select_workflow_suspend, WorkflowSuspended
---

## Suspend Workflows During Long Waits

A workflow waiting in `dbos::sleep`, `dbos::recv` or a handle's `result()` normally stays in memory. With suspension, a DBOS Enterprise Extensions feature, its execution ends and its status becomes `SUSPENDED`. When the wait ends, DBOS puts it back on the queue it was on (or an internal queue if it had none), and it continues from its last completed step, as after a crash. Use it when an application has many workflows with long waits.

Turn on `suspend_mode` on every executor (it needs the `dbos-enterprise` crate and an entitled key, see [enterprise-overview.md](enterprise-overview.md)):

```rust
fn suspend_config() -> Config {
    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    config.conductor_key = std::env::var("DBOS_CONDUCTOR_KEY").ok();
    config.enterprise = Some(dbos_enterprise::enterprise());
    config.suspend_mode = true;
    config
}
```

Then use the suspending form of the wait, from the workflow body only:

| Waits in memory | Suspends |
|---|---|
| `dbos::sleep(duration)` | `dbos::sleep_suspend(duration)` |
| `dbos::recv(topic, timeout)` | `dbos::recv_suspend(topic, timeout)` |
| `handle.result()` | `handle.result_suspend()` |
| `dbos::select_workflow(&ids)` | `dbos::select_workflow_suspend(&ids)` |

To suspend, the call fails with `Error::WorkflowSuspended`, which the workflow **must return**. Use `?`.

**Incorrect (swallowing the suspension):**

```rust
async fn send_reminder(user: String) -> dbos::Result<()> {
    // WRONG: the error is how the workflow suspends. Ignoring it carries on
    // instead of returning.
    if let Err(error) = dbos::sleep_suspend::<dbos::EngineOnly>(THIRTY_DAYS).await {
        tracing::warn!(%error, "sleep failed");
    }
    step("send_email", || send_email(user.clone())).await
}
```

**Correct (`?` on the suspending call):**

```rust
async fn send_reminder(user: String) -> dbos::Result<()> {
    // Suspended for 30 days, then sends the reminder.
    dbos::sleep_suspend(THIRTY_DAYS).await?;
    step("send_email", || send_email(user.clone())).await
}
```

**Correct (suspended while waiting for a message, and for a child workflow):**

```rust
async fn approval(
    fulfill: WorkflowRef<String, String>,
    order: String,
) -> dbos::Result<String> {
    let week = Duration::from_secs(7 * 24 * 60 * 60);
    let decision: Option<String> = dbos::recv_suspend(Some("approval"), week).await?;
    if decision.as_deref() != Some("approved") {
        return Ok("rejected".to_owned());
    }
    let handle = fulfill.start(order).await?;
    handle.result_suspend().await
}
```

### Behavior

- **Await each suspending call on its own.** `select_step!` refuses them at compile time; don't put them in a join. To wait for the first of several workflows, use `select_workflow_suspend`.
- **Short waits stay in memory**: a sleep with a second or less left, a `recv_suspend` whose message has already arrived, a wait for a workflow that has already finished.
- **Queue limits apply on waking.** A suspended workflow doesn't count against its queue's concurrency limits, and waits for capacity like any other enqueued workflow when it wakes.
- **Workflow timeouts and cancellation still apply** while a workflow is suspended.
- Code before a suspending call runs again when the workflow wakes, as in recovery, so it must be deterministic and keep its side effects in steps (see [workflow-determinism.md](workflow-determinism.md)).
- A suspending call and its plain form record the same step, so an application can change one to the other without a patch.
- Without `suspend_mode`, the suspending calls fail with `Error::Config`. Before turning it off, change them back to the plain forms, or workflows that reach one end `ERROR`.
- `result_suspend` doesn't work on a `Client`'s handle (`Error::InvalidArgument`).
- Don't delete a workflow that a suspended one is waiting for: the waiter isn't woken.
- Every process that uses the system database must know the `SUSPENDED` status: DBOS Rust 0.7, Python 3.5.0, TypeScript 5.5, or Java 1.4 or later.

Reference: [Suspending Workflows](https://docs.dbos.dev/rust/tutorials/workflow-tutorial#suspending-workflows)
