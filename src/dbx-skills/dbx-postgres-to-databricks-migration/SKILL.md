---
name: dbx-postgres-to-databricks-migration
description: Migrate an on-premises PostgreSQL database to the Databricks Lakehouse — assessment, target design, connectivity, initial load plus CDC, governance, reconciliation and cutover, then repointing consumption.
---

# Postgres to Databricks Migration (Databricks workflow)

## Overview

Orchestrates the **Postgres to Databricks Migration** workflow for the Databricks Lakehouse
data team. The phase plan and agent hand-offs are defined below. Activate the lead persona
for each phase from the dbx agent skills (e.g. `dbx-agent-maya-architect`), produce the
deliverables, then hand off. Honor the always-on standards (the dbx-standards references) at
all times, and pause for the user between phases.

## On Activation

1. Resolve customization: `python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`. Apply any `{project-root}/_bmad/custom/dbx-postgres-to-databricks-migration.toml` and `.user.toml` overrides.
2. Load `{project-root}/_bmad/dbx/config.yaml` (fall back to `_bmad/bmm/config.yaml`) for `{user_name}`, `{communication_language}` and output locations.
3. Execute `{workflow.activation_steps_prepend}`, then run the workflow below, then execute `{workflow.activation_steps_append}` and `{workflow.on_complete}`.

## Workflow definition

```yaml
# Postgres to Databricks Migration Workflow
# Migrate an on-prem PostgreSQL database onto the Databricks Lakehouse.

metadata:
  workflow_name: "Postgres to Databricks Migration"
  workflow_id: "postgres-to-databricks-migration"
  version: "1.0"
  description: "Migrate an on-premises PostgreSQL database to the Databricks Lakehouse — assessment, target design, connectivity, initial bulk load plus CDC, governance, reconciliation and cutover, then repointing of downstream consumption. Covers full migration and Lakehouse Federation (query-in-place)."
  scope: "Source-system migration from on-prem PostgreSQL to Databricks (AWS/Azure/GCP). NOT a Databricks-internal migration."
  approach: "Evidence-based and reconciliation-first. Decide federation vs full migration early. Never cut over without row-count and aggregate parity against the source. Pause for the user between phases."

agents_involved:
  - technical-ba            # Mary (assessment, mapping, reconciliation)
  - data-architect          # Maya (target design, type mapping, federation decision)
  - data-platform-engineer  # Marcus (connectivity, network, ingestion infra)
  - data-engineer           # Alex (bulk load + CDC, Silver conform, reconciliation)
  - data-governance         # Diana (grants, PII)
  - analytics-engineer      # Sophia (repoint semantic models)
  - bi-specialist           # Riley (repoint reports)

inputs_expected:
  - "Source inventory: databases, schemas, tables, row counts, growth, largest tables"
  - "Downtime tolerance and cutover window; ongoing-sync (CDC) requirement"
  - "Network path to on-prem (VPN/Private Link), credentials, and security constraints"
  - "Downstream consumers (apps, reports) that must be repointed"

phases:
  phase_1_assess:
    name: "Assess & Inventory"
    lead: technical-ba
    deliverables:
      - "Source inventory: schemas, tables, volumes, data types, constraints, dependencies"
      - "Classification of tables: one-off bulk vs change-data-capture (CDC) needed"
      - "Downtime tolerance, cutover window, and success/parity criteria agreed"
    handoff_to: data-architect

  phase_2_target_design:
    name: "Target Design & Federation Decision"
    lead: data-architect
    deliverables:
      - "Decision: Lakehouse Federation (query-in-place) vs full migration to Delta (or hybrid)"
      - "Target Unity Catalog namespace and medallion landing for the source"
      - "PostgreSQL -> Delta type mapping (numeric/timestamp/json/array/uuid edge cases)"
    handoff_to: data-platform-engineer

  phase_3_connectivity:
    name: "Connectivity & Ingestion Infrastructure"
    lead: data-platform-engineer
    deliverables:
      - "Network path to on-prem (VPN/Private Link), IP allow-lists, secrets for credentials"
      - "Ingestion mechanism: JDBC bulk, partner connector (Fivetran/Arcion), or Debezium/Kafka CDC"
      - "Compute/cluster policy for the migration; cost guardrails"
    handoff_to: data-engineer

  phase_4_load_and_cdc:
    name: "Initial Load + CDC"
    lead: data-engineer
    deliverables:
      - "Initial bulk historical load -> Bronze (partitioned/clustered, restartable)"
      - "Incremental CDC ingestion (DLT/Auto Loader or connector) keeping Delta in sync"
      - "Silver conform/dedupe with DLT expectations; MERGE/SCD as needed"
    handoff_to: data-governance

  phase_5_govern:
    name: "Govern the Migrated Data"
    lead: data-governance
    deliverables:
      - "UC grants (group-based, least privilege) on the migrated objects"
      - "PII classification, row filters and column masks where required"
      - "Lineage verified; added to audit/compliance reporting"
    handoff_to: technical-ba

  phase_6_reconcile_cutover:
    name: "Reconcile & Cutover"
    lead: technical-ba
    participants: [data-engineer]
    deliverables:
      - "Parity tests: row counts, checksums/hashes, and aggregate totals (Postgres vs Delta)"
      - "CDC lag within target before cutover; freeze/cutover runbook with rollback"
      - "Sign-off on parity and cutover"
    handoff_to: analytics-engineer

  phase_7_repoint_consumption:
    name: "Repoint Consumption"
    lead: analytics-engineer
    participants: [bi-specialist]
    deliverables:
      - "Semantic models/queries repointed from Postgres onto Delta / Databricks SQL"
      - "Reports and applications repointed and validated"
      - "Decommission plan for the source once stable"

success_criteria:
  - "Every migrated table reconciles to source (row counts + aggregates) before cutover"
  - "Ongoing CDC keeps Delta in sync within the agreed lag until cutover"
  - "Migrated data is governed (grants, PII controls, lineage)"
  - "Downstream consumption runs on Databricks; rollback path documented"
```

## Execution rules

- Walk the phases in order; at each phase state the goal, activate the lead persona's
  skill, produce the deliverables, then hand off to the next.
- Decide **federation vs full migration** in phase 2 — it changes everything downstream.
- Never cut over without row-count and aggregate **parity** against the source; document a
  rollback path. Never invent reconciliation results.
- Write artifacts to the configured output location. Pause for the user between phases.
