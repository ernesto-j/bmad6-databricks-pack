---
name: dbx-unity-catalog-adoption
description: Move a legacy hive_metastore onto Unity Catalog governance.
---

# Unity Catalog Adoption (Databricks workflow)

## Overview

Orchestrates the **Unity Catalog Adoption** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-unity-catalog-adoption.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Unity Catalog Adoption Workflow
# Bring existing legacy (hive_metastore) workloads under Unity Catalog governance.

metadata:
  workflow_name: "Unity Catalog Adoption"
  workflow_id: "unity-catalog-adoption"
  version: "1.0"
  description: "Operational rollout to move existing Databricks workloads from the legacy hive_metastore onto Unity Catalog governance — inventory, target namespace design, security model, table/grant upgrade, lineage/audit, and validated cutover. This is an in-platform governance adoption, NOT a cross-platform (Synapse/Fabric) migration."
  scope: "Existing Databricks workspace(s) still on hive_metastore or partially on UC"
  approach: "Wave-based; validate and run in parallel before cutover; least disruption"

agents_involved:
  - data-governance      # Diana (lead — security model)
  - data-platform-engineer  # Marcus (metastore, compute, automation)
  - data-architect       # Maya (target namespace design)
  - data-engineer        # Alex (table upgrade & validation)

phases:
  phase_1_inventory:
    name: "Inventory & Readiness"
    lead: data-platform-engineer  # /marcus
    participants: [data-governance]
    deliverables:
      - "Inventory of hive_metastore catalogs/schemas/tables, external locations, and jobs"
      - "Cluster access-mode readiness (UC-enabled compute) assessment"
      - "Dependency map: which jobs/dashboards/models read which tables"
      - "Sensitive-data flags for classification (Diana)"

  phase_2_target_design:
    name: "Target Namespace & Storage Design"
    lead: data-architect        # /maya
    participants: [data-platform-engineer]
    deliverables:
      - "Target catalog.schema layout per environment/domain"
      - "External locations + storage credentials defined (once, by platform)"
      - "Managed vs external table decisions per dataset"

  phase_3_security_model:
    name: "Security & Governance Model"
    lead: data-governance        # /diana
    deliverables:
      - "Group-based grants mapped from legacy ACLs (least privilege)"
      - "Tag-based classification; row filters / column masks for sensitive data"
      - "Audit & lineage reporting wired to system tables"

  phase_4_upgrade:
    name: "Table & Grant Upgrade (waves)"
    lead: data-engineer          # /alex
    participants: [data-platform-engineer, data-governance]
    deliverables:
      - "Tables upgraded to UC (UCX / SYNC / CTAS as appropriate), wave by wave"
      - "Jobs/pipelines/dashboards repointed to three-level names"
      - "Grants applied; legacy ACLs retired for migrated objects"

  phase_5_validate_cutover:
    name: "Validation & Cutover"
    lead: data-engineer          # /alex
    participants: [data-governance, data-platform-engineer]
    deliverables:
      - "Row-count/checksum parity legacy vs UC; query/report parity"
      - "Parallel-run window, then cutover; hive_metastore access restricted"
      - "Lineage verified; rollback notes; sign-off"

success_criteria:
  - "Workloads run on the three-level UC namespace; hive_metastore retired for migrated objects"
  - "Grants least-privilege/group-based; sensitive data masked/filtered; lineage & audit live"
  - "Validated parity before cutover with a rollback path"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
