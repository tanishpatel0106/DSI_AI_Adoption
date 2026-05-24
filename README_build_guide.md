# DSI AI Adoption — Value Realization Dashboard
### Synthetic data + Power BI build guide

This pack converts the *Two-Year AI Adoption Strategy* deck into an executive Power BI dashboard that tracks
whether the **$4.0M** program delivers the projected **+$16.5M** revenue uplift. All data is synthetic but
case-aligned: every program-level total is forced to reconcile with the deck.

---

## How the numbers tie to the deck

| Deck figure | This dataset | Tie-out |
|---|---|---|
| 2-yr program spend $4.0M ($1.6M Y1 + $2.4M Y2) | `financials_quarterly[spend]` | sums to **4.000** exactly; Y1=1.6, Y2=2.4; **Y1Q1 = $0.35M** authorization |
| Cumulative revenue uplift +$16.5M | `financials_quarterly[revenue_uplift]` | sums to **16.500** exactly |
| 40% blended gross margin → $6.6M GP uplift | `gross_profit_uplift` | sums to **6.600** |
| Net 2-yr contribution $2.6M | GP − spend | **2.600** |
| GP-basis ROI 1.65× | `[GP ROI]` | **1.65×** |
| Revenue ROI "3.2×" | `[Revenue ROI (net)]` | **3.12×** — see note below |
| Payback ~16 mo (cum. GP crosses cum. spend early Y2 Q2) | `[Payback Quarter]` | crossover at **Y2 Q2** |

**The "3.2×" reconciliation.** A naive *revenue ÷ spend* is `16.5 / 4.0 = 4.1×`, not 3.2×. The deck's headline
is the **net** return ratio `(gain − cost) / cost = (16.5 − 4.0) / 4.0 = 3.1×`, which the deck rounds to 3.2×.
Both conventions ship as separate measures so you can show whichever the COO expects; I default the headline card
to the net figure to match the deck, and keep the gross 4.1× and GP-basis 1.65× available.

**Run-rate vs realized.** The deck quotes Y1 +$4.5M / Y2 +$12.0M as *exit run-rate* attribution. The
`financials_quarterly` series is modeled on a **realized-in-period** basis (value ramps as each capability goes
live), which is what makes the cumulative-GP curve cross spend at month ~16 exactly as the deck claims. Both views
sum to the same $16.5M / $6.6M over two years — they differ only in intra-program timing. `workstreams[year_1_uplift]`
and `[year_2_uplift]` are therefore the realized splits, not the run-rate splits.

**As-of date.** The dashboard is framed at the **start of Year 2** (end-of-Y1 steering review). Y1 rows are tagged
`data_type = "Actual"`, Y2 rows `"Forecast"`. Roadmap Y1 items are Complete, Y2 Q1 In Progress, later quarters Planned.

---

## Files

| File | Grain | Rows | Role |
|---|---|---|---|
| `dim_quarter.csv` | quarter | 8 | date dimension; `quarter_index` drives all cumulatives & time order |
| `workstreams.csv` | workstream | 4 | dimension: model stack, owner, KPI, Y1/Y2/total uplift & spend |
| `financials_quarterly.csv` | quarter × workstream | 32 | **central fact**: spend, revenue, GP, net per cell |
| `kpis_quarterly.csv` | quarter × KPI | 128 | baseline / glide-path target / actual / RAG gate |
| `roadmap.csv` | initiative | 28 | 24-month plan: owner, gate, completion %, status |
| `risks.csv` | risk | 13 | severity, likelihood×impact score, mitigation, owner |
| `scenario_assumptions.csv` | scenario | 3 | Bear/Base/Bull multipliers + validated expected outputs |

### Key columns
- `dim_quarter`: `quarter`, `quarter_index` (1–8), `phase` (Foundation/Scale), `authorization_amount`, `data_type`, `is_payback_quarter`.
- `financials_quarterly`: `spend`, `revenue_uplift`, `gross_margin_pct` (0.40), `gross_profit_uplift`, `net_contribution` (all $M). Cumulatives are **DAX**, not stored — see `DAX_measures.md`.
- `kpis_quarterly`: `baseline_value`, `final_target`, `period_target` (glide path for that quarter), `actual_value`, `direction` (`higher`/`lower` is better), `gate_status` (Green/Amber/Red). Gate logic is direction-aware: *higher-better* → Green if actual ≥ period target, Amber within 10%, else Red; *lower-better* flips.
- `risks`: `severity` (High/Med/Low), `likelihood` & `impact` (1–5), `risk_score` = L×I (1–25), `status`, `quarter_due`.
- `scenario_assumptions`: four per-workstream multipliers + `gross_margin_pct`, `discount_rate`; plus `expected_*` columns to validate your DAX.

---

## Data model (star schema)

