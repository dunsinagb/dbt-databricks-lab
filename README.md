# dbt + Databricks Lab: The CollegeCuts Pipeline, Built Twice

A working analytics pipeline for [CollegeCuts](https://college-cuts.com), my
tracker of US higher-education program cuts, suspensions, closures and faculty
layoffs. The same dataset is modelled two ways, with dbt on DuckDB and with a
Databricks medallion architecture, and the two builds are verified against
each other. I built this to learn dbt and Databricks properly: by doing the
work on real data with real defects, not on a sample dataset.

## The data

- Source of truth: the CollegeCuts Supabase database (public announcements
  with source links; only confirmed cases are tracked).
- Export: 376 records as CSV. The export itself needed repair first: 7 rows
  had unquoted commas inside a field, which is the kind of defect you only
  meet on real data.
- Known defect, deliberately visible: 4 Indiana records (Ivy Tech, University
  of Southern Indiana, Vincennes University, Indiana State University,
  announced 2026-04-01) have no source URL yet. A dbt `not_null` test on
  `source_url` fails on exactly those 4 rows. The fix belongs at the source,
  in Supabase, so the test stays red until then. A test that tells the truth
  is worth more than a green board.

## Build 1: dbt Core on DuckDB

- **Bronze:** the raw export as a seed, declared as a dbt source
  (`sources.yml`) so staging reads through `source()`, not a direct table ref.
- **Silver:** `stg_cuts`, snake_case renames, `try_cast` typing, and a
  surrogate key `cut_key` (md5 of institution, program, announcement date)
  with unique and not_null tests. 376 rows, 376 distinct keys, so the key
  proves there are no duplicate records.
- **Gold:** `mart_cuts_by_state` and `mart_cuts_by_month`. Top states:
  California 31 cuts, Pennsylvania 30 cuts and 1,751 faculty and staff
  affected.
- **Incremental model:** `fct_cuts` runs incrementally on `cut_key` with a
  90-day lookback on announcement date. Proven with a simulated correction:
  the merge updated the target record and the row count stayed 376.
- **Snapshot:** `cuts_snapshot` uses a check strategy on status, source_url
  and affected counts. It earned its keep during the build: a script error
  overwrote 3 source URLs with a placeholder, and the originals were
  restored from the snapshot and verified record by record.
- **Docs:** lineage generated with `dbt docs`.

## Build 2: Databricks medallion (Free Edition)

- **Ingestion:** the same CSV in a managed volume. Two real lessons: Delta
  rejects spaces in column names, so names are sanitized at ingestion; and
  Spark's default CSV reader split a record containing a quoted line break
  (377 rows) until `multiLine` was enabled, after which the count was
  exactly 376 with 0 broken rows.
- **Bronze, Silver, Gold** Delta tables built in SQL notebooks on a
  serverless warehouse. Silver uses the identical md5 `cut_key` recipe, so
  the two builds can be compared key for key: 376 rows, 376 distinct keys,
  the same 4 missing source URLs, and a Gold top 5 identical to the dbt
  mart (CA 31, PA 30, IL 22, OH 21, MA 20).
- **Delta Lake operations, all demonstrated on the live tables:**
  - `MERGE` for a simulated correction: exactly 1 row updated, 0 inserted,
    0 deleted.
  - `DESCRIBE HISTORY` to read the version log.
  - Time travel (`VERSION AS OF`) to read the pre-merge value.
  - `RESTORE TABLE` to roll the table back, with the merge preserved in
    history as a reverted change.
- **Refresh pipeline:** a notebook that rebuilds Bronze to Gold end to end
  from a fresh CSV export, wired to a scheduled Job. A manual run of the
  full refresh succeeded in 53 seconds. The trigger is deliberately paused:
  the source data changes when CollegeCuts publishes new cases, not daily,
  and there is no reason to spend free-tier quota reprocessing unchanged
  data. Replace the volume CSV with a fresh Supabase export and the job
  refreshes everything.
- **Git integration:** this repo is cloned into the workspace through Git
  folders; notebooks are committed and pushed from Databricks itself.

## Operating model

Supabase is the source of truth. Corrections happen there, never downstream.
Databricks (and the dbt build) are analytics layers: they can be rebuilt
from the export at any time, which is exactly what the refresh pipeline
proves.

## What this demonstrates

- dbt: sources, staging and mart modelling, schema tests (including one kept
  honestly red), an incremental model with a lookback window, a snapshot,
  docs and lineage.
- Databricks: medallion architecture, Delta Lake MERGE, history and time
  travel, Unity Catalog volumes, serverless SQL, notebooks, Git folders and
  a scheduled Workflow job.
- The habit that matters most in both: verify the same numbers two
  independent ways before trusting either.

## Stack

dbt Core 1.12.7, dbt-duckdb 1.11.1, DuckDB, Databricks Free Edition
(serverless SQL, Delta Lake, Unity Catalog), Python, SQL, GitHub.
