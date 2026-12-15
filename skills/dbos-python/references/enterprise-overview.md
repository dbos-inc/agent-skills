---
title: Install DBOS Enterprise Extensions and Entitle the Application
impact: MEDIUM
impactDescription: Unlocks suspending workflows, external storage, archiving, sharding, auto-upgrade, retention, and Conductor access
tags: enterprise, dbos-enterprise, license, transact_enterprise_key, conductor_key, retention, plan
---

## Install DBOS Enterprise Extensions and Entitle the Application

DBOS Enterprise Extensions add features to the open-source (MIT) `dbos` library. They ship as a separate package, `dbos-enterprise`, under the DBOS Conductor and Enterprise Extensions Software License. Every paid DBOS plan includes them, except sharding, which needs the DBOS Enterprise plan.

| Feature | What it does | Where |
|---------|--------------|-------|
| Conductor access | Connect to DBOS Conductor | [lifecycle-config](lifecycle-config.md) |
| Conductor client | Connect a `DBOSClient` through Conductor instead of the system database | [client-setup](client-setup.md) |
| Workflow retention | Delete old workflow history automatically | DBOS Console (below) |
| Auto-upgrade | Move workflows from older application versions to the latest | [advanced-patching](advanced-patching.md) |
| Suspending workflows | Long sleeps and waits use no memory, threads, or queue capacity | [enterprise-suspend](enterprise-suspend.md) |
| External storage | Keep large objects in S3, checkpoint only references | [enterprise-external-storage](enterprise-external-storage.md) |
| Workflow archiving | Export workflow history to Parquet in object storage | [enterprise-archiving](enterprise-archiving.md) |
| Sharding | Scale the system database horizontally (DBOS Enterprise plan) | [enterprise-sharding](enterprise-sharding.md) |

Install the package as an extra, which pins it to the same version as `dbos`:

```shell
pip install "dbos[enterprise]"
```

**Incorrect (using the development key in production):**

```python
# The license requires production applications to connect to Conductor.
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "transact_enterprise_key": os.environ.get("DBOS_TRANSACT_ENTERPRISE_KEY"),
    "suspend_mode": True,
}
```

**Correct (production: the Conductor API key also unlocks the plan's features):**

```python
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
    "conductor_url": os.environ.get("DBOS_CONDUCTOR_URL"),  # set only for self-hosted Conductor
    "suspend_mode": True,
}
DBOS(config=config)
```

**Correct (development and CI, without a Conductor connection):**

```python
config: DBOSConfig = {
    "name": "my-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "transact_enterprise_key": os.environ.get("DBOS_TRANSACT_ENTERPRISE_KEY"),
}
DBOS(config=config)
```

`transact_enterprise_key` is a Conductor API key from the DBOS Console. With self-hosted Conductor, also set `conductor_url`, so the application's own Conductor checks its entitlements.

### Workflow Retention

Retention has no code-side setting. Configure it on the Retention Policy page of the DBOS Console of a Conductor the application is connected to:

- **Time threshold**: keep history only for X hours after a workflow completes.
- **Rows threshold**: keep history only for the X most recently completed workflows. Can be combined with the time threshold.
- **Global timeout**: cancel any workflow not completed X hours after it was created (started or enqueued).

All three are disabled by default. Retention deletes only completed workflows (`SUCCESS`, `ERROR`, `CANCELLED`, `MAX_RECOVERY_ATTEMPTS_EXCEEDED`), never running, enqueued, delayed, or suspended ones. Deleting a workflow also deletes its steps, inputs, outputs, messages, events, streams, and the external-storage objects it owns. Retention runs in the background, in batches.

- With [archiving](enterprise-archiving.md) configured, retention deletes only archived workflows. It does so only when it runs in a process configured with the archive, so configure the archive in every process.
- On a [shared system database](advanced-shared-database.md), retention applies to the whole database, including other applications' workflows: the most restrictive policy wins, so configure the same policy everywhere. The global timeout applies only to the application that set it.

Reference: [DBOS Enterprise Extensions](https://docs.dbos.dev/enterprise-extensions), [Workflow Retention](https://docs.dbos.dev/conductor/retention)
