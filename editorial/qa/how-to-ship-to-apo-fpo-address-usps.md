# QA — how-to-ship-to-apo-fpo-address-usps

Stage: **drafted; Gate 1 by Claude (2026-12-08); waiting for the user's push and ChatGPT Gate 2.** Sources: `research/sources/how-to-ship-to-apo-fpo-address-usps.md` (S1 to S7; S5 to S7 added in the Gate 2 fix round). WordPress not touched.

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Page asks for name, rank, unit, 9-digit ZIP, return address; specific person; no "Any Service Member"; no city or country. Lead and image no longer state rank and 9-digit ZIP as always required; the FAQ's looser wording is in the lead | S1, S3 | pass (revised) |
| C2 | Three USPS examples (APO 09021, FPO 96691, DPO 09498-0048) reproduced as shown; APO and FPO show 5 digits, DPO shows 9 | S1 | pass |
| C3 | FAQ (dated Oct 20, 2022): UNIT/CMR/PSC + box; AA/AE/AP meanings; wrong example adds city and country; parcels one side, lower right; dependent format; ZIP+4 or five-digit "when applicable"/"if one is assigned" | S3 | pass; FAQ date stated in text |
| C4 | Customs: everything to another country incl. embassies and military bases needs a form (except FCMI under 15.994 oz, documents); APO/FPO/DPO "in most cases"; PS Form 2976-R at the counter; Click-N-Ship guides; detailed descriptions required. The sentence about an APO/FPO/MPO ZIP in the return address was removed (it is about mail from APO senders) | S1, S2, S6 | pass (revised) |
| C4a | 2976-R vs 2976/2976-A: IMM 123.11 and the 2019 Postal Bulletin notice describe 2976-R as the counter worksheet and 2976/2976-A/2976-B as the forms the clerk generates; stated as "read together"; the current DMM text was not read | S5, S6, S7 | pass (new) |
| C5 | Domestic prices; free APO/FPO Large Flat Rate Box; free pickup with "restrictions and exclusions may apply"; DPO max 27 x 14 x 14 in | S1 | pass |
| C6 | Click-N-Ship alerts to some restrictions by 5-digit ZIP; sender responsible; restrictions tool takes ZIP and mailing date; full list in Postal Bulletin pull-out | S1, S4 | pass |
| C7 | ZIP 09021 example: same codes in the tool (S4, screen read by Claude only) and in Postal Bulletin 22716 (S5); list shortened; exceptions stated for medicines (Official Mail between designated agencies) and firearms (official U.S. government agencies; mail from an MPO ZIP under ATF and USPS rules); other codes (electronics, lithium, liquids, size and weight) mentioned only as examples of variation | S4, S5 | pass (revised) |
| C8 | Absences: no APO/FPO size limit, no weight limit, no prohibited list on the page, no delivery times; linked prep page and country guidance not read | S1 | pass |
| C9 | Internal links: holiday deadlines, free supplies, package pickup, all 200 on 2026-12-08; new slug 404 (no duplicate) | browser fetch | pass |
| C10 | Dates not restated; no prices; no perfume claim (employee-news item dropped) | n/a | pass |

## Image check
Cards: Address matches C1 (name and unit, ZIP the recipient gives, 9-digit if assigned); Customs form C4/C4a; Price and boxes C5; Restrictions C6/C7. No logos; 800 px canvas, rendered 1200x2442 and read on screen; alt equals the SVG title and the body image text (742 characters); no `caBX` chunk; sha256 prefix 50dbd9218043c5bb. (First version 1200x2304, 89d29543e25d607c, superseded.)

## Front matter
Title "How to Ship to an APO/FPO Address: What USPS Says" (51 characters); focus keyword `apo fpo address` (appears as "APO/FPO Address"; check Rank Math at build); meta description 155 characters (rewritten in Gate 2 round 2); category Postal service and stamps; about 1,800 words including front matter and sources.

## Open points for Gate 2
- **P1:** Page and FAQ differ on ZIP wording (9-digit vs ZIP+4 or five-digit); the article says so and says to use the ZIP the recipient gives.
- **P2:** C7 uses a single-ZIP result; confirm wording stays within "one example".
- **P3:** Timing: the holiday page's military dates (Dec 9, Dec 16) fall around the 12/11 publish time; the article only links to them.
- **P4:** Demand is a Trends relative index; volume unconfirmed.

