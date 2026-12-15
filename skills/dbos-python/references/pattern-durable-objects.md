---
title: Use Durable Objects for Stateful Entities Like AI Agents
impact: HIGH
impactDescription: Long-lived, addressable entities whose state lives in Postgres and whose methods are durable workflows
tags: durable object, DurableObject, durable_object, agent, ai agent, state, session, actor, mailbox, ref
---

## Use Durable Objects for Stateful Entities Like AI Agents

A durable object is a long-lived, addressable entity such as an AI agent, chat session, or shopping cart. Its **state** is a set of key-value pairs stored in Postgres, and its **methods** are durable workflows (callable, startable, enqueueable, schedulable, and debounceable like any other workflow). Each instance is addressed by its **object name** (the type) and **object ID** (the instance). Instances are never created or destroyed explicitly: one exists as soon as you call a method or write its state. Requires DBOS Python 3.8+.

**Incorrect (state in memory or a global dict, lost on crash and not shared across processes):**

```python
sessions: dict[str, list[str]] = {}

@DBOS.workflow()
def on_message(user_id: str, text: str) -> str:
    history = sessions.setdefault(user_id, [])  # don't touch globals in workflows
    reply = call_llm(history + [text])
    history += [text, reply]
    return reply
```

**Correct (durable object):**

```python
from dbos import DBOS, DurableObject

@DBOS.durable_object("Agent")
class Agent(DurableObject):
    def __init__(self) -> None:
        # Runs for every reference, including on recovery: live clients only, no data
        self.llm = make_llm_client()

    @DBOS.workflow()
    def on_message(self, text: str) -> str:
        history = self.state.get("history", default=[])
        reply = self.call_llm(history + [text])
        self.state.set("history", history + [text, reply])
        return reply

    @DBOS.step()
    def call_llm(self, messages: list[str]) -> str:
        return self.llm.complete(messages)

agent = Agent.ref("user-42")         # a reference; doesn't read the database
reply = agent.on_message("hello")    # run and wait
handle = DBOS.start_workflow(agent.on_message, "hello")              # background
handle = DBOS.enqueue_workflow("agent_queue", agent.on_message, "hi")  # enqueue
```

Rules:
- Subclass `DurableObject` and decorate with `@DBOS.durable_object(name)`. The name must be unique among durable objects and **must not change between versions**: DBOS records it on every workflow to recover the workflow on the right instance
- Get instances with `Cls.ref(object_id)`; never construct them directly. `__init__` takes no arguments besides `self` (`self.object_name` and `self.object_id` are already set) and should only set up live dependencies; keep data in `self.state`
- Workflow methods must be instance methods; static and class methods can be steps but not workflows
- A durable object can't also use `@DBOS.dbos_class` or inherit from `DBOSConfiguredInstance`
- References can be passed as workflow arguments and returned from workflows and steps (stored by object ID); references to the same instance compare equal
- `@DBOS.durable_object(name, serialization_type=...)` sets the default serialization for the type's workflows and state
- Not supported on a sharded system database

### State

Access state through `self.state` (or `agent.state` on a reference). Keys are non-empty strings; values are anything your serializer handles.

| Method | Description |
|---|---|
| `get(key, default=None)` | Value under `key`, or `default` |
| `get_many(keys)` | Dict of values under `keys` (an iterable, not a string), read at one point in time; missing keys omitted |
| `set(key, value)` | Store `value`, replacing any previous value |
| `set_many(values)` | Store every key and value of a dict in one transaction |
| `clear(key)` / `clear_all()` | Remove one value / all of the instance's state |
| `keys()` | Keys with values, sorted |

Each method has an `_async` variant (`get_async`, `set_async`, ...) for async workflows. `set` and `set_many` take an optional `serialization_type`.

- From a workflow, each operation is checkpointed as a step (`DBOS.objectState.get`, ...): on recovery, reads return their recorded values and writes don't run again
- From a step or outside any workflow, operations read and write the database directly, so you can read state in an HTTP handler:

```python
@app.get("/history/{user_id}")
def get_history(user_id: str) -> list[str]:
    return Agent.ref(user_id).state.get("history", default=[])
```

- State is scoped to the application (apps sharing a system database don't see each other's) and is not tied to any workflow: deleting an object's workflows doesn't delete its state. To delete an object, write a workflow that calls `self.state.clear_all()`

### One Message at a Time (Mailbox)

DBOS doesn't lock an object, so concurrent workflows on one instance can overwrite each other's read-modify-write updates.

**Incorrect (concurrent calls on the same agent lose history):**

```python
DBOS.start_workflow(agent.on_message, "first")
DBOS.start_workflow(agent.on_message, "second")
```

**Correct (partitioned queue with one workflow per object at a time):**

```python
from dbos import SetEnqueueOptions

# After DBOS.launch()
DBOS.register_queue("agent_mailbox", partition_concurrency=1)

def send_message(user_id: str, text: str) -> str:
    agent = Agent.ref(user_id)
    with SetEnqueueOptions(queue_partition_key=agent.object_id):
        handle = DBOS.enqueue_workflow("agent_mailbox", agent.on_message, text)
    return handle.get_result()
```

Workflows on one instance then run one at a time and in order, while different instances run in parallel (see [queue-partitioning](queue-partitioning.md)).

### Scheduling, Debouncing, and Listing

- Schedule: pass the method of a reference, such as `workflow_fn=agent.on_tick` for a workflow `on_tick(self, scheduled_time, context)`, to `DBOS.create_schedule`, with `queue_name="agent_mailbox", queue_partition_key=agent.object_id` to run in the mailbox (see [pattern-scheduled](pattern-scheduled.md))
- Debounce: `Debouncer.create(Agent.on_message, ...)`, then pass the reference as the first argument of each `debounce` call (see [pattern-debouncing](pattern-debouncing.md))
- List an object's workflows: `DBOS.list_workflows(object_name="Agent", object_id="user-42")` (also on `list_queued_workflows` and the client). `WorkflowStatus` records `object_name` and `object_id`

### Calling from Another Application

Enqueue with `DBOSClient`, passing the object name and ID (not `class_name` / `instance_name`):

```python
client.enqueue(
    {
        "queue_name": "agent_mailbox",
        "workflow_name": "Agent.on_message",
        "object_name": "Agent",
        "object_id": "user-42",
        "queue_partition_key": "user-42",
    },
    "hello",
)
```

Reference: [Durable Objects](https://docs.dbos.dev/python/tutorials/durable-objects)
