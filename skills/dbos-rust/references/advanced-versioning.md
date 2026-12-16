---
title: Use Versioning for Blue-Green Deployments
impact: LOW
impactDescription: Retiring old executors before their workflows finish strands those workflows
tags: advanced, versioning, blue-green, deploy
---

## Use Versioning for Blue-Green Deployments

Give each release its own `app_version`, keep old executors running until their version's workflows finish (check with `list_workflows` filtered by `app_versions` and status), then retire them.

**Incorrect (replacing every executor at once):**

```rust
// WRONG: every deploy reuses the version and replaces every executor at once,
// so in-flight workflows replay on code that may have changed their steps.
let config = Config {
    app_version: Some("1.0.0".to_owned()),
    ..Config::from_env("my-app")
};
```

**Correct (a per-release version, and a drain check):**

```rust
fn release_config() -> Config {
    Config {
        // A new version for every release; recovery only resumes workflows of the running version.
        app_version: Some(env!("CARGO_PKG_VERSION").to_owned()),
        ..Config::from_env("my-app")
    }
}

async fn old_version_drained(dbos: &DBOS, old_version: &str) -> dbos::Result<bool> {
    use dbos::{WorkflowFilter, WorkflowState};
    let filter = WorkflowFilter {
        app_versions: vec![old_version],
        // Pending, enqueued, delayed and suspended.
        status: WorkflowState::ACTIVE.to_vec(),
        limit: Some(1),
        ..WorkflowFilter::default()
    };
    Ok(dbos.list_workflows(&filter).await?.is_empty())
}
```

Instead of waiting for old workflows to finish, [auto-upgrade](advanced-patching.md#auto-upgrade) can move them to the latest version, if every change to their steps is patched.
