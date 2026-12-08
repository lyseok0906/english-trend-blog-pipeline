# QA record — wrapped-gifts-and-snow-globes-on-a-plane-tsa

Article: `content/drafts/wrapped-gifts-and-snow-globes-on-a-plane-tsa.md` (draft, 2026-12-08; about 715 words; one H1; five H2 sections incl. Sources; one table; two internal links).
Brief and sources: `research/briefs/...`, `research/sources/...` (S1 to S6 read directly 2026-12-08).
Stage: **drafted; Gate 1 by Claude; waiting for user push and ChatGPT Gate 2.**

## Gate 1 — Factual QA

| # | Claim in the draft | Source | Result |
|---|---|---|---|
| C1 | TSA encourages gift bags or boxes with removable lids so officers can inspect gifts and avoid opening fully wrapped presents | S1 | pass |
| C2 | TSA does not list wrapped gifts as prohibited in the pages read | S1, S2 (no entry) | pass (limited to pages read) |
| C3 | The complete list has 856 links and no wrapped gifts/presents entry | S2 (script count and match) | pass |
| C4 | The release does not say wrapped gifts are banned or what happens to one that gets a closer look | S1 text (no such sentence) | pass |
| C5 | It is a 2025 release; no 2026 holiday gifts release turned up in our search | S1 date; search 2026-12-08 | pass (stated as "our search") |
| C6 | Snow globe row: carry-on yes with limit (3.4 oz / 100 ml or less, about tennis ball size, whole globe incl. base fits in the one quart bag); larger in checked | S3 | pass |
| C7 | Crackers No/No; Christmas lights Yes/Yes; Holiday lights Yes/Yes; pages give no further detail | S4, S5, S6 | pass |
| C8 | Release says snow globes should be in checked bags due to the liquid | S1 | pass |
| C9 | Snow globe page last updated April 2017; crackers and lights pages in 2017 | S3 (Apr 5, 2017), S4 (Jun 19, 2017), S5 (Aug 29, 2017), S6 (Sep 1, 2017) | pass |
| C10 | Liquids 3.4 oz or less in carry-on; sauces, jam, preserves, wine count as liquids or gels and go in checked bags if over 3.4 oz | S1 | pass |
| C11 | MyTSA app "What Can I Bring?", AskTSA text "Travel" to 275872, @AskTSA on X or Facebook Messenger | S1 | pass |
| C12 | "TSA's item pages say that decision rests with the officer" | S3 (and S4-S6 carry the same line in the page footer text; read S3 only verbatim) | pass |
| C13 | Internal links `/tsa-3-1-1-liquids-rule/` and `/tsa-holiday-food-carry-on/` are published | slugs in `content/ready`; open logged out before scheduling | pass (open before scheduling) |

## Image check
Card 1 matches C1; card 2 matches C6, C8 ("December 2025 advice says checked bag; item page allows a small one in a carry-on only if it fits your quart bag"); card 3 matches C7. No logos or photos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text.

## Front matter
Title 63 characters; meta description 151 characters; focus keyword `wrapped gifts on a plane` is in the title word for word; category Airport security rules; no price; no HOLD marker. The slug differs from the GPT HOLD draft's slug on purpose (those files stay untouched).

## Open points for Gate 2
- **P1:** TSA's only statement on wrapping is a Dec 2025 local release; the article says so and does not extend it.
- **P2:** the snow globe wording combines two TSA statements (holiday release: checked bags; item page: small ones in the quart bag); both are quoted as TSA's own and not reconciled beyond saying the item page gives the exception.
- **P3:** demand is a Trends relative index only; volume unconfirmed.

## Gate 2 fix round (2026-12-08, after ChatGPT review of ada7be3)

| # | Fix | Source | Result |
|---|---|---|---|
| F1 | Image and alt snow globe card now carry the condition: appears to hold 3.4 oz (100 ml) or less, and the whole globe, base included, fits the quart bag; December 2025 advice (checked bag) kept separate | TSA Snow Globes item page; TSA release Dec 17, 2025 (read directly 12/8) | pass |
| F2 | Body table already had the 3.4 oz / base-included condition; image now matches the body | n/a | pass |
| F3 | Alt equals SVG title and body text; rendered and read | n/a | pass |

PNG SHA-256 prefix: 4db8c0fda00c64ca. ChatGPT could not open TSA pages; the TSA claims remain "independently unverified by Gate 2" and were re-read by Claude directly in the built-in browser (same-origin fetch) on 2026-12-08.
