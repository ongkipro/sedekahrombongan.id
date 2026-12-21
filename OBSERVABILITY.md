# Observability and incident response

Version 0.1 · proposed runtime design, no deployed instrumentation · 2026-12-20

Purpose: protect donor experience and financial integrity, expose operational bottlenecks without leaking private data. Final tooling, SLOs and owners depend on DECISIONS.md OQ-007/009/010/012.

## Instrumentation contract

Use structured, redacted logs with timestamp, environment, trace/correlation ID, route/template, domain event ID, stage, tenant opaque ID where authorized, sanitized error class and latency. Payment provider IDs are sensitive operational identifiers and should be scoped; never log full webhook bodies by default. No names, email/phone, bank/ID numbers, medical data, tokens, ad-sensitive purpose, raw URLs/query strings or credentials in logs/traces/analytics. Restricted audit records are separate from operational logs with controlled access and retention.

Instrument request, queue job, outbound integration and financial journal boundaries; preserve trace context and unique event IDs, use metrics with bounded cardinality, avoid per-donor labels. Use first-party aggregate telemetry and consent-aware optional advertising analytics (FR-16); no sensitive data leakage via third-party error tools.

## Candidate dashboard and alerts (proposals; tune with sandbox/pilot)

| Signal | Measurement / initial alert proposal | Response |
|---|---|---|
| Public availability | synthetic key routes; 3 consecutive failed checks in 5 min | Inspect deployment, cache, DB/read model; serve clear degraded status |
| API error and latency | sustained 5xx >2% for 5 min; p95 latency breach against agreed budget | Correlate traces, isolate fault, throttle or rollback safely |
| Payment confirmation | pending age / success / mismatch / duplicate by method and provider | Verify PSP incident and authoritative status; pause affected method if integrity uncertain |
| Ledger balance | any unbalanced journal or unexplained money difference | Critical immediately: disable affected money mutation, alert finance/security, preserve evidence; reconcile before resumption |
| Reconciliation | unmatched event or statement, amount and aging; any unexplained mismatch in daily close | Queue owner action; freeze implicated payouts until resolved |
| Payout and refunds | pending/unknown ages, duplicate detection, failed/held count | Query provider; no blind retry; inspect reservation and maker-checker |
| Webhook/worker | oldest message age >5 min or repeated failure; duplicate/mismatch counts | Retry idempotently, dead-letter review, backpressure and provider status |
| Authorization/security | denied cross-tenant probes, unusual admin login/role/fee/payee change | Investigate scoped event; revoke/rotate and preserve audit evidence if indicated |
| Verification/distribution | overdue reviews, missing evidence, aged held funds, appeal queue | Assign operations reviewer; no auto-release |
| Notifications | delivery failures, retry exhaustion, consent-suppression count | Fix provider/template; no unauthorized resend |
| Data and backups | backup expiry/failure, restore drill result, migration health | Escalate to engineering; halt high-risk deployment |
| Accessibility/performance | core web vitals by route/device, synthetic accessible journey | Prioritize regression; do not claim field data before actual measurement |

## Operational targets

Proposed initial availability 99.9% monthly core, p75 LCP ≤2.5s/INP ≤200ms/CLS ≤0.1 (public mobile), RPO ≤15 min and RTO ≤4h, zero unexplained imbalances. These are targets, not measured or promised. Confirm capacity, provider SLAs, recovery design, staffing and data retention before accepting targets (PRD NFR-01–08).

## Incident workflow

Severity: SEV1 money integrity, unauthorized exposure, confirmed fraud, complete checkout outage; SEV2 significant degraded processing; SEV3 isolated noncritical defects. Assign engineering+operations incident commander; finance/compliance own money/rights decisions. Actual contacts and SLA pending.

1. Detect and acknowledge; pause risky functionality via audited flag, not deleting or altering financial history.
2. Triage with scoped evidence; confirm scope/tenant, event IDs and provider truth; restrict impacted access, preserve artifacts.
3. Mitigate and communicate verified status to authorized stakeholders and affected users; legal/security determine applicable notification duties.
4. Reconcile all pending provider events, ledger, holds, payout/refunds before resuming; do not replay uncertain charge.
5. Document root cause, incident timeline, owner, corrective actions, test and follow-up; report redacted summary.

