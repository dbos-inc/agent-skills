---
title: Install DBOS Enterprise Extensions and Entitle the Application
impact: MEDIUM
impactDescription: Unlocks suspending workflows, external storage, archiving, sharding, auto-upgrade, retention, and Conductor access
tags: enterprise, dbos-enterprise, license, transactEnterpriseKey, conductorKey, retention, plan
---

## Install DBOS Enterprise Extensions and Entitle the Application

DBOS Enterprise Extensions add features to the open-source (MIT) `@dbos-inc/dbos-sdk`. They ship as a separate package, `@dbos-inc/dbos-enterprise`, under the DBOS Conductor and Enterprise Extensions Software License. Every paid DBOS plan includes them, except sharding, which needs the DBOS Enterprise plan.

| Feature | What it does | Where |
|---------|--------------|-------|
| Conductor access | Connect to DBOS Conductor | `lifecycle-config.md` |
| Conductor client | Connect a `DBOSClient` through Conductor instead of the system database | `client-setup.md` |
| Workflow retention | Delete old workflow history automatically | DBOS Console (below) |
| Auto-upgrade | Move workflows from older application versions to the latest | `advanced-patching.md` |
| Suspending workflows | Long sleeps and waits use no memory or queue capacity | `enterprise-suspend.md` |
| External storage | Keep large objects in S3, checkpoint only references | `enterprise-external-storage.md` |
| Workflow archiving | Export workflow history to Parquet in object storage | `enterprise-archiving.md` |
| Sharding | Scale the system database horizontally (DBOS Enterprise plan) | `enterprise-sharding.md` |

Install the package at the same minor version as `@dbos-inc/dbos-sdk`, and upgrade the two together:

```shell
npm install @dbos-inc/dbos-enterprise
```

**Incorrect (using the development key in production):**

```typescript
// The license requires production applications to connect to Conductor.
DBOS.setConfig({
  name: "my-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  transactEnterpriseKey: process.env.DBOS_TRANSACT_ENTERPRISE_KEY,
  suspendMode: true,
});
await DBOS.launch();
```

**Correct (production: the Conductor API key, passed to `DBOS.launch`, also unlocks the plan's features):**

```typescript
DBOS.setConfig({
  name: "my-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  suspendMode: true,
});
await DBOS.launch({
  conductorKey: process.env.DBOS_CONDUCTOR_KEY,
  conductorURL: process.env.DBOS_CONDUCTOR_URL, // set only for self-hosted Conductor
});
```

**Correct (development and CI, without a Conductor connection):**

```typescript
DBOS.setConfig({
  name: "my-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  transactEnterpriseKey: process.env.DBOS_TRANSACT_ENTERPRISE_KEY,
});
await DBOS.launch();
```

`transactEnterpriseKey` is a Conductor API key from the DBOS Console. With self-hosted Conductor, also set `conductorURL`, so the application's own Conductor checks its entitlements. A missing package, key, or entitlement makes `DBOS.launch` throw `DBOSInitializationError`.

### Workflow Retention

Retention has no code-side setting. Configure it on the Retention Policy page of the DBOS Console of a Conductor the application is connected to:

- **Time threshold**: keep history only for X hours after a workflow completes.
- **Rows threshold**: keep history only for the X most recently completed workflows. Can be combined with the time threshold.
- **Global timeout**: cancel any workflow not completed X hours after it was created (started or enqueued).

All three are disabled by default. Retention deletes only completed workflows (`SUCCESS`, `ERROR`, `CANCELLED`, `MAX_RECOVERY_ATTEMPTS_EXCEEDED`), never running, enqueued, delayed, or suspended ones. Deleting a workflow also deletes its steps, inputs, outputs, messages, events, streams, and the external-storage objects it owns. Retention runs in the background, in batches.

- With [archiving](enterprise-archiving.md) configured, retention deletes only archived workflows. It does so only when it runs in a process configured with the archive, so configure the archive in every process.
- On a shared system database (`advanced-shared-database.md`), retention applies to the whole database, including other applications' workflows: the most restrictive policy wins, so configure the same policy everywhere. The global timeout applies only to the application that set it.

Reference: [DBOS Enterprise Extensions](https://docs.dbos.dev/enterprise-extensions), [Workflow Retention](https://docs.dbos.dev/conductor/retention)
