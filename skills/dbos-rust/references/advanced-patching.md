---
title: Use Patching for Safe Workflow Upgrades
impact: LOW
impactDescription: An unpatched change to a workflow's steps breaks recovery of in-flight executions
tags: advanced, patch, deprecate_patch, upgrade
---

## Use Patching for Safe Workflow Upgrades

With a pinned app version, branch new code on `dbos::patch(name)`: `true` for executions that take the new code, `false` for those already past this point. When no old execution can run, replace it with `dbos::deprecate_patch(name)` and keep only the new path; later remove it. Call both from the workflow body only, and await each on its own: if another call takes its position between the patch being built and awaited (for example, a call built after it and awaited first, as in a `join!`), it fails with `Error::PatchNondeterminism`.

Patching protects old executions from new code, not the reverse: a process still running the old code that dequeues or recovers a workflow the new code patched finds the patch marker where it expects its own step and ends it `ERROR` with `UnexpectedStep`. Stop every process running the old code before starting the new code, rather than rolling it out alongside them; if old and new code must run side by side, give each deployment its own application version instead of patching.

**Incorrect (changing steps in place):**

```rust
// Deployed while executions of the old code may still recover:
async fn workflow(_: ()) -> dbos::Result<String> {
    // WRONG: foo was replaced by baz in place. A recovered execution that recorded
    // foo at this position is refused with UnexpectedStep and ends ERROR.
    let a = step("baz", baz).await?;
    let b = step("bar", bar).await?;
    Ok(a + &b)
}
```

**Correct (a patch):**

```rust
async fn workflow(_: ()) -> dbos::Result<String> {
    let a = if dbos::patch("use-baz").await? {
        // New workflows take the new code.
        step("baz", baz).await?
    } else {
        // Workflows that already ran past this point take the old code.
        step("foo", foo).await?
    };
    let b = step("bar", bar).await?;
    Ok(a + &b)
}
```

Then:

```rust
async fn workflow(_: ()) -> dbos::Result<String> {
    dbos::deprecate_patch("use-baz").await?;
    let a = step("baz", baz).await?;
    let b = step("bar", bar).await?;
    Ok(a + &b)
}
```

### Auto-Upgrade

A workflow normally stays on the application version that started it. With auto-upgrade, a DBOS Enterprise Extensions feature, workflows left on older versions move to the latest one, where they continue from their last completed step. Turn it on only if every change to those workflows' steps is patched: an unpatched workflow ends `ERROR` when it moves.

```rust
fn auto_upgrade_config() -> Config {
    let mut config = Config::from_env("my-app");
    // A new version for every release.
    config.app_version = Some(env!("CARGO_PKG_VERSION").to_owned());
    config.conductor_key = std::env::var("DBOS_CONDUCTOR_KEY").ok();
    config.enterprise = Some(dbos_enterprise::enterprise());
    // Upgrade every workflow that doesn't opt out.
    config.auto_upgrade = true;
    // Leave PENDING workflows time to finish on the old version's executors.
    config.auto_upgrade_grace_period = Duration::from_secs(30 * 60);
    config
}
```

Override it for one workflow when registering it:

```rust
fn register_unpatched(dbos: &DBOS) -> dbos::Result<()> {
    let options = WorkflowOptions {
        auto_upgrade: Some(false),
        ..WorkflowOptions::default()
    };
    dbos.register_workflow_with("unpatched_workflow", options, workflow)?;
    Ok(())
}
```

- An executor of the latest version looks for older workflows every `auto_upgrade_interval` (30 seconds by default).
- `ENQUEUED`, `DELAYED` and `SUSPENDED` workflows move at once. `PENDING` ones move after `auto_upgrade_grace_period` (zero by default), even if an old executor is still running them: retire the old executors, or allow them time to finish.
- It needs the `dbos-enterprise` crate and an entitled key (see [enterprise-overview.md](enterprise-overview.md)).

Reference: [Auto-Upgrading Workflows](https://docs.dbos.dev/rust/tutorials/upgrading-workflows#auto-upgrading-workflows)
