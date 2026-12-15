# Retail Loyalty Analytics | Power BI

**A Power BI portfolio case based on a real-world retail loyalty analytics project, presented with synthetic data to protect business and customer confidentiality.**

> **Data confidentiality:** This public demonstration uses synthetically generated data. All figures and results are illustrative and do not represent actual company performance. No original customer or business datasets are published in this repository.

## Business Objective

Develop an analytical report for a retail loyalty program to help stakeholders understand customer acquisition, cashback activity, shopping behavior, returns, and repeat purchases across stores and customer segments.

The underlying business problem comes from professional project work. The publicly shared report demonstrates the analytical approach and Power BI implementation using synthetic records rather than operational company data.

## Dashboard Pages

### 1. Traffic & Registrations

- Traffic and registration KPIs
- Traffic-to-registration conversion
- Registration trends and growth
- Breakdowns by acquisition channel, store, gender, and age group

![Traffic & Registrations](screenshots/01_traffic_registrations.png)

### 2. Cashback & Bonus Analytics

- Bonus points accrued, redeemed, and expired
- Bonus redemption and expiration rates
- Bonus activity over time
- Net change in bonus points over the selected period: **accrued − redeemed − expired** (not an end-of-period outstanding balance)

![Cashback & Bonus Analytics](screenshots/02_cashback.png)

### 3. Customer Activity & Retention

- Purchases, sales amount, average order value, and purchases with bonuses
- Returns and return rate by store
- Customer retention by first-purchase cohort and store
- Selectable retention windows: **7, 14, 30, 60, and 90 days**

![Customer Retention & Purchase Activity](screenshots/03_customer_retention.png)

## Retention Methodology

A customer enters a cohort on the date of their **first purchase**. A repeat purchase counts only when it occurs **on a later calendar day**, within the selected retention window. Customers are included in the cohort denominator only when the full observation window is available in the dataset. Store-level cohorts are attributed to the store of the first purchase; repeat purchases may occur at any store in the network.

**Return-rate methodology:** Returns are attributed to the **original purchase date**, rather than the date the return was processed. This supports analysis of the share of purchases subsequently returned; recent purchase cohorts may have had less time to generate returns.

## Technology Stack

- **Power BI Desktop** — interactive dashboards and semantic data modeling
- **DAX** — KPIs, time intelligence, and cohort retention calculations
- **Power Query** — data cleaning and transformations
- **Python** — generation of synthetic demonstration data

## Data Model

The model uses fact-like tables for traffic sessions, purchases, purchase returns, and bonus transactions, together with customer, store, channel, and calendar dimensions. A dedicated first-purchase cohort table supports retention analysis. The model is designed for one-directional dimension-to-fact filtering where applicable.

## Project Files

- [`Retail_project.pbix`](Retail_project.pbix) — Power BI Desktop report
- [`screenshots/`](screenshots/) — previews of the three report pages

The source CSV files and data-generation scripts are intentionally not published.

## How to Explore

1. Download `Retail_project.pbix`.
2. Open the file in **Power BI Desktop**.
3. Explore the three report pages and interact with the filters.

The report uses imported data for its published visuals. Refreshing or editing data-source queries may require local source paths that are not included in this repository.

## Skills Demonstrated

- Translating business questions into measurable KPIs
- Data preparation and dimensional modeling
- DAX measures and business calculations
- Customer segmentation and cohort retention analysis
- Loyalty program, sales, and returns analytics
- Interactive dashboard design and communication of analytical results

## Limitations

- Synthetic data does not reproduce every real-world retail business rule.
- Retention is measured within fixed-day windows after first purchase, not as ongoing subscription retention.
- Recent cohorts are excluded from retention calculations until their full observation window is available.
- The GitHub repository provides the PBIX file and documentation, not a browser-hosted interactive Power BI report.
- Reported values are illustrative and must not be interpreted as actual business results.

---

**Project type:** Professional BI case study, publicly demonstrated with synthetic data  
**Tools:** Power BI · DAX · Power Query · Python
