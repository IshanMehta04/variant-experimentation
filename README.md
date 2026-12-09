# Variant | Experimentation

A working, dependency-free product portfolio prototype.

## Product problem
Teams often confuse statistical significance with a decision to ship, or overlook harmful secondary outcomes.

## What it does
- Edit exposed visitors, conversions and adverse events per arm.
- Calculate two-sided pooled z-test, unpooled approximate confidence interval and absolute/relative lift.
- Set alpha, minimum meaningful absolute lift and observed guardrail cap; review a decision recommendation.
- Estimate per-arm sample size from baseline, absolute MDE and power; export experiment results.

## Run locally

Use Node.js 18+ for tests and Python 3 for the local static server.

```bash
python -m http.server 8000
```

Open http://localhost:8000 in a browser. No API key, external service or package installation is required. To run automated checks:

```bash
npm test
```

## Data contract
`data/sample.json` contains synthetic aggregate counts for control and variant, experiment parameters and planning inputs. Visitors must be positive integers; conversions and guardrail counts are integer subsets.

## Product artifacts
- [Case study](docs/CASE_STUDY.md)
- [Product requirements](docs/PRD.md)
- [Discovery plan](docs/DISCOVERY.md)
- [Roadmap](docs/ROADMAP.md)
- [Metrics definitions](docs/METRICS.md)
- [QA & test plan](docs/QA.md)

## Scope & limitations
Independent binary observations and fixed horizon assumed; normal approximations fail for sparse counts; observed guardrail is descriptive; no sequential testing or multiple comparison correction.

This is an independent portfolio concept using synthetic data, not a commissioned product or a production case study. Proposed targets and research activities have not been measured with real customers.
