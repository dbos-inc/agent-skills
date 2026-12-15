---
title: Keep Large Objects in External Storage
impact: MEDIUM
impactDescription: Keeps large inputs and outputs out of the system database by checkpointing small references
tags: enterprise, external storage, externalStores, S3ExternalStore, ExternalObjectRef, storeExternalObject, loadExternalObject
---

## Keep Large Objects in External Storage

DBOS checkpoints workflow inputs, step outputs, and workflow outputs in the system database, which isn't a good fit for large objects such as files or datasets. External storage, a DBOS Enterprise Extensions feature, keeps them in a store such as Amazon S3 and checkpoints only a small `ExternalObjectRef`.

Install the extensions and the AWS SDK, then set `externalStores` (see `enterprise-overview.md` for keys):

```shell
npm install @dbos-inc/dbos-enterprise @aws-sdk/client-s3 @aws-sdk/lib-storage
```

```typescript
import { DBOS } from "@dbos-inc/dbos-sdk";
import { S3ExternalStore } from "@dbos-inc/dbos-enterprise";
import { S3Client } from "@aws-sdk/client-s3";

DBOS.setConfig({
  name: "dbos-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  externalStores: [new S3ExternalStore(new S3Client({}), "my-bucket", { prefix: "dbos" })],
});
await DBOS.launch({ conductorKey: process.env.DBOS_CONDUCTOR_KEY });
```

Stores provided: `new S3ExternalStore(client, bucket, { prefix, storeID })`, and `new FilesystemExternalStore(root, { storeID })` for development and testing.

**Incorrect (a large step output checkpointed in the system database):**

```typescript
async function generate(): Promise<number[]> {
  return Array.from({ length: 10_000_000 }, (_, i) => i);
}
```

**Correct (store the object, return the reference, load it in a step):**

```typescript
import { DBOS, type ExternalObjectRef } from "@dbos-inc/dbos-sdk";

async function generate(): Promise<ExternalObjectRef<number[]>> {
  const readings = Array.from({ length: 10_000_000 }, (_, i) => i);
  // Uploads to the store. Only this small reference is checkpointed.
  return await DBOS.storeExternalObject(readings);
}

async function summarize(ref: ExternalObjectRef<number[]>): Promise<number> {
  const readings = await DBOS.loadExternalObject(ref);
  return readings.reduce((sum, r) => sum + r, 0) / readings.length;
}

async function pipelineFunction(): Promise<number> {
  const ref = await DBOS.runStep(generate, { name: "generate" });
  return await DBOS.runStep(() => summarize(ref), { name: "summarize" });
}
const pipeline = DBOS.registerWorkflow(pipelineFunction);
```

- Store from a step or from workflow code (where DBOS runs the upload as a step). **Load only from a step**, never from workflow code, and return only a small result, because a step's return value is checkpointed.
- A `Uint8Array` (such as a `Buffer`) is uploaded as is, without serialization, and loads as a `Buffer`: store one for the best performance.
- References can be returned from steps and workflows and passed as workflow inputs.

### Keys and Multiple Stores

By default each call creates an object with a random key. Set `key` so a retried step overwrites instead of leaving extra copies: `DBOS.storeExternalObject(report, { key: "reports/final.json" })`. Keys are scoped to the owning workflow. Overwriting with a different value makes older references throw `DBOSExternalObjectIntegrityError`.

With several stores, each needs a unique store ID, and storing must name one: `DBOS.storeExternalObject(data, { storeID: "s3://archive-bucket" })`. Loading uses the store named in the reference. A store's ID defaults to its location (such as `s3://my-bucket/dbos`); don't change it while references exist. To be able to move a store's data later, set `storeID` to a location-independent name.

### Caching

Within a workflow, a stored or loaded object stays in memory until the workflow finishes, so later loads in the same process skip the download (each load returns its own copy). Outside a workflow and in a `DBOSClient`, nothing is cached. For values too large to keep in memory, pass `cache: false` (5.8+) (a load still reads an object that is already cached):

```typescript
const ref = await DBOS.storeExternalObject(hugeDataset, { cache: false });
const value = await DBOS.loadExternalObject(ref, { cache: false });
```

### Storing Outside a Workflow

Outside a workflow, name the owning workflow, which need not exist yet. Configure the `DBOSClient` with the same stores as the application:

```typescript
import { randomUUID } from "node:crypto";
import { DBOSClient } from "@dbos-inc/dbos-sdk";
import { S3ExternalStore } from "@dbos-inc/dbos-enterprise";
import { S3Client } from "@aws-sdk/client-s3";

const client = await DBOSClient.create({
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL!,
  externalStores: [new S3ExternalStore(new S3Client({}), "my-bucket", { prefix: "dbos" })],
});

const workflowID = randomUUID();
const ref = await client.storeExternalObject(largeInput, { ownerWorkflowID: workflowID });
await client.enqueue({ queueName: "example_queue", workflowName: "processInput", workflowID }, ref);
```

### Object Lifetime

Every object is owned by a workflow, by default the one that stored it, and is kept while its owner exists. After the owner is deleted (by a [retention policy](enterprise-overview.md#workflow-retention) or `DBOS.deleteWorkflow`), the next retention run deletes the object. **Without a retention policy, objects are never deleted.** Only the owner keeps an object alive: if a workflow is forked and the original deleted, the fork's references throw `DBOSExternalObjectMissingError`.

### Custom Stores

Implement the `ExternalStore` interface and pass an instance in `externalStores`. Each method should retry its own transient failures:

```typescript
import type { ExternalStore } from "@dbos-inc/dbos-sdk";

class MyStore implements ExternalStore {
  readonly storeID = "my-store";

  async put(key: string, data: Uint8Array): Promise<void> {
    // ...
  }

  async get(key: string): Promise<Uint8Array | undefined> {
    // Return undefined if no object has this key.
  }

  async delete(keys: string[]): Promise<void> {
    // Ignore keys with no object.
  }
}
```

Reference: [External Storage](https://docs.dbos.dev/typescript/tutorials/external-storage)
