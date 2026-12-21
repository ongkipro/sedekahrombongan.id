# Workflow and state contracts

Version 0.2 · 2026-12-21 · **Proposal**, not implemented or approved. Requirements and business policy live in [PRD](../../PRD.md); these are execution contracts, not new release commitments. All transition permissions are server-enforced, evaluated against current policy/eligibility, with stable actor, reason, version, UTC timestamp, correlation/event ID, audit and outbox record. Undefined transitions fail closed. State transitions must be atomic with resulting data changes; external operations use idempotent asynchronous commands and reconciliation. See [financial contract](financial-contract.md) and [authorization contract](authorization-contract.md).

## State vocabulary

| Aggregate | States / independent dimensions | Important guard |
|---|---|---|
| Account | invited/unverified → active → locked/suspended/closed | Identity proof, session revocation; retention independent |
| Partner | draft → submitted → reviewing → revision_requested or rejected/verified → active → suspended/expired/offboarded | Legal scope, membership, permit expiry and verified payee independently checked |
| Verification case | open → assigned → reviewing → revision_requested → resubmitted → approved/rejected → expired/reopened | Actor cannot approve own submission; revoked evidence invalidates relevant permission |
| Campaign editorial | draft → submitted → in_review → revision_requested/resubmitted or rejected/approved → published → paused/closed/expired | Published version immutable; amendment uses new draft; independent holds |
| Campaign funding | open/closed plus available/held | Reached target does not automatically deliver or authorize transfer; policy determines further acceptance |
| Donation intent | created → provider_pending → expired/failed/confirmed or requires_review | Expiry prevents new initiation, not ignoring late settlement; role/amount checks |
| Provider attempt | requested → submitted → pending/unknown → success/failed | Retry unknown only via status query/idempotent same reference; no client-authoritative payment |
| Money record | confirmed payment → posted → settlement pending/settled/disputed/reversed | Payment, provider settlement, fund reservation and actual delivery separately tracked |
| Beneficiary case | intake → verified/eligible → active → resolved/deceased/unreachable/withdrawn | Outcome change initiates review/hold, never silently redirects donations |
| Payout | draft → requested → reserved → in_review → approved/rejected/canceled → submitted → unknown/pending → settled/failed/returned | Maker-checker, current payee, restricted funds, reservations; void only before submission or with provider truth |
| Distribution | planned → allocated → executing → evidence_submitted → revision_required/verified → published → closed | Partial delivery tracked; proof and final reconciliation separate |
| Refund | requested → eligibility_review → reserved/approved or rejected → submitted → pending/unknown → settled/failed | Eligible remaining, original transaction, same-currency, no simultaneous payout/refund conflict |
| Reallocation | proposed → legal/purpose_review → consent/notice_complete → approved/rejected → posted → notified | No automated donor-intent change; category-specific policy |
| Mandate | proposed → authorization_pending → active → paused/cancelled/expired | Scheduled occurrence unique, provider authorizes, cancellation stops future charges |
| Risk case | reported → triaged → investigating → disposition → closed/appealed | Independent scope holds, human reviewer, retain audit |
| Domain | requested → DNS_pending → verified → TLS_pending → active → suspended/revoked | Verify DNS + verified tenant, unique domain, no arbitrary Host routing |
| Integration | configured → verified → active → suspended/revoked | scoped credentials, policy and consent, retry/replay control |

Do not model all dimensions as one status field. A published campaign may be collection-held while its prior disbursement is under review; a confirmed donation may not be settled; settled payout may not be delivered.

## End-to-end workflow register (20)

