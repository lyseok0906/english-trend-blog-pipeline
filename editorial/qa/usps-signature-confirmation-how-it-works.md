# QA: USPS Signature Confirmation

Article: `content/drafts/usps-signature-confirmation-how-it-works.md` (draft, 2026-11-30; 1,314 words in the body including sources; meta description 140 characters; alt text 896 characters; one H1; Sources included).

Stage: draft. Gate 1 (Claude) done 2026-11-30. Gate 2 FIX (on `e982c45`), fixes applied 2026-11-30; re-review pending. Backlog row 55.

## Gate 1 — claim groups (phrase checks in the page, ®/™ and quotes normalized)
- S3 USPS.com page: 7 of 7. S1 FAQ 000007319: 19 of 19. S2 FAQ 000007102: 17 of 17. Total 43 of 43.
- Absence checks: S1 has no "photo", "primary ID" or "attempt" wording (so the photo-ID and delivery-attempt differences are real); S1 and S3 have no "waive"; none of the three pages shows a "last updated" date.
- Corrected while drafting: a sentence that tied the "no record at the office of mailing" note to the tracking link was an inference and was replaced by a plain pointer to the tracking-status article.
- The article gives no amount: all three pages state fees; none appear (the article says the fee differs between retail and electronic and does not quote it).
- Links: tracking statuses, Registered Mail, Return Receipt (all public; link text equals the live titles).

## Gate 2 FIX (user relay, `e982c45`) and what changed
- Diagram "No USPS Tracking" lacked its subject. Re-read FAQ 000007319 (Oct 17, 2024): "It does not provide USPS Tracking of mail items." The USPS.com extra services page lists USPS Tracking as its own service, "available online or at your Post Office depending on the mail class," and the FAQ tells you to track the item to request the signature. The diagram, alt, lead and body now say Signature Confirmation itself does not provide USPS Tracking and that tracking may come with the mail's base service; the body adds that the USPS.com comparison table lists USPS Tracking as included for Priority Mail Express, Priority Mail, USPS Ground Advantage, Media Mail, Parcel Select Non-presort, Library Mail and Bound Printed Matter, and as available for First-Class Mail (letters and flats) and USPS Marketing Mail with a trackable extra service (re-read in the table on 2026-11-30). A follow-up Gate 2 FIX (on `90996cc`) removed the earlier sentence "The pages do not say which items carry it" because that table does list them.
- Proof of Delivery: FAQ 000007102 (Jul 12, 2023) says to follow the directions "to receive a Proof of Delivery email either with or without a delivery address." The body, diagram card 3 and alt now say so.

## Where the pages differ (shown in the article, not resolved)
- Mail classes: four listed (S1) vs any service except Marketing Mail and Adult Signature Services (S3).
- Photo ID before delivery: S3 only.
- Delivery attempts: S3 says "or when a delivery attempt was made"; S1 lists delivery date, time and location only.

## Image checks
PNG 800 x 1708 px; 305654 bytes, SHA-256 prefix `11dd048983cca284` (C2PA chunk removed on the device); SVG built from `mk_sg.py` with the alt text as `<title>`. The overflow script printed `[]`; the PNG was viewed. Diagram text repeats only claims in the article. Alt text equals the front matter and the body image alt.

## Not checked
Search volume; fees; the Adult Signature and Restricted Delivery pages; changes to the three pages between 2026-11-30 and publication (re-read all three right before publishing); mobile/editor checks (after Gate 2).
