# QA record — usps-christmas-eve-christmas-day-2026

Article: `content/drafts/usps-christmas-eve-christmas-day-2026.md` (draft, 2026-12-08; about 690 words; one H1; four H2 sections incl. Sources; two tables; two internal links).
Brief: `research/briefs/usps-christmas-eve-christmas-day-2026.md`. Sources: `research/sources/usps-christmas-eve-christmas-day-2026.md` (S1 Events page; S2, S3 2025 releases; S4 Sept. 22, 2026 release; all read directly in the built-in browser on 2026-12-08).
Stage: **drafted; Gate 1 done by Claude; waiting for user push and ChatGPT Gate 2.** Schedule-type post: re-read S1 right before scheduling and again when USPS publishes its 2026 Christmas notice.

## Gate 1 — Factual QA (claim by claim)

| # | Claim in the draft | Source | Result |
|---|---|---|---|
| C1 | USPS lists Friday, December 25, 2026 as Christmas Day | S1 "FRIDAY December 25 Christmas Day" under 2026 holidays | pass |
| C2 | Last year USPS said all Post Office locations nationwide would be closed on Christmas Day (Dec 25, 2025) | S2, S3 | pass |
| C3 | As of Dec 8, 2026 USPS had not published a 2026 Christmas notice | RSS and the Nov. 27, 2026 releases checked; absence statement limited to "in the USPS pages read" | pass (wording limited to what was read) |
| C4 | Table: Dec 24, 2026 not on the holiday list; Dec 25 Christmas Day; Jan 1, 2027 New Year's Day | S1 | pass |
| C5 | Page lists holidays only; no open/closed statement; no hours | S1 (only starred note concerns 2027) | pass |
| C6 | The one note about open Post Offices concerns Friday, June 18 and Friday, December 24 (2027) | S1 footnote; the 2027 year follows from the starred Saturday holidays June 19 and Dec 25, 2027 | pass |
| C7 | usps.com/holidayhours (given in the 2025 release) leads to the Events page | S2 text "visit usps.com/holidayhours"; redirect observed 2026-12-08 (title "Holidays and Events") | pass |
| C8 | 2025 table: Dec 24 some locations may have extended hours, others limited hours on Christmas Eve | S3 | pass |
| C9 | Dec 25, 2025 closed nationwide; Dec 26, 2025 all open and regular delivery resumes (stated as "would") | S2, S3 | pass |
| C10 | Dec 10, 2025 release: hours may vary by location; check local Post Office; Priority Mail Express delivered for an additional fee on Christmas Day in select locations | S2 | pass |
| C11 | Not confirmed for 2026: closure on Dec 25, hours on Dec 24, Priority Mail Express delivery on Dec 25 | absence in S1 and the 2026 releases read | pass (framed as "in the pages read") |
| C12 | "Both of last year's releases" told customers to check local hours | S2 "Always check with your local Post Office"; S3 "always check with their local Post Office" | pass |
| C13 | Send-by dates Dec 17 / Dec 17 / Dec 18 / Dec 19 (lower 48) from the Sept 22, 2026 release | S4 | pass |
| C14 | Weekdays: Dec 24, 2026 Thursday; Dec 25 Friday; Jan 1, 2027 Friday; 2025: Dec 24 Wednesday, Dec 25 Thursday, Dec 26 Friday | S1 (Dec 25, Jan 1); S2/S3 (2025); Dec 24 follows | pass |
| C15 | Source URLs open and titles match | all four opened 2026-12-08 | pass |
| C16 | Internal links `/usps-holiday-shipping-deadlines-2026/` and `/federal-holidays-2027-list/` are published posts | slugs in `content/ready`; to be opened logged out before scheduling | pass (open before scheduling) |

## Image check

| # | Item | Result |
|---|---|---|
| I1 | Card Dec 25 matches C1, C2 (wording "said ... would be closed") | pass |
| I2 | Card Dec 24 matches C4, C8 ("said some Post Offices might have limited hours") | pass |
| I3 | Card "Not confirmed for 2026" matches C3, C11 | pass |
| I4 | No logos or photos; text at 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text | pass |

## Front matter and format

Title 62 characters; slug as file name; meta description 153 characters; focus keyword `is the post office open on christmas` appears in the title (as "Is the Post Office Open on Christmas Eve ..." the exact phrase is split by "Eve and Christmas Day"; noted for Gate 2); category Postal service and stamps; no price; no HOLD marker.

## Open points for Gate 2

- **P1 (timing and evidence; superseded by the Gate 2 fix below):** no national 2026 USPS notice found. The article is written as "what is listed / what was said last year / what is not confirmed". If the reviewer prefers waiting, the alternative is to hold until about Dec 10-24; the Trends signal peaks in the week of Dec 21.
- **P2 (2025 notices as examples):** used only as dated 2025 statements, never as 2026 facts.
- **P3 (update):** after USPS publishes the 2026 notice, update the article (live QA reminder set for Dec 23).
- **P4 (demand):** Trends relative index only; no volume estimate; our own Search Console has no data for this query.

## Gate 2 fix round (2026-12-08, after ChatGPT review of ada7be3)

ChatGPT found that "USPS had not published its 2026 Christmas notice" was too broad: a USPS Greater Los Angeles local release dated 2026-11-27 exists. Fixed in body, meta, image, alt and sources.

