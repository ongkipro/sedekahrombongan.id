# Competitive evidence register — SR

The owner chose AmalSholeh as the primary reference for positioning and donor experience. The other studies help define how the system should work behind that experience. [DEC-003](../../DECISIONS.md) · [Proposed comparison tasks](../../PRD.md#proposed-comparison-protocol)

## Public documentation reviewed on 21 December 2026

REF-01–22 record the original text review. Each entry describes a publisher claim or public page. The later browser and reachability checks below have different scopes. A platform policy supplies context for a design decision. SR still needs its own policy, accountable operator and approval.

| ID | Source URL | Observed public pattern | Related requirement and reason | 22 Dec GET, in link order |
|---|---|---|---|---|
| REF-01 | [Amalsholeh about](https://www.amalsholeh.com/page/about) | Muslim-focused giving and legal information | FR-01/05/19 positioning, operator trust | 200 |
| REF-02 | [Amalsholeh FAQ](https://www.amalsholeh.com/page/faq) | Account and campaign operations, period and payout | FR-02/10/12 review and lifecycle | 200 |
| REF-03 | [Amalsholeh sample program](https://www.amalsholeh.com/bedahdapur-pondokpesantren) | Program progress, organizer, fundraiser, donor updates/usage | FR-01/07/14/19 public detail | 200 |
| REF-04 | [Amalsholeh co-branding](https://help.amalsholeh.com/apa-itu-co-branding/) and [setup](https://help.amalsholeh.com/setup-co-branding/) | Branded partner website, own domain/subdomain, builder | FR-08/09 grow partner distribution | 200, 200 |
| REF-05 | [Amalsholeh Meta event](https://help.amalsholeh.com/panduan-lengkap-pengisian-meta-event/) and [webhooks](https://help.amalsholeh.com/fitur-webhook-untuk-integrasi-third-party/) | Pixel/CAPI and successful donation event integration | FR-16 permissioned growth integrations | 200, 200 |
| REF-06 | [Amalsholeh helpdesk](https://help.amalsholeh.com/) | Program creation, nominal settings/manual donations, data downloads, promotion requests | FR-02/03/16/17 partner operation; verify actual current UI before freezing | 200 |
| REF-07 | [Amalsholeh routine giving](https://www.amalsholeh.com/bantu-biaya-pendidikan/seru) | configurable frequency/time/amount, Saku Kebaikan option | FR-06 gated recurring; provider approval rather than assume wallet | 200 |
| REF-08 | [Kitabisa transparency](https://amanah.kitabisa.com/blog-kitabisa/transparansi/) and [verification](https://amanah.kitabisa.com/2026/06/16/bagaimana-kitabisa-memverifikasi-keaslian-sebuah-penggalangan-dana/) | Identity/story/medical and field investigation, updates | FR-10/11/13/14/19 genuine verification | 302, 302 |
| REF-09 | [Kitabisa target edit](https://kitabisa.zendesk.com/hc/en-us/articles/360000368533-Apakah-target-donasi-dapat-diubah) and [live edit](https://kitabisa.zendesk.com/hc/en-us/articles/360000367793-Apakah-saya-bisa-edit-galang-dana-setelah-live) | Certain medical/description edits constrained | FR-02 versioned amendments | 403, 403 |
| REF-10 | [Kitabisa application guidance](https://kitabisa.zendesk.com/hc/en-us/articles/360011817093-Panduan-Menggalang-Dana-Donasi-Kitabisa-Community-Guideline) | Prohibitions and specific conditions for needs | FR-02/10/11 policy matrix | 403 |
| REF-11 | [Kitabisa payout rejection](https://kitabisa.zendesk.com/hc/en-us/articles/360015677394-Mengapa-permintaan-pencairan-saya-ditolak) and [proof](https://kitabisa.zendesk.com/hc/en-us/articles/62068521845529-Tentang-Bukti-Penggunaan-Dana) | Payee, prior expense proof, purpose checks | FR-12/14/15 maker-checker and proof | 403, 403 |
| REF-12 | [Kitabisa refund](https://kitabisa.zendesk.com/hc/en-us/articles/6833571176089-Pengembalian-Donasi-Refund), [donor protection](https://amanah.kitabisa.com/2026/06/16/garansi-donasi-kitabisa/) and [stalled funds](https://amanah.kitabisa.com/2026/06/16/hasil-donasi-yang-belum-penggalang-dana-cairkan-dalam-jangka-waktu-lebih-dari-satu-tahun-akan-digunakan-untuk-apa/) | Policy-specific eligibility, unclaimed money disposition | FR-15 refund/reallocation requires SR policy; do not copy deadlines | 403, 302, 302 |
| REF-13 | [Kitabisa automatic giving](https://donasiotomatis.kitabisa.com/menu/home) | schedule/cause, donation pocket | FR-06 recurring design, wallet gated | 302 |
| REF-14 | [Kitabisa fundraiser](https://kitabisa.zendesk.com/hc/en-us/articles/360000370393-Bagaimana-cara-menjadi-fundraiser) | separate fundraiser link/target, underlying campaign | FR-07 attribution, no automatic commission | 403 |
| REF-15 | [Kitabisa anonymous donation](https://kitabisa.zendesk.com/hc/en-us/articles/360016151153-Apakah-yang-dimaksud-dengan-donasi-sebagai-anonim) and [donor export](https://kitabisa.zendesk.com/hc/en-us/articles/360000597393-Apakah-saya-bisa-mendapatkan-data-donatur) | public anonymity, limited campaigner list | FR-03/04/17 privacy and scoped exports | 403, 403 |
| REF-16 | [Kitabisa homepage curation](https://kitabisa.zendesk.com/hc/en-us/articles/360000366633-Bagaimana-agar-penggalangan-saya-muncul-di-homepage-Kitabisa) | team/system chooses eligible featured programs | FR-01 curation (not copying exact algorithm) | 403 |
| REF-17 | [Kitabisa promotion support](https://kitabisa.zendesk.com/hc/en-us/articles/4821265539481-FAQ-Seputar-Skema-Pendampingan-dan-Promosi-Galang-Dana), [ad costs](https://kitabisa.zendesk.com/hc/en-us/articles/63750166934937-Apa-itu-Biaya-Iklan-pada-galang-dana) | selected campaigns, agreement, ads separately disclosed as usage | FR-16 approval, reconciliation: SR not automatically allowed | 403, 403 |
| REF-18 | [Kitabisa definitions](https://kitabisa.zendesk.com/hc/en-us/articles/6838661174681-Ketentuan-Umum-dan-Definisi) and [campaigner terms](https://kitabisa.zendesk.com/hc/en-us/articles/6838736566041-Ketentuan-Penggalang-Dana-Donasi) | separate medical support, companion cost, death, cross-subsidy arrangements | FR-02/12/13/14/15 category exceptions; not default SR policy | 403, 403 |
| REF-19 | [Kitabisa partnerships](https://kitabisa.zendesk.com/hc/en-us/articles/360000366473-Bagaimana-cara-mengirimkan-penawaran-kerjasama) and [Kitabisa ORG](https://www.kitabisa.org/) | NGOs, CSR, influencers, zakat, hospitals, impact solutions | FR-08/13/18/19 partner ecosystem | 403, 200 |
| REF-20 | [Kitabisa report index](https://laporan.kitabisa.com/) | annual financial reports index | FR-19 reviewable accountability, not claiming examined financials | 302 |
| REF-21 | [Salam FAQ](https://salam.kitabisa.com/faq) and [terms](https://salam.kitabisa.com/terms) | curated Islamic partners, custom Pixel, consented limited donor data | FR-05/08/16/17 direct niche competitor | DNS, DNS |
| REF-22 | [Kitabisa costs](https://amanah.kitabisa.com/2026/10/30/biaya-usaha-pengumpulan-sumbangan-dan-biaya-layanan-pembayaran-pada-donasi-di-kitabisa/) and [Amalsholeh terms](https://site.amalsholeh.com/syarat-ketentuan/) | documented standard 5% collection fee with exceptions and payment charges | FR-03/12 separate costs; not SR rate | 302, 200 |

## What donors could do

**Observed on 20 December 2026.** Signed-out Chrome sessions used 390 × 844 and 1440 × 900 CSS pixels. The two AmalSholeh journeys reached blank guest forms in the follow-up. No participant submitted a payment. An earlier timeout is insufficient evidence of a missing step.

| Journey | Observation at the sampled widths | Implication for SR |
|---|---|---|
| [Home](https://www.amalsholeh.com/) to [programs](https://www.amalsholeh.com/programs) | A dismissible appeal covered the first view. Search, program filters and personal donation navigation supported different intents. | Let guests browse immediately and returning donors find a previous gift. |
| [Water](https://www.amalsholeh.com/bantusedekahair) and [relief](https://www.amalsholeh.com/solidaritas-untuk-palestina) | Presets differed by campaign. A visitor could see the organizer, progress and a breakdown of funds. | Explain why a program needs support. Use a reporting period for ongoing giving and a target for a bounded appeal. |
| Repeat visit within one browser context | Choosing QRIS or a bank transfer on one appeal carried the method into the next. The summary supported edits and a public-name control. Manual and automatic verification had different expectations. Persistence on another device is unknown. | Confirm a carried method and show the applicable delay before commitment. |
| [Updates](https://www.amalsholeh.com/bantusedekahair/news) | The feed changed from zero to four entries after loading. Two withdrawal entries totaled IDR 24,200,000. A site survey documented progress. | Distinguish a loading feed from an empty one. Ask for separate evidence of service completion. |

**Calculated result.** In the water example, IDR 28,200,100 collected less 24,200,000 disbursed, 1,403,053 allocated and 139,626 bank administration left 2,457,421. The displayed balance was 2,466,754. The IDR 9,333 difference recurred at both widths. The relief example reconciled to IDR 9,951,845. The reason for the first difference remains unknown. Show the cutoff and any adjustment needed to reproduce a balance. [Financial contract](../../docs/architecture/financial-contract.md)

**Evidence from Kitabisa.** The foundation's 2024 report describes campaign approval, beneficiary involvement, communication and support triage on printed pages 28–29 and 32–33. Its 110,076 tickets count contacts across user groups. They cannot measure the share of donors who had payment problems. The reported contacts include beneficiaries and platform users. The review covers campaigners and beneficiaries. The extent of organizational due diligence for an individual partner requires separate verification. The report also describes a 5% operating allocation with exclusions for zakat and natural disasters. Confirm the current policy independently. Separate a status inquiry, a correction and a complaint in the proposed support flow. [Report index](https://www.kitabisa.org/our-impact-reports)

**Local context.** The .com ambulance appeal covers upkeep across several vehicles. The May 2026 activity report predates the October appeal. Trips, distance and recipients use different units. Test a shared fleet fund alongside a reserved ride using fictional data. The relationship to .id, operator and first cause remain open under OQ-001–002 and OQ-013. [Appeal](https://sedekahrombongan.com/campaign/sedekah-merawat-ambulans-menguatkan-ikhtiar-pasien) · [Activity report](https://sedekahrombongan.com/menjaga-asa-mengantar-ikhtiar-pergerakan-sedekah-rombongan-selama-mei-2026/)

### Limits of the comparison

A navigation entry establishes that visitors can find a feature. It cannot establish that a wallet is active, a notification was delivered or an account action succeeded. The AmalSholeh observations cover selected programs within one browser context per journey. The help articles describe publisher policy. Recheck the policy date, example terms and applicable jurisdiction before using any of those patterns in a release decision.

## Feature evidence and proposed fit

F01–F31 preserve the research IDs. Each FR link identifies the closest product requirement. A question or conditional entry still needs a decision. The PRD owns phases and scope. O means a public observation, including an entry point or HTML. P means a publisher description. A missing reference means evidence was unavailable in this sample.

AS = AmalSholeh, KB = Kitabisa, LG = LaunchGood, RZ = Rumah Zakat, DD = Dompet Dhuafa, GG = GlobalGiving, GF = GoFundMe, WE = WeCare.id / Empower, CW = charity: water.

| ID | Capability | Sources | Related FR | Proposed use or gap |
|---|---|---|---|---|
| F01 | Private request for aid or proxy application | [RZ P](https://pengajuan.rumahzakat.org/) | FR-13.10 | Separate proxy intake from consent to publish. |
| F02 | Applicant status lookup entry | [RZ O](https://pengajuan.rumahzakat.org/cek-pengajuan) | FR-13.12 | Private status lookup remains a design question. A submission receipt must identify the current stage. |
| F03 | Organizer or partner review | [AS P](https://mitra.amalsholeh.com/), [KB P](#what-donors-could-do), [GG P](https://www.globalgiving.org/aboutus/vetting/) | FR-08.10 | Check the organization and the individual appeal separately. |
| F04 | Campaign or case assessment | [KB P](#what-donors-could-do), [LG P](https://support.launchgood.com/support/solutions/articles/35000015013-understanding-the-launchgood-fundraiser-review-process), [RZ P](https://pengajuan.rumahzakat.org/) | FR-10.12 | Show who reviewed the current version and what changed. |
| F05 | Zakat eligibility review for a specific appeal | [LG P](https://support.launchgood.com/support/solutions/articles/35000088582-how-to-mark-your-fundraiser-as-zakat-eligible) | FR-05.11 | Require a qualified reviewer before any zakat label. |
| F06 | Organizer guidance on campaign creation | [AS P](https://mitra.amalsholeh.com/), [LG P](https://support.launchgood.com/support/solutions/articles/35000015013-understanding-the-launchgood-fundraiser-review-process), [GF P](https://www.gofundme.com/c/how-it-works) | FR-02.10 | Provide a checklist for each permitted campaign type. |
| F07 | Team or supporter fundraising entry | [AS O](https://www.amalsholeh.com/bantusedekahair), [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/), [GF P](https://www.gofundme.com/c/how-it-works) | FR-07.11 | Attribute the referral to the canonical appeal. |
| F08 | Discover appeals by category or topic | [AS O](https://www.amalsholeh.com/programs), [KB P](https://apps.apple.com/id/app/kitabisa-donasi-zakat-wakaf/id1458307938), [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/), [GF O](https://www.gofundme.com/) | FR-01.10 | Support browsing by need and purpose. |
| F09 | Campaign page with goal and progress | [AS O](https://www.amalsholeh.com/bantusedekahair), [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/) | FR-01.2 | Explain the progress basis and whether a target exists. |
| F10 | Preset amounts or custom amount field | [AS O](https://www.amalsholeh.com/bantusedekahair/donate), [RZ O](https://www.rumahzakat.org/konfirmasi-donasi/), [DD O](https://donasi.dompetdhuafa.org/), [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/), [CW O](https://www.charitywater.org/donate/the-spring) | FR-03.1 | Test a custom amount and campaign-specific limits. RZ records a prior transfer. |
| F11 | Donation amount paired with service or impact | [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/), [CW O](https://www.charitywater.org/donate/the-spring) | FR-19.13 | Require a dated cost basis for an impact estimate. |
| F12 | Guest reaches donor form after method selection | [AS O](#what-donors-could-do) | FR-03.11 | Keep guest giving accessible. The exact screen sequence needs testing. |
| F13 | Payment method choices listed | [AS O](#what-donors-could-do), [KB P](https://apps.apple.com/id/app/kitabisa-donasi-zakat-wakaf/id1458307938), [DD O](https://donasi.dompetdhuafa.org/) | FR-03.10 | Explain method eligibility and confirmation timing. |
| F14 | Operational or transaction deductions explained | [AS O](#what-donors-could-do), [KB P](#what-donors-could-do), [LG P](https://support.launchgood.com/support/solutions/articles/35000298735-how-to-request-a-payout-and-check-your-payout-status), [GG P](https://www.globalgiving.org/aboutus/fee/), [GF P](https://www.gofundme.com/c/how-it-works) | FR-12.13 | Separate operating allocation, payer charges and provider costs. |
| F15 | Donor controls public name display | [AS O](#what-donors-could-do) | FR-03.11 | Explain public anonymity separately from receipt identity. |
| F16 | Method reused on a second campaign | [AS O](#what-donors-could-do) | FR-03.10 | Reuse across campaigns remains optional. Ask before carrying a choice forward. |
| F17 | Recurring giving entry or plan | [AS O](https://www.amalsholeh.com/), [KB P](https://apps.apple.com/id/app/kitabisa-donasi-zakat-wakaf/id1458307938), [LG P](https://support.launchgood.com/support/solutions/articles/35000265551-managing-your-recurring-giving-on-launchgood), [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/), [WE O](https://empower.amartha.com/donasi-rutin/), [CW O](https://www.charitywater.org/donate/the-spring) | FR-06.10 | Require explicit opt-in and an approved mandate. |
| F18 | Edit or cancel a recurring plan | [LG P](https://support.launchgood.com/support/solutions/articles/35000265551-managing-your-recurring-giving-on-launchgood), [WE P](https://empower.amartha.com/donasi-rutin/) | FR-06.12 | Show the effective date and any charge already in progress. |
| F19 | Automated destination when list is exhausted | [LG P](https://support.launchgood.com/support/solutions/articles/35000222211-how-does-the-giving-list-work-) | FR-06.13 | Resolve an exhausted list under donor instructions. Automatic selection requires authority. |
| F20 | Zakat treatment of scheduled gifts | [LG P](https://support.launchgood.com/support/solutions/articles/35000277529-everything-you-need-to-know-about-the-ramadan-challenge-for-donors-) | FR-05.11 | Recheck purpose eligibility for each scheduled occurrence. |
| F21 | Stored donation balance or wallet entry | [AS O](https://www.amalsholeh.com/bantusedekahair/donate), [KB P](https://apps.apple.com/id/app/kitabisa-donasi-zakat-wakaf/id1458307938) | FR-04.14 | A wallet entry supplies no basis for issuing stored value. |
| F22 | Confirm a transfer or look up a reference | [RZ O](https://www.rumahzakat.org/konfirmasi-donasi/), [DD O](https://donasi.dompetdhuafa.org/konfirmasi-donasi) | FR-03.12 | Distinguish a reference lookup from proof of settlement. |
| F23 | Donation history entry or confirmation notice | [AS O](https://www.amalsholeh.com/), [KB P](https://apps.apple.com/id/app/kitabisa-donasi-zakat-wakaf/id1458307938) | FR-04.11 | Help a guest recover a receipt through a verified channel. |
| F24 | Published refund or donor claim process | [AS P](https://www.amalsholeh.com/page/term-condition), [GF P](https://www.gofundme.com/c/safety/gofundme-guarantee-policy/) | FR-15.10 | Explain who can claim, when and how to appeal. |
| F25 | Recipient complaint or escalation channel | [KB P](#what-donors-could-do), [GF P](https://www.gofundme.com/c/safety/gofundme-guarantee-policy/) | FR-15.14 | Route a missing service to support even if the payment succeeded. |
| F26 | Payout rules or release timing | [AS P](https://www.amalsholeh.com/page/term-condition), [LG P](https://support.launchgood.com/support/solutions/articles/35000298735-how-to-request-a-payout-and-check-your-payout-status), [GF P](https://www.gofundme.com/c/how-it-works) | FR-12.12 | Explain release conditions and payee verification. |
| F27 | Breakdown of releases or balance components | [AS O](#what-donors-could-do), [LG P](https://support.launchgood.com/support/solutions/articles/35000298735-how-to-request-a-payout-and-check-your-payout-status) | FR-19.11 | Show adjustments and the period covered by each total. |
| F28 | Project updates or reports | [AS O](#what-donors-could-do), [KB P](#what-donors-could-do), [GG O](https://www.globalgiving.org/projects/providing-health-care-to-1000s-in-bujumbura-slum/reports/), [GF P](https://www.gofundme.com/c/how-it-works) | FR-14.13 | Publish dates for the activity, review and correction. |
| F29 | Recipient receipt reporting obligation | [RZ P](https://pengajuan.rumahzakat.org/prosedur) | FR-14.11 | Identify whether staff, the applicant or the recipient supplied the proof. |
| F30 | Published organization reporting or audit hub | [KB O](https://www.kitabisa.org/our-impact-reports), [RZ O](https://www.rumahzakat.org/audit-keuangan/), [CW O](https://www.charitywater.org/about/financials) | FR-19.10 | Publish available governance reports with their scope and period. |
| F31 | Periodic renewal of organization review | [GG P](https://www.globalgiving.org/aboutus/vetting/) | FR-08.13 | Record the next review date and the consequence of overdue evidence. |

## How the other references change the test

| Reference | Evidence boundary | Test for SR |
|---|---|---|
| LaunchGood | Public guides cover review, zakat, giving lists and payouts. | Change a beneficiary after approval. Check which permissions need review and what happens to a restricted schedule. |
| Rumah Zakat | The procedure mentions codes after submission and approval. Whether these are identical remains unclear. | Have a representative recover an application and explain whether it has been approved. |
| Dompet Dhuafa | The confirmation form asks for a reference. The result after submission is unknown. | Recover a prior payment with a missing reference through private support. |
| GlobalGiving | Public HTML separated the activity month from publication. Browser access was restricted. | Present an overdue project report under a current organization review. Ask which evidence is missing. |
| GoFundMe | Its published guarantee distinguishes donor and beneficiary claims. | Link a donor refund request and a missing service complaint without exposing either party's private record. |
| WeCare.id / Empower | A redirect led to a recurring giving page. Actual cancellation timing is unknown. | Ask when a change takes effect with a charge already in progress. |
| charity: water | The Spring relates a monthly gift to an annual estimate. | Ask which result is estimated, what unit was used and which costs could change it. |

## Routine giving and dashboard references

**22 December 2026 · Signed-out Chrome, 390 × 844 and 1440 × 900.** Only GET requests were permitted. The study opened the public schedule form and stopped before submission. The screenshots show the interface. The sanitized HAR records document responses.

| Reference | Evidence | How SR should use it |
|---|---|---|
| [AmalSholeh SERU](https://www.amalsholeh.com/bantu-biaya-pendidikan/seru) | The page describes reminders and program reports. At 390 px the form displayed Friday at 05:00, amount, a wallet and one unchecked participation and reminder box. The available frequencies included hourly, daily, weekly and monthly. | Preview the next occurrence. A fixed time supplies no evidence of local prayer-time calculation. Give reminders and debit authorization separate controls. |
| [Kitabisa automatic giving](https://donasiotomatis.kitabisa.com/menu/home) | Both widths redirected to maintenance. The [app listing](https://apps.apple.com/id/app/kitabisa-donasi-zakat-wakaf/id1458307938) reviewed on 20 December describes giving from a balance and topping it up. Its promotional image shows a monthly calendar. | Evaluate a private calendar with explicit event types. Browser checkout and actual schedule controls remain unknown. |
| [Empower](https://empower.amartha.com/donasi-rutin/) | The public landing page presents one-time setup for repeat giving. The earlier study found change and cancellation guidance. | Surface the next commitment and management options before consent. Billing cutoffs require provider evidence. |

**Volum Admin · 22 December 2026.** Read-only source inspection at revision `eb5c7364fae89094d5884dafa9b143b06106d9c4`. The header uses a 56 px height at a 16 px root. The transaction view has filters, pagination and a dialog. The template guide identifies sample data and integration boundaries. SR still needs its own rendered checks, role controls and domain data. [Template guide](https://github.com/ongkipro/volum-admin/blob/eb5c7364fae89094d5884dafa9b143b06106d9c4/docs/TEMPLATE-USAGE.md) · [Header](https://github.com/ongkipro/volum-admin/blob/eb5c7364fae89094d5884dafa9b143b06106d9c4/src/components/layout/header.tsx) · [Transactions](https://github.com/ongkipro/volum-admin/blob/eb5c7364fae89094d5884dafa9b143b06106d9c4/src/features/payment/transactions.tsx)

## Black Magic evidence scope

Signed-out visits and publisher documentation cover different parts of the experience. The local research archive under `~/Documents/work/research/` holds sanitized HAR files, REA output and selected screenshots. The table identifies the source folders by name so a reviewer can locate them without embedding private machine paths. Each count includes repeated visits and redirects.

| Date WIB | Archive folder and capture | Responses | What the capture establishes |
|---|---|---:|---|
| 20 Dec 2026 | amalsholeh-2026-12-20/pages.har | 8 | Home, catalog and campaign documents |
| 20 Dec 2026 | kitabisa-2026-12-20/pages.har | 36 | Foundation pages and maintenance redirects |
| 20 Dec 2026 | giving-benchmark-2026-12-20/pages.har | 34 | AmalSholeh follow-up and Kitabisa access checks |
| 20 Dec 2026 | giving-platforms-2026-12-20/pages.har | 40 | Seven other benchmarks plus local and Kitabisa checks |
| 21 Dec 2026 | sedekahrombongan-benchmark-2026-12-21/Public-pages.har | 9 | Terms, procedure, local context and maintenance checks |
| 22 Dec 2026 | Same folder, Recheck-2026-12-22.har | 6 | GlobalGiving and Rumah Zakat at both widths |
| 22 Dec 2026 | Same folder, Register-2026-12-22.har | 33 | Initial GET responses for the REF register |
| 22 Dec 2026 | Same folder, Routine-2026-12-22.har | 8 | AmalSholeh schedule, Kitabisa redirect and Empower at two widths |

**22 December findings.** Of the 35 exact URLs in REF-01–22, only the Kitabisa foundation homepage appeared in the first six captures. The separate register check returned 11 HTTP 200, seven redirects and 15 HTTP 403 responses. Two Salam Kitabisa URLs failed DNS resolution locally. The check stopped at the initial response. A 200 alone cannot verify a page's claims. REA inspected 174 response records across eight captures. Screens and publisher documents supply the interaction and policy evidence.

The main Kitabisa site and help center redirected to maintenance on 20–21 December. Both failed DNS resolution locally on 22 December. GlobalGiving returned HTTP 403 at both widths on 20 and 22 December. The 22 December browser check displayed a human verification challenge. The Rumah Zakat tracking form opened directly at both widths on 22 December. The narrow menu path and successful tracking remain unverified.

**Open evidence.** Revisit inaccessible sources before relying on current behavior. Interview donors, applicants and operators. Exercise a synthetic prototype before comparing task outcomes. Authenticated dashboards, provider settlement, live payouts, signed contracts and SR's own rendered experience remain unverified.
