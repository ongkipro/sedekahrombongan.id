# Active work — Sedekah Rombongan

2026-12-20 · Definition phase. This is the sole active task list. Product direction is confirmed (DEC-001); actual implementation sequence and all build tasks are gated on OQ decisions. Tasks below are discovery/approval tasks, not assertions that proposed features are authorized for production.

Status values: READY, BLOCKED, IN_PROGRESS, DONE, DEFERRED. Each task has a primary requirement, dependencies, allowed paths and a completion check; no fabricated completion evidence.

## Definition and approval gates

| ID | Status | Primary requirement | Dependencies | Allowed paths | Completion check |
|---|---|---|---|---|---|
| SR-P0-01 | READY | FR-20 / identity and policy | Owner availability | DECISIONS.md, STATUS.md, TASKS.md | Read OQ-001–002 with owner/legal; record explicit confirmed authorization/scope and references (no private docs); verify decision IDs and update blockers |
| SR-P0-02 | BLOCKED | FR-03 / payment and fund flow | SR-P0-01 | DECISIONS.md, PRD.md, ARCHITECTURE.md, RELEASE.md, STATUS.md, TASKS.md | Approve OQ-003,005; review gross/fee/net/settlement/refund example and licensed PSP/custody; record approved model and sandbox requirements |
| SR-P0-03 | BLOCKED | FR-05 / religious giving eligibility | SR-P0-01 | DECISIONS.md, PRD.md, RELEASE.md, STATUS.md, TASKS.md | Resolve OQ-004; list permitted types/partners and independent gates; disabled for unapproved types |
| SR-P0-04 | BLOCKED | FR-10 / verification policy | SR-P0-01 | PRD.md, DECISIONS.md, RELEASE.md, ARCHITECTURE.md, STATUS.md, TASKS.md | Resolve OQ-006,009,012 with category evidence, data permissions, human roles, escalation; exercise approval/rejection/hold scenario on paper |
| SR-P0-05 | READY | FR-01 / visual reference and direction | Owner brand assets; rights gate for publication | design/brief.md, DESIGN.md, DECISIONS.md, STATUS.md, TASKS.md, design/refs/ | Review lawful narrow/wide reference captures, original design direction and content/accessibility states; record owner selection (OQ-008) |
| SR-P0-06 | BLOCKED | FR-12 / architecture integrity | SR-P0-02,04 | ARCHITECTURE.md, DECISIONS.md, OBSERVABILITY.md, RELEASE.md, STATUS.md, TASKS.md, docs/adr/, docs/architecture/ | Resolve OQ-007; testable architecture choice, transaction/ledger/refund threat walkthrough, backup and provider criteria; recorded ADR(s) |
| SR-P0-07 | BLOCKED | FR-02 / first-release requirements | SR-P0-01–06 | PRD.md, DECISIONS.md, TASKS.md, STATUS.md, RELEASE.md | Resolve OQ-010,011, confirm P1 scope/acceptance criteria and explicitly defer gated items; create approved sprint tasks, with real allowed code paths/test commands after scaffold |
| SR-P0-08 | BLOCKED | FR-19 / quality and release definition | SR-P0-07 | RELEASE.md, OBSERVABILITY.md, STATUS.md, TASKS.md, DECISIONS.md | Approve pilot KPI/SLO/monitoring, operational sign-off and safe rollback/incident review; confirm entry gate before real data or funds |

Completion checks for documentation are reviewable actions, not shell commands; when source code exists, every implementation task must specify a verified runnable check and allowed actual paths. No guessed commands.

## Proposed implementation sequence (not active tasks)

This is a dependency roadmap, not a second task list; create actionable tasks only after scope approval.

- P1a: approved scaffold and admin/authz foundation (FR-20); synthetic data only.
- P1b: approved campaign model and verification (FR-02,10,13), public projections and discovery (FR-01).
- P1c: authoritative payment lifecycle and immutable ledger/reconciliation (FR-03,12); sandbox integration/duplicate/ordering/negative tests.
- P1d: maker-checker disbursement, proof and donor protection (FR-11,12,14,15,19), receipts/support/account (FR-04,17).
- P1e: end-to-end security, accessibility, finance reconciliation, rollback and pilot sign-off. No launch without RELEASE.md.
- P2: partner tenant and roles (FR-08), fundraiser attribution (FR-07), enhanced donor operations (FR-04,17), privacy-aware integrations (FR-16).
- P3: domain/co-branding (FR-09), licensed provider recurring mandates (FR-06), individually approved Islamic products (FR-05).
- P4: corporate/grants (FR-18), advanced impact and platform scaling (FR-19,20). Native app only if measured need.

Deferral/gates are explicit: no self-issued wallet, no arbitrary fund reallocation, no unapproved collection/category, no compensation or automated adverse decisions. Track changes only here, link evidence in BUILD-LOG.md, update STATUS.md at handoff.

## Deep-audit acceptance expansion (2026-12-21)

No implementation tasks promoted to READY. Keep SR-P0-01–08 active; new open questions attach to them rather than creating competing task backlogs. Each check is reviewable; tests become runnable only after actual scaffold.

| Active gate | Additional completion evidence required |
|---|---|
| SR-P0-01 | OQ-001–002, legal entity and operator model, rights and scope, permitted giving/campaign types; no live activity until independently verified |
| SR-P0-02 | OQ-003/005/014, approved PSP/custody/method/refund/fee choices and balanced illustrative examples; walk FIN-01–15 and V-01–20 in financial contract, sign off actual chart and sandbox plan |
| SR-P0-03 | OQ-004/018, independent type/partner eligibility matrix, religious proof and fulfillment, recurring and wallet gates; confirm unsupported categories disabled |
| SR-P0-04 | OQ-006/009/012/013/015/016, review workflow/authorization/data classification, payout/beneficiary edge cases, allowed evidence, role separation and incident/appeal policy; trace EC-01–20 and AUTH-01–12 |
| SR-P0-05 | OQ-008/020, benchmark evidence then actual viewport captures, synthetic original design, screen states and approval; do not claim rendered review before it exists |
| SR-P0-06 | OQ-007, approved architecture and adapter boundaries, transactional state/ledger/role test plan, threat model, observability and recovery; actual stack ADR |
| SR-P0-07 | OQ-010/011/017/019, review FR-01–20 and all 100 capability-level requirements, choose priority and eligibility, map each to intended WF/test, obtain explicit scope approval; defer remaining with rationale |
| SR-P0-08 | P1 release checklist, pilot KPI/SLO and data, legal/finance/ops sign-off, test traceability; no real money without release gates |

Allowed paths expand for relevant existing tasks only: SR-P0-02/04/06/08 may update docs/architecture/ contracts; SR-P0-05 may update design/refs/ evidence; SR-P0-07 uses PRD and links only. Preserve approved facts; changes to policy/financial rules require review. Implementation tasks must bind one primary capability ID, prerequisite approvals, actual allowed code paths and exact verified command/test case, not merely a feature label. Archive completed work per AGENTS.md after evidence.
