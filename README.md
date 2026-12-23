# Goldcomb Goods: E-commerce Data Analysis
### Investigating Refund Anomalies, Revenue Discrepancies, and Business Performance

## Project Overview

This project explores and analyzes the **Goldcomb Goods: Messy E-commerce Data for SQL** dataset from Kaggle to answer business questions related to customer activity, product refunds, and revenue performance.

Using Python, SQL, Pandas, and DuckDB, the analysis investigates data quality issues, validates business metrics, and translates raw transactional data into actionable business insights.

The main objective is to demonstrate how data analytics can help business stakeholders make better decisions by identifying inconsistencies, clarifying metric definitions, and uncovering the underlying causes of performance trends.

## Business Questions

The analysis addresses four key business questions:

1. **Customer Analysis:** How many customers does the company have, and how should an active customer be defined?
2. **Refund Investigation:** Is September 2026's refund spike real, and which product is responsible for the highest refund amount?
3. **Revenue Reconciliation:** Why do Sales and Finance report different revenue figures for September 2026?
4. **Revenue Performance:** What was the company's monthly Net Revenue from June through September 2026?

<img width="824" height="401" alt="image" src="https://github.com/user-attachments/assets/1936c173-5a56-4dfc-9f21-03739ae953f5" />

<img width="593" height="456" alt="image" src="https://github.com/user-attachments/assets/79fe6d79-ca59-4851-8f7c-302b10f54a60" />


## Dataset

