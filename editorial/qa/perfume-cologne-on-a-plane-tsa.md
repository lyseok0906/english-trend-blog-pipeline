# QA — perfume-cologne-on-a-plane-tsa

Stage: **drafted; Gate 1 by Claude (2026-12-08); waiting for the user's push and ChatGPT Gate 2.** Sources: `research/sources/perfume-cologne-on-a-plane-tsa.md` (S1 to S5).

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Carry-on: Yes (Less than or equal to 3.4oz/100 ml allowed); checked: Yes; both pages identical text; both updated March 29, 2023 | S1, S2 | pass |
| C2 | Item pages do not say what 3.4 oz applies to and do not mention the quart-sized bag | S1, S2 | pass |
| C3 | Rule page: quart-sized bag, per-item containers 3.4 oz (100 ml) or less, larger in checked baggage; FAQ: one quart-size bag per passenger | S3, S4 | pass |
| C4 | "Read together": a perfume or cologne bottle in a carry-on must be 3.4 oz or less and fit in the one bag (inference, flagged as reading together) | S1 to S4 | pass, labeled |
| C5 | Pages do not say what applies to a larger bottle that is partly full | S1 to S4 | pass (absence) |
| C6 | FAA limits for checked baggage: total per person 2 kg (70 oz) or 2 L (68 fl oz); each container 0.5 kg (18 oz) or 500 ml (17 fl oz); "See the FAA regulations" | S1, S2 | pass |
| C7 | Mass versus volume labels; eCFR says "by mass" and "by volume", covers carry-on and checked baggage, per person, up to date as of 12/04/2026; perfume shares the total with other toiletries (the limit is for "restricted medicinal and toiletry articles" together) | S5, S1 | pass |
| C8 | TSA pages do not cite the paragraph by number, so the article does not say TSA applies exactly this text | S1, S2 | pass |
| C9 | Release devices (button/nozzle) must be protected by caps or other suitable means; eCFR adds the crew-annoyance sentence; pages do not say which perfume sprayers count as aerosols | S1, S2, S5 | pass |
| C10 | Not stated on the pages: number of bottles, alcohol content, gift sets, testers, sample vials, airline or foreign rules; final decision rests with the TSA officer | S1, S2 | pass |
| C11 | Internal links `/tsa-3-1-1-liquids-rule/` and `/deodorant-on-a-plane-tsa/` | open logged out | pass (200 checked 2026-12-08) |

## Image check
Cards: Carry-on matches C1, C3; Checked matches C6 (units kept: kg or L, oz by mass, fl oz by volume); Sprays matches C9. No logos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide (1200x1788) and read on screen; alt equals the SVG title and the body image text. PNG `caBX` chunk stripped on the device; sha256 prefix ffaf8e8180e3e83e.

## Front matter
Title 59 characters, contains the focus keyword `perfume on a plane` word for word; meta description 151 characters; category Airport security rules; no prices; no HOLD marker.

## Open points for Gate 2
- **P1:** C4 and the partly-full-bottle sentence are the article's only readings across pages; confirm the wording stays within TSA's text.
- **P2:** The article names a 2023 page date; TSA may update. Re-read before scheduling.
- **P3:** Demand is a Trends relative index only; volume unconfirmed; no Search Console data for this topic yet.
