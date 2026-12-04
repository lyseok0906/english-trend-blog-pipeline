# Design pilot for the home page and two article pages (prepared 2026-12-04 KST; nothing applied to any public page)

Status: private draft pages and posts only. Public pages, the four scheduled posts and their live QA are untouched. This file records what was built, what was checked and how it would be applied. It is the "existing work check" for commit `56ad260` (the first design review and preview; nothing from it was applied).

## What was checked before building

- `56ad260` only logged the first preview HTML (slot candidates and a "Start here" idea). No public change came from it. The preview HTML itself is not in the repository.
- Live home (page 56, last modified 2026-10-14) was re-read on 2026-12-04: three category sections with card grids (title, 28-word excerpt, date, "Read" line), no "Start here".
- Public post count read on 2026-12-04 after the 9:00 AM KST publication of WP 234: 56. WP 231, 238 and 241 are still `future`.
- Pilot sources: the six TSA "What Can I Bring?" pages (Knives, Pocket Knife, Swiss Army Knife, Utility Knives/Knife, Meat Cleavers, Utensils) were read again on 2026-12-04 in the built-in browser: all six "Last Updated" dates equal the ones recorded on 2026-11-30 (Sep 14, 2023; Jun 12, 2017; Aug 22, 2017; May 3, 2023; May 4, 2017; May 23, 2017) and the Knives exception wording is unchanged ("Except knives with rounded-blades, blunt edges without serration/teeth such as butter knives, or plastic cutlery"). USPS FAQ 000006815 (Label Broker) was read again: the QR code or "8-10 character" ID, "Most automated USPS Post Office locations have Label Broker printers", the Find USPS Locations steps and the Click-N-Ship "Shipping History Label Details" route are all still there. The page text in this view did not show an article date, so the "dated May 28, 2026" figure rests on the 2026-12-03 re-read. The USPS.com page "Label Broker & Label Delivery Service" was read again (counter: "give your package to the Retail Associate"; self-service kiosk route; Label Delivery Service for a fee).

## 1. Home page (private drafts: page 243 = variant A, page 244 = variant B, page 253 = variant C)

All variants add a "Start here" section after the "independent site" paragraph. The three "More in ..." links stay.

