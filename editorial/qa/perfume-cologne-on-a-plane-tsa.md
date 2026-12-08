# QA — perfume-cologne-on-a-plane-tsa

Stage: **drafted; Gate 1 by Claude (2026-12-08); waiting for the user's push and ChatGPT Gate 2.** Sources: `research/sources/perfume-cologne-on-a-plane-tsa.md` (S1 to S6; S6 = FAA PackSafe, added in the fix round).

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Carry-on: Yes (Less than or equal to 3.4oz/100 ml allowed); checked: Yes; both pages identical text; both updated March 29, 2023 | S1, S2 | pass |
| C2 | Item pages do not say what 3.4 oz applies to and do not mention the quart-sized bag | S1, S2 | pass |
| C3 | Rule page: quart-sized bag, per-item containers 3.4 oz (100 ml) or less, larger in checked baggage; FAQ: one quart-size bag per passenger | S3, S4 | pass |
| C4 | "Read together": a perfume or cologne bottle in a carry-on must be 3.4 oz or less and fit in the one bag (inference, flagged as reading together) | S1 to S4 | pass, labeled |
| C5 | Pages do not say what applies to a larger bottle that is partly full | S1 to S4 | pass (absence) |
| C6 | FAA limits (TSA pages put them under checked baggage; FAA PackSafe and 49 CFR 175.10(a)(1) cover carry-on and checked together): total per person 2 kg (70 oz) or 2 L (68 fl oz); each container 0.5 kg (18 oz) or 500 ml (17 fl oz); "See the FAA regulations" | S1, S2, S6 | pass (revised in the Gate 2 fix round) |
| C7 | Mass versus volume labels; eCFR says "by mass" and "by volume", covers carry-on and checked baggage, "carried by each person" (read as per person across both bags; article cites the paragraph, no date); perfume shares the total with other toiletries (the limit is for "restricted medicinal and toiletry articles" together) | S5, S6, S1 | pass (revised) |
| C8 | TSA pages do not cite the paragraph by number, so the article does not say TSA applies exactly this text | S1, S2 | pass |
| C9 | Release devices (button/nozzle) must be protected by caps or other suitable means; eCFR adds the crew-annoyance sentence; pages do not say which perfume sprayers count as aerosols | S1, S2, S5 | pass |
| C10 | Not stated on the pages: number of bottles, alcohol content, gift sets, testers, sample vials, airline or foreign rules; final decision rests with the TSA officer | S1, S2 | pass |
| C11 | Internal links `/tsa-3-1-1-liquids-rule/` and `/deodorant-on-a-plane-tsa/` | open logged out | pass (200 checked 2026-12-08) |

## Image check
Cards: Carry-on matches C1, C3; Checked matches C6 (units kept: kg or L, oz by mass, fl oz by volume); Sprays matches C9. No logos; text 28 to 42 px on an 800 px canvas; superseded by the 2026-12-08 fix image (1200x2166); older render was 1200x1788 and read on screen; alt equals the SVG title and the body image text. PNG `caBX` chunk stripped on the device; older sha256 prefix ffaf8e8180e3e83e; current 168f9c0aaccead34.

## Front matter
Title 59 characters, contains the focus keyword `perfume on a plane` word for word; meta description 151 characters; category Airport security rules; no prices; no HOLD marker.

## Open points for Gate 2
- **P1:** C4 and the partly-full-bottle sentence are the article's only readings across pages; confirm the wording stays within TSA's text.
- **P2:** The article names a 2023 page date; TSA may update. Re-read before scheduling.
- **P3:** Demand is a Trends relative index only; volume unconfirmed; no Search Console data for this topic yet.

