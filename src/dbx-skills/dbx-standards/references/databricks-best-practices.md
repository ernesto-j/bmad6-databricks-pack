# Databricks Lakehouse Best Practices

Cross-cutting principles shared by all six agents.

## Architecture
- One **Unity Catalog metastore per region**; workspaces attach to it.
- Medallion (Bronze/Silver/Gold) is the default; see [unity-catalog-standards.md](unity-catalog-standards.md).
- Separate environments (dev/test/prod) by catalog and/or workspace; promote via
  CI/CD, not manual copies.

## Compute
- Use **cluster policies** to enforce instance types, autoscaling bounds, tags, and
  spot/on-demand mix. End users pick from policies, not raw cluster configs.
- Prefer **serverless** (SQL warehouses, jobs, DLT) where available to cut idle cost.
- Job clusters for scheduled work; shared/interactive clusters for exploration only.
- Tag all compute for cost attribution (project, environment, owner).

## Engineering
- Declarative pipelines via **Delta Live Tables** where the shape fits; imperative
  Spark/notebooks + **Databricks Workflows** otherwise.
- Deploy notebooks/jobs/DLT/ML as code with **Databricks Asset Bundles** (or
  Terraform). No clickops in production.
- Idempotent, restartable pipelines; checkpoints for streaming.

## ML
- Track everything in **MLflow**; register production models in **Unity Catalog**
  (not the legacy workspace registry).
- Manage features in the **Feature Store**; serve via **Model Serving** endpoints.
- Monitor data + model drift with **Lakehouse Monitoring**.

## Governance & cost
- Govern through Unity Catalog grants, tags, row filters, and column masks.
- Observability and cost from **system tables** (`system.billing`, `system.access`,
  `system.lineage`), not bespoke logging.
- Least privilege, group-based grants, default deny.

## What this pack is NOT
This is a **greenfield / operational** Databricks pack. It is not a migration pack —
there is no Synapse/Fabric source-system assessment, reconciliation, dual-run, or
decommission phasing here. (The Synapse→Databricks migration team in the
`role-aware-ai-assistants` repo covers that.)
