# CommerceIQ 360 – E-commerce Business Intelligence & Predictive Analytics

**An interactive Tableau portfolio project | Developed by Sakshi Jadhav**

CommerceIQ 360 (original workbook name: RetailIQ 360) is an end-to-end e-commerce business intelligence project based on the Brazilian Olist marketplace dataset. It brings sales, customer purchasing behaviour, product performance, seller operations, delivery, payments and customer satisfaction into one analytical workbook, with historical forecasting and interactive what-if revenue analysis.

## Project overview

The project is designed to help business stakeholders monitor performance, identify revenue opportunities, investigate fulfilment bottlenecks and explore potential improvements to customer experience. The workbook contains **9 dashboards, 72 worksheets and a 9-point Tableau Story**, including supporting worksheets that are not displayed on the simplified dashboard layouts.

## Business objectives

- Monitor sales, order volumes, unique customers and average order value.
- Identify high-performing product categories and geographical markets.
- Understand customer spending patterns and purchasing behaviour by day and hour.
- Compare seller performance, customer ratings and delivery service levels.
- Investigate delivery delays and their association with customer reviews.
- Analyse payment methods, transaction values and instalment preferences.
- Explore historical sales trends and hypothetical revenue growth scenarios.

## Tools and technologies

| Tool / technique | Purpose |
| --- | --- |
| Tableau Public / Tableau Desktop | Data modelling, interactive visualisation, dashboards and Story |
| Tableau Hyper extract | Packaged local analytical data source |
| CSV | Original marketplace data |
| Tableau calculated fields | KPIs, conditional logic, date calculations and business metrics |
| FIXED LOD expressions | Customer-level spending and order counts |
| Table calculations | Running totals, monthly changes, cumulative shares and moving averages |
| Parameters and reference lines | Scenario modelling and performance benchmarks |

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The anonymised real-world dataset covers orders placed between **September 2016 and October 2018** in Brazil. The workbook packages eight related CSV tables and a Hyper extract.

| Table | Records | Description |
| --- | ---: | --- |
| Orders | 99,441 | Order status, purchase dates and delivery milestones |
| Customers | 99,441 | Order-specific customer IDs, unique customer IDs and locations |
| Order Items | 112,650 | Products, sellers, item prices and freight charges |
| Products | 32,951 | Product categories and physical attributes |
| Sellers | 3,095 | Seller identifiers and locations |
| Payments | 103,886 | Payment methods, values and instalments |
| Reviews | 99,224 | Customer ratings and review details |
| Category Translation | 71 | English translations of product categories |

The original Kaggle dataset also provides a geolocation file; it is not included in the packaged workbook's eight-table data model.

## Data model

The workbook uses logical relationships to connect tables at their respective granularities. This is important because a single order can have several items, payments or review records.

```mermaid
erDiagram
    CUSTOMERS ||--|| ORDERS : customer_id
    ORDERS ||--o{ ORDER_ITEMS : order_id
    ORDERS ||--o{ PAYMENTS : order_id
    ORDERS ||--o{ REVIEWS : order_id
    PRODUCTS ||--o{ ORDER_ITEMS : product_id
    SELLERS ||--o{ ORDER_ITEMS : seller_id
    CATEGORY_TRANSLATION o|--o{ PRODUCTS : product_category_name
```

`customer_id` connects orders to customer records, while `customer_unique_id` identifies distinct customers. Relationship cardinalities in the diagram represent the intended analytical model, not enforced database constraints.

## Dashboards

| No. | Dashboard | Key analysis |
| --- | --- | --- |
| 01 | Executive Overview | Sales, orders, customers, AOV, monthly sales, order status, top categories and state-wise sales |
| 02 | Sales & Revenue | Revenue versus orders, cumulative revenue, monthly change and category contribution |
| 03 | Customer Intelligence | Average customer spend, orders per customer, geographic distribution, spending bands, day/hour patterns and monthly volume |
| 04 | Product Analytics | Product counts, leading categories, units sold, category mix and price versus demand |
| 05 | Seller Performance | Seller counts, leading sellers, revenue versus rating, delivery SLA comparison and seller distribution |
| 06 | Delivery & Logistics | Average delivery days, late orders, on-time delivery benchmark, delivery duration distribution and geographical trends |
| 07 | Payment Analytics | Payment value, payment-method distribution, monthly transaction values and instalments |
| 08 | Customer Satisfaction | Average review score, positive review rate, rating distribution, review trends and delivery-related ratings |
| 09 | Predictive & What-If | Sales forecast configuration, moving average, scenario revenue, incremental revenue and actual versus hypothetical sales |

### Advanced Tableau features

The workbook includes KPI text cards, lollipop and bullet-style charts, donut charts, area and line charts, treemaps, scatter plots, heatmaps, geographical views, histograms, dual-axis views, supporting Pareto and Gantt worksheets, calculated fields, LOD expressions, table calculations, category filters, dashboard navigation and filter actions. The dashboard layout prioritises a smaller number of charts per page; additional charts remain available as individual worksheets.

