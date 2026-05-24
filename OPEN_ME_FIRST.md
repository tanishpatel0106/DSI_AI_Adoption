# OPEN ME FIRST — DSI AI Adoption Value Realization Dashboard

This folder is a complete, self-contained Power BI deliverable.

## What's inside
```
DSI_AI_Adoption_Dashboard/
├─ DSI_Dashboard.pbip                  ← open THIS in Power BI Desktop
├─ DSI_Dashboard.SemanticModel/        ← data model: 7 tables, relationships, 34 measures (TMDL)
├─ DSI_Dashboard.Report/               ← 6-page report (PBIR)
├─ data/                               ← the 7 source CSVs the model loads
├─ preview/DSI_Dashboard_Preview.html  ← open in any browser to SEE all 6 pages now (no install)
├─ DAX_measures.md                     ← every measure, copy-paste ready
└─ README_build_guide.md              ← data dictionary, star schema, page-by-page build notes
```

## Fastest way to see it
Double-click **`preview/DSI_Dashboard_Preview.html`** — it renders all six pages with the real data, styled
like the strategy deck. Use it for portfolio screenshots. No Power BI required.

## Opening the real Power BI project (.pbip)
A native `.pbix` is a compiled binary that only Power BI Desktop can produce, so this ships as a **PBIP project**
(the supported, folder-based Power BI format). To open:

1. **Power BI Desktop** → *File ▸ Open* → select **`DSI_Dashboard.pbip`**.
   - PBIP is GA in current Desktop. On older builds, enable *File ▸ Options ▸ Preview features ▸ "Power BI Project (.pbip) save"* and restart.
2. The model loads from the CSVs via a parameter called **`DataFolder`**. On first open, set it to the full path
   of the bundled `data` folder:
   - *Transform data ▸ Edit Parameters ▸ DataFolder* → e.g. `C:\Users\you\DSI_AI_Adoption_Dashboard\data`
   - then *Close & Apply* (or *Refresh*).
3. All 34 measures, 4 relationships, and 6 report pages are already defined — nothing to rebuild.

## If a report visual ever looks off
The **semantic model is the robust core** — tables, relationships, and all measures are production-ready. The
report layer is authored to the PBIR schema, but visual specs shift slightly between Power BI versions. If any
visual doesn't bind on your build, the measures are all there: drag them onto the page using
`README_build_guide.md` (it has the exact field-by-field layout for every page) — it's pure drag-and-drop.

## Headline tie-outs (so you can sanity-check on load)
Spend **$4.0M** · Revenue uplift **+$16.5M** · GP uplift **$6.6M** · Net **$2.6M** · GP ROI **1.65×** ·
Net revenue ROI **3.1×** (the deck's "3.2×") · Payback **Y2 Q2** (~16 months).
