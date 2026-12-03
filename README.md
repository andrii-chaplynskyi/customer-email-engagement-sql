# Customer & Email Engagement Analysis (BigQuery SQL)

**Stack:** Google BigQuery SQL · CTEs · `UNION ALL` · Window Functions (`SUM() OVER`, `DENSE_RANK()`)

## 1. Business Problem & Objective
How do account attributes, sending intervals, verification status, and subscription status relate to email volume, opens, and site visits across top countries?

The query combines account creation metrics and email engagement metrics into a unified analytical table, computes country-level totals and rankings using window functions, and filters to countries in the top 10 by total accounts or total sent messages.

**Business questions:**
- Which countries lead in total accounts and total sent emails?
- How do `sent_msg`, `open_msg`, and `visit_msg` behave across `send_interval`, `is_verified`, and `is_unsubscribed` segments?
- How do daily account and email metrics align within top-ranked countries?

## 2. Dataset & Scope
- **Source:** BigQuery training dataset `DA` (`account_session`, `session`, `session_params`, `account`, `email_sent`, `email_open`, `email_visit`).
- **Grain:** `1` row per combination of `date`, `country`, `send_interval`, `is_verified`, and `is_unsubscribed` (with country totals and dense ranks repeated on each row).
- **Filter:** `rank_total_country_account_cnt <= 10 OR rank_total_country_sent_cnt <= 10`.
- **Observed sample:** rows shown below come from the `United States` (`total_country_account_cnt = 12,384`, `total_country_sent_cnt = 233,503`, rank `1` on both metrics) across dates starting `2020-11-01`.

## 3. Methodology
1. **Account metrics (`account_metrics`):** aggregates distinct `account_id` (`account_cnt`) from `DA.account_session` joined with `DA.session`, `DA.session_params`, and `DA.account` by `date`, `country`, `send_interval`, `is_verified`, and `is_unsubscribed`.
2. **Email metrics (`email_metrics`):** aggregates distinct `id_message` across `DA.email_sent` (`sent_msg`), `DA.email_open` (`open_msg`), and `DA.email_visit` (`visit_msg`) joined with `DA.account`, `DA.account_session`, `DA.session`, and `DA.session_params`, deriving `date` via `date_add(s.date, INTERVAL es.sent_date DAY)`.
3. **Unification (`unified_metrics`):** stacks account and email metrics with `UNION ALL` (padding missing measures with `0`) and aggregates by `date`, `country`, `send_interval`, `is_verified`, and `is_unsubscribed`.
4. **Country totals & ranking (`metrics_with_totals`, `metrics_with_ranks`):** computes `SUM(account_cnt) OVER (PARTITION BY country)` and `SUM(sent_msg) OVER (PARTITION BY country)`, then assigns `DENSE_RANK()` in descending order for both totals.
5. **Top-10 filtering:** keeps rows where either rank is `<= 10` and orders by both ranks, `date`, and segment attributes.

## 4. Key Findings

Sample rows from the query output (`United States`, rank `1` by both `total_country_account_cnt` and `total_country_sent_cnt`):

| date | country | send_interval | is_verified | is_unsubscribed | account_cnt | sent_msg | open_msg | visit_msg | total_country_account_cnt | total_country_sent_cnt | rank_acc | rank_sent |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2020-11-01 | United States | 1 | 0 | 0 | 29 | 20 | 3 | 0 | 12,384 | 233,503 | 1 | 1 |
| 2020-11-01 | United States | 1 | 1 | 0 | 65 | 36 | 14 | 1 | 12,384 | 233,503 | 1 | 1 |
| 2020-11-05 | United States | 1 | 1 | 0 | 65 | 418 | 167 | 26 | 12,384 | 233,503 | 1 | 1 |
| 2020-11-08 | United States | 1 | 1 | 0 | 45 | 576 | 227 | 24 | 12,384 | 233,503 | 1 | 1 |

- **Top country volume (`United States`):** ranks `#1` across the dataset with `12,384` total accounts (`total_country_account_cnt`) and `233,503` total sent messages (`total_country_sent_cnt`).
- **Verification & cadence pattern in sample rows:** verified active-subscription rows (`is_verified = 1`, `is_unsubscribed = 0`, `send_interval = 1`) account for substantial email volume and engagement (for example, `576` sent, `227` opened, and `24` visits on `2020-11-08`), whereas `is_verified = 0` rows in the sample show `0` visits (`visit_msg`).

## 5. Recommendations & Business Impact
- Segment email follow-ups and deliverability checks by `is_verified`, `is_unsubscribed`, and `send_interval` rather than evaluating aggregate country volume alone.
- Audit the `email_metrics` join path through `account_session` / `session` in production use so multi-session accounts do not inflate message counts or shift event dates.

## 6. Caveats & Limitations
- **Filter logic (`OR` + `DENSE_RANK`):** filtering with `rank_total_country_account_cnt <= 10 OR rank_total_country_sent_cnt <= 10` and `DENSE_RANK()` can return more than 10 countries when ties occur or when top account and top email countries differ.
- **Session join granularity:** joining `email_sent` to `account_session` and `session` before grouping can multiply rows if an account has multiple sessions.
- **Training dataset:** query runs against the educational `DA` dataset in BigQuery.

## 7. Repository Structure
- SQL query file in repository root / `sql/` (BigQuery SQL with `account_metrics`, `email_metrics`, `unified_metrics`, `metrics_with_totals`, and `metrics_with_ranks`).
- `README.md`: project documentation, query logic, sample output, and caveats.

## 8. How to Run
1. Open Google BigQuery and ensure access to the `DA` dataset (`account_session`, `session`, `session_params`, `account`, `email_sent`, `email_open`, `email_visit`).
2. Paste and run the full `WITH ... SELECT` query in the BigQuery SQL editor.
3. Export results to CSV or BigQuery table if downstream BI or Python analysis is needed.

## Author
**Andrii Chaplynskyi**, Data Analyst · [GitHub](https://github.com/andrii-chaplynskyi) · [LinkedIn](https://www.linkedin.com/in/andrii-chaplynskyi)
