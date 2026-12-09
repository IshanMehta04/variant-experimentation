# Variant — Product case study

## Context and opportunity
Teams often confuse statistical significance with a decision to ship, or overlook harmful secondary outcomes.

**Target user:** Growth PM and experiment analyst deciding whether to roll out a feature.

**Job to be done:** When an experiment ends, evaluate the evidence, meaningful lift and adverse events together so I can make a defensible recommendation.

## Solution and tradeoffs
- Edit exposed visitors, conversions and adverse events per arm.
- Calculate two-sided pooled z-test, unpooled approximate confidence interval and absolute/relative lift.
- Set alpha, minimum meaningful absolute lift and observed guardrail cap; review a decision recommendation.
- Estimate per-arm sample size from baseline, absolute MDE and power; export experiment results.

**Key decision:** Recommend shipping only if the statistical threshold is met, the lower approximate interval clears meaningful lift, and the observed guardrail is within its cap. Human review must still verify randomization, exposure, missing data and stopping rules.

## Evaluation
Prototype evaluation: hand-check published formulas with controlled fixtures, then test five decision scenarios. Target: no ship recommendations on sparse or guardrail-breaching scenarios (fixture tested; usability target not measured).

## Limitations and iteration
Independent binary observations and fixed horizon assumed; normal approximations fail for sparse counts; observed guardrail is descriptive; no sequential testing or multiple comparison correction.

Next: sample-ratio mismatch and experiment design checklist; then robust intervals, guardrail inference and multiple testing controls; later event-level attribution.

The prototype demonstrates the workflow on synthetic inputs; results do not represent actual business impact. See [requirements](PRD.md) for acceptance and [metrics](METRICS.md) for measurement.
