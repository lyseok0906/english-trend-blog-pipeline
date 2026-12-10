# QA record — tsa-precheck-renewal-how-it-works

Article: `content/drafts/tsa-precheck-renewal-how-it-works.md` (draft, 2026-12-08; about 780 words; one H1; five H2 sections incl. Sources; one table; two internal links). Sources S1 to S9 read directly 2026-12-08.
Stage: **drafted; Gate 1 by Claude; waiting for user push and ChatGPT Gate 2.** Price-type post: re-read S1 right before scheduling.

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | Renew online up to six months before expiration; new period starts when current ends; no disadvantage to renewing early | S3, S4 | pass |
| C2 | TSA recommends renewing at least 60 days before to avoid a lapse | S4 | pass |
| C3 | Providers send notices six months, three months, one month, two weeks before; emails from IDEMIA / Universal Enroll; expiration date can be looked up online | S5 | pass |
| C4 | The renewal page has a KTN lookup for PreCheck members; excludes Global Entry | S1 | pass |
| C5 | Cost varies by provider; fee maintains eligibility for five years | S2 | pass |
| C6 | Price table: IDEMIA 58.75 / 66.75; Telos 69.95 / 58.75; CLEAR 72.95 / 84.95 | S1 | pass |
| C7 | Range "$58.75 to $84.95" in the lead, image and meta (min 58.75 Telos in-person and IDEMIA online; max 84.95 CLEAR in-person) | S1 | pass |
| C8 | CLEAR+ free renewal sentence and the $146 one-time code description | S1 footnote | pass |
| C9 | Page links to reimbursement options; terms not read | S1; not opened | pass (stated as not read) |
| C10 | Renew online through any provider or in person; may switch providers; keep the KTN | S3, S8, S9 | pass |
| C11 | Name change example: in-person renewal or update with provider up to six months before; up to 45 days; processing varies | S3, S7 | pass |
| C12 | Expired KTN: no PreCheck on boarding pass even if booked before expiry; must renew before expiration | S6 | pass |
| C13 | The pages read describe no grace period or after-expiration process | S1 to S9 (none); two guessed FAQ pages not found | pass (stated as "pages read") |
| C14 | Dates "as of December 8, 2026" | read date | pass |
| C15 | Internal links: `/tsa-precheck-what-it-changes/` (published) and `/tsa-precheck-touchless-id-how-to-use/` (scheduled 12/10 09:00 KST, before this post) | check both are public before scheduling; if the Touchless ID post is not live, remove that link | pending until scheduling |

## Image check
Card When matches C1, C2; card Cost matches C5, C7; card Same number matches C10, C12. No logos or photos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text.

## Front matter
Title 53 characters; meta description 145 characters; focus keyword `tsa precheck renewal` in the title word for word; category Airport security rules; dollar amounts all from S1; no HOLD marker.

## Open points for Gate 2
- **P1:** prices are provider offers that change; the article dates them and tells readers to check TSA's page.
- **P2:** Telos in-person ($58.75) is cheaper than Telos online ($69.95) on the page; reported as listed, without comment.
- **P3:** demand is a Trends relative index only; volume unconfirmed.

## Gate 2 fix round: source re-read (2026-12-08)

Re-read https://www.tsa.gov/precheck/renew and the TSA FAQ pages directly. Matches: IDEMIA $58.75 online / $66.75 in person; Telos $69.95 online / $58.75 in person; CLEAR $72.95 online / $84.95 in person; CLEAR+ one-time code for $146 (price of CLEAR+ minus cost of TSA PreCheck, terms apply); renew online up to six months before expiration; TSA recommends at least 60 days before; notifications at six months, three months, one month and two weeks; same KTN kept; any provider can be used; an expired KTN does not get PreCheck on the boarding pass; the fee covers 5 years. Result: pass. Prices change; re-read right before scheduling. Link to the Touchless ID post (`/tsa-precheck-touchless-id-how-to-use/`, slot 12/10 09:00, before this post at 15:00) must be public at scheduling or be removed.

## 2026-12-08: scheduled (WP 311)