### Tableau Story

The nine story points guide viewers from overall marketplace performance through revenue, customers, products, sellers, logistics, payments, reviews and future scenarios. Customer retention, cohort and RFM analysis are intentionally outside the scope of this project.

## Key performance indicators and findings

The following baseline figures were independently calculated from the CSV files embedded in the submission workbook, without dashboard filters. Currency is Brazilian real (BRL / R$).

| Metric | Baseline value |
| --- | ---: |
| Delivered merchandise sales (excluding freight) | R$ 13,221,498.11 |
| Total orders | 99,441 |
| Distinct customers | 96,096 |
| Delivered orders | 96,478 |
| Average delivered order value | R$ 137.04 |
| Order completion rate | 97.02% |
| On-time delivery rate (orders with valid dates) | 93.23% |
| Average review score | 4.09 / 5 |

**Selected observations**

- Health & Beauty generated approximately R$ 1.23 million in delivered merchandise sales, followed by Watches & Gifts (R$ 1.17 million) and Bed, Bath & Table (R$ 1.02 million).
- On-time delivery of 93.23% falls approximately 1.77 percentage points below the illustrative 95% service-level benchmark. Delivery analysis can help identify regions requiring investigation.
- The average review score of 4.09/5 provides a useful customer satisfaction baseline. Comparing ratings across delivery performance categories can help identify operational improvement opportunities; this does not establish causality.

## Selected calculated fields

**Total Sales** – delivered merchandise value, excluding freight:

```tableau
SUM(IF [order_status] = "delivered" THEN [price] END)
```

**Total Customers** – distinct customers:

```tableau
COUNTD([customer_unique_id])
```

**Average Order Value** – delivered merchandise sales per delivered order:

```tableau
[Total Sales] / [Delivered Orders]
```

**Customer Merchandise Spend** – customer-level delivered merchandise value:

```tableau
{ FIXED [customer_unique_id] : SUM([Delivered Item Value]) }
```

**Sales Running Total** – cumulative sales:

```tableau
RUNNING_SUM([Total Sales])
```

**Sales Scenario** – hypothetical revenue at a selected growth rate:

```tableau
[Total Sales] * (1 + [Scenario growth rate])
```

Formulas are shown using readable field captions; Tableau may store calculated fields under internal identifiers in the workbook.

## Forecasting and what-if analysis

The scenario growth parameter supports values from **−30% to +50%**, in increments of 5 percentage points, with an initial value of 10%. The scenario calculation applies the selected growth rate to historical delivered sales. It is a hypothetical sensitivity analysis, not a trained machine learning prediction. The workbook also contains a historical forecast configuration and a three-period moving average.

The 95% delivery SLA and 4.2/5 review benchmarks are illustrative assumptions, not official Olist targets. The dataset is historical and does not contain actual product costs, profit margins, customer demographics or marketing expenditure; no factual conclusions about those measures are claimed.

## How to open the project

1. Download `RetailIQ_360_Professor_Submission.twbx` from the project repository or shared Google Drive folder.
2. Open the file in a compatible version of Tableau Public Desktop or Tableau Desktop (the workbook was authored for Tableau 2026.3.2).
3. Start with **01 Executive Overview** and use the dashboard navigation or sheet tabs to explore the project.
4. Open **RetailIQ Story** to view the sequential business narrative.
5. Use the scenario growth rate parameter on the Predictive & What-If dashboard to explore hypothetical sales changes.

The `.twbx` is a packaged Tableau workbook with its data extract and required CSV files included. No separate Python setup or original local dataset folder is intended to be required. Do not unzip the workbook before opening it in Tableau. Google Drive stores the workbook; download it to interact with it in Tableau.

## Suggested repository structure

```text
CommerceIQ-360-Tableau-Analytics/
├── README.md
├── RetailIQ_360_Professor_Submission.twbx
└── screenshots/                   # Optional: add screenshots exported from Tableau
```

## Dashboard previews

Add screenshots exported from the completed Tableau workbook here for a visual portfolio preview. Suggested screenshots: Executive Overview, Customer Intelligence, Delivery & Logistics, and Predictive & What-If. No generated mockups are presented as actual dashboard results.

## Project limitations and validation

The baseline KPIs above were checked against the packaged CSV data, and the workbook structure was inspected. The final packaged workbook's visual rendering, filter behaviour and forecast execution should be checked in Tableau before publication or submission. Forecasts are exploratory and limited by the available historical period.

## Author

**Sakshi Jadhav**  
Tableau portfolio project – E-commerce Business Intelligence & Predictive Analytics

## Acknowledgements

- Olist for the original anonymised e-commerce dataset.
- Kaggle for hosting the public dataset.
- Tableau for the business intelligence and visual analytics platform.

