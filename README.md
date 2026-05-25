# Customer and Email Engagement Analytics with Advanced SQL

Advanced SQL analysis of customer accounts, user sessions and email engagement on an e-commerce platform. The project builds a multi-table analytical dataset using CTEs, window functions and aggregations, then produces segmented reporting metrics by country and account group.

## Business Context

The analysis addresses a common BI reporting task: combining account, session and email data from separate tables into a single analytical view that a marketing or operations team can use. The focus is on writing clean, documented SQL that a colleague can read and maintain — not just queries that return a result.

## Business Questions

- How many accounts are created over time, by country and by customer segment?
- How do email engagement metrics (sent, opened, visited) vary across account groups?
- Which countries and segments show the strongest engagement?
- How can account, session and email data be reliably joined into one reporting dataset without row inflation?

## Dataset

- Source: BigQuery training dataset (`data-analytics-mate.DA`).
- Tables used: `account`, `account_session`, `session`, `email_sent`, `email_open`, `email_visit`.
- Granularity: account-level and country-level aggregations.
- Key fields: `account_id`, `country`, `created_date`, `email_confirmed`, `unsubscribed`, session counts, email engagement counts.

## Methodology

1. **Schema mapping** — understand join keys and cardinality before writing the first query.
2. **CTE-based build-up** — each CTE isolates one logical step (account base, session counts, email metrics), making the query readable and testable in parts.
3. **Aggregation and segmentation** — group by country, account status and date to produce a reporting table.
4. **Window functions** — use `RANK()`, `ROW_NUMBER()` and running totals to add ranking and comparative metrics without subqueries.
5. **Validation** — row counts are checked at each join step to confirm no unintended fan-out.

## SQL Concepts Demonstrated

- Multi-table `JOIN` (inner, left) across six related tables
- Common Table Expressions (CTEs) for modular query structure
- Aggregated metrics: `COUNT`, `SUM`, `AVG` with `GROUP BY`
- Window functions: `RANK()`, `ROW_NUMBER()`, `SUM() OVER (PARTITION BY ...)`
- Conditional aggregation: `COUNTIF`, `SUM(CASE WHEN ...)`
- BigQuery dialect syntax

## Repository Structure

```
.
├── README.md
└── sql/
    └── customer_email_engagement_sql.md
```

## How to Use

1. Open `sql/customer_email_engagement_sql.md` to read the full query with inline comments.
2. To run the queries, access the `data-analytics-mate.DA` BigQuery dataset and execute in the BigQuery console or via `pandas-gbq`.
3. Each CTE is labelled so individual sections can be tested independently.

## Portfolio Value

SQL is the most consistently tested skill in Data Analyst interviews. This project demonstrates the ability to work with normalised relational data, build readable multi-step queries, and produce a reporting-ready output — the core of what an analyst does before any visualisation layer is applied.
