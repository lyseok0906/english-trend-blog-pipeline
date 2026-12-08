# QA — how-to-ship-to-apo-fpo-address-usps

Stage: **drafted; Gate 1 by Claude (2026-12-08); waiting for the user's push and ChatGPT Gate 2.** Sources: `research/sources/how-to-ship-to-apo-fpo-address-usps.md` (S1 to S4). WordPress not touched.

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Address needs recipient name, rank, unit, APO/FPO/DPO address with 9-digit ZIP, return address; specific person; no "Any Service Member"; no city or country | S1 | pass |
| C2 | Three USPS examples (APO 09021, FPO 96691, DPO 09498-0048) reproduced as shown; APO and FPO show 5 digits, DPO shows 9 | S1 | pass |
| C3 | FAQ (dated Oct 20, 2022): UNIT/CMR/PSC + box; AA/AE/AP meanings; wrong example adds city and country; parcels one side, lower right; dependent format; ZIP+4 or five-digit "when applicable"/"if one is assigned" | S3 | pass; FAQ date stated in text |
| C4 | Customs: everything to another country incl. embassies and military bases needs a form (except FCMI under 15.994 oz, documents); APO/FPO/DPO "in most cases"; PS Form 2976-R; online or at counter; Click-N-Ship guides; detailed descriptions required | S1, S2 | pass |
| C5 | Domestic prices; free APO/FPO Large Flat Rate Box; free pickup with "restrictions and exclusions may apply"; DPO max 27 x 14 x 14 in | S1 | pass |
| C6 | Click-N-Ship alerts to some restrictions by 5-digit ZIP; sender responsible; restrictions tool takes ZIP and mailing date; full list in Postal Bulletin pull-out | S1, S4 | pass |
| C7 | ZIP 09021 / Dec 9, 2026 result list (tobacco, e-cigarettes, coffee, medicines, firearms, replicas, meats, produce/animals/plants, alcohol, synthetic cannabinoids; customs declaration 16 oz or more or dutiable) stated as one example; form numbers 2976 / 2976-A vs 2976-R flagged as unreconciled; other ZIPs may differ | S4, S2 | pass |
| C8 | Absences: no APO/FPO size limit, no weight limit, no prohibited list on the page, no delivery times; linked prep page and country guidance not read | S1 | pass |
| C9 | Internal links: holiday deadlines, free supplies, package pickup, all 200 on 2026-12-08; new slug 404 (no duplicate) | browser fetch | pass |
| C10 | Dates not restated; no prices; no perfume claim (employee-news item dropped) | n/a | pass |

## Image check
Cards: Address matches C1; Customs form C4; Price and boxes C5; Restrictions C6/C7. No logos; 800 px canvas, rendered 1200x2304 and read on screen; alt equals the SVG title and the body image text (682 characters); PNG `caBX` stripped, sha256 prefix 89d29543e25d607c.

## Front matter
Title "How to Ship to an APO/FPO Address: What USPS Says" (51 characters); focus keyword `apo fpo address` (appears as "APO/FPO Address"; check Rank Math at build); meta description 148 characters; category Postal service and stamps; ~1,380 words including sources.

## Open points for Gate 2
- **P1:** Page and FAQ differ on ZIP wording (9-digit vs ZIP+4 or five-digit); the article says so and says to use the ZIP the recipient gives.
- **P2:** C7 uses a single-ZIP result; confirm wording stays within "one example".
- **P3:** Timing: the holiday page's military dates (Dec 9, Dec 16) fall around the 12/11 publish time; the article only links to them.
- **P4:** Demand is a Trends relative index; volume unconfirmed.
