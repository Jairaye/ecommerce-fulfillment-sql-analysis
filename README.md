# E-Commerce Fulfillment SQL Analysis
## Operational Performance, Delivery Intelligence & Freight Cost Analysis

SQL exploratory analysis of 113,390 order-item records from the Olist Brazilian E-Commerce dataset, examining fulfillment cycle times, on-time delivery rates, freight cost drivers, seller performance, and regional trends.

---

## Business Questions Answered

1. Which states have the longest and shortest average fulfillment cycle times?
2. What is the overall on-time delivery rate, and where does it break down geographically?
3. How does freight cost vary by region and product category?
4. Which sellers drive the most volume and maintain the best delivery performance?
5. Which product categories generate the most revenue and carry the highest freight burden?
6. Which state-category combinations have the worst late delivery rates?
7. How has monthly order volume and revenue trended over the dataset period?
8. Which orders carry disproportionately high freight costs relative to item price?
9. Who is the top revenue seller in each state?
10. How does payment method affect order value and installment behavior?

---

## Key Findings

| Business Question | Finding |
|---|---|
| Fulfillment cycle time | Northern/remote states average 20+ days vs. 8–10 days for São Paulo |
| On-time delivery | ~92% of orders delivered on or before estimated date |
| Freight cost drivers | Remote states (RR, AP, AM) carry 2–3× the national average freight cost |
| Seller performance | Top sellers concentrated in SP; significant on-time delivery variance by seller |
| Category revenue | bed_bath_table, health_beauty, and sports_leisure are top 3 by revenue |
| Late delivery hotspots | Remote state + heavy/bulky category combinations drive worst late delivery rates |
| Volume trend | Strong growth from 2016 through mid-2018 with clear seasonal patterns |
| High freight burden | Orders with freight ≥ 30% of item price concentrated in low-value/small items |
| Seller ranking | São Paulo state dominates top seller revenue rankings across all states |
| Payment behavior | Credit card dominates (~75%); installment usage correlates with higher order values |

---

## Data Source

**Olist Brazilian E-Commerce Public Dataset** — available on [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| Metric | Value |
|--------|-------|
| Total records | 113,390 order-item rows |
| Unique orders | 95,128 |
| Unique sellers | 2,914 |
| Customer states | 27 |
| Product categories | 73 |
| Date range | Oct 2016 – Aug 2018 |

---

## SQL Techniques Demonstrated

- Aggregations (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`)
- Grouping and filtering (`GROUP BY`, `HAVING`, `WHERE`)
- Conditional aggregation (`CASE WHEN`)
- Common Table Expressions (`WITH` / CTE)
- Window functions (`RANK() OVER`, `SUM() OVER`)
- Date functions (`STRFTIME`)
- Multi-condition filtering and subqueries
- Schema inspection (`PRAGMA table_info`)

---

## Project Structure

```
ecommerce-fulfillment-sql-analysis/
├── database/
│   └── olist_fulfillment.db        # SQLite database built from source CSV
├── notebooks/
│   └── 01_ecommerce_fulfillment_sql_analysis.ipynb
└── README.md
```

Raw source file excluded from repo (`source/` gitignored). Download the dataset from Kaggle to reproduce.

---

## Tools

- Python (pandas, sqlite3)
- SQLite
- Jupyter Notebook

---

## About the Analyst

**Joshua Adams** — Business Intelligence & Analytics  
[GitHub](https://github.com/Jairaye) · [Tableau Public](https://public.tableau.com/app/profile/joshua.adams)