| ID | Workflow / initiating actor | Steps and guard | Output and failure recovery | FR |
|---|---|---|---|---|
| WF-01 | Public discovery | visitor → public projection → filter/sort → detail → check status and purpose | eligible CTA or ended/unavailable state; cache stale never authorizes checkout | FR-01,19 |
| WF-02 | Donor identity | guest or sign-up → verify channel → optional account → session/recovery/merge | immutable donation IDs; reject unowned claim; no mandatory marketing consent | FR-03,04,17,20 |
| WF-03 | Partner onboarding | applicant → submit legal/officer/contact/permit/payee → assigned KYB review → revise/approve/scope → invite staff | verified entity + membership; reject/suspend/expire; renew prior to eligible action | FR-08,10,20 |
| WF-04 | Campaign intake and publish | editor → choose template/type → story/consent/RAB/evidence → submit → assigned reviewer → approval → publish approved version | version & policy snapshot; revision/reject; public never sees draft; approval not automatic collection authority | FR-02,05,10,13 |
| WF-05 | Guest/registered one-time donation | validate active version, type, amount, fees/consent → create intent → hosted PSP → authoritative event → atomic post → receipt/outbox | pending/failed/expired/retry; late/mismatch/duplicate exceptions; only server counts genuine confirmation | FR-03,04,12,17 |
| WF-06 | Online and conditional offline reconciliation | reconcile posted attempts against provider settlement and bank → classify mismatch/batch/fee → independent review → close | unresolved difference held; import twice no duplicates; approved manual/offline trace if enabled | FR-03,12 |
| WF-07 | Fundraiser onboarding & share | approve eligible fundraiser → select canonical active campaign → unique link → donor visit → settled attribution → reversal adjustment | no private donor data or funds; invalid code ignored; revoked link disabled | FR-07,16 |
| WF-08 | Campaign amendment/closure | change request → evaluate materiality/purpose/target/deadline → review new version → publish or reject → notify → halt collection and triage pending attempts at close | old intent/version retained; overfund/underfund/deceased/unreachable enters restriction review; no silent transfer | FR-01,02,13,15 |
| WF-09 | Payout request and approval | validated campaign/payee/evidence → available check + lock + reserve → maker-checker → provider submit → reconcile result | reject/cancel release only when safe; unknown retains reserve; settled payout not delivered; return handled as new event | FR-10,11,12,14 |
| WF-10 | Distribution and proof | approved plan → field/vendor allocation → partial delivery/expense → submit evidence → redact/verify → publish update → notify → final close | rejected proof revised; no double counting; budget/milestone and legal-intent review at completion | FR-13,14,19 |
| WF-11 | Refund, reversal, reallocation | request or provider event → validate original/payment type/available funds and policy → reserve → independent approval → provider/ledger posting → reconcile/notify | original intent preserved; partial refund safe; chargeback shortfall escalated; reallocation only authorized | FR-12,15 |
| WF-12 | Stalled/exception funds | age rule/case outcome → queue + remind → review legitimacy, disbursement eligibility, donor terms and restrictions → documented lawful disposition | no timer moves money; hold/review/continue or approved refund/reallocation; no silent policy | FR-02,11,13,15 |
| WF-13 | Trust & safety | public report/internal signal → triage/assign → apply scoped hold → investigate/verify → decision/appeal → release/final action | public sees appropriate status only; maintain chain of custody, protected evidence/audit | FR-10,11,15 |
| WF-14 | Recurring giving (gated) | select schedule/purpose → provider mandate + consent → worker occurrence check → charge/result → receipt → cancel/pause/change | idempotent occurrence; unavailable purpose pauses, failed/unknown not blindly retried | FR-05,06,12 |
| WF-15 | Religious giving (individually gated) | type select → eligible authorized partner → type policy/calculator/intent → payment & restricted allocation → lawful distribution/proof | category disabled unless approved; no incompatible refund/move; qurban cutoff/stock, fidyah, wakaf and zakat distinct | FR-05,12,14,15 |
| WF-16 | Co-branding (gated) | eligible tenant → structured site config → preview/moderate → domain DNS/TLS verify → publish → canonical shared checkout → rollback/revoke | host injection and unverified domain denied; policy disclosure immutable; billing remains central approved flow | FR-08,09 |
| WF-17 | Marketing & communication | consent + allowed event/template → approved tenant configuration/budget → outbox/analytics/transactional delivery → dedupe → audit and opt-out | no sensitive ad signal, unlawful claim or unauthorized restricted ad spend; webhook retry safely | FR-16,17 |
| WF-18 | Donor request/support | own support/ticket → verify requester → route to authorized staff → resolution/appeal → privacy/receipt recovery | support cannot execute money actions; necessary service communication separate from marketing | FR-04,15,17,20 |
| WF-19 | Institutional grant (later) | approve corporate entity/contract → proposal/award → restricted budget/matching rule → milestones/reconciliation → report/close | actual sponsor money before matched claim; scoped data, no employee disclosure or unapproved branding | FR-18,19 |
| WF-20 | Platform configuration & incident | authorized config proposal, review/approve → effective version/flag → audit/monitor → pause/rollback/reconcile if unsafe | no self-approved high-risk change; fail closed, secret rotation, legal review and verified restoration | FR-20,11,12 |

