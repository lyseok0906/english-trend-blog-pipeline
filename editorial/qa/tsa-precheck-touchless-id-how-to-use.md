# QA record — tsa-precheck-touchless-id-how-to-use

Article: `content/drafts/tsa-precheck-touchless-id-how-to-use.md` (draft, 2026-12-08; about 710 words; one H1; six H2 sections incl. Sources; one table; two internal links). Brief and sources in `research/`. One source page (S1), read directly 2026-12-08.
Stage: **drafted; Gate 1 by Claude; waiting for user push and ChatGPT Gate 2.**

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Touchless ID: a PreCheck member with a valid passport verifies identity at a dedicated checkpoint lane with a quick photo (facial comparison) | S1 "A quick photo is all it takes ..."; "facial comparison technology"; "dedicated lanes" | pass |
| C2 | Opt in via a participating airline profile or Google Wallet; indicator must show on the mobile boarding pass before using the dedicated lane | S1 | pass |
| C3 | Eligibility table: current PreCheck traveler; valid passport; active airline profile or Google Wallet user | S1 | pass |
| C4 | Six airlines: American, Alaska, Delta, Hawaiian, Southwest, United | S1 | pass |
| C5 | Airline steps: KTN, passport number and country, "OPT IN" on profile or at check-in; indicator after TSA confirms | S1 | pass |
| C6 | Timing: about 3 to 5 minutes if KTN, passport number and consent already saved; longer if updated at the airport; Google Wallet a few minutes | S1 FAQ | pass |
| C7 | Google Wallet five steps (ID pass backed by a U.S. passport; check in and save boarding pass; "Get started" leads to TSA opt-in page; agree to share; indicator) | S1 | pass |
| C8 | Must carry a REAL ID-compliant physical ID and show it if asked; if no match, standard identity verification and an acceptable physical ID | S1 (two statements and two FAQ answers) | pass |
| C9 | Privacy: not used for law enforcement or surveillance, not shared with other entities; deleted within 24 hours of scheduled departure; Privacy Impact Assessments | S1 | pass |
| C10 | The airport list is on a separate TSA page and is not given | S1 link to the airports page (not read) | pass |
| C11 | Internal links `/tsa-precheck-what-it-changes/` and `/real-id-to-fly-what-tsa-accepts/` published | slugs in `content/ready`; open logged out before scheduling | pass (open before scheduling) |

## Image check
Card 1 matches C3; card 2 matches C5, C7; card 3 matches C8. No logos or photos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text.

## Front matter
Title 59 characters; meta description 151 characters; focus keyword `tsa precheck touchless id` is in the title word for word; category Airport security rules; no price; no HOLD marker.

## Open points for Gate 2
- **P1:** the lead originally said the photo replaces a physical ID; it was reworded to "at a dedicated checkpoint lane with a quick photo" because S1 still requires carrying a REAL ID-compliant physical ID (stated in its own section).
- **P2:** single-source article; the page shows no update date.
- **P3:** demand is a Trends relative index only; volume unconfirmed. Airlines and airports change; re-read S1 before scheduling.

## Gate 2 fix round: source re-read (2026-12-08)

Re-read https://www.tsa.gov/touchless-id directly in the built-in browser (same-origin fetch). Matches the article: requirements (current PreCheck traveler, valid passport, active profile with a participating airline or Google Wallet user); six airlines; opt-in steps; Google Wallet steps; indicator must appear on the mobile boarding pass; 3-5 minutes with saved KTN, passport and consent; REAL ID-compliant physical ID still required if asked; privacy wording (images not used for law enforcement or surveillance, not shared; photo and data deleted within 24 hours of scheduled departure). Result: pass. ChatGPT cannot open TSA pages, so Gate 2 has no independent check of these claims; re-read again right before scheduling.
