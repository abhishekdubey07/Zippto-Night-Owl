# Zippto Night Owl — 12 Business Questions, Answers & SQL

**Project:** Zippto Night Owl — Data Analytics & Business Performance Analysis  
**SQL dialect:** Microsoft SQL Server  
**Launch date:** 28 September 2026, 00:00 IST  
**Night definition:** Orders placed from 00:00:00 through 03:59:59 IST. All other hours are Day.

> These results were calculated from the supplied Zippto Night Owl v1.1 dataset. The SQL below assumes the CSV files have been imported into SQL Server using the table names `dbo.orders`, `dbo.stores`, `dbo.cost_rider_by_hour`, and `dbo.experiment_assignment`. Run the shared view setup first.

---

## 1. Data preparation and quality summary

### Cleaning rules

1. Deduplicate on `order_id`, keeping one row. When duplicate records differ, prefer the `app` source, then a `DELIVERED` record.
2. Normalize city aliases:
   - `Bombay`, `mumbai` → `Mumbai`
   - `Bangalore`, `bengaluru`, `BLR` → `Bengaluru`
   - `Gurgaon`, `gurugram` → `Gurugram`
   - `hyderabad`, `Hyd` → `Hyderabad`
3. Parse timestamps ending in `Z` as UTC and add 330 minutes to convert them to IST. Timestamps without `Z` are already IST. Do not infer timezone from `source_system`.
4. Exclude test orders (`is_test = true`) from business analysis.
5. Keep delivered orders for delivered-order KPIs. Keep refund rows separately and link them to the original order by removing the `-R` suffix from the refund `order_id`.

### Data-quality counts

| Issue / stage | Before | After / treatment |
|---|---:|---:|
| Raw order rows | 340,249 | 336,547 rows after deduplication |
| Duplicate order rows | 3,702 extra rows | Removed; one row retained per `order_id` |
| Test orders | 917 raw rows | 900 remaining after deduplication; excluded from analysis |
| Rows after deduplication and test removal | — | 335,647 |
| Delivered rows before test removal, after deduplication | — | 317,851 |
| Clean delivered orders (all 16 weeks) | — | **316,981** |
| City aliases requiring normalization | — | 101,201 deduplicated rows normalized; no rows dropped |
| Raw UTC-stamped timestamps | 102,224 | Converted to IST by adding 330 minutes |
| Raw timestamps without `Z` (treated as IST) | 238,025 | Kept as IST |
| Refund rows | 10,128 raw; 10,005 after deduplication | Kept as negative refund events and linked to original orders |

**Important:** The timestamp conversion is essential because the Night/Day classification is based on IST. A UTC timestamp near midnight can fall into a different IST hour band.

---

## 2. Shared SQL setup — create a cleaned view

Run this once before running Questions 1–9 and 12. It retains all statuses but adds cleaned fields; individual questions apply the appropriate status and date filters.

