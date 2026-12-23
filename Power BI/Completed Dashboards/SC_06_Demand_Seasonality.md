# SC 06 - Demand & Seasonality

| Field | Value |
|---|---|
| Dashboard | Supply Chain & Order Fulfillment |
| Page | `SC 06 - Demand & Seasonality` (page 6 of 6) |
| Plan reference | a. [05_supply_chain_dashboard_plan.md](../05_supply_chain_dashboard_plan.md), section 4.6 (visual specification)<br>b. [07_supply_chain_and_procurement_build_plan.md](../07_supply_chain_and_procurement_build_plan.md), section 4.3.5 (measures) and section 4.4 f (page order) |
| KPIs | Demand view supporting `KPI-SCO-01` (units ordered by month, segment and product) |
| Business question | Q6: When and what do customers buy, so stock and staffing are ready? |
| Decision it informs | When to build seasonal stock and staff the warehouses, and which products to prioritise |
| Audience | Supply chain, inventory and operations managers |
| Status | Built; 3 items open (section 4) |

## 1. Screenshot

<!-- Replace with a screenshot taken after the open items in section 4 are fixed, with no slicer selected -->

![SC 06 - Demand & Seasonality](screenshots/SC_06_Demand_Seasonality.png)

## 2. List the visuals and their significance

| # | Visual type | Fields and measures | Question it answers | Why this visual type |
|---|---|---|---|---|
| a | Synced Year slicer and page filter | `Dim Date[year]`, page filter 2010–2019 | Which year am I looking at? | The page filter removes the blank date member and the padding years 2009 and 2020 |
| b | Matrix heatmap | Rows: `Dim Date[year]`; columns: `Dim Date[month_name]`; values: `Demand Seasonality Index` | Which months run above or below a normal month? | The colour scale shows the seasonal pattern for every year at once. The index compares each month with its own year, so demand growth does not hide the pattern |
| c | Stacked area chart | X-axis: `Dim Date[year]` → `month_name`; Y-axis: `Units Ordered`; legend: `Dim Customer[segment]` | Which customers drive demand, and how has the mix changed? | Shows each segment's volume and the total in one chart over 10 years |
| d | Treemap | Category: `Dim Item[product_department_name]`; details: `category_name`; values: `Units Ordered` | Which product families make up demand? | Shows the share of each department and its categories by area; a click filters the heatmap to that department |
| e | Table, Top 10 | `item_code`, `item_name`, `category_name`, `Units Ordered`, `Units Ordered YoY %`; Top N filter on `item_name` by `Units Ordered` | Which products sell most, and are they growing? | Lists the ten SKUs that matter most, with growth against the previous year when one year is selected |

## 3. Record the findings

a. January is the peak, 12.9% above an average month (New Year fitness), and June is the low point, 16.3% below: a 35% swing to plan stock and staff around. August is a second peak (109.2), for back-to-school and the football season.

b. Measured by ship date instead of order date, the January peak shrinks (108.8) and August looks busiest (112.7). The January peak is where most demand is lost to cancellation, which links this page to `SC 02`.

c. Demand grew 41%, from 588,296 units in 2010 to 827,322 in 2019, and grew in every year (between +2.0% in 2013 and +5.0% in 2016; +2.6% in 2019).

d. Institutions order 58% of all units (4.09M), Business 36% (2.51M) and Consumers 6% (0.44M), although Consumers place the most orders.

e. American Team Sports is the largest department (2.48M units); football products fill 4 of the top 10 SKUs. In 2019, Lineman Gloves grew 10.8% and Youth Composite Football fell 3.5%.

## 4. Check the tie-out

No slicer selected, values from SQL on `DF_DW` (units by order date):

| Visual | Measure | Expected | Result |
|---|---|---|---|
| b | Seasonality index, Total row | Jan 112.9 · Feb 107.2 · Mar 105.4 · Apr 96.5 · May 88.4 · Jun 83.7 · Jul 97.4 · Aug 109.2 · Sep 99.5 · Oct 96.2 · Nov 97.2 · Dec 106.4 | Pass on the build with 2010 included. **Open:** the screenshot starts at 2011, so its Total row differs (Jan 112.2). Set the page filter to *greater than or equal to* 2010 |
| b | Seasonality index, Total column | 100.0 on every row | Pass |
| b | Month order | January → December | **Open:** months are in alphabetical order. Sort `Dim Date[month_name]` by `month` |
| c | Units Ordered by year | 2010 588,296 · 2014 680,976 · 2018 806,111 · 2019 827,322 | Pass (shape); check values by hovering |
| c | Units Ordered by segment | INSTITUTION 4,092,231 · BUSINESS 2,508,451 · CONSUMER 438,417 | To check |
| d | Units Ordered by department | American Team Sports 2,477,899 · Athletic Footwear and Apparel 1,974,152 · Strength Equipment 1,593,362 · Cardio and Fitness Accessories 993,686 | Pass (proportions); check values by hovering |
| e | Top 10 SKUs, total | 1,308,855 | Pass |
| e | Top SKU | FG-0040 Youth Composite Football, 148,977 | **Open:** the table is sorted by item code. Sort by `Units Ordered`, descending |
| e | YoY %, Year = 2019 | Lineman Gloves +10.8% · Team Practice Jersey +4.4% · Youth Composite Football −3.5% · Basketball Shooting Sleeve −5.2% | Pass (values appear for single years, as designed) |
| — | Units Ordered YoY %, total by year | 2011 +4.8% · 2012 +3.9% · 2013 +2.0% · 2014 +4.2% · 2015 +4.2% · 2016 +5.0% · 2017 +3.4% · 2018 +4.6% · 2019 +2.6% | To check |

## 5. Record the model decisions made while building this page

a. Corrected `Units Ordered` to count by order date (`USERELATIONSHIP` on `order_date_key`). Counted by ship date, it dropped every canceled order and moved the peak from January to August.

b. Rewrote `Demand Seasonality Index`. The supply chain plan's formula divides a cell's total units by the average month, which is right for a single month but makes the Total row about 10 times too large and the Total column 1200. The new formula compares average with average at every level (07 plan, section 4.3.5).

c. Showed the index, not raw units, in the heatmap, because demand growth over the decade would make the later years darker and hide the seasonal pattern.

d. Added `Units Ordered PY` and `Units Ordered YoY %`, because the calculation group `CG Time Intelligence` does not exist yet. YoY shows only when one year is selected; 2010 is blank because there is no 2009 data.

e. Left out `Avg Order Value (AOV)` and the drill-through to the Inventory page `DT_Item_Movement_History`, which does not exist yet.
