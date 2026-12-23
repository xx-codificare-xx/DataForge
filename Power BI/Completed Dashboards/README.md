# Completed Dashboards

**Purpose:** record each dashboard page once it is built and tied out: the plan it implements, the business question it answers, every visual on it and why that visual type was chosen, and a screenshot.

A page is complete when every value on it matches the SQL tie-out in its record. A page with open items is built, but its record lists what still has to be fixed.

The tie-out values come from the `DF_DW` build of 2026-12-21. After the database is rebuilt from a newer `main`, rerun the tie-out queries and update any value that changes.

| Dashboard | Page | Plan reference | Business question | Status | Record |
|---|---|---|---|---|---|
| Supply Chain & Order Fulfillment | `SC 01 - Overview` | a. [05_supply_chain_dashboard_plan.md](../05_supply_chain_dashboard_plan.md), section 4.1<br>b. [07_supply_chain_and_procurement_build_plan.md](../07_supply_chain_and_procurement_build_plan.md), section 4.4 a | Q2: Do we deliver when we promised? With headline figures for Q1 and Q5 | Built; tie-out passed | [SC_01_Overview.md](SC_01_Overview.md) |
| Supply Chain & Order Fulfillment | `SC 02 - Fulfillment Funnel` | 05 plan section 4.2; 07 plan section 4.4 b | Q1: Are we turning customer orders into shipments, and where are we losing them? | Built; 3 items open | [SC_02_Fulfillment_Funnel.md](SC_02_Fulfillment_Funnel.md) |
| Supply Chain & Order Fulfillment | `SC 03 - Delivery & Ship Mode` | 05 plan section 4.3; 07 plan section 4.4 c | Q3: Are we paying for speed we don't get? | Built; 1 item open | [SC_03_Delivery_Ship_Mode.md](SC_03_Delivery_Ship_Mode.md) |
| Supply Chain & Order Fulfillment | `SC 04 - Regional Map` | 05 plan section 4.4; 07 plan section 4.4 d | Q4: Which regions are hardest and most expensive to serve, and is that because of distance? | Built; 2 items open | [SC_04_Regional_Map.md](SC_04_Regional_Map.md) |
| Supply Chain & Order Fulfillment | `SC 05 - Freight Economics` | 05 plan section 4.5; 07 plan section 4.4 e | Q5: What does delivery cost us, and is it rising because of volume or because of rates? | Built; tie-out passed | [SC_05_Freight_Economics.md](SC_05_Freight_Economics.md) |
| Supply Chain & Order Fulfillment | `SC 06 - Demand & Seasonality` | 05 plan section 4.6; 07 plan section 4.4 f | Q6: When and what do customers buy, so stock and staffing are ready? | Built; 3 items open | [SC_06_Demand_Seasonality.md](SC_06_Demand_Seasonality.md) |

## How to add a page

a. Copy [SC_01_Overview.md](SC_01_Overview.md) and rename it after the page, for example `SC_02_Fulfillment_Funnel.md`.

b. Fill in the visuals table and the tie-out table.

c. In Power BI Desktop, take a screenshot of the whole page with no slicer selected. Save it in `screenshots/` with the same name as the record, for example `screenshots/SC_02_Fulfillment_Funnel.png`.

d. Update the status and the record link in the table above.
