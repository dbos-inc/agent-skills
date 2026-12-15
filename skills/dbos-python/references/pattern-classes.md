---
title: Use DBOS Decorators with Classes
impact: MEDIUM
impactDescription: Enables stateful workflow patterns with class instances
tags: classes, dbos_class, instance, oop
---

## Use DBOS Decorators with Classes

Static methods and class methods of any class can be workflows and steps; a class containing workflows must be decorated with `@DBOS.dbos_class()`. To make an **instance method** a workflow, the class must also inherit from `DBOSConfiguredInstance`.

Configured instances are for a fixed set of objects created at startup (one per URL, tenant, or config). For long-lived entities created on demand that keep state in Postgres (AI agents, user sessions, carts), use durable objects instead (see [pattern-durable-objects](pattern-durable-objects.md)).

**Incorrect (missing class setup):**

```python
class MyService:
    def __init__(self, url):
        self.url = url

    @DBOS.workflow()  # Won't work without proper setup
    def fetch_data(self):
        return self.fetch()
```

**Correct (proper class setup):**

```python
import os
import requests
from dbos import DBOS, DBOSConfig, DBOSConfiguredInstance

@DBOS.dbos_class()
class URLFetcher(DBOSConfiguredInstance):
    def __init__(self, url: str):
        self.url = url
        # config_name must be unique and passed to super()
        super().__init__(config_name=url)

    @DBOS.workflow()
    def fetch_workflow(self):
        return self.fetch_url()

    @DBOS.step()
    def fetch_url(self):
        return requests.get(self.url).text

# Instantiate BEFORE DBOS.launch()
example_fetcher = URLFetcher("https://example.com")
api_fetcher = URLFetcher("https://api.example.com")

if __name__ == "__main__":
    config: DBOSConfig = {
        "name": "my-app",
        "application_version": "0.1.0",
        "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    }
    DBOS(config=config)
    DBOS.launch()
    print(example_fetcher.fetch_workflow())
```

Requirements for instance-method workflows:
- Class must be decorated with `@DBOS.dbos_class()`
- Class must inherit from `DBOSConfiguredInstance`
- `config_name` must be unique and passed to `super().__init__()`
- All instances must be created before `DBOS.launch()`

Steps can be added to any class without these requirements. Workflows on configured instances can't be scheduled; they can be debounced (3.8+) by passing the instance as the first argument of `debounce` (see [pattern-debouncing](pattern-debouncing.md)), and enqueued from a client with `class_name` and `instance_name` (see [client-enqueue](client-enqueue.md)).

Reference: [Workflows in Classes](https://docs.dbos.dev/python/tutorials/workflow-tutorial#workflows-in-classes)
