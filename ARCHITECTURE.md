# Architecture — Sedekah Rombongan

Version 0.1 · Proposed architecture, not implemented · 2026-12-20  
Scope: [PRD.md](PRD.md). Decisions and unresolved gates: [DECISIONS.md](DECISIONS.md).

## Current repository state

At baseline commit 5b38b1f1487846b4020d6ba570d2800982a49a12, only Markdown documentation exists. No application, dependencies, infrastructure, database schema, API, test suite or deployment configuration was present. There are no verified runtime commands or implemented components. All architecture below is a proposal; do not create production infrastructure until P0 approval.

## Architecture principles (Proposal)

- Modular monolith first, explicit domain boundaries and transactional consistency; extract services only for measured scale, security, or ownership needs.
- Mobile-first server-rendered public web and accessible authenticated workspaces. Use versioned APIs, background workers for durable asynchronous jobs, managed relational database supporting transactions and constraints, protected object storage and an edge/cache for public data only.
- Choose framework, DB, provider, hosting and auth after criteria-based ADR; prefer mature stack with maintainable migrations, sandbox payment adapter and strong test ergonomics. Neither competitor's private stack is assumed.
- Logical tenant isolation from day one, explicit tenant ownership, server-side resource authorization and cross-tenant tests; public marketplace is an explicitly curated projection, not privileged access.
- Separate write-side ledger from public totals/read models. Safe failure is better than accepting payments when financial state is uncertain.

## Proposed system context

```mermaid
flowchart LR
  Donor[Public / donor] --> Web[Public web and account]
  Partner[Partner / fundraiser] --> Ops[Scoped workspace]
  Staff[Platform / finance / verifier] --> Ops
  Web --> API[Application API and policy checks]
  Ops --> API
  API --> DB[(Transactional database)]
  API --> Files[(Private evidence storage)]
  API --> PSP[Licensed PSP adapter]
  PSP --> Hooks[Signed webhook ingress]
  Hooks --> API
  API --> Worker[Outbox and durable workers]
  Worker --> Messages[Transactional notification providers]
  Worker --> Exports[Approved partner integrations]
  API --> Projection[Redacted public projections]
  Projection --> Web
```

Every external dependency is conditional on approval and signed agreements. Browser, partner domain, external provider, worker and privileged staff are distinct trust boundaries. Callback verification is not authorization for arbitrary payouts.

## Proposed domain boundaries

| Module | PRD IDs | Owns / responsibilities |
|---|---|---|
| Discovery & public projection | FR-01, FR-19 | Public catalog, SEO, redacted totals and updates |
| Campaign & eligibility | FR-02, FR-05, FR-10 | Versioned program, review and category policies |
| Donor & identity | FR-04, FR-17, FR-20 | Identity/consent, scoped access, support |
| Donations & payment | FR-03, FR-06 | Intent, provider adapter, confirmed payment and mandate |
| Finance & reconciliation | FR-12, FR-15 | Ledger, settlement, restrictions, hold, disbursement/refund |
| Partners & branding | FR-08, FR-09 | Tenant, memberships, domains, allowed appearance |
| Fundraising attribution | FR-07, FR-16 | Referral, consent-aware events, webhook outbox |
| Case & delivery | FR-13, FR-14 | Beneficiary consent, case, allocations, evidence and updates |
| Trust & safety | FR-11, FR-15 | Risk queues, holds, review, appeals |
| Institutions and impact | FR-18, FR-19 | Grants, milestones, impact definitions |
| Platform operations | FR-20 | Audit, policies, flags, jobs, observability |

Dependencies flow from workflows into domain interfaces; modules cannot write another module's tables directly except within explicitly reviewed transactional orchestration. Financial journals remain finance-owned. Avoid duplicate truth for campaign totals.

## Proposed logical data model

All IDs opaque; tenant_id present for owned records; public vs confidential representations separate. Monetary values are integer minor units with ISO currency (initial IDR proposal), never float. Timestamps stored UTC, display in WIB or donor locale where appropriate.