## Payment and payout state sequence

```mermaid
sequenceDiagram
  participant D as Donor
  participant A as SR application
  participant P as Approved PSP
  participant J as Journal and outbox
  D->>A: Create intent with valid campaign and quote
  A->>P: Initiate with stable idempotency key
  P-->>A: Reference and pending
  P->>A: Signed event or status query result
  A->>A: Validate expected transaction, currency and amount
  alt Valid authoritative confirmation
    A->>J: Atomic event dedupe + balanced posting + outbox
    J-->>A: Commit
    A-->>P: ACK
    A-->>D: Confirmed status and receipt access
  else Mismatch / late after closure / uncertainty
    A->>J: Persist exception and protected evidence
    A-->>D: Review / pending, no fabricated success
  end
```

```mermaid
flowchart TD
  R[Payout request] --> V{Eligible purpose, verified payee, proof?}
  V -->|No| X[Return or reject with reason]
  V -->|Yes| L[Lock fund and create reservation]
  L --> C{Independent checker approves?}
  C -->|No| U[Release reservation if no submission]
  C -->|Yes| S[Recheck policy and submit once]
  S --> P{Authoritative result}
  P -->|Unknown| Q[Retain reservation and query]
  Q --> P
  P -->|Failed or returned| F[Reconcile and release or reverse]
  P -->|Settled| J[Post journal and reconcile]
  J --> E[Collect and verify actual delivery evidence]
```

## Negative scenario coverage (must become tests)

| ID | Scenario | Required state/result |
|---|---|---|
| EC-01 | Double click, refresh, webhook redelivery, concurrent workers | exactly one accepted payment/post/notification logical event; duplicate acknowledged safely |
| EC-02 | Browser success while PSP pending; invalid signature; wrong amount/currency/merchant | no confirmed display/posting; reject forged event; exception for authoritative mismatch |
| EC-03 | Valid late payment after expiry, hold or closure | reconcile real money, preserve original snapshot, route to policy review/refund; never silently delete or misclassify |
| EC-04 | Out-of-order provider success/fail/reversal | apply monotonic event model and provider truth; stale fail cannot erase paid; reversal separately journaled |
| EC-05 | Two payouts/refund against same available fund | serializable reservation/constraint; only amount within available; no double release |
| EC-06 | Payee changed after request, expired KYC, risk hold before submission | revalidate and block; approval invalidated, re-review after resolution |
| EC-07 | Payout timeout, provider returned transfer or chargeback after delivery | unknown remains reserved; query and reconcile; shortfall exception; no second money action by assumption |
| EC-08 | Beneficiary dies or need ends mid-campaign; surplus/goal missed | stop/review collection as policy requires, protect remaining donor intent, qualified disposition and notice |
| EC-09 | Restricted zakat/wakaf/qurban moved to general cause | block unauthorized transfer/refund; require category-specific approved handling |
| EC-10 | Tenant header/ID forged, revoked membership, direct file URL | deny server-side, expire/deny scoped access, record sanitized security event |
| EC-11 | Private media leaked through cache/search/export/webhook | prevent projection; halt/revoke access, investigate exposure, rectify and notify per law |
| EC-12 | Domain ownership lost, hostile redirect, malicious upload/HTML | deny domain/config or quarantine asset; safe fallback |
| EC-13 | Marketing consent withdrawn between queued and sent, sensitive URL | recheck at dispatch; suppress optional event; no ad workaround |
| EC-14 | Recurring mandate canceled during run, provider unknown | no new future charges; in-flight result reconciled separately; occurrence unique |
| EC-15 | Offline import shares reference with online payment | deduplicate or review; separate source totals; no fabricated receipt |
| EC-16 | Unapproved campaign/feature toggled via API/UI stale, concurrent edit | server deny, version conflict, gated feature default disabled |
| EC-17 | Backup restore after accepted money event | reconcile authoritative provider events and deterministic replay; no double post; audit verifies recovery |
| EC-18 | Delivery proof rejected/partial, duplicate beneficiary count | maintain pending/partial; revise or reject, do not claim completed impact |
| EC-19 | Sponsor promise missing settlement, ad allocation unapproved | no matching credit/expenditure; separate contract and confirmation, restricted budget safe |
| EC-20 | Anonymous donor asks receipt/export, wrong contact, support agent attempts payout | verify claimant; private data not exposed; support lacks payout privilege |

