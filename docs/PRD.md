# Product requirements | Variant

Status: implemented prototype; future releases are proposals.

## Objective
When an experiment ends, evaluate the evidence, meaningful lift and adverse events together so I can make a defensible recommendation.

## Functional scope and acceptance criteria
| Priority | User story | Acceptance criteria |
|---|---|---|
| P0 | As the target user, I want to edit exposed visitors, conversions and adverse events per arm. | Impossible counts are rejected before calculations. |
| P0 | As the target user, I want to calculate two-sided pooled z-test, unpooled approximate confidence interval and absolute/relative lift. | Sparse cells produce an inconclusive result instead of an unsupported normal approximation. |
| P0 | As the target user, I want to set alpha, minimum meaningful absolute lift and observed guardrail cap; review a decision recommendation. | A breached observed guardrail blocks a ship recommendation even with positive conversion. |
| P0 | As the target user, I want to estimate per-arm sample size from baseline, absolute MDE and power; export experiment results. | Sample size increases when the absolute detectable difference decreases. |

## Nonfunctional requirements
- Browser-based, no account or server-side storage needed; use sample data on first load.
- Validate inputs, surface actionable errors and preserve meaning of undefined metrics.
- Keyboard-accessible native form controls; responsive tables and readable labels.
- No real customer identifiers or credentials required for demonstration.

## Out of scope
Production authentication, shared workspaces, integrations, live ingestion and guarantees of production-scale performance.

## Launch gate
Core calculation tests green; sample workflow and invalid input reviewed; metric semantics documented. Production rollout requires research, accessibility assessment, security review and real-data validation.
