---
title: Configure and Launch DBOS Properly
impact: CRITICAL
impactDescription: An application that registers late or has no version cannot launch or recover
tags: lifecycle, config, launch, shutdown, conductor, conductor_key, alerts, upgrade
---

## Configure and Launch DBOS Properly

Create a `DBOS` instance from a `Config`, register every workflow, then call `launch`. An application version is required: DBOS for Rust doesn't compute one, so set `config.app_version` (or `DBOS__APPVERSION`) or `launch` fails. `Config::from_env(app_name)` reads the system database URL from `DBOS_SYSTEM_DATABASE_URL`. DBOS logs through `tracing`, so install a subscriber to see its logs.

**Incorrect (registering after launch, no version):**

```rust
async fn my_workflow(_: ()) -> dbos::Result<String> {
    Ok("done".to_owned())
}

#[tokio::main]
async fn main() -> dbos::Result<()> {
    // No app_version: launch fails unless DBOS__APPVERSION is set.
    let dbos = DBOS::new(Config::from_env("my-app"));
    dbos.launch().await?;
    // Registered after launch: refused with Error::AlreadyLaunched.
    let workflow = dbos.register_workflow("my_workflow", my_workflow)?;
    workflow.run(()).await?;
    Ok(())
}
```

**Correct (register, then launch, with a version):**

```rust
async fn my_workflow(_: ()) -> dbos::Result<String> {
    Ok("done".to_owned())
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    tracing_subscriber::fmt::init();

    // Reads the system database URL from DBOS_SYSTEM_DATABASE_URL.
    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    let dbos = DBOS::new(config);

    // Register every workflow before launch.
    let workflow = dbos.register_workflow("my_workflow", my_workflow)?;
    dbos.launch().await?;

    let result = workflow.run(()).await?;
    println!("{result}");

    dbos.shutdown().await;
    Ok(())
}
```

When creating a new application, set `app_version` to `"0.1.0"` or `env!("CARGO_PKG_VERSION")`. When editing an existing application, leave its version alone: changing it is a deployment decision (see `advanced-application-versions.md`).

`DBOS` is cheap to clone (an `Arc` inside); clone it into application state such as an Axum router's. `launch` recovers the workflows a previous run of this executor left `PENDING`; with Conductor configured, Conductor drives recovery instead. `shutdown` stops the workflows running in the process without failing them, so they are recovered on the next launch; `shutdown_with(ShutdownOptions { workflow_completion_timeout, .. })` waits for them first.

Other `Config` fields: `executor_id` (default `DBOS__VMID`, then `"local"`), `max_connections` (10; at least 3, or 2 with `use_listen_notify` off, and 2 more than that with Conductor), `schema` (`"dbos"`), `migrate` (true; set false when a deployment step migrates the database), `serializer`, `use_listen_notify` (true), `listen_queues` (`None`: all queues), `polling_concurrency`, `outcome_poll_interval`, `notification_coalesce`, `idle_transaction_timeout` and `scheduler_polling_interval`. For Conductor and DBOS Enterprise Extensions: `enterprise`, `conductor_key`, `conductor_url`, `conductor_executor_metadata`, `conductor_metadata_only_mode`, `transact_enterprise_key`, `auto_upgrade`, `auto_upgrade_interval`, `auto_upgrade_grace_period`, `suspend_mode` and `external_stores` (see [enterprise-overview.md](enterprise-overview.md)).

DBOS for Rust does not support DBOS Cloud.

### Connecting to Conductor

Conductor runs in one of two places. Which one is the user's choice: if they haven't said, ask, presenting both as below, and don't recommend either.

| | DBOS-hosted | Self-hosted |
|---|---|---|
| Who runs it | DBOS, at https://console.dbos.dev | The user, on their own infrastructure (see the `dbos-conductor-self-hosting` skill) |
| Setup | Register the app and create an API key in the DBOS Console | Deploy Conductor, then register the app and create an API key in its console |
| Configuration | `conductor_key` | `conductor_key` and `conductor_url` |
| Workflow data | Workflow metadata goes to DBOS. Workflow data such as inputs and outputs is also sent, for display in the console, unless metadata-only mode is on (`conductor_metadata_only_mode`; DBOS Teams plan or above). Conductor never stores application data or connects to the app's database | Stays on the user's infrastructure |

