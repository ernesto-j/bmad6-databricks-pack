---
name: dbx-lakehouse-transformation-program
description: Enterprise, multi-domain Databricks adoption program.
---

# Lakehouse Transformation Program (Databricks workflow)

## Overview

Orchestrates the **Lakehouse Transformation Program** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-lakehouse-transformation-program.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Lakehouse Transformation Program Workflow
# Enterprise-wide, multi-domain Databricks adoption as a program (not a single project).

metadata:
  workflow_name: "Lakehouse Transformation Program"
  workflow_id: "lakehouse-transformation-program"
  version: "1.0"
  description: "Enterprise umbrella program for standing up and scaling a Databricks Lakehouse across multiple business domains — strategy, target architecture, foundation, domain delivery waves, operating model, and value realisation. Adapted from the Fabric digital-transformation workflow."
  scope: "Multi-domain, multi-team enterprise program"
  approach: "Program-level phases that delegate per-domain delivery to the greenfield-lakehouse / new-data-product workflows"

agents_involved:
  - technical-ba         # Mary (business case, requirements, operating model)
  - data-architect       # Maya (target architecture, roadmap)
  - data-governance      # Diana (enterprise governance & compliance)
  - data-platform-engineer  # Marcus (platform foundation, cost, DevOps)
  - analytics-engineer   # Sophia
  - bi-specialist        # Riley
  - data-scientist       # Dr. Elena

phases:
  phase_1_strategy:
    name: "Strategic Assessment & Business Case"
    lead: technical-ba          # /mary
    participants: [data-architect, data-governance]
    deliverables:
      - "Current-state landscape and domain/ownership map"
      - "Business outcomes, KPIs, and target-state vision"
      - "Regulatory & compliance scope; risk register"
      - "Program business case and ROI thesis"

  phase_2_target_architecture:
    name: "Target Architecture & Roadmap"
    lead: data-architect        # /maya
    participants: [data-governance, data-platform-engineer]
    deliverables:
      - "Enterprise Unity Catalog & multi-workspace topology (data-mesh aligned)"
      - "Domain prioritisation and delivery-wave sequencing"
      - "Reference medallion patterns and shared dimensions strategy"
      - "Phased roadmap with milestones and funding"

  phase_3_foundation:
    name: "Platform & Governance Foundation"
    lead: data-platform-engineer  # /marcus
    participants: [data-governance, data-architect]
    note: "Effectively runs the greenfield-lakehouse foundation phases once, enterprise-wide"
    deliverables:
      - "Metastore, workspaces, cluster policies, networking, CI/CD"
      - "Enterprise governance: grants model, classification, lineage, audit, cost tagging"
      - "Platform landing-zone blueprint reused by every domain"

  phase_4_domain_waves:
    name: "Domain Delivery Waves"
    lead: data-architect        # /maya (per-wave hand-off to domain teams)
    note: "Each domain runs the new-data-product workflow on the shared foundation"
    deliverables:
      - "Per domain: data products delivered source→dashboard via new-data-product"
      - "Cross-domain conformed dimensions and Delta Sharing where needed"
      - "ML use cases via ml-productionisation where applicable"
      - "Wave reviews and lessons-learned feeding the next wave"

  phase_5_operating_model:
    name: "Operating Model & Enablement"
    lead: technical-ba          # /mary
    participants: [data-governance, bi-specialist]
    deliverables:
      - "Federated operating model, roles, and data-product ownership"
      - "Self-service enablement (Genie / certified datasets), training"
      - "Standards, golden paths, and intake process for new products"

  phase_6_value_realisation:
    name: "Value Realisation & Scale"
    lead: technical-ba          # /mary
    participants: [data-architect, data-platform-engineer]
    deliverables:
      - "Outcome/KPI measurement vs business case; ROI tracking"
      - "Cost-optimization-review cadence established"
      - "Next-horizon roadmap and scaling plan"

success_criteria:
  - "Multiple domains live on one governed, cost-managed platform"
  - "Federated operating model and golden paths adopted by teams"
  - "Measured business outcomes against the original business case"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
