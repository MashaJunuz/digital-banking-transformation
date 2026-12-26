# Benefits realisation dashboard

**Synthetic sample only** — neither dissertation results nor actual bank metrics.

Assume two comparable cohorts of 400 eligible onboarding applications each. Each cohort is observed for a full seven-day completion window. Preparation/cycle-time median assumptions are independent illustrative inputs.

| Measure | Baseline | Target | Modelled pilot | Decision |
|---|---:|---:|---:|---|
| Seven-day completion rate | 72.0% (288/400) | ≥80% | 82.0% (328/400) | Met |
| Applications with avoidable rework | 25.0% (100/400) | ≤15% | 14.0% (56/400) | Met |
| Median elapsed time for completed applications | 2.5 days | ≤1.5 days | 1.4 days | Met |
| Completed cases with required control evidence | 98.6% (284/288) | 100% | 100% (328/328) | Met |
| Unresolved critical control defects | Not measured | 0 | 0 (assumption; verify) | Verify |

## Measurement specification

| KPI | Definition / source | Owner |
|---|---|---|
| Completion | Completed within 7 days / eligible starts; deduplicate cases | Product analyst |
| Avoidable rework | Distinct cases returned for avoidable process defects / eligible starts | Operations analyst |
| Elapsed time | Median duration for completed cases; report alongside completion to avoid survivorship bias | Operations analyst |
| Control evidence | Completed cases with required evidence / completed cases | Control owner |
| Critical control defects | Count unresolved critical defects from accepted defect/incident register | Control owner |

If a denominator is zero, mark the rate not available. Compare the same eligibility rules, channel mix and observation period. Document exclusions and incomplete cohorts; do not equate an evidence completeness rate with proof that all underlying controls were effective.

## Interpretation

The model shows a 10 percentage-point completion uplift, 11 percentage-point rework reduction and a 1.1-day reduction in median elapsed time. These are sample outputs, not achieved outcomes. Investigate non-completion causes, assess customer support feedback and validate all control evidence before any scale decision.

## Benefits ownership

Report weekly during pilot and at 30/60/90 days after an approved rollout. The operations owner tracks sustained improvements; product and control owners review customer and risk indicators. If benefits deteriorate or an unresolved critical defect is identified, escalate and agree corrective action.
