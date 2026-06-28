---
name: dbx-greenfield-lakehouse
description: Stand up a new Databricks platform from zero to a first data product.
---

# Greenfield Lakehouse (Databricks workflow)

## Overview

Orchestrates the **Greenfield Lakehouse** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-greenfield-lakehouse.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Greenfield Lakehouse Workflow
# Stand up a new Databricks Lakehouse platform end-to-end.

metadata:
  workflow_name: "Greenfield Lakehouse Build"
  workflow_id: "greenfield-lakehouse"
  version: "1.0"
  description: "End-to-end stand-up of a new Databricks Lakehouse: requirements, architecture, platform foundation, governance, first medallion build, semantic layer, and dashboards."
  scope: "New Databricks platform from zero to a first production-ready data product"
  approach: "Sequential phases with clear agent hand-offs; honor AGENTS.md standards throughout"

agents_involved:
  - technical-ba         # Mary
  - data-architect       # Maya
  - data-platform-engineer  # Marcus
  - data-governance      # Diana
  - data-engineer        # Alex
  - analytics-engineer   # Sophia
  - bi-specialist        # Riley
  - data-scientist       # Dr. Elena (optional)

phases:
  phase_1_requirements:
    name: "Requirements & Scope"
    lead: technical-ba          # /mary
    deliverables:
      - "Business requirements / problem statement and success metrics"
      - "Priority use cases, source systems, and stakeholders"
      - "Source-to-target intent and high-level data contracts"
      - "Initial backlog of user stories with acceptance criteria"
    handoff_to: data-architect

  phase_2_architecture:
    name: "Lakehouse Architecture"
    lead: data-architect        # /maya
    deliverables:
      - "Unity Catalog namespace strategy (catalog.schema.table) per environment/domain"
      - "Medallion (Bronze/Silver/Gold) design for priority domains"
      - "Workspace topology and SQL warehouse sizing"
      - "Storage (managed vs external) and credential strategy"
    handoff_to: [data-platform-engineer, data-governance]

  phase_3_platform_foundation:
    name: "Platform Foundation (parallel)"
    parallel_tracks:
      platform:
        lead: data-platform-engineer   # /marcus
        deliverables:
          - "Workspace(s) provisioned; Unity Catalog metastore configured"
          - "Cluster policies, instance pools, serverless config"
          - "Networking (Private Link, IP access lists) and secrets"
          - "Asset Bundles CI/CD skeleton and cost tagging"
      governance:
        lead: data-governance           # /diana
        deliverables:
          - "Catalog/schema grant model (group-based, least privilege)"
          - "Tag-based classification, row filters, column masks for sensitive data"
          - "Lineage + audit reporting from system tables"
    exit_criteria:
      - "Platform operational; UC governance enforced; deploys run via CI/CD"

  phase_4_data_build:
    name: "First Medallion Build"
    lead: data-engineer          # /alex
    deliverables:
      - "Bronze ingestion via Auto Loader (schema evolution, checkpoints)"
      - "Silver conformed/deduped models with DLT expectations"
      - "Gold business-ready tables; Workflows/DLT orchestrated"
      - "Data validation and reconciliation"
    handoff_to: analytics-engineer

  phase_5_semantic_layer:
    name: "Semantic Layer"
    lead: analytics-engineer     # /sophia
    deliverables:
      - "Gold dimensional/semantic model and metric definitions"
      - "Materialized views / aggregates for performance"
      - "UC row-level security applied at consumption"
    handoff_to: bi-specialist

  phase_6_visualisation:
    name: "Dashboards & Enablement"
    lead: bi-specialist          # /riley
    deliverables:
      - "DBSQL / AI-BI dashboards (or Power BI on Databricks SQL)"
      - "Genie space for self-service; accessibility-checked theme"
      - "User enablement and report performance tuning"

  phase_7_ml_optional:
    name: "ML Foundation (optional)"
    lead: data-scientist         # /elena
    optional: true
    deliverables:
      - "MLflow tracking + Unity Catalog model registry"
      - "Feature Store tables; baseline model + serving plan"

success_criteria:
  - "A governed, end-to-end data product live from source to dashboard"
  - "All objects in Unity Catalog three-level namespace; medallion layering respected"
  - "Deployment via Asset Bundles; compute under cluster policies and tagged for cost"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
