# SC 03 - Delivery & Ship Mode

| Field | Value |
|---|---|
| Dashboard | Supply Chain & Order Fulfillment |
| Page | `SC 03 - Delivery & Ship Mode` (page 3 of 6) |
| Plan reference | a. [05_supply_chain_dashboard_plan.md](../05_supply_chain_dashboard_plan.md), section 4.3 (visual specification)<br>b. [07_supply_chain_and_procurement_build_plan.md](../07_supply_chain_and_procurement_build_plan.md), section 4.3.3 (measures) and section 4.4 c (page order) |
| KPIs | `KPI-SCO-02`, `KPI-SCO-03`, `KPI-SCO-04` |
| Business question | Q3: Are we paying for speed we don't get? |
| Decision it informs | Which ship modes to offer, and whether faster modes earn their premium |
| Audience | Supply chain and operations managers |
| Status | Built; 1 tie-out item open (section 4) |

## 1. Screenshot

<!-- Replace with a screenshot taken after the open item in section 4 is fixed, with no slicer selected -->

![SC 03 - Delivery & Ship Mode](screenshots/SC_03_Delivery_Ship_Mode.png)

## 2. List the visuals and their significance

| # | Visual type | Fields and measures | Question it answers | Why this visual type |
|---|---|---|---|---|
| a | 2 synced slicers (dropdown) | `Dim Date[year]`; `Dim Customer[segment]` | Which year and which customer segment am I looking at? | Synced with the other pages |
| b | Clustered bar chart | Y-axis: `Dim Ship Mode[ship_mode]`; X-axis: `Avg Scheduled Ship Days`, `Avg Actual Ship Days` | Does each ship mode deliver within its promise? | Two bars per mode put the promise and the reality side by side; a longer actual bar is a broken promise |
| c | Column chart as a histogram | X-axis: `Fact Shipment[variance_band]` (sorted by `variance_band_sort`); Y-axis: `Shipment Count` | How far off the promise are shipments? | Shows the distribution from early to late; colour runs from teal (early) through amber to red (3+ days late) |
| d | Line chart | X-axis: `Dim Date[year]`; Y-axis: `Late Delivery Share %`; Legend: `Dim Ship Mode[ship_mode]` | Is any ship mode consistently worse, or getting worse? | One line per mode over 10 years shows whether the gap between modes persists |
| e | Key influencers (AI visual) | Analyze: `Fact Shipment[is_late]` = True; Explain by: `ship_mode`, `Dim Geography[region]`, `Dim Location[location_code]`, `Dim Customer[segment]` | What makes a late delivery more likely? | Tests every explanatory field statistically and ranks the values that raise the chance of a late delivery |

## 3. Record the findings

a. The faster the promise, the more often it is broken: Standard is late 9.51% of the time and beats its promise on average (3.67 days against 4); Second Class 11.66%, First Class 11.76%, Same Day 12.36%.

b. Same Day costs about 3.5 times as much per freight unit as Standard and is late most often. The gap between modes persists in every year.

c. 10,340 shipments (44% of all late shipments) arrive 3 or more days late. Every early shipment is exactly 1 day early.

d. Key influencers ranks the customer segment above the ship mode: `segment is INSTITUTION` raises the chance of a late delivery 1.64 times (16.7% late, against 11.7% for Business and 8.4% for Consumer); `ship_mode is FIRST_CLASS` 1.22 times; the DC and the region matter little (1.09 times or less).

## 4. Check the tie-out

No slicer selected, values from SQL on `DF_DW`:

| Visual | Measure | Expected | Result |
|---|---|---|---|
| b | Scheduled / actual days | SAME_DAY 0.00 / 0.56 · FIRST_CLASS 1.00 / 1.51 · SECOND_CLASS 2.00 / 2.49 · STANDARD_CLASS 4.00 / 3.67 | Pass |
| c | Shipment Count by band | 1 Day Early 97,145 · Exact On Time 104,218 · 1 Day Late 6,487 · 2 Days Late 6,627 · 3+ Days Late 10,340 | Values pass. **Open:** bands are in alphabetical order (`Exact On Time` last). Sort `variance_band` by `variance_band_sort` |
| d | Late Delivery Share %, 2010 | SAME_DAY 14.18% · SECOND_CLASS 13.57% · FIRST_CLASS 12.34% · STANDARD_CLASS 10.76% | Pass |
| d | Late Delivery Share %, 2019 | SAME_DAY 14.01% · FIRST_CLASS 12.49% · SECOND_CLASS 11.84% · STANDARD_CLASS 10.20% | Pass |
| e | Late share by segment | INSTITUTION 16.74% · BUSINESS 11.70% · CONSUMER 8.39% | Pass |
| — | Late Delivery Share %, all shipments | 10.43% | Pass |

## 5. Record the model decisions made while building this page

a. Used the `variance_band` and `variance_band_sort` columns that `rpt.vw_fact_shipment` already provides, instead of the calculated columns in section 2.2 of the supply chain plan.

b. Sorted `Dim Ship Mode[ship_mode]` by `promised_days`, so the modes run from fastest to slowest on every page.

c. The histogram has no `2+ Days Early` band, because no shipment arrives more than 1 day early.
