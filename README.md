# Customer Account & Email Engagement Analysis (Advanced BigQuery SQL)

**Stack:** Google BigQuery SQL · CTEs · window functions · `UNION ALL` · multi-table joins

## 1. Business Problem & Objective
Which countries have the most active accounts and the highest email activity, and how do account settings (send interval, verification, unsubscription) relate to email engagement?

The query combines account, session and email data into one reporting dataset for marketing and operations teams, then ranks countries by total accounts and total emails sent.

## 2. Dataset & Scope
- **Source:** BigQuery training dataset `data-analytics-mate.DA`.
- **Tables:** `account`, `account_session`, `session`, `session_params`, `email_sent`, `email_open`, `email_visit`.
- **Dimensions:** `date`, `country`, `send_interval`, `is_verified`, `is_unsubscribed`.
- **Metrics:** `account_cnt`, `sent_msg`, `open_msg`, `visit_msg`, country totals and ranks.
- **Grain:** `1` row = `1` combination of date, country and account attributes.

## 3. Methodology (`sql/customer_email_engagement_sql.md`)
1. `account_metrics`: counts distinct accounts by date, country and account attributes (joins `account_session`, `session`, `session_params`, `account`).
2. `email_metrics`: counts distinct sent, opened and visited messages; the send date is calculated with `DATE_ADD(session date, INTERVAL sent_date DAY)`; opens and visits are attached with `LEFT JOIN`.
3. `unified_metrics`: combines both metric sets with `UNION ALL` (zero-filled columns) and re-aggregates. This avoids row multiplication from joining two fact tables directly.
4. `metrics_with_totals`: country totals with `SUM() OVER (PARTITION BY country)`.
5. `metrics_with_ranks`: country ranks with `DENSE_RANK() OVER (ORDER BY ... DESC)`.
6. **Final `SELECT`:** keeps countries ranked in the top 10 by accounts **or** by emails sent, sorted by rank.

**SQL concepts:** CTEs, `JOIN` / `LEFT JOIN` across seven tables, `COUNT(DISTINCT)`, `UNION ALL`, window aggregates, `DENSE_RANK()`, date arithmetic.

## 4. Key Findings
| Rank | Country | Accounts | Emails Sent | Open Rate | Visit Rate |
| ---: | :--- | ---: | ---: | ---: | ---: |
| `[insert]` | `[insert]` | `[insert]` | `[insert]` | `[insert]` | `[insert]` |

- `[Finding 1: insert exact metric]`
- `[Finding 2: insert exact metric]`
- `[Optional: link or screenshot of a Looker Studio / Tableau dashboard built on this output]`

## 5. Recommendations & Business Impact
- `[Insert recommendation based on top countries]`
- `[Insert recommendation based on verified / unsubscribed accounts]`
- **Reusable reporting layer:** the output gives one clean table for BI dashboards without row inflation.

## 6. Caveats & Limitations
- **Training dataset:** focus on the SQL approach, not on absolute magnitudes.
- **Send date is derived** from the session date plus an offset, not from a stored timestamp.

## 7. Repository Structure
- `sql/customer_email_engagement_sql.md`: full BigQuery query with step-by-step CTEs.

## 8. How to Run
Open the query in the BigQuery console with access to `data-analytics-mate.DA` and run it as a single statement.

## Author
**Andrii Chaplynskyi**, Data Analyst · [GitHub](https://github.com/andrii-chaplynskyi) · [LinkedIn](https://www.linkedin.com/in/andrii-chaplynskyi)