**Source:** [Goldcomb Goods: Messy E-commerce Data for SQL](https://www.kaggle.com/datasets/ianklosowicz/goldcomb-goods-messy-e-commerce-data-for-sql)

The dataset contains six CSV files:

| File | Description |
|---|---|
| `customers.csv` | Customer information and account attributes |
| `orders.csv` | Order transactions, timestamps, and order statuses |
| `order_items.csv` | Products, quantities, and unit prices associated with orders |
| `products.csv` | Product information and identifiers |
| `refunds.csv` | Refund transactions, amounts, dates, and reasons |
| `metrics_glossary.csv` | Business definitions of key performance metrics |

The metrics glossary is particularly important because it establishes the definitions and reporting conventions used by different business stakeholders.

## Tools & Technologies

- **Python:** Main programming language for data analysis.
- **Pandas:** Data loading, manipulation, and aggregation.
- **DuckDB:** SQL querying and relational data analysis.
- **SQL:** Data extraction, joins, aggregations, CTEs, and business metric calculations.
- **Matplotlib:** Data visualization.
- **NumPy:** Numerical computing.

## Analytical Approach & Key Findings

### 1. Customer Analysis

**Business question:** How many customers does the company have?

The initial customer count was calculated directly from the customers table. However, the analysis highlighted the importance of defining an active customer before reporting this metric.

An active customer was defined using three criteria:
- The account is not a test account.
- The customer placed an order within the previous year.
- The order was not cancelled.

**Results:**

| Metric | Number of Customers |
|---|---:|
| Total registered customers | 49,478 |
| Active customers | 20,100 |

This demonstrates how business definitions can significantly influence reported KPIs.

### 2. Investigation of September's Refund Spike

**Business question:** Is September's refund spike real, and which product is responsible?

The initial analysis identified an unusually high refund amount in September 2026. Further investigation revealed duplicate refund records associated with a data warehouse migration from a legacy system to a new system.

Duplicate records were identified using order IDs and refund amounts rather than refund IDs, because duplicated transactions had different identifiers and timestamps.

**Refund comparison:**

| Period | Refund Amount |
|---|---:|
| August 2026 | $4,404 |
| September 2026 (as logged) | $11,254 |
| September 2026 (duplicates removed) | $8,068 |

After removing duplicate records, September's refund increase was approximately **83% compared with August**, rather than the initially perceived 156%.

**Product-level investigation:**

The analysis identified the **Drip-Free Glass Honey Dispenser (Product ID: 132)** as the main product behind the September refund issue.

Further investigation of refund reasons identified leaking lids as a recurring customer complaint.

**Business recommendation:** Operations should investigate the affected lid inventory and supplier records before shipping additional units. The available dataset identifies the product issue but does not establish which specific production batch is faulty.

### 3. Sales and Finance Revenue Reconciliation

**Business question:** Why do Sales and Finance report different September 2026 revenue figures?

The investigation showed that both departments were correct because they used different business definitions and reporting conventions.

**Sales – Gross Sales:**
- Includes all order statuses.
- Calculated as quantity multiplied by unit price.
- Uses Eastern Time (UTC-4) for monthly reporting.

**Finance – Net Revenue:**
- Excludes cancelled orders.
- Subtracts refunds issued during the reporting period, counting each refund once.
- Uses UTC for monthly reporting.

**September 2026 results:**

| Department | Metric | Amount |
|---|---|---:|
| Sales | Gross Sales | $299,482 |
| Finance | Net Revenue | $258,721 |
| Difference | | $40,761 |

The discrepancy was explained by three factors:
1. Different time zone cutoffs.
2. Exclusion of cancelled orders in Finance's calculation.
3. Refund deductions in Finance's calculation.

**Key takeaway:** Before comparing business KPIs, it is essential to understand how each metric is defined and calculated.

### 4. Monthly Net Revenue Analysis

**Business question:** What was the company's Net Revenue from June through September 2026?

Using Finance's reporting methodology, monthly Net Revenue was calculated by subtracting refunds from Gross Sales, excluding cancelled orders and counting each refund once.

**Monthly revenue results:**

| Month (2026) | Gross Sales | Refunds | Net Revenue |
|---|---:|---:|---:|
| June | $235,220 | $3,245 | $231,975 |
| July | $238,112 | $4,303 | $233,809 |
| August | $248,893 | $4,404 | $244,489 |
| September | $266,789 | $8,068 | $258,721 |

The results show continued growth in Net Revenue throughout the four-month period, despite the increase in refunds in September.

## Key Business Insights

This analysis highlights several important findings:

- **Customer definition matters:** Only 20,100 of the 49,478 registered customers met the agreed active-customer criteria.
- **Data quality impacts decision-making:** Duplicate refund records caused by a system migration significantly overstated September's refund spike.
- **Product quality requires attention:** The Drip-Free Glass Honey Dispenser was identified as the main product associated with September's refund issue, with leaking lids among the reported reasons.
- **Metric definitions matter:** Differences in time zones, cancelled orders, and refund treatment explain the discrepancy between Sales and Finance.
- **Business performance remained positive:** Net Revenue increased from $231,975 in June to $258,721 in September 2026.

## Repository Structure

```text
goldcomb-goods-analysis/
│
├── README.md
├── Goldcomb_Goods_Analysis.ipynb
│
└── data/
    ├── customers.csv
    ├── orders.csv
    ├── order_items.csv
    ├── products.csv
    ├── refunds.csv
    └── metrics_glossary.csv
```

*Note: The dataset files are obtained from Kaggle and are not necessarily included in this repository.*

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from Kaggle.
3. Install the required Python libraries:

```bash
pip install pandas numpy duckdb matplotlib seaborn
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook Goldcomb_Goods_Analysis.ipynb
```

5. Update the dataset path in the notebook to point to your local CSV files.
6. Run the notebook cells sequentially to reproduce the analysis.

## Conclusion

This project demonstrates the importance of combining technical data analysis with business understanding.

Beyond calculating KPIs and generating visualizations, the investigation shows how data quality issues, inconsistent metric definitions, and operational problems can affect business reporting and decision-making.

By validating the underlying data and translating the findings into actionable recommendations, the analysis provides a clearer picture of Goldcomb Goods' customer activity, refund trends, and revenue performance.

---

**Author:** Adrien SY  
**Tools:** Python | SQL | Pandas | DuckDB | Jupyter Notebook  
**Project Type:** Exploratory Data Analysis | Business Analytics | Data Quality Investigation
<br>**IA support** ChatGPT for .Readme file
