---
title: Archive Workflow History to Parquet
impact: MEDIUM
impactDescription: Keeps a permanent, queryable copy of workflow history while retention trims the system database
tags: enterprise, archive, archiving, workflow_archive, ParquetArchive, parquet, duckdb, s3, retention, import_archived_workflow
---

## Archive Workflow History to Parquet

Workflow archiving, a DBOS Enterprise Extensions feature, exports a permanent copy of completed workflows (inputs, outputs, steps, events, messages, and streams) to Parquet files in object storage. Archived workflows can be queried from code or the DBOS Console and imported back into the system database.

Install the archive extra (adds pyarrow and DuckDB), then set `workflow_archive` (see [enterprise-overview](enterprise-overview.md) for keys):

```shell
pip install "dbos[enterprise]" "dbos-enterprise[archive]"
```

**Incorrect (archive configured in only some processes):**

```python
# API process: no workflow_archive. Retention running here can delete
# workflows before they are archived.
config: DBOSConfig = {
    "name": "dbos-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
}
```

**Correct (every process configures the archive):**

```python
from dbos import DBOS, DBOSConfig
from dbos_enterprise.archive import ParquetArchive

config: DBOSConfig = {
    "name": "dbos-app",
    "system_database_url": os.environ.get("DBOS_SYSTEM_DATABASE_URL"),
    "conductor_key": os.environ.get("DBOS_CONDUCTOR_KEY"),
    "workflow_archive": ParquetArchive("s3://my-bucket/dbos-archive"),
}
DBOS(config=config)
```

Processes that should mark their workflows for archiving but not write or read the archive use `ParquetArchive(uri, active_archiver=False)`; they need no storage credentials. At least one process must be an active archiver. Archiving is not supported on a sharded system database or CockroachDB.

### Storage Locations

- **S3**: `s3://bucket/prefix`. Writes use pyarrow's default S3 credentials, reads DuckDB's credential chain. For other credentials pass `filesystem=pyarrow.fs.S3FileSystem(...)` (writes) and `duckdb_secret={...}` (reads).
- **GCS**: `gs://bucket/prefix`. Writes use application default credentials; reads need a service-account HMAC key: `duckdb_secret={"KEY_ID": ..., "SECRET": ...}`.
- **Azure**: `abfs://container@account.dfs.core.windows.net/prefix`.
- **Local directory**: a path, for development and testing.

### How It Works

When a workflow reaches `SUCCESS`, `ERROR`, `CANCELLED`, or `MAX_RECOVERY_ATTEMPTS_EXCEEDED`, DBOS marks it for archiving. One process per application archives at a time (others take over if it stops), writing every 10 minutes, every 100,000 workflows, or when a file reaches 128 MB, whichever is first (`max_flush_interval`, `max_flush_workflows`, `target_file_bytes`). After a crash a workflow may be archived twice; reads ignore the duplicate. Each archived copy is a **snapshot** identified by workflow ID and `completed_at`; a resumed workflow is archived again as a new snapshot.

With an archive configured, [retention](enterprise-overview.md#workflow-retention) deletes only archived workflows, but only when it runs in a process configured with the archive. On a shared system database, configure every application with an archive.

### Reading and Importing

```python
archive = ParquetArchive("s3://my-bucket/dbos-archive")

failed = archive.list_workflows(
    status="ERROR",
    completed_after="2026-11-01T00:00:00Z",
    application_name="dbos-app",
    limit=20,
)
for workflow in failed:
    steps = archive.list_workflow_steps(workflow.workflow_id, workflow.completed_at)
    events = archive.get_events(workflow.workflow_id, workflow.completed_at)

# Copy a snapshot back into the system database
handle = DBOS.import_archived_workflow(workflow.workflow_id, workflow.completed_at)
```

- `list_workflows` takes the filters of `DBOS.list_workflows`, newest first, but `limit` is **required**, and `sort_desc=False` and `workflow_id_prefix` aren't supported (`ValueError`). Give lookups by ID or parent a narrow `completed_after`/`completed_before`, or they may read every file. A listing over its timeout (`query_timeout_sec`, default `observability_query_timeout_sec`, else 30 s) raises `ArchiveQueryTimeoutError`.
- Other reads, all by `(workflow_id, completed_at)` where `completed_at` is epoch milliseconds: `get_workflow_status`, `list_workflow_steps`, `get_events`, `get_notifications`, `read_stream(workflow_id, completed_at, key)`.
- `DBOS.import_archived_workflow` (and `_async`, and `DBOSClient.import_archived_workflow` with `workflow_archive` set on the client) raises `DBOSWorkflowArchiveNotConfiguredError`, `DBOSNonExistentWorkflowError`, or `DBOSWorkflowIDInUseError`. The imported workflow's `completed_at` is the import time. From workflow code, the import runs as a step.
- Archive errors (`ArchiveQueryTimeoutError`, `ArchiveInactiveError`, `ArchiveExtensionMissingError`) import from `dbos_enterprise.archive`.

### Deployment

DuckDB downloads the extensions it needs (`httpfs` and `aws` for S3, `httpfs` for GCS, `azure` for Azure) on first use. If the application can't download at runtime, install them in the image and turn downloads off:

```shell
python -m dbos_enterprise.archive.install_extensions --uri s3://my-bucket/dbos-archive
```

```python
ParquetArchive("s3://my-bucket/dbos-archive", allow_extension_download=False)
```

With `--dir`, set `extension_directory` to the same directory.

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

Reference: [Workflow Archiving](https://docs.dbos.dev/python/tutorials/workflow-archiving)
