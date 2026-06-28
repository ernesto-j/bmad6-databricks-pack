---
name: dbx-standards
description: Shared Databricks standards (best practices, Unity Catalog, Delta optimization, technical preferences) that every dbx persona and workflow respects. Reference skill; not usually invoked directly.
---

# Databricks Lakehouse — Shared Standards

This skill ships the always-on standards for the Databricks Lakehouse data team. Every
dbx agent loads these as persistent facts (via a `file:` glob to `references/*.md`).

- `references/databricks-best-practices.md`
- `references/unity-catalog-standards.md`
- `references/delta-optimization-guide.md`
- `references/technical-preferences.md` — **edit per project**

When invoked directly, summarise the standards relevant to the user's question and point
them at the specific reference file.
