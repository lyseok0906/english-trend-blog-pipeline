# QA: USPS Label Broker

Article: `content/drafts/usps-label-broker-how-it-works.md` (draft, 2026-11-30; about 1,450 words in the body including sources; meta description 134 characters; alt text 976 characters; one H1; Sources included).

Stage: draft. Gate 1 (Claude) done 2026-11-30. Gate 2 round 1 = FIX on `36741ba` (three scope points, applied 2026-11-30); round 2 = FIX on `3229b6a` (diagram card read as "Label Broker for Click-N-Ship labels only"; now "For Click-N-Ship labels: ...", applied); round 3 pending. Backlog row 53.

## Gate 1 — claim groups (phrase checks in the page, ®/™ and quotes normalized)
- S2 USPS.com page: 28 of 28 phrases found. S1 FAQ: 26 of 26. Total 54 of 54.
- Absence checks: neither page has "expire", "valid for" or "valid until" (so the article says it does not say how long the ID stays valid); neither shows a "last updated" date; the USPS.com page does not mention customs forms, First-Class Mail letters or the 11-label limit (the article says the FAQ gives them and the page does not).
- The article gives no amount: the Label Delivery fee on the USPS.com page is left out; "free" is the page's own word for printing at a Post Office. Numbers used: 8 to 10 characters, 11 labels.
- The Click-N-Ship eligibility sentence follows the FAQ's later statement (the option does not appear if any label in the cart needs a customs form or is a "First-Class Mail Letter or Envelope"); the FAQ's earlier "as long as either" sentence is ambiguous and is not quoted.
- Links: package pickup (public). Click-N-Ship article (draft; slot must come first, or remove the link).

## Gate 2 round 1 FIX (applied)
- Scope of the Click-N-Ship limits: the customs-form and First-Class Mail letter or envelope limits and the 11-label limit are in the FAQ's Click-N-Ship section ("What do I need to know about using the Label Broker feature in the Click-N-Ship application?"). The article's rules section now says which rules are general (taking the label home, extra services) and which are Click-N-Ship rules; the diagram card and the alt say "for Click-N-Ship labels".
- "Most" in the diagram: the FAQ's location answer is "Most automated USPS Post Office locations have Label Broker printers"; the card and alt now say "most automated Post Offices".
- Counter vs kiosk: the section is retitled "What each page words differently" and says these are differences in detail or route, not contradictions. Counter: an associate attaches the label (FAQ: affixed at the Retail Window; USPS.com: the associate does the rest). Kiosk: you stick it on yourself (USPS.com). Neither page says a label can be printed at a Post Office and taken away.
- Validity: the FAQ text does not give a validity period for the ID (checked on the live page 2026-11-30). The FAQ's Click-N-Ship Payment Confirmation screenshot (image description) says customers have until 11:59 PM Central Time of the ship date to print the label; the article now reports this and says it does not know whether it is the validity period of the ID.
- Dates: FAQ 000006815 is dated May 28, 2026 on the page (already in the intro and Sources since `e982c45`).

## Where the pages differ (shown in the article, not resolved)
- How many Post Offices have Label Broker: "most automated" (FAQ) vs "a location that has Label Broker at the counter or a kiosk" (page).
- Counter and kiosk routes, as above (framed as two routes, not a conflict).

## Image checks
PNG 800 x 1616 px; 274132 bytes, SHA-256 prefix `2bb77a76ae794cf7` (C2PA chunk removed on the device); SVG built from `mk_lb.py`, alt text as `<title>`. The overflow script printed `[]`; the PNG was viewed. Diagram text repeats only claims in the article. Alt text equals the front matter and the body image alt.

## Not checked
Search volume; the Find USPS Locations tool itself; whether any given Post Office has Label Broker; changes to the two pages between 2026-11-30 and publication (re-read both right before publishing); the Click-N-Ship link target (check it is public); mobile/editor checks (after Gate 2).
