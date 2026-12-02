# PhonePe Pulse - Data Visualization and Exploration (Power BI)

An interactive geo-visualization dashboard built on the PhonePe Pulse open data (India, Q1 2018 to Q4 2022). It lets you explore digital payment transactions and registered users by state, district, region, transaction type and device brand.

## Key numbers (2022)

|KPI|Value|
|-|-|
|Total transactions|39.30 bn|
|Total transaction value|Rs 64.27 trillion|
|Registered users (latest quarter)|433.9 M|
|Amount growth, YoY|85.75%|
|Amount CAGR, 2018-2022|150.85%|
|Districts covered|732|

## Dashboard pages

|Page|What it shows|
|-|-|
|1. Overview|KPI cards, India geo map (state performance), quarterly trend, transaction type mix, Top N states and districts|
|2. Top Performers|Top N states / districts by transactions and by registered users, state leaderboard, region share|
|3. Growth|YoY growth, CAGR by region, Top N states x year matrix, transaction type mix over time|
|4. Users \& Devices|Users geo map, brand share, brand mix by state, users trend, users vs transactions per user|
|5. Insights|Written findings, recommendations and data notes|
|6. State Detail|Drill-through page: right-click a state on the map to see its districts, trend and mix|

!\[Growth](screenshots/03\_growth.png)

## Project requirements covered

* **Live geo visualization:** filled map of India with a gradient by selected metric
* **10 dropdown filters:** Year, Quarter, Region, State, District, Transaction Type, Metric, Top N, Growth View, Map Layer
* **Layers:** demographics (registered users) and transaction value, switched with Map Layer and Metric
* **Growth rate:** YoY % and CAGR (Amount, Transaction count, Users)
* **KPIs:** total transactions, amount, registered users, average transaction value, YoY, CAGR
* **Top plots:** Top N states, Top N districts, top brand and brand share
* **Drill down:** drill-through from state to State Detail page
* **Insights:** written on page 5 (below)

## Data

PhonePe Pulse open data, 6 tables: aggregated transaction, aggregated user, map transaction, map user, top transaction, top user.

* Period: 2018 Q1 to 2022 Q4, 36 states / UTs, 732 state-district pairs
* Brand (device) data is available only till 2022 Q1
* Registered users are cumulative, so the latest quarter is used (not a sum)
* "Amount" is the transaction value, not PhonePe revenue
* The dataset has no insurance, app-open or pincode data

## Data cleaning and model

Cleaning was done in Power Query (UI steps): fixing data types, standardising state names, adding a quarter-start `Date` column to every table, and removing blanks.

* **Fact tables (6):** Agg\_Transaction, Agg\_User, Map\_Transaction, Map\_User, Top\_Transaction, Top\_User
* **Dimensions:** DimDate (quarter-start dates), DimState (State, Country, Region)
* **Parameter tables (disconnected):** MetricSel, MapLayer, GrowthView, TopNSel, used to drive dynamic measures

## Main DAX ideas

* **Latest-quarter logic** for cumulative metrics (Registered Users, Brand Users)
* **YoY** with `TREATAS` and `EDATE(-12)` to compare with the same quarter last year
* **CAGR** from the first and last year with `REMOVEFILTERS(DimDate)`, with a blank guard
* **Dynamic Top N** with `RANKX` + `ALLSELECTED` and a visual-level filter
* **Selected metric** with `SWITCH` + `SELECTEDVALUE`

```DAX
Amount CAGR =
VAR FirstY = CALCULATE(MIN(DimDate\\\[Year]), ALL(DimDate))
VAR LastY  = CALCULATE(MAX(DimDate\\\[Year]), ALL(DimDate))
VAR StartVal = CALCULATE(\\\[Total Amount], REMOVEFILTERS(DimDate), DimDate\\\[Year] = FirstY)
VAR EndVal   = CALCULATE(\\\[Total Amount], REMOVEFILTERS(DimDate), DimDate\\\[Year] = LastY)
RETURN
IF(LastY > FirstY \\\&\\\& NOT ISBLANK(StartVal) \\\&\\\& NOT ISBLANK(EndVal) \\\&\\\& StartVal > 0,
   DIVIDE(EndVal, StartVal) ^ (1 / (LastY - FirstY)) - 1)
```

## Insights

1. **Explosive growth.** Transaction value rose from Rs 1.62 trillion (2018) to Rs 64.27 trillion (2022), about 40x, a 150.85% CAGR. Transaction count grew from 1.08 bn to 39.30 bn.
2. **Growth is maturing.** YoY growth in value slowed from 287% (2019) to 133% (2020), 136% (2021) and 86% (2022), which is expected as the base gets larger.
3. **Two payment worlds.** Peer-to-peer is about 78% of value but only 38% of transactions. Merchant payments are 53% of transactions but only 19% of value, so they are small-ticket, high-frequency.
4. **South leads.** The South region contributed Rs 25.01T (about 39% of 2022 value). Telangana (Rs 9.3T), Maharashtra (Rs 7.8T) and Karnataka (Rs 7.0T) alone make up 38%.
5. **Users and engagement.** Registered users grew 9x, from 46.9M (2018 Q1) to 433.9M (2022 Q4). Average ticket size fell from Rs 1,836 (2020) to Rs 1,635 (2022), so usage is shifting to smaller payments.
6. **Concentration in devices and districts.** Xiaomi leads with 23.7% of users (2022 Q1). The top 10 districts handle 34% of transactions, led by Bengaluru Urban, Hyderabad and Pune.

**Recommendations:** grow ticket size in merchant payments through offers; target fast-growing, low-base states such as Meghalaya and Assam; cross-sell financial services, which are still a very small part of volume.

## How to use

1. Download `PhonePe\\\_Dashboard.pbix` and open it in Power BI Desktop (free).
2. Use the navigation buttons at the top to move between pages.
3. Change the dropdowns (Year, Region, State, Metric, Map Layer, and more); all pages stay in sync.
4. To drill down, right-click a state on the Overview map and choose Drill through, then State Detail.

## Tools

Power BI Desktop, Power Query, DAX. Custom neon background images and theme for the dashboard design.

## Author

Samieullah Khan - [GitHub](https://github.com/Samieullah09)

