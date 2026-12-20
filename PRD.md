# Product Requirements Document — Sedekah Rombongan

**Version:** 0.1 · Product definition draft · 2026-12-20 (WIB)  
**Product:** sedekahrombongan.id (SR)  
**Authority:** Product direction confirmed by the owner in discussion; release scope, policies, and technical selections below are proposals pending approval. This is not a statement of current implementation or regulatory clearance.

## 1. Product thesis

Build an Islamic-first, inclusive digital philanthropy ecosystem: the product direction and community experience of Amalsholeh.com, the operational depth of Kitabisa.com, and the fundraising/partner capabilities evidenced by Salam Kitabisa. SR must have its own identity, content, and interface, not reproduce a competitor.

SR connects donors, verified fundraisers, qualified organizations, beneficiaries, field teams, and eventually institutional partners. It must make giving easy while preserving donor intent, beneficiary dignity, accurate financial records, accountable disbursement, and independently reviewable evidence.

**Problem:** Donation pages alone do not solve trust, verification, recurring giving, distribution, financial reconciliation, fund restrictions, or sustainable partner fundraising. Smaller organizations often lack integrated technology and operational workflows.

**Goals:** trustworthy discovery and giving; accessible mobile-first experience; clear donation-to-impact traceability; verified and accountable campaigns; a unified platform for authorized partner operations; Islamic giving categories with explicit eligibility and purpose; incremental expansion without weakening financial or data integrity.

**Non-goals:** peer-to-peer lending, investment, securities or profit-sharing, general wallet issuance, insurance underwriting, speculative finance, unauthorized collection/distribution of zakat or wakaf, unconditional guarantee of third-party individual claims, coercive donor acquisition, cloning competitor UI. Do not sell or exploit donor data.

## 2. Evidence and benchmark (reviewed 2026-12-20)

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

**Giving types** (fund restrictions, independently of cause category): general donation/sedekah, infak, zakat, wakaf, qurban, fidyah and recurring giving. Religious categories are GATED until authorized organizations, applicable rules and fund handling are approved. Recurring is a schedule, not a legal fund type.

**Cause categories:** medical/health, orphan/dhuafa support, education, mosque/pesantren, disaster, humanitarian relief, basic needs, livelihood, food/water/sanitation, environment, infrastructure. Public donation remains inclusive; avoid assigning a donor's religion based on a campaign.

**Key journeys**

1. Discover → inspect campaign/organizer/legal-purpose details → choose amount → review fees and consent → PSP payment → confirmed receipt → updates/impact.
2. Partner onboarding → verify entity and officers → configure tenant permissions → draft campaign and evidence → moderation → publish approved version → operate and report.
3. Donor chooses fundraiser link → same canonical program → payment → attributed settled transaction, no independent claim on restricted money.
4. Campaign owner requests payout → verified destination & balance check → substantiation and maker-checker review → authorized payment → reconciliation → delivery evidence → public redacted update.
5. Suspicious report / stalled funds → triage → hold or investigation → documented decision, donor communication, legally permitted refund/reallocation → ledger/reports.
6. Donor opts in to scheduled giving → authorized provider mandate → execution/receipt → retry or pause notice → cancel at any time subject to executed transactions.
7. Authorized religious partner → approved purpose and category policy → distinct fund stream → category-specific delivery evidence.
8. Institutional partner (later) → proposal → approved allocation → milestones → impact and financial reporting.

## 5. Scope and phases

The owner confirmed the destination, not the release sequence. Proposed delivery stages:

- **P0 Definition and gates:** approve launch entity/brand rights, legal/fund-flow model, requirements, visual direction, technology selection, testable contracts.
- **P1 Safe core (proposed first production slice):** curated campaigns from authorized operators; public discovery and checkout with licensed PSP, transaction ledger, receipts, verification, payout, evidence, support and audit; mobile-first responsive web. Use IDR, local time display and no self-issued stored value. Sandbox until operational/legal gates pass.
- **P2 Partner and growth:** verified organizations, role-scoped workspace, fundraiser links, donor lifecycle, reporting, consent-aware analytics, partner webhooks; roll out controlled pilots.
- **P3 Expansion:** co-branding, domain verification, recurring provider mandates, additional religious products with independent approval; institutional and field operations where required.
- **P4 Ecosystem:** advanced CSR/impact, integrations, richer personalization and optional native apps after data-supported need. Do not launch all financial categories at once.
- **GATED:** wallet/stored-value, collection on behalf of third parties, zakat/wakaf/qurban/fidyah, cross-border processing/delivery, financial guarantees, fundraising compensation and AI decisioning require specific compliance, security, and operational signoff.

Phase labels are priorities and dependencies, not committed dates or estimates.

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

### FR-05 — Islamic giving (P3, GATED except general donation/sedekah subject to P1 approval)
- FR-05.1 Distinguish zakat, infak, sedekah, wakaf, qurban, fidyah; version eligibility, authorized recipient/partner, applicable restrictions, calculation and allocation policies.
- FR-05.2 Ensure separate accounting by restricted purpose, zakat calculation disclosures, wakaf/rule-specific consent and authorized delivery; qurban fulfillment evidence. Never represent generic charity as legally qualified zakat/wakaf.
- **AC:** unapproved categories are disabled at API and UI; restricted fund cannot pay an incompatible purpose; valid category shows partner/conditions/receipt and obtains required consent; reports preserve fund type and evidence.

### FR-06 — Recurring giving (P3)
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

## 10. Launch conditions and questions

**Legal and compliance sources, verified as public references:** [PP 29/1980](https://peraturan.bpk.go.id/Details/66625/pp-no-29-tahun-1980), [Permensos 8/2021](https://peraturan.bpk.go.id/Details/217212/permensos-no-8-tahun-2021) as amended by [Permensos 8/2024](https://peraturan.bpk.go.id/Details/311984/permensos-no-8-tahun-2024), [UU 23/2011 Zakat](https://peraturan.bpk.go.id/Details/39267/uu-no-23-tahun-2011), [UU 41/2004 Wakaf](https://peraturan.bpk.go.id/Details/40788/uu-no-), [UU 27/2022 PDP](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022), [Bank Indonesia payment system licensing](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/perizinan/default.aspx), [Meta data compliance](https://business.facebook.com/business/data-privacy/compliance). These are inputs for qualified review, not legal advice or proof of SR authorization.

**Open questions:** see [DECISIONS.md](DECISIONS.md). Confirm relationship/rights to the existing Sedekah Rombongan identity before public deployment; confirm operator, permits, eligible fund types, licensed payment and disbursement model, fees, jurisdiction, partner access, data retention, visual identity, technical stack and first-release scope. No real funds or real beneficiary data until gates pass.

See [ARCHITECTURE.md](ARCHITECTURE.md), [DESIGN.md](DESIGN.md), [design/brief.md](design/brief.md), [OBSERVABILITY.md](OBSERVABILITY.md), [RELEASE.md](RELEASE.md), [TASKS.md](TASKS.md) and [STATUS.md](STATUS.md).
