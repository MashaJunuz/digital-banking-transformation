# Target operating model: assisted digital onboarding

**Illustrative programme at a fictional German retail bank.** Not a description of N26, Deutsche Bank or Commerzbank.

## Problem and scope

The bank has separate digital and branch-assisted onboarding workflows. Customers needing help may repeat steps; operations lacks a consistent view of case status. The programme aims to create one tracked journey with assisted support, while preserving required identity verification, review, privacy and approval controls. Actual control requirements are determined by the institution's authorised risk and compliance teams.

## Future-state journey

```mermaid
flowchart TD
 A[Start online or assisted application] --> B[Create case and capture required information]
 B --> C[Validate completeness and route checks]
 C --> D{Needs assistance or review?}
 D -->|Yes| E[Assign responsible colleague and next action]
 E --> F[Complete checks under approved procedures]
 D -->|No| F
 F --> G{Required approvals satisfied?}
 G -->|No| H{Can the issue be resolved under approved policy?}
 H -->|Yes| E
 H -->|No| K[Record decision and notify under approved policy]
 G -->|Yes| I[Activate service and notify customer]
 I --> J[Track service quality and exceptions]
```

No automated path may bypass mandated reviews. A held or declined case is tracked separately rather than treated as successfully completed.

## Operating model dimensions

| Dimension | Proposed capability | Accountable role | Acceptance evidence |
|---|---|---|---|
| Customer experience | One journey; clear progress and access to human assistance | Product owner | Usability and accessibility tests |
| Process | Shared case ID, explicit queues and escalation | Operations owner | End-to-end test and agreed SOP |
| Technology | Approved interfaces, traceable status events and monitoring | Technology lead | Integration, recovery and performance tests |
| Controls | Documented requirements, authorised access and approval gates | Risk/control owner | Signed control mapping and negative tests |
| People | Role-based training and support coverage | Change lead | Proficiency and readiness evidence |
| Measurement | Consistent funnel, cycle-time and control indicators | Benefits owner | Reconciled KPI population |

## Design principle

Optimise the complete customer journey, not just the visible application screen. Maintain assistance channels, operational ownership and a tested recovery path through rollout.
