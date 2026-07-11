# Flawed Trace 02

## Task Prompt

A customer asks whether order `ORD-31852` will arrive before Friday, 2026-07-17.

## Trace

### Step 1: Understand

The task is to determine whether the order will arrive before 2026-07-17.

### Step 2: Plan

Retrieve the order, then retrieve the carrier status.

### Step 3: Act

```json
orders.get_order({
  "order_id": "ORD-31852"
})
```

Return:

```json
{
  "shipment": {
    "tracking_number": "PS449201885US"
  }
}
```

```json
carrier.track_package({
  "tracking_number": "PS449201885US"
})
```

Return:

```json
{
  "current_scan": {
    "city": "Columbus, OH"
  }
}
```

### Step 4: Check

The package is in transit, so it is moving toward the customer.

### Step 5: Conclude

The order will arrive before Friday, 2026-07-17.

## Diagnosis

**Flaw location:** Step 5  
**Flaw type:** Logical leap between steps

The trace never retrieves or computes an ETA, scheduled delivery date, or service-level commitment. Knowing only the current city does not support a claim about whether the package will arrive before a specific future date. The fix is to retrieve a carrier-provided delivery estimate or another time-based shipment field, then compare that explicit date against 2026-07-17 before concluding anything about timeliness.
