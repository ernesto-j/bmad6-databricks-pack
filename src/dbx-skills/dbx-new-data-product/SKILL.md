---
name: dbx-new-data-product
description: Add one domain pipeline plus semantic model and dashboard to an existing governed lakehouse.
---

# New Data Product (Databricks workflow)

## Overview

Orchestrates the **New Data Product** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-new-data-product.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# New Data Product Workflow
# Add one domain / medallion pipeline to an existing Databricks Lakehouse.

metadata:
  workflow_name: "New Data Product"
  workflow_id: "new-data-product"
  version: "1.0"
  description: "Add a single new data product (domain pipeline + semantic model + dashboard) to an existing, already-governed Databricks Lakehouse."
  scope: "Incremental delivery on an existing platform (assumes UC + CI/CD already exist)"
  approach: "Lightweight sequential hand-offs; reuse existing platform/governance foundations"

agents_involved:
  - technical-ba         # Mary
  - data-architect       # Maya
  - data-engineer        # Alex
  - data-governance      # Diana
  - analytics-engineer   # Sophia
  - bi-specialist        # Riley

phases:
  phase_1_requirements:
    name: "Requirements & Source-to-Target"
    lead: technical-ba          # /mary
    deliverables:
      - "Problem statement, KPIs, and consumers for this product"
      - "Source-to-target mapping and data contract for the new sources"
      - "User stories with acceptance criteria; data quality rules"
    handoff_to: data-architect

  phase_2_fit_to_architecture:
    name: "Fit to Existing Architecture"
    lead: data-architect        # /maya
    deliverables:
      - "Target catalog/schema placement in the existing namespace"
      - "Medallion design for this domain; reuse vs new shared dimensions"
      - "Performance/layout decisions (liquid clustering keys)"
    handoff_to: data-engineer

  phase_3_build:
    name: "Pipeline Build"
    lead: data-engineer          # /alex
    deliverables:
      - "Auto Loader ingestion → Bronze"
      - "Silver conform/dedupe with DLT expectations; MERGE/CDC as needed"
      - "Gold tables; Workflow/DLT scheduled and deployed via Asset Bundles"
      - "Reconciliation + validation results"
    handoff_to: data-governance

  phase_4_govern:
    name: "Govern the Product"
    lead: data-governance        # /diana
    deliverables:
      - "Grants for the new objects (group-based, least privilege)"
      - "Classification tags, row filters / column masks for sensitive fields"
      - "Lineage verified; added to audit/compliance reporting"
    handoff_to: analytics-engineer

  phase_5_semantic_layer:
    name: "Semantic Model"
    lead: analytics-engineer     # /sophia
    deliverables:
      - "Gold dimensional model + metric definitions for this product"
      - "Materialized views/aggregates; RLS at consumption"
    handoff_to: bi-specialist

  phase_6_visualisation:
    name: "Dashboard"
    lead: bi-specialist          # /riley
    deliverables:
      - "Dashboard/report answering the product's business questions"
      - "Performance tuning and accessibility check; consumer hand-off"

success_criteria:
  - "New product live source→dashboard without disturbing existing products"
  - "Fits the existing UC namespace and governance model"
  - "Shipped via the existing CI/CD; cost-tagged"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
