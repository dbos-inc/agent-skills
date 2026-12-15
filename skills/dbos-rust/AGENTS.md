# dbos-rust

> **Note:** `CLAUDE.md` is a symlink to this file.

## Overview

DBOS Rust SDK (the dbos crate) for building reliable, fault-tolerant applications with durable workflows. Use this skill when starting a new DBOS application, writing Rust code with DBOS, creating workflows and steps, using queues, using the DBOS Client from external applications, connecting to DBOS Conductor, using DBOS Enterprise Extensions (the dbos-enterprise crate), or building Rust applications that need to be resilient to failures.

## Structure

```
dbos-rust/
  SKILL.md       # Main skill file - read this first
  AGENTS.md      # This navigation guide
  CLAUDE.md      # Symlink to AGENTS.md
  references/    # Detailed reference files
```

## Usage

1. Read `SKILL.md` for the main skill instructions
2. Browse `references/` for detailed documentation on specific topics
3. Reference files are loaded on-demand - read only what you need

## Reference Categories

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Lifecycle | CRITICAL | `lifecycle-` |
| 2 | Workflow | CRITICAL | `workflow-` |
| 3 | Step | HIGH | `step-` |
| 4 | Queue | HIGH | `queue-` |
| 5 | Communication | MEDIUM | `comm-` |
| 6 | Pattern | MEDIUM | `pattern-` |
| 7 | Testing | LOW-MEDIUM | `test-` |
| 8 | Client | MEDIUM | `client-` |
| 9 | Advanced | LOW | `advanced-` |
| 10 | Enterprise | MEDIUM | `enterprise-` |

Reference files are named `{prefix}-{topic}.md` (e.g., `query-missing-indexes.md`).

## Available References

**Advanced** (`advanced-`):
- `references/advanced-application-versions.md`
- `references/advanced-interops.md`
- `references/advanced-patching.md`
- `references/advanced-serialization.md`
- `references/advanced-shared-database.md`
- `references/advanced-versioning.md`

**Client** (`client-`):
- `references/client-enqueue.md`
- `references/client-setup.md`

**Communication** (`comm-`):
- `references/comm-events.md`
- `references/comm-messages.md`
- `references/comm-streaming.md`

**Enterprise** (`enterprise-`):
- `references/enterprise-external-storage.md`
- `references/enterprise-overview.md`
- `references/enterprise-suspend.md`

**Lifecycle** (`lifecycle-`):
- `references/lifecycle-config.md`
- `references/lifecycle-runtimes.md`

**Pattern** (`pattern-`):
- `references/pattern-debouncing.md`
- `references/pattern-delayed-execution.md`
- `references/pattern-idempotency.md`
- `references/pattern-scheduled.md`
- `references/pattern-sleep.md`

**Queue** (`queue-`):
- `references/queue-basics.md`
- `references/queue-concurrency.md`
- `references/queue-deduplication.md`
- `references/queue-listening.md`
- `references/queue-partitioning.md`
- `references/queue-priority.md`
- `references/queue-rate-limiting.md`

**Step** (`step-`):
- `references/step-basics.md`
- `references/step-concurrency.md`
- `references/step-retries.md`

**Testing** (`test-`):
- `references/test-setup.md`

**Workflow** (`workflow-`):
- `references/workflow-attributes.md`
- `references/workflow-background.md`
- `references/workflow-capture.md`
- `references/workflow-concurrency.md`
- `references/workflow-constraints.md`
- `references/workflow-control.md`
- `references/workflow-determinism.md`
- `references/workflow-errors.md`
- `references/workflow-introspection.md`
- `references/workflow-timeout.md`

---

*42 reference files across 10 categories*