Either way, add the `dbos-enterprise` crate at exactly the same version as `dbos`, and register it in the `Config`. DBOS for Rust doesn't read the key or URL from the environment, so pass them. With `DBOS_CONDUCTOR_KEY` unset, this application runs without Conductor; with `DBOS_CONDUCTOR_URL` unset, it connects to DBOS-hosted Conductor:

```rust
fn conductor_config() -> Config {
    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    config.conductor_key = std::env::var("DBOS_CONDUCTOR_KEY").ok();
    config.conductor_url = std::env::var("DBOS_CONDUCTOR_URL").ok();
    config.enterprise = Some(dbos_enterprise::enterprise());
    // Never send workflow data to Conductor:
    // config.conductor_metadata_only_mode = true;
    config
}
```

With a key set:

- The application name must be the registered one: 3 to 256 lowercase letters, digits, dashes and underscores.
- Each launch gets a new executor ID, replacing a configured one, and `launch` recovers nothing itself: Conductor recovers the workflows of executors that stop.
- An unreachable Conductor doesn't stop the application, which keeps running and reconnecting. A missing `enterprise` line does: `launch` fails with `Error::Config`.

For a self-hosted Conductor, `conductor_url` is its WebSocket URL: `ws://localhost:8090/` for a local trial, or the `wss://` URL of its TLS proxy in production. The key comes from that Conductor's console, not https://console.dbos.dev.

Reference: [Connecting to Conductor](https://docs.dbos.dev/conductor/overview?language=rust#connecting-to-conductor)

### Alert Handler

Receive alerts from Conductor with a handler set before `launch`. Without one, DBOS logs them:

```rust
fn handle_alerts(dbos: &DBOS) -> dbos::Result<()> {
    dbos.set_alert_handler(|alert: dbos::Alert| async move {
        tracing::warn!(name = %alert.name, metadata = ?alert.metadata, "{}", alert.message);
        Ok(())
    })
}
```

Alerts run one at a time, so keep the handler short. Don't capture the `DBOS` instance in it: to do more work, capture a `WorkflowRef` and start that workflow.

### Upgrading to 0.7

Code changes:

- The `WorkflowStatus` enum is now `WorkflowState`, and `WorkflowRecord` is now `WorkflowStatus`. Rename in that order. Both are at the crate root, and `WorkflowState` isn't `Copy`.
- `handle.status().await?` returns the workflow's row: its state is `handle.status().await?.status`.
- A client's database settings (`max_connections`, `schema`, ...) move from `ClientConfig` to `ClientDatabase`, in `ClientConfig::connection` (see [client-setup.md](client-setup.md)).
- End a `Config` literal with `..Config::from_env(..)` or `..Config::new(..)`, and a `WorkflowOptions` literal with `..WorkflowOptions::default()`: both have new fields.
- `launch` and `Client::connect` refuse a `max_connections` below the minimum (above).
- These now end a workflow `ERROR`, where 0.6 left it `PENDING` to be recovered again: a recovery that finds different steps from those recorded, a panic in the workflow or a step (`Error::WorkflowPanic`), and a returned database failure other than a lost connection or a conflict. Fix the cause, then `rewind` or `fork` the workflow.
- Awaiting a workflow that panicked returns `Error::WorkflowPanic`, instead of panicking in the awaiting task.

Upgrading a fleet:

- If a workflow body calls `handle.status()` or a `Client`, give the 0.7 release a new `app_version`, and keep 0.6 executors running until their workflows finish. Those calls now take step IDs, so a workflow started on 0.6 ends `ERROR` if 0.7 recovers it.
- The first 0.7 executor to launch migrates the system database, and 0.6 executors keep working on it. With `migrate: false`, migrate it first. Upgrade clients after that: a 0.7 `Client` never migrates, and refuses an older schema.
- 0.6 takes no lock when claiming from a queue, so a queue that 0.6 also serves can briefly exceed its limits.
- Don't turn on `suspend_mode` until no 0.6 executor or client uses the system database: 0.6 can't read a suspended workflow's row.
- Leave `auto_upgrade` off while 0.6 executors are finishing workflows that make the calls above: it would move those workflows to 0.7.
