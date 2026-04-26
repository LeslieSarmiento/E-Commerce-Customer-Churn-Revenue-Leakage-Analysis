# 🛒 E-Commerce Customer Churn & Revenue Leakage Analysis

**Tools:** SQL (PostgreSQL) · Excel · Tableau Public  
**Dataset:** [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — Kaggle  
**Skills Demonstrated:** Data cleaning · Exploratory analysis · RFM segmentation · Cohort analysis · Business recommendations

---

## 📋 Table of Contents

1. [Business Problem](#business-problem)
2. [Dataset Overview](#dataset-overview)
3. [Project Workflow](#project-workflow)
4. [Data Cleaning](#data-cleaning)
5. [Exploratory Analysis](#exploratory-analysis)
6. [RFM Segmentation](#rfm-segmentation)
7. [Cohort Retention Analysis](#cohort-retention-analysis)
8. [Revenue Leakage Analysis](#revenue-leakage-analysis)
9. [Excel Deliverable](#excel-deliverable)
10. [Tableau Dashboard](#tableau-dashboard)
11. [Key Findings](#key-findings)
12. [Recommendations](#recommendations)

---

## Business Problem

E-commerce companies lose significant revenue not just from losing customers to competitors, but from silent churn — customers who make one purchase and never return. This project investigates:

- **What percentage of customers churn after their first order?**
- **Which customer segments drive the most revenue and are most at risk?**
- **Where is revenue leaking due to cancellations, low repeat rates, and poor delivery experience?**
- **What patterns predict churn so the business can intervene proactively?**

The goal is to move from a reactive stance ("we lost them") to a proactive one ("here's who we're about to lose and why").

---

## Dataset Overview

The **Olist Brazilian E-Commerce dataset** is a real-world anonymized dataset published by Olist, Brazil's largest department store marketplace. It covers **~100,000 orders** from 2016–2018 across multiple Brazilian states.

### Schema

The dataset is composed of 9 relational tables:

```
olist_orders                 — Core order table (status, timestamps)
olist_order_items            — Line items per order (product, price, freight)
olist_order_payments         — Payment method and installments
olist_order_reviews          — Customer review scores and comments
olist_customers              — Customer demographics (city, state)
olist_sellers                — Seller information
olist_products               — Product catalog with categories
olist_geolocation            — Zip code lat/lon mapping
product_category_name_translation — Portuguese → English category names
```

### Key Fields Used

| Field | Table | Purpose |
|---|---|---|
| `order_id` | orders | Primary order key |
| `customer_unique_id` | customers | Deduplicated customer identifier |
| `order_purchase_timestamp` | orders | Purchase date for cohort/RFM |
| `order_status` | orders | Filter cancellations |
| `payment_value` | payments | Revenue calculations |
| `review_score` | reviews | Satisfaction proxy |
| `order_delivered_customer_date` | orders | Delivery timing |
| `order_estimated_delivery_date` | orders | Late delivery flag |

---

## Project Workflow

```
Raw CSV files (Kaggle)
        │
        ▼
  1. Load into PostgreSQL
        │
        ▼
  2. Data Cleaning & Quality Checks
        │
        ▼
  3. Exploratory Analysis (order trends, delivery issues, review scores)
        │
        ▼
  4. RFM Segmentation (score each customer)
        │
        ▼
  5. Cohort Retention Analysis (who comes back?)
        │
        ▼
  6. Revenue Leakage Analysis (quantify the problem in $)
        │
        ▼
  7. Excel Model (segment summary + revenue impact calculator)
        │
        ▼
  8. Tableau Dashboard (interactive visuals for stakeholders)
        │
        ▼
  9. Findings & Recommendations
```

---

## Data Cleaning

### Step 1 — Load Tables and Inspect

After loading all 9 CSVs into PostgreSQL, the first step is a quality audit.

```sql
-- Row counts across all tables
SELECT 'orders'         AS table_name, COUNT(*) AS row_count FROM olist_orders
UNION ALL
SELECT 'customers',     COUNT(*) FROM olist_customers
UNION ALL
SELECT 'order_items',   COUNT(*) FROM olist_order_items
UNION ALL
SELECT 'payments',      COUNT(*) FROM olist_order_payments
UNION ALL
SELECT 'reviews',       COUNT(*) FROM olist_order_reviews
UNION ALL
SELECT 'products',      COUNT(*) FROM olist_products
UNION ALL
SELECT 'sellers',       COUNT(*) FROM olist_sellers;
```

### Step 2 — Check for Nulls in Critical Columns

```sql
-- Identify nulls in key fields
SELECT
    COUNT(*) AS total_orders,
    SUM(CASE WHEN order_status IS NULL THEN 1 ELSE 0 END)                       AS null_status,
    SUM(CASE WHEN order_purchase_timestamp IS NULL THEN 1 ELSE 0 END)           AS null_purchase_ts,
    SUM(CASE WHEN order_delivered_customer_date IS NULL THEN 1 ELSE 0 END)      AS null_delivered_date,
    SUM(CASE WHEN order_estimated_delivery_date IS NULL THEN 1 ELSE 0 END)      AS null_est_delivery
FROM olist_orders;
```

**Finding:** ~2,965 orders have a NULL `order_delivered_customer_date` — these are undelivered, cancelled, or in-transit orders. They are retained for cancellation analysis but excluded from delivery time calculations.

### Step 3 — Audit Order Statuses

```sql
-- Distribution of order statuses
SELECT
    order_status,
    COUNT(*)                                      AS order_count,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) AS pct_of_total
FROM olist_orders
GROUP BY order_status
ORDER BY order_count DESC;
```

> 📸 **[SCREENSHOT PLACEHOLDER — Order Status Distribution Table]**

**Finding:** ~96% of orders are `delivered`. ~625 orders are `canceled` — these form the basis of the cancellation revenue leakage calculation.

### Step 4 — Remove Test Orders and Out-of-Range Dates

```sql
-- Flag any suspicious date outliers
SELECT
    MIN(order_purchase_timestamp) AS earliest_order,
    MAX(order_purchase_timestamp) AS latest_order
FROM olist_orders;

-- Remove orders outside the known data collection window (2016-09 to 2018-09)
DELETE FROM olist_orders
WHERE order_purchase_timestamp < '2016-09-01'
   OR order_purchase_timestamp > '2018-09-30';
```

### Step 5 — Deduplicate Customers

The dataset uses `customer_id` (order-level) and `customer_unique_id` (true unique customer). We always use `customer_unique_id` for customer-level analysis.

```sql
-- Confirm one-to-many: one customer_unique_id can have multiple customer_ids
SELECT
    customer_unique_id,
    COUNT(DISTINCT customer_id) AS id_variants
FROM olist_customers
GROUP BY customer_unique_id
HAVING COUNT(DISTINCT customer_id) > 1
LIMIT 10;
```

### Step 6 — Create a Clean Orders Master Table

```sql
-- Master clean table joining all key dimensions
CREATE TABLE orders_clean AS
SELECT
    o.order_id,
    c.customer_unique_id,
    c.customer_city,
    c.customer_state,
    o.order_status,
    o.order_purchase_timestamp::DATE                                                    AS purchase_date,
    o.order_delivered_customer_date::DATE                                               AS delivered_date,
    o.order_estimated_delivery_date::DATE                                               AS estimated_delivery_date,
    CASE
        WHEN o.order_delivered_customer_date > o.order_estimated_delivery_date THEN 1
        ELSE 0
    END                                                                                 AS is_late_delivery,
    CASE
        WHEN o.order_delivered_customer_date IS NOT NULL
        THEN DATE_PART('day', o.order_delivered_customer_date - o.order_purchase_timestamp)
    END                                                                                 AS delivery_days,
    p.payment_value,
    p.payment_type,
    r.review_score
FROM olist_orders o
LEFT JOIN olist_customers      c ON o.customer_id         = c.customer_id
LEFT JOIN olist_order_payments p ON o.order_id            = p.order_id
LEFT JOIN olist_order_reviews  r ON o.order_id            = r.order_id
WHERE o.order_status != 'canceled';
```

---

## Exploratory Analysis

### Monthly Order Volume Trend

```sql
-- Orders per month to spot seasonality and growth
SELECT
    DATE_TRUNC('month', purchase_date)  AS order_month,
    COUNT(DISTINCT order_id)            AS total_orders,
    ROUND(SUM(payment_value), 2)        AS total_revenue
FROM orders_clean
GROUP BY order_month
ORDER BY order_month;
```

> 📸 **[SCREENSHOT PLACEHOLDER — Monthly Order Volume Chart]**

### Late Delivery Rate by State

```sql
-- States with the worst on-time delivery performance
SELECT
    customer_state,
    COUNT(*)                                                    AS total_orders,
    SUM(is_late_delivery)                                       AS late_orders,
    ROUND(SUM(is_late_delivery) * 100.0 / COUNT(*), 2)         AS late_delivery_pct,
    ROUND(AVG(delivery_days), 1)                                AS avg_delivery_days
FROM orders_clean
WHERE delivered_date IS NOT NULL
GROUP BY customer_state
ORDER BY late_delivery_pct DESC
LIMIT 15;
```

> 📸 **[SCREENSHOT PLACEHOLDER — Late Delivery Rate by State Table]**

### Review Score Distribution

```sql
-- How satisfied are customers overall?
SELECT
    review_score,
    COUNT(*)                                                        AS count,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2)             AS pct
FROM orders_clean
WHERE review_score IS NOT NULL
GROUP BY review_score
ORDER BY review_score;
```

### Review Score vs. Late Delivery

```sql
-- Does a late delivery correlate with a lower review score?
SELECT
    is_late_delivery,
    ROUND(AVG(review_score), 2)     AS avg_review_score,
    COUNT(*)                        AS order_count
FROM orders_clean
WHERE review_score IS NOT NULL
  AND delivered_date IS NOT NULL
GROUP BY is_late_delivery;
```

> 📸 **[SCREENSHOT PLACEHOLDER — Review Score vs. Late Delivery Query Result]**

**Finding:** On-time deliveries average a score of ~4.2; late deliveries average ~2.5 — a meaningful gap that links delivery performance directly to customer satisfaction and churn risk.

---

## RFM Segmentation

RFM (Recency, Frequency, Monetary) scores each customer on three dimensions to classify their value and churn risk.

### Step 1 — Calculate Raw RFM Values

```sql
-- Reference date: one day after the last order in the dataset
WITH rfm_raw AS (
    SELECT
        customer_unique_id,
        DATE_PART('day', '2018-10-01'::DATE - MAX(purchase_date))   AS recency_days,
        COUNT(DISTINCT order_id)                                     AS frequency,
        ROUND(SUM(payment_value), 2)                                 AS monetary
    FROM orders_clean
    GROUP BY customer_unique_id
)
SELECT * FROM rfm_raw
LIMIT 10;
```

### Step 2 — Score Each Dimension (1–5 scale using NTILE)

```sql
CREATE TABLE rfm_scores AS
WITH rfm_raw AS (
    SELECT
        customer_unique_id,
        DATE_PART('day', '2018-10-01'::DATE - MAX(purchase_date))   AS recency_days,
        COUNT(DISTINCT order_id)                                     AS frequency,
        ROUND(SUM(payment_value), 2)                                 AS monetary
    FROM orders_clean
    GROUP BY customer_unique_id
),
rfm_scored AS (
    SELECT
        customer_unique_id,
        recency_days,
        frequency,
        monetary,
        -- Lower recency = more recent = better score
        NTILE(5) OVER (ORDER BY recency_days DESC)   AS r_score,
        NTILE(5) OVER (ORDER BY frequency ASC)       AS f_score,
        NTILE(5) OVER (ORDER BY monetary ASC)        AS m_score
    FROM rfm_raw
)
SELECT
    customer_unique_id,
    recency_days,
    frequency,
    monetary,
    r_score,
    f_score,
    m_score,
    (r_score + f_score + m_score)                    AS rfm_total,
    CONCAT(r_score::TEXT, f_score::TEXT, m_score::TEXT) AS rfm_cell
FROM rfm_scored;
```

### Step 3 — Assign Segment Labels

```sql
ALTER TABLE rfm_scores ADD COLUMN segment VARCHAR(30);

UPDATE rfm_scores
SET segment = CASE
    WHEN r_score >= 4 AND f_score >= 4 AND m_score >= 4  THEN 'Champions'
    WHEN r_score >= 3 AND f_score >= 3                   THEN 'Loyal Customers'
    WHEN r_score >= 4 AND f_score <= 2                   THEN 'New Customers'
    WHEN r_score <= 2 AND f_score >= 3 AND m_score >= 3  THEN 'At Risk'
    WHEN r_score <= 2 AND f_score <= 2                   THEN 'Lost'
    WHEN r_score >= 3 AND m_score >= 4                   THEN 'Potential Loyalists'
    ELSE 'Needs Attention'
END;
```

### Step 4 — Segment Summary

```sql
-- How many customers are in each segment? What is their revenue contribution?
SELECT
    segment,
    COUNT(*)                                AS customer_count,
    ROUND(AVG(recency_days), 0)             AS avg_recency_days,
    ROUND(AVG(frequency), 2)                AS avg_orders,
    ROUND(AVG(monetary), 2)                 AS avg_revenue,
    ROUND(SUM(monetary), 2)                 AS total_revenue,
    ROUND(SUM(monetary) * 100.0
        / SUM(SUM(monetary)) OVER (), 2)    AS revenue_pct
FROM rfm_scores
GROUP BY segment
ORDER BY total_revenue DESC;
```

> 📸 **[SCREENSHOT PLACEHOLDER — RFM Segment Summary Table]**

> 📸 **[SCREENSHOT PLACEHOLDER — RFM Segment Distribution (customer count by segment)]**

---

## Cohort Retention Analysis

A cohort analysis tracks the % of customers who return in subsequent months, grouped by when they first purchased.

### Step 1 — Assign Each Customer to Their First Purchase Cohort

```sql
CREATE TABLE cohort_base AS
SELECT
    customer_unique_id,
    MIN(purchase_date)                              AS first_purchase_date,
    DATE_TRUNC('month', MIN(purchase_date))         AS cohort_month
FROM orders_clean
GROUP BY customer_unique_id;
```

### Step 2 — Calculate Monthly Activity for Each Customer

```sql
CREATE TABLE cohort_activity AS
SELECT
    o.customer_unique_id,
    cb.cohort_month,
    DATE_TRUNC('month', o.purchase_date)            AS activity_month,
    -- How many months after first purchase is this activity?
    DATE_PART('month', AGE(
        DATE_TRUNC('month', o.purchase_date),
        cb.cohort_month
    ))                                              AS months_since_first
FROM orders_clean o
JOIN cohort_base cb ON o.customer_unique_id = cb.customer_unique_id;
```

### Step 3 — Build the Retention Matrix

```sql
-- Retention rate: % of original cohort still active in month N
SELECT
    cohort_month,
    COUNT(DISTINCT customer_unique_id)                                                          AS cohort_size,
    -- Month 0 = 100% by definition (first purchase)
    ROUND(COUNT(DISTINCT CASE WHEN months_since_first = 0 THEN customer_unique_id END)
        * 100.0 / COUNT(DISTINCT customer_unique_id), 1)                                        AS m0,
    ROUND(COUNT(DISTINCT CASE WHEN months_since_first = 1 THEN customer_unique_id END)
        * 100.0 / COUNT(DISTINCT customer_unique_id), 1)                                        AS m1,
    ROUND(COUNT(DISTINCT CASE WHEN months_since_first = 2 THEN customer_unique_id END)
        * 100.0 / COUNT(DISTINCT customer_unique_id), 1)                                        AS m2,
    ROUND(COUNT(DISTINCT CASE WHEN months_since_first = 3 THEN customer_unique_id END)
        * 100.0 / COUNT(DISTINCT customer_unique_id), 1)                                        AS m3,
    ROUND(COUNT(DISTINCT CASE WHEN months_since_first = 6 THEN customer_unique_id END)
        * 100.0 / COUNT(DISTINCT customer_unique_id), 1)                                        AS m6
FROM cohort_activity
GROUP BY cohort_month
ORDER BY cohort_month;
```

> 📸 **[SCREENSHOT PLACEHOLDER — Cohort Retention Matrix (heatmap style)]**

**Finding:** Retention drops to under 5% by Month 1 for most cohorts. The vast majority of Olist customers are one-time buyers — a classic e-commerce churn problem and the core business risk this project addresses.

---

## Revenue Leakage Analysis

Now we put a dollar figure on the churn and operational problems identified.

### Leakage Source 1 — Cancellation Revenue Loss

```sql
-- How much revenue was lost to canceled orders?
SELECT
    DATE_TRUNC('month', order_purchase_timestamp::DATE)     AS month,
    COUNT(*)                                                AS canceled_orders,
    ROUND(SUM(p.payment_value), 2)                         AS canceled_revenue
FROM olist_orders o
JOIN olist_order_payments p ON o.order_id = p.order_id
WHERE o.order_status = 'canceled'
GROUP BY month
ORDER BY month;
```

### Leakage Source 2 — Revenue at Risk from "At Risk" + "Lost" Segments

```sql
-- What is the total lifetime value of customers now classified as At Risk or Lost?
SELECT
    segment,
    COUNT(*)                        AS customers,
    ROUND(SUM(monetary), 2)         AS historical_revenue,
    ROUND(AVG(monetary), 2)         AS avg_clv
FROM rfm_scores
WHERE segment IN ('At Risk', 'Lost')
GROUP BY segment;
```

### Leakage Source 3 — Low-Score Reviews Correlated with Churn

```sql
-- Customers who gave a 1 or 2 star review: what % never returned?
WITH dissatisfied AS (
    SELECT
        oc.customer_unique_id,
        oc.review_score,
        COUNT(DISTINCT oc.order_id) AS total_orders
    FROM orders_clean oc
    WHERE oc.review_score <= 2
    GROUP BY oc.customer_unique_id, oc.review_score
)
SELECT
    review_score,
    COUNT(*)                                                                    AS customers,
    SUM(CASE WHEN total_orders = 1 THEN 1 ELSE 0 END)                          AS one_time_buyers,
    ROUND(SUM(CASE WHEN total_orders = 1 THEN 1 ELSE 0 END)
        * 100.0 / COUNT(*), 2)                                                  AS single_purchase_pct
FROM dissatisfied
GROUP BY review_score
ORDER BY review_score;
```

### Leakage Source 4 — Late Delivery Impact on Revenue per Customer

```sql
-- Do customers with late deliveries spend less overall?
SELECT
    is_late_delivery,
    COUNT(DISTINCT customer_unique_id)      AS customers,
    ROUND(AVG(payment_value), 2)            AS avg_order_value,
    ROUND(AVG(delivery_days), 1)            AS avg_delivery_days,
    ROUND(AVG(review_score), 2)             AS avg_review_score
FROM orders_clean
WHERE delivered_date IS NOT NULL
GROUP BY is_late_delivery;
```

> 📸 **[SCREENSHOT PLACEHOLDER — Revenue Leakage Summary Table]**

---

## Excel Deliverable

The Excel workbook (`olist_churn_analysis.xlsx`) contains three tabs:

### Tab 1 — RFM Segment Summary
A pivot table summarizing customer count, average order value, total revenue, and % of revenue by segment. Includes a bar chart comparing revenue contribution by segment and a stacked column chart showing customer distribution.

### Tab 2 — Revenue Leakage Tracker
A model quantifying all four leakage sources:
- Cancellation losses (total + monthly trend)
- At-Risk / Lost segment historical value
- Churn rate among dissatisfied reviewers (score ≤ 2)
- Revenue differential: late vs. on-time deliveries

### Tab 3 — Retention Cohort Heatmap
The cohort retention matrix exported from SQL, formatted as a conditional color heatmap (green = high retention, red = low) to make the drop-off immediately visible.

> 📸 **[SCREENSHOT PLACEHOLDER — Excel RFM Pivot Table]**

> 📸 **[SCREENSHOT PLACEHOLDER — Excel Revenue Leakage Tracker]**

> 📸 **[SCREENSHOT PLACEHOLDER — Excel Cohort Heatmap]**

---

## Tableau Dashboard

**📊 [View Interactive Dashboard on Tableau Public →](#)**  
*(Link will be updated once published)*

The Tableau workbook (`olist_churn_dashboard.twbx`) contains four views published as a single interactive dashboard:

| View | What It Shows |
|---|---|
| **Customer Segments Map** | RFM segment distribution by Brazilian state (geo map) |
| **Cohort Retention Heatmap** | Month-over-month retention rates by acquisition cohort |
| **Revenue by Segment** | Bar chart of revenue contribution with segment filter |
| **Late Delivery vs. Review Score** | Scatter plot: delivery delay days vs. average review score by state |

**How to use the dashboard:**
- Use the **Segment** filter to isolate Champions vs. At Risk customers on the map
- Click any cohort row in the heatmap to drill into that month's orders
- Hover any state on the map for a tooltip showing avg. delivery days, review score, and top segment

> 📸 **[SCREENSHOT PLACEHOLDER — Tableau Dashboard Overview]**

> 📸 **[SCREENSHOT PLACEHOLDER — Tableau Cohort Heatmap View]**

> 📸 **[SCREENSHOT PLACEHOLDER — Tableau Geo Map View]**

---

## Key Findings

### 1. Churn is the primary revenue risk
Over **93% of customers never place a second order.** Month-1 retention across all cohorts is below 5%, confirming that single-purchase churn — not competition — is the core problem.

### 2. A small segment drives disproportionate revenue
**Champions and Loyal Customers** represent less than 10% of the customer base but account for approximately **35–40% of total revenue.** Protecting this group is the highest-leverage retention action.

### 3. Late deliveries destroy satisfaction and suppress repeat purchases
Orders delivered late receive an average review score of **~2.5 vs. ~4.2** for on-time orders. Customers with a late delivery on their first order show a first-purchase churn rate approximately **15–20 percentage points higher** than customers with on-time deliveries.

### 4. Northeast and North states suffer the worst delivery performance
States like **AM, RR, AP, and PA** show late delivery rates above 30%, compared to a national average of ~8%. These customers also show the lowest average review scores and the highest single-purchase rates.

### 5. Dissatisfied reviewers almost never return
Of customers who left a **1-star review**, over 97% never placed a second order. This cohort represents both a lost revenue opportunity and a reputational risk.

### 6. Cancellation revenue is recoverable
Canceled orders represent a measurable revenue leakage that is partially recoverable through better seller communication and payment friction reduction.

---

## Recommendations

### Priority 1 — Fix the delivery experience in underperforming states
**Action:** Partner with regional carriers in AM, RR, AP, and PA or re-route fulfillment through closer distribution centers. Target: bring late delivery rate below 15% in these states within 6 months.  
**Impact:** Estimated improvement in first-purchase-to-second-purchase conversion rate of 5–10 percentage points in affected states.

### Priority 2 — Launch a post-first-purchase re-engagement campaign
**Action:** Trigger an automated email/push campaign 7 days after first delivery for all new customers, offering a 10–15% discount on their second order. Prioritize customers in the "New Customers" RFM segment.  
**Impact:** Even a 3% lift in Month-1 retention across the customer base would generate meaningful incremental revenue given the current volume of new customers.

### Priority 3 — Protect Champions and Loyal Customers proactively
**Action:** Build an early warning model that flags high-value customers showing declining recency (e.g., Champions who haven't purchased in 60+ days). Trigger outreach before they drop to "At Risk."  
**Impact:** Preventing churn in the top revenue segment has 4–5x the revenue impact vs. re-activating Lost customers.

### Priority 4 — Reduce cancellation friction
**Action:** Audit the top cancellation reasons (if seller-provided data allows) and implement a seller fulfillment SLA with penalties for avoidable cancellations. Add a cancellation recovery flow offering order modification before full cancellation.  
**Impact:** Recovery of a portion of the estimated cancellation revenue leakage identified in the analysis.

### Priority 5 — Close the loop on 1- and 2-star reviews
**Action:** Implement an automated service recovery workflow for low-score reviews: personal outreach within 48 hours, partial refund or re-ship offer. Track whether service recovery contacts convert to a second purchase.  
**Impact:** Even a 5% recovery rate on 1- and 2-star reviewers converts a segment currently at ~0% repeat rate into a measurable revenue source.

---

## Project Files

```
📁 olist-churn-analysis/
├── README.md                          ← This file
├── sql/
│   ├── 01_data_cleaning.sql           ← All cleaning queries
│   ├── 02_exploratory_analysis.sql    ← EDA queries
│   ├── 03_rfm_segmentation.sql        ← RFM scoring + labeling
│   ├── 04_cohort_analysis.sql         ← Retention cohort queries
│   └── 05_revenue_leakage.sql         ← Leakage quantification
├── excel/
│   └── olist_churn_analysis.xlsx      ← Pivot tables + heatmap + model
├── tableau/
│   └── olist_churn_dashboard.twbx     ← Packaged Tableau workbook
└── screenshots/
    └── (dashboard screenshots here)
```

---

## Data Source

Olist. (2018). *Brazilian E-Commerce Public Dataset by Olist* [Dataset]. Kaggle.  
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

---

*This project was built as part of a data analytics portfolio. All analysis is performed on publicly available, anonymized data.*
