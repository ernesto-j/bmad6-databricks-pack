# Technical Preferences

Project-specific overrides. Agents read this and prefer these choices over their
generic defaults. Edit freely — this file is meant to be customized per project.

## Cloud & workspace
- Cloud: <Azure Databricks | AWS | GCP — set this>
- Metastore region: <region>
- Environments: dev / test / prod via <catalog suffix | separate workspaces>

## Conventions
- Catalog strategy: <by-environment | by-domain>
- Default table format: Delta (managed)
- Layout default: liquid clustering (CLUSTER BY)
- Languages: PySpark + SQL (Scala only where required)

## Tooling
- IaC / deployment: Databricks Asset Bundles
- Orchestration: Databricks Workflows + DLT
- BI: <Power BI | Tableau | DBSQL dashboards>
- CI: <Azure DevOps | GitHub Actions>

## Naming
- objects: snake_case
- jobs/pipelines: <domain>_<layer>_<purpose>

## Compliance context
- Regulations in scope: <GDPR | CCPA | HIPAA | Privacy Act | ...>
- Sensitive data classes: <pii | phi | financial | ...>