## 2026-12-08: Gate 2 round 1 (ChatGPT, on 4cbf3ff): FIX, then re-review
ChatGPT read the draft, the 3-1-1 post, the FAA PackSafe page and 49 CFR 175.10 directly; it did not open the TSA item pages and compared Claude's source record, so this is **not** an independent TSA text check. Fixes applied (this commit):
1. FAA total is per person for carry-on and checked baggage together: lead sentence, the section "FAA limits on the total and on each container" (renamed from "In a checked bag"), the image card "FAA limits, per person" and the alt now say so; the text notes that TSA's pages mention the total under checked baggage.
2. The total is limited to the articles the paragraph covers ("these hazardous materials"; perfume counts toward the same total as the other medicinal and toilet articles on the FAA list, not toward a total for all cosmetics). The phrase "all of these articles" is gone.
3. eCFR date removed (ChatGPT saw 12/03/2026, Claude saw 12/04/2026; the line moves). The source line cites the paragraph only.
4. FAA PackSafe added as a source (S6) and used in the text; it names perfumes and colognes and links to 49 CFR 175.10(a)(1).
5. Kept: the "read together" wording for the carry-on quart bag; mass versus volume labels (the eCFR labels them; PackSafe does not).
New image: 1200x2166, four cards (carry-on, checked, FAA limits per person, sprays); alt equals the SVG title and the body image text (605 characters); PNG sha256 prefix 168f9c0aaccead34 (`caBX` chunk stripped). Meta description unchanged (151 characters). Waiting for the push and re-review.

## 2026-12-08: Gate 2 round 2 (ChatGPT, on 1d524ce): FAA fix passed; one wording fix
ChatGPT confirmed the FAA per-person fix against FAA PackSafe and 49 CFR 175.10(a)(1) (read directly). It still did not open the TSA Perfume and Cologne pages (it compared Claude's source record), so the TSA item text is Claude's direct read only. It did not check the PNG. Fix applied: the lead said "a spray nozzle", which could read as every perfume sprayer; it now says the release device (button or nozzle) of a permitted aerosol, the section is "Aerosol release devices", and the image card (now "Aerosol sprays") and alt match. New image 1200x2235, alt equals SVG title and body image text (666 characters), no `caBX`, sha256 prefix 0d5c786ee548f195 (supersedes 168f9c0aaccead34). Re-check the final PNG and alt again before scheduling.

## 2026-12-08: Gate 2 result on 0c52ee9 (PASS) and scheduling (WP 317)
ChatGPT: PASS. Its limits: it read FAA PackSafe and eCFR directly; it did not open the TSA Perfume and Cologne pages (compared Claude's record) and did not check the PNG. Claude therefore re-read before scheduling, directly in the built-in browser on 2026-12-08: TSA Perfume and Cologne pages (identical; Carry On Bags "Yes (Less than or equal to 3.4oz/100 ml allowed)"; Checked Bags "Yes"; FAA total 2 kg (70 ounces) or 2 L (68 fluid ounces) per person; container 0.5 kg (18 ounces) or 500 ml (17 fluid ounces); aerosol release devices (button/nozzle) protected by caps; Last Updated March 29, 2023), TSA liquids rule page and FAQ (quart-size bag, 3.4 oz / 100 ml; one quart-size bag per passenger), FAA PackSafe (names perfumes and colognes; "Aerosol release devices (button/nozzle) must be protected"; carry-on footnote 100-ml; Last updated June 7, 2024). No difference from the draft, body, image or alt.
Build and checks: post 317, media 316, category 5, comments and pings closed; text built from the pushed 0c52ee9 file (md sha256 prefix 8d2155f65be0cec9 = repo); PNG hash repo = WP = 0d5c786ee548f195, alt 666 chars equals front matter; Rank Math keyword `perfume on a plane` and description (151 chars) read back in the editor; editor 20 blocks, 0 invalid; internal links /tsa-3-1-1-liquids-rule/ and /deodorant-on-a-plane-tsa/ 200; 320 and 375 px preview no horizontal overflow.
Scheduled 2026-12-11 15:00 KST (date_gmt 2026-12-11T06:00:00, site time 2026-12-11 01:00), status `future` re-read. Live QA reminder 2026-12-11 06:20 UTC (trig_01KiaZjZANpTHzfUZM51P6Ly).