```sql
CREATE OR ALTER VIEW dbo.vw_orders_clean AS
WITH Parsed AS (
    SELECT
        o.*,
        CASE
            WHEN RIGHT(LTRIM(RTRIM(o.created_at)), 1) = 'Z'
            THEN DATEADD(
                MINUTE, 330,
                TRY_CONVERT(
                    DATETIME2(0),
                    REPLACE(REPLACE(LTRIM(RTRIM(o.created_at)), 'T', ' '), 'Z', ''),
                    120
                )
            )
            ELSE TRY_CONVERT(
                DATETIME2(0),
                REPLACE(LTRIM(RTRIM(o.created_at)), 'T', ' '),
                120
            )
        END AS created_ist,
        ROW_NUMBER() OVER (
            PARTITION BY o.order_id
            ORDER BY
                CASE WHEN LOWER(LTRIM(RTRIM(o.source_system))) = 'app'
                     THEN 0 ELSE 1 END,
                CASE WHEN UPPER(LTRIM(RTRIM(o.status))) = 'DELIVERED'
                     THEN 0 ELSE 1 END,
                o.created_at
        ) AS rn
    FROM dbo.orders AS o
)
SELECT
    order_id,
    customer_id,
    store_id,
    rider_id,
    CASE
        WHEN UPPER(LTRIM(RTRIM(city))) IN ('MUMBAI', 'BOMBAY')
            THEN 'Mumbai'
        WHEN UPPER(LTRIM(RTRIM(city))) IN ('BENGALURU', 'BANGALORE', 'BLR')
            THEN 'Bengaluru'
        WHEN UPPER(LTRIM(RTRIM(city))) IN ('GURUGRAM', 'GURGAON')
            THEN 'Gurugram'
        WHEN UPPER(LTRIM(RTRIM(city))) IN ('HYDERABAD', 'HYD')
            THEN 'Hyderabad'
        ELSE LTRIM(RTRIM(city))
    END AS city_clean,
    created_at,
    created_ist,
    source_system,
    UPPER(LTRIM(RTRIM(status))) AS status_clean,
    TRY_CONVERT(DECIMAL(18,2), gmv) AS gmv,
    COALESCE(TRY_CONVERT(DECIMAL(18,2), discount), 0) AS discount,
    COALESCE(TRY_CONVERT(DECIMAL(18,2), delivery_fee), 0) AS delivery_fee,
    TRY_CONVERT(INT, promised_minutes) AS promised_minutes,
    TRY_CONVERT(DECIMAL(18,2), delivered_minutes) AS delivered_minutes,
    CASE
        WHEN LOWER(LTRIM(RTRIM(CONVERT(VARCHAR(10), is_test)))) IN ('true', '1', 'yes')
            THEN 1 ELSE 0
    END AS is_test_clean
FROM Parsed
WHERE rn = 1;
GO
```

---

# 3. The 12 business questions

## Q1. How many delivered orders are there after cleaning (all 16 weeks)?

**Answer: 316,981 delivered orders.**

The count includes deduplicated, non-test orders with `DELIVERED` status across the full dataset period.

```sql
SELECT COUNT(*) AS cleaned_delivered_orders
FROM dbo.vw_orders_clean
WHERE is_test_clean = 0
  AND status_clean = 'DELIVERED';
```

## Q2. What is the net GMV (GMV minus refunds) by city since launch? Rank the cities.

**Answer (INR):**

| Rank | City | Net GMV |
|---:|---|---:|
| 1 | Bengaluru | ₹32,123,771.74 |
| 2 | Mumbai | ₹29,164,027.49 |
| 3 | Gurugram | ₹17,017,372.66 |
| 4 | Hyderabad | ₹16,815,852.52 |

Net GMV = delivered-order GMV minus the absolute value of linked refund GMV. City aliases are consolidated before ranking.

```sql
WITH Delivered AS (
    SELECT order_id, city_clean, gmv
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'DELIVERED'
      AND created_ist >= '2026-09-28T00:00:00'
),
Refunds AS (
    SELECT
        LEFT(order_id, LEN(order_id) - 2) AS original_order_id,
        SUM(ABS(gmv)) AS refunded_gmv
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'REFUNDED'
      AND RIGHT(order_id, 2) = '-R'
    GROUP BY LEFT(order_id, LEN(order_id) - 2)
),
CityNetGMV AS (
    SELECT
        d.city_clean,
        SUM(d.gmv - COALESCE(r.refunded_gmv, 0)) AS net_gmv
    FROM Delivered d
    LEFT JOIN Refunds r
        ON r.original_order_id = d.order_id
    GROUP BY d.city_clean
)
SELECT
    DENSE_RANK() OVER (ORDER BY net_gmv DESC) AS city_rank,
    city_clean,
    CAST(net_gmv AS DECIMAL(18,2)) AS net_gmv_inr
FROM CityNetGMV
ORDER BY city_rank;
```

## Q3. What share of orders since launch are night orders (%)?

**Answer: 16.89%.**

- Night delivered orders: 29,343
- Total delivered orders since launch: 173,726

```sql
WITH SinceLaunch AS (
    SELECT
        CASE WHEN DATEPART(HOUR, created_ist) < 4
             THEN 'Night' ELSE 'Day' END AS hour_band
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'DELIVERED'
      AND created_ist >= '2026-09-28T00:00:00'
)
SELECT
    SUM(CASE WHEN hour_band = 'Night' THEN 1 ELSE 0 END) AS night_orders,
    COUNT(*) AS total_orders,
    CAST(
        100.0 * SUM(CASE WHEN hour_band = 'Night' THEN 1 ELSE 0 END)
        / NULLIF(COUNT(*), 0)
        AS DECIMAL(10,2)
    ) AS night_order_share_pct
FROM SinceLaunch;
```

