# AI reliability and evaluation

When should an AI system act on its own, check its evidence, or ask a person for help?

## Two ways to start

**[CalibRoute](https://github.com/Garyouki/calibroute)** · How much human review does a confidence threshold save, and how many errors get through?

Compare two thresholds on labeled predictions, then check the selected threshold on held-out data. Start with the [Inspect AI walkthrough](https://github.com/Garyouki/calibroute/blob/main/docs/inspect.md) or see how the [Gil replication study](https://github.com/iyulab/gil-replication) tested CalibRoute when the rules for assigning labels changed.

**[Healthcare Escalation Bench](https://github.com/Garyouki/healthcare-escalation-bench)** · When new information arrives, should an agent answer, ask, abstain, or escalate?

Compare decisions across controlled variations of a synthetic healthcare conversation. The [EvalScope guide](https://github.com/modelscope/evalscope/blob/main/docs/en/benchmarks/healthcare_escalation_bench.md) shows how to run the benchmark. The reference decisions follow a research policy and have no clinical validation.

## Testing agent behavior

| Question | Tool |
| --- | --- |
| Did the agent write a temporary preference to long-term memory? | [Memory Decision Eval](https://github.com/Garyouki/memory-decision-eval) compares declared decisions with recorded tool calls. |
| If the underlying state changed after the agent read it, can the action still proceed? | [ShiftGuard](https://github.com/Garyouki/shiftguard) simulates state changes and tests which actions a guard allows or blocks. |
