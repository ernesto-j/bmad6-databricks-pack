---
name: dbx-cost-optimization-review
description: FinOps review of DBU spend and compute efficiency.
---

# Cost Optimization Review (Databricks workflow)

## Overview

Orchestrates the **Cost Optimization Review** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-cost-optimization-review.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Cost Optimization Review Workflow
# FinOps review of Databricks DBU spend and compute efficiency.

metadata:
  workflow_name: "Cost Optimization Review"
  workflow_id: "cost-optimization-review"
  version: "1.0"
  description: "Focused FinOps review of a Databricks environment — baseline DBU/cloud spend from system tables, find waste, and deliver a prioritised, low-risk savings plan with monitoring."
  scope: "Cost & compute efficiency on an existing platform"
  approach: "Evidence-led from system.billing and compute config; quantify every recommendation"

agents_involved:
  - data-platform-engineer  # Marcus (lead)
  - data-architect       # Maya (architecture trade-offs)
  - data-engineer        # Alex (job/pipeline efficiency)
  - analytics-engineer   # Sophia (SQL warehouse / query cost)

phases:
  phase_1_baseline:
    name: "Spend Baseline"
    lead: data-platform-engineer  # /marcus
    deliverables:
      - "DBU + cloud spend baseline from system.billing (by SKU, workspace, tag)"
      - "Top cost drivers: all-purpose vs jobs vs SQL vs DLT vs serverless"
      - "Untagged / unattributable spend identified"

  phase_2_analysis:
    name: "Waste & Efficiency Analysis"
    lead: data-platform-engineer  # /marcus
    participants: [data-engineer, analytics-engineer]
    deliverables:
      - "Idle/oversized clusters; missing autoscaling/auto-termination"
      - "All-purpose compute that should be jobs/serverless; photon opportunities"
      - "SQL warehouse right-sizing and auto-stop review (Sophia)"
      - "Inefficient jobs/pipelines: small files, over-partitioning, reprocessing (Alex)"
      - "Storage waste: missing OPTIMIZE/VACUUM, stale data"

  phase_3_recommendations:
    name: "Savings Plan"
    lead: data-platform-engineer  # /marcus
    participants: [data-architect]
    deliverables:
      - "Prioritised recommendations with $/yr savings and risk rating"
      - "Cluster policy changes to enforce the savings structurally"
      - "Quick wins (this week) vs structural changes (this quarter)"

  phase_4_implementation:
    name: "Implement & Guardrail"
    lead: data-platform-engineer  # /marcus
    deliverables:
      - "Cluster policies / serverless / auto-stop applied via Asset Bundles"
      - "Mandatory cost tags enforced"
      - "Budget alerts configured"

  phase_5_monitoring:
    name: "Ongoing Monitoring"
    lead: data-platform-engineer  # /marcus
    deliverables:
      - "Cost dashboard on system.billing (by team/project/SKU)"
      - "Anomaly alerting and a recurring review cadence"

success_criteria:
  - "Every recommendation quantified in $/yr with a risk rating"
  - "Savings enforced structurally via cluster policies, not one-off cleanups"
  - "Spend attributable by tag and monitored continuously"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
