# QA & release checklist | Variant

## Automated tests
Run `npm test` from repository root (Node 18+). Tests exercise pure calculation and validation functions in `core.mjs`.

## Manual acceptance scenarios
1. **Scenario:** Edit exposed visitors, conversions and adverse events per arm.
   - Expected: Impossible counts are rejected before calculations.
2. **Scenario:** Calculate two-sided pooled z-test, unpooled approximate confidence interval and absolute/relative lift.
   - Expected: Sparse cells produce an inconclusive result instead of an unsupported normal approximation.
3. **Scenario:** Set alpha, minimum meaningful absolute lift and observed guardrail cap; review a decision recommendation.
   - Expected: A breached observed guardrail blocks a ship recommendation even with positive conversion.
4. **Scenario:** Estimate per-arm sample size from baseline, absolute MDE and power; export experiment results.
   - Expected: Sample size increases when the absolute detectable difference decreases.
5. Serve the app locally, reload the sample, check no console errors, and confirm CSV headers and values.
6. Import a malformed JSON file, then a valid one; verify recovery and no silent corruption.
7. Check keyboard navigation, labels, narrow viewport and contrast.

## Release risks
Independent binary observations and fixed horizon assumed; normal approximations fail for sparse counts; observed guardrail is descriptive; no sequential testing or multiple comparison correction.

Automated fixture coverage is not a substitute for a real-data audit, user acceptance testing or browser accessibility review. Manual checks are listed as a test plan rather than claims of completed testing.
