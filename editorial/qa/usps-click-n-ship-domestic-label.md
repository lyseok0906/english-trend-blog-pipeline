# QA: USPS Click-N-Ship domestic labels

Article: `content/drafts/usps-click-n-ship-domestic-label.md` (draft, rewritten 2026-11-30 from the bundle draft `344cadf`; 1,791 words in the body including sources; meta description 136 characters; alt text 740 characters; one H1; Sources included).

Stage: draft. Gate 1 (Claude) done 2026-11-30. Gate 2 pending. Backlog row 51.

## Gate 1 — claim groups (phrase checks in the page, ®/™ and quotes normalized)
- S1 (FAQ 000007274): 32 of 32 phrases found.
- S2 (FAQ 000007500): 64 of 64 phrases found. Absence checks: "six (6) months" is not on S2 (so the Shipping History row is a real difference); S2 does not say personal accounts can create return labels (only "Business Shippers"); no "Last updated/modified" date on S1 or S2.
- S3 (USPS.com page): 7 of 7 phrases found; no update date.
- Total 103 of 103.
- Corrections against the bundle draft (2026-11-30): the old text said a stale label "may cause the package to be returned"; the sources say a label with a stale shipping date "may be returned to you", so the article now uses the sources' wording. Pickup was described as unconditional; it now says free pickup with restrictions (S3 footnote). The bundle draft's "Post Office printing ... check the location's capabilities" line was replaced by what the pages say (emailed list of suggested Post Offices). "Plain white paper is acceptable; self-adhesive labels are another option" was split into the real S1 vs S2 difference.
- Amounts: none (no price, Label Delivery fee, discount claim or insurance amount). Time facts used: 30 days, 60 days, 11:59 pm CST ship-date deadline, 4 x 6 inches, 600 DPI, 8 to 10 characters (Label Broker ID).
- Link text matches the live titles of `usps-refund-how-it-works`, `usps-package-pickup-how-it-works` and `usps-free-shipping-supplies-how-it-works` (all public). No link to a not-yet-public post.

## Where the pages differ (shown in the article, not resolved)
- Paper: S1 "only white paper, or buy self-adhesive labels"; S2 "self-adhesive recommended, plain white acceptable".
- Shipping History: S1 "going back as far as six months"; S2 "a record of all labels purchased" with no limit.
- Return labels: S3 "print them for free, charged once used" (no account type); S2 "Business Shippers".
- Services: S3 names three; S2 lists more.

## Image checks
PNG 800 x 1616 px, 264572 bytes, SHA-256 prefix `da865be45ab04d4d`, rendered with Playwright (no C2PA block in the scratch copy); SVG built from `mk_cns.py` with the alt text as `<title>`. The overflow script printed `[]`; the PNG was viewed. Diagram text repeats only claims in the article. Alt text (740 characters) equals the front matter and the body image alt.

## Not checked
Search volume; the Click-N-Ship user-guide PDFs; the Label Broker FAQ; stock, feature and wording changes between 2026-11-30 and publication (re-read all three pages right before publishing); mobile/editor checks and link availability (after Gate 2).
