# Trace 06: Ambiguous Scope That Must Be Resolved Explicitly

## Task Prompt

Which team had the biggest improvement this quarter?

## Step 1: Understand

**Given**
- Need to identify a team
- Comparison target: "biggest improvement"
- Time scope: this quarter

**Missing**
- Improvement in what metric: revenue, latency, defect rate, customer satisfaction, or something else
- Improvement measure: absolute change, percentage change, or rank shift
- Team universe: all teams or only product teams

This is a genuine scope ambiguity, not a formatting issue. Different reasonable definitions can produce different winners.

## Step 2: Plan

Resolve the ambiguity explicitly before answering. Unlike the previous clarification case, this task can demonstrate the ambiguity concretely by evaluating multiple plausible definitions against the same data.

**Chosen approach**
- State the ambiguity
- Compute results under two defensible definitions using the same quarterly metrics source
- Conclude that no single answer is valid until the definition is fixed

**Why not select one interpretation silently**
- That would convert an underspecified question into a hidden assumption, making the answer brittle and non-auditable

## Step 3: Act

Assume the quarterly metrics table contains:

```text
Team    Q1 defect_rate   Q2 defect_rate   Q1 CSAT   Q2 CSAT
Alpha   4.8%             2.4%             88        90
Beta    3.0%             2.1%             81        89
Gamma   5.5%             4.0%             84        86
```

Compute improvement under Definition A: largest absolute reduction in defect rate.

```text
Alpha: 4.8 - 2.4 = 2.4 percentage points improvement
Beta:  3.0 - 2.1 = 0.9 percentage points improvement
Gamma: 5.5 - 4.0 = 1.5 percentage points improvement

Winner under Definition A = Alpha
```

Compute improvement under Definition B: largest increase in CSAT.

```text
Alpha: 90 - 88 = 2 points improvement
Beta:  89 - 81 = 8 points improvement
Gamma: 86 - 84 = 2 points improvement

Winner under Definition B = Beta
```

The same question yields different winners under two reasonable definitions.

## Step 4: Check

Use a second representation: rank the teams under each definition instead of only comparing raw deltas.

```text
Defect-rate improvement ranking:
1. Alpha (2.4)
2. Gamma (1.5)
3. Beta  (0.9)

CSAT improvement ranking:
1. Beta  (8)
2. Alpha (2)
3. Gamma (2)
```

The rank order changes across definitions, confirming the ambiguity materially affects the answer.

## Step 5: Conclude

The question cannot be answered with a single valid team name until **"improvement" is defined explicitly**. Under defect-rate reduction, the answer is **Alpha**; under CSAT increase, the answer is **Beta**. A production-quality response should therefore ask which metric and improvement definition to use before committing to one team.
