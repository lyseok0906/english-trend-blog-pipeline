# QA: USPS Self-Service Kiosks: What You Can Do and How to Find One

- Status: draft; independent Claude review done 2026-11-30 on `de05919` (fixes applied, see below); re-review of the fixes pending. Not on WordPress.
- Sources read: November 30, 2026; see `research/sources/usps-self-service-kiosk-how-it-works.md`.
- Author factual check: reviewed Kiosk FAQ functions and locator; Label Broker participating-kiosk workflow; tracking-number FAQ receipt and limits.
- English/SEO author check: one focus keyword, direct lead, descriptive headings, no fee numbers, source dates in body.
- Search demand: not measured; no Google Trends claim is made.
- Image: SVG and PNG generated from source-linked summaries; author visually inspected the rendered PNG; no text clipping observed.
- Before publication: independent review; re-read USPS sources; verify internal links and WP rendering; check scheduled time and status.
- Special review points: Label Broker link is scheduled for December 1 and must resolve before publishing; avoid implying all kiosks offer all services.

## Claim-by-claim source mapping
- Listed kiosk tasks, locator search: FAQ 000007104, customer information.
- Label Broker store/CNS ID, participating kiosk, scan/ID, attachment and drop-off: USPS Label Broker page, kiosk steps.
- Receipt, examples without tracking, recovery limits: FAQ 000007829, first paragraph and receipt table.
- Limitation: kiosk availability and location hours are not established by these sources; reader should check the particular location.
- Internal links: Label Broker is scheduled, not yet public; verify before publishing or remove. Tracking guide expected public; recheck HTTP status.

## Independent Claude review (2026-11-30, on `de05919`)
Sources re-read in the browser: FAQ 000007104 (dated May 21, 2026 on the page), USPS.com Label Broker page (no update date shown), FAQ 000007829 (dated May 19, 2026 on the page). All kiosk functions, locator steps, Label Broker kiosk steps (scan QR code or enter the 8-10 character ID, stick the label on, drop-off area, ask a Retail Associate) and the tracking-number FAQ statements (printed Self-Service Kiosk receipt listed; postcards and First-Class Mail letters without extra services have none; lost numbers cannot be recovered by Post Offices or Care Center agents) match the pages. Fixes applied:
- The "separate locator for Label Broker kiosks" link pointed at the generic locator; it now uses the USPS.com Label Broker kiosk locator link (`filters=LBROSSK`). The general locator link now uses the kiosk link that the FAQ itself uses (`locationType=SSK`).
- Source dates were missing from the intro and Sources; added (FAQ 000007104 May 21, 2026; FAQ 000007829 May 19, 2026; Label Broker page no date). The Sources list was in markdown-link form, which the WordPress converter would render wrongly; it is now the house form (title, date, bare URL).
- "renew or pay for a PO Box renewal" reworded to the FAQ's "renew and pay PO Box renewal fees".
- The diagram footer said "verify before publication" (an internal note) and the PNG was 1000 px wide with Inkscape metadata; rebuilt at 800 px in the blog's diagram style without the note. PNG 800 x 1432 px; SHA-256 prefix `00491a077d875a0f`; alt text unchanged and equal to the body alt.
- Still to do before scheduling: re-read the three sources, check that the Label Broker article (scheduled 12/1 3 PM KST) is public and its link opens, WP draft, editor and 375/320 px checks.
