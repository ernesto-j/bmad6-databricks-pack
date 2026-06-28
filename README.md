# BMAD v6 — Databricks Lakehouse Data Team (`dbx` module)

A **BMAD v6 module** that brings a ten-persona Databricks Lakehouse data team (eight
Databricks specialists plus two platform-agnostic visualization engineers) and
eight end-to-end workflows to any project. It is the v6 rebuild of the v4
`bmad4-databricks-pack` — re-authored as a proper v6 module (skills + `customize.toml` +
`module.yaml`), validated with BMAD's own Builder tooling.

> Scope: **greenfield and operational** Databricks work — **not** migration.

## The team (agents)

| Skill | Persona | Role |
|---|---|---|
| `dbx-agent-maya-architect` | Maya 🏗️ | Lakehouse Architect — Unity Catalog, medallion, multi-workspace, warehouse sizing |
| `dbx-agent-alex-engineer` | Alex 🔧 | Data Engineer — Delta, DLT, Auto Loader, Workflows, tuning |
| `dbx-agent-sophia-analytics` | Sophia 📐 | Analytics Engineer — Gold semantic models, DBSQL, BI connectivity |
| `dbx-agent-elena-ml` | Dr. Elena 🔬 | Data Scientist & ML Engineer — MLflow, Feature Store, Serving |
| `dbx-agent-marcus-platform` | Marcus 🛠️ | Platform Engineer — provisioning, cluster policies, Asset Bundles CI/CD, cost |
| `dbx-agent-diana-governance` | Diana 🛡️ | Governance — UC grants, ABAC, masking, lineage, audit |
| `dbx-agent-riley-bi` | Riley 📊 | BI & Visualisation — DBSQL/AI-BI dashboards, Genie, Power BI |
| `dbx-agent-mary-ba` | Mary 📝 | Technical BA — requirements, S2T mapping, data contracts, stories |
| `agent-vera-viz` | Vera 📈 | Visualization Engineer (BI-as-code) — Vega, Vega-Lite, Apache ECharts specs for code-first BI over any SQL warehouse |
| `agent-devon-deneb` | Devon 🟡 | Power BI Deneb Specialist — custom Power BI visuals via Deneb (Vega/Vega-Lite), e.g. bracketed P&L waterfall |

## Workflows

`dbx-greenfield-lakehouse` · `dbx-new-data-product` · `dbx-ml-productionisation` ·
`dbx-lakehouse-architecture-audit` · `dbx-cost-optimization-review` ·
`dbx-unity-catalog-adoption` · `dbx-lakehouse-transformation-program` ·
`dbx-excel-to-pbi-migration` · `dbx-postgres-to-databricks-migration`

Plus `dbx-standards` (shared best-practice / Unity Catalog / Delta / preferences,
loaded by every persona as persistent facts).

Workflows and agents are **phase-tagged** for the v6 lifecycle view (audit/BA →
`1-analysis`, architect → `3-solutioning`, build personas & delivery/migration
workflows → `4-implementation`; platform, governance and operational reviews →
`anytime`). Tags are organizational only — they don't hard-gate ordering.

## What's in this repo

```
src/dbx-skills/            # the module source (the deliverable)
  module.yaml              # module identity + agent roster + install questions
  module-help.csv          # capability registry
  dbx-agent-*/             # 8 agent skills (SKILL.md + customize.toml)
  dbx-*/                   # 8 workflow skills
  dbx-standards/           # shared standards (references/*.md)
  dbx-setup/               # installable setup skill (scaffolded by BMAD Builder)
.claude-plugin/
  marketplace.json         # lets `bmad-method install --custom-source` discover dbx
```

The local BMAD runtime (`_bmad/`, core `.agents/skills/…`) is **git-ignored** — each user
installs their own v6 (`npx bmad-method install`).

## Install & use

See **[INSTALL.md](INSTALL.md)**. In short: install BMAD v6, add this module (via the
interactive installer's custom-source, or by copying the skills), then talk to a persona
(`dbx-agent-maya-architect`) or run a workflow (`dbx-excel-to-pbi-migration`).

## Provenance & validation

- Personas/workflows ported from `bmad4-databricks-pack` (the v4 Databricks team pack).
- Authored to the v6 module spec; `dbx-setup` scaffolded with BMAD Builder's
  `scaffold-setup-skill.py`; structure validated with `validate-module.py` (**PASS**);
  `customize.toml` blocks verified with `resolve_customization.py`.
