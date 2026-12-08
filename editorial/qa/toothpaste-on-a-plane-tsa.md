# QA — toothpaste-on-a-plane-tsa

Stage: **drafted; Gate 1 by Claude (2026-12-08); waiting for the user's push and ChatGPT Gate 2.** Sources: `research/sources/toothpaste-on-a-plane-tsa.md` (S1 to S6).

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Toothpaste page: carry-on Yes (Less than or equal to 3.4oz/100 ml allowed), checked Yes, last updated March 28, 2017, no other instruction | S1 | pass |
| C2 | Rule page: quart-sized bag, per-item containers 3.4 oz (100 ml) or less; larger containers in checked baggage; alarmed items get additional screening | S2 | pass |
| C3 | FAQ: each passenger limited to one quart-size bag; toothpaste, shampoo, conditioner, mouthwash and lotion named as common items that must comply | S3 | pass |
| C4 | A travel tube counts toward the one bag (inference from C2, C3, labeled "so") | S2, S3 | pass, labeled |
| C5 | TSA pages set no number of tubes; limits stated are container size and the one bag | S1 to S3 | pass (absence) |
| C6 | Larger tube: pack in checked baggage; pages read do not address a larger tube that is mostly used | S2 | pass |
| C7 | Checked bag: Yes, no size limit on the toothpaste page; perfume, cologne and hair spray pages add FAA text, toothpaste does not, so the article does not apply it | S1 and the perfume/hair spray pages | pass |
| C8 | Table: shampoo (Sept 1, 2017), lotion (Sept 1, 2022), mascara (Sept 1, 2017): carry-on Yes (Less than or equal to 3.4oz/100 ml allowed), checked Yes | S4 to S6 | pass |
| C9 | Not stated: number of tubes that fit, partly used tubes, prescription toothpaste under the medication exemption; final decision rests with the TSA officer | S1 to S3 | pass |
| C10 | Internal link `/tsa-3-1-1-liquids-rule/` | open logged out | pass (200 checked 2026-12-08) |

## Image check
Cards: Carry-on matches C1 to C3; Checked matches C1, C6, C7; the gray card matches C6 and C9. No logos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide (1200x1932) and read on screen; alt equals the SVG title and the body image text. PNG `caBX` chunk stripped on the device; sha256 prefix f1ed36f8026a0084.

## Front matter
Title 56 characters, contains the focus keyword `toothpaste on a plane` word for word; meta description 135 characters; category Airport security rules; no prices; no HOLD marker.

## Open points for Gate 2
- **P1 (overlap and independence):** the 3-1-1 post covers the rule; this post adds the toothpaste-specific answers listed in the brief. If Gate 2 sees it as too close, replace with APO/FPO.
- **P2:** C4 is the article's one inference ("so a travel tube counts toward the one bag").
- **P3:** Demand is a Trends relative index only; volume unconfirmed; no Search Console data for this topic.

## 2026-12-08: Gate 2 round 1 (ChatGPT, on 4cbf3ff): HOLD
ChatGPT judged that the core answers (3.4 oz container, quart bag, larger containers in checked baggage) are already in the published 3-1-1 post and that much of the rest lists what TSA's pages do not say, so the post adds too little for a separate article. Draft kept, front matter `status: hold`; not deleted. Reuse only if real Search Console data or a more specific reader question appears. The 12/11 21:00 slot goes to the APO/FPO candidate. (The ChatGPT review did not read the TSA item pages; it compared Claude's source record.)
