<!--
  Sections marked [in brackets] need real information before publishing.
-->

<div align="center">

# EWI Finished Goods Ex-Works Lead Time Performance

### Know how long every finished good takes to be ready. Spot lead time risk before it reaches the customer.

![Power BI](https://img.shields.io/badge/Power%20BI-Executive%20Decision%20Support-F2C811?logo=powerbi&logoColor=black)
![Scope](https://img.shields.io/badge/Scope-Ex--Works%20LT%20%7C%20LT%20Change%20%7C%20BOM%20Cost-1f6feb)
![Refresh](https://img.shields.io/badge/Refresh-Daily%2007:00%20%28ICT%29-2ea44f)
![Version](https://img.shields.io/badge/Version-v1.1.0-blue)
![Status](https://img.shields.io/badge/Status-Production-success)

**One view of finished goods lead time, the components that drive it, and how supplier lead times are moving.**

[🚀 **Open Report**](https://app.powerbi.com/groups/b97a4d05-512b-4db7-9a8d-698d5bd98cdf/reports/db124c2c-0189-4364-b47e-f1bf1b1e7213/d9acb40edd16fcb6c83e?experience=power-bi) &nbsp;•&nbsp; [🔑 **Request Access**](mailto:quyentl@ewmfg.com) &nbsp;•&nbsp; [💬 **Give Feedback**](mailto:quyentl@ewmfg.com)

<img src="./Assets/HomePage.png" alt="Lead Time report home page" width="100%"/>

</div>

---

## Executive Snapshot

The EWI Finished Goods Ex-Works Lead Time Performance report shows how long each finished good (FG) needs from ordering materials until it is ready for pickup at the EWI factory. It traces that lead time back to the purchased components that drive it, tracks how supplier lead times change month over month, and shows the material cost of each finished good.

It helps teams move from **"How long will this product take?"** to **"Which component is the bottleneck, is it getting worse, and what does the product cost to build?"**

| Decision question | What the report provides |
|---|---|
| How long does each finished good take to be ready? | Ex-Works lead time per FG, in days and weeks, with average, longest and shortest values. |
| Which projects carry long lead time risk? | Projects and raw materials over 180 days, grouped into lead time buckets. |
| Which component drives the lead time? | FG-to-component breakdown showing supplier lead time, transit time and production time. |
| Are supplier lead times getting better or worse? | Month-over-month change per component: increases, decreases, largest movers and affected projects. |
| What does it cost to build one finished good? | Costed BOM (Bill of Materials): quantity per FG × unit price for every purchased component. |

> 💡 **Before:** lead times were checked part by part in Epicor and combined manually in spreadsheets, with no view of the full finished good and no record of how supplier lead times changed over time.
> **Now:** every finished good's ex-works lead time, its bottleneck component, monthly lead time movement and BOM cost are in one report, refreshed automatically every morning.

## Why It Matters

- **Realistic commitments:** quote delivery dates based on the slowest component, not on assumptions.
- **Early risk signal:** see when supplier lead times increase before they affect new orders.
- **Focused follow-up:** identify the project, finished good and component behind a long lead time.
- **Cost context:** see the material cost of a finished good alongside its lead time.

---

## Who Is This For?

| Role | Typical question | Start on page |
|---|---|---|
| 👔 Leadership | How many projects are over 180 days, and is lead time trending up? | **Home Page** → **Lead Time Executive Review** |
| 🤝 Sales / Customer Service | What lead time can we quote for this product? | **Finished Goods Ex-Works Lead Time Tracker** |
| 📦 Material Planner | Which component makes this finished good so slow? | **Finished Goods – Component Lead Time** |
| 🛒 Buyer / Purchasing | Which suppliers increased lead time this month? | **Lead Time Tracking Month Over Month** |
| 💰 Costing / Engineering | What is the material cost of this finished good? | **Costed Bill of Materials** |

---

## Get Started in 2 Steps

1. **Request access** → Contact Mr. Quyen (ltquyen@ewi.vn / quyentl@ewmfg.com).
2. **Open the report** → [🚀 **Open Dashboard**](https://app.powerbi.com/groups/b97a4d05-512b-4db7-9a8d-698d5bd98cdf/reports/db124c2c-0189-4364-b47e-f1bf1b1e7213/d9acb40edd16fcb6c83e?experience=power-bi).

> ✅ Nothing to install. No Power BI knowledge required.

---

## Report Pages

The report opens on **Home Page**. Use the navigation buttons to move between sections.

| Section | Page | Purpose |
|---|---|---|
| Overview | **Home Page** | Entry point and navigation to all sections. |
| Overview | **Lead Time Executive Review** | Headline KPIs (Key Performance Indicators): average / longest / shortest FG lead time, projects and raw materials over 180 days. |
| 1 · Lead Time Analysis | **Finished Goods Ex-Works Lead Time Tracker** | Lead time per finished good and project, grouped into lead time buckets. |
| 1 · Lead Time Analysis | **Finished Goods Lead Time** | Ex-works lead time split into supplier lead time, transit time and production time. |
| 1 · Lead Time Analysis | **Finished Goods – Component Lead Time** | Components used by each finished good and the lead time each one adds. |
| 2 · Lead Time Change | **Lead Time Tracking Month Over Month** | Supplier lead time change versus the previous monthly snapshot: increases, decreases, distribution and top movers. |
| 2 · Lead Time Change | **Lead Time Tracking Month Over Month Detail** | Component-level list of lead time changes. |
| 3 · BOM Cost | **Costed Bill of Materials** | Material cost and number of components per finished good. |
| 3 · BOM Cost | **Costed Bill of Materials Detail** | Quantity, unit of measure, unit price and cost for each component. |
| Drill-through | **Finished Goods Lead Time / FG – Component Lead Time / Month Over Month / Costed BOM Drill Through** | Detail behind a selected finished good, component or project. |
| Reference | **Glossary** | Definitions and formulas for every KPI. |

<details>
<summary>📸 View screenshots of each page</summary>

![Home Page](./images/page_01_home.png)
![Lead Time Executive Review](./images/page_02_executive_review.png)
![FG Ex-Works Lead Time Tracker](./images/page_03_fg_lead_time_tracker.png)
![FG Component Lead Time](./images/page_04_fg_component_lead_time.png)
![Lead Time Month Over Month](./images/page_05_lead_time_month_over_month.png)
![Costed BOM](./images/page_06_costed_bom.png)

</details>

---

## Key Measures

| Measure | Definition (plain language) | Target / Threshold | Color logic |
|---|---|---|---|
| **FG Ex-Works Lead Time** | Days from ordering materials until one finished good is ready for pickup at EWI = longest component supplier lead time + transit time + 28 days of production. | ≤ 180 days (26 weeks) | Lead time bucket colors |
| **Average / Longest / Shortest FG Ex-Works Lead Time** | Average, highest and lowest ex-works lead time of the selected finished goods (shortest ignores items with no lead time). Shown in days and weeks. | | |
| **Total FG Products / Total Raw Materials** | Number of finished goods tracked / purchased components used, each part number counted once. | | |
| **% Project > 180 Days** | Share of projects with at least one finished good needing more than 180 days. | Decreasing month over month | |
| **% Raw Material > 180 Days** | Share of components whose supplier needs more than 180 days to deliver. | Decreasing month over month | |
| **LT Bucket** | Groups finished goods by lead time: 0–60, 60–90, 90–120, 120–150, 150–180, > 180 days (0–9, 9–13, 13–18, 18–22, 22–26, > 26 weeks). | | 🟦 short → 🟥 long |
| **Lead Time Change (Lag 0 vs Lag 1)** | Supplier lead time now − supplier lead time at the previous monthly snapshot. | ≤ 0 days (no increase) | 🟦 decrease · 🟥 increase |
| **Largest Increase / Largest Decrease** | Biggest rise / drop in supplier lead time since the previous snapshot, with the affected component and projects. | | |
| **Increase RM / AVG Increase RM** | Number of components whose lead time went up, and their average increase in days. | | |
| **Project with LT Increase / Decrease (%)** | Number and share of projects with at least one component whose lead time went up / down. | | |
| **Total Cost FG** | Purchased material cost to build one finished good = Σ (quantity per FG × unit price), in USD. | | |
| **Total RMs** | Number of purchased components in the finished good's BOM. | | |

> Use the report's **Glossary** page as the source for detailed formulas and units.
> 📌 Definitions agreed with [Approver] on [Date].

---

## How to Use

1. Start at **Home Page** → **Lead Time Executive Review** for the overall picture.
2. Open **Finished Goods Ex-Works Lead Time Tracker** and filter by customer, project or lead time bucket.
3. Drill through a finished good to see which component drives its lead time.
4. Check **Lead Time Tracking Month Over Month** to see which suppliers changed lead time and which projects are affected.
5. Use **Costed Bill of Materials** when cost needs to be reviewed alongside lead time.

### Pro Tips

| Action | How to |
|---|---|
| 🔎 See the component behind a long lead time | Right-click a finished good → **Drill through** → **Finished Goods – Component Lead Time Drill Through** |
| 📈 See which projects a lead time change affects | Right-click a component on the Month Over Month page → **Drill through** |
| 🔁 Switch between days and weeks | Use the days / weeks visuals or the **LT Bucket** legend |
| 💬 See extra information | Hover over a visual to show the **tooltip** |
| 📤 Export a list for follow-up | `...` on a table → **Export data** |
| ↩️ Clear all filters | Select **Reset to default** in the top bar of Power BI Service |

---

## Real-World Use Cases

> **🤝 Customer Service:** *"Before confirming a delivery date for a new order, I open the Lead Time Tracker, check the finished good's ex-works lead time and drill through to see which component drives it. If that component is over 26 weeks, I ask Purchasing to confirm with the supplier before replying to the customer."*

> **🛒 Buyer:** *"At the start of each month I open Lead Time Tracking Month Over Month, sort by the largest increases and drill through to the affected projects. I follow up with those suppliers first and look for alternate sources for components that keep increasing."*

---

## Data Architecture

![Power BI Structure](./Assets/Structure_BI.png)

| Component | Details |
|---|---|
| **Data sources** | Epicor Kinetic ERP (Enterprise Resource Planning) via Azure SQL `REPORT_DB`: exploded BOM (`EWI_BOM_Exclude_BOO_Exploded`), supplier lead time and transit time (`VendPart`, `PartXRefVend`, `PartPlant`), MOQ (Minimum Order Quantity) price breaks (`VendPBrk`), part master, customers, exchange rates, sales order revenue (`vw_PB_SalesOrder_EWI`), monthly lead time snapshots (`EWI_Part_Leadtime_Snapshot`) |
| **ETL (Extract, Transform, Load)** | SQL queries in Power Query; Power Query steps for lead time buckets, representative FG per project and glossary |
| **Gateway** | On-premises data gateway — Report DB |
| **Data model** | Star schema: 4 fact tables (`Fact_FG_Leadtime`, `Fact_FG_Compoent_Leadtime`, `Fact_Leadtime_Snapshot`, `Fact_Leadtime_Snapshot_Pivot`), dimension tables for FG / RM part master, customer, lead time bucket and BOM cost |
| **Workspace** | East West Industries |

---

## Data Refresh & Snapshots

| Item | Value |
|---|---|
| Refresh frequency | Daily at 07:00 AM ICT (Indochina Time) |
| Snapshot timing (for month-over-month comparison) | Monthly — the latest snapshot of each month is compared with the previous month |
| Lead time history kept | Current month vs. previous month (Lag 1) and the month before (Lag 2) |
| Data latency | Max 3 hours behind Epicor |
| Check last refresh | Displayed refresh time (Ho Chi Minh, Vietnam) on each page |

---

## Data Model & DAX (Data Analysis Expressions) — *for developers*

<details>
<summary>Expand for technical details</summary>

### Relationship diagram
![Data Model](./images/data_model.png)

### Key measures
```dax
Average FG Ex-Works Lead Time =
    FORMAT ( AVERAGE ( Fact_FG_Leadtime[Ex'Work] ) / 7, "#,##" ) & " Weeks"

% Project > 180 Days Max Ex-Works Lead Time =
VAR _ProjectsOver180Days =
    COUNTROWS (
        FILTER (
            VALUES ( Dim_PartMaster_FG[Project Name] ),
            CALCULATE ( MAX ( Fact_FG_Leadtime[Ex'Work] ) ) > 180
        )
    )
VAR _TotalProjects = DISTINCTCOUNT ( Dim_PartMaster_FG[Project Name] )
RETURN DIVIDE ( _ProjectsOver180Days, _TotalProjects, 0 )

Increase RM =
    CALCULATE (
        DISTINCTCOUNT ( Fact_Leadtime_Snapshot[RM Part Number] ),
        Fact_Leadtime_Snapshot[Lag 0 vs 1 LT] > 0
    )

Total Cost FG =
    CALCULATE (
        SUM ( 'Dim_BOM_Cost (2)'[Final Cost] ),
        USERELATIONSHIP ( 'Dim_BOM_Cost (2)'[FG Part Num], Dim_PartMaster_FG[FG Part Number] )
    )
```

### Naming conventions
| Object | Convention | Example |
|---|---|---|
| Fact table | `Fact_` + name | `Fact_FG_Leadtime` |
| Dimension table | `Dim_` + name | `Dim_PartMaster_FG` |
| Measure | Full descriptive name, no abbreviations | `Average FG Ex-Works Lead Time` |

### Folder structure
```
📁 Leadtime/
├── 📄 EWI Finished Goods Ex-Works Lead Time Performance.pbip
├── 📁 EWI Finished Goods Ex-Works Lead Time Performance.Report/          # Pages, visuals, images
├── 📁 EWI Finished Goods Ex-Works Lead Time Performance.SemanticModel/   # Tables, measures, relationships (TMDL)
├── 📁 images/          # Screenshots used in this README
└── 📄 README.md
```

</details>

---

## Scope & Interpretation

**Finished goods in scope:** active EWI top-level assemblies (TLA) with part numbers starting with `V` and a `3` or `4` in the 6th character; parts described as *Obsolete* are excluded.
**Components in scope:** purchased parts (type `P`) in the exploded BOM; inactive and phantom parts are excluded.
**Supplier lead time:** taken from the primary vendor of each part, using the most recent effective record. The supplier part lead time is used when it exists; otherwise the Epicor vendor part lead time is used.
**Production time:** a fixed 28 days (4 weeks) for every finished good.

Ex-works lead time is a planning estimate based on the lead time data maintained in Epicor. It is not a confirmed delivery date.

### Known Limitations

| Limitation | Impact | Workaround |
|---|---|---|
| Production time is fixed at 28 days | Actual production time per product is not reflected | Adjust manually for products with longer or shorter build times |
| Only the primary vendor's lead time is used | Alternate vendors with shorter lead times are not considered | Check alternate vendors in Epicor |
| Parts with no lead time in Epicor | Shown as **No Lead Time**; the FG lead time may be understated | Update vendor lead time in Epicor |
| Month-over-month view lists only components whose lead time or transit time changed | Unchanged components do not appear on the change pages | Use the component lead time pages for the full list |
| Components with a missing unit of measure conversion | BOM cost may be inaccurate for those components | Review the parts in **Dim_Part_IUM_Not_Set_Up** and set up the IUM (Inventory Unit of Measure) conversion in Epicor |

---

## Roadmap — *Optional*

- [x] v1.0 — Ex-works lead time, month-over-month lead time change and costed BOM pages
- [x] v1.1 — Additional required fields and filters
- [ ] v1.2 — Production time per product instead of a fixed 28 days
- [ ] v1.3 — Lead time alerts for components with large month-over-month increases

---

## Changelog

| Version | Date | Changes |
|---|---|---|
| v1.0.0 | 09/04/2026 | Initial release |
| v1.1.0 | 09/04/2026 | Added required fields and filters |

---

## FAQ (Frequently Asked Questions)

<details>
<summary><b>Why does a finished good show a long lead time when most of its parts are in stock?</b></summary>

The report measures lead time from ordering materials, not from current stock. It shows how long a new build would take if every component had to be purchased.
</details>

<details>
<summary><b>Why is the lead time in weeks a round number while the days are not?</b></summary>

Weeks are calculated as days ÷ 7 and rounded for display. Use the days value for exact comparisons.
</details>

<details>
<summary><b>Why did a component's lead time change this month?</b></summary>

The supplier lead time or transit time was updated in Epicor between the previous and the current monthly snapshot. See **Lead Time Tracking Month Over Month Detail** for the before and after values.
</details>

<details>
<summary><b>When is the data updated?</b></summary>

See **Data Refresh & Snapshots** above.
</details>

---

## Glossary

Full definitions are on the report's **Glossary** page. Common terms:

| Term | Meaning |
|---|---|
| Ex-Works (EXW) | The point when goods are ready for pickup at the EWI factory. |
| FG (Finished Goods) | Completed products sold to customers. |
| RM (Raw Material) | Purchased components used to build a finished good. |
| TLA (Top Level Assembly) | The finished good at the top of the bill of materials. |
| BOM (Bill of Materials) | The list of components and quantities needed to build a finished good. |
| Lead Time | Days the supplier needs to deliver a component. |
| Transit Time | Days needed to ship a component from the supplier to EWI. |
| Snapshot / Lag | A saved copy of lead times at a point in time. Lag 0 = current, Lag 1 = previous month, Lag 2 = the month before. |

---

## Support & Contacts

| Role | Owner | Contact |
|---|---|---|
| Report Owner | Dương Thị Yến Linh | pbideveloper1@ewi.vn (EWI) / linhdty@ewmfg.com (EWM) |

---

<div align="center">

**Built to turn lead time data into realistic commitments and early supplier action.**

*EWI · Power BI · Ex-Works Lead Time, Lead Time Change & BOM Cost*

*Last updated: 2026-12-07 · Built by Dương Thị Yến Linh / Business Insight (Manager: Mr. Quyen – quyentl@ewmfg.com)*

</div>