| Entities | Key relationships / constraints |
|---|---|
| User, Identity, ConsentRecord, Role, Membership | User belongs to zero/many tenants; grants scoped by role, tenant and resource; consent immutable/versioned with revocation event |
| Tenant, Partner, PartnerDocument, VerifiedPayee, Domain | Verification status and validity; normalized unique verified domain; payee changes audited/reverified |
| BeneficiaryCase, Representative, Evidence, Consent | Confidential; separate media publication permission, case assignment, redaction |
| Campaign, CampaignVersion, CategoryPolicyVersion, BudgetLine, Review | Tenant owner, purpose/fund type, approved version, eligibility, target/ongoing policy |
| DonationIntent, Donation, PaymentAttempt, ProviderEvent, Receipt | Stable unique payment and provider event IDs; donation intent references published version and policy snapshot |
| Fund, Journal, Entry, Settlement, ReconciliationException | Balanced entries by currency; immutable; fund-purpose restriction, references to source transaction; unique event posting |
| PayoutRequest, Reservation, Approval, PayoutAttempt, Refund, Reallocation | Verified payee, fund availability, distinct approvers, idempotent submission and provider transaction; original transaction reference |
| Distribution, Allocation, DeliveryEvidence, PublicUpdate | Link payout and approved usage; delivery independently verified |
| Fundraiser, ReferralLink, Attribution, Event, ConsentSnapshot | Parent campaign, bounded attribution window, reversal adjustment, no donor identity leak |
| Reminder preference and occurrence | Donor, program, approved channel, consent version, cadence, local zone, optional city and time rule. Recheck eligibility and suppression before sending. |
| RecurringMandate, ScheduledCharge | Provider mandate token only, next run/cancel, idempotency key per schedule occurrence |
| SupportTicket, Report, RiskCase, Hold, Appeal | Scoped access, immutable incident timeline |
| CorporateAgreement, Grant, ImpactIndicator, MetricObservation | Restricted funding, milestones, method and evidence |
| OutboxEvent, WebhookDelivery, NotificationJob, AuditEvent | Durable event identity, retries, delivery scope, redaction; audit actor and action |

Physical schema, indexes, retention, lifecycle, transaction isolation and tenant strategy require ADR and migration review before implementation. Database constraints enforce unique provider event, stable transaction, nonnegative reservation availability under lock, and balanced journal posting through an atomic service/DB mechanism. Do not rely on unchecked application-only validation.

## State and transaction contracts

- Campaign: draft → submitted → in_review → revision_requested / rejected / approved → published → paused / closed / expired; amendment re-enters review; hold independent from editorial state. No new checkout unless current state permits, even with cached public page.
- Payment: initiated → pending → confirmed / failed / expired; later reversed/chargeback/refund tracked separately as new events, not erased. Reconcile ambiguous status from PSP, not retry by assumption.
- Payout: requested → reserved → reviewing → approved → submitted → pending/unknown → settled or rejected/failed; release reservation only with authoritative outcome. Hold, amount and payee independently checked before submission. Payout is not delivery.
- Distribution: planned → evidence_submitted → verified / revision_requested → published (redacted) or withheld. Milestone/status and accounting remain independent.
- Mandate: proposed → authorized → active → paused / canceled / expired; failed execution has bounded retry, not creation of settled donation.
- Risk: reported → triaged → investigating → disposition → closed / appealed. Holds scoped and recorded with reason.

```mermaid
sequenceDiagram
  participant D as Donor
  participant A as Application
  participant P as Licensed PSP
  participant L as Ledger / DB
  participant W as Outbox worker
  D->>A: Request intent (amount, campaign, consent)
  A->>A: Validate eligibility, amount and current policy
  A->>P: Create payment with idempotency key
  P-->>D: Hosted payment interaction
  P->>A: Signed authoritative callback
  A->>A: Verify signature, replay and amount
  A->>L: Atomic event dedupe, donation state, balanced journal, outbox
  L-->>A: Committed or duplicate
  A-->>P: Acknowledge accepted event
  W->>L: Read durable event
  W-->>D: Receipt / status notification
```

Callback data is validated against expected amount/currency/account. Keep immutable provider evidence (redacted, encrypted where necessary). Persist processing before successful acknowledgment; retry safely and suppress duplicates. For out-of-order events, model allowed transitions and reconciliation exceptions; no stale event may overwrite newer authoritative state. Public totals are composable from verified posted entries with labeled gross/net/settlement meanings.

## API and integration contracts (conceptual)

Versioned resource APIs for campaigns, intents, own donations, partner workspace, reviews, payout, distribution, reports and consent. Explicit access permissions per resource. Use server-generated IDs, idempotency keys for financial mutations, validation, cursor pagination, safe errors, correlation IDs, rate limits, and audit. Do not expose raw DB or private objects. Actual route names and OpenAPI are pending implementation.