Every workflow/edge case is a proposed contract pending P0 signoff. Implement tests using synthetic fixtures, provider sandbox and actual database concurrency, never production donor data.

## Proposed walkthrough for one shared program

Use a fictional ambulance program to exercise the existing workflows. The first launch cause remains an owner decision. A shared fleet appeal promises eligible operating support. A reserved trip promises an identified service subject to the approved terms. Keep the two purposes distinct throughout the exercise.

| Event | Expected response | Workflow |
|---|---|---|
| A representative requests a ride. | Record receipt privately. Explain what the reviewer still needs. Acknowledgment alone grants no publication authority. | WF-04, WF-13 |
| The donor returns from another campaign. | Show the new purpose, amount and applicable method. Require confirmation of any carried choice and refresh expired quotes. | WF-01, WF-05 |
| The browser closes and the provider response is delayed. | Recover the original attempt through a verified channel. Repeated notices for that transfer yield one posting. A second settled transfer gets its own record and review. | WF-05, WF-06 |
| The operator pays for a repair. | Tie the expense to the approved budget. A paid invoice supports an expense claim. A return-to-service record supports vehicle availability. Neither identifies a completed ride. | WF-09, WF-10 |
| A reserved ride is canceled or disputed. | Keep the service unresolved and open a private support case. Review the original restrictions before a refund or reassignment. Preserve the payment history. | WF-10, WF-11, WF-12, WF-18 |
| The recipient disputes a published update. | Protect affected material, review the report and publish a dated correction where authorized. A financial correction requires its own evidence. | WF-10, WF-13 |

**Open question.** If assistance is urgent and no gifts have cleared, who can authorize dispatch and which budget covers the shortfall? Resolve under OQ-013 and OQ-015 before promising a service.

## Giving routines

**Proposal · WF-17 and WF-14.** The donor controls each routine. A shared invitation opens a public program. Joining a family activity requires no public membership record. Use these synthetic cases when reviewing [FR-04, FR-05, FR-06 and FR-17](../../PRD.md#giving-together).

| Situation | Expected outcome |
|---|---|
| The donor selects a reminder ten minutes after Subuh. | For a fictional local timetable of 04:32 today and 04:33 tomorrow, preview 04:42 and 04:43 in the selected zone. Show the date, source and city. Recalculate after a confirmed city change. |
| The timetable is stale, the selected day does not exist or a reminder falls within quiet hours. | Explain the skipped occurrence. For a monthly choice of the 31st, preview the next eligible month. Never send a backlog or move an automatic debit. |
| Two workers process one reminder, or the donor presses skip before dispatch. | Recheck current version and permission at dispatch. Deduplicate by routine and local occurrence. Skip affects that reminder only. Pausing suppresses future reminders until resumed. |
| A donor changes time zone or stops reminders while one is queued. | Invalidate old queued work and preview the next eligible local date after an edit. Suppress unsent reminders after opt-out. Show any separately active payment plan. |
| A donor opens a message after the campaign closes. | Show the closure and approved update. Pause future prompts for that program. Require a new choice for a different destination. |
| A donor stops automatic giving while a charge is in flight. | Follow EC-14. Display the provider result separately. Preserve independently requested reminders and give a direct way to stop them. |
| Payment status is unknown when a reminder opens. | Offer recovery of the original attempt. Opening the message creates no payment, receipt or donation history entry. |

Timing examples are fictional. The accepted timetable, channel policy, quiet hours and provider cutoff remain open under OQ-009 and OQ-018.
