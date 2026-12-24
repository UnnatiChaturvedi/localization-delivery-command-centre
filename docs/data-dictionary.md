# Data dictionary

All data in this repository is synthetic. Column names in the CSV files use `snake_case` so the same tables can be loaded into SQL or Power BI without renaming.

## `projects.csv` — one row per synthetic title

| Column | Meaning |
|---|---|
| `project_id` | Synthetic project identifier, e.g. `PRJ-001` |
| `title_synthetic` | Placeholder title. No real titles are used. |
| `client_type` | Broad client category: Global OTT, Regional OTT, Broadcaster or Studio |
| `content_type` | Series, Film, Documentary, Kids or Unscripted |
| `episodes` | Number of episodes in the synthetic title |
| `languages` | Number of language workstreams planned for the title |
| `start_date` | Synthetic project start date |

## `language_workstreams.csv` — one row per language on one title

This is the core unit of multi-language delivery: one language, on one title, moving through its workflow steps to a deadline.

| Column | Meaning |
|---|---|
| `workstream_id` | Synthetic workstream identifier |
| `project_id` | Links back to `projects.csv` |
| `title_synthetic` | Placeholder title, repeated for convenience |
| `client_type` | Broad client category |
| `content_type` | Content category |
| `language` | Target language for this workstream |
| `region` | Delivery region grouping: EMEA, APAC, India, Africa, LatAm or MENA |
| `workflow_steps` | 5–6 steps, typically transcription, translation, simple/complex conform and QA |
| `assigned_to` | `Freelancer` or `Vendor`. My real staffing model was freelancer-first, with vendors for hard-to-source languages, rate-sensitive cases and bulk volume. |
| `vendor_pool` | Freelancer pool or a synthetic vendor code such as `VND-04` |
| `start_date` | When work on this language began |
| `due_date` | Delivery deadline |
| `delivered_date` | Actual delivery date, where delivered |
| `status` | Delivered, In progress, At risk, Redelivered, Cancelled or Not started |
| `on_time` | Whether completed work met its deadline |
| `qa_score_pct` | Synthetic QA score for scored workstreams |
| `error_count` | Synthetic count of QA errors found |
| `redelivery` | Whether the work had to be sent back and re-delivered |
| `tat_days` | Turnaround time in days, where completed |
| `cost_inr` | Modelled cost per workstream in rupees. Illustrative only — not real rate data. |

## Definitions I use for the headline KPIs

- **Completed** = status is `Delivered` or `Redelivered` (1,193 workstreams).
- **On-time %** = completed workstreams with `on_time = Yes`, divided by completed workstreams (95.6%).
- **Average QA** = mean `qa_score_pct` across scored workstreams (97.7).
- **Redelivery rate** = redelivered workstreams divided by completed workstreams (4.9%).
- **Vendor share** = workstreams assigned to vendors divided by all workstreams (27.0%).

Keeping these definitions written down matters. In real delivery reviews, half the argument is usually about what the number means, not what the number is.
