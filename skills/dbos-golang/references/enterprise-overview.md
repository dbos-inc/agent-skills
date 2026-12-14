---
title: Install DBOS Enterprise Extensions and Entitle the Application
impact: MEDIUM
impactDescription: Unlocks suspending workflows, sharding, auto-upgrade, retention, and Conductor access
tags: enterprise, dbos-enterprise-go, license, TransactEnterpriseKey, ConductorAPIKey, retention, plan
---

## Install DBOS Enterprise Extensions and Entitle the Application

DBOS Enterprise Extensions add features to the open-source (MIT) DBOS Transact Go module. They ship as a separate module, `go.dbos.dev/dbos-enterprise-go`, under the DBOS Conductor and Enterprise Extensions Software License. Every paid DBOS plan includes them, except sharding, which needs the DBOS Enterprise plan.

| Feature | What it does | Where |
|---------|--------------|-------|
| Conductor access | Connect to DBOS Conductor | [lifecycle-config.md](lifecycle-config.md) |
| Workflow retention | Delete old workflow history automatically | DBOS Console (below) |
| Auto-upgrade | Move workflows from older application versions to the latest | [advanced-patching.md](advanced-patching.md#auto-upgrade) |
| Suspending workflows | Long `Sleep` and `Recv` waits use no memory, goroutines, or queue capacity | [enterprise-suspend.md](enterprise-suspend.md) |
| Sharding | Scale the system database horizontally (DBOS Enterprise plan) | [enterprise-sharding.md](enterprise-sharding.md) |

External storage and workflow archiving are available only in Python and TypeScript.

Add the module at the same minor version as `github.com/dbos-inc/dbos-transact-golang` (upgrade both together), and import it once, anywhere in the program:

```shell
go get go.dbos.dev/dbos-enterprise-go
```

**Incorrect (enterprise feature configured without the import):**

```go
import "github.com/dbos-inc/dbos-transact-golang/dbos"

// NewContext returns an initialization error saying what to add
dbosContext, err := dbos.NewContext(context.Background(), dbos.Config{
    AppName:     "my-app",
    DatabaseURL: os.Getenv("DBOS_SYSTEM_DATABASE_URL"),
    SuspendMode: true,
})
```

**Correct (production: the Conductor API key also unlocks the plan's features):**

```go
import (
    "github.com/dbos-inc/dbos-transact-golang/dbos"
    _ "go.dbos.dev/dbos-enterprise-go"
)

dbosContext, err := dbos.NewContext(context.Background(), dbos.Config{
    AppName:         "my-app",
    DatabaseURL:     os.Getenv("DBOS_SYSTEM_DATABASE_URL"),
    ConductorAPIKey: os.Getenv("DBOS_CONDUCTOR_KEY"),
    ConductorURL:    os.Getenv("DBOS_CONDUCTOR_URL"), // set only for self-hosted Conductor
    SuspendMode:     true,
})
```

**Correct (development and CI, without a Conductor connection):**

```go
dbosContext, err := dbos.NewContext(context.Background(), dbos.Config{
    AppName:               "my-app",
    DatabaseURL:           os.Getenv("DBOS_SYSTEM_DATABASE_URL"),
    TransactEnterpriseKey: os.Getenv("DBOS_TRANSACT_ENTERPRISE_KEY"),
})
```

`TransactEnterpriseKey` is a Conductor API key from the DBOS Console, for development and testing only: the license requires production applications to connect to Conductor. Before using auto-upgrade, sharding, or suspend mode, DBOS checks with Conductor that the organization is entitled to it, using `TransactEnterpriseKey` or, when unset, `ConductorAPIKey`. The check runs in `NewContext` when `AutoUpgrade`, `Sharding`, or `SuspendMode` is set (in `Launch` when workflows only use `WithAutoUpgrade(true)`), and fails with an initialization error for no key, an invalid key, or a plan without the feature. With self-hosted Conductor the check goes to `ConductorURL`; applications in DBOS Cloud skip it.

### Workflow Retention

Retention has no code-side setting. Configure it on the Retention Policy page of the DBOS Console of a Conductor the application is connected to:

- **Time threshold**: keep history only for X hours after a workflow completes.
- **Rows threshold**: keep history only for the X most recently completed workflows. Can be combined with the time threshold.
- **Global timeout**: cancel any workflow not completed X hours after it was created (started or enqueued).

All three are disabled by default. Retention deletes only completed workflows (`SUCCESS`, `ERROR`, `CANCELLED`, `MAX_RECOVERY_ATTEMPTS_EXCEEDED`), never running, enqueued, delayed, or suspended ones. Deleting a workflow also deletes its steps, inputs, outputs, messages, events, and streams. Retention runs in the background, in batches.

On a shared system database ([advanced-shared-database.md](advanced-shared-database.md)), retention applies to the whole database, including other applications' workflows: the most restrictive policy wins, so configure the same policy everywhere. The global timeout applies only to the application that set it. If any application sharing the database archives workflows (Python or TypeScript), retention run by applications without an archive can delete workflows before they are archived.

Reference: [DBOS Enterprise Extensions](https://docs.dbos.dev/enterprise-extensions), [Configuration](https://docs.dbos.dev/golang/reference/configuration#dbos-transact-enterprise), [Workflow Retention](https://docs.dbos.dev/conductor/retention)
