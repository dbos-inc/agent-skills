---
title: Use DBOS with Class Instances
impact: MEDIUM
impactDescription: Enables configurable workflow instances with recovery support
tags: pattern, class, instance, ConfiguredInstance
---

## Use DBOS with Class Instances

Static class methods can be workflows and steps like free functions, and any instance method can run as a step with `DBOS.runStep`. To make an instance method a workflow (or a `@DBOS.step`), the class must extend `ConfiguredInstance` (or be a durable object) to enable recovery.

Configured instances are for a fixed set of objects created at startup (one per region, tenant, or config). For long-lived entities created on demand that keep state in Postgres (AI agents, user sessions, carts), use durable objects instead (see `pattern-durable-objects.md`).

**Incorrect (instance workflows without ConfiguredInstance):**

```typescript
class MyWorker {
  constructor(private config: any) {}

  @DBOS.workflow()
  async processTask(task: string) {
    // Recovery won't work - DBOS can't find the instance after restart
  }
}
```

**Correct (extending ConfiguredInstance):**

```typescript
import { DBOS, ConfiguredInstance } from "@dbos-inc/dbos-sdk";

class MyWorker extends ConfiguredInstance {
  cfg: WorkerConfig;

  constructor(name: string, config: WorkerConfig) {
    super(name); // Unique name required for recovery
    this.cfg = config;
  }

  override async initialize(): Promise<void> {
    // Optional: validate config at DBOS.launch() time
  }

  @DBOS.workflow()
  async processTask(task: string): Promise<void> {
    // Can use this.cfg safely - instance is recoverable
    const result = await DBOS.runStep(
      () => fetch(this.cfg.apiUrl).then(r => r.text()),
      { name: "callApi" }
    );
  }
}

// Create instances BEFORE DBOS.launch()
const worker1 = new MyWorker("worker-us", { apiUrl: "https://us.api.com" });
const worker2 = new MyWorker("worker-eu", { apiUrl: "https://eu.api.com" });

// Then launch
await DBOS.launch();
```

Key requirements:
- `ConfiguredInstance` constructor requires a unique `name` per class
- All instances must be created **before** `DBOS.launch()`
- The `initialize()` method is called during launch for validation
- Use `DBOS.runStep` inside instance workflows for step operations
- `@DBOS.step()` on an instance method also requires the class to extend `ConfiguredInstance` or `DurableObject` (`DBOS.runStep` has no such requirement)
- Event receiver decorators such as the Kafka `@consumer` decorator cannot be applied to instance methods, and workflows on configured instances can't be scheduled
- To debounce an instance workflow (5.8+), pass the method (`MyWorker.prototype.processTask`) as `workflow` and the instance as `target` (see `pattern-debouncing.md`)
- To start or enqueue an instance workflow, pass the instance to `DBOS.startWorkflow`: `DBOS.startWorkflow(worker1, { queueName: "tasks" }).processTask("t1")`

To register an instance method without decorators, register it on the prototype and pass `ctorOrProto` so DBOS can find the instance on dequeue or recovery:

```typescript
class MyWorker extends ConfiguredInstance {
  cfg: WorkerConfig;
  constructor(name: string, config: WorkerConfig) {
    super(name);
    this.cfg = config;
  }

  async processTask(task: string): Promise<void> {
    // ... Operations that use this.cfg
  }
}

MyWorker.prototype.processTask = DBOS.registerWorkflow(MyWorker.prototype.processTask, {
  name: "processTask",
  ctorOrProto: MyWorker.prototype,
});
```

Reference: [Workflows in Classes](https://docs.dbos.dev/typescript/tutorials/workflow-tutorial#workflows-in-classes)
