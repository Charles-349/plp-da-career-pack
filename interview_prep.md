# Junior Data Analyst Interview Preparation

## Part 1: Technical Interview Questions

### 1. How many orders do we have in each status?

**SQL Query**

```sql
SELECT
    status,
    COUNT(*) AS order_count
FROM orders
GROUP BY status
ORDER BY status;
```

**Result from the supplied sample**

| Status | Order Count |
|---|---:|
| cancelled | 2 |
| completed | 17 |
| refunded | 2 |
| **Total rows** | **21** |

**Explanation**

The query groups orders by their status and counts the records in each group. There are 17 completed rows, two cancelled rows and two refunded rows.

I would also investigate the duplicate order ID `1006`. It appears twice, so there are only 20 distinct order IDs even though the table contains 21 rows.

---

### 2. Which city brings in the most completed-order revenue?

**SQL Query**

```sql
SELECT
    TRIM(LOWER(c.city)) AS city,
    SUM(o.amount_kes) AS completed_revenue
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
WHERE LOWER(TRIM(o.status)) = 'completed'
GROUP BY TRIM(LOWER(c.city))
ORDER BY completed_revenue DESC;
```

**Result from the raw sample**

| City | Completed Revenue (KES) |
|---|---:|
| Kisumu | 187,100 |
| Nairobi | 22,150 |
| Mombasa | 5,150 |
| Nakuru | 3,300 |

**Explanation**

Kisumu has the highest revenue in the raw result, mainly because customer 104 has a completed order worth KES 185,000.

However, I would flag this amount for investigation because it is unusually high compared with the other orders. I would also investigate the duplicate order row before publishing a final figure. I would not automatically delete the KES 185,000 value without confirming whether it is valid.

**What I would send my manager within ten minutes**

I would send the preliminary result, clearly label it as unverified, identify the KES 185,000 order and duplicate order ID 1006, and explain that I am checking these records before confirming the final revenue figure.

---

### 3. Which customers have never placed an order?

**SQL Query**

```sql
SELECT
    c.customer_id,
    c.city
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

**Result**

| Customer ID | City |
|---|---|
| 109 | Eldoret |
| 110 | Kisumu |

**Explanation**

I use `NOT EXISTS` to identify customers whose IDs do not appear in the orders table. Customers 109 and 110 have never placed an order in the supplied sample.

I would also investigate order customer ID 999 because it appears in the orders table but does not exist in the customers table.

---

### 4. What percentage of customers are repeat buyers?

**Definition and assumption**

For this calculation, I define a repeat buyer as a customer with more than one distinct completed order. The denominator is customers who have placed at least one completed order.

**SQL Query**

```sql
WITH customer_orders AS (
    SELECT
        customer_id,
        COUNT(DISTINCT order_id) AS completed_orders
    FROM orders
    WHERE LOWER(TRIM(status)) = 'completed'
    GROUP BY customer_id
),
buyer_summary AS (
    SELECT
        COUNT(*) AS active_buyers,
        SUM(
            CASE
                WHEN completed_orders > 1 THEN 1
                ELSE 0
            END
        ) AS repeat_buyers
    FROM customer_orders
    WHERE customer_id IN (
        SELECT customer_id FROM customers
    )
)
SELECT
    active_buyers,
    repeat_buyers,
    ROUND(
        100.0 * repeat_buyers / NULLIF(active_buyers, 0),
        2
    ) AS repeat_purchase_rate
FROM buyer_summary;
```

**Result**

- Customers with at least one completed order: 8
- Repeat buyers: 3
- Repeat purchase rate: **37.5%**

**Calculation**

Repeat Purchase Rate = (3 / 8) × 100 = 37.5%

**Explanation**

Three of the eight customers who placed at least one completed order made more than one completed purchase. I used distinct order IDs to avoid counting the duplicated order 1006 twice.

---

### 5. How would you show month-on-month completed revenue and percentage change?

**SQL Query (PostgreSQL)**

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', order_date)::date AS month,
        SUM(amount_kes) AS revenue
    FROM orders
    WHERE LOWER(TRIM(status)) = 'completed'
    GROUP BY DATE_TRUNC('month', order_date)
),
revenue_with_previous AS (
    SELECT
        month,
        revenue,
        LAG(revenue) OVER (ORDER BY month) AS previous_revenue
    FROM monthly_revenue
)
SELECT
    month,
    revenue,
    ROUND(
        100.0 * (revenue - previous_revenue)
        / NULLIF(previous_revenue, 0),
        2
    ) AS percentage_change
FROM revenue_with_previous
ORDER BY month;
```

**Result from the raw sample**

| Month | Completed Revenue (KES) | Change |
|---|---:|---:|
| June 2026 | 9,000 | — |
| July 2026 | 8,300 | -7.78% |
| August 2026 | 192,000 | +2,213.25% |
| September 2026 | 10,300 | -94.64% |

**Explanation**

I first group completed orders by month and calculate total revenue. I then use the `LAG()` window function to retrieve the previous month's revenue and calculate the percentage change.

The unusually high August figure is influenced by the KES 185,000 order. I would investigate that transaction before presenting the trend as a reliable business performance result. The raw July total also includes the duplicate order 1006, so the monthly figures should be treated as preliminary until the duplicate is resolved.

---

## Part 2: Behavioural Interview Questions — STAR Method

### 1. Tell me about a time you used data to answer a business question.

**Situation**

During my PLP Data Analysis capstone, I worked on a fintech and mobile money analysis project using a synthetic PesaPap dataset.

**Task**

My responsibility was to analyse transaction behaviour, customer activity, successful transaction value and retention, and communicate useful findings.

**Action**

I used Python, pandas and NumPy to clean and analyse the data. I also used SQL to query transaction records, calculate business metrics and investigate customer behaviour. I created visualisations and performed an A/B test analysis to compare two groups.

**Result**

I produced a cleaned dataset containing 14,945 valid transactions from an original 15,020 records. The analysis showed a transaction success rate of 91.87%. The simulated A/B test showed conversion rates of 15.23% for Group B and 12.10% for Group A.

This project strengthened my ability to turn raw data into measurable findings. The dataset was synthetic, so the results represent the project exercise rather than actual company performance.

---

### 2. Tell me about a time you identified a pattern and communicated it clearly.

**Situation**

During PLP Assignment 4, I worked with a student performance dataset containing 1,200 student records.

**Task**

I needed to explore student performance, identify patterns and present the findings in a clear board report.

**Action**

I used Python and pandas to explore the dataset, calculate summary statistics and compare performance across school types. I created eight visualisations to examine score distributions, attendance, study hours, counties and performance bands.

**Result**

The analysis found an overall average score of 72.01. Private-school students had an average score of 76.01, compared with 70.46 for public-school students, a difference of 5.55 points. I communicated the findings through visualisations and a one-page board report.

This experience improved my ability to explain analytical findings in a way that non-technical stakeholders can understand.

---

## Part 3: Interview Preparation Reminders

- Explain your assumptions before presenting a result.
- Check for duplicates, missing values, outliers and inconsistent categories.
- Explain SQL queries in plain language, not just syntax.
- Distinguish between correlation and causation.
- Explain statistical findings without overstating their meaning.
- Use measurable results from your actual projects.
- Be honest when you do not know an answer and explain how you would investigate it.
- Remember that the PesaPap project used synthetic data.

## Part 4: Questions I Can Ask the Interviewer

1. What types of datasets and business questions would a junior data analyst work with in this role?
2. Which tools does the team use most frequently for data analysis and reporting?
3. How does the team review and validate analytical findings before sharing them with stakeholders?
4. What would success look like for someone in this role during their first three months?
