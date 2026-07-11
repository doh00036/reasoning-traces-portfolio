# Trace 04: Clarification Required Before Acting

## Task Prompt

Book a meeting with Jordan next Tuesday afternoon.

## Step 1: Understand

**Given**
- Action requested: book a meeting
- Person: Jordan
- Time window: next Tuesday afternoon

**Missing**
- Which Jordan: multiple possible contacts may exist
- Time zone: "afternoon" depends on locale
- Duration: not specified
- Meeting medium: in-person or video not specified

These missing fields are not minor. Any calendar action taken now would risk scheduling the wrong person, at the wrong time, or for the wrong length.

## Step 2: Plan

The correct first move is to ask a clarifying question rather than call a calendar tool.

**Why not use the calendar tool immediately**
- `calendar.find_person("Jordan")` may return multiple matches and selecting one without confirmation would be an unsupported assumption
- `calendar.create_event(...)` would require duration and time zone decisions that the prompt does not provide

**Chosen action**
- Ask a compact clarification that resolves identity and scheduling parameters in one step

## Step 3: Act

Clarifying question to the user:

```text
Which Jordan do you mean, what duration should I use, and should "next Tuesday afternoon" be interpreted in your time zone?
```

No booking tool is called yet because the necessary inputs are incomplete.

## Step 4: Check

Verify that the clarification is necessary by enumerating the materially different valid actions that remain possible without it:

```text
Identity ambiguity:
- Jordan Kim
- Jordan Lee

Time ambiguity:
- 13:00 local
- 15:30 local

Duration ambiguity:
- 30 minutes
- 60 minutes
```

At minimum, these combinations already produce `2 * 2 * 2 = 8` distinct valid bookings. That confirms the ambiguity is operational, not cosmetic.

## Step 5: Conclude

The correct response is to **ask for clarification before taking any calendar action**. The prompt does not contain enough information to book the meeting reliably, and proceeding without resolving identity, duration, and time-zone interpretation would be unjustified.
