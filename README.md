# Amazon E-Commerce Revenue Analytics Project

[![SQL](https://img.shields.io/badge/Source-SQL-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![ODBC](https://img.shields.io/badge/Connection-ODBC-5C2D91)](#data-cleaning)
[![Excel](https://img.shields.io/badge/Analysis-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Dashboard](https://img.shields.io/badge/Deliverable-Interactive%20dashboard-0b7285)](#dashboard)
[![Coverage](https://img.shields.io/badge/Years-2021--2023-6f42c1)](#dataset)

An end-to-end e-commerce revenue analytics workflow that moves data from SQL into Microsoft Excel through ODBC, reviews the imported tables in Power Query, prepares analysis worksheets, builds PivotTables and measures, and presents the results in an interactive dashboard.

The dashboard documentation identifies the project as **Amazon E-Commerce Revenue Analysis** with the subtitle **Sales and Product Performance Insights**.

This repository is based on [“From SQL to Excel: An End-to-End Data Analysis Workflow”](https://medium.com/@infolinkmuoki/from-sql-to-excel-an-end-to-end-data-analysis-workflow-0ebe3726a334), written by [Dennis Muoki](https://medium.com/@infolinkmuoki).

> **Accuracy note:** The source documentation publishes the workflow, screenshots, and dashboard figures visible in the published project image. It does not publish the original Excel workbook or complete source tables. The included Excel file is a documentation companion containing only documented fields, labels, and figures.

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data cleaning](#data-cleaning)
- [Analysis](#analysis)
- [Pivot Tables](#pivot-tables)
- [Dashboard](#dashboard)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools used](#tools-used)
- [Repository contents](#repository-contents)
- [Conclusion](#conclusion)
- [Source documentation](#source-documentation)

## [![Project overview](https://img.shields.io/badge/01-Project%20overview-0b7285)](#project-overview)

The project demonstrates how SQL and Excel can work together in one reporting workflow. Data is sourced from SQL, imported into Excel with ODBC, reviewed in Power Query, organised for analysis, summarised with PivotTables and measures, and presented through an interactive dashboard.

The dashboard focuses on sales and product performance. It includes revenue, units sold, orders sold, average order value, monthly revenue, product revenue, category average price, order status, and year filters.

![Completed Amazon e-commerce dashboard](Images/05-completed-dashboard.png)

*Completed dashboard screenshot from the source article.*

## [![Objectives](https://img.shields.io/badge/02-Objectives-0b7285)](#objectives)

The documented objectives are to:

- Connect SQL data to Excel without manually exporting and copying datasets.
- Review and validate imported data in Power Query.
- Prepare worksheets for meaningful analysis and reporting.
- Use PivotTables and measures to summarise and calculate results.
- Build an interactive dashboard with KPIs, charts, and slicers.
- Turn prepared data into business insights that support better decisions.

## [![Dataset](https://img.shields.io/badge/03-Dataset-0b7285)](#dataset)

The ODBC navigator screenshot shows a database named `ecommerce` with these tables:

- `categories`
- `customers`
- `orders`
- `payments`
- `products`

The dashboard provides year filters for **2021, 2022, and 2023**. The Power Query and analysis screenshots show the `orders` table with these documented fields:

| Field | Role shown in the project |
|---|---|
| `order_id` | Order identifier |
| `customer_id` | Customer identifier |
| `order_date` | Order date |
| `total_amount` | Gross order amount |
| `quantity` | Units in the order |
| `discount_amount` | Discount amount |
| `order_status` | High, Low, or Medium orders |
| `net_revenue` | Revenue after the documented transformation |

![ODBC SQL-to-Excel connection](Images/01-odbc-sql-to-excel.png)

*ODBC navigator screenshot from the source article.*

## [![Data cleaning](https://img.shields.io/badge/04-Data%20cleaning-0b7285)](#data-cleaning)

The documented process begins by connecting the SQL database to Excel through ODBC. This allows data to be imported directly rather than exported and copied manually.

The imported data is then reviewed in Power Query. The article describes this stage as a review for anomalies and inconsistencies that could affect the analysis.

The Power Query screenshot shows the `orders` query with `order_id`, `customer_id`, `order_date`, `total_amount`, `quantity`, `discount_amount`, `order_status`, and `net_revenue`. It also shows valid-value profiling for the displayed columns.

The visible transformation renames `New_revenue` to `net_revenue`.

![Power Query data review](Images/02-power-query-review.png)

*Power Query data-review screenshot from the source article.*

## [![Analysis](https://img.shields.io/badge/05-Analysis-0b7285)](#analysis)

After reviewing the imported data, the workflow moves into worksheet preparation. The documented analysis worksheet shows order-level fields arranged for reporting and calculation:

- Order and customer identifiers
- Order dates
- Total amounts
- Quantities
- Discount amounts
- Order-status labels
- Net revenue

The final dashboard uses these prepared values to examine revenue, units, orders, average order value, monthly performance, product performance, category pricing, order status, and annual filtering.

![Analysis worksheet](Images/03-analysis-worksheets.png)

*Analysis worksheet screenshot from the source article.*

## [![Pivot Tables](https://img.shields.io/badge/06-Pivot%20Tables-0b7285)](#pivot-tables)

PivotTables were used to summarise and explore the data. Measures were created to support calculations and analysis.

The documented PivotTable stage connects the prepared worksheet to the final reporting layer. The article does not publish the individual PivotTable layouts or measure formulas, so this repository records the documented purpose rather than adding unpublished formulas.

The project screenshot for the PivotTable stage is referenced in the original article as **“Pivot Tables, Analysis and Calculations.”**

## [![Dashboard](https://img.shields.io/badge/07-Dashboard-0b7285)](#dashboard)

The completed dashboard contains:

- KPI cards for Total Revenue, Total Units Sold, Total Orders Sold, and Average Order Value
- A monthly revenue line chart
- Top 10 products by revenue
- Revenue by order status
- Top five categories by average price
- Order Status slicers for High orders, Low orders, and Medium orders
- Year slicers for 2021, 2022, and 2023
- Overview and Analysis navigation

![Amazon e-commerce revenue dashboard](Images/05-completed-dashboard.png)

*Amazon e-commerce revenue dashboard from the source article.*

## [![Key insights](https://img.shields.io/badge/08-Key%20insights-0b7285)](#key-insights)

The following figures are visible in the published dashboard screenshot.

### KPI summary

| KPI | Published value |
|---|---:|
| Total Revenue | $736,400 |
| Total Units Sold | 29,783 |
| Total Orders Sold | 600 |
| Average Order Value | $1,227 |

### Revenue by order status

| Order status | Approximate share shown |
|---|---:|
| High orders | 60% |
| Low orders | 12% |
| Medium orders | 27% |

### Top 10 products by revenue

| Rank | Product | Revenue shown |
|---:|---|---:|
| 1 | Appliance | $4,507,567 |
| 2 | Cosmetic | $3,421,921 |
| 3 | Gear | $3,408,054 |
| 4 | Software | $3,219,032 |
| 5 | Jewelry | $3,164,678 |
| 6 | Widget | $3,121,277 |
| 7 | Product | $3,075,604 |
| 8 | Stationery | $3,070,572 |
| 9 | Accessory | $2,469,727 |
| 10 | Hardware | $2,443,481 |

### Top five categories by average price

| Category shown | Average price shown |
|---|---:|
| Software | 1,938 |
| Accessories Furniture | 1,327 |
| Electronics Software | 1,169 |
| Home Beauty | 440 |
| Grocery Health | 168 |

### Monthly and yearly exploration

The dashboard includes a revenue-by-month line chart and year slicers for 2021, 2022, and 2023. The published article describes these as tools for visual, interactive, business-friendly reporting. It does not publish a month-by-month revenue table or a narrative annual comparison, so no additional monthly or yearly results are added here.

## [![Recommendations](https://img.shields.io/badge/09-Recommendations-0b7285)](#recommendations)

The source article presents the dashboard as a way to support business insights and better decisions. Based on the documented dashboard views, the portfolio workflow supports these analysis actions without adding unsupported conclusions:

1. **Monitor total revenue, units, orders, and average order value together** to keep the headline performance measures in one view.
2. **Review monthly revenue movement** in the line chart to identify periods that merit further investigation.
3. **Prioritise product-level review** using the Top 10 Products by Revenue view.
4. **Compare order-status groups** using the High, Low, and Medium order filters.
5. **Use year filtering** to examine 2021, 2022, and 2023 separately rather than relying only on an all-period view.
6. **Review category pricing** using the Top Five Category by Average Price chart.

These are dashboard-use recommendations. The article does not publish causal explanations, profitability conclusions, or operational actions beyond using the analysis to support better decisions.

## [![Tools used](https://img.shields.io/badge/10-Tools%20used-0b7285)](#tools-used)

- SQL database
- ODBC
- Microsoft Excel
- Power Query
- PivotTables
- Measures
- KPIs
- Charts
- Slicers
- Interactive dashboard design
- GitHub portfolio documentation

## [![Repository contents](https://img.shields.io/badge/11-Repository%20contents-0b7285)](#repository-contents)

```text
.
├── Images/
│   ├── 01-odbc-sql-to-excel.png
│   ├── 02-power-query-review.png
│   ├── 03-analysis-worksheets.png
│   └── 05-completed-dashboard.png
├── Amazon_Ecommerce_Revenue_Analytics_Project.xlsx
├── ATTRIBUTION.md
└── README.md
```

The Excel companion contains documentation sheets for the published KPIs, order-status shares, top products, category average prices, dataset fields, workflow stages, and source attribution. It does not recreate unpublished order-level records or measure formulas.

## [![Conclusion](https://img.shields.io/badge/12-Conclusion-0b7285)](#conclusion)

This project documents a complete SQL-to-Excel reporting workflow. ODBC provides the connection, Power Query supports data review, worksheets prepare the analysis, PivotTables and measures summarise the data, and the dashboard brings KPIs, charts, and slicers together for business-friendly reporting.

The central lesson is that the tools may differ, but the analytical objective remains the same: prepare data carefully, turn it into useful analysis, and present the results in a form that supports better decisions.

## [![Source documentation](https://img.shields.io/badge/Source-documentation-6f42c1)](#source-documentation)

- [Original Medium article](https://medium.com/@infolinkmuoki/from-sql-to-excel-an-end-to-end-data-analysis-workflow-0ebe3726a334)
- [Dennis Muoki on Medium](https://medium.com/@infolinkmuoki)

The screenshots in `Images/` were downloaded from the image URLs embedded in the original article. See [`ATTRIBUTION.md`](ATTRIBUTION.md) for the exact source mapping.