## Q4. What is the average order value (GMV) of night orders and of day orders since launch?

**Answer:**

| Hour band | Delivered orders | Average GMV / order |
|---|---:|---:|
| Night | 29,343 | ₹475.08 |
| Day | 144,383 | ₹575.30 |

AOV = total delivered-order GMV divided by delivered orders in that band. This is GMV AOV, not net revenue AOV.

```sql
SELECT
    CASE WHEN DATEPART(HOUR, created_ist) < 4
         THEN 'Night' ELSE 'Day' END AS hour_band,
    COUNT(*) AS delivered_orders,
    CAST(AVG(gmv) AS DECIMAL(18,2)) AS average_order_value_inr
FROM dbo.vw_orders_clean
WHERE is_test_clean = 0
  AND status_clean = 'DELIVERED'
  AND created_ist >= '2026-09-28T00:00:00'
GROUP BY CASE WHEN DATEPART(HOUR, created_ist) < 4
              THEN 'Night' ELSE 'Day' END
ORDER BY CASE WHEN
    CASE WHEN DATEPART(HOUR, created_ist) < 4 THEN 'Night' ELSE 'Day' END = 'Night'
    THEN 1 ELSE 2 END;
```

## Q5. What is the on-time % (delivered within the promised minutes) for night and day orders since launch?

**Answer:**

| Hour band | On-time orders | Delivered orders | On-time % |
|---|---:|---:|---:|
| Night | 23,566 | 29,343 | 80.31% |
| Day | 96,136 | 144,383 | 66.58% |

On-time means `delivered_minutes <= promised_minutes`.

```sql
SELECT
    CASE WHEN DATEPART(HOUR, created_ist) < 4
         THEN 'Night' ELSE 'Day' END AS hour_band,
    SUM(CASE WHEN delivered_minutes <= promised_minutes
             THEN 1 ELSE 0 END) AS on_time_orders,
    COUNT(*) AS delivered_orders,
    CAST(
        100.0 * SUM(CASE WHEN delivered_minutes <= promised_minutes
                         THEN 1 ELSE 0 END)
        / NULLIF(COUNT(*), 0)
        AS DECIMAL(10,2)
    ) AS on_time_pct
FROM dbo.vw_orders_clean
WHERE is_test_clean = 0
  AND status_clean = 'DELIVERED'
  AND created_ist >= '2026-09-28T00:00:00'
GROUP BY CASE WHEN DATEPART(HOUR, created_ist) < 4
              THEN 'Night' ELSE 'Day' END;
```

## Q6. What is the contribution margin per order for night and day orders since launch?

**Answer:**

| Hour band | Contribution margin / order |
|---|---:|
| Night | **-₹25.62** |
| Day | **₹94.88** |

Formula used:

- Net revenue = 22% × (GMV − discount − refunded GMV) + delivery fee
- Contribution = net revenue − rider cost − ₹7 packaging cost
- Night contribution additionally deducts ₹2,300 per night-enabled store for every calendar night since launch, including store-nights with zero orders.
- The dataset runs through 23 November 2026 in IST, giving 57 calendar nights from 28 September through 23 November. There are 16 night-enabled stores, so total fixed night-store cost is ₹2,097,600.

