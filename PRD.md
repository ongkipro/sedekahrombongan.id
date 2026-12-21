# Product Requirements Document — Sedekah Rombongan

**Version:** 0.4 · Product definition draft · 2026-12-22 (WIB)

**Product:** sedekahrombongan.id (SR)  
**Authority:** Product direction confirmed by the owner in discussion; release scope, policies, and technical selections below are proposals pending approval. This is not a statement of current implementation or regulatory clearance.

## 1. Product thesis

**Positioning · DEC-003 and DEC-004.** Sedekah Rombongan means giving together. The primary audience is Muslims in Indonesia who want to make sedekah a regular part of life, whether they give privately, with family or with a wider community. General humanitarian programs welcome anyone. AmalSholeh is the primary reference for the mission, community tone and experience of choosing a program. SR should feel familiar to someone making a first sedekah and useful to someone returning to follow a cause. Kitabisa, Salam Kitabisa and the wider benchmark inform operational requirements. SR develops its own identity, content and interface.

**Proposed mission.** Help Muslims build a habit of giving together. Let each person choose a need, invite others to help and follow what their combined gifts made possible.

A donor arriving from a shared link should understand the same promise as someone browsing the catalog. For a pooled program, explain the allocation rule and reporting period. For an individual need, explain the service and who may confirm it without exposing private details. The donor can give once, find a receipt and follow updates without accepting a subscription or marketing contact.

**Open questions.** Which needs and Muslim communities should the first pilot serve? Will the operator run all programs, curate authorized partners or do both? Who can verify a case, approve a public story and confirm receipt? Resolve these under OQ-001, OQ-002, OQ-010, OQ-013, OQ-015 and OQ-016. [Decision register](DECISIONS.md)

SR connects donors, verified fundraisers, qualified organizations, beneficiaries, field teams, and eventually institutional partners. It must make giving easy while preserving donor intent, beneficiary dignity, accurate financial records, accountable disbursement, and independently reviewable evidence.

**Problem:** Donation pages alone do not solve trust, verification, recurring giving, distribution, financial reconciliation, fund restrictions, or sustainable partner fundraising. Smaller organizations often lack integrated technology and operational workflows.

**Goals:** trustworthy discovery and giving; accessible mobile-first experience; clear donation-to-impact traceability; verified and accountable campaigns; a unified platform for authorized partner operations; Islamic giving categories with explicit eligibility and purpose; incremental expansion without weakening financial or data integrity.

**Non-goals:** peer-to-peer lending, investment, securities or profit-sharing, general wallet issuance, insurance underwriting, speculative finance, unauthorized collection/distribution of zakat or wakaf, unconditional guarantee of third-party individual claims, coercive donor acquisition, cloning competitor UI. Do not sell or exploit donor data.

### Giving together

**Proposed experience.** A family chooses a clean-water program. One person shares the approved program link in a family chat. Another gives once. A third asks for a reminder after Subuh and decides each morning whether to give. Everyone can read the same dated report. Each person's amount, payment status and schedule stay private.

| Donor intention | Proposed experience | Acceptance check |
|---|---|---|
| Give together · FR-01.1, FR-01.2, FR-19.11 | Share a program with a short invitation. Show the program goal or pooled purpose, verified progress and latest update. | Two visitors follow the same link and give independently. The public total follows its stated accounting basis. The sender cannot see who opened the link, gave or skipped. Label totals as program-wide. |
| Give after Subuh · FR-05.14, FR-04.13 | Choose a program, days and either a fixed local time or an approved local Subuh time with a chosen delay. Preview the next occurrence and its time zone. | A donor can select a city without granting GPS access. A fixed clock time is labeled as personal. A missing or stale timetable pauses prayer-relative reminders until restored or the donor chooses a fixed time. |
| Give regularly · FR-04.13, FR-17.11 | Choose daily, selected weekdays such as Friday, or a monthly date. Offer a reminder with a direct route to review and give. | A reminder can be skipped, paused, edited or stopped. Opening it creates no payment. Preview what happens in shorter months before saving. |
| Give automatically · FR-06.10–14 | Where approved, show a separate provider authorization for a fixed amount, schedule, purpose and payment method. | The donor can state the next charge, amount, time zone and cancellation terms. A reminder or shared link never supplies payment consent. Each successful occurrence produces one linked receipt. |
| Follow the outcome · FR-04.11, FR-14.13 | Return to personal receipts and a shared progress report with dated activity, expenses and delivery evidence. | A visitor can explain what the program delivered without seeing private donor activity or a recipient's medical record. |

