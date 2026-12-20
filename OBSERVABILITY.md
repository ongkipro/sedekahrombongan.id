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
