# DSI AI Adoption — DAX Measures Library

Paste these into a dedicated **`_Measures`** table (Modeling ▸ New table ▸ leave blank ▸ add measures).
Table names assume: `financials_quarterly`, `workstreams`, `dim_quarter`, `kpis_quarterly`, `roadmap`, `risks`, `scenario_assumptions`.

Relationships (all single-direction, many-to-one toward the dims):
`financials_quarterly[quarter_index]` → `dim_quarter[quarter_index]`,
`kpis_quarterly[quarter_index]` → `dim_quarter[quarter_index]`,
`roadmap[quarter_index]` → `dim_quarter[quarter_index]`,
`financials_quarterly[workstream_id]` → `workstreams[workstream_id]`.

---

## 1 · Core program financials (Executive Control Tower)

```DAX
Total Spend            = SUM ( financials_quarterly[spend] )
Total Revenue Uplift   = SUM ( financials_quarterly[revenue_uplift] )
Total GP Uplift        = SUM ( financials_quarterly[gross_profit_uplift] )
Net Contribution       = [Total GP Uplift] - [Total Spend]

-- Two ROI conventions. The deck headline "3.2x" is the NET revenue ROI.
Revenue ROI (gross x)  = DIVIDE ( [Total Revenue Uplift], [Total Spend] )          -- 4.1x
Revenue ROI (net)      = DIVIDE ( [Total Revenue Uplift] - [Total Spend], [Total Spend] )  -- 3.1x  ≈ deck 3.2x
GP ROI                 = DIVIDE ( [Total GP Uplift], [Total Spend] )                -- 1.65x
```

## 2 · Cumulatives + payback (Control Tower trend & Roadmap)

```DAX
Cumulative Spend =
CALCULATE (
    [Total Spend],
    FILTER ( ALL ( dim_quarter ),
             dim_quarter[quarter_index] <= MAX ( dim_quarter[quarter_index] ) )
)

Cumulative GP Uplift =
CALCULATE (
    [Total GP Uplift],
    FILTER ( ALL ( dim_quarter ),
             dim_quarter[quarter_index] <= MAX ( dim_quarter[quarter_index] ) )
)

Cumulative Revenue Uplift =
CALCULATE (
    [Total Revenue Uplift],
    FILTER ( ALL ( dim_quarter ),
             dim_quarter[quarter_index] <= MAX ( dim_quarter[quarter_index] ) )
)

Cumulative Net Contribution = [Cumulative GP Uplift] - [Cumulative Spend]

-- First quarter where cumulative GP catches cumulative spend (= payback quarter)
Payback Quarter =
VAR T =
    ADDCOLUMNS (
        ALL ( dim_quarter[quarter_index], dim_quarter[quarter] ),
        "@cumGP",
            CALCULATE ( [Total GP Uplift],
                FILTER ( ALL ( dim_quarter ), dim_quarter[quarter_index] <= EARLIER ( dim_quarter[quarter_index] ) ) ),
        "@cumSp",
            CALCULATE ( [Total Spend],
                FILTER ( ALL ( dim_quarter ), dim_quarter[quarter_index] <= EARLIER ( dim_quarter[quarter_index] ) ) )
    )
RETURN
    MINX ( FILTER ( T, [@cumGP] >= [@cumSp] ), dim_quarter[quarter] )
-- expected: "Y2 Q2"  (~month 16)
```

## 3 · Program health (Control Tower KPI card / RAG)

```DAX
% KPIs Green =
DIVIDE (
    CALCULATE ( DISTINCTCOUNT ( kpis_quarterly[kpi_name] ),
                kpis_quarterly[gate_status] = "Green",
                kpis_quarterly[quarter_index] = MAX ( dim_quarter[quarter_index] ) ),
    CALCULATE ( DISTINCTCOUNT ( kpis_quarterly[kpi_name] ),
                kpis_quarterly[quarter_index] = MAX ( dim_quarter[quarter_index] ) )
)

Program Health =
VAR pctGreen = [% KPIs Green]
VAR onTrackFin = [Cumulative GP Uplift] >= [Cumulative Spend] * 0.9
RETURN
    SWITCH ( TRUE (),
        pctGreen >= 0.70 && onTrackFin, "Green",
        pctGreen >= 0.50,               "Amber",
        "Red" )
```

## 4 · KPI gate dashboard

