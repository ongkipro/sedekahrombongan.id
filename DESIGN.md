# Design system and UI/UX — Sedekah Rombongan

Draft 0.1 · 2026-12-20. **Confirmed:** original SR identity, Islamic-first/inclusive approach, benchmark operational depth. **Proposal:** the following visual and interaction system; no approved art direction, exact palette or assets yet. See [design/brief.md](design/brief.md) and [DECISIONS.md](DECISIONS.md).

## UX principles

Trust first; donor intent first; clear outcome rather than persuasion; progressive disclosure for complex forms; fast mobile; accessible by keyboard/touch; privacy by default. Give errors specific recovery steps. Never show hidden fees, false urgency, fake donation activity, auto-selected recurring commitments, prechecked optional consent or misleading verified status.

## Proposed tokens (not final brand)

| Token | Candidate | Purpose |
|---|---|---|
| background | #FFFFFF | primary surface |
| surface-muted | #F4F7F5 | grouping |
| text-primary | #142B22 | readable content |
| text-secondary | #4B5F54 | supplemental data |
| brand | #126B49 | primary action |
| brand-strong | #07543A | active/strong emphasis |
| border | #D6E0D9 | separation |
| success | #146B3A | confirmed state |
| warning | #8A5300 | action required |
| danger | #B42318 | error/hold |
| focus | #175CD3 | explicit focus ring |

Validate every foreground/background pair before acceptance; never use only color to convey state. White-first public and operational screens; avoid decorative badges and visual clutter. System font or licensed font selected after script coverage; public body 16px, mobile labels readable, tabular nums for IDR. Candidate type scale 12/14/16/18/20/24/32/40px; line height 1.4–1.6 body; no critical text under 14px. Space scale 4/8/12/16/24/32/48/64; radius 8/12/16; restrained shadows. Support fluid widths, not fixed screenshot layout.

## Information architecture

Public: Home → causes/search → campaign → amount/review → provider checkout → pending/confirmed status → receipt/updates. Account, help/report and approved organizer profile accessible without getting lost.

Workspace: overview (role-based), campaigns, case/evidence, donors (scope), fundraiser, finance/distribution, reports, settings. Navigation adapts to permitted modules only. Staff review queues show task, priority/reason, due status and audit context. Finance maker/checker views are separate; never add override as visible shortcut without authorization.

## Layout rules

- Mobile 360–767: single-column, full-width core content, persistent donate action only where it does not obscure content; safe-area padding; navigation labels; payment form linear and keyboard-friendly.
- Tablet 768–1023: two-column where content permits, collapsible workspace menu; no forced scroll horizontally except labeled dense tables with alternative.
- Desktop ≥1024: centered max-width public reading area (~1120–1280), campaign detail split main story and giving summary; workspace sidebar + contextual content with filters, optional detail panel.
- Preserve state across navigation, do not hide essential information in hover. Display currency and indonesian localization consistently; date/time/timezone explicit. Use long/crowded real-language test strings.

## Components and states

| Component | Content/interactions | Required states |
|---|---|---|
| Campaign card | permitted photo/title, organizer, purpose, raised basis, target/ongoing, deadline, link | skeleton, active, completed, paused, restricted, data error |
| Category navigation | labeled icons/tabs, search/filter and result counts | selected/unavailable/empty/loading |
| Campaign detail | story, evidence/usage, organizer, verification scope, updates, fundraiser/report, donate | active/ended/hold/not found, disclosure, redacted evidence |
| Money amount input | presets, custom amount, clear IDR, min/max, fee review | empty/invalid/valid/processing/disabled |
| Consent control | clear separate optional consent and necessary terms; unchecked optional defaults | selected/declined/error, preference recovery |
| Payment status | authoritative pending/success/failure/reversed, retry/status action | pending, confirmed, expired, mismatch/review, refund |
| Impact/update | delivery milestone, amount, approved evidence/source, dates | awaiting verification, published, corrected, unavailable |
| Workspace table | meaningful columns, sort/filter/pagination, role-scoped actions, export if authorized | empty, loading, error, no permission, selected, outdated |
| Review and payout forms | request evidence, scope/source, restrictions, amount, approved payee, decision reason | draft, validation, held, submitted, approved/rejected, pending/unknown |
| Dialog/toast | confirm destructive/money action, clear outcomes, keyboard trap only modal | loading, error, cancellation, success |

