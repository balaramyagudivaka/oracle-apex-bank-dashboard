# Oracle APEX Bank Marketing Dashboard

A small Oracle APEX app built on 5,000 rows of the UCI Bank Marketing dataset.

## What I built
- Loaded a CSV into an Oracle Database table (`BANK_SAMPLE`) using APEX
- Generated an APEX application with report and form pages
- Added a bar chart page: term-deposit subscriptions by job type
- Wrote Oracle SQL in SQL Workshop to compare subscription counts and rates

## Key SQL
```sql above SELECT job,
SELECT job,
       COUNT(*) AS clients,
       ROUND(AVG(CASE WHEN y = 'yes' THEN 1 ELSE 0 END) * 100, 1) AS pct_subscribed
FROM bank_sample
GROUP BY job
ORDER BY pct_subscribed DESC;
```

## Finding
Blue-collar clients had the most subscriptions by count, but students had the
highest subscription rate (6.1%), showing why counts and rates should be read together.

![Chart](chart.png)
![SQL results](sql-results.png)

Tools: Oracle APEX 26.2, Oracle Database, SQL