```DAX
KPI Achievement % =
AVERAGEX (
    VALUES ( kpis_quarterly[kpi_name] ),
    VAR a = CALCULATE ( AVERAGE ( kpis_quarterly[actual_value] ) )
    VAR t = CALCULATE ( AVERAGE ( kpis_quarterly[period_target] ) )
    VAR dir = CALCULATE ( SELECTEDVALUE ( kpis_quarterly[direction] ) )
    RETURN IF ( dir = "lower", DIVIDE ( t, a ), DIVIDE ( a, t ) )   -- >=1 means at/above target
)

Gates Green = CALCULATE ( COUNTROWS ( kpis_quarterly ), kpis_quarterly[gate_status] = "Green" )
Gates Amber = CALCULATE ( COUNTROWS ( kpis_quarterly ), kpis_quarterly[gate_status] = "Amber" )
Gates Red   = CALCULATE ( COUNTROWS ( kpis_quarterly ), kpis_quarterly[gate_status] = "Red" )

-- numeric code to drive conditional-format colour on a matrix
Gate Color Code =
SWITCH ( SELECTEDVALUE ( kpis_quarterly[gate_status] ),
    "Green", 3, "Amber", 2, "Red", 1, 0 )
```

## 5 · Roadmap tracker

```DAX
Roadmap Completion % = AVERAGE ( roadmap[completion_pct] )
Initiatives Total    = COUNTROWS ( roadmap )
Initiatives Complete = CALCULATE ( COUNTROWS ( roadmap ), roadmap[status] = "Complete" )
Spend by Quarter     = SUM ( financials_quarterly[spend] )   -- works on roadmap page via dim_quarter
```

## 6 · Risk & governance

```DAX
Open High Risks =
CALCULATE ( COUNTROWS ( risks ),
    risks[severity] = "High",
    risks[status] IN { "Open", "Mitigating" } )

Avg Risk Score = AVERAGE ( risks[risk_score] )     -- likelihood × impact, 1–25
Risks Closed   = CALCULATE ( COUNTROWS ( risks ), risks[status] = "Closed" )
```

## 7 · Scenario simulator (what-if)

Create a **What-If Parameter** (Modeling ▸ New parameter ▸ Numeric range) OR a single-select slicer on
`scenario_assumptions[scenario]`. The measures below recompute uplift live from the selected row's multipliers
against each workstream's base 2-yr uplift in `workstreams[total_uplift]`.

```DAX
Sel Pricing Mult = SELECTEDVALUE ( scenario_assumptions[pricing_uplift_multiplier], 1 )
Sel Trend Mult   = SELECTEDVALUE ( scenario_assumptions[trend_uplift_multiplier], 1 )
Sel Pers Mult    = SELECTEDVALUE ( scenario_assumptions[personalization_uplift_multiplier], 1 )
Sel CX Mult      = SELECTEDVALUE ( scenario_assumptions[cx_uplift_multiplier], 1 )
Sel GM           = SELECTEDVALUE ( scenario_assumptions[gross_margin_pct], 0.40 )
Sel Discount     = SELECTEDVALUE ( scenario_assumptions[discount_rate], 0.12 )

Scenario Revenue Uplift =
SUMX ( workstreams,
    workstreams[total_uplift] *
    SWITCH ( workstreams[workstream_name],
        "Forecasting & Pricing", [Sel Pricing Mult],
        "Trend Detection",       [Sel Trend Mult],
        "Personalisation",       [Sel Pers Mult],
        "Customer Experience",   [Sel CX Mult], 1 ) )

Scenario GP Uplift       = [Scenario Revenue Uplift] * [Sel GM]
Scenario Net Contribution= [Scenario GP Uplift] - [Total Spend]
Scenario Revenue ROI     = DIVIDE ( [Scenario Revenue Uplift], [Total Spend] )

-- discounted 3-yr NPV: 8 program quarters of net cashflow (scaled to scenario)
-- plus a 4-quarter Y3 tail at the Y2Q4 run-rate.
Scenario NPV =
VAR ratio = DIVIDE ( [Scenario Revenue Uplift], 16.5 )
VAR rq    = ( 1 + [Sel Discount] ) ^ 0.25 - 1
VAR flows =
    ADDCOLUMNS ( ALL ( dim_quarter ),
        "@net",
            ( CALCULATE ( [Total GP Uplift] ) * ratio - CALCULATE ( [Total Spend] ) ) )
VAR pv = SUMX ( flows, [@net] / ( 1 + rq ) ^ dim_quarter[quarter_index] )
VAR tail = MAXX ( FILTER ( flows, dim_quarter[quarter_index] = 8 ), [@net] )
VAR pvTail = SUMX ( GENERATESERIES ( 9, 12 ), tail / ( 1 + rq ) ^ [Value] )
RETURN pv + pvTail
```

Validation targets (from `scenario_assumptions.csv`): **Bear** ≈ $10.8M rev / NPV $3.2M · **Base** $16.5M / NPV $5.8M · **Bull** ≈ $22.4M / NPV $8.9M.