- ChatGPT Gate 2 PASS on 341ac3f from user-copied TSA text (renewal page, price table, FAQs); PASS covers this post only (ConfirmID not covered).
- Re-read right before scheduling (tsa.gov, last-modified headers 2026-12-08 03:13 to 05:03 GMT): prices IDEMIA $58.75/$66.75, Telos $69.95/$58.75, CLEAR $72.95/$84.95, CLEAR+ one-time code $146; all eight FAQ answers match the draft (six months, 60 days, KTN kept, switch providers, 45-day name change, notices at 6 months / 3 months / 1 month / 2 weeks, expired KTN gets no PreCheck).
- Built from 341ac3f: post 311, media 310, category 5, comments and pings closed, Rank Math keyword `tsa precheck renewal` and description set (145 chars; preview head equals front matter). PNG hash repo = WP = 4884de6b59f79019; alt 426 chars equals front matter. Editor 27 blocks, 0 invalid; previews 320 px (table 260/260) and 375 px (315/315), no page overflow; one H1; no comment form; /tsa-precheck-what-it-changes/ returns 200.
- Touchless ID link NOT included at build (WP 308 not public yet). Reminder 2026-12-10 00:35 UTC (trig_01BFdEsSLqyMaFNgHiyuyGpm) adds it only if WP 308 is public.
- Scheduled 2026-12-10 15:00 KST (date_gmt 2026-12-10T06:00:00, site time 2026-12-10 01:00), status `future` re-read. Future list: 299, 302, 305, 308, 311. Live QA reminder 06:20 UTC (trig_0145KvpZ6ExAiE2oa3g313Ev).

## 2026-12-10: Touchless ID link added to WP 311 (before publish)

- Condition met: WP 308 (Touchless ID) was public (status publish, HTTP 200 logged out, date_gmt 2026-12-10T00:00:00; live QA passed at 00:21 UTC).
- At 00:36 UTC the single paragraph in "If your membership expires" was extended through REST (content only) to end: "..., and for the newer opt-in feature that requires an active membership, see our [Touchless ID article](https://statesideexplained.com/tsa-precheck-touchless-id-how-to-use/)." This is the text already in `content/ready/tsa-precheck-renewal-how-it-works.md`.
- Re-read after the update: status `future`, date_gmt 2026-12-10T06:00:00 unchanged, comments and pings closed; the only difference from the previous content is the added clause (+182 characters, nothing removed); the new link returns 200 logged out. The link is internal, no target attribute.
- The post publishes at 06:00 UTC (15:00 KST); live QA at 06:20 UTC will check the link on the public page.

## 2026-12-10: live QA after publish (WP 311)

Checked logged out (credentials omitted, no-store, cache-buster) from the built-in browser at about 06:21 UTC, 21 minutes after the scheduled time.

- REST: status `publish`, date_gmt 2026-12-10T06:00:00 (published by the scheduler); modified_gmt 2026-12-10T00:36:00 is the Touchless link edit made before publishing; comments closed.
- Page: HTTP 200, canonical self, one H1, robots index/follow, no comment form. Title, meta description (145 chars) and alt (426 chars) equal the front matter in `content/ready`.
- Image: PNG hash prefix 4884de6b59f79019 (258,511 bytes) equals the repo.
- Links: category, /tsa-precheck-what-it-changes/ and the new /tsa-precheck-touchless-id-how-to-use/ link all return 200; the Touchless link is present in the body. Eight TSA links are external and were not fetched from the site.
- In the post sitemap and in the feed.
- 375 px: no horizontal page scroll (scrollWidth 375; table 315/315).
- TSA re-read (built-in browser): tsa.gov/precheck/renew shows the same prices: CLEAR online $72.95 / in person $84.95 (renew free when joining CLEAR+, one-time code $146), IDEMIA $58.75 / $66.75, Telos $69.95 / $58.75. All eight FAQ pages still return 200 and match the article: online renewal up to six months before expiry, recommended at least 60 days before, renewals keep the same KTN, any provider may be chosen, in-person renewal when a name change has not gone through TSA's process (up to 45 days), notices at six months, three months, one month and two weeks, an expired KTN gets no PreCheck on the boarding pass, 5-year membership.
- Not checked: 320 px (not requested for this run; 12/8 build check passed), Google indexing, traffic, ad display.
- Result: pass; no edit to the live post.
