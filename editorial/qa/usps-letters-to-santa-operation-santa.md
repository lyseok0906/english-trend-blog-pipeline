# QA record — usps-letters-to-santa-operation-santa

Article: `content/drafts/usps-letters-to-santa-operation-santa.md` (draft, 2026-12-08; about 765 words; one H1; five H2 sections incl. Sources; one table; one numbered list; two internal links). Sources S1 to S5 read directly 2026-12-08.
Stage: **drafted; Gate 1 by Claude; waiting for user push and ChatGPT Gate 2.** Dated-program post: re-read S2 to S5 right before scheduling.

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | USPS runs two programs; Operation Santa letters had to be postmarked by Sat Dec 5, 2026; the site says it is no longer accepting letters | S1, S3, S4 | pass |
| C2 | Adopters have until Sat Dec 12 (website closes 8 p.m. Eastern) | S2, S3 | pass |
| C3 | The North Pole postmark page recommends sending between Nov 23 and Dec 1 | S5 | pass |
| C4 | Table addresses (Santa Claus, 123 Elf Road, North Pole, 88888; North Pole Postmark Postmaster, 4141 Postmark Dr, Anchorage AK 99530-9998) | S3/S4 (Elf Road; S1 writes "Rd."), S5 | pass |
| C5 | Release: accepts letters from the continental U.S., Hawaii, Puerto Rico; adopter registration Nov 2; adoption Nov 16 | S1 | pass |
| C6 | No guarantee a letter is posted, adopted, or answered with a gift | S3, S4 | pass |
| C7 | Writers: return address with apartment number on envelope and letter; First-Class stamp; change of address if you move | S3, S4 | pass |
| C8 | Adopters pay for shipping; under 70 lb; 108 in combined length and girth; up to six packages via Ground Advantage and up to six via Priority Mail per adoption; recommended ship date Dec 12 | S2, S3 | pass |
| C9 | Letters and correspondence may be published without personal identifying information on the site | S2 | pass |
| C10 | Six steps of the postmark page (child letter; response signed "From Santa"; both letters in an envelope addressed to the child; return address SANTA NORTH POLE; First-Class Mail stamp; larger envelope with postage to the Postmaster) | S5 | pass |
| C11 | The page gives a recommended window, not a cutoff; it does not say whether later letters are postmarked or when returned | S5 (no such text) | pass |
| C12 | Status row "Closed to letter writers; open to adopters" on Dec 8 | S2 to S4 (adoption runs to Dec 12) | pass |
| C13 | Weekdays: Dec 5 and Dec 12, 2026 are Saturdays | calendar; S3 names Saturday | pass |
| C14 | Internal links: deadlines post (published); Christmas Eve/Day post (scheduled 12/8 21:00 KST, before this post) | check both public before scheduling; remove the Christmas link if that post is not live | pending until scheduling |

## Image check
Card Operation Santa matches C1, C2; card North Pole postmark matches C3, C10; card "Not in USPS's pages" matches C11. No logos or photos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text.

## Front matter
Title 61 characters; meta description 150 characters; focus keyword `usps letters to santa` appears in the title word for word; category Postal service and stamps; no price; no HOLD marker.

## Open points for Gate 2
- **P1:** most of the 2026 dates have passed or are about to; the article states the status as of Dec 8 and gives no advice on what to do after the dates.
- **P2:** the "Santa Claus, 123 Elf Road" address is printed because USPS publishes it; the article does not suggest mailing after the deadline.
- **P3:** demand is a Trends relative index only; volume unconfirmed.

## Gate 2 fix round (2026-12-08, after ChatGPT review of ada7be3)

| # | Fix | Source | Result |
|---|---|---|---|
| F1 | Removed the unsupported "the larger one" comparison from the lead | n/a | done |
| F2 | Adopter deadline stated as Saturday Dec 12, site closes 8 p.m. Eastern (lead and table); the article is dated "as of December 8" and the status row says adopters until that time | Operation Santa FAQs, read 12/8 | pass |
| F3 | Added Postal Bulletin 22714 (Oct 29, 2026): official letter from Santa steps (unsealed envelope to "Santa Claus, North Pole"; adult reply; return address "Santa Claus, North Pole"; Forever stamp; Priority Mail Flat Rate envelope or box with postage; recommended Nov 23 to Dec 1) | PB 22714 cover story | pass |
| F4 | Added the holiday greeting card program (Forever stamp per card, one Priority Mail Flat Rate box or envelope, postage at a Post Office, recommended to be mailed by Dec 1; USPS says the window helps ensure arrival in Anchorage in time for postmark and return by Dec 25) | PB 22714 | pass |
| F5 | Reconciled the two sources: Letters from Santa page says First-Class Mail stamp and "SANTA NORTH POLE" return address and no fallback; the bulletin says Forever stamp, Priority Mail Flat Rate packaging, "Santa Claus, North Pole", and Priority Mail Express if the dates are missed. The article states both and says neither gives a later cutoff or a Dec 25 promise | both pages | pass |
| F6 | Image, alt, meta updated (third card "If you miss Dec. 1"; footer lists the Postal Bulletin); alt equals SVG title and body text | rendered and read | pass |

Operation Santa facts from the bulletin match the site: postmark by Dec 5, no guarantee, ship by Dec 12, adopters pay postage and get no tracking. Meta description under 160 characters. PNG SHA-256 prefix: a6ee13ec2a5b0085.

**Link check before scheduling:** the Christmas post (`/usps-christmas-eve-christmas-day-2026/`) must be publicly live (it is slotted 12/8 21:00 KST, before this post at 12/9 09:00 KST); if it is not live when this post is scheduled, remove that link.

