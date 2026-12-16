---
title: Initialize Client for External Access
impact: HIGH
impactDescription: A separate service that launches DBOS becomes an executor that runs other services' work
tags: client, external, setup, conductor, ClientConnection
---

## Initialize Client for External Access

A service that only enqueues, sends, reads events or manages workflows connects with `Client::connect(ClientConfig::from_env())`, not a launched `DBOS`. A client runs no workflows. Set `ClientConfig::app_name` when several applications share the system database: named, the client writes and reads that application's rows; `None` writes unclaimed rows and reads all applications'.

**Incorrect (launching DBOS in a service that runs no workflows):**

```rust
async fn status_bad(dbos: &DBOS) {
    // WRONG: a separate service doesn't need a DBOS instance of its own;
    // launching one would make it an executor that recovers and dequeues work.
    dbos.launch().await.unwrap();
}
```

**Correct (a client):**

```rust
async fn client_example() -> dbos::Result<()> {
    let client = Client::connect(ClientConfig {
        // Act for this application when several share the database.
        app_name: Some("order-service".to_owned()),
        ..ClientConfig::from_env()
    })
    .await?;
    // ... enqueue, send, get_event, list_workflows, ...
    client.close().await;
    Ok(())
}
```

Database settings are on `ClientDatabase`, inside `ClientConfig::connection`:

```rust
fn client_config(url: &str) -> ClientConfig {
    ClientConfig {
        app_name: Some("order-service".to_owned()),
        connection: ClientConnection::Database(ClientDatabase {
            max_connections: 10,
            ..ClientDatabase::new(url)
        }),
        ..ClientConfig::new(url)
    }
}
```

`ClientDatabase` defaults: `max_connections` 5 (at least 1, or 2 with `use_listen_notify`), `use_listen_notify` false (turn it on only if the application's executors use LISTEN/NOTIFY), `schema` `"dbos"`, which must match the application's. Set `external_stores` and `enterprise` there to use [external storage](enterprise-external-storage.md).

### Using a Client in a Workflow

In a workflow body, a client's calls are recorded: `enqueue` starts a child workflow, and `send`, `cancel`, `status`, `result` and the other calls run as steps, so a recovery doesn't repeat them. Build and await each one in the body, as any DBOS call. Give `fork_with` a `forked_id`, or a crash before the step is recorded can fork twice. Inside a step, client calls run plainly, as part of the step.

### Connecting Through Conductor

A client can reach an application through Conductor instead of its system database, with only an API key. It needs the `dbos-enterprise` crate (see [enterprise-overview.md](enterprise-overview.md)), a connected executor of that application, and a key with `application.read` and `application.write` on it:

```rust
async fn conductor_client(key: String) -> dbos::Result<()> {
    let config = ClientConfig::conductor(key, "order-service", dbos_enterprise::enterprise());
    let client = Client::connect(config).await?;
    let options = EnqueueOptions {
        // Makes the call safe to retry.
        workflow_id: Some("order-123"),
        ..EnqueueOptions::new("orders")
    };
    let handle: WorkflowHandle<String> = client
        .enqueue_with("process_order", "order-123", options)
        .await?;
    println!("{}", handle.result().await?);
    client.close().await;
    Ok(())
}
```

For a self-hosted Conductor (a release newer than 0.22.0), set its WebSocket URL:

```rust
fn self_hosted(key: String, url: String) -> ClientConfig {
    ClientConfig {
        connection: ClientConnection::Conductor(ClientConductor {
            url: Some(url),
            ..ClientConductor::new(key.clone(), dbos_enterprise::enterprise())
        }),
        ..ClientConfig::conductor(key, "order-service", dbos_enterprise::enterprise())
    }
}
```

- A failed request returns `Error::ConductorRequest { message, code, retriable }`. The client never retries one: the request may have taken effect, so set a `workflow_id` (enqueue), `idempotency_key` (send) or `forked_id` (fork) before retrying.
- These return `Error::NotSupportedThroughConductor`: queues, schedules, application versions, streams, debouncing, external storage, `fork_all`, and `fork_with` with a `timeout` or `replacement_children`.
- If the application runs in metadata-only mode, the client can't read results, inputs or events.

Reference: [Connecting Through Conductor](https://docs.dbos.dev/rust/reference/client#connecting-through-conductor)
