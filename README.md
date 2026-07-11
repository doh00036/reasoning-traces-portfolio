# reasoning-traces-portfolio

This repository is a focused work sample for a Machine Learning Engineer role involving structured reasoning-trace authoring and evaluation of AI tool-use logic. It contains six increasingly complex trace examples that demonstrate task decomposition, justified tool selection, explicit intermediate work, independent verification, and calibrated conclusions. It also includes three flaw-analysis examples that isolate common reasoning failures and a short methodology note describing the standards used throughout. The intent is to show both production-quality trace writing and the ability to diagnose subtle reasoning defects.

## Contents

| Path | Description |
| --- | --- |
| [README.md](README.md) | Repository overview and navigation |
| [methodology.md](methodology.md) | Standards for tool justification, checking, and conclusion discipline |
| [traces/01-simple-computation.md](traces/01-simple-computation.md) | Pure computation with no tool use |
| [traces/02-single-tool-lookup.md](traces/02-single-tool-lookup.md) | Single-tool retrieval task |
| [traces/03-multi-tool-sequential.md](traces/03-multi-tool-sequential.md) | Sequential multi-tool task with dependency between steps |
| [traces/04-clarification-required.md](traces/04-clarification-required.md) | Case where the correct first move is to ask a clarifying question |
| [traces/05-tool-choice-tradeoff.md](traces/05-tool-choice-tradeoff.md) | Case where an obvious-seeming tool choice is incorrect |
| [traces/06-ambiguous-scope.md](traces/06-ambiguous-scope.md) | Case with genuine scope ambiguity that must be resolved explicitly |
| [flaw-analysis/flawed-trace-01.md](flaw-analysis/flawed-trace-01.md) | Planted flaw: wrong tool choice |
| [flaw-analysis/flawed-trace-02.md](flaw-analysis/flawed-trace-02.md) | Planted flaw: logical leap between steps |
| [flaw-analysis/flawed-trace-03.md](flaw-analysis/flawed-trace-03.md) | Planted flaw: unsupported overconfident conclusion |