```
                 ┌─────────────────┐
                 │   dim_quarter   │  (quarter_index 1..8)
                 └────────┬────────┘
        ┌─────────────────┼──────────────────┬───────────────┐
        │                 │                  │               │
┌───────┴────────┐ ┌──────┴──────┐   ┌───────┴──────┐  ┌─────┴─────┐
│ financials_    │ │ kpis_       │   │ roadmap      │  │ (risks —  │
│ quarterly (F)  │ │ quarterly(F)│   │ (F)          │  │ no qtr fk;│
└───────┬────────┘ └─────────────┘   └──────────────┘  │ standalone│
        │                                               │ or join on│
┌───────┴────────┐                                      │ quarter_  │
│  workstreams   │  (workstream_id)                      │ due)      │
└────────────────┘                                      └───────────┘
   scenario_assumptions = disconnected slicer table (drives what-if measures)
```

Relationships to create (Model view): see top of `DAX_measures.md`. Set all to single cross-filter direction.
`scenario_assumptions` stays **disconnected** — it's read via `SELECTEDVALUE` in the simulator measures.

---

## Import (2 minutes)

1. Power BI Desktop → **Get Data ▸ Text/CSV** for each file (or **Get Data ▸ Folder** and point at this directory, then expand).
2. In each query, confirm `quarter_index`, numeric `$M`, and `%` columns typed correctly (Transform ▸ Data Type).
3. Model view → draw the four relationships above.
4. New blank table `_Measures`; paste from `DAX_measures.md`.
5. (Optional) mark `dim_quarter` as a date table on `quarter_start_date` for native time intelligence.

---

## Page-by-page build

**Page 1 · Executive Control Tower** — KPI cards: `[Total Spend]`, `[Total Revenue Uplift]`, `[Revenue ROI (net)]`,
`[Payback Quarter]`, `[Net Contribution]`, `[Program Health]`. One combo chart: columns `[Cumulative Spend]` vs
line `[Cumulative GP Uplift]` over `dim_quarter[quarter]` — the crossover at Y2 Q2 **is** the payback visual.
Small multiples of Y1 vs Y2 uplift. Use a RAG colour on the Program Health card via `[Program Health]`.

**Page 2 · Workstream Value Bridge** — Waterfall: category = a manual sort of baseline → each workstream uplift →
total, value = `[Total Revenue Uplift]` by `workstreams[workstream_name]`. Clustered bar of Y1 vs Y2 by workstream.
Four KPI cards (one per workstream primary KPI). Answers "where does the money come from?" — Personalisation is ~50%.

**Page 3 · KPI Gate Dashboard** — Matrix: rows `workstream` ▸ `kpi_name`, columns `dim_quarter[quarter]`,
values `actual_value`. Conditional format the cell **background** by `[Gate Color Code]` (1=red `#C0392B`,
2=amber `#E1A100`, 3=green `#2E8B57`) using *Format ▸ Rules*. Cards: `[Gates Green]` / `[Gates Amber]` / `[Gates Red]`.
Trend Precision and Cart Recovery will read red — they map to risks R06 and R08.

**Page 4 · 24-Month Roadmap Tracker** — Gantt (Marketplace visual *"as Timeline"* or a stacked bar by
`quarter_index`): task = `initiative`, group = `workstream`, colour = `status`. Cards `[Roadmap Completion %]`,
`[Initiatives Complete]` / `[Initiatives Total]`. Column chart `[Spend by Quarter]` with `is_payback_quarter` highlighted.

**Page 5 · Financial Scenario Simulator** — Slicer on `scenario_assumptions[scenario]` (Bear/Base/Bull). Cards:
`[Scenario Revenue Uplift]`, `[Scenario GP Uplift]`, `[Scenario Net Contribution]`, `[Scenario Revenue ROI]`,
`[Scenario NPV]`. Optionally add What-If parameters for GM% and discount rate and wire them into the measures.
Bar of scenario revenue by workstream so the COO sees which lever each scenario leans on.

**Page 6 · Risk & Governance** — Scatter: x = `likelihood`, y = `impact`, size = `risk_score`, colour = `severity`,
play axis or legend = `tier`. Table of `risk_name` / `mitigation` / `owner` / `status` / `quarter_due`. Card
`[Open High Risks]`. Ties to the deck's "HIGH blockers gated in Q1" governance message.

---

## Conditional formatting cheat-sheet
- KPI matrix background: rules on `[Gate Color Code]` → 1 red, 2 amber, 3 green.
- Program Health / workstream health cards: rules on the text value (Green/Amber/Red) → matching fill.
- Payback combo chart: format the GP line gold (`#B8860B`), spend columns navy (`#1B2A4A`) to echo deck styling.

---

## Portfolio framing
> **AI Adoption Value Realization Dashboard for a $75M CPG E-Commerce Platform** — converted a consulting-case AI
> strategy into a six-page executive Power BI control tower tracking $4M investment ROI, four-workstream value
> contribution, KPI gate readiness, 24-month roadmap execution, scenario NPV, and risk governance.

Ship the seven CSVs + `DAX_measures.md` to GitHub alongside the `.pbix`; screenshot pages 1, 2, 4, 5 for the writeup.
