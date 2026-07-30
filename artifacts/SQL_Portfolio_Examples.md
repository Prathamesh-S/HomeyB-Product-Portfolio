# SQL Analysis Examples

These are portfolio examples for a hypothetical product-events table. They demonstrate analysis methods; they are not queries against production HomeyB data.

Assumed table: `events(user_id, event_name, event_time, session_id, error_code, area_bucket)`.

## Daily activation funnel

```sql
SELECT
  CAST(event_time AS DATE) AS event_date,
  COUNT(DISTINCT CASE WHEN event_name = 'app_open' THEN user_id END) AS opened,
  COUNT(DISTINCT CASE WHEN event_name = 'presence_confirmed' THEN user_id END) AS presence_confirmed,
  COUNT(DISTINCT CASE WHEN event_name = 'local_action_created' THEN user_id END) AS acted
FROM events
GROUP BY CAST(event_time AS DATE)
ORDER BY event_date;
```

## Publishing failures by reason

```sql
SELECT
  COALESCE(error_code, 'unknown') AS failure_reason,
  COUNT(*) AS failures,
  COUNT(DISTINCT user_id) AS affected_users
FROM events
WHERE event_name = 'highlight_publish_failed'
GROUP BY COALESCE(error_code, 'unknown')
ORDER BY failures DESC;
```

## Seven-day activated-user return

```sql
WITH activated AS (
  SELECT user_id, MIN(CAST(event_time AS DATE)) AS activation_date
  FROM events
  WHERE event_name = 'useful_local_interaction'
  GROUP BY user_id
)
SELECT
  a.activation_date,
  COUNT(*) AS activated_users,
  COUNT(DISTINCT CASE
    WHEN CAST(e.event_time AS DATE) = a.activation_date + INTERVAL '7' DAY
    THEN a.user_id END) AS returned_day_7
FROM activated a
LEFT JOIN events e ON e.user_id = a.user_id
GROUP BY a.activation_date
ORDER BY a.activation_date;
```

Adapt interval/date syntax to the target database. In an interview, explain data quality checks, event deduplication, timezone, late events, bot/internal-user exclusion, and denominator choice.

