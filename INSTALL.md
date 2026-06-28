# Install — `dbx` (Databricks Lakehouse Data Team) BMAD v6 module

## Prerequisites
Node 18+ and BMAD v6 installed in your project:
```bash
npx bmad-method install --modules bmm --tools codex   # or --tools claude-code / cursor
```
This creates `_bmad/` and your tool's skills folder (`.agents/skills` for Codex/Cursor,
`.claude/skills` for Claude Code). Add `bmb` to the modules if you want the Builder too.

---

## Option A — Interactive installer (recommended)
The BMAD installer discovers this module from `.claude-plugin/marketplace.json`:
```bash
npx bmad-method install --custom-source https://github.com/ernesto-j/bmad6-databricks-pack
```
When prompted, select the **dbx — Databricks Lakehouse Data Team** module and your tool.
The installer compiles the skills into your skills folder and writes a `dbx` section into
`_bmad/config.yaml`.

> Note: the **non-interactive** form (`--yes --modules dbx --custom-source …`) does not
> currently auto-select a custom module — use the interactive prompt above, or Option B.

## Option B — Manual copy + setup skill (works everywhere)
1. Copy the skill folders from `src/dbx-skills/` (every `dbx-*` directory) into your
   project's skills folder:
   - **Codex / Cursor:** `.agents/skills/`
   - **Claude Code:** `.claude/skills/`
2. Open your AI tool in the project and run the **`dbx-setup`** skill once. It writes the
   `dbx` config section and registers the capabilities in the help catalog.
   (If you skip setup, the agents still work — they fall back to `_bmad/bmm/config.yaml`.)

---

## Use it
- **Talk to a persona:** invoke `dbx-agent-maya-architect` (or `dbx-agent-alex-engineer`,
  `dbx-agent-sophia-analytics`, `dbx-agent-elena-ml`, `dbx-agent-marcus-platform`,
  `dbx-agent-diana-governance`, `dbx-agent-riley-bi`, `dbx-agent-mary-ba`). The agent
  greets you, loads the shared standards, and shows a numbered menu.
- **Run a workflow:** invoke e.g. `dbx-excel-to-pbi-migration` or
  `dbx-greenfield-lakehouse`; it walks the phases, activating the lead persona at each.
- Agents auto-load the Databricks standards from `dbx-standards/references/*.md`.

## First-run setup
Edit your project's Databricks technical preferences (workspace names, environments,
conventions). By default this is `docs/dbx-technical-preferences.md` — or edit
`src/dbx-skills/dbx-standards/references/technical-preferences.md` before installing so the
defaults match your environment.

## Updating
Pull this repo and re-run the installer (Option A) or re-copy the skills (Option B).
The module source is `src/dbx-skills/`; the local `_bmad/` runtime is git-ignored.
