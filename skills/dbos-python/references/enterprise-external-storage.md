---
title: Keep Large Objects in External Storage
impact: MEDIUM
impactDescription: Keeps large inputs and outputs out of the system database by checkpointing small references
tags: enterprise, external storage, external_stores, S3ExternalStore, ExternalObjectRef, store_external_object, load_external_object
---

## Keep Large Objects in External Storage

DBOS checkpoints workflow inputs, step outputs, and workflow outputs in the system database, which isn't a good fit for large objects such as files or datasets. External storage, a DBOS Enterprise Extensions feature, keeps them in a store such as Amazon S3 and checkpoints only a small `ExternalObjectRef`.

Install the extensions and `boto3`, then set `external_stores` (see [enterprise-overview](enterprise-overview.md) for keys):

```shell
pip install "dbos[enterprise]" boto3
```

```python
import boto3
from dbos import DBOS, DBOSConfig
from dbos_enterprise import S3ExternalStore

config: DBOSConfig = {
    "name": "dbos-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
    "external_stores": [S3ExternalStore(boto3.client("s3"), "my-bucket", prefix="dbos")],
}
DBOS(config=config)
```

Stores provided: `S3ExternalStore(client, bucket, prefix="", store_id=None)`, and `FilesystemExternalStore(root, store_id=None)` for development and testing.

**Incorrect (a large step output checkpointed in the system database):**

```python
@DBOS.step()
def generate() -> list[float]:
    return [float(i) for i in range(10_000_000)]
```

**Correct (store the object, return the reference, load it in a step):**

```python
from dbos import DBOS, ExternalObjectRef

@DBOS.step()
def generate() -> ExternalObjectRef[list[float]]:
    readings = [float(i) for i in range(10_000_000)]
    # Uploads to the store. Only this small reference is checkpointed.
    return DBOS.store_external_object(readings)

@DBOS.step()
def summarize(ref: ExternalObjectRef[list[float]]) -> float:
    readings = DBOS.load_external_object(ref)
    return sum(readings) / len(readings)

@DBOS.workflow()
def pipeline() -> float:
    ref = generate()
    return summarize(ref)
```

- Store from a step or from workflow code (where DBOS runs the upload as a step). **Load only from a step**, never from workflow code, and return only a small result, because a step's return value is checkpointed.
- A `bytes` value is uploaded and loaded as is, without serialization: store `bytes` for the best performance.
- References can be returned from steps and workflows and passed as workflow inputs.

### Keys and Multiple Stores

By default each call creates an object with a random key. Set `key` so a retried step overwrites instead of leaving extra copies: `DBOS.store_external_object(report, key="reports/final.json")`. Keys are scoped to the owning workflow. Overwriting with a different value makes older references raise `DBOSExternalObjectIntegrityError`.

With several stores, each needs a unique store ID, and storing must name one: `DBOS.store_external_object(data, store_id="s3://archive-bucket")`. Loading uses the store named in the reference. A store's ID defaults to its location (such as `s3://my-bucket/dbos`); don't change it while references exist. To be able to move a store's data later, set `store_id` to a location-independent name.

### Caching

Within a workflow, a stored or loaded object stays in memory until the workflow finishes, so later loads in the same process skip the download (each load returns its own copy). Outside a workflow and in a `DBOSClient`, nothing is cached. For values too large to keep in memory, pass `cache=False` (3.8+) (a load still reads an object that is already cached):

```python
ref = DBOS.store_external_object(huge_dataset, cache=False)
value = DBOS.load_external_object(ref, cache=False)
```

### Storing Outside a Workflow

Outside a workflow, name the owning workflow, which need not exist yet. Configure the `DBOSClient` with the same stores as the application:

```python
import uuid
from dbos import DBOSClient
from dbos_enterprise import S3ExternalStore

client = DBOSClient(
    system_database_url=os.environ["DBOS_SYSTEM_DATABASE_URL"],
    external_stores=[S3ExternalStore(boto3.client("s3"), "my-bucket", prefix="dbos")],
)

workflow_id = str(uuid.uuid4())
ref = client.store_external_object(large_input, owner_workflow_id=workflow_id)
client.enqueue(
    {"queue_name": "example_queue", "workflow_name": "process_input", "workflow_id": workflow_id},
    ref,
)
```

### Object Lifetime

Every object is owned by a workflow, by default the one that stored it, and is kept while its owner exists. After the owner is deleted (by a [retention policy](enterprise-overview.md#workflow-retention) or `DBOS.delete_workflow`), the next retention run deletes the object. **Without a retention policy, objects are never deleted.** Only the owner keeps an object alive: if a workflow is forked and the original deleted, the fork's references raise `DBOSExternalObjectMissingError`.

### Custom Stores

Implement the `ExternalStore` protocol and pass an instance in `external_stores`. Each method should retry its own transient failures:

```python
from typing import Sequence

class MyStore:
    @property
    def store_id(self) -> str:
        return "my-store"

    def put(self, key: str, data: bytes) -> None: ...

    def get(self, key: str) -> bytes: ...  # raise KeyError if no object has this key

    def delete(self, keys: Sequence[str]) -> None: ...  # ignore keys with no object
```

Reference: [External Storage](https://docs.dbos.dev/python/tutorials/external-storage)
