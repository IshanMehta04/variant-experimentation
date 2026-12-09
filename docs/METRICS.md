# Metrics & measurement | Variant

Primary: conversion difference (variant minus control). Secondary: relative lift, confidence interval and p-value. Guardrail: observed adverse event-rate difference, not a formal non-inferiority test.

## Data definitions
`data/sample.json` contains synthetic aggregate counts for control and variant, experiment parameters and planning inputs. Visitors must be positive integers; conversions and guardrail counts are integer subsets.

## Measurement plan
Instrument sample loaded, import accepted/rejected, analysis viewed and export completed if a production version is built. Use unique workspace/session identifiers rather than user names; event telemetry is not implemented in this local prototype. Establish baseline before setting targets. Report denominators and exclude unobservable periods.

## Decision and limitations
Recommend shipping only if the statistical threshold is met, the lower approximate interval clears meaningful lift, and the observed guardrail is within its cap. Human review must still verify randomization, exposure, missing data and stopping rules.

Independent binary observations and fixed horizon assumed; normal approximations fail for sparse counts; observed guardrail is descriptive; no sequential testing or multiple comparison correction.
