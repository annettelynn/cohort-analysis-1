# Cohort Analysis on Retention Rate (12 months)

This repository contains a cohort analysis to evaluate customer retention rates based on transaction data from the `EcomSales, Product, Region, Customer` tables. The analysis tracks customers' first purchase dates and calculates their retention over time using monthly intervals.

## Methodology

The cohort analysis was performed in the following steps using SQL queries:

### Step 1: Summarise Customer Transactions
Extract unique customer IDs and their transaction dates.
```sql
SELECT DISTINCT  
    CustomerID
    , OrderDate
FROM dbo.EcomSales es
```

### Step 2: Identify First Transaction Date
Determine the first transaction date for each customer using a window function.
```sql
SELECT DISTINCT   
    CustomerID
    , OrderDate
    , MIN(OrderDate) OVER(
        PARTITION BY CustomerID
    ) AS "First_OrderDate"
FROM dbo.EcomSales es
```

### Step 3: Define Calculation Unit
The "Return Period" is calculated using months as the unit, determined by the `DATEDIFF(MONTH, ...)` function.

### Step 4: Calculate Return Period
Computed the difference in months between the first transaction date and subsequent orders using `DATEDIFF`
```sql
WITH customer_cte AS
(SELECT DISTINCT   
    CustomerID
    , OrderDate
    , MIN(OrderDate) OVER(
        PARTITION BY CustomerID
    ) AS "First_OrderDate"
FROM dbo.EcomSales es
)
SELECT 
    *
    , DATEDIFF(MONTH, First_OrderDate, OrderDate) AS "Retention_MonthDiff"
FROM customer_cte
ORDER BY OrderDate DESC
```

### Step 5: Calculate Cohort
Grouped customers by their first order month `First_OrderMonth` and counted distinct customers returning at each month interval (0 to 12 months) for the year 2020.

```sql
WITH customer_cte AS
(SELECT DISTINCT   
    CustomerID
    , OrderDate
    , MIN(OrderDate) OVER(
        PARTITION BY CustomerID
    ) AS "First_OrderDate"
FROM dbo.EcomSales es)
, pre_cohort_cte AS
(SELECT 
    *
    , FORMAT(First_OrderDate , 'yyyy-MM') AS "First_OrderMonth"
    , DATEDIFF(MONTH, First_OrderDate, OrderDate) AS "Retention_MonthDiff"
FROM customer_cte
WHERE First_OrderDate BETWEEN '2020-01-01' AND '2020-12-31'
)
SELECT 
    First_OrderMonth
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "0"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 1 THEN CustomerID END) AS "1"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 2 THEN CustomerID END) AS "2"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 3 THEN CustomerID END) AS "3"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 4 THEN CustomerID END) AS "4"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 5 THEN CustomerID END) AS "5"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 6 THEN CustomerID END) AS "6"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 7 THEN CustomerID END) AS "7"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 8 THEN CustomerID END) AS "8"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 9 THEN CustomerID END) AS "9"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 10 THEN CustomerID END) AS "10"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 11 THEN CustomerID END) AS "11"
    , COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 12 THEN CustomerID END) AS "12"	
FROM pre_cohort_cte
WHERE Retention_MonthDiff <= 12
GROUP BY First_OrderMonth
```

### Step 6: Calculate Retention Rate
Calculated the retention rate as a percentage of customers returning each month relative to the initial cohort size (month 0)
```sql
WITH customer_cte AS
(SELECT DISTINCT   
    CustomerID
    , OrderDate
    , MIN(OrderDate) OVER(
        PARTITION BY CustomerID
    ) AS "First_OrderDate"
FROM dbo.EcomSales es)
, pre_cohort_cte AS
(SELECT 
    *
    , FORMAT(First_OrderDate , 'yyyy-MM') AS "First_OrderMonth"
    , DATEDIFF(MONTH, First_OrderDate, OrderDate) AS "Retention_MonthDiff"
FROM customer_cte
WHERE First_OrderDate BETWEEN '2020-01-01' AND '2020-12-31'
)
SELECT 
    First_OrderMonth
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "0"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 1 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "1"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 2 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "2"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 3 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "3"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 4 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "4"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 5 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "5"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 6 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "6"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 7 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "7"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 8 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "8"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 9 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "9"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 10 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "10"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 11 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "11"
    , 100.00 * COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 12 THEN CustomerID END)
        / COUNT(DISTINCT CASE WHEN Retention_MonthDiff = 0 THEN CustomerID END) AS "12"	
FROM pre_cohort_cte
WHERE Retention_MonthDiff <= 12
GROUP BY First_OrderMonth
```

## Outcome
The analysis resulted in a retention rate table showing the percentage of customers returning each month after their first purchase. The visual representation of this data is available here. The cohort is limited to customers with their first transaction between January 1, 2020, and December 31, 2020. Retention is tracked up to 12 months, with rates calculated relative to the initial cohort size.

