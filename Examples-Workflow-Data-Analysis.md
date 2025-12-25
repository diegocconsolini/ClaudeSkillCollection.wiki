# Workflow - Data Analysis Session

Optimized setup for data analysis and exploration.

---

## Session Setup

### Prerequisites

```bash
# Ensure database MCP is configured
claude mcp list | grep -E "(postgres|sqlite|bigquery)"
```

### CLAUDE.md Additions

```markdown
## Data Analysis Guidelines

### Query Practices
- Use CTEs for complex queries
- Add LIMIT to exploratory queries
- Include ORDER BY for reproducibility
- Use meaningful aliases

### Output Format
- Format numbers with appropriate precision
- Include units where applicable
- Add context to results

### Performance
- Check EXPLAIN for slow queries
- Use indexes when filtering
- Avoid SELECT * in production
```

---

## Analysis Prompts

### Exploratory Analysis

```
I need to analyze the sales data:
1. Show me the table schema
2. What's the date range of data?
3. How many records per month?
4. What are the key metrics to track?
```

### Statistical Summary

```
Give me a statistical summary of the orders table:
- Record count
- Revenue totals (min, max, avg, median)
- Distribution by status
- Trends over time
```

### Trend Analysis

```
Analyze user signups over the last 12 months:
1. Monthly totals
2. Growth rate
3. Seasonality patterns
4. Anomalies
```

### Cohort Analysis

```
Create a cohort analysis for user retention:
- Group users by signup month
- Track monthly active status
- Calculate retention rates
- Visualize the cohort matrix
```

---

## Common Analysis Patterns

### Top N Analysis

```
What are the top 10 products by:
1. Revenue
2. Units sold
3. Profit margin
Include month-over-month comparison.
```

### Segmentation

```
Segment customers by:
1. Purchase frequency
2. Average order value
3. Recency of last purchase

Create RFM (Recency, Frequency, Monetary) segments.
```

### Funnel Analysis

```
Analyze the signup funnel:
1. Landing page visits
2. Signup form started
3. Email verified
4. First purchase

Calculate conversion rates at each step.
```

### Anomaly Detection

```
Find anomalies in transaction data:
- Unusually large transactions
- Suspicious patterns
- Outliers in timing
Flag anything that needs review.
```

---

## Query Templates

### Time Series

```sql
-- Monthly metrics with growth
WITH monthly AS (
  SELECT
    DATE_TRUNC('month', created_at) as month,
    COUNT(*) as count,
    SUM(amount) as total
  FROM orders
  GROUP BY 1
)
SELECT
  month,
  count,
  total,
  LAG(total) OVER (ORDER BY month) as prev_total,
  ROUND((total - LAG(total) OVER (ORDER BY month)) /
        LAG(total) OVER (ORDER BY month) * 100, 2) as growth_pct
FROM monthly
ORDER BY month;
```

### Distribution

```sql
-- Value distribution buckets
SELECT
  CASE
    WHEN amount < 50 THEN 'Small (<$50)'
    WHEN amount < 200 THEN 'Medium ($50-$200)'
    ELSE 'Large (>$200)'
  END as bucket,
  COUNT(*) as count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) as percentage
FROM orders
GROUP BY 1
ORDER BY MIN(amount);
```

### Rolling Averages

```sql
-- 7-day rolling average
SELECT
  date,
  daily_value,
  AVG(daily_value) OVER (
    ORDER BY date
    ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
  ) as rolling_7d_avg
FROM daily_metrics
ORDER BY date;
```

---

## Using Database MCP

### Schema Exploration

```
What tables are in the database?
For the users table, show me:
- Column names and types
- Primary/foreign keys
- Indexes
```

### Data Quality Check

```
Check data quality in the orders table:
1. Null values per column
2. Duplicate records
3. Invalid foreign keys
4. Date range issues
```

### Quick Stats

```
Give me quick stats on the products table:
- Total records
- Price range
- Category distribution
- Created date range
```

---

## Output Formatting

### Tables

```
Format this as a clean table:
- Right-align numbers
- Use currency format for money
- Add totals row
```

### Summaries

```
Provide an executive summary:
- Key metric changes
- Notable trends
- Action items
Keep it under 5 bullet points.
```

### Markdown Reports

```
Create a markdown report with:
1. Executive summary
2. Key metrics table
3. Trend analysis
4. Recommendations
```

---

## Example Session

```
User: Analyze our churn rate over the last quarter

Claude: I'll analyze churn. Let me first check the data...

[Queries database]

## Q4 Churn Analysis

### Summary
- Monthly Churn Rate: 4.2% (up from 3.8% in Q3)
- Total Churned Users: 847
- Revenue Impact: $42,350/month

### By Month
| Month    | Users | Churned | Rate  |
|----------|-------|---------|-------|
| October  | 6,421 | 251     | 3.9%  |
| November | 6,892 | 284     | 4.1%  |
| December | 7,103 | 312     | 4.4%  |

### Top Churn Reasons
1. Price (34%)
2. Competitor (28%)
3. No longer needed (22%)
4. Technical issues (16%)

### Recommendations
1. Review pricing tiers for at-risk segments
2. Improve onboarding for users churning early
3. Address top technical complaints

Want me to dig deeper into any segment?
```

---

## Tips

1. **Start with schema** - Understand the data first
2. **Limit exploratory queries** - Use LIMIT 100 initially
3. **Iterate** - Build complex queries step by step
4. **Validate** - Sanity check your results
5. **Document** - Keep notes on findings

---

## See Also

- [Database MCP Setup](Examples-MCP-Database) - Database configuration
- [Code Review Workflow](Examples-Workflow-Code-Review) - Code reviews
- [Debugging Workflow](Examples-Workflow-Debugging) - Debug sessions
