# Sales Performance Dashboard — Power BI

A Power BI dashboard for tracking sales performance, profitability, and year-over-year growth across customers, products, and geographies. Built on a multi-table wholesale dataset (~5,000 records) modelled in a star schema with DAX time-intelligence measures.

![Dashboard Screenshot](screenshots/dashboard.png)

## Project Context

The dashboard sits on top of a wholesale plant supplier dataset and is designed to answer the questions a sales manager typically asks:

- How is the business performing year-to-date versus the prior year?
- Which countries are driving growth, and which are dragging?
- How is the product mix shifting over time?
- Which accounts are high-revenue but low-margin?

## Dataset

| Table             | Type      | Rows  | Description                                              |
|-------------------|-----------|-------|----------------------------------------------------------|
| `Plant_FACT`      | Fact      | 2,440 | Sales transactions: revenue, quantity, price, COGS, date |
| `Accounts`        | Dimension | 1,744 | Customer accounts with country, address, lat/long        |
| `Plant_Hierarchy` | Dimension | 1,000 | Product hierarchy (family → group → name), type, size    |

A `Date` dimension is added in-model to enable time intelligence.

## Data Model

```mermaid
erDiagram
    Dim_Account ||--o{ Plant_FACT : "Account_id"
    Dim_Product ||--o{ Plant_FACT : "Product_id"
    Dim_Date    ||--o{ Plant_FACT : "Date_Time"
```

Star schema with `Plant_FACT` at the centre and three conformed dimensions.

## Key Measures (DAX)

| Measure         | Description                                                  |
|-----------------|--------------------------------------------------------------|
| `S_YTD`         | Sales year-to-date                                           |
| `S_PYTD`        | Sales prior year-to-date (same period last year)             |
| `YTD vs PYTD`   | Year-over-year sales variance                                |
| `GP%`           | Gross profit percentage: (Sales − COGS) / Sales              |

## Visuals

The single-page dashboard has seven coordinated visuals:

- **KPI cards** — current YTD sales, prior YTD sales, YoY variance, gross profit %
- **Year slicer** + **value slicer** for filtering the whole page
- **Treemap** — sales YTD by country
- **Waterfall** — YoY variance broken down by month and country, surfacing what drove the change
- **Line + stacked column combo** — sales YTD vs prior YTD over time, split by product type
- **Scatter** — account-level performance: sales vs gross profit %, to surface high/low margin accounts and outliers

## Tools

- **Power BI Desktop** — modelling, measures, visuals
- **DAX** — time-intelligence and profitability measures
- **Power Query (M)** — data loading and shaping

## Repo Contents

- `Portfolio_PowerBi.pbix` — the Power BI file (open with Power BI Desktop)
- `data/` — source CSVs (`Accounts`, `Plant_FACT`, `Plant_Hierarchy`)
- `screenshots/` — dashboard preview images

## Viewing

Open the `.pbix` file in [Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494) (free) to interact with it.

---

*Portfolio project demonstrating data modelling, DAX, and dashboard design in Power BI.*
