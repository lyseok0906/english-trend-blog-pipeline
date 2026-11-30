# QA: USPS Mail Theft

Article: `content/drafts/usps-mail-theft-how-to-report.md` (draft, 2026-11-30 9 PM KST slot; about 1,450 words including the image alt and sources; meta description 142 characters; alt text 799 characters; one H1; Sources included).

Stage: draft. Gate 1 (Claude) done 2026-11-30. Gate 2 round 1 = FIX on `55a3a91` (two points, applied 2026-11-30); round 2 = FIX on `eb0a078` (one more place: the "Where to report" bullet in the body said the forms depend on whether "the item" has a tracking number; now names the two forms by package with tracking vs letter mail or package without tracking; front matter date set to 2026-11-30), applied; round 3 pending. Backlog row 56.

## Gate 1 — claim groups (phrase checks in the pages, ®/™ and quotes normalized)
- S1 FAQ 000007940: 53 of 53. S2 USPIS "Mail & Package Theft": 10 of 10 (including the arrest-figure sentence, which the article does not use). S3 USPIS "Report": 8 of 8. Total 71 of 71 (62 used by the article plus the unused figure and report-page type names).
- Absence checks: S1 body has no "claim", "insur", "reimburs", "how long", "apartment", "collection box" or "investigation take" wording (so the "What the pages do not say" items are real). S2 has no "delivery instructions", "smart locker", "3 days", "30 days", "treasury" or "tracking number" (so the tips-detail and check/Treasury differences are real; the word "check" appears there only in the overdue-mail tip). S3 has no "where is my package", "where is my mail" or "tracking number" (so the tracking-number split is FAQ only).
- The article gives no amounts, prices, percentages or arrest counts. Phone numbers and web addresses are copied from the pages.
- Links: Change of Address, Smart Locker vs. Parcel Locker, Hold Mail (all public; link text equals the live titles).

## Gate 2 round 1 FIX (applied)
- Mailbox vandalism: the FAQ table has two columns. "No evidence of Mail Theft": notify local police; hold mail if needed until the box is repaired or replaced; contact the local Post Office for further assistance. "Evidence of Mail Theft": notify local police; hold mail if needed; report mail theft by the "Report Mail Theft" instructions. The article now gives each column separately (checked on the live FAQ table 2026-11-30); the Post Office line is only in the no-evidence column.
- Diagram card 3: "Package with tracking number:" for "Where is my package?" and "Letter mail or package without tracking:" for "Where is my mail?" (the FAQ says "theft of a package with a Tracking Number" and "letter mail or a package without a Tracking Number"). Body and alt already had the split. The PNG is 800 x 1616 px.

## Where the pages differ (shown in the article, not resolved)
- Tip detail: FAQ names Delivery Instructions, Smart Lockers and 3 to 30 days of Hold Mail; USPIS page does not.
- Hold for Pickup: USPIS says when shipping packages; FAQ adds ordering from merchants.
- Where to report: FAQ gives two forms split by tracking number plus mailtheft.uspis.gov; the Report page lists a Mail Theft option among other crime types.
- Steps after a theft (check, Treasury check, mailbox vandalism): FAQ only.

## Image checks
PNG 800 x 1616 px; 271295 bytes, SHA-256 prefix `7fa8543bee8a370c` (C2PA chunk removed on the device); SVG built from `mk_mt.py` with the alt text as `<title>`. The overflow script printed `[]`; the PNG was viewed. Diagram text repeats only claims in the article. Alt text equals the front matter and the body image alt.

## Not checked
Search volume; legal questions; the other USPIS pages (mail fraud, identity theft); changes to the three pages between 2026-11-30 and publication (re-read all three right before publishing); mobile/editor checks (after Gate 2).
