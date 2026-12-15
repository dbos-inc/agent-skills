---
title: Configure Step Retries for Transient Failures
impact: HIGH
impactDescription: Automatic retries handle transient failures without manual code
tags: step, retry, exponential-backoff, resilience, shouldRetry, durableRetries, maxIntervalSeconds
---

## Configure Step Retries for Transient Failures

Steps can automatically retry on failure with exponential backoff. This handles transient failures like network issues.

**Incorrect (manual retry logic):**

```typescript
async function fetchData() {
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      return await fetch("https://api.example.com").then(r => r.json());
    } catch (e) {
      if (attempt === 2) throw e;
      await new Promise(r => setTimeout(r, 2 ** attempt * 1000));
    }
  }
}
```

**Correct (built-in retries with `DBOS.runStep`):**

```typescript
async function fetchData() {
  return await fetch("https://api.example.com").then(r => r.json());
}

async function myWorkflowFn() {
  const data = await DBOS.runStep(fetchData, {
    name: "fetchData",
    retriesAllowed: true,
    maxAttempts: 10,
    intervalSeconds: 1,
    backoffRate: 2,
  });
}
const myWorkflow = DBOS.registerWorkflow(myWorkflowFn);
```

With an inline arrow function:

```typescript
async function myWorkflowFn() {
  const data = await DBOS.runStep(
    () => fetch("https://api.example.com").then(r => r.json()),
    { name: "fetchData", retriesAllowed: true, maxAttempts: 10 }
  );
}
```

Retry parameters:
- `retriesAllowed`: Enable automatic retries (default: `false`)
- `maxAttempts`: Maximum number of attempts, including the first (default: `3`)
- `intervalSeconds`: Initial delay between retries in seconds (default: `1`)
- `backoffRate`: Multiplier for exponential backoff (default: `2`)
- `maxIntervalSeconds` (5.8+): Cap on the delay between retries (default: `3600`, one hour; earlier versions use a fixed one-hour cap). `0` retries without waiting
- `shouldRetry`: Optional predicate for selective retries (see below)
- `durableRetries`: Checkpoint every attempt so a recovered workflow resumes the step from its latest attempt (default: `false`, see below)
- `timeoutMS`: Per-attempt timeout; if `retriesAllowed` is `true`, a timed-out attempt is retried like any other failure (see `step-timeouts.md`)

With defaults (`maxAttempts: 3`), retries happen after 1s and 2s; with a higher `maxAttempts`, the delay keeps doubling (4s, 8s, ...) up to `maxIntervalSeconds`.

If the step fails on all `maxAttempts` attempts, a `DBOSMaxStepRetriesError` is thrown to the calling workflow.

### Filtering Retries With `shouldRetry`

By default every error is retried. Use `shouldRetry` to skip retries for non-transient errors like validation failures or 4xx responses. The predicate receives the thrown error; returning `false` (or a Promise resolving to `false`) re-throws it immediately without further retries.

**Incorrect (retrying non-transient errors wastes attempts):**

```typescript
await DBOS.runStep(
  async () => {
    const r = await fetch(`https://api.example.com/users/${userId}`);
    if (!r.ok) throw new HTTPError(r.status);  // 404 retries 10 times before failing
    return r.json();
  },
  { name: "fetchUser", retriesAllowed: true, maxAttempts: 10 }
);
```

**Correct (only retry transient failures):**

```typescript
class HTTPError extends Error {
  constructor(public status: number) { super(`HTTP ${status}`); }
}

await DBOS.runStep(
  async () => {
    const r = await fetch(`https://api.example.com/users/${userId}`);
    if (!r.ok) throw new HTTPError(r.status);
    return r.json();
  },
  {
    name: "fetchUser",
    retriesAllowed: true,
    maxAttempts: 10,
    shouldRetry: (e) => !(e instanceof HTTPError && e.status >= 400 && e.status < 500),
  }
);
```

The predicate may be async, and works identically with `runStep`, `registerStep`, and `@DBOS.step`:

```typescript
async function isRetryable(error: unknown): Promise<boolean> {
  return !(error instanceof FatalError);
}

class Example {
  @DBOS.step({ retriesAllowed: true, maxAttempts: 10, shouldRetry: isRetryable })
  static async fetchData() {
    // ...
  }
}
```

Notes:
- If the predicate itself throws or rejects, that error becomes the step's failure and propagates to the workflow.
- `shouldRetry` is ignored when `retriesAllowed` is `false`.

### Durable Retries for Long Retry Windows

By default a step retries in memory and only its final outcome is checkpointed: if the process crashes mid-retry, the recovered workflow starts the step over from its first attempt. For steps that retry over long periods, set `durableRetries: true`: every attempt is checkpointed and each wait between attempts is a durable sleep, so recovery resumes from the latest attempt and an interrupted wait continues for only its remaining time.

**Incorrect (hours of retries restart from attempt 1 after a crash):**

```typescript
const chargeCard = DBOS.registerStep(
  async (orderID: string) => payments.charge(orderID),
  { name: "chargeCard", retriesAllowed: true, maxAttempts: 10, intervalSeconds: 60 },
);
```

**Correct (durable retries):**

```typescript
const chargeCard = DBOS.registerStep(
  async (orderID: string) => payments.charge(orderID),
  {
    name: "chargeCard",
    retriesAllowed: true,
    durableRetries: true,
    maxAttempts: 10,
    intervalSeconds: 60,
    maxIntervalSeconds: 3600,
  },
);
```

- Requires `retriesAllowed: true`. Works with `runStep`, `registerStep`, and `@DBOS.step`, but not with a step reservation (a reservation holds a single step ID)
- Every error the step throws must be serializable; otherwise the step fails immediately with `DBOSUnserializableStepError`
- The step uses `2 * maxAttempts - 1` step IDs whether or not it needs every attempt. `DBOS.listWorkflowSteps` shows each failed attempt with its error, followed by a `DBOS.sleep` step for the wait
- Requires DBOS TypeScript 5.8+

Reference: [Configurable Retries](https://docs.dbos.dev/typescript/tutorials/step-tutorial#configurable-retries)
