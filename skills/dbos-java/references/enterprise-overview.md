---
title: Install DBOS Enterprise Extensions and Entitle the Application
impact: MEDIUM
impactDescription: Unlocks Conductor access, suspending workflows, and workflow retention in Java
tags: enterprise, transact-enterprise, license, withTransactEnterpriseKey, withConductorKey, retention, plan, suspend
---

## Install DBOS Enterprise Extensions and Entitle the Application

DBOS Enterprise Extensions add features to the open-source (MIT) DBOS Transact library. In Java they ship as the
`dev.dbos:transact-enterprise` artifact, under the DBOS Conductor and Enterprise Extensions Software License, and every
paid DBOS plan includes them. Java supports three of the features:

| Feature | What it does | Where |
|---------|--------------|-------|
| Conductor access | Connect to DBOS Conductor (1.3+) | [lifecycle-config.md](lifecycle-config.md) |
| Suspending workflows | Long `sleep` and `recv` waits use no memory, threads, or queue capacity (1.4+) | [pattern-sleep.md](pattern-sleep.md), [comm-messages.md](comm-messages.md) |
| Workflow retention | Delete old workflow history automatically | DBOS Console (below) |

Auto-upgrade and sharding are available in Python, TypeScript, and Go; external storage and workflow archiving in
Python and TypeScript. They are not available in Java.

Add the artifact at exactly the same version as `dev.dbos:transact`; DBOS loads it automatically, with no code change.
Add it only when the application uses one of these features:

```kotlin
dependencies {
    implementation("dev.dbos:transact:1.4.0")
    implementation("dev.dbos:transact-enterprise:1.4.0")
}
```

```xml
<dependency>
    <groupId>dev.dbos</groupId>
    <artifactId>transact-enterprise</artifactId>
    <version>1.4.0</version>
</dependency>
```

**Incorrect (using the development key in production):**

```java
// The license requires production applications to connect to Conductor.
DBOSConfig config = DBOSConfig.defaults("my-app")
    .withDatabaseUrl(System.getenv("DBOS_SYSTEM_JDBC_URL"))
    .withTransactEnterpriseKey(System.getenv("DBOS_TRANSACT_ENTERPRISE_KEY"))
    .withSuspendMode(true);
```

**Correct (production: the Conductor key also unlocks the plan's features):**

```java
DBOSConfig config = DBOSConfig.defaults("my-app")
    .withDatabaseUrl(System.getenv("DBOS_SYSTEM_JDBC_URL"))
    .withConductorKey(System.getenv("DBOS_CONDUCTOR_KEY"))
    .withConductorDomain(System.getenv("DBOS_CONDUCTOR_URL")) // set only for self-hosted Conductor
    .withSuspendMode(true);
```

**Correct (development and CI, without a Conductor connection):**

```java
DBOSConfig config = DBOSConfig.defaults("my-app")
    .withDatabaseUrl(System.getenv("DBOS_SYSTEM_JDBC_URL"))
    .withTransactEnterpriseKey(System.getenv("DBOS_TRANSACT_ENTERPRISE_KEY"));
```

With the Spring Boot starter, set the `dbos.transact-enterprise-key` property. The enterprise key is a Conductor API
key from the DBOS Console. DBOS Java checks entitlements from 1.4 on: with suspend mode on and no key, `launch()` throws
`IllegalStateException`, unless the application runs on DBOS Cloud or connects to a self-hosted Conductor (set with
`withConductorDomain`) that grants it without one.

### Workflow Retention

Retention has no code-side setting. Configure it on the Retention Policy page of the DBOS Console of a Conductor the
application is connected to:

- **Time threshold**: keep history only for X hours after a workflow completes.
- **Rows threshold**: keep history only for the X most recently completed workflows. Can be combined with the time
  threshold.
- **Global timeout**: cancel any workflow not completed X hours after it was created (started or enqueued).

All three are disabled by default. Retention deletes only completed workflows (`SUCCESS`, `ERROR`, `CANCELLED`,
`MAX_RECOVERY_ATTEMPTS_EXCEEDED`), never running, enqueued, delayed, or suspended ones. Deleting a workflow also deletes
its steps, inputs, outputs, messages, events, and streams. Retention runs in the background, in batches.

On a shared system database ([advanced-shared-database.md](advanced-shared-database.md)), retention applies to the
whole database, including other applications' workflows: the most restrictive policy wins, so configure the same policy
everywhere. The global timeout applies only to the application that set it. If any application sharing the database
archives workflows (Python or TypeScript), retention run by applications without an archive can delete workflows before
they are archived.

Reference: [DBOS Enterprise Extensions](https://docs.dbos.dev/enterprise-extensions),
[Suspending Workflows](https://docs.dbos.dev/java/tutorials/workflow-tutorial#suspending-workflows),
[Workflow Retention](https://docs.dbos.dev/conductor/retention)
