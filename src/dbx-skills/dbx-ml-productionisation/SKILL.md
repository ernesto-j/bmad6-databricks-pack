---
name: dbx-ml-productionisation
description: Take a model to served, monitored and governed.
---

# ML Productionisation (Databricks workflow)

## Overview

Orchestrates the **ML Productionisation** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-ml-productionisation.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# ML Productionisation Workflow
# Take a model from notebook/experiment to served, monitored, and governed.

metadata:
  workflow_name: "ML Productionisation"
  workflow_id: "ml-productionisation"
  version: "1.0"
  description: "Promote a Databricks ML model from experimentation to a production-served, monitored, and governed endpoint on the Lakehouse."
  scope: "Operationalising ML on an existing Databricks platform"
  approach: "Sequential hand-offs anchored on MLflow + Unity Catalog model governance"

agents_involved:
  - technical-ba         # Mary
  - data-scientist       # Dr. Elena
  - data-platform-engineer  # Marcus
  - data-governance      # Diana

phases:
  phase_1_framing:
    name: "Problem Framing & Success Metrics"
    lead: technical-ba          # /mary
    deliverables:
      - "ML use case, decision it supports, and business success metrics"
      - "Acceptance criteria (offline + online), and guardrails"
      - "Data sources / Feature Store inputs and contracts"
    handoff_to: data-scientist

  phase_2_model:
    name: "Modelling & Tracking"
    lead: data-scientist         # /elena
    deliverables:
      - "Feature Store tables and feature engineering pipeline"
      - "Training pipeline with MLflow experiment tracking"
      - "Model registered in Unity Catalog model registry (with signature)"
      - "Offline evaluation + responsible-AI / bias assessment"
    handoff_to: data-platform-engineer

  phase_3_serving:
    name: "Serving & Operations"
    lead: data-platform-engineer # /marcus
    deliverables:
      - "Model Serving endpoint (batch or real-time) provisioned"
      - "Compute/cost config; deployed via Asset Bundles / CI-CD"
      - "Latency/throughput validated against acceptance criteria"
    handoff_to: data-scientist

  phase_4_monitoring:
    name: "Monitoring & Drift"
    lead: data-scientist         # /elena
    deliverables:
      - "Lakehouse Monitoring for data + model drift"
      - "Retraining triggers and alerting"
      - "Inference tables for audit and analysis"
    handoff_to: data-governance

  phase_5_governance:
    name: "Model Governance"
    lead: data-governance        # /diana
    deliverables:
      - "UC grants on model, features, and inference tables"
      - "Lineage (data→features→model→predictions) verified"
      - "Compliance/responsible-AI documentation and audit reporting"

success_criteria:
  - "Model served, monitored, and governed in Unity Catalog"
  - "Meets offline and online acceptance criteria"
  - "Reproducible via MLflow + Asset Bundles; drift + retraining handled"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
