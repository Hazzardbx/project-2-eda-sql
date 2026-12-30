# Olist Brazilian E-Commerce — EDA + SQL Analysis
Exploratory data analysis and SQL querying of the Olist Brazilian E-Commerce dataset from Kaggle.
Project 2 — Ironhack Data Science & ML Bootcamp (2026)

## Overview
The Olist dataset contains 100,000+ real orders placed between 2016 and 2018 across multiple Brazilian marketplaces. It spans 8 relational tables covering orders, customers, products, sellers, payments, reviews, and geolocation.
This project combines Python for data cleaning and visualization with SQLite for business querying.

## Business Questions

| # | Question | Type |
|---|---|---|
| Q1 | What is the distribution of order prices? | Univariate |
| Q2 | What are the most popular product categories? | Univariate |
| Q3 | What is the order volume by day of week? | Univariate |
| Q4 | What is the most common payment method? | Univariate |
| Q5 | Is there a correlation between product weight and shipping cost? | Bivariate |
| Q6 | Do customers who spend more give higher or lower review scores? | Bivariate |
| Q7 | What is the total revenue generated per Brazilian state? | Bivariate |
| Q8 | What is the average delivery time per state? | Bivariate |
| Q9 | Which cities have the highest average spending per customer? | Bivariate |
| Q10 | What is the average difference between estimated and actual delivery date? | Bivariate |

## Key Findings

- Customers who gave 1-star reviews spent more on average than those who gave 5 stars — higher spend correlates with higher expectations, not higher satisfaction.
- Deliveries arrived earlier than estimated in every single state — Olist was consistently under-promising and over-delivering on logistics.
- São Paulo dominates revenue, accounting for roughly 3x the second-highest state (RJ).
- Credit card is the dominant payment method by a large margin (~75% of orders).
- Most orders happen on weekdays, with Saturday being the lowest volume day.


## Power BI Dashboard

Currency: all monetary values are in Brazilian Real (R$).

`olist_dashboard.pbix` — 3 pages, covering all 10 business questions:

- **Overview** — Total Revenue (card), Distribution of Order Prices (Q1), Most Popular Product Categories by Volume (Q2), Revenue Trend Over Time, Total Revenue by Customer State (Q7), Avg Delivery Days by Customer State (Q8)
- **Orders & Payments** — Order Volume by Day of the Week (Q3), Most Common Payment Methods (Q4), Payment Value vs Average Review Score (Q6), Product Weight vs Shipping Cost (Q5), Average Spend per Customer by City, min. 20 customers (Q9), Customer Count by City
- **Delivery Performance** — Delivery Performance vs Estimate by State (Q10)

| # | Question | Answered in |
|---|---|---|
| Q1 | Distribution of order prices | SQL + Power BI (Overview) |
| Q2 | Most popular product categories | SQL + Power BI (Overview) |
| Q3 | Order volume by day of week | SQL + Power BI (Orders & Payments) |
| Q4 | Most common payment method | Power BI (Orders & Payments) |
| Q5 | Product weight vs shipping cost | Power BI (Orders & Payments) |
| Q6 | Spend vs review score | Power BI (Orders & Payments) |
| Q7 | Total revenue per state | SQL + Power BI (Overview) |
| Q8 | Average delivery time per state | SQL + Power BI (Overview) |
| Q9 | Cities with highest average spend | Power BI (Orders & Payments) |
| Q10 | Estimated vs actual delivery date | Power BI (Delivery Performance) |

**Screenshots** (per-visual crops for all 10 questions also available in `screenshots/PowerBI/`):

### Overview
![Overview page](screenshots/PowerBI/page1_overview_powerbi.png)

### Orders & Payments
![Orders & Payments page](screenshots/PowerBI/page2_orders_payments_powerbi.png)

### Delivery Performance
![Delivery Performance page](screenshots/PowerBI/page3_delivery_performance_powerbi.png)

CSV exports used to build the model (`export_tables_to_csv_powerbi.ipynb`) are gitignored under `csv_powerbi/` since they're regenerable from `olist.db`.

## Data Structure

<img width="1200" alt="Data Structure" src="https://github.com/user-attachments/assets/78604699-5be6-417c-a61c-b0e4d74191b8" />


## Tools & Technologies

- **Python** — Pandas, Matplotlib, Seaborn
- **SQL** — SQLite (via Python `sqlite3`)
- **Jupyter Notebook**

---

## Repository Structure

```
├── olist_analysys.ipynb                 # Main notebook (EDA + SQLite load)
├── olist_sql.sql                        # All 10 business queries, commented
├── olist_dashboard.pbix                 # Power BI dashboard (3 pages, Q1-Q10)
├── export_tables_to_csv_powerbi.ipynb   # Exports olist.db tables to CSV for Power BI
├── olist_presentation_v2.pptx           # Project presentation slides
├── screenshots/                         # Chart exports (Python + Power BI)
│   └── PowerBI/                         # Power BI page/visual screenshots
├── csv_powerbi/                         # Power BI CSV source (gitignored, regenerable)
└── .gitignore
```
## How to Run

1. Download the Olist dataset from Kaggle and place the CSV files in the project root.
2. Open `olist_analysys.ipynb` in Jupyter Notebook.
3. Run all cells — the notebook loads the CSVs, performs EDA, and loads the data into a local SQLite database.
4. The SQL queries in `olist_sql.sql` can be run against the generated `.db` file.
