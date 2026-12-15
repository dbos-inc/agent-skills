---
title: Suspend Workflows During Long Waits
impact: MEDIUM
impactDescription: Long sleeps and waits for messages use no memory, goroutines, or queue capacity until they wake
tags: enterprise, suspend, SuspendMode, WithSleepSuspend, WithRecvSuspend, ErrWorkflowSuspended, sleep, recv
---

## Suspend Workflows During Long Waits

A workflow waiting in `dbos.Sleep` or `dbos.Recv` normally stays in memory. With suspension, a DBOS Enterprise Extensions feature, the workflow's execution exits and its status becomes `SUSPENDED`. When the wait ends, DBOS returns it to the queue it was running on (or an internal queue if it wasn't enqueued), and it resumes from its last completed step, as after a crash. Use it when an application has many workflows with long waits.

Enable it with `SuspendMode` (requires the `go.dbos.dev/dbos-enterprise-go` import and an entitled key, see [enterprise-overview.md](enterprise-overview.md)), then pass `dbos.WithSleepSuspend()` to `Sleep` or `dbos.WithRecvSuspend()` to `Recv`. Without `SuspendMode`, those options make the call return an error matching `dbos.ErrInvalidOption`.

```go
dbosContext, err := dbos.NewContext(context.Background(), dbos.Config{
    AppName:         "my-app",
    DatabaseURL:     os.Getenv("DBOS_SYSTEM_DATABASE_URL"),
    ConductorAPIKey: os.Getenv("DBOS_CONDUCTOR_KEY"),
    SuspendMode:     true,
})
```

When the workflow suspends, `Sleep` or `Recv` returns an error matching `dbos.ErrWorkflowSuspended`, which the workflow function **must return**, as is or wrapped with `%w`. DBOS recognizes it with `errors.Is` and ends the execution without recording an outcome.

**Incorrect (swallowing the suspension error):**

```go
func sendReminder(ctx dbos.Context, user string) (string, error) {
    if _, err := dbos.Sleep(ctx, 30*24*time.Hour, dbos.WithSleepSuspend()); err != nil {
        slog.Warn("sleep failed", "error", err) // and carries on
    }
    return dbos.RunAsStep(ctx, func(stepCtx context.Context) (string, error) {
        return sendEmail(stepCtx, user)
    })
}
```

**Correct (return the error):**

```go
func sendReminder(ctx dbos.Context, user string) (string, error) {
    // Sleep suspended for 30 days, then send the reminder
    if _, err := dbos.Sleep(ctx, 30*24*time.Hour, dbos.WithSleepSuspend()); err != nil {
        return "", err // includes dbos.ErrWorkflowSuspended
    }
    return dbos.RunAsStep(ctx, func(stepCtx context.Context) (string, error) {
        return sendEmail(stepCtx, user)
    })
}
```

**Correct (suspended while waiting for a message):**

```go
func approvalWorkflow(ctx dbos.Context, request string) (string, error) {
    message, err := dbos.Recv[string](ctx, "approval", 7*24*time.Hour, dbos.WithRecvSuspend())
    if err != nil {
        return "", fmt.Errorf("waiting for approval: %w", err) // %w keeps ErrWorkflowSuspended
    }
    return message, nil
}
```

`Recv` with `WithRecvSuspend` suspends until a message arrives on the topic or the timeout expires; on resume, `Recv` returns the message or times out. If a message is already waiting, it returns without suspending.

### Behavior

- **Short waits aren't suspended.** A `Sleep` with one second or less left stays in memory, as does a `Recv` whose message has already arrived.
- **Queue limits apply upon wake.** A suspended workflow doesn't count against its queue's concurrency limits, but when it wakes it waits for capacity like any other enqueued workflow.
- **Workflow timeouts and cancellation still apply** while a workflow is suspended. Anything waiting for its result, such as a `WorkflowHandle`, keeps waiting.
- Only `Sleep` and `Recv` can suspend in Go; other waits, such as `GetResult` and `GetEvent`, stay in memory.
- Code before a suspending call re-runs on wake, as in recovery, so it must be deterministic and its side effects must be in steps (see [workflow-determinism.md](workflow-determinism.md)).
- If other languages' processes read the same system database, they must know the `SUSPENDED` status: DBOS Python 3.5.0, TypeScript 5.5, or Java 1.4 or later.

Reference: [Suspending Workflows](https://docs.dbos.dev/golang/tutorials/workflow-tutorial#suspending-workflows)
