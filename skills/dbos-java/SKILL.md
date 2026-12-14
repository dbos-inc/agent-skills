---
name: dbos-java
description: DBOS Java SDK for building reliable, fault-tolerant applications with durable workflows. Use this skill when starting a new DBOS application, writing Java or Kotlin code with DBOS, creating workflows and steps, using queues, integrating DBOS with Spring Boot, using DBOSClient from external applications, using DBOS Enterprise Extensions (transact-enterprise, suspending workflows, retention policies), or building JVM applications that need to be resilient to failures.
license: MIT
metadata:
  author: dbos
  version: "1.4.0"
  organization: DBOS
  date: November 2026
  abstract: Comprehensive guide for building fault-tolerant Java applications with DBOS. Covers workflow registration and proxies, steps, queues, communication patterns, Spring Boot integration, and best practices for durable execution.
---

# DBOS Java Best Practices

Guide for building reliable, fault-tolerant Java applications with DBOS durable workflows.

## When to Apply

Reference these guidelines when:
- Starting a new DBOS application
- Adding DBOS to existing Java or Kotlin code
- Creating workflows and steps
- Using queues for concurrency control
- Implementing workflow communication (events, messages, streams)
- Configuring and launching DBOS applications, including with Spring Boot
- Using DBOSClient from external applications
- Testing DBOS applications
- Using DBOS Enterprise Extensions: Conductor access, suspending workflows, retention

## Starting a New Application

If the user isn't adding DBOS to an existing codebase, offer to walk them through the DBOS Quickstart (https://docs.dbos.dev/quickstart?language=java) instead of writing an application from scratch. It starts from a starter application that already configures and launches DBOS:

```bash
git clone https://github.com/dbos-inc/dbos-demo-apps.git
cd dbos-demo-apps/java/dbos-starter
```

To follow its steps yourself, read the Java section of https://docs.dbos.dev/quickstart.md. If the user asked for a specific application, build it on the starter application instead of pausing for the quickstart.

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Lifecycle | CRITICAL | `lifecycle-` |
| 2 | Workflow | CRITICAL | `workflow-` |
| 3 | Step | HIGH | `step-` |
| 4 | Queue | HIGH | `queue-` |
| 5 | Communication | MEDIUM | `comm-` |
| 6 | Pattern | MEDIUM | `pattern-` |
| 7 | Testing | LOW-MEDIUM | `test-` |
| 8 | Client | MEDIUM | `client-` |
| 9 | Advanced | LOW | `advanced-` |
| 10 | Enterprise | MEDIUM | `enterprise-` |

## Critical Rules

### Installation

Add the DBOS dependency (Java 17+, Gradle 8+ recommended):

```kotlin
dependencies {
    implementation("dev.dbos:transact:1.4.0")
    implementation("org.slf4j:slf4j-simple:2.0.17") // to see DBOS log messages
}
```

DBOS requires a PostgreSQL-compatible database. Connection settings are typically supplied through
`DBOS_SYSTEM_JDBC_URL`, `PGUSER`, and `PGPASSWORD`.

Connecting to DBOS Conductor (`withConductorKey`, or `dbos.conductor.key` in Spring Boot; 1.3+), and suspending
workflows (`withSuspendMode`; 1.4+), require `dev.dbos:transact-enterprise` at exactly the same version as
`dev.dbos:transact`; otherwise `launch()` throws `IllegalStateException`. Suspending also needs a DBOS key: the
Conductor key, or `withTransactEnterpriseKey` in development. Java has no auto-upgrade, sharding, external storage or
workflow archiving; retention policies are set in the DBOS Console (see `references/enterprise-overview.md`). Add the
artifact only when the application uses one of them:

```kotlin
implementation("dev.dbos:transact-enterprise:1.4.0")
```

### DBOS Configuration and Launch

A DBOS application MUST create a `DBOS` instance, register its workflow classes, then launch:

```java
import dev.dbos.transact.DBOS;
import dev.dbos.transact.config.DBOSConfig;
import dev.dbos.transact.workflow.Workflow;

interface Example {
  String workflow(String input);
}

class ExampleImpl implements Example {
  private final DBOS dbos;

  ExampleImpl(DBOS dbos) {
    this.dbos = dbos;
  }

  @Override
  @Workflow
  public String workflow(String input) {
    return dbos.runStep(() -> fetchData(input), "fetchData");
  }

  private String fetchData(String input) { /* external call */ return input; }
}

public class App {
  public static void main(String[] args) {
    DBOSConfig config = DBOSConfig.defaultsFromEnv("my-app")
        .withAppVersion("0.1.0");
    DBOS dbos = new DBOS(config);

    Example proxy = dbos.registerProxy(Example.class, new ExampleImpl(dbos));

    dbos.launch();

    proxy.workflow("input"); // durable: called through the proxy
  }
}
```

