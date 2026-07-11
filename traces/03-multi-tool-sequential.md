# Trace 03: Sequential Multi-Tool Task

## Task Prompt

A customer asks whether order `ORD-31852` will arrive before Friday, 2026-07-17. Determine the package's current city and the scheduled delivery date.

## Step 1: Understand

**Given**
- Order ID: `ORD-31852`
- Deadline for comparison: Friday, `2026-07-17`
- Requested outputs: current package city and scheduled delivery date, plus whether delivery is before the deadline

**Missing**
- Shipment tracking number is not given directly
- Current package location is not given
- Scheduled delivery date is not given

The task is sequential because the tracking lookup depends on retrieving the shipment attached to the order first.

## Step 2: Plan

Use two tools in sequence.

**First tool**
- `orders.get_order(order_id="ORD-31852")`

**Why first**
- The order system is the source of record for which shipment belongs to the order

**Why not skip to tracking**
- A carrier tracking tool needs a tracking number; using only the order ID would fail or require guesswork

**Second tool**
- `carrier.track_package(tracking_number=...)`

**Why second**
- The carrier system is authoritative for in-transit location and scheduled delivery

**Why not use only the order system**
- Order pages often cache shipment summaries and may lag behind the carrier feed

## Step 3: Act

First call:

```json
orders.get_order({
  "order_id": "ORD-31852"
})
```

Returned order data:

```json
{
  "order_id": "ORD-31852",
  "status": "Shipped",
  "shipment": {
    "carrier": "ParcelSwift",
    "tracking_number": "PS449201885US"
  }
}
```

Intermediate value extracted:

```text
tracking_number = PS449201885US
```

Second call:

```json
carrier.track_package({
  "tracking_number": "PS449201885US"
})
```

Returned tracking data:

```json
{
  "tracking_number": "PS449201885US",
  "current_scan": {
    "city": "Columbus, OH",
    "timestamp": "2026-07-10T11:24:00-04:00"
  },
  "scheduled_delivery_date": "2026-07-15"
}
```

Compare scheduled date to deadline:

```text
scheduled_delivery_date = 2026-07-15
deadline = 2026-07-17
2026-07-15 < 2026-07-17 -> yes, scheduled before Friday
```

## Step 4: Check

Use an independent customer-facing shipment summary endpoint to verify the delivery date without relying on the raw carrier event payload.

```json
orders.get_shipment_summary({
  "order_id": "ORD-31852"
})
```

Returned summary:

```json
{
  "order_id": "ORD-31852",
  "tracking_number": "PS449201885US",
  "eta_date": "2026-07-15"
}
```

The independently derived ETA matches the carrier's scheduled delivery date.

## Step 5: Conclude

Order `ORD-31852` is currently in **Columbus, OH**, and the scheduled delivery date is **2026-07-15**. Based on that scheduled date, it is **expected to arrive before Friday, 2026-07-17**. This conclusion is stated as a schedule-based expectation, not a guarantee, because the data retrieved is a scheduled delivery date.