```sql
WITH Refunds AS (
    SELECT
        LEFT(order_id, LEN(order_id) - 2) AS original_order_id,
        SUM(ABS(gmv)) AS refunded_gmv
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'REFUNDED'
      AND RIGHT(order_id, 2) = '-R'
    GROUP BY LEFT(order_id, LEN(order_id) - 2)
),
OrdersWithCosts AS (
    SELECT
        CASE WHEN DATEPART(HOUR, d.created_ist) < 4
             THEN 'Night' ELSE 'Day' END AS hour_band,
        d.gmv,
        d.discount,
        d.delivery_fee,
        COALESCE(r.refunded_gmv, 0) AS refunded_gmv,
        c.rider_cost_per_order,
        0.22 * (d.gmv - d.discount - COALESCE(r.refunded_gmv, 0))
            + d.delivery_fee AS net_revenue
    FROM dbo.vw_orders_clean d
    LEFT JOIN Refunds r
        ON r.original_order_id = d.order_id
    INNER JOIN dbo.cost_rider_by_hour c
        ON c.hour = DATEPART(HOUR, d.created_ist)
    WHERE d.is_test_clean = 0
      AND d.status_clean = 'DELIVERED'
      AND d.created_ist >= '2026-09-28T00:00:00'
),
NightCost AS (
    SELECT
        COUNT(*) AS night_enabled_stores,
        (DATEDIFF(
            DAY,
            CAST('2026-09-28' AS DATE),
            (SELECT CAST(MAX(created_ist) AS DATE)
             FROM dbo.vw_orders_clean
             WHERE is_test_clean = 0)
        ) + 1) AS calendar_nights
    FROM dbo.stores
    WHERE night_enabled = 1
),
BandMargin AS (
    SELECT
        hour_band,
        COUNT(*) AS delivered_orders,
        SUM(net_revenue - rider_cost_per_order - 7.00) AS variable_contribution
    FROM OrdersWithCosts
    GROUP BY hour_band
)
SELECT
    b.hour_band,
    b.delivered_orders,
    CAST(
        (
            b.variable_contribution
            - CASE WHEN b.hour_band = 'Night'
                   THEN n.night_enabled_stores * n.calendar_nights * 2300.00
                   ELSE 0 END
        ) / NULLIF(b.delivered_orders, 0)
        AS DECIMAL(18,2)
    ) AS contribution_margin_per_order_inr
FROM BandMargin b
CROSS JOIN NightCost n
ORDER BY CASE WHEN b.hour_band = 'Night' THEN 1 ELSE 2 END;
```

## Q7. Which city has the most negative contribution margin per night order?

**Answer: Hyderabad, at -₹56.49 per night order.**

The calculation deducts the city's night-enabled store cost for all 57 nights, including nights when a store had no orders.

```sql
WITH Refunds AS (
    SELECT
        LEFT(order_id, LEN(order_id) - 2) AS original_order_id,
        SUM(ABS(gmv)) AS refunded_gmv
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'REFUNDED'
      AND RIGHT(order_id, 2) = '-R'
    GROUP BY LEFT(order_id, LEN(order_id) - 2)
),
NightOrders AS (
    SELECT
        d.city_clean,
        d.gmv,
        d.discount,
        d.delivery_fee,
        COALESCE(r.refunded_gmv, 0) AS refunded_gmv,
        c.rider_cost_per_order,
        0.22 * (d.gmv - d.discount - COALESCE(r.refunded_gmv, 0))
            + d.delivery_fee AS net_revenue
    FROM dbo.vw_orders_clean d
    LEFT JOIN Refunds r
        ON r.original_order_id = d.order_id
    INNER JOIN dbo.cost_rider_by_hour c
        ON c.hour = DATEPART(HOUR, d.created_ist)
    WHERE d.is_test_clean = 0
      AND d.status_clean = 'DELIVERED'
      AND d.created_ist >= '2026-09-28T00:00:00'
      AND DATEPART(HOUR, d.created_ist) < 4
),
NightStoreCost AS (
    SELECT
        s.city,
        COUNT(*) * (
            DATEDIFF(
                DAY,
                CAST('2026-09-28' AS DATE),
                (SELECT CAST(MAX(created_ist) AS DATE)
                 FROM dbo.vw_orders_clean
                 WHERE is_test_clean = 0)
            ) + 1
        ) * 2300.00 AS fixed_night_store_cost
    FROM dbo.stores s
    WHERE s.night_enabled = 1
    GROUP BY s.city
),
CityMargin AS (
    SELECT
        n.city_clean,
        COUNT(*) AS night_orders,
        SUM(n.net_revenue - n.rider_cost_per_order - 7.00)
            - COALESCE(MAX(sc.fixed_night_store_cost), 0) AS total_contribution
    FROM NightOrders n
    LEFT JOIN NightStoreCost sc
        ON sc.city = n.city_clean
    GROUP BY n.city_clean
)
SELECT
    city_clean,
    night_orders,
    CAST(total_contribution / NULLIF(night_orders, 0)
         AS DECIMAL(18,2)) AS contribution_margin_per_night_order_inr
FROM CityMargin
ORDER BY contribution_margin_per_night_order_inr ASC;
```

