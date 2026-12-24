# Localization Delivery Command Centre

A small operations dashboard for multi-language media delivery.

## At a glance

| | |
|---|---|
| **Question** | Where is multi-language delivery at risk, what is it costing, and what should I do first? |
| **Data** | Synthetic: 30 titles, 1,532 language workstreams (CSV) |
| **Tools** | CSV · Excel KPI model described below · Power BI/Tableau build guides in `docs/` |
| **Key finding** | Risk concentrates (EMEA 28, APAC 17 of 64 at-risk); vendors cost ~40% more than freelancers at near-identical QA — so resourcing is a judgement call, not a default |
| **Headline KPIs** | 95.6% on-time · 97.7 avg QA · 4.9% redelivery · 27.0% vendor share |

*Synthetic data, real operating questions. Note: the Excel workbook and chart images are not included in this repository push; the CSVs in `data/` contain the full synthetic dataset.*


> **Please read this first:** every title, date, cost and workstream in this repository is **synthetic**. I modelled the *shape and scale* of multi-language media delivery, but no real titles, confidential data or project records are included. The value here is in the operating model and the questions it lets me ask — not in pretending this is production data.

## Why I built this

In multi-language delivery, one series can carry 60+ languages. Each language then moves through five or six workflow steps: transcription, translation, simple or complex conform, and QA. So a single title can mean 300+ coordinated workstreams, spread across freelance translators, vendor partners, internal teams and several time zones.

I wanted a portfolio project that reflected that reality — the allocation decisions, deadline pressure, QA scores, redeliveries and cost trade-offs — without using anything confidential. So I built a synthetic version:

- **30 titles**
- **1,532 language workstreams**
- **5–6 workflow steps per language**
- freelancer-first staffing, with vendors used for harder-to-source languages, rate-sensitive cases and bulk volume
- statuses for delivered, in-progress, at-risk, redelivered, cancelled and not-started work

## What's in here

| File | What it is |
|---|---|
| `data/projects.csv` | 30 synthetic titles with client type, content type, episodes and language count |
| `data/language_workstreams.csv` | 1,532 synthetic language workstreams — the main table |
| `docs/data-dictionary.md` | What each column means and why it matters operationally |
| `docs/power-bi-build-guide.md` | Star schema + DAX measures to build the Power BI version — guide first, file next |
| `docs/tableau-build-guide.md` | Calculated fields + sheet spec to build the Tableau version |

## The KPIs I track

The KPIs below are computed over the workstream table in `data/language_workstreams.csv`.

- **1,193 completed workstreams** (delivered + redelivered)
- **229 in progress** and **64 at risk**
- **95.6% on-time** among completed work
- **97.7 average QA score** across scored workstreams
- **4.9% redelivery rate** among completed work
- **27.0% vendor share**

I deliberately did not make the numbers perfect. Real delivery is judged against demanding quality and on-time standards, and a dashboard that always looks green teaches you nothing. This one has a gap to explain — and explaining a gap, then deciding what to do about it, is the actual job.

## Three things the data made me think about

### 1. At-risk work is not evenly spread

Of the 64 at-risk workstreams, 28 are in EMEA and 17 in APAC. If I were running this slate, that is where I would look first: not at the total number, but at where the risk is concentrating. My first 24 hours would go into checking capacity in those regions, confirming which deadlines are truly fixed, reallocating where a freelancer is overloaded, and escalating to a vendor only where the language or volume genuinely needs it. The stakeholder update would come after I knew what was recoverable — not before.

### 2. Vendors cost more, but cost is not the whole decision

In this synthetic model, the average vendor workstream costs ₹18,540 against ₹13,267 for a freelancer, while average QA is nearly identical (97.8 vs 97.7). What the data suggests is also how I think about resourcing: a vendor is worth the premium when the language is hard to source, the volume is bulk, or the deadline leaves no room for a single point of failure. For routine languages with a reliable freelancer pool, paying vendor rates by default would quietly eat the margin.

### 3. Redelivery rate is a process signal, not just a quality number

A 4.9% redelivery rate tells me to look upstream: Were reference materials complete? Was the right version of the video shared? Were setup issues caught early? Redeliveries often begin as small ambiguities — a version question nobody escalated, a guideline that reached one person but not another. The fix is usually in the handoff, not just the file.

## How to use it

1. Open `data/language_workstreams.csv` and filter `Status = At risk`. Group what you see by region before reacting to individual rows.
2. Filter `Assigned_To = Vendor`, then `Freelancer`, and compare cost and QA.
3. Rebuild the KPI dashboard from the definitions in `docs/data-dictionary.md` in Excel, Power BI or Tableau using the guides in `docs/`. My companion repository, [sql-practice-set](https://github.com/UnnatiChaturvedi/sql-practice-set), asks delivery questions against this dataset in SQL.

## What I would build next

- Build the Power BI version from [`docs/power-bi-build-guide.md`](docs/power-bi-build-guide.md) and the Tableau version from [`docs/tableau-build-guide.md`](docs/tableau-build-guide.md), then cross-check every KPI against Excel and SQL.
- A weekly status view that separates "needs my decision" from "progressing normally."
- A capacity view by language and region, because that is where delivery risk usually starts.

## Methods

- Modelled the workstream as the unit of delivery: one language, on one title, through 5–6 workflow steps to a deadline.
- KPI definitions are written down in [`docs/data-dictionary.md`](docs/data-dictionary.md) — completed, on-time %, QA, redelivery rate and vendor share each have one explicit denominator.
- KPI definitions are the single source of truth across the CSVs and any dashboard built from them.

## Limitations

- Synthetic data: patterns illustrate operating questions; they are not evidence about any real slate, vendor or language market.
- Costs are modelled in rupees for comparison, not rate-card data.
- The Power BI and Tableau versions are build guides in `docs/` until I publish the files I build from them.

---

*Built by Unnati Chaturvedi. Synthetic data, real operating questions.*
