---
title: Use Durable Objects for Stateful Entities Like AI Agents
impact: HIGH
impactDescription: Long-lived, addressable entities whose state lives in Postgres and whose methods are durable workflows
tags: durable object, DurableObject, durableObject, registerDurableObject, agent, ai agent, state, session, actor, mailbox, ref
---

## Use Durable Objects for Stateful Entities Like AI Agents

A durable object is a long-lived, addressable entity such as an AI agent, chat session, or shopping cart. Its **state** is a set of key-value pairs stored in Postgres, and its **methods** are durable workflows (callable, startable, enqueueable, schedulable, and debounceable like any other workflow). Each instance is addressed by its **object name** (the type) and **object ID** (the instance). Instances are never created or destroyed explicitly: one exists as soon as you call a method or write its state. Requires DBOS TypeScript 5.8+.

**Incorrect (state in a module-level Map, lost on crash and not shared across processes):**

```typescript
const sessions = new Map<string, string[]>();

async function onMessageFn(userID: string, text: string): Promise<string> {
  const history = sessions.get(userID) ?? []; // don't touch globals in workflows
  const reply = await DBOS.runStep(() => callLlm([...history, text]), { name: "callLlm" });
  sessions.set(userID, [...history, text, reply]);
  return reply;
}
```

**Correct (durable object):**

```typescript
import { DBOS, DurableObject } from "@dbos-inc/dbos-sdk";

@DBOS.durableObject("Agent")
class Agent extends DurableObject {
  // Runs for every reference, including on recovery: live clients only, no data
  readonly llm = makeLlmClient();

  @DBOS.workflow()
  async onMessage(text: string): Promise<string> {
    const history = (await this.state.get<string[]>("history")) ?? [];
    const reply = await this.callLlm([...history, text]);
    await this.state.set("history", [...history, text, reply]);
    return reply;
  }

  @DBOS.step()
  async callLlm(messages: string[]): Promise<string> {
    return this.llm.complete(messages);
  }
}

const agent = Agent.ref("user-42");                       // a reference; doesn't read the database
const reply = await agent.onMessage("hello");              // run and wait
const handle = await DBOS.startWorkflow(agent).onMessage("hello");                              // background
const queued = await DBOS.startWorkflow(agent, { queueName: "agent_queue" }).onMessage("hi");   // enqueue
```

Without decorators, register the class and its methods before `DBOS.launch()`:

```typescript
class Agent extends DurableObject {
  async onMessage(text: string): Promise<string> { /* ... */ }
  async callLlm(messages: string[]): Promise<string> { /* ... */ }
}

DBOS.registerDurableObject(Agent, {
  name: "Agent",
  workflows: { onMessage: {} },
  steps: { callLlm: { retriesAllowed: true } },
});
```

Rules:
- Extend `DurableObject` and register with `@DBOS.durableObject(name)` or `DBOS.registerDurableObject` before `DBOS.launch()`. The name must be unique among durable objects and registered class names, and **must not change between versions**: DBOS records it on every workflow to recover the workflow on the right instance
- Get instances with `Cls.ref(objectID)`; never `new`. The constructor takes no arguments (`this.objectName` and `this.objectID` are set in field initializers and after `super()`) and should only set up live dependencies; keep data in `this.state`
- Workflow methods must be instance methods
- A durable object can't also be a `ConfiguredInstance` or be named with `@DBOS.className`
- References can be passed as workflow arguments and returned from workflows and steps (stored by object ID), but not with portable serialization. `a.equals(b)` tests whether two references point to the same instance
- `{ serialization: "portable" | "native" }` (decorator option or `registerDurableObject` config) sets the default serialization for the type's workflows and state; subclasses inherit it
- Not supported on a sharded system database

### State

Access state through `this.state` (or `agent.state` on a reference). Keys are non-empty strings; values are anything your serializer handles. All methods are async.

| Method | Description |
|---|---|
| `get<T>(key, defaultValue?)` | Value under `key`, or `defaultValue` (`undefined` if not given); a stored `null` returns `null` |
| `getMany(keys)` | Object with the values under `keys`, read at one point in time; missing keys omitted |
| `set(key, value)` | Store `value`, replacing any previous value |
| `setMany(values)` | Store every key and value of an object in one transaction |
| `clear(key)` / `clearAll()` | Remove one value / all of the instance's state |
| `keys()` | Keys with values, sorted |

`set` and `setMany` take an optional `{ serializationType }`.

- From a workflow, each operation is checkpointed as a step (`DBOS.objectState.get`, ...): on recovery, reads return their recorded values and writes don't run again
- From a step or outside any workflow, operations read and write the database directly, so you can read state in an HTTP handler:

```typescript
app.get("/history/:userID", async (req, res) => {
  res.json((await Agent.ref(req.params.userID).state.get<string[]>("history")) ?? []);
});
```

- State is scoped to the application (apps sharing a system database don't see each other's) and is not tied to any workflow: deleting an object's workflows doesn't delete its state. To delete an object, write a workflow that calls `await this.state.clearAll()`

### One Message at a Time (Mailbox)

DBOS doesn't lock an object, so concurrent workflows on one instance can overwrite each other's read-modify-write updates.

**Incorrect (concurrent calls on the same agent lose history):**

```typescript
await DBOS.startWorkflow(agent).onMessage("first");
await DBOS.startWorkflow(agent).onMessage("second");
```

**Correct (partitioned queue with one workflow per object at a time):**

```typescript
// After DBOS.launch()
await DBOS.registerQueue("agent_mailbox", { partitionConcurrency: 1 });

async function sendMessage(userID: string, text: string): Promise<string> {
  const agent = Agent.ref(userID);
  const handle = await DBOS.startWorkflow(agent, {
    queueName: "agent_mailbox",
    enqueueOptions: { queuePartitionKey: agent.objectID },
  }).onMessage(text);
  return handle.getResult();
}
```

Workflows on one instance then run one at a time and in order, while different instances run in parallel (see `queue-partitioning.md`).

### Scheduling, Debouncing, and Listing

- Schedule: pass the method as `workflowFn` and the reference as `object` (see `pattern-scheduled.md`):

```typescript
// In the Agent class:
//   @DBOS.workflow()
//   async onTick(scheduledTime: Date, context: unknown): Promise<void> { ... }
const agent = Agent.ref("user-42");
await DBOS.createSchedule({
  scheduleName: "agent-user-42-tick",
  workflowFn: Agent.prototype.onTick,
  object: agent,
  schedule: "*/5 * * * *",
  options: { queueName: "agent_mailbox", queuePartitionKey: agent.objectID },
});
```

- Debounce: `new Debouncer({ workflow: Agent.prototype.onMessage, target: Agent.ref(userID), ... })` (see `pattern-debouncing.md`)
- List an object's workflows: `DBOS.listWorkflows({ objectName: "Agent", objectID: "user-42" })` (also on `listQueuedWorkflows` and the client). `WorkflowStatus` records `objectName` and `objectID`

### Calling from Another Application

Enqueue with `DBOSClient`, passing the object name and ID (not `workflowClassName` / `workflowConfigName`):

```typescript
await client.enqueue(
  {
    queueName: "agent_mailbox",
    workflowName: "onMessage",
    objectName: "Agent",
    objectID: "user-42",
    queuePartitionKey: "user-42",
  },
  "hello",
);
```

Reference: [Durable Objects](https://docs.dbos.dev/typescript/tutorials/durable-objects)
