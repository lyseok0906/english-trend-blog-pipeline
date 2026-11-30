# QA: USPS Postage Adjustments: How Automated Package Verification Works

- Status: draft; independent Claude review done 2026-11-30 on `de05919` (fixes applied, see below); re-review of the fixes pending. Not on WordPress.
- Sources read: November 30, 2026; see `research/sources/usps-postage-adjustment-apv-how-it-works.md`.
- Author factual check: reviewed APV applicability and mismatch examples; notifications and dispute form; 60-day window and response estimates; manual postage-due distinction.
- English/SEO author check: one focus keyword, direct lead, descriptive headings, no fee numbers, source dates in body.
- Search demand: not measured; no Google Trends claim is made.
- Image: SVG and PNG generated from source-linked summaries; author visually inspected the rendered PNG; no text clipping observed.
- Before publication: independent review; re-read USPS sources; verify internal links and WP rendering; check scheduled time and status.
- Special review points: 60-day filing window comes from USPS.com, not the FAQ dispute section; response time is not refund time; APV and manual postage due are separate.

## Claim-by-claim source mapping
- Certain CNS/PC Postage labels, discrepancy examples, notification, dispute form and inputs: FAQ 000007268, APV and dispute sections.
- Under/overpayment, platform examples, 60-day filing window and response estimate: USPS Postage Verification, About APV.
- Manual postage due and local Post Office contact: FAQ 000006175, Postage Due section; USPS Postage Verification clarifies APV does not catch every item.
- Estimate is not refund timing; no specific charge amount or universal APV coverage is asserted.
- Internal links: Click-N-Ship and Free Boxes previously reported public; recheck HTTP status before publishing.

## Independent Claude review (2026-11-30, on `de05919`)
Sources re-read in the browser: FAQ 000007268 (dated May 6, 2026 on the page), USPS.com Postage Verification page (no update date shown), FAQ 000006175 (dated May 19, 2026 on the page). Confirmed: APV covers certain packages with Click-N-Ship and PC Postage labels (Endicia, Stamps.com, Pitney Bowes, eBay, PayPal, EasyPost named); credits or debits go through the platform; notices by email from the vendor or on login; mismatch examples (weight, dimensions, zone, service versus packaging); dispute form at apvdisputes.usps.com with the listed inputs; 60 days appears only on the USPS.com page and not in the FAQ dispute section; most responses 2-5 business days and at most 15 (stated in both); not every improperly paid item is caught by APV and some may be processed manually for postage due; FAQ 000006175 says mail without proper postage may be returned, held awaiting postage payment or delivered, with postage due paid per the local Post Office. Fixes applied:
- The lead's last sentence ("A notice does not by itself establish that every package is subject to APV") had no clear meaning; replaced with "USPS describes this for certain online-label packages, not for every mailpiece."
- Source dates were missing; added (FAQ 000007268 May 6, 2026; FAQ 000006175 May 19, 2026; Postage Verification page no date). The Sources list is now in the house form (title, date, bare URL) because the WordPress converter does not render markdown links in that list.
- The vague "the FAQ gives additional formatting guidance" now states what the FAQ says: the ID is 15 digits, may begin with up to five zeroes, and the zeroes should not be entered.
- "mail with insufficient postage may be returned, held or delivered postage due" now follows the FAQ's wording ("without proper postage ... held awaiting postage payment").
- Diagram: footer "verify before publication" removed and the PNG rebuilt at 800 px without Inkscape metadata. PNG 800 x 1386 px; SHA-256 prefix `2564e42ef43a94da`; alt text unchanged and equal to the body alt.
- Still to do before scheduling: re-read the three sources, check that Click-N-Ship and free shipping supplies links open, WP draft, editor and 375/320 px checks.
