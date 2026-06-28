# Delta Lake Optimization Guide

Practical defaults the engineering and analytics agents apply.

## Layout

- Prefer **liquid clustering** (`CLUSTER BY`) over static `PARTITIONED BY` for new
  tables — it avoids small-file and over-partitioning problems and adapts to query
  patterns. Use Hive partitioning only for very large, well-understood partition keys.
- Avoid partitioning tables under ~1 TB; it usually hurts more than it helps.
- Cluster/partition on the columns most used in filters and joins.

## Maintenance

- Run `OPTIMIZE` (and rely on predictive optimization where available) to compact
  small files. Schedule it; don't do it ad hoc in pipelines.
- `VACUUM` with a retention window that respects time-travel / DR requirements
  (default 7 days; never lower without sign-off — it breaks rollback).
- Enable `delta.autoOptimize.optimizeWrite` and `autoCompact` on high-write tables.

## Ingestion

- **Auto Loader** (`cloudFiles`) for incremental file ingestion: schema inference +
  evolution, exactly-once via checkpoints. Prefer file notification mode at scale.
- **MERGE** for CDC/upserts into Silver; deduplicate within the batch first.
- Keep Bronze append-only and source-faithful; do transformations in Silver.

## Performance

- Read only needed columns; rely on Delta data skipping (stats on first 32 cols).
- Use Z-order only when not using liquid clustering, on high-cardinality filter cols.
- For Databricks SQL: right-size the warehouse, enable result caching, use
  materialized views for expensive recurring Gold aggregates.
- Broadcast small dimension tables in joins; watch for skew on large joins.

## Quality

- Express data quality as **DLT expectations** (`@dlt.expect_or_drop`, `_or_fail`)
  rather than scattered asserts.
- Add table constraints (`NOT NULL`, `CHECK`) where the contract is firm.
