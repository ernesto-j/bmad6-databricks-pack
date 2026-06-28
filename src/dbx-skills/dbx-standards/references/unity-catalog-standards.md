# Unity Catalog Standards

Shared governance baseline every agent in this pack must respect.

## Namespace: three levels, always

`catalog.schema.table` — never rely on the legacy `hive_metastore`. Reference
tables with their full three-level name in shared/production code.

Recommended catalog strategy (choose one and document it in the project):
- **By environment**: `dev`, `tst`, `prd` catalogs, mirrored schemas. Promote by
  re-pointing, not by renaming.
- **By domain** (data-mesh): one catalog per business domain, `_dev`/`_prd`
  suffix or separate workspaces per environment.

## Schema = medallion layer

Within a catalog, use schemas to express the medallion layer per domain:
- `bronze` — raw, append-only, source-faithful (include ingestion metadata columns)
- `silver` — cleansed, conformed, deduplicated, typed
- `gold` — business-ready dimensional / semantic models

## Storage

- Prefer **managed tables** under a catalog/schema **managed location** unless
  there is a specific reason for external tables.
- External locations + storage credentials are defined once by the platform
  engineer (Marcus); engineers reference them, they do not create new credentials.

## Access control (least privilege)

- Grant to **groups**, never to individual users.
- Default deny. Grant `USE CATALOG` / `USE SCHEMA` explicitly, then table grants.
- Sensitive data: apply **row filters** and **column masks** at the UC level, not
  in views that can be bypassed.
- Use **tags** for classification (`pii`, `phi`, `sensitivity=high`) and drive
  attribute-based policies from them.

## Lineage & audit

- Lineage is automatic in UC when reads/writes go through supported interfaces —
  do not break it with raw file paths where a table reference works.
- Audit, lineage, and access history live in **system tables** (`system.access`,
  `system.billing`, `system.lineage`). Governance and platform reporting reads
  from there, not from bespoke logging.

## Naming

- objects: `snake_case`, lowercase. No spaces, no reserved words.
- tables: singular business entity for dims (`dim_patient`), `fact_` prefix for facts.
- pipelines/jobs: `<domain>_<layer>_<purpose>` (e.g. `claims_silver_dedupe`).
