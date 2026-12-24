# Power BI build guide — Localization Delivery Command Centre

> **Honest status:** this is a build guide, not a finished Power BI file. I specified the model and measures first so I can build the `.pbix` myself and explain every choice. When the file exists, it will sit beside this guide with screenshots.

The goal: the same operating questions as the Excel workbook and SQL set, answered in Power BI — and the numbers must agree across all three. Checking that agreement is part of the learning.

## Star schema

**Fact table — `FactWorkstreams`** (one row per language workstream, from `data/language_workstreams.csv`)
`workstream_id`, `project_id` (FK), `language`, `region`, `assigned_to`, `vendor_pool`, `status`, `on_time`, `redelivery`, `qa_score_pct`, `error_count`, `tat_days`, `cost_inr`, `start_date`, `due_date`, `delivered_date`, `workflow_steps`

**Dimension — `DimProject`** (from `data/projects.csv`)
`project_id`, `title_synthetic`, `client_type`, `content_type`, `episodes`, `languages`

**Dimension — `DimDate`** (calendar table, mark as date table)
`Date`, `Year`, `Month`, `MonthName`, `Week`

**Dimension — `DimRegion`** / `DimLanguage`** (optional, for clean slicers)
Distinct `region` / `language` values.

Relationships: `DimProject[project_id]` → `FactWorkstreams[project_id]` (one-to-many, single direction); `DimDate[Date]` → `FactWorkstreams[due_date]` (active) and → `delivered_date` (inactive, use `USERELATIONSHIP` when needed).

## Power Query cleaning steps

1. Load both CSVs; promote headers; set types (dates as Date, `qa_score_pct`/`cost_inr` as Decimal/Whole Number).
2. Trim text columns; standardise `status` casing.
3. Add conditional columns: `IsCompleted` (Delivered/Redelivered), `IsAtRisk`, `IsVendor` as 1/0 for simple measures.
4. Replace blanks in `qa_score_pct` with null (keep null — average must ignore unscored work).

## DAX measures

```DAX
Total Workstreams = COUNTROWS(FactWorkstreams)

Completed = CALCULATE([Total Workstreams], FactWorkstreams[status] IN {"Delivered", "Redelivered"})

At Risk = CALCULATE([Total Workstreams], FactWorkstreams[status] = "At risk")

On-Time % =
DIVIDE(
    CALCULATE([Completed], FactWorkstreams[on_time] = "Yes"),
    [Completed]
)

Avg QA = AVERAGE(FactWorkstreams[qa_score_pct])

Redelivery Rate % =
DIVIDE(
    CALCULATE([Total Workstreams], FactWorkstreams[status] = "Redelivered"),
    [Completed]
)

Vendor Share % =
DIVIDE(
    CALCULATE([Total Workstreams], FactWorkstreams[assigned_to] = "Vendor"),
    [Total Workstreams]
)

Avg Cost = AVERAGE(FactWorkstreams[cost_inr])

Avg Cost Vendor =
CALCULATE([Avg Cost], FactWorkstreams[assigned_to] = "Vendor")

Avg Cost Freelancer =
CALCULATE([Avg Cost], FactWorkstreams[assigned_to] = "Freelancer")
```

Expected values on the synthetic data (cross-check against Excel/SQL): 1,532 total · 1,193 completed · 64 at risk · 95.6% on-time · 97.7 avg QA · 4.9% redelivery · 27.0% vendor share · ₹18,540 vendor vs ₹13,267 freelancer avg cost.

## Report pages to build

1. **Executive view** — KPI cards (on-time %, avg QA, at-risk count, redelivery %), status donut, at-risk by region bar (count + rate), slicers: region, client type, content type.
2. **Risk view** — at-risk table by project/region/language, conditional formatting on due date proximity; "needs my decision" list.
3. **Resourcing view** — vendor vs freelancer cost/QA, vendor share by language, cost by region.

Design: warm neutral palette matching the chart images in `../assets/`; every visual titled as the question it answers; footnotes state synthetic data.
