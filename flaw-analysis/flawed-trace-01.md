# Flawed Trace 01

## Task Prompt

How many customer-visible API failures yesterday were caused by rate limiting?

## Trace

### Step 1: Understand

The task asks for a count of failures caused by rate limiting on 2026-07-09.

### Step 2: Plan

Use raw API logs because HTTP `429` means rate limited.

### Step 3: Act

```sql
SELECT COUNT(*) AS count_429
FROM api_logs
WHERE event_date = '2026-07-09'
  AND status_code = 429;
```

Result:

```text
count_429 = 611
```

### Step 4: Check

Spot-check three raw log rows and confirm they all have status `429`.

### Step 5: Conclude

There were 611 customer-visible API failures caused by rate limiting yesterday.

## Diagnosis

**Flaw location:** Step 2  
**Flaw type:** Wrong tool choice

The trace selects raw logs as the primary source even though the question is about *customer-visible failures*, not transport-level rate-limit events. A `429` log entry is not equivalent to a final user-visible failed request because retries, batching, and client-side recovery can absorb many such events. The fix is to choose a request-outcome or incident-metrics source that records one row per resolved customer request and includes an explicit field for root cause and user-visible failure status.
