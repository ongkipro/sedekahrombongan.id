# Authorization, data ownership and separation-of-duties contract

Version 0.2 · 2026-12-21 · Proposal. See [PRD](../../PRD.md) FR-04/07/08/10/11/12/13/14/15/16/17/18/19/20. Authentication is not authorization. Use deny-by-default role + resource/tenant assignment + business state + explicit policy/consent. Public records are curated projections. Never include medical/client identity or live donor data in fixtures.

## 1. Role/action matrix

Symbols: R read, W create/edit or request, A independent review/approval, E authorized execution, S own/assigned/scope only, — no permission. Public reading applies only to curated public fields. Multiple role membership never permits same actor to approve own high-risk request. Proposed role names; exact staffing approval OQ-012.

| Action | Donor | Fundraiser | Partner admin/editor | Field officer | Verifier / trust | Finance maker | Finance checker | Support | Auditor | Platform admin |
|---|---|---|---|---|---|---|---|---|---|---|
| Public campaign, reports | R | R | R | R | R | R | R | R | R | R |
| Own donation, receipt, consent | R/W S | own only | authorized aggregate | — | case scope | transaction scope | transaction scope | ticket scope | scoped R | no default PII |
| Fundraiser link + aggregates | — | R/W S | R S | — | case scope | aggregate R | aggregate R | ticket scope | scoped R | configure only |
| Partner onboarding/membership | — | — | R/W S | — | A S | payee R | payee R | ticket scope | scoped R | policy/grant review |
| Draft campaign/update | — | — | R/W S | assigned evidence W | R/A S | approved budget R | approved budget R | ticket scope | scoped R | CMS config only |
| Publish campaign after review | — | — | request S | — | A S | — | — | — | R | approved publication policy, no bypass |
| Confidential evidence | own submission | — | assigned R/W | assigned R/W | assigned R/A | minimum payee/budget R | minimum payee/budget R | minimized ticket R | scoped audited R | no default R |
| Case and delivery proof | allowed own update | — | W S | W S | A S | linked evidence R | linked evidence R | ticket scope | R | no default R |
| Hold/review/investigation | own report | own report | request/report S | report S | A S | request/execute scoped freeze | independent release check | escalate | read-only | emergency gate audited |
| Payout request | — | — | W S | — | eligibility review | W/reserve S | R/A S | — | R | — |
| Payout execution | — | — | — | — | no unilateral E | E only after approval under service identity | A (not own request) | — | R | — |
| Refund/reallocation | request S | — | request S | — | case/purpose review | prepare/reserve E after A | independent A | escalate | R | — |
| Reconciliation/period close | — | aggregate own | R S | — | risk exception R | W S | A S | — | R | no financial override |
| Data export / integrations | own export | aggregate own | approved consented scope | — | case-specific | finance scope | finance scope | own ticket scope | scoped audited R | config with approval |
| Policy, role, feature or fee edit | — | — | tenant low-risk config | — | review assigned | propose finance config | independent check | — | R | W/A separated |
| Corporate program | donor view public | aggregate if linked | approved agreement scope | assigned | verification | grant transaction scope | grant approval | ticket scope | R | configure only |

Corporate operator: own agreement/program reports and authorized proposal/milestone actions; no donor PII or cross-company data. Beneficiary/representative: own protected consent/evidence through verified workflow, not public identity. Service principals: narrowly scoped provider callback, outbox, scheduler and projection identities; not staff superusers.

## 2. Authorization evaluation

1. Authenticate or explicitly classify allowed guest request; verify session/CSRF/anti-replay as applicable.
2. Resolve resource via server-controlled ID and tenant ownership/approved domain mapping. Never trust arbitrary tenant_id or forwarded host in client payload.
3. Check active membership, permission, assigned resource and state; high-risk actions reauthenticate/MFA and check fresh eligibility.
4. Check purpose policy, legal gate, consent, field-level data access, hold and segregation-of-duties (same human identities even with multiple accounts).
5. Enforce server result on query, mutation, file read, export, async job and API; UI hides/restricts actions but is not authority.
6. Audit decision/action with safe identifiers, log denial class (not sensitive payload), redact public/error responses. Service calls re-evaluate beyond UI state; revoke keys/session/grants promptly.

## 3. Data classification / permitted projection

