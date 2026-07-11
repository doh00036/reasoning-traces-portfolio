# Trace 05: Tool-Choice Tradeoff

## Task Prompt

How many customer-visible API failures yesterday were caused by rate limiting?

## Step 1: Understand

**Given**
- Need a count of customer-visible API failures
- Causal filter: failures caused by rate limiting
- Time window: yesterday

**Missing**
- The count itself
- The definition must exclude internal retries that never surfaced to customers

The obvious but potentially wrong approach is to query raw logs for HTTP `429` responses. That would overcount because a single customer request may produce multiple retry attempts, and some `429` events may be absorbed before becoming customer-visible failures.

## Step 2: Plan

Use the structured request-outcome analytics table instead of raw logs.

**Chosen tool**
- `warehouse.query(sql=...)` against the `request_outcomes` table

**Why this tool**
- The table records one row per user request after retry resolution
- It includes both `customer_visible_failure` and `root_cause` fields, matching the exact question

**Why not the obvious alternative**
- `logs.search(status=429, date=yesterday)` counts transport-level events, not final customer-visible request outcomes
- Raw logs are useful for investigation but are the wrong primary source for this metric

## Step 3: Act

Query:

```sql
SELECT
  COUNT(*) AS visible_rate_limit_failures
FROM request_outcomes
WHERE event_date = '2026-07-09'
  AND customer_visible_failure = TRUE
  AND root_cause = 'rate_limit';
```

Returned result:

```text
visible_rate_limit_failures = 184
```

For contrast, the tempting but incorrect raw-log query would have been:

```sql
SELECT COUNT(*) FROM api_logs
WHERE event_date = '2026-07-09'
  AND status_code = 429;
```

Suppose that raw log count is:

```text
429_log_events = 611
```

That difference is expected because multiple `429` events can collapse into one eventual request outcome, and many do not become customer-visible failures.

## Step 4: Check

Use an independent aggregation path from the incident metrics dashboard that groups final request outcomes by cause.

```json
incident_metrics.get_daily_breakdown({
  "date": "2026-07-09",
  "dimension": "root_cause",
  "filter": {
    "customer_visible_failure": true
  }
})
```

Returned breakdown excerpt:

```json
{
  "rate_limit": 184,
  "upstream_timeout": 73,
  "validation_error": 29
}
```

The dashboard's independently maintained aggregation matches the warehouse query.

## Step 5: Conclude

There were **184 customer-visible API failures caused by rate limiting on 2026-07-09**. The answer is based on final request outcomes rather than raw `429` log events, which would overcount the metric asked for.
