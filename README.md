# Retail Loyalty Analytics | Power BI

**Power BI portfolio project analyzing retail traffic, customer registrations, cashback activity, purchases, returns, and customer retention.**

> **Data notice:** This is an educational project based on synthetic data. The figures are illustrative and do not represent a real retailer.

## Business objective

Build an analytical report for a retail loyalty program to help stakeholders understand customer acquisition, bonus activity, shopping behavior, and repeat purchases across stores and customer segments.

## Dashboard pages

### 1. Traffic & Registrations
- Traffic and registration KPIs
- Traffic-to-registration conversion
- Registration trends and growth
- Breakdown by acquisition channel, store, gender, and age group

### 2. Cashback
- Bonus points accrued, redeemed, and expired
- Bonus redemption and expiration rates
- Bonus activity over time
- Net change in bonus points for the selected period (accrued minus redeemed minus expired), **not** an end-of-period outstanding balance

### 3. Customer Activity & Retention
- Number of purchases, sales amount, average order value, and purchases with bonuses
- Returns and return rate by store
- Customer retention by first-purchase cohort and store
- Selectable retention windows: **7, 14, 30, 60, and 90 days**

## Retention methodology

A customer enters a cohort on the date of their **first purchase**. A repeat purchase counts only when it occurs **on a later calendar day**, within the selected retention window. Customers are included in the cohort denominator only when the full observation window is available in the dataset. Store-level cohorts are attributed to the store of the first purchase; repeat purchases may occur at any store in the network.

**Return-rate methodology:** Returns are attributed to the **original purchase date**, rather than the date the return was processed. This supports analysis of the share of purchases subsequently returned; recent purchase cohorts may have had less time to generate returns.

## Technology stack

- **Power BI Desktop** — interactive report and data modeling
- **DAX** — KPIs, time intelligence, and retention calculations
- **Power Query** — data preparation and transformations
- **Python** — synthetic data generation and data preparation

## Data model

The model uses fact-like tables for traffic sessions, purchases, purchase returns, and bonus transactions, together with customer, store, channel, and calendar dimensions. A dedicated first-purchase cohort table supports retention analysis. The model is designed for one-directional dimension-to-fact filtering where applicable.

## Project files

- [`Retail_project.pbix`](Retail_project.pbix) — Power BI report file (currently stored in the repository root)
- `screenshots/` — report page previews (to be added)
- `dax/` — documented key measures (to be added)

## How to explore

1. Download `Retail_project.pbix`.
2. Open it in Power BI Desktop.
3. Explore the three report pages and interact with the available filters.

If the report requests data-source credentials or refresh paths, inspect the Power Query source settings. This repository does not provide access to external data services.

## Limitations

- Synthetic data may not reproduce every real-world retail business rule.
- Retention is measured using a fixed-day window after first purchase, not an ongoing subscription retention metric.
- Recent cohorts are excluded from retention calculations until their observation window is complete.
- The GitHub repository hosts the report file and documentation; it does not itself provide an interactive Power BI experience.

## Portfolio focus

**Skills demonstrated:** analytical requirements interpretation, data modeling, DAX measure development, customer segmentation, cohort analysis, KPI design, and BI report presentation.

## Project Background & Data Confidentiality

This Power BI dashboard is based on a **real-world business analytics project** developed as part of my professional work.

The project focuses on analyzing retail customer behavior, loyalty program performance, cashback transactions, sales activity, and customer retention.

### Data Confidentiality

**For confidentiality and data protection purposes, the publicly available version uses synthetically generated data rather than actual business or customer records.**

The synthetic dataset was designed to represent realistic business scenarios and demonstrate the analytical model, DAX calculations, interactive dashboards, and reporting functionality.

The published Power BI report demonstrates the analytical approach and technical implementation of the project without disclosing confidential business information.

### Key Areas of Implementation

- **Data Preparation:** Data cleaning, transformation, and processing using Power Query.
- **Data Modeling:** Building relationships between fact and dimension tables in Power BI.
- **DAX Development:** Creating measures, calculated columns, and business KPIs.
- **Customer Retention Analysis:** Implementing cohort-based retention analysis with 7, 14, 30, 60, and 90-day retention windows.
- **Loyalty Program Analytics:** Analyzing cashback accruals, redemptions, and expirations.
- **Sales Analytics:** Monitoring purchases, revenue, average order value, and product returns.
- **Data Visualization:** Developing interactive dashboards with dynamic filters and KPI cards.

### Important Note

> All figures, business metrics, and analytical results displayed in this public version are illustrative and should not be interpreted as actual company performance.

**Project Type:** Real-world BI project  
**Public Dataset:** Synthetic data  
**Tools:** Power BI, DAX, Power Query, Python

## Dashboard Screenshots

### 1. Traffic & Registrations
![Traffic & Registrations](screenshots/01_traffic_registrations.png)

### 2. Cashback & Bonus Analytics
![Cashback & Bonus Analytics](screenshots/02_cashback.png)

### 3. Customer Retention & Purchase Activity
![Customer Retention & Purchase Activity](screenshots/03_customer_retention.png)