## 2026-12-08: Gate 2 round 1 (ChatGPT, on 1d524ce): FIX, then re-review
ChatGPT read the USPS Military & Diplomatic Mail and Customs Forms pages directly; it could not open the FAQ page; it saw the restrictions tool's input screen and the Postal Bulletin ZIP codes but did not reproduce the 09021 / Dec 9 result screen, so that result is Claude's reading plus the matching Bulletin codes, **not** an independent check of the tool screen. Fixes applied:
1. Lead, address section and image/alt no longer state rank and a 9-digit ZIP as always required; they give the page's request, the FAQ's looser wording ("with or without grade/rank", ZIP+4 or five-digit "when applicable", nine-digit "if one is assigned") and the USPS examples that differ (DPO without rank; 5-digit APO/FPO ZIPs); advice is to use the exact address the recipient gives.
2. 2976-R vs 2976/2976-A: no longer called a conflict. Read IMM 123.11 and the 2019 Postal Bulletin notice (S6, S7): 2976-R is the hand-completed worksheet at the counter; the clerk generates 2976, 2976-A or 2976-B. Stated as read together; current DMM not read.
3. 09021 list shortened and exceptions added (medicines, firearms); Postal Bulletin 22716 (S5) added as a printed source with the same codes; the article says the list varies by ZIP.
4. The tool result is described as what Claude read, plus the Bulletin match; no claim of independent verification.
Also removed the sentence about an APO/FPO/MPO ZIP in the return address (it concerns mail sent from APO addresses). Waiting for the push and re-review.

## 2026-12-08: Gate 2 round 2 (ChatGPT, on 0c52ee9): FIX (2 items), then schedule 12/11 21:00 KST
ChatGPT confirmed the 2976-R / 2976 explanation, the added IMM and 2019 Postal Bulletin sources, and the "current DMM not read" limit. It again could not reproduce the tool's 09021 result screen. Fixes applied:
1. Meta description no longer says "9-digit ZIP": "USPS says an APO/FPO package needs a named recipient and unit, the ZIP Code they give you, no city or country, a customs form and a ZIP restrictions check." (155 characters). Body, image and alt were already consistent.
2. "meats" removed from the 09021 prohibited list. Postal Bulletin 22716 code H wording is specific ("Meats, including preserved meats, bones, skin, hair, feathers, horns or hoofs of hoofed animals, and wool samples whether hermetically sealed or not"); the article now says a separate code covers meats and some animal products and tells readers to read the code text rather than assume all meat or all animal products are covered.
Used source paths: S1 to S7 (Claude read directly 2026-12-08); the tool screen for 09021 is Claude's reading only, with matching Bulletin codes (S5).

## 2026-12-08: Scheduling (WP 319) after the round 2 fixes
ChatGPT's round 2 FIX (meta description, meats) was applied and the user relayed the instruction to schedule the 12/11 21:00 KST slot after the fixes. ChatGPT's own limits stay: it did not reproduce the tool's 09021 / Dec 9 result screen (Claude's reading, matched to Postal Bulletin 22716 codes); current DMM not read by either.
Build and checks: post 319, media 318, category 6 (Postal service and stamps), comments and pings closed; text built from the pushed 0c52ee9 file with the two Gate 2 round 2 edits applied in the browser; final md sha256 prefix 0cea081897a2c04e = the local repo file; PNG hash repo = WP = 50dbd9218043c5bb, alt 742 chars equals front matter; Rank Math keyword `apo fpo address` and description (155 chars, no "9-digit") read back in the editor; editor 22 blocks, 0 invalid; internal links (holiday deadlines, free supplies, package pickup) 200; 320 and 375 px preview no horizontal overflow.
Scheduled 2026-12-11 21:00 KST (date_gmt 2026-12-11T12:00:00, site time 2026-12-11 07:00), status `future` re-read. Live QA reminder 2026-12-11 12:20 UTC (trig_017wRSiz1enjvd1QNTB52y4h). The local repo file includes the round 2 edits; it is committed here and needs a push.
