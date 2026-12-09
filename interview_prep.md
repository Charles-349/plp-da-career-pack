# Junior Data Analyst Interview Preparation

## Part 1: Technical Questions

### S1. How would you calculate the total number of orders and total revenue?

I would use SQL aggregate functions such as `COUNT()` and `SUM()` to calculate the total number of orders and revenue.

```sql
SELECT
    COUNT(*) AS total_orders,
    SUM(amount_kes) AS total_revenue
FROM orders;
```

I would also check for duplicate order IDs and missing amounts before interpreting the results to ensure the figures are reliable.

### S2. How would you calculate completed order revenue by city?

I would join the customers and orders tables using `customer_id`, filter for completed orders, and group the results by city.

```sql
SELECT
    TRIM(UPPER(c.city)) AS city,
    SUM(o.amount_kes) AS completed_revenue
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
WHERE LOWER(TRIM(o.status)) = 'completed'
GROUP BY TRIM(UPPER(c.city))
ORDER BY completed_revenue DESC;
```

The results from the supplied sample data are:

| City | Completed revenue (KES) |
|---|---:|
| Kisumu | 187,100 |
| Nairobi | 22,150 |
| Mombasa | 5,150 |
| Nakuru | 3,300 |

**Interpretation:** Kisumu has the highest recorded completed-order revenue. However, I would investigate the unusually high KES 185,000 transaction and the duplicate order ID before presenting the figures as final business results.

If the manager needs an answer within ten minutes, I would provide the preliminary figures and clearly communicate the data-quality limitations.

### S3. How would you identify customers who have never placed an order?

I would use a `LEFT JOIN` to identify customers without matching orders.

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

This identifies customers who have no matching order records.

### S4. How would you calculate the repeat purchase rate?

I would identify customers who have at least one completed order and count how many of them have made more than one completed order.

```sql
WITH customer_orders AS (
    SELECT
        customer_id,
        COUNT(DISTINCT order_id) AS completed_orders
    FROM orders
    WHERE LOWER(TRIM(status)) = 'completed'
      AND customer_id IN (
          SELECT customer_id FROM customers
      )
    GROUP BY customer_id
)
SELECT
    COUNT(*) AS active_buyers,
    SUM(
        CASE
            WHEN completed_orders > 1 THEN 1
            ELSE 0
        END
    ) AS repeat_buyers,
    ROUND(
        100.0 * SUM(
            CASE
                WHEN completed_orders > 1 THEN 1
                ELSE 0
            END
        ) / COUNT(*),
        2
    ) AS repeat_purchase_rate_pct
FROM customer_orders;
```

**Result from the supplied sample data:**

- Active buyers: 8
- Repeat buyers: 4
- Repeat purchase rate: 50%

**Calculation:**

\[
\frac{4}{8}\times100=50\%
\]

Customer 107 is included among repeat buyers because they have two completed orders. One of those orders has a missing amount, but its status is still completed.

### S5. How would you calculate month-on-month completed revenue and percentage change?

I would group completed orders by month, calculate monthly revenue, and use the SQL `LAG()` function to compare each month with the previous month.

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount_kes) AS revenue
    FROM orders
    WHERE LOWER(TRIM(status)) = 'completed'
    GROUP BY DATE_TRUNC('month', order_date)
),
revenue_comparison AS (
    SELECT
        month,
        revenue,
        LAG(revenue) OVER (ORDER BY month) AS previous_revenue
    FROM monthly_revenue
)
SELECT
    month,
    revenue,
    previous_revenue,
    ROUND(
        100.0 * (revenue - previous_revenue)
        / NULLIF(previous_revenue, 0),
        2
    ) AS percentage_change