| # | Claim now in the article | Source (read directly 2026-12-08) | Result |
|---|---|---|---|
| F1 | "We found no national 2026 Christmas notice" (scope: Holidays & events page, the 2025 releases, the Sept 22 2026 release, and the Nov 27 Florida, Dec 7 Detroit and Nov 27 Los Angeles releases); "other local releases may exist that we did not read" | S1; S5 and others as read | pass (claim limited to pages read) |
| F2 | Retail locations in ZIP Codes 90090-90098 may close at noon on Thu Dec 24 and Thu Dec 31, 2026; check posted signage | S5 (USPS California release, Nov 27, 2026) | pass |
| F3 | Delivery keeps normal operations on Dec 24 and Dec 31; retail locations with an attached delivery unit do package pickup after noon; three passport centers close early | S5 | pass |
| F4 | The notice is local (Greater Los Angeles), not national | S5 | pass |
| F5 | Florida (Nov 27, 2026) and Detroit (Dec 7, 2026) releases carry no Christmas hours | both read | pass |
| F6 | Image and alt: card Dec 24 mentions the LA notice; card "Not confirmed nationally"; footer lists the Nov 27, 2026 release; alt equals SVG title and body text | rendered and read on screen | pass |

Meta description 135 characters. PNG SHA-256 prefix after caBX removal: 80372ee5c20478fa.

New source S5: https://about.usps.com/newsroom/local-releases/ca/2026/1127-greater-los-angeles-post-offices-prepped-to-deliver-for-2026-holiday-season.htm

## Scheduling record (2026-12-08, after ChatGPT Gate 2 PASS on a0d0b4d)

- WP post 299, media 298. Built from the repository file as pushed (a0d0b4d; the file is unchanged since). Uploaded PNG SHA-256 prefix 80372ee5c20478fa equals the repository PNG; alt equals the front matter alt (636 characters). Category 6 (Postal service and stamps); comments and pings closed; Rank Math description (135 characters) and focus keyword set and read back in the editor.
- Editor: 20 blocks (5 headings, 11 paragraphs, 1 list, 2 tables, 1 image), 0 invalid. Preview at 375 px (page 375, tables 315, image 315, no overflow) and 320 px (page 320, tables 260, no overflow); no comment form.
- Sources re-read right before scheduling: USPS Holidays & events page unchanged (Dec 25 Christmas Day; the open-note is for 2027 only). National releases list: latest is 12/01/26; no Christmas hours notice. Read the national release of Oct 22, 2026 ("Postal Service prepped to deliver for 2026 holiday season"): mentions extended retail and pickup hours at popular Post Offices and points to Post Office location hours, no Christmas closing. The published article does not cite the Oct 22 release; its claim ("no national 2026 Christmas notice found in the pages read") still holds.
- Internal links `/federal-holidays-2027-list/` and `/usps-holiday-shipping-deadlines-2026/` returned 200 logged out with matching H1.
- Scheduled: status `future`, date 2026-12-08T07:00:00 (site time), date_gmt 2026-12-08T12:00:00 = 2026-12-08 21:00 KST; re-read after saving. Live QA reminder trig_01EK3cyTbPksSxgUPKCvQHbu at 12:20 UTC. Christmas re-check task trig_012xoBcm3kxkTfuSwEKUV5pw (12/23 KST) stays.

## Live QA (2026-12-08 12:20 UTC, WP 299)
Read-only, logged out (credentials omitted), cache-buster. Result: **published** by the scheduler (REST status `publish`, date_gmt 2026-12-08T12:00:00). HTTP 200; canonical equals the post URL; one H1 ("Is the Post Office Open on Christmas Eve and Christmas Day 2026?"); meta description equals the front matter (135 characters); robots index, follow; no comment form; diagram alt 636 characters equals the front matter; PNG SHA-256 prefix 80372ee5c20478fa (325954 bytes) equals the repository; internal links `/federal-holidays-2027-list/` and `/usps-holiday-shipping-deadlines-2026/` return 200; in the feed and in the Rank Math post sitemap (`/post-sitemap.xml`; WordPress core `/wp-sitemap.xml` is 404 because Rank Math serves the sitemap); 375 px: page 375, tables 315, image 315, no sideways scroll.
Content check: WordPress content (logged-in REST, 8883 characters) equals the text rebuilt from the repository file at e7e12f4 (identical, no diff).
**Difference from the expected state:** `modified_gmt` is 2026-12-08T06:49:17 (not unchanged since 00:41:35). There is still only one revision (00:41:35), the content is identical to the repository, and the meta description, alt and image match, so this looks like a save with no content change (not made by Claude in this task; cause not identified).
Sources re-read at 12:20 UTC: https://about.usps.com/newsroom/events/ still lists Friday, December 25 as Christmas Day (2026) and only the 2027 note about Friday, Dec. 24 (Post Offices open). National releases list: latest 12/01/26, no Christmas Eve or Christmas hours notice (Thanksgiving closing release of 11/17/26 is the latest holiday-hours item). No change to propose.
Reminder: the Santa post (WP 302, 12/9 09:00 KST) may now link to this post (this post is public); the add-link task trig_01FRGmRjv8poE6WPVf28JnaS fires at 12:35 UTC.
