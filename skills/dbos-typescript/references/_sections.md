# Section Definitions

This file defines the rule categories for DBOS TypeScript best practices. Rules are automatically assigned to sections based on their filename prefix.

---

## 1. Lifecycle (lifecycle)
**Impact:** CRITICAL
**Description:** DBOS configuration, initialization, and launch patterns. Foundation for all DBOS applications.

## 2. Workflow (workflow)
**Impact:** CRITICAL
**Description:** Workflow creation, determinism requirements, background execution, and workflow IDs.

## 3. Step (step)
**Impact:** HIGH
**Description:** Step creation, retries, transactions via datasources, and when to use steps vs workflows.

## 4. Queue (queue)
**Impact:** HIGH
**Description:** Registering database-backed queues, concurrency limits, rate limiting, partitioning, priority, and runtime reconfiguration.

## 5. Communication (comm)
**Impact:** MEDIUM
**Description:** Workflow events, messages, and streaming for inter-workflow communication.

## 6. Pattern (pattern)
**Impact:** MEDIUM
**Description:** Common patterns including idempotency, scheduled workflows, debouncing, class instances, and durable objects for stateful entities such as AI agents.

## 7. Testing (test)
**Impact:** LOW-MEDIUM
**Description:** Testing DBOS applications with Jest, mocking, and integration test setup.

## 8. Client (client)
**Impact:** MEDIUM
**Description:** DBOSClient for interacting with DBOS from external applications or other DBOS applications' workflows, directly or through Conductor.

## 9. Advanced (advanced)
**Impact:** LOW
**Description:** Workflow versioning, patching, auto-upgrade, serialization, safe code upgrades, upgrading from DBOS 4.x to 5.0, and sharing a system database between applications.

## 10. Enterprise (enterprise)
**Impact:** MEDIUM
**Description:** DBOS Enterprise Extensions: installation and keys, workflow retention, suspending workflows, external storage, workflow archiving, and sharding.