**Proposed sequencing.** Test a shared link and one-time gift in P1. Use P2 for reminder-only routines and reviewed Subuh timing. Keep automated collection under the P3 provider mandate gate. The owner can prioritize the reminder experience independently under OQ-010. The same cause can support a private one-time gift throughout. [Schedule scenarios](docs/architecture/workflow-state-contracts.md#giving-routines) · [Open decisions](DECISIONS.md#open-details-for-giving-routines)

## 2. Evidence and benchmark

The original public documentation review dates to 20 December 2026. The [evidence register](design/refs/competitive-evidence.md) adds signed-out observations through 22 December and maps F01–F31 to the requirements below. Benchmark priorities are research hypotheses. Section 5 governs proposed delivery phases.

| Evidence | Observed capability | Implication for SR |
|---|---|---|
| [Amalsholeh about](https://www.amalsholeh.com/page/about), [FAQ](https://www.amalsholeh.com/page/faq) | Muslim-focused platform, verification, campaign management | Islamic positioning; structured campaign operations |
| [Amalsholeh co-branding](https://help.amalsholeh.com/apa-itu-co-branding/), [custom domain](https://help.amalsholeh.com/setup-co-branding/) | Partner-specific fundraising sites, branding, payments | Multi-tenant partner capability as a later proposal |
| [Amalsholeh Meta events](https://help.amalsholeh.com/panduan-lengkap-pengisian-meta-event/), [webhooks](https://help.amalsholeh.com/fitur-webhook-untuk-integrasi-third-party/) | Marketing integrations and donation-success webhooks | Consent-aware, server-confirmed attribution and integration |
| [Kitabisa verification](https://amanah.kitabisa.com/2026/06/16/bagaimana-kitabisa-memverifikasi-keaslian-sebuah-penggalangan-dana/), [transparency](https://amanah.kitabisa.com/blog-kitabisa/transparansi/) | Identity, document, field investigation, updates | Trust and safety must be a core product domain |
| [Kitabisa disbursement rejection](https://amanah.kitabisa.com/2026/09/10/mengapa-permintaan-pencairan-saya-ditolak-2/), [donor protection](https://amanah.kitabisa.com/2026/06/16/garansi-donasi-kitabisa/) | Evidence checks, restricted payout, policy-based refund/reallocation | Controls before and after money movement |
| [Kitabisa automatic giving](https://donasiotomatis.kitabisa.com/menu/home), [annual report portal](https://laporan.kitabisa.com/) | Recurring schedules, published financial-report index | Retention and evidence-based reporting |
| [Kitabisa ORG](https://www.kitabisa.org/) | Institutional funding, CSR, impact measurement | Future institutional extension |
| [Salam Kitabisa FAQ](https://salam.kitabisa.com/faq), [terms](https://salam.kitabisa.com/terms) | Curated Islamic campaigners, partner pixel, limited donor data with consent | Direct niche competitor; privacy must constrain integrations |
| [Amalsholeh terms](https://site.amalsholeh.com/syarat-ketentuan/), [Kitabisa fee explanation](https://amanah.kitabisa.com/2026/10/30/biaya-usaha-pengumpulan-sumbangan-dan-biaya-layanan-pembayaran-pada-donasi-di-kitabisa/) | Both describe standard 5% collection/operational allocation, with different exemptions/payment costs | Benchmark only; SR fee model is not approved |

These are public descriptions, not authenticated backend inspections. No competitor conversion rate, traffic, internal stack, market share, or profit is inferred. Public scale metrics have different definitions and dates. Do not claim parity or implementation based on benchmark alone. Design references and capture gaps: [design/brief.md](design/brief.md).

## 3. Audience and roles

Start research with Muslims who already give after Subuh, people who want a regular routine and people who invite family or friends to help. Ask each person how they organize giving today, what they want to keep private and what they would expect a reminder to do. These are proposed interview groups. Frequency and demand remain unmeasured.

| Actor | Primary job | Access boundary |
|---|---|---|
| Visitor / guest donor | Find verified causes, donate, receive receipt | Public and own checkout only |
| Registered donor | Track own donations, updates, preferences, recurring mandates | Own data; explicitly public campaign evidence |
| Fundraiser | Share approved campaigns, monitor attributed performance | Own links and aggregated/authorized data |
| Partner owner | Manage organization, staff, campaigns, reports and payout requests | Own tenant only |
| Partner campaign editor | Draft campaign, evidence, updates | Assigned tenant and permissions |
| Beneficiary / representative | Provide consent, eligibility and evidence via protected workflow | Own case; no mandatory public account |
| Field officer / volunteer | Review assigned case, document delivery | Assigned case only; redacted public outputs |
| Verifier / trust & safety officer | Review organizations/campaigns, investigate incidents | Scoped queues, reasoned decisions; no unilateral payout |
| Finance preparer / approver | Reconcile, review, authorize/execute permitted payouts/refunds | Maker-checker separation; immutable records |
| Donor support officer | Resolve tickets and guide donors | Least-privilege ticket access |
| Corporate partner | Review own proposals, funding and impact | Own institutional programs only |
| Auditor | Inspect reports, evidence, financial history | Read-only scoped access |
| Platform administrator | Configure roles, policies, feature flags | Strong authentication, audited actions; no default financial override |

## 4. Product taxonomy and journeys

**Giving types** (fund restrictions, independently of cause category): general donation/sedekah, infak, zakat, wakaf, qurban and fidyah; recurring giving is a scheduling mode. Religious categories are GATED until authorized organizations, applicable rules and fund handling are approved. Recurring is a schedule, not a legal fund type.

**Cause categories:** medical/health, orphan/dhuafa support, education, mosque/pesantren, disaster, humanitarian relief, basic needs, livelihood, food/water/sanitation, environment, infrastructure. Public donation remains inclusive; avoid assigning a donor's religion based on a campaign.

**Key journeys**

1. Discover → inspect campaign/organizer/legal-purpose details → choose amount → review fees and consent → PSP payment → confirmed receipt → updates/impact.
2. Partner onboarding → verify entity and officers → configure tenant permissions → draft campaign and evidence → moderation → publish approved version → operate and report.
3. Donor chooses fundraiser link → same canonical program → payment → attributed settled transaction, no independent claim on restricted money.
4. Campaign owner requests payout → verified destination & balance check → substantiation and maker-checker review → authorized payment → reconciliation → delivery evidence → public redacted update.
5. Suspicious report / stalled funds → triage → hold or investigation → documented decision, donor communication, legally permitted refund/reallocation → ledger/reports.
6. Donor chooses a routine → sets a reminder and reviews each gift manually, or explicitly opts in to automatic giving → authorized provider mandate → execution/receipt → retry or pause notice → cancel at any time subject to executed transactions.
7. Authorized religious partner → approved purpose and category policy → distinct fund stream → category-specific delivery evidence.
8. Institutional partner (later) → proposal → approved allocation → milestones → impact and financial reporting.

The public experience will evaluate Kitabisa as a UI/UX candidate under PROP-008. The staff dashboard starts from Volum Admin under DEC-005. Use the [design brief](design/brief.md#reference-choices) for the role of each reference.

## 5. Scope and phases

The owner confirmed the destination, not the release sequence. Proposed delivery stages:

- **P0 Definition and gates:** approve launch entity/brand rights, legal/fund-flow model, requirements, visual direction, technology selection, testable contracts.
- **P1 Safe core (proposed first production slice):** curated campaigns from authorized operators; public discovery and checkout with licensed PSP, transaction ledger, receipts, verification, payout, evidence, support and audit; mobile-first responsive web. Use IDR, local time display and no self-issued stored value. Sandbox until operational/legal gates pass.
- **P2 Partner and growth:** reminder-only giving routines and approved Subuh timing, verified organizations, role-scoped workspace, fundraiser links, donor lifecycle, reporting, consent-aware analytics, partner webhooks; roll out controlled pilots.
- **P3 Expansion:** co-branding, domain verification, recurring provider mandates, additional religious products with independent approval; institutional and field operations where required.
- **P4 Ecosystem:** advanced CSR/impact, integrations, richer personalization and optional native apps after data-supported need. Do not launch all financial categories at once.
- **GATED:** wallet/stored-value, collection on behalf of third parties, zakat/wakaf/qurban/fidyah, cross-border processing/delivery, financial guarantees, fundraising compensation and AI decisioning require specific compliance, security, and operational signoff.

Phase labels are priorities and dependencies, not committed dates or estimates. P1 requires manually curated operator/approved pilot partner profiles, verification, scoped access and all financial controls; P2 adds self-service onboarding, delegated partner operations and fundraiser growth. P1 general donation/sedekah is not exempt from operator/permit approval; other religious types remain independently gated. P3 payment mandates and co-branding remain disabled until reviewed. FR-18 corporate grants remain P4; limited operational field work in FR-13/14 is needed in P1/P2.

## 6. Numbered functional requirements and acceptance criteria

All requirements are target outcomes; Phase assignments are proposals. AC means acceptance criterion. Every outcome must later map to tests in TASKS.md; never mark complete solely because this document exists.

### FR-01 — Public platform (P1)
- FR-01.1 Discover campaigns by cause, approved status, search, and category; canonical shareable URL; SEO metadata and pagination.
- FR-01.2 Campaign detail shows approved story, organizer, verification scope, target or ongoing purpose, raised amount basis, deadline if applicable, update and usage information, fee disclosure and report mechanism.
- FR-01.3 Only public approved versions are indexed; expired, rejected, hidden and held campaigns cannot accept new donations.
- **AC:** published campaign is discoverable and opens on narrow/wide viewport; draft/private version returns no public data; closed or held campaign rejects checkout on server; gross totals match defined ledger projection and are labeled.

### FR-02 — Campaign management (P1)
- FR-02.1 Create and edit draft with owner, purpose/type, beneficiary or pooled objective, funding target/ongoing rule, media permissions, budget, documents, deadlines and policy version.
- FR-02.2 Review workflow with required fields per category, revision requests, approval/rejection, published version, pause/close/expiry and amendment review.
- FR-02.3 Maintain versioned story and restricted-purpose changes; changes that affect donor intent require policy review and cannot silently reclassify donations.
- **AC:** unapproved campaign cannot publish; rejection is reasoned and revisable; published version/history is preserved when draft is edited; expired or paused campaign remains readable as appropriate but cannot create a new payment; incompatible amendments are blocked.

### FR-03 — Donation and checkout (P1)
- FR-03.1 Accept preset/custom amount, supported currency, valid min/max, optional public anonymity and lawful guest flow. Show gross contribution, any disclosed allocation and payment charge before confirmation.
- FR-03.2 Use licensed-provider hosted/approved payment, server-created intent, expiry, provider-confirmed state, signed webhook, duplicate-safe retry, reconciliation and receipt after confirmed settlement criteria.
- FR-03.3 Handle pending, expired, failed, duplicate, reversed/refunded and chargeback outcomes; no client-side success as proof; preserve idempotent transaction identifiers.
- **AC:** invalid amounts/unavailable campaign produce no intent; duplicate provider event posts exactly once; amount mismatch is held for review; pending payment never counts as paid; receipt is generated only for authoritative confirmation; donor can recover own receipt securely.

### FR-04 — Donor management (P1/P2)
- FR-04.1 Registered donor views own donation history, receipts, supported campaign updates and clearly defined impact status; guest claims by verified control of contact channel.
- FR-04.2 Preference center and privacy requests (access, correction/deletion where permitted) separate marketing consent from necessary service communication.
- **AC:** cross-account donation/receipt access denied; withdrawal stops optional outbound communication; anonymous display redacts identity publicly but preserves required transaction records; lawful retention holds are documented, not silently deleted.

### FR-05 — Islamic giving (P1 general sedekah subject to approval, P2 reminder content, P3 gated categories)
- FR-05.1 Distinguish zakat, infak, sedekah, wakaf, qurban, fidyah; version eligibility, authorized recipient/partner, applicable restrictions, calculation and allocation policies.
- FR-05.2 Ensure separate accounting by restricted purpose, zakat calculation disclosures, wakaf/rule-specific consent and authorized delivery; qurban fulfillment evidence. Never represent generic charity as legally qualified zakat/wakaf.
- **AC:** unapproved categories are disabled at API and UI; restricted fund cannot pay an incompatible purpose; valid category shows partner/conditions/receipt and obtains required consent; reports preserve fund type and evidence.

### FR-06 — Recurring giving (P3)

This domain covers automatic payments. Reminder-only routines use FR-04.13, FR-05.14 and FR-17.11. [Giving together](#giving-together)

- FR-06.1 Configure amount, cadence, purpose, provider mandate, time zone, next run and cancellation.
- FR-06.2 Create separate linked donation/receipt per successful charge and handle retry, expired mandate, unavailable campaign, insufficient funds and pause/cancel.
- **AC:** failed charge creates no settled donation; retry does not double-charge; canceled mandate cannot initiate future charges; campaign change requires donor-approved fallback or pause.

### FR-07 — Fundraiser management (P2)
- FR-07.1 Eligible fundraiser generates unique canonical program link/QR, shareable landing reference and view of attributed settled donations and performance with privacy.
- FR-07.2 Preserve source attribution policy and fraud checks, no payout privilege from attribution; compensation is not enabled by default.
- **AC:** duplicate or reversed transaction does not inflate net attribution; link belongs to approved campaign; fundraiser cannot access another fundraiser's reports, donor PII or restricted fund balance; revenue flows to intended program, never to unauthorised fundraiser.

### FR-08 — Partner management (P2)
- FR-08.1 Onboard entity and officers, legal documents, verified bank accounts, tenant role invitations, eligibility, renewal and status.
- FR-08.2 Scope every operation to tenant/assigned role; suspend partner and review pending campaigns/disbursements without erasing records.
- **AC:** suspended or expired partner cannot publish or initiate payout; forged tenant ID and cross-tenant file/record access denied; revocation removes access; decisions retain reason and evidence.

### FR-09 — Co-branding (P3)
- FR-09.1 Partner-specific site, allowed theme/content slots, catalog, verified custom subdomain/domain, canonical URLs, tenant-aware SEO and TLS lifecycle.
- FR-09.2 Retain mandatory operator identity, payment disclosure, trust and legal information; no arbitrary unreviewed scripts.
- **AC:** domain ownership proved before attachment; hostile Host header cannot select another tenant; invalid theme contrast blocked or corrected; tenant cannot change finance, impersonate operator, or hide legal disclosures.

### FR-10 — Verification (P1)
- FR-10.1 Versioned, category-specific KYC/KYB and campaign evidence checklist with protected uploads; verify identity, authorization, bank, beneficiary permission and additional medical/supporting documents where applicable.
- FR-10.2 Reviewer queue, assignment, request revision, decision/reason, expiry, renewal, escalation and audit.
- **AC:** missing required verification blocks publish/payout according to policy; verifier cannot approve own submission; expired documents re-open review; private identity/medical files never exposed in public API.

### FR-11 — Trust and safety (P1/P2)
- FR-11.1 Report campaign, fraud/risk queue, case history, evidence access, duplicate signals, holds, appeals, documented disposition and notifications.
- FR-11.2 Use risk signals for prioritization; human review for consequential actions; emergency response on proven/credible risk with audited authorization.
- **AC:** report is tracked; hold blocks new or pending disbursement until cleared under policy; reason and actor logged; no AI-only adverse decision, public sensitive evidence, or destructive deletion of financial history.

### FR-12 — Financial management (P1)
- FR-12.1 Server-authoritative integer minor-unit amounts, currency and immutable balanced journal entries; separate fund/purpose, payment, platform fee, liability, approved disbursement, refund and reversal accounting.
- FR-12.2 Reconciliation with provider statement, reservation/hold, verified payee, maker-checker payout, retry/uncertain state and finance reports.
- FR-12.3 Policy versions determine fee allocation/exemptions; never hard-code competitor 5%; no transfer from restricted funds into operating cash without approved basis.
- **AC:** journal debits equal credits per transaction/currency; gross and net trace to source events; duplicate/late events do not double post; concurrent payout requests cannot overdraw; maker cannot approve same transaction; discrepancy queued for human resolution; corrections are reversing entries.

### FR-13 — Beneficiary management (P1/P2)
- FR-13.1 Private beneficiary case, representative authorization, documented consent, category eligibility, need/verification and restricted access; deduplicate without exposing identity.
- FR-13.2 Public redacted story and evidence permissions independent of confidential case; define pooled programs without fictional individual profiles.
- **AC:** restricted details visible only to assigned authorized roles; public data excludes identifiers, unconsented records and medical documents; evidence/consent expiry or revocation triggers review; repeated cases flagged for review.

### FR-14 — Distribution management (P1/P2)
- FR-14.1 Authorized spending/disbursement tied to campaign purpose, planned budget, milestone, payee, proof/date and delivery.
- FR-14.2 Field evidence, redaction review, public update and notifications; separate payment settlement, payout and actual delivery indicators.
- **AC:** completed payout does not automatically mark assistance delivered; evidence approved before public update; next payout may require preceding evidence; held funds cannot move; financial reconciliation and delivery receipts remain auditable.

### FR-15 — Donor protection (P1)
- FR-15.1 Versioned procedures for failed/reversed transactions, mistaken payments, dispute, unclaimed/stalled funds, suspicious campaigns, refund and lawful reallocation.
- FR-15.2 Notify affected donors, obtain required donor authorization, preserve original restrictions, record decision/beneficiary and reconciliation; no blanket guarantee.
- **AC:** unauthorized reallocation rejected; no refund above eligible remaining amount; uncertain provider result cannot be re-issued blindly; stalled campaigns enter review queue; donor sees policy-relevant status and outcome.

### FR-16 — Marketing technology (P2)
- FR-16.1 Campaign/fundraiser UTM and first-party events, reporting of server-confirmed payments, consent/versioning and channel spend inputs.
- FR-16.2 Optional tenant-scoped Pixel/CAPI/integrations with event allowlist, server-side deduplication, suppression of sensitive data and consent enforcement; signed webhook with replay defense, delivery log and retry.
- **AC:** marketing tracking off without applicable lawful permission; no PII, medical details, religious inference or sensitive URL parameters to external ad systems; payment conversion emitted only once for confirmed eligible transaction; webhook signature/tenant scope checked and failures retried safely.

### FR-17 — Communication and CRM (P1/P2)
- FR-17.1 Transactional receipt, system/impact update, support inbox/case, notification preference and consented donor communications.
- FR-17.2 Template version, opt-out, suppression, retry and authorized scoped donor data exports with auditing.
- **AC:** receipt and support remain available without marketing opt-in; opted-out donor not included in campaign marketing; export limited to allowed fields and tenant, audited; messages contain no sensitive content.

### FR-18 — Corporate/CSR (P4)
- FR-18.1 Institutional onboarding, proposal, agreement/restricted grants, milestones, reporting, approved branding and partner-specific dashboards.
- **AC:** company sees its own programs only; restricted grants reconcile to specific spend/evidence; public impact claim has method and verified evidence; no employment or sponsorship implied without permission.

### FR-19 — Impact and transparency (P1/P4)
- FR-19.1 Public campaign updates, methodology-labeled cumulative figures, redacted distribution evidence, operator disclosures and published financial-report links when available.
- FR-19.2 Later impact indicators with unit, period, source, deduplication, limitations and reviewer.
- **AC:** report totals reconcile with authoritative ledger/projection; update distinguishes raised/payout/delivered; invalid or missing evidence cannot be labeled verified; private reports enforce scope; impact counts cannot be double-counted silently.

### FR-20 — Platform administration (P1)
- FR-20.1 Identity, RBAC and resource-level authorization; strong admin auth, scoped policy/configuration, feature flags, audit events and data lifecycle.
- FR-20.2 Secure environment, backups, incident handling, operational health, secrets management and least privilege across integrations.
- **AC:** unauthorized mutation and cross-tenant reads denied server-side; financial and policy changes require explicit authorization and audit; secret values never appear in client/log/repo; recovery drill proves consistent restoration; gated feature cannot be enabled by ordinary content editor.

## 7. Business invariants

- Money movement is never inferred from redirect, screenshot or client-supplied status. Settlement policy, bank statement and verified provider truth determine records.
- Each settled payment has stable unique identities, a purpose and policy snapshot; all fee/payment allocations are disclosed and reconciled. Refund and payout preserve original trail.
- Distinguish one-time donor, unique registered account, donation count and gross/net amount. Never conflate donors with transactions or on-platform funds with offline claims.
- Each restricted pool has explicit rights, beneficiary purpose and availability; offline donations if allowed are separately labeled, approved and reconciled; no fabricated social proof.
- Public anonymity does not bypass legal recordkeeping. Consent is granular, revocable and purpose-bound.
- No cross-tenant reads, arbitrary payout, unilateral approval, silent policy switch, or third-party scripts controlling checkout.
- Charitable operating allocation is not personal profit or unrestricted revenue. Fee percentages and PSP charges await authorized model and terms.

## 8. Non-functional targets (Proposal; measurement and signoff required)

| NFR | Target / acceptance approach |
|---|---|
| NFR-01 Security | Threat model, authz negative tests, verified callbacks, encrypted transport/storage; zero known critical/high unresolved launch security issues |
| NFR-02 Accessibility | WCAG 2.2 AA target; keyboard, focus, semantic labels, contrast and reduced motion; test actual flows |
| NFR-03 Performance | Aim p75 mobile LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 on key public routes; real-device/lab plus field measurements when available |
| NFR-04 Availability | Proposal 99.9% monthly core availability after load/ops validation; degrade discovery independently where feasible; do not accept payment if ledger integrity uncertain |
| NFR-05 Data integrity | Idempotent provider consumption, atomic balanced journal, concurrency and reconciliation tests; zero unexplained imbalances |
| NFR-06 Operations | Tested backup/restore and incident runbook; propose RPO ≤15 min, RTO ≤4h subject to infrastructure and reconciliation review |
| NFR-07 Privacy | Access minimization, retention/deletion rules, no sensitive ad payloads; approved data map and processing agreements |
| NFR-08 Scalability | Benchmark agreed peak traffic/concurrency with synthetic data, document bottlenecks; actual load unknown |

## 9. Success metrics (definitions; no invented baseline)

- Paid conversion = confirmed donations / eligible unique checkout sessions, by channel and device.
- Payment completion = confirmed payments / initiated payment attempts; expired/failed/duplicate separately.
- Repeat donor rate = returning donors / eligible unique donors for defined cohort and time window.
- Recurring retention = active mandates retained / eligible starting mandates; successful charges tracked separately.
- Verified campaign publication lead time = median and p90 from complete submission to decision.
- Payout lead time = median/p90 from valid request to settled payout; distinguish paused/rejected cases.
- Distribution evidence completeness = approved evidence milestones / required milestones.
- Reconciliation exception rate and unresolved amount, aged open risk cases, refund turnaround, fraud incidents by severity.
- Net program allocation = confirmed gross less authorized operational/payment allocations, refunds/reversals; audit to ledger.
- Cost per confirmed new donor / donation; marketing budget not automatically taken from restricted funds.
- KPI owners/targets and reporting periods are open until pilot baselines exist.

### Proposed comparison protocol

For SR-P0-05 and SR-P0-07, compare equivalent tasks at 390 × 844 and 1440 × 900. Alternate the order across participants. Record the number attempting each task, unassisted correct completions, mistakes and requests for help by role and width. Compare times among correct completions. Set thresholds before testing. Use fictional cases for payments, private records and disputes.

| Task | Observable success | Failure to catch |
|---|---|---|
| Decide whether to give · FR-01, FR-03 | From the catalog or a shared link, the donor explains the intended recipient or allocation rule, total charge, deductions and frequency. | A remembered method or new campaign changes the commitment unnoticed. |
| Resume an interrupted gift · FR-03, FR-04 | The donor finds the latest confirmed state and next action for the original payment. | A refresh creates a second charge or treats an unknown result as failure. |
| Follow a request · FR-13 | The applicant can tell whether a case was received or approved while keeping the story private. | A representative's authority to apply also grants publishing rights. |
| Verify delivery · FR-14, FR-19 | The reader reconciles the published balance and identifies which service was confirmed. The reviewer locates the evidence and approver. | A payout alone marks a service complete. |

A comparative claim requires a measured baseline and a tested SR prototype. Mark inaccessible competitor steps as unknown and report SR-only results separately.

For the [giving routines](#giving-together), ask one participant to invite a friend and another to schedule Subuh reminders without authorizing payments. Then show a fictional authorized plan. Ask what happens tomorrow, what the inviter can see and how to stop future charges. Record mistaken payment expectations separately from navigation errors. Treat any unintended charge or disclosure as a blocking failure.

## 10. Launch conditions and questions

**Legal and compliance sources, verified as public references:** [PP 29/1980](https://peraturan.bpk.go.id/Details/66625/pp-no-29-tahun-1980), [Permensos 8/2021](https://peraturan.bpk.go.id/Details/217212/permensos-no-8-tahun-2021) as amended by [Permensos 8/2024](https://peraturan.bpk.go.id/Details/311984/permensos-no-8-tahun-2024), [UU 23/2011 Zakat](https://peraturan.bpk.go.id/Details/39267/uu-no-23-tahun-2011), [UU 41/2004 Wakaf](https://peraturan.bpk.go.id/Details/40788/uu-no-), [UU 27/2022 PDP](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022), [Bank Indonesia payment system licensing](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/perizinan/default.aspx), [Meta data compliance](https://business.facebook.com/business/data-privacy/compliance). These are inputs for qualified review, not legal advice or proof of SR authorization.

**Open questions:** see [DECISIONS.md](DECISIONS.md). Confirm relationship/rights to the existing Sedekah Rombongan identity before public deployment; confirm operator, permits, eligible fund types, licensed payment and disbursement model, fees, jurisdiction, partner access, data retention, visual identity, technical stack and first-release scope. No real funds or real beneficiary data until gates pass.

See [ARCHITECTURE.md](ARCHITECTURE.md), [DESIGN.md](DESIGN.md), [design/brief.md](design/brief.md), [OBSERVABILITY.md](OBSERVABILITY.md), [RELEASE.md](RELEASE.md), [TASKS.md](TASKS.md) and [STATUS.md](STATUS.md).

## 11. Deep-audit capability register (v0.2)

The original FR-01–20 domain IDs and acceptance criteria remain canonical. The following 100 explicit capability-level requirements supplement, rather than replace, them. Each row carries a phase proposal, business rule and testable acceptance scenario. Nothing in this register approves release scope or an unlicensed service. All gated cases default disabled at API and UI. Use [workflow contracts](docs/architecture/workflow-state-contracts.md), [financial contract](docs/architecture/financial-contract.md) and [authorization contract](docs/architecture/authorization-contract.md) when implementing or testing; [benchmark evidence](design/refs/competitive-evidence.md) separates observed facts from target recommendations.

| ID | Phase proposal | Capability | Business rule | Acceptance scenario |
|---|---|---|---|---|
| FR-01.10 | P1 | Discovery taxonomy and curation | Curated hero/featured/urgent collections, cause and fund-type filters, search by approved public title/organizer, sort and pagination; no sensitive private text in index. | An editor can schedule a collection; unapproved/held/expired items are automatically excluded even if pinned; no-results and unavailable states are usable. |
| FR-01.11 | P1 | Catalog and organizer profile | Show verified organizer, legal identity disclosure, program list, public track record, contact/report route, verification scope/date and correction history where appropriate. | Provider of public profile has no access to private partner docs; revoked verification removes badge/blocks donation according to policy. |
| FR-01.12 | P1 | Content lifecycle and SEO | Editorial pages, articles, FAQs, impact reports, slugs, canonical URL, sitemap, metadata, accessible sharing and redirects; approval + scheduling for official claims. | Draft/held content not indexed, redirect only same authorized destination, links remain understandable after closure, sitemap excludes private routes. |
| FR-01.13 | P2 | Community discovery and favorites | Save/follow causes or campaigns, remember lawful preferences, share links/QR, optional recommendations based on non-sensitive signals; opt-out without losing access. | Only owner can read saved list; unavailable campaign shown as ended; no inference of religion/illness in personalization. |
| FR-01.14 | P1 | Public metrics and integrity | Public numbers identify online confirmed gross, net and offline separately; count unique donations not sessions, date and freshness; no fake counters or urgency. | Simulated gross/reversal/offline fixtures yield correct totals and explicitly labeled display; stale totals show recovery; checkout always revalidates. |
| FR-02.10 | P1 | Campaign templates | Support fixed-goal/time-bound, ongoing, pooled/standing, emergency expedited review and organization-operated cases; define minimum evidence for each without waiving verification. | Each template requires relevant fields; ongoing has no invented deadline; expedited case applies same gate and logs reason. |
| FR-02.11 | P1 | Budget and target governance | Itemized plan and restricted purpose, budget revision, target adjustment, end date extension/early close; categorize material changes for review and donor notice. | Approved version immutable; revision cannot silently change purpose, fee, budget or deadline; old intent retains snapshot. |
| FR-02.12 | P1 | Closing and surplus | Target reached, abandoned, paused, canceled, expired, beneficiary resolved/deceased, under/overfunded campaigns require policy-based final review; no arbitrary leftover transfer. | New payment blocked on closure; pending attempts triaged; outstanding obligations/restrictions reconciled; public final status distinguishes funding vs delivery. |
| FR-02.13 | P2 | Campaign collaboration and operations | Draft preview, version history, upload moderation, assigned team, internal comments, scheduled publish/update, creator handover with access revocation. | Concurrent stale edits rejected or merged with review; reviewer cannot publish own unverified campaign; history remains after transfer. |
| FR-02.14 | P2 | Assisted fundraising intake | Applications from individuals, NGO, hospital, community; consent and agreement, case assignment, assisted content/promotions considered only after review. | Ineligible relationship or missing beneficiary consent blocks submission; no promise of promotion or funding; distinguish operator-run vs partner-run program. |
| FR-03.10 | P1 | Payment method eligibility | Method catalog (e.g. QRIS, VA, bank transfer, e-wallet; exact providers/fees gated), snapshot allowed amount/currency, expiry, instructions, accessibility; never collect payment credentials. | Disabled/capped method cannot be invoked via API; quote shows donor charge versus donation amount; provider method expiry visible. |
| FR-03.11 | P1 | Guest, authenticated and behalf-of giving | Optional display name, public anonymity, dedication/prayer with moderated opt-in; minimum necessary contact, secure receipt lookup and separately captured payer vs gift attribution. | Receipt only to verified contact; dedication never overrides legal receipt identity; anonymous donor not exposed in public or unrestricted export. |
| FR-03.12 | P1 | Payment recovery and exceptions | Pending status poll, expired/failed retry creates new attempt, duplicate intent/out-of-order/late settled payment, wrong amount or wrong reference enters exception; provider truth wins over UI. | No second charge on repeated submit or unknown response; late valid payment not lost; mismatched event never credits campaign automatically. |
| FR-03.13 | P2 | Offline/manual collection | Authorized operator records transfer/cash/offline donation only if legally permitted, source reference and proof, maker-checker, separate gross projection and issue receipt; import dedupe. | Screenshot alone insufficient; statement or cash deposit reconciled, duplicate import rejected; offline and online totals never double counted. |
| FR-03.14 | P2 | Multi-campaign giving and vouchers | Optional donation basket, gift codes, matching/promotional vouchers only if approved; allocate per payment, cancellation/refund, sponsor funds separately. Not P1. | Allocation sum equals amount; failure does not misallocate; sponsor credits are not phantom donation; unsupported multi-fund flows remain disabled. |
| FR-04.10 | P1 | Identity lifecycle | Guest path, sign-up/login, verified contact, session management, recovery, account linking and merge request; secure admin MFA and protected donor history. | Unverified guest cannot claim other receipt; merge preserves transaction identity and audit; logout revokes appropriate session. |
| FR-04.11 | P1 | Donation history and receipt | Filter by date/program/status, download receipt and corrected receipt, export own history, accessible summary; separate confirmed, settled, allocated, delivered. | Receipt cannot be guessed or changed by client; corrected/reversed version links original; only eligible signer issues regulated proof. |
| FR-04.12 | P2 | Donor account preferences | Follow causes, preferred language/contact channel, donor communications opt-in settings, account privacy, data export/access/restriction/deletion requests. | Optional marketing withdrawal effective across channels; necessary receipt unaffected; retention exception communicated. |
| FR-04.13 | P2 | Retention and relationship | Cohort and repeat donor lifecycle, reminders, thank-you, opt-in engagement, recurring management; no guilt messaging or profiling sensitive attributes. | Donor sees opt-out and quiet hours; opted-out contact suppressed; no donation/payment PII in marketing logs. |
| FR-04.14 | P3 | Gated wallet-like experience | Saved giving balance/top-up/autopay only via specifically approved licensed arrangement; no self-issued general wallet or use of float; alternative provider-mandate route preferred. | Feature flag/API gate blocks wallet by default; authorization, ownership, settlement, cancellation and recovery verified before release. |
| FR-05.10 | P1/P3 GATED | Giving-type policy registry | Separate donation vs cause; approved type/eligible receiving organization, jurisdiction, policy version, purpose, restriction, fee and evidence; disable unapproved types. | Zakat/infak/wakaf/qurban/fidyah cannot be enabled by editor alone or recast after receipt; no generic donations labeled zakat. |
| FR-05.11 | P3 GATED | Zakat workflow | Zakat fitrah/maal options only if permitted, calculator inputs and dated basis, eligible LAZ/BAZNAS routing, mustahik classification and authorized proof/receipt; calculator not ruling. | Calculator result reproducible with version and disclaimers; recipient eligibility reviewed; authorized institution issues proof, not SR asserting tax eligibility. |
| FR-05.12 | P3 GATED | Wakaf workflow | Separate wakaf money versus other assets; authorized nazhir/LKS-PWU as applicable, declared intent, duration/purpose, records and proof, no unauthorized asset use. | Only approved partner/purpose accepted; wakaf cannot use general refund/transfer route without specific lawful criteria; no interest/returns promise. |
| FR-05.13 | P3 GATED | Qurban and fidyah fulfillment | Qurban animal/package, location/availability, cutoff, participant/sharing constraints, procurement/delivery certificate and evidence; fidyah approved calculation basis and distribution reporting. | Inventory reservation and deadline prevent oversell; canceled/failed fulfillment routed to policy; evidence confirms actual delivery, not inferred from payment. |
| FR-05.14 | P2/P3 | Islamic content and seasonality | Sedekah subuh/Jumat/Ramadan campaigns, educational content, configurable prayer-time context only if approved; optional Quran/doa feature is later extension, not core. | Campaign dates use approved calendar/timezone, no misleading spiritual guarantee; educational content reviewed, disable outdated offerings; users may donate to general causes. |
| FR-06.10 | P3 | Mandate setup | Eligible recurring frequencies (daily/weekly/monthly), fixed amount, cause or program, start/timezone, funding method and explicit provider authorization; no precheck. | User sees schedule, next charge, maximum terms and how to cancel; missing provider mandate prevents execution. |
| FR-06.11 | P3 | Scheduler and retry | Occurrence ID derived from mandate/scheduled instant, lock/lease, retries/backoff only if authoritative failed, expiry/availability, holiday/time-zone/calendar edge handling. | Concurrent workers cannot double charge; a skipped date is logged, not silently backcharged; each success uniquely links original occurrence. |
| FR-06.12 | P3 | Pause/cancel/update | Cancel or change future mandate amount/frequency/payment method with provider confirmation; show in-flight vs future execution; notify and consent for replacement. | Cancelled future occurrence cannot execute; already submitted charge handled separately; mandate change versioned. |
| FR-06.13 | P3 | Unavailable purpose | Closed/held campaign, ineligible category, provider decline, expired card/mandate or partner suspension; pause and ask donor to select explicitly authorized fallback. | No automatic migration to unrelated purpose or charge after mandate invalidity; notice and change history available. |
| FR-06.14 | P3 | Recurring operations | Dashboard schedule and payment history; failure reason class, recovery instructions, reconciliation, consent and sender suppression. | Confirmed charge yields one receipt and net allocation; unknown state triggers provider query; metrics distinguish active mandates and paid occurrences. |
| FR-07.10 | P2 | Fundraiser enrollment | Individual or organization request, accept conduct/terms, approve permissions, campaign eligibility, unique share page/slug and display identity; no separate custody. | Unapproved/blocked user or non-published campaign cannot generate active link; attribution cannot authorize payout. |
| FR-07.11 | P2 | Referral link attribution | Opaque referral and campaign code, attribution window/model, cross-campaign mismatch, direct vs assisted channel, source and change history; referral expires when program closes. | Server resolves canonical program; forged code ignored; deterministic tie-break with policy/version; no overwrite after confirmation. |
| FR-07.12 | P2 | Fundraiser dashboard | Own settled donations count/net amount, trend, share creative kit, QR, target and team/community aggregate; protect donor identity and reversal adjustments. | Reversed/refunded donations adjust totals; no cross-fundraiser data; no fake milestones; campaign target and fundraiser target separate. |
| FR-07.13 | P2 | Quality and abuse | Detect self-referrals, spam, fake donations, link abuse and misleading creatives; report/block and appeal; human moderation. | Revoked link remains traceable but no new attribution; malicious redirect/PII query rejected; complaint gets case record. |
| FR-07.14 | GATED | Compensation or incentives | Optional nonfinancial recognition, or financial remuneration only under approved source/policy, transparent contract and segregated ledger; do not promise commission. | Compensation disabled by default; eligible funded contract and independent approval required; no deduction from restricted pool without authority. |
| FR-08.10 | P2 | Partner application and due diligence | Entity type (foundation, NGO, hospital, mosque, school, LAZ/nazhir etc.), legal identity, permit scope/expiry, officers/beneficial governance where applicable, contracts, verified contact and bank. | Missing/expired eligibility prevents activation; no self-verified partner; approved scope restricts categories and payout. |
| FR-08.11 | P2 | Tenant membership | Invite/accept/revoke team roles, multiple memberships, delegated users, transfer ownership with re-verification and controlled offboarding. | Membership enforced at record and file access; stale role/session loses power; user can switch tenant but cannot forge tenant context. |
| FR-08.12 | P2 | Partner operations | Scoped campaign dashboard, donations/settlement reports, support, beneficiary cases, usage proof, payout requests and authorized exports. | Partner can view only entitled records; withholding/holds surfaced reasons without leaking private investigation data. |
| FR-08.13 | P2 | Partner governance | Periodic renewal, SLA/evidence reminders, review scores with transparent internal basis, status changes, fraud hold, suspension/reactivation and appeal. | Expiry prevents new collection or payout according to approved policy; active cases retained; reactivation requires reapproval. |
| FR-08.14 | P3 | Partner service and integration | Agreements, plan entitlements and service support, custom domain, integration keys; only authorized configurations and no assumed commission. | Terminated partner cannot create new activity, export and migration controlled; charge terms are separately approved. |
| FR-09.10 | P3 | Domain registry | Subdomain, verified custom domain (DNS challenge), unique mapping, certificate lifecycle, domain transfer/revocation and canonical redirect. | Host header cannot override tenant; pending domain not routed; expired or removed domain safely recovers and no takeover. |
| FR-09.11 | P3 | Branded site builder | Structured sections/themes, logo/approved media, public catalog, landing pages, custom menu/SEO, preview/version/publish with moderation. | Unsafe HTML/scripts blocked; verified operator identity and fee disclosure cannot be removed; contrast test on theme. |
| FR-09.12 | P3 | Shared checkout | Tenant-specific catalog but canonical payment policy/operator identity and campaign IDs, approved PSP path and callbacks independent of arbitrary host. | Same donation cannot be duplicated across domains; tenant boundary preserved; canonical policy/receipt consistent. |
| FR-09.13 | P3 | Data and consent | Partner marketing config, policy banners, domain-specific analytics only with lawful consent, access/export and webhook scopes. | No cross-tenant tracking, donor PII or sensitive page URL sent; consent target-specific, revoke disables optional processing. |
| FR-09.14 | P3 | Lifecycle and reliability | Staging preview, template version, publish rollback, asset quotas, backup/config restore, suspended/removed domain fallback. | Invalid configuration rejected atomically; rollback preserves financial tags/link identity; outages degrade public UI safely. |
| FR-10.10 | P1 | Eligibility rule matrix | Versioned required checklist per entity/campaign/type (identity, permit, bank, relationship, beneficiary consent, budget and evidence); conditional and expired requirements. | Checklist generated deterministically from policy; missing/null/expired evidence blocks relevant transition, never default allow. |
| FR-10.11 | P1 | Evidence intake | Private secure upload, file type/size/malware checks, signed URLs, document issuer/expiry/review metadata, version and redaction review. | Invalid or malware file quarantined; public never sees IDs or records; rejected evidence cannot satisfy approval. |
| FR-10.12 | P1 | Verification queue | Assign, risk priority, SLA/pending, request revision, decision with reasons, reviewer segregation, escalation and independent recheck. | Reviewer cannot approve own actor; decisions time-stamped and versioned; re-submission retains previous evidence. |
| FR-10.13 | P1 | Bank and medical verification | Validate destination owner/account, change triggers cooldown/review proposal; medical docs and hospital/direct supplier verification where appropriate; representative relationship and consent. | Payee change invalidates eligibility until new approval; no payout to unverified account; sensitive evidence visible only to assigned reviewers. |
| FR-10.14 | P2 | Reverification and appeal | Periodic or event-triggered recheck, expiry and suspension, discrepancy investigation, appeal path, contact and escalation. | Policy-driven review due date tracked; permission removed immediately where required; documented disposition and reapproval. |
| FR-11.10 | P1 | Campaign report and triage | Public report with reason and optional contact/evidence, rate limit, case ID, severity and assignment; anonymous feedback where appropriate. | Valid report tracked securely, spam rate limited, no case details leaked to public; high risk routed to reviewer. |
| FR-11.11 | P1 | Hold and investigation | Separate publish, collection, payout and access holds with reason/scope; independent override/appeal, evidence chain, law enforcement/legal route when required. | Server enforces all scopes even on stale UI; release holds authorized/audited; pending transactions remain visible internally. |
| FR-11.12 | P2 | Risk signals | Duplicate case/payment/device/behavior, suspicious payout changes, unusual velocity/referral, rule version; explainable prioritization and false-positive handling. | Human decides consequential actions; no sensitive proxy discrimination; false positive review updates case history without deleting evidence. |
| FR-11.13 | P1 | Safety content policy | Prohibited campaigns and misleading claims, privacy consent, child/medical imagery, rights, appeals and moderation of prayers/comments/updates. | Unsafe/unconsented content quarantined, not indexed; corrections notify relevant donors; financial history remains. |
| FR-11.14 | P1 | Incident and freeze | Immediate secure lockdown for compromised payout/account, suspend webhook or checkout only as necessary, preserve evidence and reconciliation, communicate verified status. | Simulated SEV1 blocks unsafe action; incident review restores only approved controls; no blind retry or destructive record deletion. |
| FR-12.10 | P1 | Ledger chart and restricted funds | Balanced integer journal by currency and legal operator, restricted purpose, fees, payments, refunds/reversals, liabilities, transfers, payout reservation; policy snapshot. | Debit=credit, one event one posting, no mixed fund/tenant with invalid purpose, corrections reversing entry; journal immutable. |
| FR-12.11 | P1 | Settlement & reconciliation | Provider statement import, gross/fee/net, bank match, partial/combined batches, stale/unknown transactions, unmatched queue and day close; controlled offline if enabled. | Import idempotent; settlement and payment distinct; mismatch blocks available balance or payout per policy, signed close reconciles. |
| FR-12.12 | P1 | Payout request and execution | Available balance under lock, itemized purpose/RAB and evidence, validated payee, threshold/independent checker, reservation, submission, unknown and final result. | Concurrent requests cannot overdraw; same human cannot make/check; no second payout if status unknown; return releases/debits correctly. |
| FR-12.13 | P1 | Fee and budget accounting | Operational collection allocation, PSP cost, campaign support/ad spend, direct delivery/partner admin only when approved separately; fees and exemption version; no hard-coded 5%. | Gross and charge separated, disclose policy before consent; no unauthorized fee or hidden subsidy; ledger and public reporting reconcile. |
| FR-12.14 | P2 | Treasury, statements and financial reporting | Restricted reserve, reconciliation reviews, bank/provider access least privilege, period close, exports and audit adjustments; balances by campaign/fund/tenant, no donor data in public. | Statement ties to journal and settlement; period reopening requires approval; adjustments preserve history and export provenance. |
| FR-13.10 | P1 | Case intake and identity | Individual or pooled need; representative consent, protected identity fields, eligibility and duplicate check; child/medical data restricted. | Case assigned and protected; duplicate flagged without public link; pooled programs do not fabricate individuals. |
| FR-13.11 | P1 | Consent and publication | Separate authorization to collect evidence, publish name/photo/story and use updates; version, scope, withdrawal and redaction. | Unconsented media cannot publish; withdrawal triggers review/removal where appropriate and preserves lawful financial evidence. |
| FR-13.12 | P1 | Case lifecycle | Triage, verify, approve, ongoing need, transferred care, resolved, deceased, unreachable or withdrawn; link campaign(s), urgency and responsibility. | Changed/deceased case triggers hold/remaining-funds review; no auto-transfer to different beneficiary; approved notification and proof. |
| FR-13.13 | P2 | Field assignment and service | Assign by region/partner/service, tasks, referral, contact/visit records, status and handover, resource/case duplicates; emergency escalation. | Field team sees assigned cases only; handover revokes old access, audit trail; offline sync (if later) conflict checked. |
| FR-13.14 | P2 | Institution/provider relationship | Hospital, supplier, school, shelter and vendor data, verify payee and service details; direct payment if permitted; evidence and privacy. | Unverified service party cannot receive funds; invoice and case relation required; medical case cannot disclose diagnosis to analytics. |
| FR-14.10 | P1 | Distribution plan | Link approved budget, restricted funds, milestones, quantities/units, eligible beneficiary/payee, deadline and verifier; distinguish in-kind vs cash. | Allocation cannot exceed approved available purpose; quantity and evidence requirements validated; no cross-purpose transfer. |
| FR-14.11 | P1 | Execution and proof | Payout/expense reference, invoice/receipt, delivery event and assigned staff, photo permission, evidence review and partial fulfillment. | Paid is not delivered; missing proof blocks completion/new payout per policy; validated evidence links amount and milestone. |
| FR-14.12 | P2 | Field logistics | Vendors/procurement, in-kind inventory/delivery manifest, batch distribution, stock movement, damaged/lost item and correction, regional handover; only as scope requires. | Batch quantity reconciles with physical issue/receipt; no duplicate delivery counts; corrections trace original. |
| FR-14.13 | P1 | Updates and final report | Draft, redact, reviewer approve, publish, notify donors; progress, expense, evidence and remaining balance; final close/reconciliation. | Only approved non-sensitive evidence exposed; corrections versioned; final closure requires review of outstanding commitments. |
| FR-14.14 | P2 | Exception handling | Vendor fails, beneficiary cannot receive, surplus/shortfall, delivery dispute, disaster change, unused allocation; go to reviewed remediation or permitted refund/reallocation. | No unilateral new purpose; hold and risk/legal review; financial and physical records stay consistent. |
| FR-15.10 | P1 | Refund request intake | Donor/authorized staff submit reason, proof of payment/control, eligibility by payment method/time/funds and terms; review partial/full and provider route. | No refund solely on screenshot; amount ≤ eligible remaining and original confirmed amount; request and outcome trace original. |
| FR-15.11 | P1 | Chargeback, reversal and recovery | Provider reversal, dispute and evidence response, hold affected balances; prevent double refund, recognize liability/shortfall duly. | Provider event deduped; concurrent refund/payout serialized; reversal after payout goes to exception not destructive edit. |
| FR-15.12 | P1 | Stalled or unused funds | Age-based review, reminders, escalation, consent/notice and approved policy; unresolved inactivity/overfunding/beneficiary changes receive review. | Timers generate queue only, no silent auto-reallocation; original restrictions prevail; reason/audit and donor communication. |
| FR-15.13 | P1 | Reallocation constraints | Only if authorized, consent/legal basis evidenced, source/destination same compatible purpose and eligibility, amount/reconciliation and notification; category-specific restrictions. | Invalid restricted type transfer blocked; double-post prevention; donor may see disposition consistent with terms. |
| FR-15.14 | P1 | Complaints and donor protection | Ticket, status, investigation, escalation, resolution, appeal and policy-based protection; never blanket guarantee; publish redacted aggregate outcomes. | Timely assigned case and traceable response; affected donor updated; private evidence and other donor information withheld. |
| FR-16.10 | P2 | Attribution taxonomy and first-party analytics | Versioned UTM, campaign/fundraiser source, visit/intention/confirmed/settled event, spend inputs, reporting dimensions and timing. Distinguish acquisition from charitable impact. | Confirmed conversions from authoritative events only; reversals reflected separately; no fake or duplicate counts, no tracking off consent. |
| FR-16.11 | P2 | Meta/Growth integration | Per-tenant approved Pixel/CAPI, event allowlist, consent gating, dedupe ID, server confirmation and sensitive URL/payload suppression; platform policies override consent. | Test refuses PII, religion/health/child signals and unsafe URL/referrer; purchase event sent once only when eligible; no workaround if disallowed. |
| FR-16.12 | P2 | Promotion management | Partner request featured/banners/email or paid advertising, eligibility, separate agreement, approved budget/cap, creatives, spend/reconciliation and placement disclosure; no guarantee. | Unverified campaign or missing authority blocks ad spend; no unauthorized draw from restricted donations; ad allocation is separately disclosed. |
| FR-16.13 | P2 | Integration hub | Signed outgoing webhook and tenant-scoped API keys, rotation/revocation, schema version, retry/backoff/delivery log, consent-aware export and SSRF safeguards. | Replayed/forged callback rejected; tenant cannot read another event; endpoint blocks private network redirects; retries idempotent. |
| FR-16.14 | P2/P3 | Channel economics and growth experimentation | ROI/CPA using confirmed and net attributed outcomes, lawful spend, UTM cohort, experiment tags and opt-out, creative audit; user consent and respect. | Report denominator/period and unknown unattributed; no regulated targeting or manipulative experiment; ad expense matches approved statement. |
| FR-17.10 | P1 | Transactional messaging | Receipt, payment status, review/payout/update, risk/incident and security notifications via approved channels, versioned templates, retry and delivery log. | No sensitive docs or secret links in messages; send after durable event; duplicate prevented; failure retried without changing money state. |
| FR-17.11 | P2 | Consent-based donor engagement | Segments based on allowable data, thank-you/reminders, frequency caps and suppression, template approvals, unsubscribe and campaign scheduling. | Marketing opt-out global/tenant-specific per consent, no sensitive inference, sender cannot bypass suppression. |
| FR-17.12 | P1 | Help center and support | Public FAQs and issue categories, self-service ticket and status, verified identity for receipt/payment help, escalation to finance/trust. | Ticket scope enforces access; no refund or payout by support; urgent/failed SLA escalated; status visible without third-party PII. |
| FR-17.13 | P2 | CRM permissions and import/export | Authorised data fields, purpose and consent snapshot per donor/tenant, dedupe, export audit, opt-out/retention, secure removal. | No list scraping or contact export without authority; consent changes applied immediately; import rejects malformed or duplicate record. |
| FR-17.14 | P2 | Community interactions | Optional moderated prayers, thanks/comments, follow and notifications; disable/report/delete public message per policy without erasing financial record. | Anonymity extends to display; harassment/PII filtered/reviewed; opt-out/disable state respected; user can report. |
| FR-18.10 | P4 | Institution partner and agreements | Corporate/CSR application, due diligence, contract, restricted grant, sponsorship/matching source, approved branding and contact roles. | Tenant and agreement restrict access, branding permission versioned; no unapproved commitment or implied endorsement. |
| FR-18.11 | P4 | Project and grant lifecycle | Proposal intake, review, award, budget/milestones, disbursement conditions, amendment, reporting, close/audit; separate grant versus public donation flows. | Incomplete grant validation blocks award; milestone fund release requires approval; changes preserve donor/institution intent. |
| FR-18.12 | P4 | Matching and employees | Approved matched giving, cap/eligibility/time, unique donation/employee records minimization, sponsor reserve and reconciliation; credit only when actual funds confirmed. | No over-cap or double match; revoked match proposal not promised; employee report aggregate/private. |
| FR-18.13 | P4 | CSR dashboard and reporting | Agreement-specific milestones, financial restricted balances, deliverables, evidence, methodology and period exports; approved brand use. | Corporate user sees only own programs and allowed aggregate data; report reconciles to funds and approved evidence. |
| FR-18.14 | P4 | Institutional integrations | Approved embedded donation, grant reporting or program API, data-sharing agreements and revocation; no unrestricted recipient/customer data. | Integration scoped, audited and rate-limited; revoked key cannot read/write; consent/purpose retained. |
| FR-19.10 | P1 | Public transparency page | Operator identity/permits where applicable, fee policies, contact/report and publication of audited/reviewed reports when available; differentiate status vs claim. | Only verified source and effective date; missing report labeled unavailable, not invented or falsely certified. |
| FR-19.11 | P1 | Campaign fund timeline | Received/confirmed gross, settlement/fees, authorized payouts, delivery evidence and remaining funds with periods and definitions; redacted proof. | Totals trace ledger and exclude failed; update timestamps and correction visible; no conflation of transfer and delivery. |
| FR-19.12 | P2 | Role-scope analytics | Dashboards for finance, partner, campaigner, donor and admin; currency, date/timezone filters, last refresh and export lineage. | Role/tenant authorization; numbers match canonical metrics; no PII in public aggregated results. |
| FR-19.13 | P4 | Impact methodology | Indicator definition, unit, period, geography broad enough for privacy, source and evidence, deduplicate, estimates/limitations and review. | Approved observed metric differs from estimate; duplicates detected; no unsupported outcome claims or inflated beneficiaries. |
| FR-19.14 | P2/P4 | Audit and compliance report packs | Versioned operator/partner period reports, reconciliation, fund balances, dissent/adjustments, evidence and authorized report submission; statutory requirements determined by legal. | Export reproducible and read-only versioned; report verified against ledger; missing required legal sign-off blocks publication. |
| FR-20.10 | P1 | Identity and access security | Secure authentication, recovery, verified contact, MFA privileged roles, scoped permissions per resource and action, session revocation, break-glass with review. | Deny by default; server rejects forged tenant/object IDs and stale permissions; break-glass alerts and independent review. |
| FR-20.11 | P1 | Policy/feature/config admin | Versioned category rules, thresholds/fees, purpose, provider routes, role grants, content/feature flags and review approvals separate from execution. | Changes reviewed, effective date and history retained; disabled feature enforced API; ordinary admin cannot bypass payout/holds. |
| FR-20.12 | P1 | Content and operations admin | CMS approval/scheduling, taxonomy/collections, media library permissions, queues, support, moderation and nonfinancial admin settings. | Public updates only approved/versioned; admin cannot access sensitive case unless assigned; consent and redaction required. |
| FR-20.13 | P1 | Security and infrastructure | Secure secrets, threat model, encryption, audit logs, protected uploads, rate limits, backup/restore, migration/rollback, data lifecycle, provider outage and observability. | No secret/session/medical data in client/log; tests for authz, CSRF, XSS, SSRF, callback replay, restore and incident; no critical launch findings. |
| FR-20.14 | P2/P4 | Scaling and integrations | Tenant quotas, public caching, jobs, provider adapters, disaster recovery, capacity/SLO reporting; optional native apps and AI-assisted textual drafting with human review. | Cache never leaks private data; job dedupe; AI cannot approve verification, payout or adverse decision; every new integration gated and reversible. |

## 12. Coverage boundaries and competing interpretations

- Scope is a capability map, not a claim of feature parity. No launch requirement to copy competitor software UI, private data, marketing policies, fee percentages, or legal terms. Native apps, prayer/ Quran content, wallet-like balances, vouchers and AI are optional and staged; small curated web pilot is proposed.
- Explicitly excluded unless a later independently approved product: insurance, investing, interest-based lending, self-issued general-purpose e-money, political funding, prohibited purposes, arbitrary reallocation, unreviewed AI decisioning, unrestricted data sale and competitor screen cloning.
- Open questions and category-specific rules in DECISIONS.md override proposed implementation defaults; if evidence is absent, default to rejection/hold and route to qualified review. All cost and time thresholds are configuration proposals, not statutory limits or confirmed commercial terms.
- Discovery/research gaps: authenticated competitor portals, partner contracts, payment provider contracts, actual checkout conversion, support SLA, actual internal stack and exact permissions are not observed. Conduct approved pilot interviews and usability, finance, legal/sharia walkthroughs before freezing scope. Review public market/official regulatory evidence periodically and before each release.
- Regulatory update: include [PBI 10/2025, effective 31 March 2026](https://www.bi.go.id/id/publikasi/peraturan/pages/pbi_102025.aspx) and [PADG 32/2025](https://jdih.bi.go.id/Web/DaftarPeraturan/Detail/1296) in the payment legal review; verify applicable PSP structure, QRIS classification and actual costs with provider. [UU 23/2011 Article 23](https://peraturan.bpk.go.id/Download/28699/UU%2023%20Tahun%202011.pdf#page=12) distinguishes authorized zakat proof; do not issue tax claims independently. [BI QRIS information](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/ritel/kanal-layanan/qris/default.aspx) is a benchmark, not a guarantee of SR merchant pricing.


## 13. Campaign and restricted purpose policy matrix (proposal)

A cause describes the need, a giving type defines restrictions, a campaign template defines collection behavior, and an authorized operator/receiving entity defines legal scope. All four must be independently eligible. No automatic authorization because a category exists in the catalog. This matrix is a minimum intake proposal for qualified validation, not a definitive statutory or religious checklist.

| Case/type | Minimum review inputs | Collection and allocation | Outcome / exception |
|---|---|---|---|
| Individual medical/emergency | Patient or representative permission, identity/relationship, reviewed need and medical/funding evidence, verified service or payee, protected documents | Approved treatment/related purpose; expedited independent review only, never waive identity/payment controls | Treatment changes, death, reimbursement or remaining money enter WF-08/12; do not publish private details |
| Orphan/dhuafa/basic needs | Authorized guardian or responsible organization, criteria, budget and plan, child-safe content and documented consent | Approved eligible person/group and purpose; pooled program may use aggregate data | Guard privacy; reconcile individual delivery without revealing identity |
| Education/pesantren/mosque | Entity and site authorization, plan/RAB, beneficiary criteria, legitimate destination and evidence of delivery | Approved construction/equipment/scholarship/program purpose; separate from zakat/wakaf classification | Scope change or failed project requires review and lawful resolution; never silently relabel |
| Disaster/humanitarian | Event/need, credible executing entity, delivery area and plan, emergency risks, lawful jurisdiction and payment route | Independent expedited decision and later reporting deadlines; foreign flows separately gated | Updated needs or inaccessible site requires documented amendment and authorization |
| Livelihood/environment/infrastructure | Eligible beneficiary/project, deliverables, budget, site/vendor permission and milestones | Charitable assistance only. No investment/profit promise or unauthorized loans | Milestones and proof; material scope/budget revisions independently reviewed |
| General donation/sedekah/infak | Authorized entity, permissible purpose, budget/fee and disclosure policy | Only eligible stated purpose; distinguish restricted vs expressly unrestricted funds | Surplus/stalled/closure handled by approved policy; no assumed unrestricted consent |
| Zakat (GATED) | Authorized collection/distribution partner, eligible zakat type and recipient/asnaf policy, dated calculation basis and approved proof issuer | Separate restricted fund; lawful eligible allocations and authorized reporting; no generic cause fallback | Ineligible receiver or expired partner: block and review; authorized proof and correction only |
| Wakaf (GATED) | Authorized nazhir and applicable channel, asset/monetary type, declared purpose and duration, documented instruments | Distinct rules for principal, benefit and purpose; never treat corpus as spendable donation | Invalid/changed purpose, cash or asset exception routed to qualified review |
| Qurban (GATED) | Approved implementing partner, package/animal type and eligibility, inventory, location, cutoff, participant and evidence policy | Reserve eligible package; confirm availability and payment before fulfillment; no unapproved substitutions | Expired reservation, incomplete payment, unavailable animal or late payment enter WF-15/11 before disposition |
| Fidyah (GATED) | Approved basis and dated calculation/unit, eligible recipient/partner and distribution plan | Restricted allocation according to validated policy | Evidence and correction review; never assume equivalence to generic donation or zakat |
| Recurring / pooled ongoing | Approved type and purpose, clear ongoing terms, periodic reassessment and approved provider mandate if recurring | Each successful contribution separately recorded; no indefinite mandate without affirmative consent | Unavailable purpose pauses future runs; donor-approved fallback only; canceled/unknown charge reconciled |
| CSR/grants/matching (later) | Authorized agreement, eligibility, project/matching restrictions, actual funding and milestones | Track grant/sponsor and donor cash separately; pledges are not receipts | No unconfirmed match; amendments and residual funds resolved under approved agreement |

### Campaign behavior decision table

| Trigger | Default behavior before policy approval | Required decision / evidence |
|---|---|---|
| Draft, rejected, unpublished, expired or suspended | Reject new intent; retain applicable public history and legal records | Reviewer status and reason; authorized revised version before republish |
| Target reached or deadline elapsed | Stop new intent for fixed-goal/period templates by default; ongoing template only under separately approved terms | Versioned allow-over-target / end / extension policy; disclose how excess is handled |
| Goal missed | Preserve collected purpose and hold review if original plan cannot be delivered | Feasible partial scope, additional funding, extension, eligible refund or approved alternate handling |
| Material purpose, target, fee, payee or beneficiary change | No silent retroactive edits; hold affected payouts/collection as appropriate | Reverification, new approved version, donor notice/consent where required, original snapshot retained |
| Duplicate case/misleading claims/prohibited purpose | Quarantine or reject; never publish merely because required fields are present | Reasoned human decision, policy checklist, evidence, appeal path |
| Valid delayed confirmation after closed/held/expired checkout | Record authoritative funds and lock affected allocation for review; do not allow new intent | Match original purpose/version, reconcile, lawful disposition or refund; no lost real money |
| Campaign closes after funds collected | Require reconciliation, payout/return resolution, delivery proof and remaining balance disposition before final financial close | Independent financial and operational review, redacted final report; distinguish collection close from financial close |
| No valid approval or rule for an edge case | Default deny new collection, unauthorized transfer or public evidence; retain/reconcile actual funds | Authorized policy decision; no automated redistribution, deletion or invented outcome |

## 14. Requirement-to-workflow verification index

Every domain includes the original requirements and five detailed rows (.10–.14). The matrix maps each domain's expected primary verification families; each row-level acceptance scenario must still be instantiated into positive/negative executable tests when implementation is authorized. This is a documentation-level traceability plan, not test execution or proof of completeness. WF and EC refer to [workflow contracts](docs/architecture/workflow-state-contracts.md), FIN and V to [financial contracts](docs/architecture/financial-contract.md), AUTH to [authorization contracts](docs/architecture/authorization-contract.md).

| Domain (all child requirements) | Primary WF | EC and additional checks |
|---|---|---|
| FR-01 | WF-01, WF-08 | EC-03, EC-11, EC-16; public projection and accessible discovery |
| FR-02 | WF-04, WF-08, WF-12 | EC-03, EC-08, EC-16; AUTH-11 and version conflict |
| FR-03 | WF-05, WF-06 | EC-01–04, EC-15; FIN-01–04, FIN-08, FIN-10–11; V-01–03, V-11–12, V-16 |
| FR-04 | WF-02, WF-17, WF-18 | EC-10, EC-20; AUTH-05, AUTH-08–09 |
| FR-05 | WF-15, WF-17 | EC-08–09; FIN-05, FIN-15; V-13, V-19–20; category policy signoff |
| FR-06 | WF-14 | EC-01, EC-03, EC-14; FIN-08; provider sandbox mandate and cancel race |
| FR-07 | WF-07, WF-17 | EC-10, EC-13, EC-19; AUTH-01, AUTH-06, AUTH-10 |
| FR-08 | WF-03, WF-04, WF-20 | EC-06, EC-10, EC-16; AUTH-01–04, AUTH-09 |
| FR-09 | WF-16 | EC-10–12, EC-16; AUTH-01, AUTH-07, AUTH-11 |
| FR-10 | WF-03, WF-04, WF-13 | EC-06, EC-10–11; AUTH-03–04, AUTH-09, AUTH-11 |
| FR-11 | WF-13, WF-20 | EC-06–07, EC-11, EC-16–17; AUTH-04, AUTH-12 |
| FR-12 | WF-05, WF-06, WF-09, WF-11 | EC-01–07, EC-15, EC-17; FIN-01–15 and V-01–20 |
| FR-13 | WF-04, WF-10, WF-12 | EC-08, EC-11, EC-18; AUTH-01, AUTH-04, AUTH-11 |
| FR-14 | WF-09, WF-10, WF-12 | EC-05–08, EC-18; FIN-05–08, FIN-15; V-04–07, V-20 |
| FR-15 | WF-11, WF-12, WF-18 | EC-03–09, EC-20; FIN-07–09, FIN-15; V-03, V-08–09, V-20 |
| FR-16 | WF-07, WF-17 | EC-01, EC-13, EC-19; FIN-14; V-14; AUTH-06–08 |
| FR-17 | WF-17, WF-18 | EC-01, EC-11, EC-13, EC-20; AUTH-05–06, AUTH-08, AUTH-10 |
| FR-18 | WF-19 | EC-10, EC-18–19; FIN-05, FIN-13; V-15; AUTH-01, AUTH-08 |
| FR-19 | WF-06, WF-10, WF-19 | EC-11, EC-15, EC-18–19; FIN-02, FIN-12; V-17; AUTH-08, AUTH-12 |
| FR-20 | WF-20 plus every privileged workflow | EC-10–12, EC-16–17, EC-20; AUTH-01–12; V-18; all NFR and release gates |

For P0 scope freeze, place every FR child requirement in exactly one disposition: approved in first release, approved later, gated, explicitly excluded, or awaiting decision. Link each to owner, policy version, route/module, data owner, test ID(s) and evidence in TASKS.md or an implementation traceability artifact once tasks are authorized. No unknown disposition may be silently implemented. P1 capability coverage is not a waiver of independent security, accessibility, reconciliation, privacy and legal gates.
