---
title: Archive Workflow History to Parquet
impact: MEDIUM
impactDescription: Keeps a permanent, queryable copy of workflow history while retention trims the system database
tags: enterprise, archive, archiving, workflowArchive, ParquetArchive, parquet, duckdb, s3, retention, importArchivedWorkflow
---

## Archive Workflow History to Parquet

Workflow archiving, a DBOS Enterprise Extensions feature, exports a permanent copy of completed workflows (inputs, outputs, steps, events, messages, and streams) to Parquet files in object storage. Archived workflows can be queried from code or the DBOS Console and imported back into the system database. It requires Node.js 20.19+ (22.12+ on Node.js 22).

Install the extensions, DuckDB, and hyparquet-writer, plus the AWS SDK for an S3 or GCS archive. Then set `workflowArchive` (see `enterprise-overview.md` for keys):

```shell
npm install @dbos-inc/dbos-enterprise @duckdb/node-api hyparquet-writer
npm install @aws-sdk/client-s3 @aws-sdk/lib-storage
```

**Incorrect (archive configured in only some processes):**

```typescript
// API process: no workflowArchive. Retention running here can delete
// workflows before they are archived.
DBOS.setConfig({
  name: "dbos-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
});
```

**Correct (every process configures the archive):**

```typescript
import { DBOS } from "@dbos-inc/dbos-sdk";
import { ParquetArchive } from "@dbos-inc/dbos-enterprise";

DBOS.setConfig({
  name: "dbos-app",
  systemDatabaseUrl: process.env.DBOS_SYSTEM_DATABASE_URL,
  workflowArchive: new ParquetArchive("s3://my-bucket/dbos-archive"),
});
await DBOS.launch({ conductorKey: process.env.DBOS_CONDUCTOR_KEY });
```

Processes that should mark their workflows for archiving but not write or read the archive use `new ParquetArchive(uri, { activeArchiver: false })`; they need no storage credentials, DuckDB, hyparquet-writer, or AWS SDK. At least one process must be an active archiver, which throws at construction if a package it needs isn't installed. Archiving is not supported on a sharded system database or CockroachDB.

### Storage Locations

- **S3**: `s3://bucket/prefix`. Writes use the AWS SDK's default credential chain in the bucket's region, reads DuckDB's credential chain. For other credentials pass `s3Client` (writes) and `duckdbSecret` (reads).
- **GCS**: `gs://bucket/prefix`, through its S3-compatible API, with a service-account HMAC key: `duckdbSecret: { KEY_ID: ..., SECRET: ... }`.
- **Local directory**: a path, for development and testing.
- Azure Blob Storage isn't supported in TypeScript yet.

### How It Works

When a workflow reaches `SUCCESS`, `ERROR`, `CANCELLED`, or `MAX_RECOVERY_ATTEMPTS_EXCEEDED`, DBOS marks it for archiving. One process per application archives at a time (others take over if it stops), writing every 10 minutes, every 100,000 workflows, or when a file reaches 128 MB, whichever is first (`maxFlushIntervalMs`, `maxFlushWorkflows`, `targetFileBytes`). After a crash a workflow may be archived twice; reads ignore the duplicate. Each archived copy is a **snapshot** identified by workflow ID and `completedAt`; a resumed workflow is archived again as a new snapshot.

With an archive configured, [retention](enterprise-overview.md#workflow-retention) deletes only archived workflows, but only when it runs in a process configured with the archive. On a shared system database, configure every application with an archive.

### Reading and Importing

```typescript
const archive = new ParquetArchive("s3://my-bucket/dbos-archive");

const failed = await archive.listWorkflows({
  status: "ERROR",
  completedAfter: "2026-11-01T00:00:00Z",
  applicationName: "dbos-app",
  limit: 20,
});
for (const workflow of failed) {
  const steps = await archive.listWorkflowSteps(workflow.workflowID, workflow.completedAt!);
  const events = await archive.getEvents(workflow.workflowID, workflow.completedAt!);
}

// Copy a snapshot back into the system database
const handle = await DBOS.importArchivedWorkflow(workflow.workflowID, workflow.completedAt!);
```

- `listWorkflows` takes the filters of `DBOS.listWorkflows`, newest first, but `limit` is **required**, and `sortDesc: false` throws `UnsupportedArchiveQueryError`. Give lookups by ID or parent a narrow `completedAfter`/`completedBefore`, or they may read every file. A listing over its timeout (`queryTimeoutMs`, default `observabilityQueryTimeoutMs`, else 30 s) throws `ArchiveQueryTimeoutError`.
- Other reads, all by `(workflowID, completedAt)` where `completedAt` is epoch milliseconds: `getWorkflowStatus`, `listWorkflowSteps`, `getEvents`, `getNotifications`, `readStream<T>(workflowID, completedAt, key)`.
- `DBOS.importArchivedWorkflow` (and `DBOSClient.importArchivedWorkflow` with `workflowArchive` set on the client) throws `DBOSWorkflowArchiveNotConfiguredError`, `DBOSNonExistentWorkflowError`, or `DBOSWorkflowIDInUseError`. The imported workflow's `completedAt` is the import time. From workflow code, the import runs as a step.
- Archive errors (`ArchiveQueryTimeoutError`, `UnsupportedArchiveQueryError`, `ArchiveInactiveError`, `ArchiveExtensionMissingError`) import from `@dbos-inc/dbos-enterprise`.

### Deployment

- **DuckDB extensions**: reads need `httpfs` and `aws` for S3, `httpfs` for GCS, downloaded on first use. If the application can't download at runtime, install them in the image with `npx dbos-archive-install-extensions --uri s3://my-bucket/dbos-archive` and construct the archive with `{ allowExtensionDownload: false }` (with `--dir`, set `extensionDirectory` to match).
- **Concurrent reads**: each archive read holds a libuv thread (4 by default). If the app serves several at once, for example to the DBOS Console, raise the pool: `UV_THREADPOOL_SIZE=16 node dist/main.js`.
- **Bundlers**: mark `@duckdb/node-api` as external, for example in webpack:

```javascript
module.exports = {
  // ...
  externals: { "@duckdb/node-api": "commonjs @duckdb/node-api" },
};
```

### Querying From Other Tools

The layout is stable (new versions only add columns): `<root>/_layout.json` plus datasets `workflows`, `steps`, `events`, `events_history`, `notifications`, `streams`, each partitioned by `completed_date=YYYY-MM-DD` with files `part-<first>-<last>-<tag>.parquet`. Query one dataset at a time with a glob ending in `*.parquet`; keep one row per snapshot (greatest file name) and, for the latest snapshot per workflow, the greatest `completed_at`. Values are text encoded by each row's `serialization` column; use portable serialization to read them from other languages.

```sql
SELECT * EXCLUDE (rank)
FROM (
  SELECT *, row_number() OVER (
    PARTITION BY workflow_uuid ORDER BY completed_at DESC, filename DESC
  ) AS rank
  FROM read_parquet(
    's3://my-bucket/dbos-archive/workflows/*/*.parquet',
    hive_partitioning = true,
    filename = true
  )
)
WHERE rank = 1;
```

Reference: [Workflow Archiving](https://docs.dbos.dev/typescript/tutorials/workflow-archiving)