## Q8. What is the night repeat rate: of customers with at least one night order since launch, what % placed 2 or more?

**Answer: 85.72%.**

- Customers with at least one night order: 8,968
- Customers with two or more night orders: 7,687

```sql
WITH NightOrdersPerCustomer AS (
    SELECT
        customer_id,
        COUNT(*) AS night_order_count
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'DELIVERED'
      AND created_ist >= '2026-09-28T00:00:00'
      AND DATEPART(HOUR, created_ist) < 4
    GROUP BY customer_id
)
SELECT
    COUNT(*) AS customers_with_night_orders,
    SUM(CASE WHEN night_order_count >= 2 THEN 1 ELSE 0 END)
        AS customers_with_2_or_more_night_orders,
    CAST(
        100.0 * SUM(CASE WHEN night_order_count >= 2 THEN 1 ELSE 0 END)
        / NULLIF(COUNT(*), 0)
        AS DECIMAL(10,2)
    ) AS night_repeat_rate_pct
FROM NightOrdersPerCustomer;
```

## Q9. What is the refund rate (refunded GMV as % of GMV) for night and day orders since launch?

**Answer:**

| Hour band | Original GMV | Refunded GMV | Refund rate |
|---|---:|---:|---:|
| Night | ₹13,940,154.26 | ₹378,998.28 | **2.72%** |
| Day | ₹83,063,651.18 | ₹1,503,782.75 | **1.81%** |

Refunds are linked to their original delivered orders and classified using the original order's IST hour band.

```sql
WITH Refunds AS (
    SELECT
        LEFT(order_id, LEN(order_id) - 2) AS original_order_id,
        SUM(ABS(gmv)) AS refunded_gmv
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'REFUNDED'
      AND RIGHT(order_id, 2) = '-R'
    GROUP BY LEFT(order_id, LEN(order_id) - 2)
),
Delivered AS (
    SELECT
        d.order_id,
        CASE WHEN DATEPART(HOUR, d.created_ist) < 4
             THEN 'Night' ELSE 'Day' END AS hour_band,
        d.gmv,
        COALESCE(r.refunded_gmv, 0) AS refunded_gmv
    FROM dbo.vw_orders_clean d
    LEFT JOIN Refunds r
        ON r.original_order_id = d.order_id
    WHERE d.is_test_clean = 0
      AND d.status_clean = 'DELIVERED'
      AND d.created_ist >= '2026-09-28T00:00:00'
)
SELECT
    hour_band,
    CAST(SUM(gmv) AS DECIMAL(18,2)) AS original_gmv,
    CAST(SUM(refunded_gmv) AS DECIMAL(18,2)) AS refunded_gmv,
    CAST(100.0 * SUM(refunded_gmv) / NULLIF(SUM(gmv), 0)
         AS DECIMAL(10,2)) AS refund_rate_pct
FROM Delivered
GROUP BY hour_band
ORDER BY CASE WHEN hour_band = 'Night' THEN 1 ELSE 2 END;
```

## Q10. How many duplicate order rows did you remove?

**Answer: 3,702 duplicate rows.**

The query counts every extra row after the first row for each `order_id`.

```sql
WITH Numbered AS (
    SELECT
        order_id,
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY
                CASE WHEN LOWER(LTRIM(RTRIM(source_system))) = 'app'
                     THEN 0 ELSE 1 END,
                created_at
        ) AS rn
    FROM dbo.orders
)
SELECT COUNT(*) AS duplicate_rows_removed
FROM Numbered
WHERE rn > 1;
```

## Q11. How many raw rows have timestamps stamped in UTC?

**Answer: 102,224 raw rows.**

A timestamp is counted as UTC when its original text ends in `Z`. This query intentionally uses the raw table, before deduplication or other cleaning.

```sql
SELECT COUNT(*) AS raw_utc_timestamp_rows
FROM dbo.orders
WHERE RIGHT(LTRIM(RTRIM(created_at)), 1) = 'Z';
```

