# Financial integrity and reconciliation contract

Version 0.2 · 2026-12-21 · **Proposal**, accounting, legal, sharia and provider sign-off required. Source requirements: [PRD](../../PRD.md) FR-03/05/06/12/14/15/16/18/19. No assertion that SR holds funds, has permission to collect, offers a wallet, or charges a fee. Actual ledger mapping depends on OQ-002–006. Use approved PSP/bank and restricted-purpose ledger; no generalized stored value without independent clearance.

## 1. Canonical vocabulary

- Intent: immutable quote reference (campaign version, purpose, amount, currency, fee and PSP policy snapshot, eligibility, expiry), not received funds.
- Payment attempt and provider event: each attempt has provider reference and signature/verification, expected merchant/account, amount and currency; provider event ID unique within provider/account. Never record redirect as payment.
- Confirmed payment: provider-authoritative successful payment. Settlement is separate clearing/account credit; reports must distinguish.
- Gross donation (G): donor-intended principal. Donor charge (C): principal plus permitted payer-borne processing additions, explicitly disclosed. Never call a donor-borne processing charge a donation. Operating allocation (O), PSP/provider cost (P), permitted separately authorized campaign allocations (A), refunds/reversals (R), and beneficiary distribution (D) are distinct.
- Restricted fund: legal operator + purpose/type + campaign/pooled scope + currency, only eligible recipients/use. Available amount is not gross, not bank cash, not platform revenue.
- Reservation: atomic commitment for one eligible fund and amount, held until authoritative cancellation/failure/settlement. Holds/already disbursed amounts reduce availability; duplicate reservations cannot exceed it.
- Reconciliation exception: mismatched amount, currency, merchant, reference, double post, unknown status, settlement difference, offline collision, chargeback shortfall or unverified payee. Apply scoped hold and qualified review.

## 2. Invariants and accounting policies

| ID | Rule | Test |
|---|---|---|
| FIN-01 | Use integer minor units and ISO currency; IDR v1 proposal; disallow floating arithmetic, negatives at intent, overflow, currency mismatch | boundary/rounding cases, unknown currency rejects |
| FIN-02 | Every posted journal is balanced by currency and operator and source event unique; no destructive change; correction/reversal linked to original | journal reconciliation invariant and duplicate mutation test |
| FIN-03 | Store source event, policy version, actor, stable transaction, account/fund and provenance; journal and outbox atomically committed | fail mid-transaction -> neither journal nor event emitted; replay creates exactly one posting |
| FIN-04 | Gross, payment charge, operational allocation, PSP fee, ad/support/promotion and payout all explicit; historical policy immutable | quote before confirmation matches posted amount; fee change does not rewrite old transaction |
| FIN-05 | Restricted funds cannot finance unrelated purpose, unrestricted ops, sponsorship or ad spend by default | unauthorized category transfer denied; legal/purpose review required |
| FIN-06 | Availability based on eligible cleared/settled or otherwise authorized provider funds less existing reservations/holds/posted net outflow; policy decides when collectible becomes available | unsettled collection cannot fund payout unless signed policy permits; concurrent requests serialized |
| FIN-07 | Payout/checker, refund/reallocation and bank/fee-policy changes independent approvals; never unilateral even admin | same actor maker/checker blocked, aged approval or payee change re-review |
| FIN-08 | Unknown result retained and reconciled; retries only using safe provider status/idempotency; no duplicate money movement | timeout then confirmation, return then new action, retry with same key |
| FIN-09 | Refund/reversal cap tied to original confirmed donation and eligibility; conflict with reserved or paid funds handled by exception; do not fabricate negative availability | partial then full/duplicate refund rejected above eligible remainder; chargeback post-payout creates reviewed shortfall |
| FIN-10 | Bank/provider settlement may be batched; match by reference and invoice/statement provenance, fees, value date; no manual override without audit | duplicate import, partial settlement, fee correction, mismatch cases |
| FIN-11 | Offline collection only separately authorized; bank/cash deposit evidence and maker-checker required; never double count online donation | same reference imported twice or overlaps PSP rejected/queued |
| FIN-12 | Period close and report snapshots immutable/reproducible; correction in open period or signed reopening; audit evidence and retention | totals reconcile at any as-of cutoff; later changes don't edit closed report |
| FIN-13 | Separate pledge, sponsorship promise and actual matched funding; record only confirmed source money as donation | unmatched promise not counted; matching cap and dedupe |
| FIN-14 | Advertising and assisted fundraising costs not automatically platform fees; explicit approved funding source, consent and immutable expense proof; per-campaign disclosures | budget cap, unauthorized spend blocked; reconcile ad invoice without changing historical quote |
| FIN-15 | Beneficiary death, change, overfunded/underfunded, unclaimed/stalled, permit expiration: preserve purpose, hold review, lawful disposition and notification | no automated cross-campaign transfer, no premature close or spending |

