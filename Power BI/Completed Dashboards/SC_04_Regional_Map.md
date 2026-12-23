# SC 04 - Regional Map

| Field | Value |
|---|---|
| Dashboard | Supply Chain & Order Fulfillment |
| Page | `SC 04 - Regional Map` (page 4 of 6) |
| Plan reference | a. [05_supply_chain_dashboard_plan.md](../05_supply_chain_dashboard_plan.md), section 4.4 (visual specification)<br>b. [07_supply_chain_and_procurement_build_plan.md](../07_supply_chain_and_procurement_build_plan.md), sections 4.3.4 and 4.3.6 (measures) and section 4.4 d (page order) |
| KPIs | Regional view of `KPI-SCO-02`, `KPI-SCO-03` and `KPI-SCO-05` |
| Business question | Q4: Which regions are hardest and most expensive to serve, and is that because of distance? |
| Decision it informs | Whether the DC network is in the right places; which states need a closer DC or better carrier rates |
| Audience | Supply chain and operations managers |
| Status | Built; 2 items open on the map (section 4) |

## 1. Screenshot

<!-- Replace with a screenshot taken after the open items in section 4 are fixed, with no slicer selected -->

![SC 04 - Regional Map](screenshots/SC_04_Regional_Map.png)

## 2. List the visuals and their significance

| # | Visual type | Fields and measures | Question it answers | Why this visual type |
|---|---|---|---|---|
| a | 2 synced slicers (dropdown) | `Dim Date[year]`; `Dim Customer[segment]` | Which year and which customer segment am I looking at? | Synced with the other pages |
| b | Slicer (tiles) | `Map Metric[Metric]`: Late Delivery Share %, Freight per Shipment, Avg Delivery Days, Shipments | Which measure should colour the map? | One map serves four measures; the viewer picks the measure |
| c | Filled map | Location: `Dim Geography[state_name]`; fill colour (conditional formatting): `Map Metric Value`; tooltips: `Shipment Count`, `Customer OTD %`, `Freight per Shipment`, `Avg Distance to Customer (mi)`; title: `Map Title` | Where are the hard and expensive states? | A shaded map shows geographic patterns, such as distance from the DCs, that a table hides |
| d | Scatter chart | Details: `state_name`; X-axis: `Avg Distance to Customer (mi)`; Y-axis: `Freight per Shipment`; size: `Shipment Count`; legend: `Dim Geography[serving_dc_code]` | Is the cost difference caused by distance? | Plots cause (distance) against effect (cost) for every state at once; bubble size shows which states matter most |
| e | Matrix | Rows: `Dim Geography[region]` → `state_name`; values: `Shipment Count`, `Customer OTD %`, `Avg Actual Ship Days`, `Freight per Shipment`, `Avg Distance to Customer (mi)` | What are the exact figures for each region and state? | Gives the numbers behind the map, from region down to state, with a colour scale on freight |

## 3. Record the findings

a. Distance drives cost clearly. Alaska (2,337 miles) costs $423.44 per shipment and Hawaii $375.38, while Pennsylvania (17 miles from `DC_EAST`) costs $195.25.

b. Distance drives lateness only slightly: the Midwest, the furthest region (519 miles on average), is late 10.92% of the time; the Northeast, the closest (158 miles), 9.93%.

c. The scatter chart shows steps, not a smooth line: states cluster around $200 under 500 miles and around $270 between 500 and 1,000 miles. These steps are the carrier's distance-band rate card, so moving a state into a lower band changes its cost more than shortening the distance within a band.

d. The South is the largest market (85,129 shipments) and among the cheapest to serve ($195.54). North Dakota ($310.17), South Dakota ($300.57) and Idaho ($290.00) are the most expensive states outside Alaska and Hawaii, and the candidates for a closer DC or better rates.

## 4. Check the tie-out

No slicer selected, values from SQL on `DF_DW`:

| Visual | Measure | Expected | Result |
|---|---|---|---|
| e | MIDWEST | 46,999 · 89.08% · 3.10 · $235.23 · 519 mi | Pass |
| e | NORTHEAST | 39,302 · 90.07% · 2.80 · $199.21 · 158 mi | Pass |
| e | SOUTH | 85,129 · 89.86% · 2.83 · $195.54 · 223 mi | Pass |
| e | WEST | 53,387 · 89.17% · 3.06 · $227.07 · 428 mi | Pass |
| e | Total | 224,817 · 89.57% · 2.93 · $211.96 | Pass |
| e, d | Costliest states | Alaska $423.44 · Hawaii $375.38 · North Dakota $310.17 · South Dakota $300.57 · Idaho $290.00 | Pass |
| c | Map colour | Shaded by the selected metric, light to dark | **Open:** screenshot shows a different colour per state, because `state_name` is in the **Legend** well. Remove it from Legend and set **Fill colors → fx → Gradient** on `Map Metric Value` |
| c | Map title | Follows the selector, for example "Map: Shipments by state" | **Open:** screenshot shows the text "Map Title". Set **Title → Text → fx → Field value → `Map Title`** |
| b, c | Selector text | Matches the strings in `Map Metric Value`, `Map Title` and the dynamic format exactly | To check: the screenshot shows `AvgShipDays`, `Late_Delivery_Sh…`, `Freight_Per_Ship…`, `Shipment_Count`; the DAX must use the same text |

## 5. Record the model decisions made while building this page

a. Replaced the plan's field parameter `FP_SC_Map_Metric` with a disconnected selector table `Map Metric` and the measure `Map Metric Value`. A map's colour is set by conditional formatting, which cannot use a field parameter.

b. Replaced `Customer OTD %` with `Late Delivery Share %` in the selector, so a darker colour always means worse, and left out `Revenue`, which does not answer Q4.

c. Added the measure `Avg Distance to Customer (mi)`, weighted by shipments, so busy states count more.

d. Used the Filled map visual after enabling **File → Options → Security → Use Map and Filled Map visuals**. If the organisation blocks the online map service, use the Shape map visual (preview), which has the US state outlines built in.
