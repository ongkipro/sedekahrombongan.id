# Design system and UI/UX — Sedekah Rombongan

Draft 0.2 · 22 December 2026. DEC-003 and DEC-004 set the product direction. The owner still needs to select the visual identity, palette, assets and interaction design. See [design/brief.md](design/brief.md) and [DECISIONS.md](DECISIONS.md).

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
| border | #D6E0D9 | decorative separators |
| control-border | #63796F | input boundaries on white |
| dawn-surface | #FFF2D9 | optional Subuh schedule preview |
| dawn-text | #915117 | time and supporting text on dawn-surface |
| success | #146B3A | confirmed state |
| warning | #8A5300 | action required |
| danger | #B42318 | error/hold |
| focus | #175CD3 | explicit focus ring |

Validate every foreground/background pair before acceptance; never use only color to convey state. White-first public and operational screens; avoid decorative badges and visual clutter. System font or licensed font selected after script coverage; public body 16px, mobile labels readable, tabular nums for IDR. Candidate type scale 12/14/16/18/20/24/32/40px; line height 1.4–1.6 body; no critical text under 14px. Space scale 4/8/12/16/24/32/48/64; radius 8/12/16; restrained shadows. Support fluid widths, not fixed screenshot layout.

The proposed green action on white has a calculated contrast ratio of 6.51:1. Dawn text on the dawn surface measures 5.59:1 using the WCAG relative luminance formula. Check actual rendered states separately.

### Visual rhythm and feedback

Use a warm dawn panel for the next Subuh reminder. Lead with the local time and the selected program. Reserve deep green for the primary action and blue for focus. Use white for financial tables. Candidate typefaces are DM Sans for public headings and Inter for controls and tabular amounts, with system fallbacks.

Use a private calendar with labeled entries for a reminder, a pending payment and a confirmed gift. Selecting a date opens a readable list. An empty day carries no judgment. Announce changed selections and amounts to assistive technology. Keep transitions brief, honor reduced motion and never animate an unconfirmed balance into a success state.

## Information architecture

Public: Home → causes/search → campaign → amount/review → provider checkout → pending/confirmed status → receipt/updates. Account, help/report and approved organizer profile accessible without getting lost.

Workspace: overview (role-based), campaigns, case/evidence, donors (scope), fundraiser, finance/distribution, reports, settings. Navigation adapts to permitted modules only. Staff review queues show task, priority/reason, due status and audit context. Finance maker/checker views are separate; never add override as visible shortcut without authorization.

### Proposed donor experience

| Moment | What the donor sees | Interaction check |
|---|---|---|
| First visit | A clear way to find a program, a small selection of eligible causes and access to previous gifts or help. | A featured appeal leaves search and navigation usable. A shared link goes straight to the approved program. |
| Choosing a cause | The need, organizer, scope of verification, time period and use of funds. | An ongoing fund shows its reporting period. Reserve percentage bars for meaningful targets. |
| Giving | Editable amount, payment method, expected verification time, total and public name preference. | On a second program, surface a remembered method for confirmation. Recalculate the summary after edits and keep optional permissions separate. |
| Returning | The last verified event, its time and one safe next step. | A delayed response keeps the original reference visible. A closed appeal keeps its updates and removes the payment action. |
| Checking impact | A readable breakdown of deductions, funds released, balance and dated delivery evidence. | Loading, unavailable data and a confirmed zero have distinct states. Preserve focus when opening and closing the breakdown. |

At narrow widths, keep the purpose and total readable when the keyboard opens. At wide widths, keep the same facts beside the editable controls. A donor should be able to locate them in reading order at either width. [Comparison tasks](PRD.md#proposed-comparison-protocol)

### Shared giving and routine controls

**Proposal.** Let people start with a cause or a routine. Highlight Sedekah Subuh and Sedekah Rutin on the home screen alongside program discovery. A shared link opens the intended program directly. Keep a one-time gift easy to find when automation is unavailable.

| Surface | Required information | Interaction to verify |
|---|---|---|
| Program invitation | Purpose, approved title, public link and program-wide progress | Preview the invitation before sharing. Include no private reference, amount, membership or schedule. A closed link opens the final update. |
| Subuh setup | City or fixed time, day selection, delay when relevant, channel, local zone and next reminder | Show the next local date and time before saving. If prayer data is unavailable, explain how to choose a personal time. |
| Routine settings | Separate rows for reminders and authorized payments. Show the next action, amount for a charge, status and controls. | Give each action a specific label such as “Pause reminders” or “Stop future payments”. After either action, show what is still active. |
| Return from a reminder | Original cause, availability, recent personal payment status after verification and a way to skip | If today's payment is pending, surface recovery before another commitment. If the cause closed, explain why the routine paused. |
| Shared results | Date, total basis, latest approved work and next update | A donor can share the report without attaching a private receipt. |

Check both widths with keyboard and screen reader. Announce schedule changes in words and preserve focus after a pause, edit or cancellation. [Workflow examples](docs/architecture/workflow-state-contracts.md#giving-routines)

## Administration workspace

**DEC-005 · Volum Admin.** Use the [inspected template](design/refs/competitive-evidence.md#routine-giving-and-dashboard-references) for the shell, workspace switcher, navigation, data tables and overlays. The following size and color choices are proposals. Preserve applicable attribution on adoption. The template's demo modules and client layout supply no SR permissions.

- Start with a 56 px sticky header, 256 px sidebar, 24 px page title, 14 px desktop table text and 12 px metadata. Use 16 px mobile inputs and at least 44 px touch targets. Show the active workspace and role. Collapse navigation into a drawer on phones.
- Open on the queue relevant to the current role. A reviewer sees cases awaiting evidence, finance sees unmatched payments and held payouts, and support sees unresolved donor requests. Selecting a count applies the corresponding filter and shows the period and last refresh.
- For finance, align IDR values on the right. Keep payment, settlement and payout states distinct. Show the next permitted action, owner and age. Use a short detail panel for inspection and a dedicated record for review or approval.
- Keep active filters, sort order, pagination and focus on return within the same authorized scope. Clear sensitive selection and cached detail when changing workspace. On narrow screens, keep the reference, amount, status and action visible and expose remaining fields in an accessible detail view.
- Use a muted surface for the current navigation item and a visible focus ring. Pair amber holds and red failures with a label and next step. Require authoritative confirmation before showing financial success.

Verify at 390, 768, 1366 and 1536 px with keyboard, touch, long program names, large IDR amounts and denied access. Check that a support agent can find a failed reminder without seeing a donor’s payment credentials or prayer schedule.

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

The initial color/font choices remain candidates. Source observations: [competitive evidence](design/refs/competitive-evidence.md). SR wireframes and rendered screens are pending. The register covers external references. Extend screen state inventory before visual freeze; use original hierarchy, not traced competitor layout.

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