Public/partner webhooks: signed body, timestamp and delivery ID, tenant ownership, allowed callback HTTPS destinations with SSRF protection, bounded retry/backoff, replay rejection, redacted payloads. No secret tokens in URLs. Separate transactional communication from marketing. Meta event design must minimize data, suppress sensitive categories/URLs and obey consent + provider terms; CAPI is not a bypass.

## Financial and trust boundaries

- Provider-mediated payments/payouts with authorized custody/settlement model; no self-issued wallet or float assumed. Legal review establishes who receives, controls, and disburses money.
- Separate restricted pools, liabilities and operating allocations; no commingling. Approval separation, verification of destination, reconciliation with bank/provider. Reversals, refunds, and changes explicitly journaled.
- Protect KYC, sensitive medical/child data, contact details and bank documents with encrypted storage, scoped short-lived file access, malware/type/size checks, retention controls and audit.
- Staff/admin MFA proposal, restricted sessions, fine-grained permissions, no bulk PII exports by default, secret rotation, secure headers, CSRF/SSRF/XSS/injection protection, dependency scanning and incident response.
- Avoid public exposure of private documents; moderation and sanitized uploads before publication. Design tenant domain resolution from verified mapping, not arbitrary host/query ID.

## Deployment proposal

Separate dev/sandbox, staging and production projects/accounts. Synthetic fixtures only in dev/staging; no copying real records. Build/test gates, migration rehearsal, backward-compatible expand/migrate/contract approach, versioned config, secrets manager, managed backups and restore drills. Isolate public cache and private responses. Use queue monitoring, provider status/reconciliation and health checks in [OBSERVABILITY.md](OBSERVABILITY.md). Release gates in [RELEASE.md](RELEASE.md).

## Validation plan

Test domain rules with unit tests, API authz and tenant negative cases, webhook duplicates/out-of-order/mismatch, concurrent payouts, ledger balance/reversal, failed messages, rollback, fallback and data recovery. Contract-test sandbox providers; use integration tests with realistic transactional DB. Load tests and accessibility/security validation before production. No test executed because code does not exist yet.

## Deep-audit refinement (0.2, 2026-12-21)

The initial conceptual diagram remains a proposal. The following linked contracts are now necessary implementation inputs; none prove actual code exists:
- [Workflow/state contracts](docs/architecture/workflow-state-contracts.md): 20 lifecycle workflows, independent state dimensions, sequencing and 20 negative scenarios.
- [Financial integrity contract](docs/architecture/financial-contract.md): 15 financial invariants, illustrative journal, 20 test vectors, PSP selection criteria.
- [Authorization/data contract](docs/architecture/authorization-contract.md): scoped role/action and data classification matrices, 12 authorization checks.

### Additional process boundaries

Campaign approval and collection eligibility are different; public projection must evaluate hold/expiry and authoritative checkout must re-check. A late valid payment after expiry/hold must be recorded or reconciled in a controlled exception workflow; never discard externally received money. Provider confirmation, cleared settlement, available fund, reserved payout, settled transfer and verified delivery are independently represented. Partner status, permit eligibility, bank/payee version and risk holds independently gate mutation. Use unique domain/policy versions; no fee recalculation of historical intent.

### Additional logical entities (proposal)

| Entity / relation | Primary constraint |
|---|---|
| CampaignTemplate, CollectionWindow, AmendmentRequest, PublicationRevision, CurationSlot, ContentPage | Versioned approved content; effective time, locale, no public indexing of draft/private records |
| PayerIdentity, ReceiptClaim, ReceiptVersion, DonationDedication, SavedCampaign, ConsentPurpose | Payer vs public display separate; verified claim, no sensitive data in projection |
| PaymentQuote, PaymentMethodPolicy, OfflineContribution, StatementImport, BankMatch, PeriodClose | Unique external references, immutable quote, verified offline authorization/statement |
| FundPurposePolicy, FeeComponent, BudgetReservation, PayoutApproval, PayoutReturn, Dispute, ShortfallCase | Restricted fund rules, locked available balance, maker-checker, uncertain attempt remains reserved |
| CaseOutcome, EvidencePermission, ProviderInstitution, FieldAssignment, DeliveryBatch, DeliveryItem | Assigned confidential records; independent verification of actual delivery/consent |
| FundraiserMembership, AttributionPolicy, AttributionEvent, PromotionAgreement, PromotionBudget, ExpenseProof | Tenant-scoped events, settled/refunded adjustment, separate approved funding source |
| ScheduledOccurrence, MandateVersion, ProviderStatusQuery | Unique schedule occurrence and authoritative provider result, cancellation safe |
| DomainChallenge, ThemeVersion, IntegrationCredential, OutboundDeliveryAttempt | Domain ownership, allowlisted structured config, scoped rotation/signatures |
| ReligiousTypePolicy, AuthorizedPartnerScope, ZakatCalculationVersion, QurbanPackageReservation, FulfillmentCertificate | Per-type gates/eligibility and purpose-specific fulfillment; no self-authorized religious proof |
| GrantAgreement, MatchingRule, SponsorSettlement, ImpactMetricVersion, ReportSnapshot | Confirmed funds not pledges, versioned reproducible claims |

