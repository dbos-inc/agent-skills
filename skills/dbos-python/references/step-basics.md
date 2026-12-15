---
title: Use Steps for External Operations
impact: HIGH
impactDescription: Steps enable recovery by checkpointing results
tags: django, step, external, api, checkpoint
---

## Use Steps for External Operations

Any function that performs complex operations, accesses external APIs, or has side effects should be a step. Step results are checkpointed, enabling workflow recovery.

**Incorrect (external call in workflow):**

```python
import requests

@DBOS.workflow()
def my_workflow():
    # External API call directly in workflow - not checkpointed!
    response = requests.get("https://api.example.com/data")
    return response.json()
```

**Correct (external call in step):**

```python
import requests

@DBOS.step()
def fetch_data():
    response = requests.get("https://api.example.com/data")
    return response.json()

@DBOS.workflow()
def my_workflow():
    # Step result is checkpointed for recovery
    data = fetch_data()
    return data
```

Step requirements:
- Inputs and outputs must be serializable
- Should not modify global state
- Can be retried on failure (configurable)

When to use steps:
- API calls to external services
- File system operations
- Random number generation
- Getting current time
- Any non-deterministic operation

### Preemptible Async Steps

By default, cancelling (or timing out) a workflow interrupts it at the **beginning of the next step** — a step that is already executing first runs to completion. To cancel an executing **async** step immediately instead, mark it `preemptible`:

```python
@DBOS.step(preemptible=True)
async def long_poll():
    # Cancelled immediately when the workflow is cancelled,
    # instead of running to completion
    return await poll_external_service()
```

`preemptible=True` is only supported for async (`async def`) steps.

### Async Step Timeouts

Bound an async step that may hang with `@DBOS.step(timeout_seconds=...)`; see [step-retries](step-retries.md) for timeout and retry semantics.

### Django ORM in Steps

Django closes stale database connections only around requests, but DBOS runs workflows outside requests (background, queues, recovery), so a broken connection would fail every later step on that thread. Call `close_old_connections` around each step that uses the ORM, with a decorator **below** `@DBOS.step()`:

```python
import functools
from django.db import close_old_connections

def close_db_connections(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        close_old_connections()
        try:
            return func(*args, **kwargs)
        finally:
            close_old_connections()
    return wrapper

@DBOS.step()
@close_db_connections
def count_questions():
    return Question.objects.count()
```

Calling a step outside a workflow runs it as an ordinary function (no checkpoint, retries, or timeout).

Reference: [DBOS Steps](https://docs.dbos.dev/python/tutorials/step-tutorial)