- Six picks, two per category, all public and answering 200 on 2026-12-04: `tsa-3-1-1-liquids-rule`, `knife-on-a-plane-tsa`, `usps-hold-mail-how-it-works`, `usps-informed-delivery-how-it-works`, `thanksgiving-2026-date`, `federal-holidays-2027-list`. Intro line: "Six answers to begin with, picked by the editor. Each article lists the official sources it uses." Nothing says "most popular": no traffic data supports it.
- **The live category cards already carry a short description**: each card shows the title, a 28-word excerpt, the date and "Read ->" (grid, up to four posts per category). Variants A and B also change those lists into a compact single column of title-only boxes (the draft's way of showing "category lists"); the excerpt, date and "Read" line are dropped there. This is a larger change than the Start here block and is the reason A and B are much shorter than the live page.
- Variant A: Start here with titles only, plus compact title-only category lists.
- Variant B: Start here with one sentence under each title (each is the article's meta description, no new claims), plus the same compact lists. The six picks therefore appear twice, in Start here and in the lists below.
- Variant C (added after noticing the cards above): the live page unchanged, with Start here (as in B) inserted. Smallest change; the six picks may appear again in the cards below.
- Mobile (375 px) page heights measured 2026-12-04: live 4,831 px, A 3,127 px, B 3,867 px, C 6,346 px. No horizontal overflow in any. In B and C the descriptions use the same size as the titles, which makes the block long on a phone; if one of them is chosen, make the description small and grey (one extra style attribute) before applying.
- Editor validity (core block validator): 243, 244 and 253 have 0 invalid blocks.
- Recommendation: C with smaller description text if the owner wants the least risk (nothing existing is removed and the cards already give every post a description); B if the owner prefers the compact lists. A is the fallback. The shorter lists in A/B are cleaner on a phone but remove the excerpt and date that the live cards give to each post.
- If applied later: the card lists will have changed by then (WP 234 is already public and 231, 238 and 241 follow); rebuild the draft from the live page that day, then run the editor and 375/320 px checks again.

## 1a. Variant B2 (private draft page 254), after the reviewer's note on 2026-12-04

Based on B, descriptions shortened to one or two sentences and set in small grey text so a phone shows more titles. Each description is the first sentence (Thanksgiving: first two sentences) of the article's existing meta description; nothing new was written. Lengths: 108, 127, 71, 112, 99 and 88 characters. Titles are plain paragraphs (semi-bold, theme "medium" size) instead of list items, because a list item cannot take a different size for its second line without custom code; the cost is that the six picks are no longer a semantic list. Category lists below stay compact (as in B). Editor: 0 invalid blocks. 375 px: no horizontal overflow, page 3,444 px (B: 3,867 px; live 4,831 px; the Start here block itself is about 890 px). Screens: see the preview HTML. Pages 243, 244 and 253 are kept for comparison.

## 1b. Variant B3 (private draft page 256): contrast and the Thanksgiving pick

Reviewer's two points on B2, handled in B3 (B2 kept as page 254):

- Description contrast: B2 used #5b6669 on white (contrast ratio 5.92:1, calculated), but the theme sets this small text in light weight (300), so it looked faint. B3 uses #4a5558 (7.69:1, calculated) and weight 400; measured in the browser: 14 px, rgb(74, 85, 88), weight 400. The "Start here" intro and the category labels are unchanged. Ratios are calculated from the colour values, not measured with a tool on screen.
- Thanksgiving 2026 (Nov 26) is already past. Within what is confirmed, the only demand figures are Search Console impressions from 2026-10-07 to 10-11 (query "thanksgiving 2026" 249 impressions, "first day of winter 2026" 7, all with 0 clicks) and Google Trends relative indexes (seasonal ramp for Christmas shipping, mid-November to mid-December in 2025); no search volume was measured for any of these, so none is claimed. B3 swaps the Thanksgiving pick for `first-day-of-winter-2026` (public, 200; H1 "When Is the First Day of Winter in 2026? Two Answers"; description = first sentence of its meta description), because the winter solstice on December 21 is the next date in that category. Its text says "facts as of October 7, 2026", which still holds for the dates. Alternative the owner may prefer: `usps-holiday-shipping-deadlines-2026` (Christmas send-by dates, Trends-only seasonal evidence) in the postal slot in place of Informed Delivery; that article is dated content and its three USPS sources must be re-read right before it is promoted. Not built.
- Editor: 0 invalid blocks; 375 px: no horizontal overflow, page 3,484 px.

## 2. Article pages (private drafts: post 247 = Label Broker, post 248 = knife)

Each pilot is a copy of the live post (WP 202 and WP 207) with four additions; the draft titles start with "[PILOT, do not publish]" and the drafts have no category.

1. Short answer box: the article's own bold opening sentence, moved into a left-bordered box labelled "SHORT ANSWER". The sentences that followed it in the same paragraph stay as a normal paragraph below the box. No new wording.
2. "Official sources last read: December 4, 2026. See the source list." (small text under the box). The date is the real re-read date above, not an automatic "latest". The "Sources" section line now reads "All pages were read on November 30, 2026, and read again on December 4, 2026." That one sentence is the only change to existing body text; the intro paragraph still says "read on November 30, 2026", which stays true.
3. "On this page" table of contents: a native Details block (collapsed by default) with links to every H2. Headings carry `id` anchors made from their text (for example `#what-label-broker-is`, `#sources`). All TOC targets exist (Label Broker 10 of 10, knife 8 of 8).
4. Two ad placeholders, clearly marked "Advertisement ... (placeholder, preview only)", 250 px tall with a dashed border. Slot A sits between two sections in the middle of the article (before "What each page words differently" / "Where the pages differ"), after a normal paragraph and before a heading, never inside a table, list or next to a source link. Slot B sits above the "Sources" heading, with about 2.5 rem above and below, so no source link is within a thumb's reach of it. At 375 px slot B ends about 100 px above the first source link.

Checks done: editor validity 0 invalid blocks (247: 56 blocks, 248: 48); 375 px and 320 px: no horizontal overflow, the knife comparison table scrolls inside its box as on the live post (348 px of content in a 260 px box at 320 px); text comparison with the live posts: every paragraph, list item, heading and table cell of the live post appears in the pilot except the one changed "Sources" sentence; the external and internal link lists are identical (knife 7 links, Label Broker equal).

Known limits: the pilots were viewed in the preview with the theme's default styling; the Short answer colours (#2F5D62 border and label on #F1F6F6) were chosen to match the home page; the contrast of the label on that background was not measured. Details blocks do not print expanded. The TOC adds a block that screen readers announce as a disclosure; that is standard behaviour, not tested with a screen reader.

### Source-date check against the records (for the "last read" line)

| Claim shown on the page | Record behind it | Status |
|---|---|---|
| Knife pilot: "Official sources last read: December 4, 2026" | Six TSA pages read in the built-in browser on 2026-12-04; each "Last Updated" equals the 2026-11-30 note (Sep 14, 2023; Jun 12, 2017; Aug 22, 2017; May 3, 2023; May 4, 2017; May 23, 2017); Knives exception wording unchanged | matches the report; logged in this file and `docs/decision-log.md` |
| Label Broker pilot: same line | USPS FAQ 000006815 and the USPS.com page read on 2026-12-04; the statements the article relies on were present; the FAQ's article date was not visible in the text read that day (May 28, 2026 rests on the 12/3 read) | matches, with that limit |
| "read on November 30, 2026" (unchanged intro and Sources sentence) | original QA records of 2026-11-30 | unchanged |

Rule for applying: the "last read" date shown on a live page must equal the day the named pages were actually re-read in a browser. Right before any public update, re-read the pages again and set the date to that day; if they cannot be re-read, do not show a new date (keep the existing November 30 sentence). The date is a typed sentence, not an automatic "latest".

## How it would be applied (not done)

- Home: replace the content of page 56 with the checked draft's content through the REST API (status stays published), then check the public page logged out at 375 and 320 px.
- Articles: update each live post's content with the pilot content (status stays published, URL and slug unchanged, modified date changes), without the placeholders. The two ad placeholders are not meant for live pages; if AdSense is approved and Auto ads is not used, manual slots would be added in a later step.
- Rollout to the other posts would be a separate decision: Short answer needs a human-written one-sentence answer per article; the existing bold lead sentence can be reused only where one exists.
- Rank Math and meta are not touched.

## Open decisions

1. Home: B3 (section 1b) is the current candidate; apply only after the owner's own go-ahead. A reviewer's question to the owner is not that go-ahead.
2. Articles: apply the Short answer, TOC and read-date to all existing posts or only to new ones.
3. Whether the read date should appear on every post (it must then be updated every time sources are re-read).


## Applied on 2026-12-04 (after the user's approval)

- B3 is live on page 56 (rollback revision 59). Posts 202 and 207 carry the pilot (rollback revisions 239 and 210); source date shown is December 4, 2026 because the pages were re-read that day. Private drafts 243, 244, 253, 254, 256 and posts 247, 248 are kept until the user decides.
- Checks: editor 0 invalid; 375, 320 and 1280 px no horizontal page overflow; home links 18/18 return 200.
