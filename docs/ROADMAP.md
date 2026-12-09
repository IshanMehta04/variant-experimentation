# Roadmap | Variant

| Horizon | Objective | Exit criteria |
|---|---|---|
| Now (prototype) | When an experiment ends, evaluate the evidence, meaningful lift and adverse events together so I can make a defensible recommendation. | Core workflow implemented; valid example and tests available |
| Next (proposed) | Resolve largest correctness and workflow gaps | Validate needs and data quality; prioritize with reach, impact, confidence and effort |
| Later (proposed) | Expand to team workflows and integrations | Privacy, security and scale requirements met; evidence of repeat use |

Next: sample-ratio mismatch and experiment design checklist; then robust intervals, guardrail inference and multiple testing controls; later event-level attribution.

## Scope choices
Recommend shipping only if the statistical threshold is met, the lower approximate interval clears meaningful lift, and the observed guardrail is within its cap. Human review must still verify randomization, exposure, missing data and stopping rules.

Review milestones with product, engineering and design after discovery; no date or capacity commitment is implied. Escalate correctness and data risk above feature expansion.
