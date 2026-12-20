# Visual design brief — Sedekah Rombongan

Draft 0.1 · 2026-12-20  
Purpose: inform original UI design; candidate references only. No approved logo, palette, font or imagery files were supplied. Confirm identity rights before public use.

## Brief

Product: sedekahrombongan.id, Islamic-first digital giving with expansive humanitarian causes, not a copy of Amalsholeh or Kitabisa. Audiences: mobile-first Indonesian donors (including guests, older users and low-bandwidth devices), fundraisers, partner admins, field teams, finance/verifiers and corporate users. Public-facing copy in Bahasa Indonesia, warm, respectful and plain; technical design documentation in English.

Primary action: choose a legitimate program and complete an informed, secure donation. Secondary actions: search categories, learn about the organizer and use of funds, view account/receipt, become an approved partner or fundraiser, report concerns. Never pressure a donor, manufacture urgency/social proof, publish distressing imagery without consent, or imply guaranteed spiritual/medical outcomes.

## Content and brand boundaries

- Use owner-provided brand assets when approved; verify permission for name, domain, logo, media and any existing relationship. No competitor screenshots or trademarks embedded in production UI.
- Use authentic, permissioned beneficiary photos; redaction/alternative illustration where identifiable sensitive subjects are not permitted. Never fabricate beneficiary stories, donor counts, raised funds, impact or certifications. Use clearly marked synthetic content for prototypes.
- Explicitly communicate verified scope, source and date; show payment completion separately from distribution. Plain fee/terms and anonymous-donation semantics.
- Mobile-first, minimal UI chrome, clear CTA, accessible layout, non-judgmental Islamic tone; appropriate RTL support only for actual Arabic text where required.

## Candidate reference audit (public documentation, reviewed 2026-12-20)

| Reference | Observed pattern and source | Use for SR / intentional deviation |
|---|---|---|
| [Amalsholeh](https://www.amalsholeh.com/) and [about](https://www.amalsholeh.com/page/about) | Muslim-centered language, program discovery, sedekah routine, donation history/inbox/account | Islamic-first navigation and daily use; design original hierarchy and typography |
| [Amalsholeh sample campaign and evidence](https://www.amalsholeh.com/bedahdapur-pondokpesantren) | Goal, organizer verification, fundraiser, news and donor list | Clear program detail and redacted usage updates; never imitate exact layout |
| [Amalsholeh partner co-branding](https://help.amalsholeh.com/apa-itu-co-branding/) | Partner branded website and payments | Tenant identity with mandatory operator disclosure |
| [Kitabisa transparency](https://amanah.kitabisa.com/blog-kitabisa/transparansi/) | Verification, plan and periodic updates | Evidence-first campaign detail, distinct stages and report mechanism |
| [Kitabisa recurring donation](https://donasiotomatis.kitabisa.com/menu/home) | Scheduling, category/program choice | Clear amount/frequency, explicit mandate/cancel controls |
| [Salam Kitabisa FAQ](https://salam.kitabisa.com/faq) | Curated Islamic campaigners and optional partner tracking/data consent | Partner onboarding and privacy choices in checkout |
| [Kitabisa ORG](https://www.kitabisa.org/) | Institutional funding and impact reporting | B2B workspace and evidence-based reporting later |

Capture method: public indexed documentation/text reviewed; narrow/wide viewport screenshots have NOT been captured and visual similarity, checkout interaction and authenticated screens are not verified. Before visual direction approval, collect lawful mobile/desktop captures and document observed patterns in design/refs/ (supporting folder from AGENTS.md). Do not treat references as implementation assets. Document comparison in design/compare/ only after SR renders.

## Screen inventory (target; gated features marked)

| Screen group | Required screen/state coverage | FR |
|---|---|---|
| Public | Home, discovery/search/category, campaign detail, organization profile, legal/about/help/report, no results, ended/held | FR-01,19 |
| Checkout | Amount, review with fees/consent, hosted payment handoff, pending/success/failure/expired/refunded, receipt recovery | FR-03,15 |
| Donor | History/detail, impact updates, preferences, support, account recovery, recurring setup/cancel (gated) | FR-04,06,17 |
| Islamic giving | Type-specific eligibility, policy, allowed partner, calculation/receipt/evidence, unavailable state (gated) | FR-05 |
| Fundraiser | Program selection, share link, net attribution, metrics, report/export permission | FR-07,16 |
| Partner | Onboarding, documents, team/roles, campaign editor/preview/review, donors (authorized), payout, reports, co-branding (later) | FR-02,08,09,10,12,16 |
| Verification/risk | Queues, case detail, secure evidence, reason, revision, approve/reject/hold/appeal | FR-10,11,13,15 |
| Finance | Settlements, reconciliation exceptions, balance/purpose, payout request and distinct approvals, refund/reversal | FR-12,15 |
| Field | Assigned cases, distribution plan, media evidence, publish review | FR-13,14 |
| Corporate | Proposals, grants, milestone and impact report (later) | FR-18,19 |
| Admin | Operator policy, tenant scopes, audit and safe flags | FR-20 |

## Proposed visual directions for owner selection

A. Warm editorial Islamic philanthropy — calm cream/white, deep green, restrained accents and human stories.  
B. Modern civic trust — bright neutral background, deep teal, disciplined evidence hierarchy and dense operational workspaces.  
C. Quiet community utility — white-first, soft sage, minimal chrome, friendly approachable interface.

Recommendation: A for public warmth and B's information hierarchy for private workspace; same tokens and semantics. None are accepted brand decisions. Validate identity and contrast before freezing. Use [../DESIGN.md](../DESIGN.md) for candidate system rules and owner approval.

## Design deliverables and verification

1. Approve brand assets/direction and benchmark captures.
2. Create original responsive low-fidelity sitemap and user flows; verify navigation, statuses, disclosures, privacy and error states.
3. Design actual component library and prototype with realistic synthetic content, not fabricated trust signals.
4. Review narrow (360/390px), tablet (768px), large desktop (1280/1440px), keyboard, zoom and long Bahasa Indonesia content; support RTL only where necessary.
5. Document accepted decisions and design comparisons; link artifacts in DESIGN.md. Accessibility/compliance and finance review required for checkout/verification/payout.

## Deep-audit reference update (2026-12-21)

[Competitive evidence register](refs/competitive-evidence.md) now records 22 grouped public evidence entries, including campaign amendment, homepage curation, assisted promotion, explicit ad costs, evidence and refund policies, institutional partnership and donor privacy. Reference method is text/public documentation; visual viewport captures are still missing, so visual design decisions are proposals.

Additional scope for design review: explicit operator identity; proof vs payment vs delivery; charge/fee/amount clarity, donation anonymous vs receipt identity, stale/mismatch/late payment; donor complaint and refund; halted/closed and changed beneficiary; consent/marketing; tenant and role switch; review queues and sensitive evidence; payout unknown/returned; partner domain verification; conditional religious product type and actual fulfillment. Screen state details in [../DESIGN.md](../DESIGN.md), workflow contract in [../docs/architecture/workflow-state-contracts.md](../docs/architecture/workflow-state-contracts.md).

Before visual freeze: owner confirms brand rights/assets and chosen direction; design lawful reference captures at stated narrow/wide widths, original screen maps and synthetic prototypes; record review, intentional deviations and actual measured accessibility in the prescribed supporting folders. No visual parity or implementation claimed.