## 3. Example journal model — illustrative, not a chart of accounts

This intentionally models one possible **operator-controlled** accounting arrangement solely to test arithmetic, not permission to custody or actual accounting policy. If provider routes directly to a partner, legal/accounting reviewers define a different clearing and reporting model. Each transaction must debit-credit equal by currency. Amounts below are synthetic IDR.

Example: donor intends G=100,000; no payer-borne charge; approved hypothetical operating allocation O=5,000 and provider cost P=1,000 borne by permitted source. Net restricted purpose=94,000. These figures are not SR rates, legal limits or prices.

| Event | Illustrative debit | Illustrative credit | Amount and result |
|---|---|---|---|
| Authoritative confirmed payment | PSP clearing receivable 100,000 | Restricted fund liability 100,000 | gross 100,000, not yet available |
| Authorized operating allocation | Restricted fund liability 5,000 | Operating allocation payable 5,000 | only if approved and permitted |
| Provider fee deduction | Restricted fund liability 1,000 | PSP clearing receivable 1,000 | permitted expense; gross unchanged |
| Settlement received | Operator settlement cash (segregated ledger) 99,000 | PSP clearing receivable 99,000 | payment and settlement distinct; receivable now zero |
| Payout reservation 40,000 | No cash movement (reservation subledger) | No cash movement | available purpose 94,000 − 40,000 = 54,000 |
| Payout settlement | Restricted fund liability 40,000 | Operator settlement cash (segregated ledger) 40,000 | remaining restricted liability 54,000; delivery still unverified |
| Evidence approved | No new money posting unless separately incurred expenses | No posting | delivery milestone confirmed independently |

The operating allocation payable remains separately tracked; transfer/use requires approved authority and accounting. Actual accounts, classification, allocation, accrual, fees, taxes, refunds and financial reporting must be designed by finance and legal. Example deliberately excludes return, separate donor-borne charge, provider fee adjustment, mandate and cross-tenant flow; test them explicitly before launch.

## 4. Required accounting/sandbox test vectors

