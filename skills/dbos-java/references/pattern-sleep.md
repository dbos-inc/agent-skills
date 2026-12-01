---
title: Use Durable Sleep Inside Workflows
impact: MEDIUM
impactDescription: Wake-up times survive restarts, enabling waits of days or weeks
tags: pattern, sleep, durable, timing, delay, suspend
---

## Use Durable Sleep Inside Workflows

`dbos.sleep(Duration)` records the intended wake-up time in the database. If the process restarts during the sleep,
the workflow still wakes at the original time instead of sleeping the full duration again. `Thread.sleep` has no
such guarantee. Both hold a thread for the whole wait unless the sleep suspends (1.4+, below).

**Incorrect (Thread.sleep in a workflow):**

```java
@Workflow
public void reminderWorkflow(String userId) throws InterruptedException {
  Thread.sleep(Duration.ofDays(7).toMillis()); // restarts the full week on recovery
  dbos.runStep(() -> sendReminder(userId), "sendReminder");
}
```

**Correct (durable sleep):**

```java
@Workflow
public void reminderWorkflow(String userId) {
  dbos.sleep(Duration.ofDays(7)); // wake-up time is checkpointed
  dbos.runStep(() -> sendReminder(userId), "sendReminder");
}
```

Behavior:

- Inside a workflow, the sleep is durable and each `sleep` call is a checkpoint
- 1.4+: the wake-up time is set on the database's clock, so a workflow recovered on a host whose clock differs
  still wakes on time; `recv` and `getEvent` timeouts in a workflow work the same way
- Called from a step or from outside a workflow, `dbos.sleep` behaves like an ordinary `Thread.sleep`, except that
  `sleep(duration, true)` throws `IllegalStateException` there
- A sleeping workflow holds its thread and its queue slot for the whole wait, unless it suspends (below)
- A cancelled or timed-out workflow is preempted at the next step boundary rather than mid-sleep

**Long waits: suspend instead of holding a thread (1.4+, `dev.dbos:transact-enterprise`):**

```java
// DBOSConfig.defaults("my-app")
//     .withConductorKey(System.getenv("DBOS_CONDUCTOR_KEY")) // a DBOS key is required
//     .withSuspendMode(true)
@Workflow
public void reminderWorkflow(String userId) {
  dbos.sleep(Duration.ofDays(30), true); // the workflow leaves memory until the sleep ends
  dbos.runStep(() -> sendReminder(userId), "sendReminder");
}
```

- The workflow's execution exits and its status becomes `SUSPENDED`; when the sleep ends it is re-enqueued on its
  queue (the internal queue if it had none) and resumes from its last completed step
- A sleep with a second or less left doesn't suspend; a `suspend` of `true` without `withSuspendMode(true)` throws
  `IllegalStateException`
- Suspending throws `DBOSWorkflowSuspendedException`, an `Error`: a `catch (Throwable t)` or `catch (Error e)` in a
  workflow must rethrow it
- Suspend mode needs a DBOS key: the Conductor key, or `withTransactEnterpriseKey` in development; without one,
  `launch()` throws `IllegalStateException` (except on DBOS Cloud, or with a self-hosted Conductor that grants it)
- Turn suspend mode on in every process that may run a suspending workflow: one without it throws
  `IllegalStateException` when it runs, recovers or resumes a workflow that reaches a suspending `sleep` or `recv`,
  even one whose wait was already recorded
- Processes with suspend mode on wake their own application's suspended workflows, in a pass once a second; a send
  from any process or `DBOSClient` just marks a workflow due
- To stop suspending: deploy code that no longer passes `true` with suspend mode still on. That is a new computed
  application version, and suspended workflows run only on their own version's executors, so keep those running
  with suspend mode on until nothing is `SUSPENDED` (or cancel what is), or pin `withAppVersion`; only then turn
  suspend mode off
- A suspended workflow doesn't count against its queue's concurrency, and waits for capacity when it wakes
- Workflow timeouts and cancellation still apply while a workflow is suspended
- A send never wakes a suspended sleep

Choosing between mechanisms:

- Wait inside a running workflow: `dbos.sleep`
- Postpone a workflow that has not started yet: `StartWorkflowOptions.withDelay`
  ([queue-delay.md](queue-delay.md))
- Recurring work: schedules ([pattern-scheduled.md](pattern-scheduled.md))

Reference: [Durable Sleep](https://docs.dbos.dev/java/tutorials/workflow-tutorial#durable-sleep),
[Suspending Workflows](https://docs.dbos.dev/java/tutorials/workflow-tutorial#suspending-workflows)
