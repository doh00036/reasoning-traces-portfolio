# Methodology

The traces in this repository use a five-step structure: Understand, Plan, Act, Check, Conclude. The goal is not to expose private chain-of-thought style speculation, but to present an auditable reasoning record showing what information was available, what was missing, why a particular action was chosen, and what evidence supports the final answer.

Tool choice must be justified comparatively, not merely stated. A strong trace explains why the selected tool matches the task constraints and why plausible alternatives are weaker. Examples include choosing a structured metrics query over raw logs to avoid double-counting, or choosing a direct source-of-record lookup over a secondary summary view that may lag or omit fields.

The Check step must be genuinely independent. Reformatting the same calculation, rerunning the same query, or restating the prior logic is not an independent check. A valid check uses a different method, representation, or source: manual arithmetic after a formula-based computation, raw event sampling after an aggregate query, or a second system that derives the same answer through a different path.

Precision must not exceed what the evidence supports. If the source gives a rounded value, stale timestamp, partial window, or unresolved ambiguity, the conclusion must preserve that limitation. Good traces distinguish exact answers from bounded estimates and avoid implying certainty that was never obtained.

Unsupported claims in a conclusion are a serious flaw even when the final answer is accidentally correct. Reasoning quality is judged by whether each claim is traceable to prior evidence, not by outcome alone. In production evaluation settings, an unjustified claim can conceal brittle behavior, silent tool misuse, or fabricated evidence. A disciplined conclusion therefore states only what the preceding steps established and nothing more.