No UI client state alone may authorize a transaction. All mutations re-check server permission/status. Display gross/net/available balances distinctly and explain withheld amounts. Use non-identifying public content and separate secure file viewer for reviewers.

## Accessibility and content

Target WCAG 2.2 AA: meaningful semantic headings/landmarks, visible focus, full keyboard flow, accessible name for icons, form label and error association, text alternatives for permitted images, minimum comfortable touch target (~44px), reduced-motion support; contrast and zoom tests. Status uses text/icon + color; live updates announced without excessive noise. No autoplay media by default, no misleading donation countdown. Support responsive currency values, long titles, unknown/empty states and degraded network.

## Design readiness

Candidate visual direction is deliberately not frozen. Owner must approve actual identity, logo, visual route, typography and responsive screen prototypes. Use synthetic data and distinct design, not copied layouts. Test flows at 360, 390, 768, 1280, 1440 px, zoom and keyboard. Link reviewed captures/visuals under the folders prescribed in AGENTS.md when available. No UI was rendered or visually verified yet.

## Deep-audit interaction coverage (Proposal, 2026-12-21)

The initial color/font choices remain candidates. Source observations: [competitive evidence](design/refs/competitive-evidence.md). Wireframes and screenshots not yet produced. Extend screen state inventory before visual freeze; use original hierarchy, not traced competitor layout.

| Flow | Must visualize and test |
|---|---|
| Home/discovery | eligible featured, urgent with verified context, category/giving type distinct, search/filter/sort, empty/offline/error, inactive collection hidden, canonical share, no fake counts |
| Campaign detail | fixed/ongoing/pooled, verified scope, itemized budget/fees/assisted promotion where approved, gross/net/date definitions, separate delivery, reported/paused/closed/overfunded, amendment and corrected update history |
| Checkout | guest/authenticated, anonymity vs receipt identity, dedication optional, amount validation, method/fee quote (no hidden charges), consent separate, provider handoff, pending/expired/declined/late review/error/reversed/refund, secure receipt claim |
| Donor area | own receipts/status, editable preferences and privacy requests, followed programs, support ticket, scheduled giving pause/change/cancel and unknown/failed occurrence (gated) |
| Fundraiser | approval, selected canonical campaign, link/QR, attribution window, settled/net/reversal metrics, revoked link, privacy-safe share asset and no implied commission |
| Partner | application and document expiry, tenant switch/team invite/revoke, campaign draft/preview/review/amendment, budget, payout/hold, proof/redaction, export permission/consent, domain setup and preview |
| Verification/risk | assignment queues, required evidence matrix, review reason, approved/revision/reject/expiry, investigation/hold scope/appeal, protected file access, no leaking identity or medical info |
| Finance | payment vs settlement, exception queue, statement match, restriction and available calculation, maker vs checker, approval invalidation, reserve/payout pending/unknown/returned, refund/reallocation eligibility; separate permissions |
| Beneficiary/field | intake and protected consent, assignment/handover, case outcome, deceased/unreachable review, plan/batch/partial delivery, evidence rejected/approved and final closure |
| Marketing | permissioned pixel/webhook config, consent state, event test safe (synthetic only), source attribution, promotional agreement/budget/costs, revoke/disable, safe report dimensions |
| Religious giving | type-specific availability, qualified partner, intent/calculator basis, qurban reservation/cutoff/fulfillment, fidyah/wakaf restrictions, authorized proof, blocked/unavailable state (gated) |
| Corporate and audit | grant/matching promise vs actual settlement, milestones and evidence, reports with methodology/period/version, scoped read-only auditor, full audit trail |
| Admin | role/policy/version changes, approval and emergency disable controls, event/reconciliation alert state, safe release, audit and support queue |

### Content and interaction contract

Make destructive, high-risk and monetary actions explicit: action amount, source/destination, scope, eligibility, confirm reason, separate approver; unknown outcomes must show pending and prevent redundant submission, not generic success. Show the user's current role and tenant on authenticated screens. Sign-out and tenant changes reset sensitive caches. Responsive tables expose summary/filters and accessible horizontal overflow or card view; don't hide financial fields. Versioned disclosure and verification badge label scope, not guaranteed correctness. No real beneficiary photos in prototypes. Avoid exposing private docs through share previews, downloads or search.

Every PRD domain has a screen group and workflow in [brief](design/brief.md); tests must trace capability IDs, including loading, empty, error, blocked, canceled, partial, review, expired, permission denied and mobile/desktop/keyboard states. Final approved tokens, content assets and prototype remain open OQ-008.
