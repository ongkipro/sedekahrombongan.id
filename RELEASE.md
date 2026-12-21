# Release readiness and rollback

Version 0.1 · planned, no production release performed · 2026-12-20

## Release scope

P0 documentation and approvals only. P1 safe-core pilot is a proposal in PRD.md, not approved release scope. P2–P4 and individually gated features require additional change/approval. No actual tag, build, deployment, migration or production rollout exists.

## Entry gates

- [ ] Owner and qualified legal/sharia/finance/operations reviewers confirm identity rights and authorized operator, permitted public collection model, agreements/permits and categories (OQ-001–006).
- [ ] Approved payment/settlement/custody/fee/refund/disbursement policies and licensed provider; sandbox evidence and reconciliation examples.
- [ ] Approved data inventory/retention/consent, beneficiary publication policy, staffing/segregation of duties, escalation and support.
- [ ] Approved technical decisions, design, first-release requirements and operational scope (OQ-007–012); active implementation tasks with verified checks.
- [ ] Synthetic dev/staging environments separated from production and actual sensitive data; credentials in secrets manager; least privilege.

## Build and verification gates (require real evidence)

| Gate | Evidence to attach |
|---|---|
| CI / code quality | verified install/build/typecheck/lint/test commands from repo; pass logs and commit SHA |
| Functional | FR acceptance traceability; narrow/wide end-to-end donor→receipt, partner→review, payout→evidence and support/refund |
| Financial | signed callback validation, duplicate and reordered events, amount mismatch, integer balance, concurrency/no overdraw, role separation, full settlement/refund/reversal reconciliation |
| Security | threat model, dependency/secrets scan, authz negative and tenant isolation tests, webhook/SSRF/upload/access review, privacy/redaction check; no unresolved critical/high launch issues |
| UX/accessibility | original design accepted, 360/390/768/1280/1440 layouts, keyboard/zoom/contrast, payment errors/consent, performance budgets |
| Operations | backups, tested restore, monitoring/alert drill, incident/communication playbook, staged migration rehearsal and rollback scenario |
| Pilot | synthetic and authorized partner pilot, reviewed metrics and residual risks, sign-off by owner/engineering/finance/legal/operations |

No gate is marked passed merely from this planning baseline. Record actually observed check outputs in BUILD-LOG.md.

## Rollout proposal

1. Confirm release candidate and immutable commit; review migrations and backward compatibility, configuration plus secret availability and feature gates.
2. Rehearse staging with mock/sandbox payments and synthetic cases. Establish backup and pre-release reconciliation snapshot.
3. Deploy with safe feature flags and no real-money capability until sign-off; smoke key flows and observe metrics.
4. Enable only approved pilot operator/partners, restrict categories and traffic, reconcile daily; extend only once evidence supports.
5. Post-rollout verify public information, confirmed payment/receipt and authorized payout/distribution evidence; record outcomes and known limitations.

## Rollback / shutdown

Trigger on money integrity exception, security exposure, unacceptable error rate, data migration degradation, provider uncertainty or loss of required controls. Immediately disable affected money mutation, marketing integrations or publishing as appropriate; do not destroy ledgers or receipts. If schema allows, revert app build; do not blindly reverse destructive migrations. Preserve accepted payment events, audit and provider identifiers. Keep readonly status/help as safe when possible. Reconcile pending/unknown events and provider/bank records, restore via approved recovery process, and perform explicit operator/finance/security sign-off before reopening. Do not send a duplicate charge/payout by assuming timeout means failure.

## Release record

No code or runtime available; all production checks and deployment skipped. The current deliverable is documentation only. Future release record: date, version/tag, commit, scope, approvers, exact tested commands, evidence, rollout result, incidents, rollback outcome and follow-up.

## Deep-audit additional release gates (2026-12-21)