FROM revenue_comparison
ORDER BY month;
```

**Results from the supplied sample data:**

| Month | Completed revenue (KES) | Month-on-month change |
|---|---:|---:|
| June | 9,000 | — |
| July | 8,300 | -7.78% |
| August | 192,000 | +2,213.25% |
| September | 10,300 | -94.64% |

**Interpretation:** Revenue increased significantly in August because of the unusually high KES 185,000 transaction. Revenue then decreased in September. I would investigate the unusual transaction and duplicate order ID 1006 before drawing final business conclusions.

---

## Part 2: Data Quality and Spreadsheet Questions

### 1. What data-quality issues would you look for in a dataset?

I would check the following:

- **Completeness:** Missing values in important columns.
- **Uniqueness:** Duplicate order IDs or customer IDs.
- **Validity:** Invalid amounts, dates, or order statuses.
- **Consistency:** Different spellings or formats for the same city.
- **Accuracy:** Unusually high or low values that may indicate errors.
- **Referential integrity:** Orders linked to customer IDs that do not exist in the customers table.

In the supplied dataset, I identified a duplicate order ID, missing order amount, unusually high transaction value, inconsistent city formatting, and an order linked to a customer ID that was not in the customers table.

### 2. How would you calculate completed M-Pesa revenue in a spreadsheet?

I would use `SUMIFS()` to sum amounts where the order status is completed and the payment method is M-Pesa.

```excel
=SUMIFS(AmountRange,StatusRange,"Completed",PaymentMethodRange,"M-Pesa")
```

The formula adds only the amounts that satisfy both conditions.

### 3. How would you look up a customer's city in a spreadsheet?

I would use `XLOOKUP()` to retrieve the city using the customer ID.

```excel
=XLOOKUP(A2,CustomerIDRange,CityRange,"Not Found")
```

This searches for the customer ID and returns the corresponding city.

### 4. Would you use the mean or median when a dataset contains extreme values?

I would generally use the median when a dataset contains extreme values because it is less affected by outliers than the mean.

For example, an unusually large transaction can increase the average transaction value considerably. The median provides a better indication of the typical transaction value in such a situation.

---

## Part 3: Statistics and Business Understanding

### 1. What is a p-value?

A p-value helps determine whether the observed results of a statistical test provide evidence against the null hypothesis.

A small p-value, commonly below 0.05, suggests that the observed result would be unlikely if the null hypothesis were true.

It does not tell us the probability that the null hypothesis is true.

### 2. Does an increase in SMS messages prove that SMS causes more purchases?

No. An association between SMS messages and purchases does not automatically prove causation.

Other factors, such as customer activity, promotions, seasonality, and purchasing habits, may influence the results.

I would recommend a controlled experiment to establish whether SMS messages directly influence purchases.

### 3. How would you interpret the A/B test results?

The current checkout had 50 conversions from 1,000 users, while the new checkout had 60 conversions from 1,000 users.

**Current checkout:**

\[
\frac{50}{1000}\times100=5\%
\]

**New checkout:**

\[
\frac{60}{1000}\times100=6\%
\]

The new checkout improved conversion by 1 percentage point.

Its relative conversion lift is:

\[
\frac{6-5}{5}\times100=20\%
\]

The manager is correct that the observed relative increase is 20%.

However, I would check statistical significance, experiment design, sample quality, and possible differences between the groups before recommending a full rollout.

---

## Part 4: Business Case Questions

### 1. Conversion rate decreased from 5.2% in September to 4.3% in October. How would you investigate?

I would break down conversion performance by acquisition channel and compare traffic and orders between the two months.

**Organic channel:**

| Metric | September | October |
|---|---:|---:|
| Sessions | 40,000 | 38,000 |
| Orders | 2,400 | 2,318 |
| Conversion rate | 6.00% | 6.10% |

**Paid Social channel:**

| Metric | September | October |
|---|---:|---:|
| Sessions | 10,000 | 30,000 |
| Orders | 200 | 630 |
| Conversion rate | 2.00% | 2.10% |

**Interpretation:**

Organic conversion improved slightly from 6.00% to approximately 6.10%. Paid Social conversion also improved from 2.00% to 2.10%.

However, Paid Social sessions increased substantially, changing the overall traffic mix.

The larger share of lower-converting Paid Social traffic helps explain why the overall conversion rate decreased.

I would investigate the quality of Paid Social traffic, campaign targeting, landing pages, and checkout performance before recommending changes.

### 2. What would you recommend to the business?

I would recommend:

- Investigating the quality of Paid Social traffic.
- Reviewing campaign targeting and advertising content.
- Checking landing-page performance.
- Reviewing the checkout process for possible friction.
- Monitoring conversion rates by acquisition channel.
- Running controlled experiments before implementing major changes.

The objective would be to improve conversion without unnecessarily reducing valuable website traffic.

---

## Part 5: Experience and Behavioural Questions

### 1. Tell me about a data analysis project you are proud of.

I am proud of my PesaPap fintech and mobile money analysis capstone project.

I used Python, Pandas, SQL, and data visualisation techniques to analyse a synthetic mobile money dataset containing more than 15,000 transactions.

I performed data cleaning, handled missing values and duplicate transaction IDs, analysed transaction success rates, customer activity, product performance, and acquisition channels.

I also conducted an A/B test analysis to compare conversion rates between two experimental groups.

The project helped me develop practical skills in data cleaning, exploratory data analysis, statistical testing, and communicating business insights.

### 2. Tell me about a time you found conflicting numbers in a report.

When analysing data, I first check whether the figures come from the same dataset, time period, filters, and calculation methods.

I would inspect the source data for duplicates, missing values, inconsistent categories, and incorrect calculations.

I would then reproduce the calculations and compare the results with the original report.

If the figures still differ, I would document the issue, explain the possible causes, and communicate the verified result with the relevant limitations.

I believe it is important to establish the accuracy of data before sharing business conclusions.

---

## Part 6: My Practical Data Analysis Skills

Through my assignments and capstone project, I have developed experience in:

- Python and Pandas for data cleaning and analysis.
- SQL for querying, filtering, joining, and aggregating datasets.
- Excel for formulas, data cleaning, and reporting.
- Data visualisation for presenting patterns and trends.
- Exploratory data analysis.
- Statistical testing and A/B test interpretation.
- Communicating findings and business recommendations.
- Git and GitHub for version control and project documentation.

**Capstone project:** [PesaPap Fintech Data Analysis](https://github.com/Charles-349/plp-capstone-b-charles-david)

**GitHub profile:** [Charles-349](https://github.com/Charles-349)

---

## Part 7: Final Interview Preparation

Before attending a junior data analyst interview, I will:

1. Practise SQL queries involving joins, aggregations, filtering, and window functions.
2. Practise Python data cleaning and exploratory data analysis.
3. Review Excel formulas such as `SUMIFS()`, `COUNTIFS()`, and `XLOOKUP()`.
4. Practise explaining charts and business insights in simple language.
5. Review my GitHub projects and understand the decisions made during analysis.
6. Practise answering behavioural questions using the STAR method.
7. Explain my findings clearly and avoid claiming that correlation proves causation.

**My interview goal:** Demonstrate practical analytical skills, attention to data quality, problem-solving ability, and the ability to communicate useful business insights.
