# QA: Baby formula and breast milk through TSA

Article: `content/drafts/baby-formula-breast-milk-tsa.md` (draft, 2026-12-02; about 1,300 words in the body including sources and the table; meta description 149 characters; alt text 760 characters; one H1; Sources included).

Stage: draft. Gate 1 (Claude) done 2026-12-02. Gate 2 pending. Written by Claude on the user's request to fill the December 4 slots; scheduling only after Gate 2 PASS.

## Gate 1 — claim groups (phrase checks in the page, 2026-12-02)
- S1 Baby Formula: 19 of 19 phrases found (one phrase failed only on a dash character and was confirmed in three shorter pieces). Absence checks: no "juice", no "pump".
- S2 Baby Food: 6 of 6. Absence checks: no "3.4", no "medically".
- S3 FAQ: 11 of 11. Absence check: no "toddler". No update date on the page.
- S4 Traveling with Children: 7 of 7. Absence checks: no "juice", no "pump". No update date on the page.
- Total 43 of 43. Page dates as stated: July 28, 2022; April 9, 2020; none; none.
- Link: `tsa-3-1-1-liquids-rule` (public, H1 equals the link text).
- No price or percentage in the article; 3.4 ounces (100 milliliters) is the only figure.
- "What the pages do not say" statements (no maximum amount, no definition of toddler drinks or reasonable quantities, nothing on airlines or other countries) were checked as absences.

## Where the pages differ (shown in the article, not resolved)
- Juice (FAQ only) versus toddler drinks (Baby Formula and Traveling with Children).
- "Reasonable quantities" (Baby Food) versus amounts over 3.4 ounces (Baby Formula).
- Pumping equipment (FAQ only).
- Page dates 2020 and 2022; two pages undated.

## Image checks
PNG 800 x 1386 px, 215226 bytes, SHA-256 prefix `749a495dc9498367` (C2PA chunk `caBX` removed on the device); SVG built from `mk_bf.py` with the alt text as `<title>`. The overflow script printed `[]`; the PNG was viewed. Diagram text repeats only claims in the article. Alt text equals the front matter and the body image alt.

## Not checked
Search volume (no Trends check); airline policies; actual checkpoint practice; changes to the four TSA pages between 2026-12-02 and publication (re-read all four right before publishing); mobile/editor checks (after Gate 2).

## Gate 2 (ChatGPT, on da017ba): HOLD — source re-read done 2026-12-02
ChatGPT's environment got 403 on the TSA pages. Claude re-opened all four pages in the built-in browser and re-checked each claim group; no change to the article was needed (details and page dates in `research/sources/baby-formula-breast-milk-tsa.md`). Status: awaiting Gate 2 re-check; no article edit, so da017ba stays the build commit if it passes.

## Gate 2 status after re-check on 4abbb87: HOLD stays
ChatGPT could read Claude's source re-read record but cannot open the TSA pages itself, so it does not record an independent Gate 2 PASS. Do not record this as a ChatGPT PASS. Not scheduled.

## Gate 2 (ChatGPT) on the excerpt file `95b70cd` versus draft `da017ba`: FIX 1 — applied 2026-12-02
Finding: the 'Ice packs, teethers and pumping equipment' section said the FAQ 'says the same' about cooling accessories, but the FAQ names formula, breast milk and juice as what is cooled, while the Baby Formula page names formula, breast milk, toddler drinks and baby/toddler food. Fixed: the sentence now gives the FAQ's own list and says the FAQ separately allows teethers. All other core claims matched the excerpts.
Limit of this review: ChatGPT compared the draft with the excerpt file Claude copied from the TSA pages on 2026-12-02. It did not open the TSA site itself, so this is not an independent read of the live pages and is not recorded as one.
Status: awaiting Gate 2 re-check on the fix commit; HOLD stays; not scheduled. After a pass: WordPress draft from the pushed commit, 375 and 320 px check, schedule for 2026-12-04 9 AM KST.
