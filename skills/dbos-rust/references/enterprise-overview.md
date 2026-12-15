---
title: Install DBOS Enterprise Extensions and Entitle the Application
impact: MEDIUM
impactDescription: Unlocks Conductor access, suspending workflows, external storage, auto-upgrade and retention
tags: enterprise, dbos-enterprise, license, transact_enterprise_key, conductor_key, retention, plan
---

## Install DBOS Enterprise Extensions and Entitle the Application

DBOS Enterprise Extensions add features to the open-source (MIT) `dbos` crate. They ship as a separate crate, `dbos-enterprise`, under the DBOS Conductor and Enterprise Extensions Software License. Every paid DBOS plan includes them.

| Feature | What it does | Where |
|---------|--------------|-------|
| Conductor access | Connect an application or a `Client` to DBOS Conductor | [lifecycle-config.md](lifecycle-config.md), [client-setup.md](client-setup.md) |
| Workflow retention | Delete old workflow history automatically | DBOS Console (below) |
| Auto-upgrade | Move workflows from older application versions to the latest | [advanced-patching.md](advanced-patching.md#auto-upgrade) |
| Suspending workflows | Long waits use no memory or queue capacity | [enterprise-suspend.md](enterprise-suspend.md) |
| External storage | Keep large objects in a store such as Amazon S3 | [enterprise-external-storage.md](enterprise-external-storage.md) |

Sharding and workflow archiving aren't available in Rust.

Add the crate at exactly the same version as `dbos`, and upgrade both together:

```shell
cargo add dbos-enterprise
```

Adding the dependency isn't enough: register it in the `Config`.

**Incorrect (an enterprise feature without the crate registered):**

```rust
fn config_bad() -> Config {
    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    config.conductor_key = std::env::var("DBOS_CONDUCTOR_KEY").ok();
    // WRONG: no `enterprise`, so launch fails with Error::Config.
    config.suspend_mode = true;
    config
}
```

**Correct (production: the Conductor API key also unlocks the plan's features):**

```rust
fn production_config() -> Config {
    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    config.conductor_key = std::env::var("DBOS_CONDUCTOR_KEY").ok();
    // Set only for self-hosted Conductor.
    config.conductor_url = std::env::var("DBOS_CONDUCTOR_URL").ok();
    config.enterprise = Some(dbos_enterprise::enterprise());
    config.suspend_mode = true;
    config
}
```

**Correct (development and CI, without a Conductor connection):**

```rust
fn development_config() -> Config {
    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    config.transact_enterprise_key = std::env::var("DBOS_TRANSACT_ENTERPRISE_KEY").ok();
    config.enterprise = Some(dbos_enterprise::enterprise());
    config.suspend_mode = true;
    config
}
```

DBOS reads none of these variables itself: the application passes them.

`transact_enterprise_key` is a Conductor API key, for development and testing only: the license requires production applications to connect to Conductor. When auto-upgrade, suspend mode or external storage is configured, `launch` checks with Conductor that the organization is entitled to it, using `transact_enterprise_key` or, when unset, `conductor_key`. With self-hosted Conductor the check goes to `conductor_url`. `launch` fails with `Error::Config` without a key, and with `Error::Entitlement` for an invalid key or a plan without the feature.

If Cargo can't resolve the versions, or the compiler reports "expected `dbos::Enterprise`, found `dbos::Enterprise`", the two crates' versions differ: set both to the same one.

### Workflow Retention

Retention has no code-side setting. Configure it on the Retention Policy page of the console of a Conductor the application is connected to:

- **Time threshold**: keep history only for X hours after a workflow completes.
- **Rows threshold**: keep history only for the X most recently completed workflows. Can be combined with the time threshold.
- **Global timeout**: cancel any workflow not completed X hours after it was created (started or enqueued).

All three are disabled by default. Retention deletes only completed workflows (`SUCCESS`, `ERROR`, `CANCELLED`, `MAX_RECOVERY_ATTEMPTS_EXCEEDED`), with their steps, inputs, outputs, messages, events and streams. It also deletes the external storage objects of workflows that no longer exist.

On a shared system database ([advanced-shared-database.md](advanced-shared-database.md)), retention applies to the whole database, including other applications' workflows: the most restrictive policy wins, so configure the same policy everywhere. The global timeout applies only to the application that set it.

Reference: [DBOS Enterprise Extensions](https://docs.dbos.dev/enterprise-extensions), [Configuration](https://docs.dbos.dev/rust/reference/configuration), [Workflow Retention](https://docs.dbos.dev/conductor/retention)
