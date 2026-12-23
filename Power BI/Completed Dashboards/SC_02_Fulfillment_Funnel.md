# SC 02 - Fulfillment Funnel

| Field | Value |
|---|---|
| Dashboard | Supply Chain & Order Fulfillment |
| Page | `SC 02 - Fulfillment Funnel` (page 2 of 6) |
| Plan reference | a. [05_supply_chain_dashboard_plan.md](../05_supply_chain_dashboard_plan.md), section 4.2 (visual specification)<br>b. [07_supply_chain_and_procurement_build_plan.md](../07_supply_chain_and_procurement_build_plan.md), section 4.3.2 (measures) and section 4.4 b (page order) |
| KPIs | `KPI-SCO-01` |
| Business question | Q1: Are we turning customer orders into shipments, and where are we losing them? |
| Decision it informs | Where to act on lost orders: stock availability, fraud screening, customer terms |
| Audience | Supply chain and operations managers |
| Status | Built; 3 tie-out items open (section 4) |

## 1. Screenshot

<!-- Replace with a screenshot taken after the open items in section 4 are fixed, with no slicer selected -->

![SC 02 - Fulfillment Funnel](screenshots/SC_02_Fulfillment_Funnel.png)

## 2. List the visuals and their significance

| # | Visual type | Fields and measures | Question it answers | Why this visual type |
|---|---|---|---|---|
| a | 2 synced slicers (dropdown) | `Dim Date[year]`; `Dim Customer[segment]` | Which year and which customer segment am I looking at? | Synced with the other pages, so a selection carries across the dashboard. Order measures follow the order date |
| b | 4 KPI cards | `Order Fulfillment Rate %`, `Cancellation Rate %`, `Suspected Fraud Rate %`, `Non-Recognised Order Value` | How many orders do we lose, and what are they worth? | Puts the loss rates and the sales lost in large type before any detail |
| c | Funnel | Values, in order: `Total Orders Placed`, `Orders Passed Fraud Screen`, `Orders Released to Ship`, `Fulfilled Orders` | At which step do orders drop out? | A funnel shows a sequence of stages; each drop between bars is a real loss: fraud, then cancellation, then orders still open |
| d | Line chart | X-axis: `Dim Date[year]` → `month_name`; Y-axis: `Cancellation Rate %`, `Suspected Fraud Rate %` | Are losses rising or falling over time? | Shows the trend of two rates on one axis across 10 years |
| e | Clustered bar chart with a field parameter | Y-axis: `Loss Driver` (switches between `Dim Customer[segment]` and `Dim Order Profile[payment_type]`); X-axis: `Cancellation Rate %`, `Suspected Fraud Rate %` | Which customers or payment types lose the most orders? | The viewer switches the grouping without a second chart. Switching shows that payment type only mirrors segment |

## 3. Record the findings

a. 90.4% of orders ship. 8.6% are canceled, 1.0% are stopped as suspected fraud, and 169 orders (0.07%) are still open.

b. Business customers cancel 15.8% of their orders and lose $40.9M of sales; Institutions cancel 8.5% ($29.6M); Consumers cancel 5.6% ($3.2M).

c. Suspected fraud affects only Consumers (1.65% of their orders).

d. Cancellations rose from 4.7% in 2010 to 12.5% in 2014, stayed around 10–11% until 2018, and fell to 2.6% in 2019.

e. Payment type `TRANSFER` cancels 11.7% because Business and Institution customers pay by transfer. The segment, not the payment type, drives cancellation.

## 4. Check the tie-out

No slicer selected, values from SQL on `DF_DW`:

| Visual | Measure | Expected | Result |
|---|---|---|---|
| b | Order Fulfillment Rate % | 90.36% | Pass |
| b | Cancellation Rate % | 8.59% | Pass |
| b | Suspected Fraud Rate % | 0.99% | Pass |
| b | Non-Recognised Order Value | $73,698,474.16 | **Open:** screenshot shows $474.64M, which is recognised revenue. The measure must filter `is_revenue_recognised = FALSE()` |
| c | Funnel stages | 248,812 → 246,352 → 224,986 → 224,817 | Pass |
| d | Cancellation Rate %, by order year | 2010 4.65% · 2013 11.36% · 2014 12.46% · 2018 10.45% · 2019 2.56% | **Open:** screenshot shows months in alphabetical order at month level. Sort `month_name` by `month` and drill up to year |
| e | Bar chart, segment | BUSINESS 15.77% / 0% · INSTITUTION 8.50% / 0% · CONSUMER 5.62% / 1.65% | **Open:** screenshot shows the field names `segment` and `payment_type`. Set the Y-axis field to **Show values of selected field** |
| e | Bar chart, payment type | TRANSFER 11.71% / 0.29% · CASH 5.72% / 1.66% · DEBIT 5.57% / 1.61% · PAYMENT 5.56% / 1.75% | Open, as above |
| a | Year = 2019 | Total Orders 29,378 · Fulfillment 95.89% · Cancellation 2.56% · Sales lost $3,146,748.88 | To check |
| a | Segment = BUSINESS | Total Orders 62,158 · Cancellation 15.77% · Sales lost $40,873,462.57 | To check |

## 5. Record the model decisions made while building this page

a. Replaced the plan's funnel by `order_status` with a funnel of stage measures. `COMPLETE`, `CLOSED` and `CANCELED` are end points, not stages, so the plan's funnel did not show where orders drop out.

b. Added two measures for the stages: `Orders Passed Fraud Screen` and `Orders Released to Ship` (07 plan, section 4.3.2).

c. Created the field parameter `Loss Driver` (`segment`, `payment_type`) for the bar chart.

d. Activated the relationships from `Fact Sales Order Line` to `Dim Customer` and to `Dim Order Profile`, which the bar chart and slicers need.