- [ ] Trace each selected capability (FR-xx.10–14) to accepted scope/requirement, workflow and a runnable test/evidence; explicitly defer the remainder. Include negative and recovery paths, not just happy path.
- [ ] Validate all applicable [WF-01–20/EC-01–20](docs/architecture/workflow-state-contracts.md), [FIN-01–15/V-01–20](docs/architecture/financial-contract.md), [AUTH-01–12](docs/architecture/authorization-contract.md); test with synthetic data, real transaction locks and provider sandbox. Record skipped cases and rationale; P1 cannot skip financial/authorization integrity.
- [ ] Confirm legal and finance decisions OQ-013–018: campaign closure/late payment, beneficiary outcome and surplus, eligible charges, approved PSP scope including current BI 2026 regulatory framework, payee and independent approvals, refund/reallocation, ads, recurring and religious categories; gated items disabled.
- [ ] Validate exact provider success/settlement/payout semantics and fee quote; reconciliation batch and mismatch, refund/return/chargeback, backup/restore and unknown result. Simulate incident before re-enable.
- [ ] Verify controlled permission matrix, data classification, consent revocation, file/URL/caching/export restrictions and audit; no medical/child/payment PII in external ads/logs.
- [ ] Validate public and workspace UI against [brief](design/brief.md) and [DESIGN](DESIGN.md), original brand approval, accessibility and all pending/held/expired/partial/refund/error screens at narrow/wide.
- [ ] Reconcile operational staff, support, case handling and report methods; unapproved pilot/corporate/matching/co-branding/payment type remains disabled.
- [ ] Confirm feature flags on server and UI, documented operational kill switch, emergency rollback with immutable journal/replay and provider reconciliation. No data loss or silent charge retry.

Release sign-off should be a table with gate ID, named accountable role, evidence link/commit, status and residual risk. Actual release, approval and test execution remain absent; documentation audit is not go-live approval.

## Donor journey evidence

**Proposed SR-P0-08 review.** Use synthetic records for the first walkthrough. Before pilot sign-off, attach the approved scope, environment, run date, accountable reviewer and observed result for each applicable scenario. Keep pending checks visible.

- [ ] A guest entering from search and a shared link can identify the same program, operator, charge, deductions and frequency at both widths. [Design checks](DESIGN.md#proposed-donor-experience)
- [ ] An interrupted payment retains its reference. Repeated notices produce one posting and a distinct second transfer remains traceable. [Workflow walkthrough](docs/architecture/workflow-state-contracts.md#proposed-walkthrough-for-one-shared-program)
- [ ] A delayed payout holds the reservation. Settlement or final failure updates availability exactly once. [Balance example](docs/architecture/financial-contract.md#reading-a-campaign-balance)
- [ ] A representative can follow an authorized case without gaining automatic access to publication or receipt confirmation. [Authority checks](docs/architecture/authorization-contract.md#representative-and-recipient-walkthrough)
- [ ] A disputed service cannot appear as confirmed solely because a payout settled. The team can reproduce the last approved update and route a correction. [Operational signals](OBSERVABILITY.md#signals-for-the-proposed-donor-journey)

Hold the affected release if a duplicate posting, private disclosure, unexplained balance or unsupported delivery claim remains unresolved. Record the remedy and repeat the failing scenario before sign-off.

## Shared giving and workspace checks

Apply these proposed checks when the corresponding feature enters scope.

- [ ] A shared link opens the approved program. Guests can give once. An inviter cannot inspect another person's gift, reminder or receipt.
- [ ] Run the [routine scenarios](docs/architecture/workflow-state-contracts.md#giving-routines) with fictional WIB, WITA and WIT schedules. Show that a missing timetable, duplicate dispatch or reminder edit cannot trigger a charge.
- [ ] Before automatic giving, verify provider authorization, a failed charge, unknown outcome, pause and cancellation during execution in the approved sandbox.
- [ ] Test [Volum Admin adaptations](DESIGN.md#administration-workspace) with synthetic role data. Verify access denial, focus return, filter restoration and workspace isolation. Remove demo data and preserve required notices.
