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

- **P1 (timing and evidence):** the 2026 USPS notice does not exist yet. The article is written as "what is listed / what was said last year / what is not confirmed". If the reviewer prefers waiting, the alternative is to hold until about Dec 10-24; the Trends signal peaks in the week of Dec 21.
- **P2 (2025 notices as examples):** used only as dated 2025 statements, never as 2026 facts.
- **P3 (update):** after USPS publishes the 2026 notice, update the article (live QA reminder set for Dec 23).
- **P4 (demand):** Trends relative index only; no volume estimate; our own Search Console has no data for this query.
