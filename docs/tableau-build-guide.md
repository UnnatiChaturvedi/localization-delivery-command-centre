# Tableau build guide — Localization Delivery Command Centre

> **Honest status:** a dashboard specification I will implement myself in Tableau, not a finished workbook. I have Tableau dashboard exposure; this guide is how I turn that into a public, explainable artefact. When built, the packaged workbook and/or Tableau Public link will be added here with screenshots.

Same synthetic dataset, same operating questions as Excel/SQL/Power BI. One dataset, four tools, numbers that must agree.

## Data source

Connect `data/language_workstreams.csv` and `data/projects.csv`; relate on `project_id` (many-to-one). Rename fields to friendly labels (e.g. `qa_score_pct` → QA Score). Set `start_date`, `due_date`, `delivered_date` as dates; `cost_inr` currency (₹).

## Calculated fields

```text
Is Completed   = [Status] = "Delivered" OR [Status] = "Redelivered"
Is At Risk     = [Status] = "At risk"
On-Time %      = SUM(IF [Is Completed] AND [On Time] = "Yes" THEN 1 ELSE 0 END)
                 / SUM(IF [Is Completed] THEN 1 ELSE 0 END)
Redelivery %   = SUM(IF [Status] = "Redelivered" THEN 1 ELSE 0 END)
                 / SUM(IF [Is Completed] THEN 1 ELSE 0 END)
Vendor Share % = SUM(IF [Assigned To] = "Vendor" THEN 1 ELSE 0 END) / COUNT([Workstream Id])
At-Risk Rate   = SUM(IF [Is At Risk] THEN 1 ELSE 0 END) / COUNT([Workstream Id])
```

Expected values: 95.6% on-time · 97.7 avg QA · 4.9% redelivery · 27.0% vendor share · 64 at-risk (EMEA 28, APAC 17).

## Sheets to build

1. **KPI header** — on-time %, avg QA, at-risk count, redelivery % as big-number text marks.
2. **At-risk by region** — horizontal bars, count labelled with rate (denominators visible, always).
3. **Vendor vs freelancer** — dual view: avg cost bars beside avg QA dots; annotate the judgement, not just the gap.
4. **QA distribution** — histogram with average reference line; colour low-QA tail.
5. **Status mix** — bar or donut of status counts.
6. **Project risk table** — titles ranked by at-risk workstreams, conditional colour, due-date context.

## Dashboard layout

One executive dashboard (KPI header + risk + resourcing) with filters for region, client type and content type acting as dashboard actions; a second detail dashboard for project-level drill-down. Warm neutral palette matching `../assets/` charts; titles phrased as questions; synthetic-data footnote on every dashboard.
