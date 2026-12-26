# Transformation roadmap – 16-week pilot programme

Illustrative plan for the fictional assisted digital onboarding journey. No real bank's schedule or investment is represented.

| Stage | Weeks | Main work | Decision gate |
|---|---|---|---|
| Discovery and baseline | 1–2 | Map journey, customer pain points, process measures and evidence gaps | Sponsor agrees scope and baseline |
| Design | 3–4 | Operating model, requirements, data/control mapping and interfaces | Product, operations and control owners approve design |
| Build shared foundations | 5–7 | Case status, ownership, required checks and reporting | Demonstrate traceability and negative-control tests |
| Build assisted journey | 8–10 | Handoff flow, notifications, standard work and training materials | Integrated end-to-end testing |
| Test and readiness | 11–12 | User acceptance, accessibility, security, recovery rehearsal, colleague readiness | No unresolved critical defects; approved support and rollback |
| Controlled pilot | 13–15 | Limited cohort with assisted fallback, daily monitoring, feedback | Review controls, customer experience and KPI evidence |
| Decision and transition | 16 | Assess targets, residual risks, acceptance and benefits ownership | Scale, extend pilot, or stop and remediate |

```mermaid
gantt
 title Illustrative transformation roadmap
 dateFormat YYYY-MM-DD
 axisFormat %d %b
 section Discover & design
 Discovery         :a, 2027-01-04, 14d
 Design            :b, after a, 14d
 section Deliver
 Foundations       :c, after b, 21d
 Assisted journey  :d, after c, 21d
 Test & readiness  :e, after d, 14d
 section Pilot
 Controlled pilot  :f, after e, 21d
 Decision          :g, after f, 7d
```

Dates are illustrative calendar weeks. Pilot observations must be mature enough to measure the agreed completion window. If not, extend measurement rather than declaring success early.

## Governance cadence

Weekly delivery and risk review; fortnightly steering committee; daily pilot operations review. Scope, date or control changes require documented approval. Critical defects or unauthorised processing trigger a hold and escalation through the approved incident route.
