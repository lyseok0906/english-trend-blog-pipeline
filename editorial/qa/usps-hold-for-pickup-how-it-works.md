# QA record — usps-hold-for-pickup-how-it-works

Article: `content/drafts/usps-hold-for-pickup-how-it-works.md` (draft, 2026-12-03; about 1,280 words in the body; one H1, eight H2 sections; two tables, one bulleted list).
Brief: `research/briefs/usps-hold-for-pickup-how-it-works.md`. Sources: `research/sources/usps-hold-for-pickup-how-it-works.md` (S1 USPS FAQ 000008085, May 19, 2026; S2 DMM 507 section 3.0, no date; S3 USPS FAQ 000006169, Dec 1, 2026).
Stage: **draft, Gate 1 (Claude) done 2026-12-03; revised after Gate 2 on 158a9c9 (3 FIX items) on 2026-12-03.** Gate 2 re-review (ChatGPT by the user), ready, WordPress, scheduling and publication are not done. **Search demand is unconfirmed** (9 impressions in Search Console across six "hold for pickup" phrasings, no clicks).

## Scope

What the three sources say about Hold for Pickup: who chooses it, payment methods, eligibility, notices, ID, tracking, the 5/15 and 3/5 day figures, and where the sources differ; comparison with the live Hold Mail, Redelivery and Package Intercept articles. No Click-N-Ship steps, accepted IDs (DMM 608.10.3 not read), international mail, prices.

## Gate 1 checks

| # | Claim in the draft | Source | Result |
|---|---|---|---|
| C1 | Requested by the sender at the time of mailing; held at a designated Post Office for a specified addressee or designee instead of carrier delivery | S1; S2 (3.2.1) | pass (verbatim check by script) |
| C2 | FAQ summary line quoted as a paraphrase (recipient can pick it up when requested at mailing) | S1 | pass |
| C3 | No fee for the service (FAQ); payment methods list matches S1 and S2 (3.1.1) | S1; S2 | pass |
| C4 | Eligibility at retail, with Click-N-Ship and commercial; three exclusions; combinable extra services | S1; S2 (3.2.2, 3.2.4, 3.2.5) | pass |
| C5 | Email or text notice when the destination Post Office has contact information; tracking including date and time of possession; automatic tracking notifications when the shipper gives an email or text-capable phone number | S2 (3.2.1); S1 | pass |
| C6 | Acceptable primary form of identification; DMM points to 608.10.3, not read | S1; S2 | pass (limit stated) |
| C7 | 5 days second notification and 15 days return; Priority Mail Express 3 and 5; neither page says what the days are counted from | S1; S2 | pass (absence tested) |
| C8 | S3 table row "Priority Mail Express Hold for Pickup": second/final notice "Not Applicable", 5 days after first attempt; both statements reported, not reconciled | S3 | pass |
| C9 | S3: COD held 10 days unless fewer days are designated or it includes Hold For Pickup service; Hold for Pickup pages do not separate COD | S3; S1; S2 | pass |
| C10 | Comparison table facts for Hold Mail (3 to 30 days, whole address, anyone at an eligible address) and Redelivery (after a delivery attempt and notice) | live articles' source notes | pass (checked against the published/ready posts and their source notes) |
| C11 | Package Intercept: a sender can redirect an item already in the mail to a Post Office as Hold for Pickup; separate service | Package Intercept article | pass |
| C13 | FIX a: scope. Lead, "Who chooses it", comparison table, image card 1 and alt say "in the usual case" the sender requests it at mailing; Package Intercept is a separate, fee-based, conditional route (sender or authorized representative; not guaranteed) for an item already in the mail | S1; S2; Package Intercept article | pass |
| C13b | Re-review (after 0698153): "not by the recipient" removed from the Package Intercept sentence, because an authorized representative could be the recipient; the article now says only that the pages read do not say who the representative can be | Package Intercept article | pass |
| C13c | Re-review (after 9dd563f): the sentence after the Package Intercept sentence no longer says a recipient has no way to add the service; it says the pages read describe no step for a recipient acting as recipient and do not say who can be an authorized representative (a recipient who is an authorized representative is not excluded, and no right is asserted for a plain recipient) | Package Intercept article; S1; S2 | pass |
| C14 | FIX b: day-count basis kept by source in body (How long it is held, Where the sources differ, What the pages do not say), image card 3 and alt: Hold for Pickup FAQ and DMM 507 give none; S3 gives "after first attempt" only for the Priority Mail Express Hold for Pickup row | S1; S2; S3 | pass |
| C15 | FIX c: commercial Priority Mail Express exclusions added (FAQ wording "Military Service" and "Open and Deposit"); DMM wording (213.4.2 or 213.4.3; DMM 213 4.3 Military Service, 4.4 "Open and Distribute") reported side by side, not reconciled; FAQ example of APO/FPO/DPO | S1 re-read; S2b | pass |
| C12 | Article numbers and dates: 000008085 (May 19, 2026), 000006169 (Dec 1, 2026, Article Number re-read on the live page) | S1; S3 | pass |

Mechanical: meta description 154 characters; title 79 characters; one H1; no $ or % in the body; no "should", "recommend" or "safe"; "must" appears only inside attributed source statements (checked); three internal links use the live H1 text as link text; meta description 147 characters (revised); title 79; image alt 1,045 characters, equal in front matter and body; PNG SHA-256 prefix `68968668a53a865f` (rebuilt; C2PA chunk removed after the device write, hash re-verified); "guaranteed" appears once, attributed to USPS via the Package Intercept article; 320 px display not checked yet (no WordPress draft exists).

## Gate 2 fixes (2026-12-03, commit after 158a9c9)

Fix a (scope), fix b (day-count basis by source) and fix c (commercial Priority Mail Express exclusions) applied to the draft, the image and the alt; sources S2b added. The Priority Mail Express second-notice difference (Hold for Pickup FAQ and DMM: second notification after 3 days; Second and Final Notice FAQ: "Not Applicable", 5 days after first attempt) is still shown side by side without a decision. Demand still unconfirmed (not a reason to block, per Gate 2). Not scheduled.

## Notes for Gate 2

1. Demand is unconfirmed; if the topic looks too narrow, the 3 PM slot can stay open.
2. Overlap: the Redelivery article's table also gives 15-day and 5-day hold figures (for other services). The new article states the Hold for Pickup periods only and links out.
3. The Redelivery article cites the Second and Final Notice FAQ as dated April 7, 2026; the live page now shows Dec 1, 2026. Not changed here; a refresh of that published article needs approval.
4. ChatGPT may not be able to open USPS pages; review against the verbatim excerpts in the source notes, and record that limit.

## Stage update 2026-12-04

Gate 2 PASS on `bc50725`. WP post 241 built from it, 375/320 px checked (320 px: the comparison table scrolls 6 px inside its box), scheduled 2026-12-05 3 PM KST, live QA registered. Demand unconfirmed.

