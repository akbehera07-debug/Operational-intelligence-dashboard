# Operational Intelligence Dashboard (Power BI)

An interactive Power BI dashboard and star-schema Excel dataset designed to monitor commercial performance, delivery reliability, and stockout-driven revenue leakage across four regional distribution hubs.

![Operational Intelligence Dashboard](operational_intelligence_dashboard.png)

## Executive Snapshot (FY 2025 Dataset)

| Metric | Value | Operational Context |
|---|---|---|
| Total Orders | 500 (10,500 units) | Jan 2 – Dec 30, 2025 across 4 regions |
| Net Sales | $97,229 | Derived from $103,943 gross sales after discounts |
| Total Profit | $34,019 | 35.0% overall profit margin |
| Est. Lost Sales (Stockouts) | $20,093 | 61 stockout orders (12.2% rate) — equivalent to 20.7% of net sales |
| Delivery Reliability | 74.6% On-Time | 127 late deliveries (25.4% late rate); avg. 3.59 delivery days |

## Key Findings

- **West (`Lagos Central DC`) drives both top-line growth and stockout exposure:** Generates 33.8% of total net sales ($32,833) while absorbing 54.4% of all estimated stockout losses ($10,931 at a 21.0% stockout rate).
- **North (`Abuja Hub`) and South (`Port Harcourt DC`) lead fulfillment delays:** Late-delivery rates reach 29.0% in North and 28.2% in South (compared with 21.7% in West), highlighting regional dispatch and carrier bottlenecks.
- **High category concentration:** Vapes ($38,237; 39.3% of net sales) and Cigarettes ($22,207; 22.8%) account for 62.2% of revenue. Vapes alone accounts for $10,318 (51.3%) of total estimated lost sales.
- **Channel margin mix:** Distributors ($31,061) and Wholesale ($28,742) deliver the highest sales volume, whereas Retail yields the strongest profit margin (38.1% vs. 33.0% for Distributors).

## Repository Structure

```text
.
├── .gitignore
├── operational_intelligence_dashboard.pbix
├── operational_intelligence_dataset.xlsx
├── operational_intelligence_dashboard.png
└── README.md
```

## Data Model (Star Schema)

`operational_intelligence_dataset.xlsx` is structured as a star schema connected in Power BI via one-to-many relationships:

| Table | Rows | Role & Key Fields |
|---|---|---|
| `Sales_Fact` | 500 | Transaction-level revenue, discounts, COGS, profit, delivery days/status, stock on hand, reorder level, stockout flag, and lost sales estimate |
| `Product_Dim` | 15 | Product lookup (`Product_ID`, category, product name, unit price, unit cost) |
| `Customer_Dim` | 30 | Account lookup (`Customer_ID`, customer name, segment, sales channel) |
| `Warehouse_Dim` | 4 | Distribution hubs (`Warehouse_ID`, warehouse name, region) |
| `Data_Dictionary` | 33 | Field-level schema definitions and data types |

## Dashboard Highlights

- **Executive KPI Cards:** Net Sales, Profit, Gross Margin, Stockout / Lost Sales Exposure, and Month-over-Month Growth.
- **Commercial & Logistics Diagnostics:** Revenue by region, top-performing categories, and regional late-delivery breakdown.
- **Interactive Filtering:** Dynamic slicers across dates, regions, and product categories.

## How to Refresh Locally

1. Clone or download this repository.
2. Open `operational_intelligence_dashboard.pbix` in Power BI Desktop.
3. Go to **Transform Data → Data source settings → Change Source**, select your local path for `operational_intelligence_dataset.xlsx`, and click **Refresh**.

## Tools Used

Power BI Desktop · Power Query · DAX · Microsoft Excel (Star-Schema Data Modeling)

## Author

**Amit Kumar Behera** · akbehera11@gmail.com · NIT Rourkela
