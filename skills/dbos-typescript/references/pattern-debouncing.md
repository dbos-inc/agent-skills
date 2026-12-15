---
title: Debounce Workflows to Prevent Wasted Work
impact: MEDIUM
impactDescription: Prevents redundant workflow executions during rapid triggers
tags: pattern, debounce, delay, efficiency, Debouncer, target, durable object
---

## Debounce Workflows to Prevent Wasted Work

Use `Debouncer` to delay workflow execution until some time has passed since the last trigger. This prevents wasted work when a workflow is triggered multiple times in quick succession.

**Incorrect (executing on every trigger):**

```typescript
async function processInputFn(userInput: string) {
  // Expensive processing
}
const processInput = DBOS.registerWorkflow(processInputFn);

// Every keystroke triggers a new workflow - wasteful!
async function onInputChange(userInput: string) {
  await processInput(userInput);
}
```

**Correct (using Debouncer):**

```typescript
import { DBOS, Debouncer } from "@dbos-inc/dbos-sdk";

async function processInputFn(userInput: string) {
  // Expensive processing
}
const processInput = DBOS.registerWorkflow(processInputFn);

const debouncer = new Debouncer({
  workflow: processInput,
  debounceTimeoutMs: 120000, // Max wait: 2 minutes
});

async function onInputChange(userId: string, userInput: string) {
  // Delays execution by 60 seconds from the last call
  // Uses the LAST set of inputs when finally executing
  await debouncer.debounce(userId, 60000, userInput);
}
```

Key behaviors:
- `debounceKey` groups executions that are debounced together (e.g., per user)
- `debouncePeriodMs` delays execution by this amount from the last call
- `debounceTimeoutMs` sets a max wait time since the first trigger
- When the workflow finally executes, it uses the **last** set of inputs
- Once the debounce period expires and the workflow is released for execution, the next `debounce` call starts a new cycle for a new workflow execution
- `startWorkflowParams` (such as `{ queueName, enqueueOptions }`) applies to every workflow the debouncer starts; `applicationName` debounces on behalf of another application sharing the system database

### Debouncing Instance Methods

To debounce a method of a `ConfiguredInstance` or a durable object (5.8+; earlier versions can't debounce instance methods), pass the method itself as `workflow` and the instance or durable object reference as `target`. Each debouncer debounces the method on one instance:

```typescript
import { Debouncer } from "@dbos-inc/dbos-sdk";

function agentDebouncer(userID: string) {
  return new Debouncer({
    workflow: Agent.prototype.onMessage,
    target: Agent.ref(userID),
    startWorkflowParams: { queueName: "agent_mailbox", enqueueOptions: { queuePartitionKey: userID } },
  });
}

async function onUserTyping(userID: string, draft: string) {
  await agentDebouncer(userID).debounce("typing", 5000, draft);
}
```

From a `DebouncerClient`, set `workflowClassName` and `workflowConfigName`, or `objectName` and `objectID`, in the workflow options (see `client-setup.md`).

Reference: [Debouncing Workflows](https://docs.dbos.dev/typescript/tutorials/workflow-tutorial#debouncing-workflows)
