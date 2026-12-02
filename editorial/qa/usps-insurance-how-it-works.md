# QA: USPS insurance

Article: `content/drafts/usps-insurance-how-it-works.md` (draft, 2026-12-02; about 1,370 words in the body including sources and the table; meta description 157 characters; alt text 589 characters; one H1; Sources included).

Stage: draft. Gate 1 (Claude) done 2026-12-02. Gate 2 pending. Written by Claude on the user's request to fill the December 4 slots; scheduling only after Gate 2 PASS.

## Gate 1 — claim groups (phrase checks in the page, 2026-12-02)
- S1 USPS.com Insurance & Extra Services: 17 of 17 phrases found, including the comparison chart rows and footnote 1. No update date on the page.
- S2 DMM 503 part 4.0: 25 of 25 phrases found (one phrase failed only because the page says "the mailpiece presented for insurance"; confirmed with the full sentence). Absence check: part 4.0 does not mention Registered Mail.
- Total 42 of 42.
- Dollar figures in the article are coverage limits ($100, $500, $5,000, $50,000), not prices or fees. No fee amount and no percentage appear. One fee figure on the USPS.com page was deliberately left out.
- Wording checks after Gate 1 self-review: "Not listed as included" for the chart's available services; "meeting any situation specified in section 609.4.3" follows the DMM; "eligible for indemnity" follows the DMM.
- Links: `usps-priority-mail-vs-ground-advantage`, `usps-registered-mail-how-it-works`, `usps-claim-how-it-works` (all public, H1 equals the link text).
- The Claims article says lost-item claims can be filed no sooner than 7 or 15 days after mailing; this article gives only the 60-day outer limit that USPS.com states and points to the Claims article for the windows by service.

## Where the sources differ (shown in the article, not resolved)
- Barcode wording (USPS.com versus DMM 4.2).
- $50,000 appears only on USPS.com and only for Registered Mail; DMM part 4.0 gives $5,000.
- Neither source shows an overall update date.

## Image checks
PNG 800 x 1386 px, 207357 bytes, SHA-256 prefix `3ac1d26661f38285` (C2PA chunk `caBX` removed on the device); SVG built from `mk_ins.py` with the alt text as `<title>`. The overflow script printed `[]`; the PNG was viewed. Diagram text repeats only claims in the article. Alt text equals the front matter and the body image alt.

## Not checked
Search volume (no Trends check); DMM sections 503.3 (Registered Mail), 609 (claims) and Notice 123 (fees); international insurance; changes to the two sources between 2026-12-02 and publication (re-read both right before publishing); mobile/editor checks (after Gate 2).

## Gate 2 (ChatGPT, on da017ba): FIX — applied 2026-12-02
Finding: the $500 signature record has a returns-products exclusion (DMM 503 4.3.1), and APO/FPO/DPO items over $500 get signature service only with a hardcopy return receipt (1.4.2 footnote 3). Both confirmed directly in the DMM page.
Changes: body paragraph "When the item is insured for more than $500" rewritten; image step 2 now says eligibility limits apply to some products and items; image step 4 now says "except for returns products. Some destinations have extra conditions"; image footer cites DMM 503 (1.4, 4.0); alt text and front matter updated (723 characters); "does not define returns products" added to the not-said section. New PNG SHA-256 prefix `7fd9a4f5bbc08700` (C2PA stripped), SVG metadata stripped, overflow script printed `[]`, PNG viewed.
Status: awaiting Gate 2 re-check on the fix commit. Schedule only from the fix commit.

## Gate 2 re-check on 4abbb87: image/alt FIX applied 2026-12-02
ChatGPT: image card 4 and the alt text made 'except for returns products' look like it applied to both the delivery scan and the signature record. DMM 4.3.1: the delivery scan includes returns products meeting 505; the signature record excludes returns products. Card 4 and the alt (front matter and body image, 768 characters) now state the two separately. New PNG SHA-256 prefix `0c66c349b8d686da`; overflow script `[]`; PNG viewed; C2PA stripped from PNG and SVG. Awaiting Gate 2 re-check on the new commit.