Require tabletop and sandbox drills for duplicate callbacks, provider outage, payout uncertainty, restore, cross-tenant leakage and sensitive log payload prior to launch. Monitoring and incident drills have not run because runtime is absent.

## Deep-audit operational checks (Proposal, 2026-12-21)

Align workflow IDs and financial vectors with [workflow/state contracts](docs/architecture/workflow-state-contracts.md), [financial contract](docs/architecture/financial-contract.md) and [authorization contract](docs/architecture/authorization-contract.md).

| Signal | Detect and respond |
|---|---|
| Late/out-of-order/mismatched payment | Count, amount and age by safe provider class; any mismatch enters reviewed exception, do not accept blind allocation |
| Unknown payout/refund and reservations | Oldest unresolved operation, reserved amount and reconciliation lag; high-risk status query, freeze unsafe outflow, no double retries |
| Restricted funds/period closure | Unexplained negative available, duplicate journal, unbalanced postings or unapproved transfers: SEV1, pause impacted money mutations; finance reconciliation |
| Stale campaign/partner verification | Expiry, review queue/hold age, missing evidence, delayed re-verification; notify authorized staff and enforce category/status gate |
| Stalled/surplus/closed funds | Age, unallocated amount and case outcomes; open eligibility review with notices, never timer-controlled disposal |
| Publication/data confidentiality | Unexpected unapproved page/index/media/analytics event; remove exposure, revoke URLs/cache/keys, assess incident per policy |
| Ads/promotion | Spend vs approved cap, attribution dedupe, consent suppression and disallowed event count; disable offending integration/spend |
| Recurring/fulfillment | Duplicate/failed occurrences, cancellation race, late/failed qurban reservation, partial delivery evidence; pause and reconcile |
| Domain and integrations | TLS/DNS challenge, invalid host attempts, webhook dead letters and signature/replay failure; revoke unsafe mapping, throttle |
| Legal/reporting | Due report/permit renewal, control gate misconfiguration; alert assigned owner and suspend affected regulated functions |

Define thresholds, escalation recipients, quiet hours, retention and provider SLA after pilot (not hard-coded competitor policies). Alert indexes must not expose donor names, medical data, sensitive campaign/referrer or bank identifiers. Incident evidence is access-restricted and reconciled against provider/bank before reopening. Exercise EC-01–20, V-01–20 and AUTH-01–12 where relevant. No metrics currently measured.

## Signals for the proposed donor journey

Use synthetic exercises first. Define the observation window, update deadline and escalation owner before a pilot. Pair each count with its denominator and display the cutoff. If the denominator is zero, report the measure as unavailable.

| Signal | Unit and denominator | Proposed response |
|---|---|---|
| Unresolved payment attempts | Distinct attempts still unknown at the method-specific deadline divided by attempts due for verification in the window | Finance checks the provider and reconciliation queue. Count repeat notices separately. |
| Report balance mismatch | Published campaign snapshots that fail reconciliation divided by snapshots checked for the same cutoff | Finance reviews adjustments and pauses the affected publication until explained. |
| Missing service evidence | Deliveries due for review without accepted evidence divided by deliveries due in the window | Operations reviews overdue cases and distinguishes disputed from missing evidence. |
| Stale updates | Active programs past their agreed update date divided by active programs with an update due | The program owner checks the publication queue and exposes the last verified date. |

Use aggregate counts for these signals. Measure donor comprehension through the [task protocol](PRD.md#proposed-comparison-protocol). Ticket volume alone cannot answer whether a donor understood a commitment.

## Routine health

**Proposal.** Count due reminders by dispatch outcome, including stale timetable, quiet hours, donor skip, withdrawn consent, duplicate suppression and channel failure. Distinguish sender acceptance from confirmed delivery. Track scheduled charges separately from reminders and reconcile each to its own authoritative result. A reminder that triggers a debit, a duplicate payment or a message dispatched after effective opt-out requires immediate investigation. Suppress the affected operation and preserve evidence. Use aggregate counts without prayer preferences, exact reminder times, city or donor identifiers.