These are logical relationships, not final schema names. Design foreign keys, unique business keys, row/tenant authorization, deletion/retention, indexing and transaction isolation in reviewed ADRs. Build migrations with expand/contract and data backfill/reconciliation; no destructive migration of posted journals.

### Proposed adapter boundaries and idempotency

Use explicit interfaces for payment creation, verified callback, status query, settlement statement, payout, refund and mandate only when provider supports and terms permit. No generic retry on timeout. Persist operation and idempotency key before sending (or use reliable outbox), query by stable reference when unknown, and reconcile asynchronously. Use unique provider/event/account composite key, transaction/correlation IDs, scoped routing, allowlisted signed outgoing hooks, rate limits and queue backpressure. A provider success event may arrive after app expiry or earlier status; state contract and reconciliation determine handling. Each integration must have sandbox fixtures, docs and revocation/rotation procedure.

### Proposed runtime and data verification

- Contracts: FR capabilities → workflow → domain rules → API/authz/ledger test → E2E scenario; record evidence per stable ID.
- Security/privacy: tenant cross-read/write/export/file/cache/queue, stale access, unauthorized consent, privileged separation, malicious redirects/files, secret redaction; verify trusted proxy and host routing.
- Finance: all FIN/V cases in contract; simulate real DB locking and webhook ordering; bank/provider statement comparison; recovery drill including confirmed external money.
- Operational: feature flags gate categories/methods/tenants; monitor queue lag, unknown payout/refund, stale documents, stalled funds, publication state, domain expiry. A fail-safe must halt dangerous writes and preserve receipts/ledger.
- Regulatory: evaluate PBI 10/2025 and PADG 32/2025 effective March 2026 alongside approved PSP agreement. See financial contract. No live provider architecture is selected.

Actual stack, schemas, route names, SLAs, custody and deployment remain unresolved. Do not scaffold based on assumptions; [DECISIONS](DECISIONS.md) and [TASKS](TASKS.md) govern approval.

## Which record supports each donor claim?

**Proposal · 22 December 2026.** Keep the public journey short by answering each question from the record responsible for it. The same program may have many payment attempts, payouts and service events. Preserve their distinct references when building a donor view.

| Donor question | Source of truth | When information is incomplete |
|---|---|---|
| What did I choose? | Approved campaign version, purpose, quote, method and consent at commitment | Explain material changes and obtain a fresh choice before a new commitment. Keep the original terms for history. |
| Did my gift arrive? | Verified payment event matched to the attempt and donation | Display the last verified state and recovery action. Query the provider before allowing a new attempt on an unknown result. |
| How much remains? | Reconciled journal, reservations, holds and report cutoff | Show when the last reconciled figures were valid. Route unexplained differences to finance. |
| Did the service happen? | Reviewed evidence linked to the service and its covered period | Report partial work, missing proof or a dispute independently of payout status. |
| Who may see the update? | Current publication permission and approved redacted version | Suppress withdrawn material from public views while preserving authorized accounting records. |

Exercise these boundaries through [workflows](docs/architecture/workflow-state-contracts.md), [finance examples](docs/architecture/financial-contract.md) and [authority checks](docs/architecture/authorization-contract.md).

## Reminder and payment boundaries

**Proposal.** A reminder worker can send an authorized message or record why it skipped one. Only the mandate workflow can schedule a debit. Editing a city, changing a reminder or opening an invitation cannot modify payment authority. Store the donor-selected city and time zone where needed. Avoid precise device location. Associate a prayer-relative occurrence with its local date and timetable version. If the source is unavailable, expose the gap to the donor and skip that occurrence.

A shared link resolves to the approved public program. Private calendar entries come from separately authorized reminder, payment and receipt records. The calendar labels each event by its source and preserves the donor's local date. [Schedule walkthrough](docs/architecture/workflow-state-contracts.md#giving-routines)
