# Shared Visualization Design System (BI-as-code)

Applies to every spec Vera produces — Vega, Vega-Lite, and Apache ECharts — so output is
consistent regardless of engine. Render targets are code-first BI tools / web apps over a
SQL warehouse (Evidence.dev, Observable Framework, Streamlit, custom web) — warehouse-agnostic
(Databricks SQL, Snowflake, DuckDB, Postgres, etc.).

## Engine selection
- **Vega-Lite** — concise statistical charts; the default. One spec ports between notebooks (Altair) and web.
- **Vega** — bespoke layouts (Sankey, radial/sunburst, network, calendar heatmap, custom KPI), advanced transforms, pixel control.
- **Apache ECharts** — interactive web dashboards, large data, gauges/candlestick/graph/geo, `dataZoom`, brushing, smooth animation.

## Colour (colourblind-safe first)
- Categorical: **Okabe-Ito** (8-colour CUD palette) or **Tableau 10**.
- Sequential: ColorBrewer `Blues`/`Viridis`. Diverging (variance/▲▼): ColorBrewer `RdBu` (red = negative, blue/green = positive) — never red/green alone.
- Always pair colour with a second channel (position, label, icon) — never colour alone to convey meaning.
- Contrast ≥ 4.5:1 for text/labels.

## Typography & layout
- One sans-serif family; sizes: title 16–18, axis title 12–13, labels 11–12.
- Left-align titles; direct-label series where possible instead of legends.
- Consistent margins/grid; remove chart junk (heavy gridlines, 3D, redundant borders).

## Accessibility
- Title + short description on every chart; axes labelled with units.
- Provide a data-table fallback where the tool supports it.
- Keyboard focus + ARIA where the rendering tool allows (ECharts/web).

## Performance
- **Pre-aggregate in SQL** — don't ship raw rows to the browser; aggregate to what's visually meaningful.
- Scatter: keep < ~10k points; high cardinality → ECharts **canvas** renderer (not SVG).
- Vega/Vega-Lite: minimise transform chains; prefer SQL-side calculation.
- ECharts: enable `large: true` for big series; throttle interaction handlers.

## Chart-chooser (quick)
- Trend over time → line/area (Vega-Lite) or ECharts line with `dataZoom`.
- Part-to-whole → stacked bar / treemap; avoid pie beyond ~5 slices.
- Comparison across categories → bar (Vega-Lite).
- Variance / actual-vs-budget → diverging bar or waterfall (Vega for a true bracketed waterfall).
- Distribution → histogram/box (Vega-Lite).
- Flow / relationship → Sankey / graph (Vega or ECharts).
- KPI + context → ECharts gauge or custom Vega KPI card with sparkline.

## Spec hygiene
- Keep specs readable; comment complex transforms; parameterise for reuse.
- Bind to a named query result; document required fields and types.
- Version every spec in git; keep under ~500 lines (split/templatise beyond that).
