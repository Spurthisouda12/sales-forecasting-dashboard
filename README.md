# Sales Forecasting & Business Performance Dashboard

A data analyst project analysing **100,000+ sales transactions** to track business performance, spot trends and compare forecast sales against actual results.

## Tools & Skills
- **SQL** — data extraction, cleaning, aggregation and time-based analysis
- **Python (pandas, NumPy)** — data preparation, exploratory analysis and forecasting
- **Power BI** — interactive dashboard and reporting
- **DAX** — year-on-year (YoY) growth, rolling averages, cumulative totals and forecast vs actual measures

## Project Overview
- Cleaned and modelled 100,000+ transaction records for analysis
- Built measures for total sales, orders, average order value and growth rates
- Compared forecast vs actual performance by month, region, product category and segment
- Used rolling averages and YoY comparisons to smooth seasonality and highlight underlying trends

## Dashboard Highlights
- KPI cards: total sales, profit, orders and YoY growth
- Forecast vs actual trend with variance highlighting
- Sales by region, category and top products
- Monthly and quarterly performance with drill-down filters

## Key Insights
- Seasonal peaks drive a large share of annual revenue, so inventory and staffing should be planned ahead of peak periods
- A small set of categories and regions contribute most of the growth, while underperforming segments drag on overall margin
- Forecast accuracy improves when rolling trends and YoY seasonality are combined rather than relying on a single month

## Example DAX Measures
```dax
Total Sales = SUM(Sales[SalesAmount])

Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))

YoY Growth % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])

Rolling 3M Sales =
CALCULATE(
    [Total Sales],
    DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -3, MONTH)
)

Forecast Variance % =
DIVIDE([Total Sales] - [Forecast Sales], [Forecast Sales])
```

## Example SQL
```sql
SELECT
    DATE_TRUNC('month', order_date) AS month,
    region,
    category,
    COUNT(*) AS orders,
    SUM(sales_amount) AS total_sales,
    AVG(sales_amount) AS avg_order_value
FROM sales_transactions
GROUP BY month, region, category
ORDER BY month, total_sales DESC;
```

## Author
Souda Spurthi — Data Analyst
