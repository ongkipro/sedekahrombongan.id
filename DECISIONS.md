# Decision register

2026-12-20 · Decision states: CONFIRMED (owner explicitly selected), PROPOSAL (not accepted), OPEN (blocking information). Do not treat suggested stack, policies, economics or visual assets as approved. New irreversible decisions should have ADR records in docs/adr/ when accepted and index the same ID here.

## Confirmed decisions

| ID | Date | Choice | Reason / trade-off | Evidence |
|---|---|---|---|---|
| DEC-001 | 2026-12-20 | Product brand/domain target sedekahrombongan.id; Islamic-first product direction inspired by Amalsholeh with breadth/depth benchmarked against Kitabisa | Focus on Muslim giving while supporting a broad humanitarian ecosystem; requires more trust, finance and partner controls than a simple donation site | Owner's product direction; [PRD.md](PRD.md) |
| DEC-002 | 2026-12-20 | Preserve existing Markdown development kit; fill prepared documents, English technical docs and Indonesian conversation; no application code changes for this documentation task | Keep one source of truth per topic and facilitate contributor handoff | Owner request and [AGENTS.md](AGENTS.md) |
| DEC-003 | 2026-12-22 | Use AmalSholeh as the primary reference for positioning and the donor experience. Use Kitabisa and the wider benchmark to improve how SR operates. | Keep everyday sedekah easy to understand while making verification, payment recovery and delivery evidence accountable. Operational depth adds staff work even when the donor journey stays short. | Owner clarification on 22 December, refining DEC-001. [Product thesis](PRD.md#1-product-thesis) |
| DEC-004 | 2026-12-22 | Serve Muslims as the primary audience. Sedekah Rombongan means giving together. Make recurring Sedekah Subuh, other giving routines and reminders central to the product direction. | Friends and families can support one cause while each donor controls their own giving. The interaction model, channels and release phase remain proposals. | Owner clarification on 22 December, extending DEC-003. [Shared giving](PRD.md#giving-together) |
| DEC-005 | 2026-12-22 | Start the administration dashboard from the owner’s Volum Admin template. | Reuse the interaction patterns and adapt the hierarchy, color and controls to SR staff roles. Template adoption leaves the runtime stack and permission model open. | Owner instruction, [design baseline](DESIGN.md#administration-workspace) |

DEC-001 identifies the requested brand, NOT proof of rights, affiliation, permits, or legal operator. No visual freeze or launch approval.

## Proposals requiring review

| ID | Proposal | Why / trade-off | Source |
|---|---|---|---|
| PROP-001 | P1 curated operator/authorized partners, responsive web, IDR, no general wallet; P2–P4 growth gates | Lower launch risk; limits initial feature breadth | [PRD.md](PRD.md) |
| PROP-002 | Modular monolith, relational ledger, domain boundaries and asynchronous outbox | Transactional integrity and maintainability; scale services later | [ARCHITECTURE.md](ARCHITECTURE.md) |
| PROP-003 | Tenant-scoped RBAC, independent maker/checker, restricted fund pools and verified payee | Prevent leakage, fraud and overspending; increases workflow effort | FR-08,12,20 |
| PROP-004 | Separate sensitive/private evidence from public view and require explicit publication consent | Protect beneficiaries; editorial overhead | FR-10,13,14 |
| PROP-005 | Warm editorial public + civic-trust operations interface; candidate tokens only | Consistent trust and accessibility; requires brand approval | [design/brief.md](design/brief.md) |
| PROP-006 | Provider-mediated payments, no native stored-value, third-party marketing integrations consent-gated | Reduces payment/compliance complexity; provider dependency | FR-03,06,16 |
| PROP-007 | Performance, recovery and availability targets from PRD measured in pilot | Explicit quality but capacity/budget TBD | NFR-01–08 |
| PROP-008 | Evaluate Kitabisa as the primary public UI/UX benchmark alongside AmalSholeh. | The calendar and donation history suit returning donors. Validate the browser journey before final selection under OQ-008 and OQ-020. | [Reference comparison](design/brief.md#reference-choices) |

## Open questions / launch gates

| ID | Question / required evidence | Decision owner (proposed) | Impact |
|---|---|---|---|
| OQ-001 | Is project official/authorized use of existing Sedekah Rombongan name? Verify operator, ownership and brand/domain rights, including relationship to existing sedekahrombongan.com | Owner/legal | Blocks public identity and launch |
| OQ-002 | Is platform one foundation's program system, a multi-organization marketplace, a technology provider, or hybrid? Confirm authorized operator, PUB permits/scope, partner contracts and jurisdiction | Owner/legal | Blocks fund-flow, launch scope |
| OQ-003 | Specify who is merchant/account holder/custodian and recipient; settlement, payout, receipts, reconciliation and approved PSP/bank | Legal/finance/owner | Blocks payment implementation beyond mocks and sandbox |
| OQ-004 | Confirm authorized categories, zakat/LAZ and wakaf/nazhir arrangements, religious-policy reviewers, qurban/fidyah operations | Legal/sharia/owner | Blocks each gated giving type |
| OQ-005 | Confirm fees, exemptions, payment cost bearer, budget and permissible funding for fundraising/ads; benchmark percentages are not SR decisions | Finance/legal/owner | Blocks live pricing and ledger policy |
| OQ-006 | Confirm donor/partner onboarding, individuals vs institutions, KYC/KYB, verification and payout thresholds/SLA, refund/stalled-fund procedures | Operations/legal/finance | Blocks public collection/payout |
| OQ-007 | Select stack, deployment, database, auth, provider adapters, data residency, backup and testing toolchain | Engineering/owner | Blocks production scaffold |
| OQ-008 | Approve brand kit, language/tone, palette, fonts and responsive direction | Owner/design | Blocks finalized visuals |
| OQ-009 | Approve data inventory, lawful bases, privacy/consent, retention and processing agreements; incident contacts | Legal/security | Blocks processing actual sensitive data |
| OQ-010 | Confirm first release feature cut, pilot partner volume, KPI baselines, budget and timeline | Owner/product | Blocks implementation backlog commitment |
| OQ-011 | Confirm whether co-branding/custom domain and external marketing analytics are first-pilot or later; ensure consent/policy/tenant isolation | Product/legal/security | Blocks related integrations |
| OQ-012 | Confirm operational staffing and maker/checker, risk escalation, field verification, support and audit ownership | Owner/operations | Blocks production readiness |

Research context: existing public [sedekahrombongan.com](https://sedekahrombongan.com/) presents a social organization; no project affiliation is claimed. Regulator and benchmark links are in PRD. Public repository: do not commit credentials, internal personal information, identity documents, sensitive real cases or confidential agreements.

## Additional open questions from deep audit (2026-12-21)

Existing DEC-001–002 remain unchanged; all PROP-001–007 remain unapproved. Detailed capability, workflow, financial and authorization contracts are proposals supporting the agreed direction. Do not infer owner acceptance of release scope from the request to improve documentation.

| ID | Open question / evidence required | Decision owner (proposed) | Gate |
|---|---|---|---|
| OQ-013 | Campaign types, minimum criteria, prohibited categories, emergency path, publication/closure, target/period edits, acceptance of late and over-target payments; outcome death/need resolved | Product, operations, legal | P1 campaign and donor protection |
| OQ-014 | Payment method catalog/fees/limits, payer vs principal charges, authorized offline/manual and duplicate/mismatch handling, receipt/tax proof, settlement and provider refund/chargeback capability; confirm PBI 10/2025/PADG 32/2025 applicability and merchant scope | Finance/legal/engineering | P1 funds, OQ-003/005 |
| OQ-015 | Payout rules (direct beneficiary/provider/partner), verified payee changes, evidence by category, thresholds and maker-checker, unclaimed/remaining/returned money, refund and lawful reallocation | Finance, operations, legal/sharia | P1 movement, OQ-006 |
| OQ-016 | Ownership/scopes and staff roles, approval separation for policy/fees/payee/payout/refund, high-risk break-glass, consent and data handling incl. minors/medical | Security/legal/operations | P1 access, OQ-009/012 |
| OQ-017 | Fundraiser eligibility/attribution policy, partner co-branding, promotion/ad budget sources, limits, consent and event privacy; decide whether any compensated activity is allowed | Product, legal, marketing/finance | P2 growth; disabled until approved |
| OQ-018 | Recurring mandate and fallback, qurban inventory/cutoff, fidyah/zakat calculation review, wakaf restrictions, approved religious partner proof; wallet-like feature and vouchers only if authorized | Sharia/legal/finance/product | P3 individually gated |
| OQ-019 | Institutional grant/matching, field logistics, impact indicators and audit report methodology; exact pilot KPIs/capacity and future scope | Product/operations/finance | P2/P4 |
| OQ-020 | Visual research/brand direction, usability with target donor/partner/staff, original screen prototypes, accessibility and approved evidence | Owner/design | Prior to visual freeze |

### Open details for giving routines

- **OQ-010 · Owner and product.** Choose when to introduce shared invitations and reminder-only routines. Test a shared program link first. A managed group with a member list would require additional permissions and moderation.
- **OQ-009 and OQ-018 · Product, privacy and religious reviewers.** Select supported channels, consent and quiet-hour rules, a trusted local Subuh timetable, coverage, freshness and a fallback for missing times. Offer a donor-selected clock time until the timetable is approved.
- **OQ-003, OQ-014 and OQ-018 · Finance and provider.** Confirm supported frequencies, charge windows, advance notices, cancellation cutoff and treatment of an in-flight charge. A prayer timetable cannot authorize a charge.

Use [PRD](PRD.md) capability register, [workflow contracts](docs/architecture/workflow-state-contracts.md), [financial contract](docs/architecture/financial-contract.md), [authorization contract](docs/architecture/authorization-contract.md) to evaluate scenarios. When accepted, add decisions/ADR with exact version, rationale, tradeoff and test impact; keep unapproved proposals flagged.
