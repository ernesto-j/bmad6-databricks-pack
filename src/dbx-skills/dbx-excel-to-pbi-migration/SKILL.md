---
name: dbx-excel-to-pbi-migration
description: Rebuild a spreadsheet reporting model such as a P&L as a governed Power BI solution, with reconciliation.
---

# Excel to Power BI Migration (Databricks workflow)

## Overview

Orchestrates the **Excel to Power BI Migration** workflow for the Databricks Lakehouse data team. The phase
plan and agent hand-offs are defined below. Activate the lead persona for each phase
from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the deliverables, then hand off.
Honor the always-on standards (the dbx-standards references) at all times, and pause for
the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-excel-to-pbi-migration.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Excel to Power BI Migration Workflow
# Rebuild a spreadsheet-based reporting model (e.g. a P&L) as a governed Power BI solution.

metadata:
  workflow_name: "Excel to Power BI Migration"
  workflow_id: "excel-to-pbi-migration"
  version: "1.0"
  description: "Reverse-engineer an existing Excel reporting model (formulas, pivots, manual workings) into a documented logic spec, then rebuild it as a Power BI solution — star schema, DAX measures, and report pages — with number-for-number reconciliation back to the spreadsheet. Suited to finance/P&L and operational reports."
  scope: "Migration of an Excel/CSV reporting model to Power BI. Optional Databricks landing of the underlying data; works standalone (Excel/files → Power BI) when there is no lakehouse."
  approach: "Elicitation-driven, evidence-based. NEVER guess a formula's intent — extract it, confirm with the user, and reconcile every output figure against the source workbook. Pause for the user between phases."

agents_involved:
  - technical-ba         # Mary (lead — model audit, logic extraction, reconciliation)
  - analytics-engineer   # Sophia (dimensional model + DAX measure design)
  - bi-specialist        # Riley (Power BI build, report design, accessibility)
  - data-engineer        # Alex (OPTIONAL — land/clean source data in Delta if a lakehouse is in scope)

inputs_expected:
  - "The source workbook(s): sheet inventory, named ranges, pivot tables, and key formulas"
  - "Data sources feeding the workbook (extracts, manual entry, linked files) and refresh cadence"
  - "The report's audience, decisions it drives, and the figures that MUST tie out exactly"

phases:
  phase_1_model_audit:
    name: "Discovery & Excel Model Audit"
    lead: technical-ba          # /mary
    deliverables:
      - "Workbook inventory: sheets, named ranges, pivots, external links, and their roles"
      - "Data-source map: what feeds each input range, how it refreshes, who edits it"
      - "Inventory of every output figure/metric the report presents and where it surfaces"
      - "Risk log: volatile formulas, hardcoded values, broken/circular refs, manual overrides"
    handoff_to: technical-ba

  phase_2_logic_extraction:
    name: "Logic Extraction & Source-to-Target Mapping"
    lead: technical-ba          # /mary
    uses_tasks: [analyze-excel-model, create-source-to-target-mapping]
    deliverables:
      - "Plain-language business rule for each material formula/measure (confirmed with the user)"
      - "Source-to-target mapping: sheet/range -> target table.column with transformations"
      - "Candidate fact(s) vs dimensions; grain of each fact; calendar/period handling"
      - "Draft measure catalogue (name, definition, intended DAX intent) — not yet final"
    handoff_to: analytics-engineer

  phase_3_semantic_model:
    name: "Dimensional Model & DAX Design"
    lead: analytics-engineer     # /sophia
    uses_tasks: [design-semantic-layer]
    deliverables:
      - "Star schema: fact + conformed dimensions (incl. a proper Date dimension)"
      - "Relationships, cardinality, and storage mode (Import vs DirectQuery) decided"
      - "Finalised DAX measure definitions translating the Excel logic (time intelligence, ratios, variances)"
      - "Row-level security plan if the report is access-restricted"
    handoff_to: bi-specialist

  phase_4_pbi_build:
    name: "Power BI Build"
    lead: bi-specialist          # /riley
    uses_tasks: [design-dashboard]
    participants: [data-engineer]   # Alex only if data lands in Delta / DBSQL first
    deliverables:
      - "Power Query (M) ingestion and cleansing of the source data"
      - "Model implemented per the star schema; DAX measures created and unit-checked"
      - "Report pages that reproduce the spreadsheet's views, then improve on them (narrative, accessibility, colour-blind-safe theme)"
      - "Performance tuning (aggregations, reduced cardinality, lean DirectQuery if used)"
    handoff_to: technical-ba

  phase_5_reconciliation_handover:
    name: "Reconciliation & Hand-over"
    lead: technical-ba          # /mary
    participants: [bi-specialist]
    deliverables:
      - "Parity test: every material figure in Power BI tied to the Excel source (variances explained, sign-off captured)"
      - "Known differences and intentional improvements documented"
      - "Refresh/ownership runbook; consumer hand-off and training notes"

success_criteria:
  - "Every material output figure reconciles to the source workbook (or the variance is explained and signed off)"
  - "Business logic is documented as rules + DAX, not trapped in opaque cell formulas"
  - "Model is a clean star schema with a real Date dimension — not a flattened copy of the sheet"
  - "Report is governed, refreshable, accessible, and handed over with a runbook"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Never invent findings or figures — base everything on evidence and confirm with the user.
- Write artifacts to the configured output location. Pause for the user between phases.
