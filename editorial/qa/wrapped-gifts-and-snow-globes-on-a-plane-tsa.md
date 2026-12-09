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

## Gate 2 round 3 (2026-12-08): ChatGPT check against four TSA pages the user copied by hand

Basis: the user pasted the text of the TSA press release and the Snow Globes, English Christmas Crackers and Christmas Lights pages into ChatGPT; ChatGPT did not open tsa.gov itself. Result: content matches; three edits requested and applied:

1. Snow globe wording. The live page (re-read by Claude 12/8) says in its header "Carry On Bags: Yes (Less than or equal to 3.4oz/100 ml allowed)" and in its text "that appear to contain less than 3.4 ounces of liquid (approximately tennis ball size)". The body table now quotes both, a sentence states that the page does not say which applies at exactly 3.4 ounces and that the officer decides; the image card and alt now say "lists 3.4 oz (100 ml) or less; its text says less than 3.4 oz".
2. Removed "which has 856 links"; the claim about the complete list is now "we did not find an entry for wrapped gifts or presents", and "the only TSA statement on wrapping" is limited to "that we found in the pages read for this article".
3. Removed the Holiday lights row and its source (separate item page, not among the four pages ChatGPT checked). The "four pages" count now matches: complete list, Snow Globes, English Christmas Crackers, Christmas Lights.
4. New PNG (SHA-256 prefix f5f34853806c9123 after caBX removal) rendered and read on screen; front matter alt, body alt and SVG title are identical.

Not checked by ChatGPT: the other three TSA drafts. Re-read the TSA pages, internal links and WordPress state again right before scheduling.

## Scheduling record (2026-12-08, after ChatGPT Gate 2 PASS on be95e5e)

- Gate 2 basis: the user copied the text of four TSA pages into ChatGPT; ChatGPT did not open tsa.gov. Limits stated by ChatGPT: the complete-list claim and the search for a 2026 release are not independently confirmed. The PASS covers this post only.
- WP post 305, media 304, category 5 (Airport security rules). Built from the repository file as pushed (be95e5e) via raw GitHub; PNG SHA-256 prefix f5f34853806c9123 equals the repository PNG and the uploaded file (1200 x 2001, not scaled); alt equals the front matter alt (590 characters). Comments and pings closed; Rank Math description (151 characters) and focus keyword set and read back in the editor.
- Sources re-read right before scheduling (live, cache-buster): the Dec 17, 2025 release (gift bags and lidded boxes sentence; snow globes in checked bags; liquids 3.4 ounces or less; sauces, jam, preserves and wine; MyTSA and AskTSA 275872), Snow Globes (header "Less than or equal to 3.4oz/100 ml allowed"; text "less than 3.4 ounces", whole globe including the base in one quart bag; last updated April 5, 2017), English Christmas Crackers (No / No; June 19, 2017), Christmas Lights (Yes / Yes; August 29, 2017). No change.
- Internal links `/tsa-3-1-1-liquids-rule/` and `/tsa-holiday-food-carry-on/` returned 200 logged out with matching H1.
- Editor: 16 blocks (5 headings, 8 paragraphs, 1 list, 1 table, 1 image), 0 invalid. Preview 375 px: no overflow (table 315). 320 px: page 320, no page overflow, table box 260 with 285 of content (scrolls 25 px inside its own box; caused by the longer snow globe cell; not changed after Gate 2). No featured image, one body image.
- Scheduled: status `future`, date 2026-12-09T01:00:00 (site time), date_gmt 2026-12-09T06:00:00 = 2026-12-09 15:00 KST, re-read after saving. `future` posts now: 299 (12/8 21:00 KST), 302 (12/9 09:00), 305 (12/9 15:00). Live QA reminder at 06:20 UTC on 12/9.

## Live QA (2026-12-09 06:20 UTC, WP 305)
Read-only, logged out (credentials omitted), cache-buster. Result: **published** by the scheduler (REST status `publish`, date_gmt 2026-12-09T06:00:00). HTTP 200; canonical equals the post URL; one H1 ("Wrapped Gifts on a Plane: What TSA Says About Wrapping Presents"); meta description equals the front matter (151 characters); robots index, follow; no comment form; image alt 590 characters equals the front matter; PNG SHA-256 prefix f5f34853806c9123 (320872 bytes) equals the repository; internal links `/tsa-3-1-1-liquids-rule/` and `/tsa-holiday-food-carry-on/` return 200; 5 external source links; in the feed and in the Rank Math post sitemap; 375 px: page 375, table 315, image 315, no sideways scroll (the known 25 px scroll inside the table box at 320 px was not re-tested). WordPress content (7317 characters) equals the converter output of the repository file on main.
Sources re-read at 06:20 UTC, directly on tsa.gov (same-origin, cache-buster): press release of December 17, 2025 (gift bags or lidded boxes sentence; snow globes in checked bags; liquids 3.4 ounces or less; sauces, jam, preserves, wine; MyTSA and AskTSA 275872), Snow Globes (Yes with "Less than or equal to 3.4oz/100 ml allowed"; text unchanged; last updated April 5, 2017), English Christmas Crackers (No / No; June 19, 2017), Christmas Lights (Yes / Yes; August 29, 2017), Holiday lights (Yes / Yes; September 1, 2017), and the complete list (no wrapped-gifts entry; matches Christmas Lights, English Christmas Crackers, Holiday lights, Shoe/Snow Spikes, Snow Cleats, Snow Globes, Snowboards, Snowshoes). All unchanged since 2026-12-08. The live post was not edited.
**Observation (all Stateside posts):** `modified_gmt` of WP 299, 305, 308, 311, 314, 317 and 319 all fall between 2026-12-08T06:49:17 and 06:58:08 UTC, in schedule order (299 06:49:17, 305 06:52:18, 308 06:56:00, 311 06:56:36, 314 06:56:43, 317 06:56:53, 319 06:58:08), with no new revision on any of them. Content, status and scheduled dates are unchanged: 299, 305, 308, 314, 317 and 319 equal the converter output of the repository files; 311 differs only by the planned omission of the Touchless ID sentence (to be added after WP 308 is public). Looks like the posts were opened and saved without content changes by something other than Claude; the cause is not identified.
