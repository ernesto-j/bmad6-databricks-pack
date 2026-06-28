---
name: dbx-lakehouse-architecture-audit
description: Evidence-based, scored assessment of an existing Databricks platform with prioritised findings and a roadmap. Its discovery phase also produces a reusable current-state documentation pack (brownfield onboarding) that other dbx workflows consume.
---

# Lakehouse Architecture Audit (Databricks workflow)

## Overview

Orchestrates the **Lakehouse Architecture Audit** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-lakehouse-architecture-audit.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Lakehouse Architecture Audit Workflow
# Systematic assessment of an existing Databricks Lakehouse platform.

metadata:
  workflow_name: "Lakehouse Architecture Audit"
  workflow_id: "lakehouse-architecture-audit"
  version: "1.0"
  description: "Structured, evidence-based audit of an existing Databricks platform across security, cost, performance, data quality, governance, and reliability/DevOps — producing scored findings, prioritised recommendations, and an executive business case. Phase 1 also produces a reusable current-state documentation pack (brownfield onboarding). Adapted from the Fabric 155-point architecture-audit."
  scope: "Brownfield assessment AND brownfield documentation; works with repo access OR documentation-only"
  approach: "Elicitation-driven phases (Discovery → Assessment → Analysis → Recommendations → Reporting). REQUIRES user interaction; never invent findings. Documenting (phase 1) is kept distinct from judging (phases 2+): phase 1 captures the estate as-is; later phases score and recommend."

agents_involved:
  - data-architect       # Maya (lead)
  - technical-ba         # Mary (co-lead, elicitation)
  - data-platform-engineer  # Marcus (cost/compute/reliability)
  - data-governance      # Diana (security/compliance/lineage)
  - data-engineer        # Alex (pipelines/data quality)

assessment_dimensions:
  - "Unity Catalog & governance (namespace, grants, classification, lineage, audit)"
  - "Security & compliance (network, secrets, PII, regulatory — GDPR/HIPAA/Privacy Act)"
  - "Cost & capacity (DBU spend, cluster policies, serverless vs classic, warehouse sizing)"
  - "Performance (Delta layout, clustering, caching, query/job efficiency)"
  - "Data quality & reliability (DLT expectations, monitoring, SLAs, incident handling)"
  - "Engineering & DevOps (Asset Bundles/CI-CD, testing, environments, IaC)"
  - "Architecture & scalability (medallion adherence, multi-workspace, Delta Sharing)"

phases:
  phase_1_discovery:
    name: "Discovery, Intake & Current-State Documentation"
    lead: technical-ba          # /mary (with Maya)
    standalone: "Can be run on its own as brownfield onboarding — produces the Current-State Documentation Pack without the scored assessment. Other dbx workflows (new-data-product, migrations, cost review) consume this pack as input."
    deliverables:
      - "Audit scope, objectives, and stakeholders agreed"
      - "Access model (repo + workspace, or documentation-only)"
      - "Current-state inventory: workspaces, catalogs/schemas, pipelines (DLT/Jobs), warehouses, clusters, system.billing access"
      - "Current-State Documentation Pack (reusable artifact):"
      - "  - Platform topology & 'how it works' narrative (workspaces, metastore, medallion layout)"
      - "  - Data dictionary / catalog of key tables (owner, grain, source, consumers)"
      - "  - Lineage map (source → bronze → silver → gold → consumption) from UC lineage"
      - "  - Integration & dependency map (sources, downstream apps/reports, schedules)"
      - "  - Known issues / tech-debt register (captured, not yet scored)"

  phase_2_assessment:
    name: "Assessment (scored checklist)"
    lead: data-architect        # /maya
    participants: [data-platform-engineer, data-governance, data-engineer]
    deliverables:
      - "Per-dimension scored checklist (PASS / PARTIAL / FAIL / N-A) with evidence"
      - "Security & compliance findings (Diana)"
      - "Cost & performance findings (Marcus)"
      - "Data quality & pipeline reliability findings (Alex)"

  phase_3_analysis:
    name: "Analysis & Prioritisation"
    lead: data-architect        # /maya
    deliverables:
      - "Risk-weighted scoring and heatmap across dimensions"
      - "Root-cause grouping of findings; quick wins vs structural issues"
      - "Quantified impact: cost $/yr, performance gains, risk exposure"

  phase_4_recommendations:
    name: "Recommendations & Roadmap"
    lead: data-architect        # /maya
    deliverables:
      - "Prioritised remediation backlog (effort vs impact)"
      - "Target-state recommendations per dimension"
      - "Phased roadmap with owners and a value/ROI estimate"

  phase_5_reporting:
    name: "Reporting"
    lead: technical-ba          # /mary
    deliverables:
      - "Technical assessment report (scored, with evidence)"
      - "Security & compliance report"
      - "Cost & performance optimisation review"
      - "Executive summary / business case with ROI and roadmap"

success_criteria:
  - "Current-State Documentation Pack captures the estate as-is (topology, data dictionary, lineage, dependencies) — reusable by other workflows"
  - "Every finding backed by evidence (config, query, system-table data) — none invented"
  - "Findings scored, prioritised, and quantified (cost / risk / performance)"
  - "Actionable roadmap with owners that maps to the pack's remediation workflows"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- **Brownfield onboarding:** if the user only wants to document an existing platform (not a
  scored audit), run **phase 1 alone** and deliver the Current-State Documentation Pack, then
  stop. Keep documenting (phase 1) separate from judging (phases 2+) — do not score in phase 1.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
