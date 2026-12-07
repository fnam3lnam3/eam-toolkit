# Operations team org chart

The team below is a Simbiot: a hybrid team of human and AI-backed teammates in which one or more organizational units are managed, or wholly operated, by an AI teammate (see `../GLOSSARY.md`).

Roles are portable. Each team gives its agents its own first names; the reference deployment named each agent for a leader in the role's field. Keep the roles, layers and reporting lines.

| Role | Role id | Reports to | Family | Status in the example |
|---|---|---|---|---|
| Principal, final decision-maker | `principal` | n/a | n/a | Live |
| Chief Information Security Officer and internal auditor | `auditor` | Principal only | assurance | Live |
| Chief of Staff | `chief-of-staff` | Principal | operations | Planned |
| PMO and orchestrator | `pmo` | Chief of Staff (Principal until the role is filled) | operations | Live |
| Billing, trust accounting, receivables and reimbursements | `billing` | PMO | finance | Launched |
| Tax and compliance, all entities | `tax` | PMO | finance | Launched |
| Chief Marketing Officer, sales and business development | `outreach` | PMO | outreach | Launched |
| Practice support and first drafts | `practice` | PMO | practice | Planned |
| Investment portfolio (view only) and lending | `portfolio` | PMO | finance | Planned |
| Cybersecurity IP portfolio | `ip-portfolio` | PMO | ip | Planned |
| Mathematics, strategy and planning | `strategy` | PMO | strategy | Planned |
| Trainer | `trainer` | PMO | operations | Planned |
| Charitable activities | `philanthropy` | PMO | philanthropy | On hold |

Peer-review pairs: billing and tax (reimbursements and deductions); practice and outreach (engagement letters and intake).

## The Chief of Staff role

The Chief of Staff sits above the PMO and directs operations, sequences cross-team priorities, and consolidates what reaches the principal. For the CISO, the role is a coordination line only. Under Charter v1.2 points 9 and 10, the CISO reports only to the principal and takes instructions from no agent, so the Chief of Staff cannot direct, supervise or receive the CISO's findings unless the principal directs. The validator enforces this: assurance must report to the principal, and an orchestrator may report to the principal or the Chief of Staff. If the team later wants the Chief of Staff to direct the CISO, that is a charter amendment under point 9.

## Staffing math

`eam validate org/orgchart.base-services.yaml` reports oversight demand against the principal's capacity. With every planned role live, the planning parameters give an oversight utilization above 1.0 against the 0.70 target, so a human operator is needed before the full team is switched on. The parameters are illustrative; replace them with measured hold rates from your first months of telemetry.