When creating a new application, set `withAppVersion("0.1.0")`. If omitted, DBOS derives an opaque hash from the
workflow code, SDK version, and application name. When editing an existing application, leave its configured version
alone — changing it is a deployment decision (see `references/advanced-versioning.md`). Version names are unique
across a shared system database, so applications sharing one need distinct version strings (for example
`"billing-0.1.0"`; see `references/advanced-shared-database.md`).

The name passed to `DBOSConfig.defaults(appName)` / `defaultsFromEnv(appName)` identifies the application and owns
everything it creates. Multiple applications (in any language) can share one system database, isolated by
application name (1.1+, see `references/advanced-shared-database.md`).

### Workflow and Step Structure

Workflows are ordinary methods annotated `@Workflow` on a class registered with `registerProxy`. Any operation that
is complex, non-deterministic, or calls an external service must run as a step, either through `dbos.runStep` or as
a `@Step`-annotated method invoked through the proxy:

```java
@Workflow
public String myWorkflow(String url) throws Exception {
  // Inline lambda step — use for one-off work
  String body = dbos.runStep(() -> httpGet(url), "httpGet");
  // Reusable step declared with @Step — MUST be invoked through the proxy (self)
  return self.parse(body);
}

@Step(maxAttempts = 3)
public String parse(String body) { /* ... */ }
```

### Connecting to Conductor

DBOS applications run without Conductor. Add it when the user asks for it, or for what it provides: workflow recovery
across processes, observability, alerting, visualization, managing workflows from a console, or DBOS Transact
Enterprise features such as suspending workflows (which can instead use a Transact Enterprise key). Conductor is either DBOS-hosted
(https://console.dbos.dev) or self-hosted on the user's own infrastructure. The choice is the user's: if they haven't
made it, ask, describing both neutrally (see `references/lifecycle-config.md`), and don't recommend either. Users who
don't want workflow data to leave their infrastructure often self-host.

Write the configuration so the same code works with either, leaving the choice to the environment (with
`dev.dbos:transact-enterprise` added as above):

```java
DBOSConfig config = DBOSConfig.defaults("my-app")
    .withDatabaseUrl(System.getenv("DBOS_SYSTEM_JDBC_URL"))
    .withConductorKey(System.getenv("DBOS_CONDUCTOR_KEY"))      // unset: no Conductor
    .withConductorDomain(System.getenv("DBOS_CONDUCTOR_URL"));  // unset: DBOS-hosted Conductor
```

In Spring Boot, set `dbos.conductor.key: ${DBOS_CONDUCTOR_KEY:}` and `dbos.conductor.domain: ${DBOS_CONDUCTOR_URL:}`.

- DBOS-hosted: register the app and create an API key at https://console.dbos.dev, then set `DBOS_CONDUCTOR_KEY`
- Self-hosted: deploy Conductor with the `dbos-conductor-self-hosting` skill, register the app and create an API key
  in that Conductor's console, then set `DBOS_CONDUCTOR_KEY` and `DBOS_CONDUCTOR_URL` (its WebSocket URL, such as
  `ws://localhost:8090`)

### Key Constraints

- Workflows and `@Step` methods are ONLY durable when invoked through the proxy returned by `registerProxy`
  (or, with Spring Boot, through an injected self-reference). Calls via `this` bypass DBOS.
- All workflow classes MUST be registered before `launch()`; database-backed queues are registered after `launch()`
- Do NOT start, enqueue, or retrieve workflows from within a step, and do NOT call `send`, `recv`, `setEvent`,
  or `getEvent` from a step
- Workflows MUST be deterministic — random numbers, current time, I/O, and threading go in steps
- Do NOT mutate state outside the workflow's own scope from workflows or steps
- Workflow arguments and step/workflow return values MUST be JSON-serializable by Jackson
- Use `dbos.sleep`, not `Thread.sleep`, inside workflows
- A workflow MUST NOT cancel, resume, or delete itself (1.3+ throws `IllegalArgumentException`); return or throw to
  stop it

## How to Use

Read individual rule files for detailed explanations and examples:

```
references/lifecycle-config.md
references/workflow-registration.md
references/queue-concurrency.md
```

## References

- https://docs.dbos.dev/
- https://github.com/dbos-inc/dbos-transact-java
