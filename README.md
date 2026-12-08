# Improvado · Executive Summary Dashboard

An Improvado-style marketing dashboard that consolidates metrics from 12 campaigns across 4 channels (Programmatic, Paid Search, Paid Social, Organic) and 7 simulated data sources. It includes KPIs with sparklines, interactive charts, sortable tables, and a one-page executive PDF report.
<img width="1594" height="732" alt="image" src="https://github.com/user-attachments/assets/37d02208-970b-41d2-9e35-388b88d265d2" />
> **Synthetic data.** This project does not connect to real platforms. Data is generated in the browser with a fixed seed so it is reproducible.

---

## Features

- **8 KPIs** with sparkline and period-over-period change: spend, CPM, CTR, CPC, clicks, impressions, conversions, and conversion rate.
- **Line chart by channel** with a metric selector (impressions, conversions, CTR, CPC) and a dotted line for the previous period.
- **6 analytical charts**: spend vs. conversions scatter, CPA by channel, budget distribution, CTR and CPC over time, and conversion rankings by channel and by source.
- **3 sortable tables**: performance by channel, by data source, and by campaign.
- **Top filters**: source, channel, campaign, and period (30, 90, 160 days or all of 2026).
- **Sidebar navigation** with preset views (Executive Summary, Channel Performance, Paid Search, Paid Social, etc.).
- **One-page executive PDF report** with six sections: how we are doing, how well we are spending, why it happened, where exactly, what to do, and conclusions.
- **Responsive design** with two breakpoints (1150 px and 760 px).

---

## How to use it

1. Open `dashboard.html` in any modern browser.
2. Use the top filters or the sidebar to explore the data.
3. Click **Executive report** to download the PDF with the active filters.

No installation or server is required. An internet connection is needed the first time to load the CDN libraries and the Quicksand font.

### Requirements

- A browser with ES2020 support (recent Chrome, Edge, Firefox, or Safari).
- Internet connection for:
  - jsPDF 2.5.1
  - jsPDF-AutoTable 3.8.2
  - Google Fonts (Quicksand)

If you need offline support, download those three dependencies and serve them locally.

---

## Code structure

The project is a single HTML file with three blocks:

| Block | Contents |
|---|---|
| `<style>` | CSS variables, two-column layout, components (`.card`, `.kpi`, `.sc`, `table`), media queries. |
| `<body>` | Sidebar (`#nav`), filter bar (`.top`), main area (`#body`), empty state (`#empty`), and tooltip (`#tip`). |
| `<script>` | Configuration, data generation, aggregation, analysis, render, events, and PDF generation. |

### Main JavaScript blocks

```text
CFG + CAMP          → configuration and definition of the 12 campaigns
LCG generator       → builds ROWS[] with 4,092 records
A(rows)             → aggregates rows and derives metrics (CTR, CPC, CPA, etc.)
compute()           → applies filters and groups by channel, source, and campaign
analyze()           → generates insights, recommendations, and conclusions
render()            → draws KPIs, charts, tables, and legends
buildPDF()          → produces the one-page executive report
save()              → downloads the PDF (uses window.claude if available, otherwise Blob)
