# SC 05 - Freight Economics

| Field | Value |
|---|---|
| Dashboard | Supply Chain & Order Fulfillment |
| Page | `SC 05 - Freight Economics` (page 5 of 6) |
| Plan reference | a. [05_supply_chain_dashboard_plan.md](../05_supply_chain_dashboard_plan.md), section 4.5 (visual specification)<br>b. [07_supply_chain_and_procurement_build_plan.md](../07_supply_chain_and_procurement_build_plan.md), section 4.3.4 (measures) and section 4.4 e (page order) |
| KPIs | `KPI-SCO-05`, `KPI-FIN-06` |
| Business question | Q5: What does delivery cost us, and is it rising because of volume or because of rates? |
| Decision it informs | Freight budgeting and carrier negotiation |
| Audience | Supply chain, operations and finance managers |
| Status | Built; every value tied out against `DF_DW` |

## 1. Screenshot

<!-- Screenshot of the whole page, with no slicer selected -->

![SC 05 - Freight Economics](screenshots/SC_05_Freight_Economics.png)

## 2. List the visuals and their significance

| # | Visual type | Fields and measures | Question it answers | Why this visual type |
|---|---|---|---|---|
| a | 4 KPI cards | `Total Freight Cost`, `Freight per Shipment`, `Freight per Unit`, `Freight % of Revenue SC` | What does delivery cost, per shipment, per unit and against sales? | Four views of the same cost in large type; the share of revenue shows whether freight is eating into margin |
| b | Line and clustered column chart (combo) | X-axis: `Dim Date[year]` → `month_name`; columns: `Total Freight Cost`; line: `Freight per Unit` | Is cost rising because of volume or because of rates? | Total cost (columns) and the unit rate (line) on one time axis; if the columns grow faster than the line, the increase is volume |
| c | Matrix heatmap | Rows: `Dim Geography[region]`; columns: `Dim Ship Mode[ship_mode]`; values: `Freight per Shipment` | Which lanes, region by ship mode, are expensive? | A colour scale on a grid shows the most expensive combinations at once |
| d | Table | `Dim Customer[segment]`, `Shipment Count`, `Units per Shipment`, `Freight per Shipment`, `Freight per Unit` | Which customers are expensive to deliver to, per shipment and per unit? | Shows that cost per shipment and cost per unit rank the segments differently, which a single chart would hide |

## 3. Record the findings

a. Freight totals $47.65M, which is 10.04% of revenue, $211.96 per shipment and $7.74 per unit.

b. Total freight rose 84% from 2010 ($3.72M) to 2019 ($6.85M), while the cost per unit rose 25% ($6.88 to $8.63), about 2.5% a year. Most of the increase is volume; the rest is carrier rate inflation.

c. Freight stays about 10% of revenue in every year (9.57% in 2010, 10.13% in 2019), so selling prices have kept pace with freight rates.

d. The ship mode drives cost more than the region: in every region Same Day costs about 3.6 times Standard (Midwest $577.23 against $163.45; South $498.34 against $137.41).

e. Cost per shipment is misleading on its own. Institutions pay $741.82 per shipment but only $6.86 per unit, because they ship 108 units at a time. Business pays $9.23 per unit, the least efficient segment; Consumers pay $23.54 per shipment and $8.06 per unit.

## 4. Check the tie-out

No slicer selected, values from SQL on `DF_DW`:

| Visual | Measure | Expected | Result |
|---|---|---|---|
| a | Total Freight Cost | $47,653,279.74 | Pass |
| a | Freight per Shipment | $211.96 | Pass |
| a | Freight per Unit | $7.74 | Pass |
| a | Freight % of Revenue SC | 10.04% (revenue $474,641,561.35) | Pass |
| b | Total Freight Cost by year | 2010 $3.72M · 2014 $4.23M · 2019 $6.85M | Pass |
| b | Freight per Unit by year | 2010 $6.88 · 2014 $7.51 · 2017 $8.05 · 2019 $8.63 | Pass |
| c | MIDWEST | Same Day $577.23 · First $358.78 · Second $253.34 · Standard $163.45 | Pass |
| c | NORTHEAST | Same Day $491.56 · First $307.36 · Second $204.61 · Standard $139.29 | Pass |
| c | SOUTH | Same Day $498.34 · First $295.69 · Second $204.50 · Standard $137.41 | Pass |
| c | WEST | Same Day $566.13 · First $346.59 · Second $240.19 · Standard $158.90 | Pass |
| d | BUSINESS | 52,292 · 39.42 · $363.90 · $9.23 | Pass |
| d | CONSUMER | 138,327 · 2.92 · $23.54 · $8.06 | Pass |
| d | INSTITUTION | 34,198 · 108.06 · $741.82 · $6.86 | Pass |

## 5. Record the model decisions made while building this page

a. Created the measure table `_Measures_Finance` with the `Revenue` measure, which `Freight % of Revenue SC` needs. The finance lead owns this table; the supply chain dashboard only reads `Revenue`.

b. Added the measure `Units per Shipment`, which explains why cost per shipment and cost per unit rank the segments differently.

c. Replaced the plan's "Top 10 costliest states" bar with the segment table. The states are already covered on `SC 04`, and the segment view answers Q5 better.

d. The combo chart starts at year level, with drill-down to month, so the rate trend is readable.