| Vector | Given | Expected |
|---|---|---|
| V-01 | 100k confirmed callback repeated 5 times | one G=100k posting and one receipt logical event |
| V-02 | quote 100k, valid callback 99k | exception, no auto-allocate; actual money recorded/reconciled according to reviewed policy |
| V-03 | 100k payment expired then authoritative success | not erased; reconcile/hold original intended purpose and resolve by policy |
| V-04 | cleared available 94k, two simultaneous 60k payouts | one reservation accepted, other denied/review; no overdraft |
| V-05 | approved 40k payout timeout | reserve 40k retained; status query, no independent retry |
| V-06 | provider final failed before transfer | reservation release once; no cash journal; log evidence |
| V-07 | provider transfer returned after paid | linked reversal/return event and reconcile; hold if not available yet |
| V-08 | original 100k, eligible refundable 30k, two simultaneous 20k refunds | only one 20k accepted, other capped/reviewed; no over-refund |
| V-09 | chargeback after 94k sent | recognize shortfall and stop affected payouts; reviewer decides recovery, do not alter original journal |
| V-10 | amount 100k, unrestricted fee exempt | no operating allocation; actual PSP expense still accounted according to approved policy |
| V-11 | settlement batch 200k principal minus 2k contract fee | compare provider detail/bank 198k, allocate documented cost; unmatched amount exceptions |
| V-12 | approved 25k offline and same bank ref imported again | one offline contribution; online vs offline separately projected |
| V-13 | restricted fund 100k, unrelated transfer 50k | deny regardless of balance; do not move money |
| V-14 | ad budget 10k approved separately and invoice 12k | stop excess; review request; no silent deduction from restricted fund |
| V-15 | sponsor pledge 1m, 100k eligible donor, sponsor not settled | no matched received funds displayed; separate pledge |
| V-16 | donor charge differs from principal and disclosed payer-borne PSP fee | receipt states exact donor principal, charges and total paid; balances from provider |
| V-17 | close period and later provider adjustment | new adjustment linked to prior period, snapshot unchanged pending controlled reopening |
| V-18 | data restore after payment ack with outbox incomplete | replay from persisted event/provider reconciliation, no duplicate journal or receipt |
| V-19 | qurban package reservation expires without payment | release package, no sale/donation credited; valid late payment enters review |
| V-20 | beneficiary deceased, 75k restricted amount remains | hold and review lawful disposition; no automated transfer |

## 5. Payment provider selection and settlement gates

Validate actual licensed scope, merchant/legal operator, contract permission for public donation, settlement account/entity, QRIS merchant classification, billing, availability, methods, limits/expiry, original refund feasibility, signed webhooks and key rotation, dispute/chargeback handling, payouts and status queries, bank statement access, privacy/retention, reconciliation and support. Official references: [PBI 10/2025 effective 31 Mar 2026](https://www.bi.go.id/id/publikasi/peraturan/pages/pbi_102025.aspx), [PADG 32/2025](https://jdih.bi.go.id/Web/DaftarPeraturan/Detail/1296), [BI QRIS details](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/ritel/kanal-layanan/qris/default.aspx). Merchant eligibility and all effective provider charges need verification; do not promise a 0% charge merely because BI lists a nonprofit category.

No live payment/payout, private data or regulated giving before operator and policy clearance. Release [gates](../../RELEASE.md) require signed synthetic test evidence and reconciliation, not just UI success.

## Reading a campaign balance

**Proposed discussion case for SR-P0-02.** Use the existing IDR example above. Keep the same fee assumptions throughout. The [benchmark discrepancy](../../design/refs/competitive-evidence.md#what-donors-could-do) motivates the exercise. No competitor rate determines SR policy.

| Moment | Restricted liability | Active reservation | Available for another payout |
|---|---:|---:|---:|
| Cleared after allocations | 94,000 | 0 | 94,000 |
| Payout reserved | 94,000 | 40,000 | 54,000 |
| Provider response unknown | 94,000 | 40,000 | 54,000 |
| Payout settles | 54,000 | 0 | 54,000 |
| Alternative from unknown, final failure before transfer | 94,000 | 0 | 94,000 |

At settlement, IDR 100,000 equals 5,000 operating allocation, 1,000 provider cost, 40,000 paid out and 54,000 remaining. Release the reservation as the payout posts so the public view deducts it once. A delivery report changes the evidence status independently.

For a refund request after payout, finance first checks the original terms, remaining eligibility, prior reversals and competing holds. A request alone carries no settled refund. If eligibility or funding is uncertain, retain the exception for review under FIN-07–09. Reconcile a separate second payment by its own provider reference even if the donor, amount and time resemble the first.

## Giving routines and money movement

**Proposed extension to FIN-02, FIN-08 and V-01.** Starting, editing, opening or skipping a reminder produces zero financial postings. For one authorized debit, replay the same confirmation five times and expect one donation and one logical receipt. A second distinct settlement requires separate reconciliation even when two family members give identical amounts. If a donor cancels while a provider result is unknown, retain the original occurrence for resolution and prevent new charges under the canceled mandate. A public program total must follow its published accounting basis.