| Class | Examples | Access / retention |
|---|---|---|
| Public | approved name/brand, redacted campaign title/story, approved fund totals, audited reports, consented display name | curated projection, moderation and publishing rights; cache only this class |
| Restricted operational | tenant campaign drafts, payout amounts and references, internal workflow status, support ticket | tenant/role/assignment; audit, least privilege, encrypted transport/storage |
| Confidential identity | contact, bank/account, KYC/KYB, legal records, consent, employee info | specific purpose-limited access, short-lived object URLs, no raw logs/search/caches |
| Sensitive | medical, minor, vulnerable case, investigation, religious inference, explicit privacy claim | strictly assigned reviewer/authorized professional; redaction and permission separate; no ad transmission |
| Secret | passwords/MFA tokens, provider signing key, API tokens, backup credential | secrets manager/hashes as appropriate, never exported to repo/client/log |
| Financial records | immutable journals, payment/reconciliation/receipt evidence | scoped finance/auditor; legally approved retention, corrections linked; no unaudited deletion |

Data inventory must identify legal controller/processor and lawful basis, processing agreements, geography/cross-border basis, retention and deletion/hold policy, request handling, redaction, export and incident contacts; no arbitrary numeric retention chosen here. Optional advertising processing requires permission plus platform policy and suppression of sensitive inference. No copying production records into dev/staging, screenshots or public GitHub.

## 4. Required negative checks

- AUTH-01 forged tenant/resource ID blocked for read/write, files/search/exports/async jobs.
- AUTH-02 revoked or expired role/partner fails immediately for privileged mutations; cached permissions cannot bypass.
- AUTH-03 same human maker/checker denial despite multiple role memberships; policy changes invalidate stale approval.
- AUTH-04 privileged admin does not receive automatic KYC/medical/payout access; approved break-glass logged, time-limited and reviewed.
- AUTH-05 donor receipt claim requires proof of ownership; public anonymity can't leak through list/export/log/cache.
- AUTH-06 no marketing data when optional consent absent/revoked; no sensitive data even with consent where platform prohibits.
- AUTH-07 signed webhook must verify provider/account and scope; spoof/replay/SSRF blocked.
- AUTH-08 export includes only minimum fields, explicit authorized purpose + scope, and audit; downloadable file time-limited.
- AUTH-09 recovery/role/verified payee update triggers strong verification, session/key revocation and independent recheck.
- AUTH-10 support, field and fundraiser cannot approve money or read entire partner/donor population; audit role cannot mutate.
- AUTH-11 public media publication must have independent approved consent and moderated redaction, not merely upload.
- AUTH-12 audit logs preserve actor + reason + old/new state, no secrets or identity/medical payload; tamper attempt fails.

Before implementation fix actual policy, permissions, staff boundaries, emergency review and data governance with the owner and qualified reviewers (OQ-006/009/012). Use generated role/resource fixtures and all negative test cases in release gates.

## Representative and recipient walkthrough

**Proposal for SR-P0-04 · FR-13 and FR-14.** Test one fictional case with three people. The representative files the request, the recipient controls the permitted disclosure and the assigned reviewer examines the evidence. Confirm actual authority under OQ-016, especially for minors or people who need a legal representative.

| Attempt | Expected result |
|---|---|
| An applicant presents a tracking reference without proof of access. | Offer private recovery. Reveal no case details or medical information. |
| A verified representative checks an assigned request. | Show the permitted status and next action. Assess permission to publish or attest to receipt separately. |
| A field officer records completion while the recipient disputes it. | Preserve both reports and the role of each reporter. Route the disputed claim for review. |
| A recipient withdraws permission for an image. | Remove the affected public projection and invalidate cached copies under the approved policy. Keep financial audit access limited to authorized roles. |

For each step, verify the same scope in the UI, direct resource access, exports and background jobs. Record the decision and reason without copying private evidence into operational logs.

## Shared invitations and private routines

**Proposal · FR-04.13, FR-17.11.** An inviter can share the approved program and public report. A recipient chooses their own amount, channel and schedule. Test that an inviter cannot list participants, inspect individual gifts or change another person's routine. The donor must verify access before viewing or changing a private schedule. Support may inspect an authorized delivery outcome and reason class. Keep prayer preferences, city and individual activity out of shared links, partner exports and advertising audiences. Recheck permission before dispatch under EC-13.
