---
title: Configure Step Retries for Transient Failures
impact: HIGH
impactDescription: Automatic retries handle transient failures without manual code
tags: step, retry, exponential-backoff, resilience, should_retry, durable_retries, max_interval_seconds
---

## Configure Step Retries for Transient Failures

Steps can automatically retry on failure with exponential backoff. This handles transient failures like network issues.

**Incorrect (manual retry logic):**

```python
@DBOS.step()
def fetch_data():
    # Manual retry logic is error-prone
    for attempt in range(3):
        try:
            return requests.get("https://api.example.com").json()
        except Exception:
            if attempt == 2:
                raise
            time.sleep(2 ** attempt)
```

**Correct (built-in retries):**

```python
@DBOS.step(retries_allowed=True, max_attempts=10, interval_seconds=1.0, backoff_rate=2.0)
def fetch_data():
    # Retries handled automatically
    return requests.get("https://api.example.com").json()
```

Retry parameters:
- `retries_allowed`: Enable automatic retries (default: `False`). `should_retry` is ignored unless this is `True`
- `max_attempts`: Maximum number of attempts, **including the first** (default: `3`)
- `interval_seconds`: Initial delay between retries (default: `1.0`)
- `backoff_rate`: Multiplier for exponential backoff (default: `2.0`)
- `max_interval_seconds` (3.8+): Cap on the delay between retries (default: `3600`, one hour; earlier versions use a fixed one-hour cap). `0` retries without waiting
- `should_retry`: Optional predicate for selective retries (see below)
- `durable_retries`: Checkpoint every attempt so a recovered workflow resumes the step from its latest attempt (default: `False`, see below)

With defaults (`max_attempts=3`), retries happen after 1s and 2s; with a higher `max_attempts`, the delay keeps doubling (4s, 8s, ...) up to `max_interval_seconds`.

If a step fails on all `max_attempts` attempts, it raises `DBOSMaxStepRetriesExceeded` to the calling workflow.

### Filtering Retries With `should_retry`

By default every exception is retried. Use `should_retry` to skip retries for non-transient errors like validation failures or 4xx responses. The predicate receives the raised exception; returning `False` re-raises it immediately without further retries.

**Incorrect (retrying non-transient errors wastes attempts):**

```python
@DBOS.step(retries_allowed=True, max_attempts=10)
def fetch_user(user_id: str):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    response.raise_for_status()  # 404 will retry 10 times before giving up
    return response.json()
```

**Correct (only retry transient failures):**

```python
@DBOS.step(
    retries_allowed=True,
    max_attempts=10,
    should_retry=lambda e: not (
        isinstance(e, requests.HTTPError)
        and 400 <= e.response.status_code < 500
    ),
)
def fetch_user(user_id: str):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    response.raise_for_status()
    return response.json()
```

For async steps, `should_retry` may itself be an `async` function:

```python
async def is_retryable(e: BaseException) -> bool:
    return not isinstance(e, FatalError)

@DBOS.step(retries_allowed=True, max_attempts=10, should_retry=is_retryable)
async def example_step():
    ...
```

Async predicates are only supported for async steps; pairing an async `should_retry` with a sync step raises an exception.

### Durable Retries for Long Retry Windows

By default a step retries in memory and only its final outcome is checkpointed: if the process crashes mid-retry, the recovered workflow starts the step over from its first attempt. For steps that retry over long periods, set `durable_retries=True`: every attempt is checkpointed and each wait between attempts is a durable sleep, so recovery resumes from the latest attempt and an interrupted wait continues for only its remaining time.

**Incorrect (hours of retries restart from attempt 1 after a crash):**

```python
@DBOS.step(retries_allowed=True, max_attempts=10, interval_seconds=60)
def charge_card(order_id: str) -> str:
    return payments.charge(order_id)
```

**Correct (durable retries):**

```python
@DBOS.step(
    retries_allowed=True,
    durable_retries=True,
    max_attempts=10,
    interval_seconds=60,
    max_interval_seconds=3600,
)
def charge_card(order_id: str) -> str:
    return payments.charge(order_id)
```

- Requires `retries_allowed=True`. Works in the decorator and in `DBOS.run_step`, but not with a step reservation (a reservation holds a single step ID)
- Every exception the step raises must be serializable; otherwise the step fails immediately with `DBOSUnserializableStepError`
- The step uses `2 * max_attempts - 1` step IDs whether or not it needs every attempt. `DBOS.list_workflow_steps` shows each failed attempt with its exception, followed by a `DBOS.sleep` step for the wait
- Requires DBOS Python 3.8+

### Step Timeouts (Async Steps Only)

Use `timeout_seconds` to bound a step that may hang. If an attempt runs longer, it is cancelled and `DBOSStepTimeoutError` is raised.

**Incorrect (timeout on a sync step):**

```python
@DBOS.step(timeout_seconds=30)  # Raises: Python can't preempt a running sync function
def fetch_data():
    return requests.get("https://example.com").text
```

**Correct (async step with timeout and retries):**

```python
import aiohttp
from dbos import DBOS

@DBOS.step(timeout_seconds=30, retries_allowed=True, max_attempts=3)
async def fetch_data():
    async with aiohttp.ClientSession() as session:
        async with session.get("https://example.com") as response:
            return await response.text()
```

- Each attempt gets its own timeout; time waiting between retries does not count. The example allows up to three 30-second attempts
- If every attempt times out, the workflow sees `DBOSMaxStepRetriesExceeded`, not `DBOSStepTimeoutError`. To not retry timeouts, use a `should_retry` predicate that returns `False` for `DBOSStepTimeoutError`
- `timeout_seconds` must be positive and finite
- The timeout outcome is checkpointed like any failure: a recovered workflow re-raises it instead of re-running the step
- Outside a workflow, the step runs as a plain function call with no timeout

Reference: [Configurable Retries](https://docs.dbos.dev/python/tutorials/step-tutorial#configurable-retries)
