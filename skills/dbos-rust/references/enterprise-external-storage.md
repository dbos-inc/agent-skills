---
title: Keep Large Objects in External Storage
impact: MEDIUM
impactDescription: Keeps large inputs and outputs out of the system database by checkpointing small references
tags: enterprise, external storage, external_stores, S3ExternalStore, ExternalObjectRef, store_external_object, load_external_object
---

## Keep Large Objects in External Storage

DBOS checkpoints workflow inputs, step outputs and workflow outputs in the system database, which isn't a good fit for large objects such as files or datasets. External storage, a DBOS Enterprise Extensions feature, keeps them in a store such as Amazon S3 and checkpoints only a small `ExternalObjectRef<T>`.

`S3ExternalStore` is behind the `s3` feature, which needs Tokio:

```shell
cargo add dbos-enterprise --features s3
cargo add aws-config aws-sdk-s3
```

Set `external_stores` (see [enterprise-overview.md](enterprise-overview.md) for keys):

```rust
use dbos::Config;
use dbos_enterprise::S3ExternalStore;

async fn storage_config() -> Config {
    let aws = aws_config::load_defaults(aws_config::BehaviorVersion::latest()).await;
    let store = S3ExternalStore::new(aws_sdk_s3::Client::new(&aws), "my-bucket");

    let mut config = Config::from_env("my-app");
    config.app_version = Some("0.1.0".to_owned());
    config.conductor_key = std::env::var("DBOS_CONDUCTOR_KEY").ok();
    config.enterprise = Some(dbos_enterprise::enterprise());
    config.external_stores = store.into();
    config
}
```

`S3ExternalStore::new_with` takes `S3ExternalStoreOptions { prefix, store_id }`. `FilesystemExternalStore::new(root)?` keeps objects in a directory, for development and testing.

**Incorrect (a large step output checkpointed in the system database):**

```rust
async fn generate() -> dbos::Result<Vec<u64>> {
    Ok((0..10_000_000).collect())
}
```

**Correct (store the object, return the reference, load it in a step):**

```rust
use dbos::{ExternalObjectRef, step};

async fn generate() -> dbos::Result<ExternalObjectRef<Vec<u64>>> {
    let readings: Vec<u64> = (0..10_000_000).collect();
    // Uploads to the store. Only this small reference is checkpointed.
    dbos::store_external_object(&readings).await
}

async fn summarize(readings: &ExternalObjectRef<Vec<u64>>) -> dbos::Result<u64> {
    let readings = dbos::load_external_object(readings).await?;
    Ok(readings.iter().sum())
}

async fn pipeline(_: ()) -> dbos::Result<u64> {
    let readings = step("generate", generate).await?;
    step("summarize", || summarize(&readings)).await
}
```

- Store from a step, or from the workflow body, where the upload is a step of its own. **Load only in a step** (`Error::InWorkflowBody` in the body), and return only a small result, because a step's output is checkpointed.
- For bytes, store `dbos::ExternalBytes(data)`: it is uploaded as is, without serialization, its reference is an `ExternalObjectRef<Vec<u8>>`, and it loads as a `Vec<u8>`.
- References can be returned from steps and workflows and passed as workflow inputs.

### Keys and Multiple Stores

By default each call creates an object with a random key. Set `key` so that a retried step overwrites its object instead of leaving an extra copy:

```rust
async fn save_report(report: Vec<u8>) -> dbos::Result<ExternalObjectRef<Vec<u8>>> {
    let options = StoreExternalObjectOptions {
        key: Some("reports/final.pdf".to_owned()),
        ..StoreExternalObjectOptions::default()
    };
    dbos::store_external_object_with(dbos::ExternalBytes(report), options).await
}
```

Keys are scoped to the owning workflow. Overwriting an object with a different value makes older references fail with `Error::ExternalObjectIntegrity`.

For several stores, use `ExternalStores::new([Arc::new(first) as Arc<dyn ExternalStore>, Arc::new(second)])`. Each needs a unique ID, and storing must name one with `StoreExternalObjectOptions::store_id`. A store's ID defaults to its location (such as `s3://my-bucket/dbos`); don't change it while references exist. To be able to move a store's data later, set `store_id` to a name that doesn't depend on the location.

### Caching

Within a workflow, a stored or loaded object stays in memory while the workflow runs, so later loads in the same process skip the download. For objects too large to keep in memory, set `cache: false` in `StoreExternalObjectOptions` and `LoadExternalObjectOptions`.

### Storing Outside a Workflow

Outside a workflow, name the workflow that will own the object, which need not exist yet. Configure the `Client` with the same stores as the application:

```rust
async fn enqueue_large(url: &str, store: S3ExternalStore, input: Vec<u8>) -> dbos::Result<()> {
    let client = Client::connect(ClientConfig {
        app_name: Some("my-app".to_owned()),
        connection: ClientConnection::Database(ClientDatabase {
            external_stores: store.into(),
            enterprise: Some(dbos_enterprise::enterprise()),
            ..ClientDatabase::new(url)
        }),
        ..ClientConfig::new(url)
    })
    .await?;

    let workflow_id = uuid::Uuid::new_v4().to_string();
    let reference = client
        .store_external_object(&workflow_id, dbos::ExternalBytes(input))
        .await?;
    let options = EnqueueOptions {
        workflow_id: Some(&workflow_id),
        ..EnqueueOptions::new("imports")
    };
    let _handle: WorkflowHandle<()> = client
        .enqueue_with("process_import", reference, options)
        .await?;
    Ok(())
}
```

With a `DBOS` instance, use `dbos.store_external_object_with` and set `owner` in the options.

### Object Lifetime

Every object is owned by a workflow, by default the one that stored it, and is kept while its owner exists. After the owner is deleted (by a [retention policy](enterprise-overview.md#workflow-retention) or `dbos.delete`), the next retention run deletes the object. **Without a retention policy, objects are never deleted.** Only the owner keeps an object alive: if a workflow is forked and the original deleted, the fork's references fail with `Error::ExternalObjectMissing`.

### Custom Stores

Implement `ExternalStore`, with `#[dbos::async_trait]`. Each method should retry its own transient failures:

```rust
use dbos::{Bytes, ExternalStore};

type StoreError = Box<dyn std::error::Error + Send + Sync>;

struct MyStore;

#[dbos::async_trait]
impl ExternalStore for MyStore {
    fn store_id(&self) -> &str {
        "my-store"
    }

    async fn put(&self, key: &str, data: Bytes) -> Result<(), StoreError> {
        todo!("store data under key, replacing any object there")
    }

    async fn get(&self, key: &str) -> Result<Option<Bytes>, StoreError> {
        todo!("return None if no object has this key")
    }

    async fn delete(&self, keys: &[String]) -> Result<(), StoreError> {
        todo!("ignore keys with no object")
    }
}
```

Reference: [External Storage](https://docs.dbos.dev/rust/tutorials/external-storage)
