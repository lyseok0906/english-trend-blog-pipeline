# QA record — tsa-confirmid-45-fee-how-it-works

Article: `content/drafts/tsa-confirmid-45-fee-how-it-works.md` (draft, 2026-12-08; about 620 words; one H1; four H2 sections incl. Sources; one table; one internal link). Sources S1 to S3 read directly 2026-12-08.
Stage: **drafted; Gate 1 by Claude; waiting for user push and ChatGPT Gate 2.** Price-type post: re-read S1 right before scheduling.

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | A traveler with no REAL ID or other accepted ID can pay $45 for ConfirmID; TSA will try to verify identity; no guarantee | S1, S2 | pass |
| C2 | Non-refundable under any circumstance; optional; without an acceptable ID and without ConfirmID, may not be allowed through security | S1 | pass |
| C3 | Paid only on Pay.gov | S1 | pass |
| C4 | Fee began Feb 1, 2026 | S3 | pass |
| C5 | Children under 18 need no ID for domestic flights; unaccompanied child with PreCheck needs acceptable ID for PreCheck | S2 | pass |
| C6 | TSA accepts several IDs, including REAL ID-compliant mobile driver's licenses and digital passports from Apple, Google and CLEAR | S2 | pass |
| C7 | Table: payment methods (ACH, debit, credit, Venmo, PayPal); pay before the checkpoint or airport; TSA recommends early; others may pay; card name need not match; valid 10 days from the travel start date entered; each adult separately | S1, S2 | pass |
| C8 | Checkpoint: show printed or electronic receipt from the email; keep the confirmation as proof; be ready to give legal name, address, date of birth | S1, S2 | pass |
| C9 | Internal link `/real-id-to-fly-what-tsa-accepts/` published | open logged out before scheduling | pass (200 checked 2026-12-08) |

## Image check
Card Cost matches C1 to C3; card When it applies matches C1, C2, C5; card At the checkpoint matches C7, C8. No logos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text.

## Front matter
Title 55 characters; meta description 137 characters; focus keyword `tsa confirmid` in the title word for word; category Airport security rules; the only dollar amount is $45 (S1, S2, S3); no HOLD marker.

## Open points for Gate 2
- **P1 (overlap):** the REAL ID post already names ConfirmID; this one adds the fee and payment steps. If the reviewer sees cannibalization, drop it and leave 12/11 09:00 empty.
- **P2:** the article does not link to Pay.gov or tell readers to pay; it describes TSA's page.
- **P3:** demand is a Trends relative index only; volume unconfirmed.

## Gate 2 fix round: source re-read (2026-12-08)

Re-read https://www.tsa.gov/tsaconfirm-id and /tsaconfirm-id/confirmid-faqs directly. Matches: $45 fee; Pay.gov only; non-refundable under any circumstance; optional; no guarantee TSA can verify identity; valid 10 days from the travel start date entered; each adult 18 or older without acceptable ID completes it separately; show the receipt at the checkpoint; children under 18 need no ID for domestic flights. Result: pass. ChatGPT allowed this as a separate post (overlap with the REAL ID post kept limited to the fee process). Re-read right before scheduling.

## 2026-12-08: Gate 2 partial result and scheduling (WP 314)

**Gate 2 status: PARTIAL, not a full independent pass.** ChatGPT compared the user-provided TSA ConfirmID page text, Pay.gov and the Federal Register (opened by ChatGPT itself), and the December 17, 2025 TSA press release provided earlier. Confirmed by ChatGPT: $45, non-refundable, optional, no identity guarantee, Pay.gov payment, 10-day validity, receipt shown at the checkpoint, each adult processed separately. **Limit: ChatGPT did not read the TSA ConfirmID FAQ answers independently** (the user did not copy them). At the user's instruction (relayed from ChatGPT), Claude compared the FAQ against the draft directly.

Claude's direct read of https://www.tsa.gov/tsaconfirm-id (last-modified 2026-12-08 03:19 GMT) and /tsaconfirm-id/confirmid-faqs (last-modified 2026-12-08 03:16 GMT) on 2026-12-08, FAQ answers present in the page HTML (no accordion needed). Result: no difference from the draft, body, image or alt.
- Minors: "Children under 18 do not need ID for domestic flights. If a child is flying alone and has TSA PreCheck, they will need an acceptable ID to receive PreCheck screening." Draft matches.
- Mobile IDs: "TSA will accept digital (or mobile) IDs that meet REAL ID standards ... Apple, Google, and CLEAR also offer digital passport options that are currently accepted. You must also bring your physical ID to the TSA checkpoint." The draft says TSA accepts REAL ID-compliant mobile driver's licenses and digital passports from Apple, Google and CLEAR; it does not say a mobile ID replaces the physical ID, so it does not conflict. The physical-ID condition is not in the draft (optional addition, not a correction).
- Information at the checkpoint: legal name, address, date of birth. Draft matches.
- Payment: Pay.gov only; ACH, debit, credit, Venmo, PayPal; someone else may pay and card name need not match; pay before arriving at the security checkpoint or at the airport, with paying ahead recommended. Draft matches.
- Receipt: confirmation email from Pay.gov; show a printed or electronic copy at the checkpoint; valid 10 days from the date of travel listed on the receipt / start date entered. Draft matches.
- Facts in the FAQ not used by the draft: a traveler with a valid passport does not need to pay; a lost confirmation email may mean paying again; without an ID and without payment you leave the line and go to the end. Not claimed in the post.

Build and checks (from 7a9215f): post 314, media 313, category 5, comments and pings closed, Rank Math keyword `tsa confirmid` and description (137 chars; preview head equals front matter). PNG hash repo = WP = 93ba319f1e9a4414; alt 515 chars equals front matter. Editor 17 blocks, 0 invalid; 320 px (table 260/260) and 375 px (315/315), no page overflow; one H1; no comment form; /real-id-to-fly-what-tsa-accepts/ returns 200.
Scheduled 2026-12-11 09:00 KST (date_gmt 2026-12-11T00:00:00, site time 2026-12-10 19:00), status `future` re-read. Future list: 299, 302, 305, 308, 311, 314. Live QA reminder 2026-12-11 00:20 UTC (trig_01BG8cFHgPjKmP3Bs7nojdzN).