## Gate 2 second round (2026-12-08, after ChatGPT review of a0d0b4d)

- FIX applied: the card program sentence said "getting these to Anchorage by December 1". The bulletin says "USPS recommends putting your greetings in the mail by December 1, 2026" (re-read directly 12/8). Now reads "putting the greetings in the mail by December 1, 2026", followed by USPS's statement that the recommended window helps ensure arrival in Anchorage in time to be postmarked and returned by December 25.
- Follow-up after 12/12 20:00 ET (12/13 10:00 KST): re-read Operation Santa; update body, meta, image and alt so the adopter deadline is stated as passed.

## Scheduling record (2026-12-08, after ChatGPT Gate 2 PASS on 7b232d0)

- WP post 302, media 301. Built from the repository file as pushed (7b232d0) via raw GitHub; PNG SHA-256 prefix a6ee13ec2a5b0085 equals the repository PNG and the uploaded file; alt equals the front matter alt. Category 6; comments and pings closed; Rank Math description (143 characters) and focus keyword set and read back in the editor.
- Sources re-read right before scheduling: Operation Santa FAQs (Dec 12 last day to adopt, site closes 8 pm ET; 70 lb, 108 in, six packages per service; recommended shipping Dec 12), home (key dates), getinvolved ("no longer accepting letters"), Letters from Santa page (Nov 23 through Dec 1); Postal Bulletin 22714 read earlier today (mail by Dec 1; Priority Mail Express if missed). No change.
- **Link left out at scheduling (Gate 2 rule):** the sentence linking to `/usps-christmas-eve-christmas-day-2026/` ("For mail timing in the last days before Christmas, our Christmas Eve and Christmas Day article covers what USPS has said about the holiday.") is not in the WordPress content because WP 299 was not yet public. Reminder trig_01FRGmRjv8poE6WPVf28JnaS (12:35 UTC) adds it from the repository text once the Christmas post is confirmed public. The `/usps-holiday-shipping-deadlines-2026/` link returned 200.
- Editor: 20 blocks (5 headings, 11 paragraphs, 2 lists, 1 table, 1 image), 0 invalid. Preview 375 px: no overflow (table 315). 320 px: page 320, no page overflow, table box 260 with 273 of content (scrolls 13 px inside its own box); not changed after Gate 2.
- Scheduled: status `future`, date 2026-12-08T19:00:00 (site time), date_gmt 2026-12-09T00:00:00 = 2026-12-09 09:00 KST, re-read after saving; both WP 299 and WP 302 are the only `future` posts. Live QA reminder trig_01Am8Kcx1xnFvnK3KKAv8BXR at 00:20 UTC on 12/9. Operation Santa re-read reminder trig_01Pwq54ax5a6H2fE7eGNPk4C (12/13 KST).

## 2026-12-08 12:36 UTC: Christmas Eve and Christmas Day link added to WP 302
WP 299 was public (REST `publish`, `/usps-christmas-eve-christmas-day-2026/` returned 200 logged out; live QA recorded in `editorial/qa/usps-christmas-eve-christmas-day-2026.md`), so the sentence held back by the Gate 2 rule was added: " For mail timing in the last days before Christmas, our [Christmas Eve and Christmas Day article](https://statesideexplained.com/usps-christmas-eve-christmas-day-2026/) covers what USPS has said about the holiday." at the end of the section "If you missed the recommended date".
Method: before the change, the WordPress content equalled the converter output of the pushed repository file (`content/ready/usps-letters-to-santa-operation-santa.md` at e7e12f4) minus exactly this sentence (9297 vs 9521 characters). Only `content` was updated through REST (media 301 unchanged); after saving, WordPress content equals the full converter output, status stays `future`, date 2026-12-08 19:00 site time, date_gmt 2026-12-09T00:00:00 (= 2026-12-09 09:00 KST), modified_gmt 2026-12-08T12:36:08. Editor re-check: block validity read back, link target 200. Nothing was published manually.

## Live QA (2026-12-09 00:20 UTC, WP 302)
Read-only, logged out (credentials omitted), cache-buster. Result: **published** by the scheduler (REST status `publish`, date_gmt 2026-12-09T00:00:00; modified_gmt 2026-12-08T12:36:08 is the Christmas-link edit; revisions: 00:56:41 on 12/8 and 12:36:08 on 12/8, nothing after). HTTP 200; canonical equals the post URL; one H1 ("USPS Letters to Santa: Operation Santa and North Pole Postmark"); meta description equals the front matter (143 characters); robots index, follow; no comment form; image alt 553 characters equals the front matter; PNG SHA-256 prefix a6ee13ec2a5b0085 (293840 bytes) equals the repository; internal links `/usps-christmas-eve-christmas-day-2026/` and `/usps-holiday-shipping-deadlines-2026/` return 200 (the Christmas link added on 12/8 is present; WordPress content 9521 characters = the converter output of the repository file); 6 external source links; in the feed and in the Rank Math post sitemap; 375 px: page 375, table 315, image 315, no sideways scroll (the known 13 px scroll inside the table box at 320 px was not re-tested).
Sources re-read at 00:20 UTC: https://www.uspsoperationsanta.com/ home page and /faqs (Saturday, December 5 last day to send letters, postmarked by that date; Saturday, December 12 last day to adopt, website closes at 8 p.m. ET; "Send packages before this date to be sure they arrive by December 25") and /getinvolved ("no longer accepting letters for this year's program"): unchanged from the article. Postal Bulletin 22714 cover story: North Pole Postmark greeting cards and the "official" letter from Santa steps, the November 23 to December 1, 2026 recommended window, Priority Mail Express if missed, Anchorage address: unchanged from the article. No edit needed.
