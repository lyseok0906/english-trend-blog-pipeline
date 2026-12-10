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

## Gate 2 round (2026-12-08): ChatGPT check against TSA text the user copied by hand (a926730)

Basis: the user pasted the Touchless ID page text and two FAQ answers (activation time; no photo match) into ChatGPT; ChatGPT did not open tsa.gov. Result: eligibility, six airlines, both activation routes, 3 to 5 minutes, boarding-pass indicator, physical ID carried on request, privacy wording all match. Not covered: the other collapsed FAQ answers.

- FIX applied: removed "and you must use an acceptable physical ID" from the photo-mismatch sentence (the supplied FAQ says only that the officer uses standard passenger identity verification procedures). The separate sentence that you must carry a REAL ID-compliant physical ID and show it if asked stays. Note: the TSA FAQ "Do passengers still need to bring physical IDs to the airports?" (read by Claude live, not copied into ChatGPT) says a physical ID must be used if the biometric check fails; it was left out of the article to stay within what ChatGPT could check.
- Optional addition applied: TSA's FAQ suggests checking in and confirming the indicator at least 24 hours before the flight (present in the copied text).
- Image and alt were not changed: they already say that if the photo does not match, an officer uses standard identity checks.
- Still to do before scheduling: Gate 2 re-check of the new commit; re-read the TSA page (airline list may change), the internal links (REAL ID and PreCheck posts return 200; the renewal post's link to this one only after this post is public), and WordPress state.

## 2026-12-08: scheduled (WP 308)

- ChatGPT Gate 2 PASS on be04e1f (Touchless ID post only; renewal and ConfirmID not covered).
- Re-read right before scheduling: tsa.gov/touchless-id unchanged (six airlines American, Alaska, Delta, Hawaiian, Southwest, United; 3-5 minute activation; REAL ID-compliant physical ID; 24-hour deletion; no-match goes to standard identity verification; 24-hour check-in tip).
- Built from be04e1f: post 308, media 307, category 5, comments and pings closed, Rank Math keyword and description set (151 chars). PNG hash repo = WP = 63713836a6ece204; alt equals front matter (507 chars); internal links /tsa-precheck-what-it-changes/ and /real-id-to-fly-what-tsa-accepts/ return 200; editor 21 blocks, 0 invalid; previews at 320 and 375 px no page overflow; one H1; no comment form.
- Scheduled 2026-12-10 09:00 KST (date_gmt 2026-12-10T00:00:00, site time 2026-12-09 19:00); status `future` re-read. Future list: 299, 302, 305, 308.
- Live QA reminder 2026-12-10 00:20 UTC (trig_01Nh5519bNCskqbmQaYtyWwD). The renewal post may link here only after this post is public.

## 2026-12-10: live QA after publish (WP 308)

Checked logged out (credentials omitted, no-store, cache-buster) from the built-in browser at about 00:21 UTC, 21 minutes after the scheduled time.

- REST: status `publish`, date_gmt 2026-12-10T00:00:00 (published by the scheduler); modified_gmt 2026-12-08T06:56:00, no edit since scheduling.
- Page: HTTP 200, canonical self, one H1, robots index/follow, no comment form. Title and meta description (151 chars) equal the front matter.
- Image: PNG hash prefix 63713836a6ece204 (280,892 bytes) equals the repo; alt (507 chars) equals the front matter.
- Links: /tsa-precheck-what-it-changes/ and /real-id-to-fly-what-tsa-accepts/ return 200; the category link and a related-post link returned 200 as well.
- In the post sitemap and in the feed.
- 375 px and 320 px: no horizontal page scroll (scrollWidth equals the viewport; the table fits its box).
- TSA re-read (built-in browser): tsa.gov/touchless-id, the activation-time FAQ and the no-match FAQ are unchanged from 2026-12-08: requirements (current PreCheck traveler, valid passport, active profile with a participating airline or Google Wallet), six airlines (American, Alaska, Delta, Hawaiian, Southwest, United), opt-in and Google Wallet steps, indicator on the mobile boarding pass, REAL ID-compliant physical ID carried and shown if asked, photo and data deleted within 24 hours of scheduled departure, 3-5 minutes with KTN, passport number and consent already saved, standard identity verification when no match. The page shows no update date.
- Not checked: Google indexing, traffic, ad display. The web-fetch helper could not open tsa.gov, so the page was read in the browser.
- Result: pass; no edit to the live post. The renewal post (WP 311) may now link to this post (see the 00:35 UTC task).