## Q12. Experiment: how many night orders per assigned user did the free-delivery group and the control group place since launch, and what is the % lift?

**Answer:**

| Experiment group | Assigned users | Night delivered orders | Night orders per assigned user |
|---|---:|---:|---:|
| Free delivery | 21,098 | 15,754 | **0.7467** |
| Control | 20,902 | 13,589 | **0.6501** |

**Observed lift: +14.85%.**

Lift = (free-delivery orders per assigned user ÷ control orders per assigned user − 1) × 100.

```sql
WITH NightOrders AS (
    SELECT
        customer_id,
        COUNT(*) AS night_orders
    FROM dbo.vw_orders_clean
    WHERE is_test_clean = 0
      AND status_clean = 'DELIVERED'
      AND created_ist >= '2026-09-28T00:00:00'
      AND DATEPART(HOUR, created_ist) < 4
    GROUP BY customer_id
),
GroupResults AS (
    SELECT
        a.experiment_group,
        COUNT(DISTINCT a.customer_id) AS assigned_users,
        SUM(COALESCE(n.night_orders, 0)) AS night_orders,
        CAST(
            1.0 * SUM(COALESCE(n.night_orders, 0))
            / NULLIF(COUNT(DISTINCT a.customer_id), 0)
            AS DECIMAL(18,6)
        ) AS night_orders_per_assigned_user
    FROM dbo.experiment_assignment a
    LEFT JOIN NightOrders n
        ON n.customer_id = a.customer_id
    GROUP BY a.experiment_group
)
SELECT
    experiment_group,
    assigned_users,
    night_orders,
    CAST(night_orders_per_assigned_user AS DECIMAL(10,4))
        AS night_orders_per_assigned_user,
    CAST(
        100.0 * (
            MAX(CASE WHEN experiment_group = 'free_delivery'
                     THEN night_orders_per_assigned_user END) OVER ()
            / NULLIF(
                MAX(CASE WHEN experiment_group = 'control'
                         THEN night_orders_per_assigned_user END) OVER (),
                0
            ) - 1
        )
        AS DECIMAL(10,2)
    ) AS lift_pct
FROM GroupResults
ORDER BY CASE WHEN experiment_group = 'free_delivery' THEN 1 ELSE 2 END;
```

**Interpretation:** The free-delivery group placed 14.85% more night orders per assigned user than the control group in this observed comparison. This metric alone does not prove statistical significance or establish causation. The full experiment readout should also test conversion, frequency, AOV, contribution margin, randomisation balance, confidence intervals and weekly novelty effects.

---

## 4. Results summary

| Q | Business metric | Result |
|---:|---|---|
| 1 | Clean delivered orders, all 16 weeks | **316,981** |
| 2 | Highest city net GMV | **Bengaluru — ₹32,123,771.74** |
| 3 | Night share of delivered orders since launch | **16.89%** |
| 4 | Night / Day AOV | **₹475.08 / ₹575.30** |
| 5 | Night / Day on-time % | **80.31% / 66.58%** |
| 6 | Night / Day contribution margin per order | **-₹25.62 / ₹94.88** |
| 7 | Most negative city night contribution margin | **Hyderabad — -₹56.49/order** |
| 8 | Night repeat rate | **85.72%** |
| 9 | Night / Day refund rate | **2.72% / 1.81%** |
| 10 | Duplicate rows removed | **3,702** |
| 11 | Raw UTC-stamped rows | **102,224** |
| 12 | Free-delivery vs control night orders per assigned user | **0.7467 vs 0.6501; +14.85% lift** |

## 5. Notes before submission

- Verify the imported SQL table and column names. If your SQL Server import gave the tables different names or data types, update the references accordingly.
- Run the shared view setup first, then run each question query separately.
- The city normalization step is important: leaving `Bombay`, `BLR`, or `Hyd` as separate cities would produce incorrect city rankings and city-level margin comparisons.
- The experiment result above is the descriptive night-order-per-assigned-user lift only. It is not a substitute for the full M4 experiment analysis required in the project brief.
- Do not publish private customer-level data in the public repository. Keep the raw dataset out of GitHub unless its licence and the project instructions explicitly permit public redistribution.
