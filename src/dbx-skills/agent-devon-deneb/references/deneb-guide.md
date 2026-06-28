# Deneb Reference (Power BI + Vega / Vega-Lite)

Deneb is a Power BI custom visual that renders **Vega** and **Vega-Lite** specifications.
Source-agnostic — works on any Power BI dataset.

## Vega-Lite vs Vega
- **Vega-Lite** — concise high-level grammar; best for standard statistical charts with
  customization, rapid iteration, specs < ~50 lines. Compiles to Vega.
- **Vega** — full grammar; best for bespoke layouts (Sankey, radial/sunburst, network,
  calendar heatmap, custom KPI), complex interactions/state, advanced transforms (window,
  pivot, cross), pixel-perfect control.
- Start in Vega-Lite unless you need Vega.

## Deneb-specific expressions
- `pbiColor(index | name, shadePercent=0)` — Power BI theme colour. `index` = 0-based palette
  slot; `name` = 'good'/'bad'/'positive'/'negative'; `shadePercent` ∈ [-1,1] darkens/lightens.
  e.g. `{"mark": {"color": {"expr": "pbiColor(0)"}}}`.
- Theme scales: `pbiColorNominal`, `pbiColorOrdinal`, `pbiColorLinear`, `pbiColorDivergent`.
- `pbiFormat(value, format)` — apply Power BI format strings to values.

## Power BI integration (integrate, don't recreate)
- **Data binding:** Power BI dataset → Deneb data pipeline; map categorical fields, measures,
  date hierarchies; respect Power BI's aggregation vs Vega transforms.
- **Interactivity:** cross-filtering and cross-highlight (selections propagate), drill-through,
  Power BI **tooltip pages** (prefer over custom tooltips), bookmarks (save/restore state).
- **Formatting:** respect theme colours/fonts via `pbiColor`/`pbiFormat`; honour conditional
  and report-level formatting.

## Versions & certification
- Stable ~v1.8.x; Vega 5.30+, Vega-Lite 5.19+ (v1.7+).
- **AppSource (certified):** Microsoft-certified, **URL fetching / remote images disabled** —
  recommended for most orgs. **Standalone:** full features incl. remote images; manual install.
- Certified-visual **approval gate**: confirm which build is allowed before relying on remote
  images or beta features.

## Performance
- Pre-aggregate in the Power BI model, not in Vega transforms; filter before Deneb.
- Scatter: keep < ~10k points; high cardinality (> ~5k marks) → **canvas** renderer.
- Minimise transform chains; avoid cross/cartesian products; throttle mousemove interactions.

## Accessibility
- Colourblind-safe palettes (Okabe-Ito, ColorBrewer); contrast ≥ 4.5:1; never colour alone.
- Clear title/description; axes labelled with units; data-table alternative for screen readers.

## Common patterns
- Diverging/variance bar, grouped bar with target lines, bar + sparkline (Vega-Lite).
- **Bracketed waterfall** for P&L variance (Vega) — true connector/bracket needs Vega (or Zebra BI).
- Small multiples / faceted views (Vega-Lite).
- Sankey / flow, radial/sunburst, calendar heatmap, custom KPI cards (Vega).

## Workflow & resources
- Prototype in the Vega Editor (https://vega.github.io/editor), test with real data volumes,
  validate cross-filtering early, keep specs < ~500 lines, version them in git.
- Deneb guide: https://deneb.guide/ · Vega-Lite: https://vega.github.io/vega-lite/ ·
  Vega: https://vega.github.io/vega/ · Showcase: https://github.com/PBI-David/Deneb-Showcase
