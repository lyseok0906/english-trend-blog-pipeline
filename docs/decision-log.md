# Decision Log

Dated record of decisions about how this blog is run, and why. Append new entries at the
bottom; do not rewrite past entries. If a decision is reversed, add a new entry that says
so and references the original date.

This log covers the English trends blog only. Decisions about the Excel blog or the
Korean economic blog belong in their own repositories.

---

## 2026-09-28 — Editorial operating baseline established

**Context.** The repository existed with an initial commit
(`10eccf1 chore: initialize English trends blog pipeline`) but no operating rules,
documentation, or folder structure. Before any article work begins, the operating model
needed to be fixed in writing so that three parties — Cowork, ChatGPT, and the user —
work from the same rules.

**Decisions.**

1. GitHub `main` is the single source of truth for this project.
2. Cowork researches, drafts, updates QA documents, and creates local commits. It is the
   only writer in this repository.
3. ChatGPT provides editorial direction, SEO / search-intent review, and US-English QA,
   and does not overwrite repository files. This is an operating rule chosen to avoid
   version conflicts between two assistants, not a tooling limitation.
4. The user reviews changes and performs the final `git push`.
5. No WordPress publishing or other public release without explicit human approval for
   the specific article. Blanket project approval does not substitute.
6. Every article follows a fixed sequence: topic brief → evidence / source review →
   draft → factual QA → English + SEO QA → ready → publish approval. Each stage has a
   required artifact and no stage is skipped or reordered.
7. The Excel blog (`excel-data-cleanup-pipeline`) and the Korean economic blog
   (`economic-blog-pipeline`) stay completely separate from this project.

**Written in this round.** `README.md`, `AGENTS.md`, `docs/operating-model.md`,
`docs/content-backlog.md`, `docs/decision-log.md`, `config/editorial-policy.md`, the
`content/` `research/` `editorial/` `assets/` subfolders with `.gitkeep`, and `.gitignore`.

**Deliberately not done.** No article draft was created, and nothing was pushed. Both
were out of scope for this round.

**Open items.**

- The topic selection framework for the first English trend article is not yet agreed.
  `docs/content-backlog.md` is intentionally empty until it is.
- Platform for this blog (WordPress or other) is not decided in this repository yet.

---

## 2026-09-28 — Conditional niche decision recorded, 14-day proof gate created

**Context.** With the operating baseline in place, the next question was the blog's actual
subject area. "Trends" is a format, not a niche, so no topic backlog could be built until a
vertical existed. Rather than confirm a vertical on the strength of an argument, the user
required a proof gate first.

**Decisions.**

1. **Candidate vertical: workflow automation for small teams.** Recorded as conditional, not
   confirmed. See `docs/niche-decision.md`.
2. **Trend handling: hook only.** A trend supplies the title and the opening; the body is
   evergreen problem-solving that still gets searched months later.
3. **n8n is a first-tool pilot, not the site identity.** The domain, site name and category
   structure carry no tool name, and no single-tool affiliate program is joined.
4. **Company, development and QA material are out of scope** for this blog — including
   anonymized or generalized work-derived cases. Positioning toward QA or operations teams is
   also out of scope and was removed from the niche documents.
5. **Local tool folders are not evidence of operator expertise.** An earlier revision of the
   niche comparison inferred expertise from installed tool folders; that reasoning is
   withdrawn. Capability is established only by reproduced evidence.
6. **External AI Overviews CTR figures are directional reference only,** not grounds for a
   niche decision. The −89% news figure in particular is one publisher's self-reported number
   relayed through secondary coverage. The basis for this blog's direction is this project's
   own measured history.
7. **A 14-day proof gate must pass before any backlog work.** Three reproducible workflows
   (webhook → normalization → output; scheduled check → change detection → notification;
   failure handling / retry / diagnosis), each with screenshots, sanitized exported JSON, a
   real failure case, and a verified fix. Run locally with no production credentials and
   synthetic data only. See `docs/proof-gate-n8n.md`.
8. **GO requires three pass/fail tests**, so that "can reproduce, explain and diagnose
   independently" is falsifiable: T1 unaided rebuild within 40 minutes; T2 explanation **in
   Korean** with three unscripted follow-up questions per workflow and zero technical errors;
   T3 diagnosis of a pre-broken workflow from the error message alone within 30 minutes. All
   three must pass. Extensions are not automatic.
9. **Prohibited until the gate passes:** article writing, publishing, affiliate enrollment,
   niche confirmation, backlog entries, scope changes to `README.md` or
   `docs/operating-model.md`, domain purchase, site creation.

**Revisions applied in this round at the user's direction.** The candidate vertical was
renamed from "workflow automation for QA and operations teams" to "workflow automation for
small teams"; QA and operations-team positioning was removed from the niche documents; T2 was
changed from an English-writing test to a Korean technical-explanation test, and its
unverifiable "not LLM-generated" requirement was dropped.

**Written in this round.** `docs/niche-decision.md`, `docs/proof-gate-n8n.md`, and this entry.

**Deliberately not done.** No article or brief was written. `README.md`,
`docs/operating-model.md` and `docs/content-backlog.md` were not changed. Nothing was pushed.

**Open items.**

- **A NO-GO result has no successor vertical.** The former fallback (a QA automation vertical
  based on Playwright / Android testing evidence) is void under decision 4. Left as a user
  decision.
- **The technical-depth boundary is undefined.** Decision 4 excludes development material
  while the candidate vertical still involves technical mechanics. Where the line falls needs
  to be stated before the first topic brief.

---

## 2026-09-28 — Correction: document scope cleanup

Correction entry. Earlier entries are left as written.

Cross-project references were removed from active policy and proof-gate documents.
Hidden-discovery wording was removed from W1 because the cases are intentionally disclosed.

**Files affected.** `docs/niche-decision.md`, `docs/proof-gate-n8n.md`.

**W1 is judged on three things**, recorded here so the criterion is unambiguous:

1. Whether the difference between `null`, an empty string and a non-breaking space is
   explained and handled from actual run results.
2. Whether the required-field validation step was built by the operator and the invalid path
   proven — a missing field does not fail an execution on its own.
3. Whether results that contradicted expectations are recorded rather than quietly fixed.

Detection of an undisclosed defect is measured by T3, which is sealed, and is not duplicated
in W1.

---

## 2026-10-06 — Direction change: n8n proof gate stopped, initial 4-week pilot scope adopted

Earlier entries are left as written.

**Context.** The 2026-09-28 conditional niche (workflow automation for small teams) depended
on a 14-day proof gate that was recorded as `NOT STARTED` and never returned a result. The
user then moved to a different direction, tested it with one unpublished trial article
(Meta Muse; see `docs/blog-c-trial1-record.md`), answered "no" to writing similar posts, and
confirmed the reason: the single AI-agent topic did not match their interest or their
original idea of covering several light keywords. That answer did not judge whether the
blog's operating method itself fits. Lane comparisons followed (`docs/blog-c-lanes-planning.md`
and further lane research kept outside this repository).

**Decisions.**

1. **The n8n / workflow-automation direction is stopped.** The proof gate is not started or
   resumed. `docs/niche-decision.md` and `docs/proof-gate-n8n.md` are marked
   `SUPERSEDED / STOPPED` and kept as history. The "prohibited until the gate passes" list
   (decision 9 of the 2026-09-28 niche entry) no longer applies as a gate condition.
2. **Initial pilot scope: three lanes**, each marked "want to continue" by the user:
   US dates, seasons and holidays; airport security rules; postal service and stamps. The
   user's confirmation rule (at least two different lanes marked "want to continue") is met.
3. **Site promise: "Everyday U.S. Questions, Explained Simply."**
4. **Pilot design: first 4 weeks, target 12 posts, 3 posts per week, daylight saving time
   first** (it ends November 1, 2026). Sustainability of this pace for this lane combination
   is not verified; it is evaluated after the 4 weeks, and no 12-week plan is made before
   then.
5. **This is not a permanent niche confirmation.** The active standard is
   `docs/blog-c-site-structure.md`, with status `ACTIVE — initial 4-week pilot scope`.
6. **Rule-type posts (airport security, postal) must be re-checked against the official page
   right before drafting and again right before publishing.** If the page cannot be opened,
   the post is not published.
7. **Excluded from the initial scope:** K-pop (copyright and publicity-rights dependence, an
   operating criterion and not a legal finding), viral video memes (failed source and image
   verification), weather-alert terms (definitions tie directly to immediate safety actions),
   and health, investment, legal and election-procedure topics.

**Written in this round.** `docs/blog-c-site-structure.md` (new), status banners on
`docs/niche-decision.md` and `docs/proof-gate-n8n.md`, the placeholder row in
`docs/content-backlog.md`, one row in the `README.md` Documents table, and this entry.

**Deliberately not done.** No topic brief, source note or article was written. Nothing was
pushed. `docs/operating-model.md`, `config/editorial-policy.md` and `AGENTS.md` were not
changed. The n8n installation and the `_proofgate-n8n` folder outside this repository were
not touched.

**Open items.**

- Twelve posts need twelve topics; five candidates exist (daylight saving end, first day of
  winter, Thanksgiving, the TSA 3-1-1 liquids rule, the Forever stamp). Seven more must pass
  the entry conditions in `docs/content-backlog.md`.
- `README.md` and `docs/operating-model.md` still call this an English "trends" blog. The
  pilot lanes explain rules, dates and how things work rather than cover trends. The wording
  is deliberately left for the user to decide after the pilot evaluation.

## 2026-10-07 — Publishing platform and site set up

**Decision (user).** The blog is published on its own WordPress site, separate from the Excel
blog: brand **Stateside Explained**, domain `statesideexplained.com`, hosted on the user's
existing Hostinger plan (second site), tagline "Everyday U.S. Questions, Explained Simply".
This replaces the earlier entry "platform for this blog is not decided".

**State on 2026-10-07 (checked from the public site and from the admin, logged in by the user).**

- HTTPS works; permalinks are "Post name"; time zone America/New_York; search engines are
  not discouraged (`index, follow`).
- Sample post moved to the trash; theme footer placeholder links removed; footer credit
  changed to "© 2026 Stateside Explained".
- Plugins added: Rank Math SEO (setup wizard done, account/Google connection skipped) and
  Wordfence Security (license registration not done). Hostinger plugins and LiteSpeed Cache
  were already present.
- About and Privacy Policy exist as drafts only. The Privacy Policy states only what was
  confirmed; it contains no retention periods and no contact email.
- `sitemap_index.xml` returned 404 while the site had no published content; re-check after the
  first post is published.
- No article is published yet. Publishing stays the user's step, per article.

**Not done.** No post was published. Credentials are not recorded in this repository.

## 2026-10-07 — TSA 3-1-1 liquids rule: draft written, Gate 1 passed

**Context.** The first post (daylight saving time) is published and live QA passed. The user told Claude to start research and drafting for the second post, the TSA liquids rule.

**What was done.**

1. Both TSA pages were opened in the built-in browser and the whole text of each was read (the earlier 403 problem applied only to the summarizing reader). Verbatim wording is in `research/sources/tsa-3-1-1-liquids-rule.md`.
2. The draft is `content/drafts/tsa-3-1-1-liquids-rule.md`. Title shortened to 50 characters (a question mark was added to the second question after the user's review on 2026-10-07) (the first post's title was flagged at 83 characters in review). The article uses TSA's wording that separating the liquids bag from the carry-on "facilitates the screening process" and does not add a "must remove" rule, because the page does not state one. It states no claim about whether the rule is new or changed.
3. Own flowchart, no photos (`assets/raw/` and `assets/optimized/`).
4. Gate 1 (factual QA) passed, claim by claim, in `editorial/qa/tsa-3-1-1-liquids-rule.md`.

**Not decided / not done.** Gate 2 (ChatGPT, by commit SHA) has not run. Publish approval has not been requested. A fresh read of both TSA pages is required right before approval; if a page cannot be opened, the article is not published. Medications are excluded from this article.

## 2026-10-07 — TSA 3-1-1 liquids rule: Gate 2 passed

ChatGPT reviewed commit `6db909d`: text and SEO passed; two diagram wordings were fixed in `df5d08c` (the "alarms" line now names liquids, aerosols, gels, creams and pastes; the duty-free line now says original receipt and a purchase within 48 hours). ChatGPT checked the new diagram on `df5d08c` and passed Gate 2. Claude re-read both TSA pages the same day; nothing changed. The article stays in `content/drafts/` until the user approves moving it to `ready`; publishing is a separate approval.

## 2026-10-07 — TSA 3-1-1 liquids rule: approved to move to ready

The user approved moving `tsa-3-1-1-liquids-rule` to `content/ready/` for this article only. Front matter set to `status: ready`; backlog stage `ready`. Publishing remains the user's separate step after the WordPress draft and preview. The user also allowed the Forever stamp source check and brief work to run in parallel.

## 2026-10-07 — Forever stamp: USPS sources re-read in a browser

Claude read S1–S4 in the built-in browser and recorded the wording in `research/sources/forever-stamp-how-it-works.md`. Findings: the S1 validity sentence is only in the page's meta description, so the article takes "remains valid" from the S2 store page's visible text; S3 price list (effective Oct 4, 2026) matches S2's price but has no Forever line; S4 says Global Forever never expires and does not say whether a regular Forever stamp works abroad. The brief was updated (re-check done by Claude, not the user). No price numbers go into article text. Next: draft, Gate 1, Gate 2 (ChatGPT), mandatory USPS re-check before approval.

## 2026-10-07 — Forever stamp: draft written, Gate 1 done

Claude drafted `content/drafts/forever-stamp-how-it-works.md` (about 700 words including front matter and sources) with its own flowchart (no stamp art, no USPS logo). The title was shortened to "How Does a Forever Stamp Work? What It Covers and Doesn't" (57 characters) from the 64-character working title, so it is less likely to be cut off in search results. No price number is in the text. Gate 1 (18 claims) is in `editorial/qa/forever-stamp-how-it-works.md`; one open wording point (C13, "separate stamp") is flagged for Gate 2. Next: Gate 2 by ChatGPT, then the mandatory USPS re-check before the user approves the move to `ready`.

## 2026-10-07 — Forever stamp: Gate 2 passed

ChatGPT reviewed commit `e0aee2b`: title kept (57 characters); body, meta description, structure and diagram readability passed. One fix in three places: the word "separate" (USPS does not use it) was removed from the body, the diagram and the alt text, leaving "the Global Forever stamp". Fixed and recorded; Gate 2 counts as PASS. The article stays in `content/drafts/`. Before the user approves the move to `ready`, Claude re-reads the four USPS pages (mandatory re-check).

## 2026-10-07 — Forever stamp: approved to move to ready

Claude re-read all four USPS pages in the browser first; nothing differed. The user then approved moving `forever-stamp-how-it-works` to `content/ready/` for this article only. Front matter set to `status: ready`; backlog stage `ready`. Publishing order set by the user: (1) the user previews and publishes the TSA article, (2) the user sends the live URL and Claude runs live QA, (3) Claude uploads the Forever stamp article as a WordPress draft, (4) the user previews and publishes it.

## 2026-10-07 — TSA 3-1-1 liquids rule: published and live QA passed

Claude created the WordPress draft (post 19) through the already logged-in browser: title, slug, new category "Airport security rules", diagram with alt text, Rank Math meta description and focus keyword. The user previewed and published it at https://statesideexplained.com/tsa-3-1-1-liquids-rule/. Live QA by Claude passed (body text identical to the repository file; meta, canonical, category, sitemap, feed and home all correct; both TSA source pages open and still carry the checked wording). Moved to `content/published/`. Next: Forever stamp article goes to WordPress as a draft; the user previews and publishes.

## 2026-10-07 — Forever stamp: WordPress draft created

After the TSA live QA, Claude uploaded `forever-stamp-how-it-works` as a WordPress draft (post 22): new category "Postal service and stamps", diagram with alt text, Rank Math meta description and focus keyword. Body text matches the repository file exactly. Not published; the user previews and publishes.

## 2026-10-07 — Forever stamp: published and live QA passed

The user previewed and published the Forever stamp article at https://statesideexplained.com/forever-stamp-how-it-works/. Live QA by Claude passed (body text identical to the repository file; meta, canonical, category, sitemap, feed and home correct). Moved to `content/published/`. Week 1 now has three published articles (daylight saving time, TSA liquids rule, Forever stamp). One non-blocking note: Rank Math's structured data shows `&#039;` for apostrophes in titles (this article and the TSA article).

## 2026-10-07 — Nine briefs written, all three lanes

The user allowed research and briefs only (no drafts, no WordPress, no publishing) for the remaining topics, keeping all three lanes: 12 target minus 3 published minus 2 existing candidates (winter start, Thanksgiving) leaves 7 new, so 9 briefs in total. Briefs in `research/briefs/`: lane 1 first-day-of-winter-2026, thanksgiving-2026-date, federal-holiday-weekend-observed; lane 2 real-id-to-fly-what-tsa-accepts, tsa-thanksgiving-food-carry-on, tsa-precheck-what-it-changes; lane 3 usps-hold-mail-how-it-works, usps-mail-forwarding-how-long, usps-post-office-thanksgiving. If all are written, the lanes finish 4:4:4. Each brief has a candidate card (official sources, photo-free diagram, search-question clarity, changing information, re-check condition) and the official wording read in a real browser on 2026-10-07. Search demand was NOT measured: the autocomplete tool returned results for an unrelated query and was discarded; web search gave only title-level competition (mostly third-party pages). Timing flags: the TSA food and USPS Thanksgiving articles are best written in mid-November, after TSA/USPS publish their 2026 holiday notices, which falls after the 4-week window (ends about Nov 2). Backlog rows 4–12 are at stage `brief`. Reserve ideas not researched: TSA shoe policy, USPS service comparison. Open questions are listed at the end of each brief and in the report to the user.

## 2026-10-07 — User decisions on the nine briefs; two replacement briefs; counts separated by stage

The user decided: (1) the REAL ID article leaves out the ConfirmID fee (not core to the question; a changing price adds re-check work); (2) the Thanksgiving date article goes ahead with the angle "how the date is set"; (3) the July 2026 USPS example is used only in a USPS operations article, only as a case attributed to USPS's own notice, and never as if OPM's substitute-day rule governed USPS, so it was removed from the federal-holiday brief; (4) the TSA Thanksgiving food and USPS Thanksgiving articles wait until mid-November, after the 2026 notices, and are not part of the 4-week pilot's 12 posts; two replacements were to be researched.

Replacements: lane 2 gets `power-bank-on-a-plane-tsa-faa` (two TSA pages and the FAA PackSafe page, updated Oct 2, 2026) and lane 3 gets `usps-informed-delivery-how-it-works` (USPS FAQ dated Sep 30, 2026, plus the usps.com page). The TSA shoe policy was checked and not briefed: its only source for the standard lane is the July 8, 2025 TSA/DHS release, while TSA's own evergreen pages read on 2026-10-07 still say only PreCheck travelers need not remove shoes (Steel Toe Boots, updated May 26, 2022; Laptops, July 15, 2026), so it is kept as a reserve idea (backlog row 15). New titles avoid apostrophes because of the `&#039;` structured-data issue.

Counting rule (user request): the backlog now has a "Count by stage" table and a "Pilot 12" column. Only the `published` row counts as articles on the live site (3 today); briefs, drafts, ready items, deferred items and ideas are tracked separately, and the pilot result is read from the published count only. Pilot plan: 3 published + 9 briefs = 12, four per lane. Search demand is still not measured for any brief.

## 2026-10-07 — User decisions on the replacements; first-day-of-winter-2026 drafted, Gate 1 done

The user approved the power-bank article as the lane 2 replacement (keep the mandatory pre-publish re-check) and told Claude to include the "why did I get a sign-up letter" explanation in the Informed Delivery article only if the USPS FAQ clearly confirms the process, as one short subheading; otherwise leave it out. The user recommended the next drafting order, one per lane: (1) first day of winter, (2) power banks, (3) Informed Delivery after extra FAQ reading. The user pushed `fbf065d`.

Claude re-read USNO and NOAA in the browser, wrote `research/sources/first-day-of-winter-2026.md`, drafted `content/drafts/first-day-of-winter-2026.md` (about 600 words, title 52 characters, meta description 152 characters), made its own diagram and recorded Gate 1 (21 claims, all pass) in `editorial/qa/first-day-of-winter-2026.md`. Two corrections to the brief: NOAA's visible update date is March 10, 2023 (the metadata dates differ), and the time-zone list is six zones from USNO's own selector instead of three. Next: Gate 2 by ChatGPT, then a recommended source re-check before the user approves the move to `ready`. Not on WordPress.

## 2026-10-07 — power-bank-on-a-plane-tsa-faa drafted, Gate 1 done

Claude wrote `research/sources/power-bank-on-a-plane-tsa-faa.md`, drafted `content/drafts/power-bank-on-a-plane-tsa-faa.md` (about 700 words; title 56 characters, shortened from the brief's 63-character proposal; meta description 149 characters), made its own decision diagram and recorded Gate 1 (21 claims, all pass) in `editorial/qa/power-bank-on-a-plane-tsa-faa.md`. The three pages (two TSA, one FAA) were re-read in the browser after the draft and 29 phrases and numbers were tested against them. The article attributes the 100 Wh limit to the FAA because TSA's "Power Banks" page does not state it. It links once to the published TSA 3-1-1 article. Next: Gate 2 by ChatGPT; the pre-approval re-check of all three pages stays mandatory. Not on WordPress.

## 2026-10-07 — usps-informed-delivery-how-it-works drafted, Gate 1 done; the sign-up-letter section is in

Before drafting, Claude read the USPS FAQ sections that the brief had listed as unread (Welcome Letter, Dashboard, Daily Digest and issues, Privacy & Security, Missing Mail). The FAQ confirms the "why did I get a letter" process twice, so the user's condition was met and the draft has one short subheading for it, repeating only USPS's statements and not printing the USPS web address. Claude wrote `research/sources/usps-informed-delivery-how-it-works.md`, drafted `content/drafts/usps-informed-delivery-how-it-works.md` (about 840 words; title 58 characters, no apostrophe; meta description 151 characters), made its own flow diagram and recorded Gate 1 (24 claims, all pass) in `editorial/qa/usps-informed-delivery-how-it-works.md`. 41 phrases were tested against the two USPS pages after drafting. Not read and not described: the mobile app section, change of address, redelivery, referrals. The article is longer than the other two drafts; Gate 2 may trim it. Next: Gate 2 by ChatGPT for all three drafts; the pre-approval re-check of the USPS pages stays mandatory. Nothing is on WordPress.

## 2026-10-07 — Gate 2 passed for the three drafts

ChatGPT reviewed commit `2edbc32` and passed the English + SEO review (Gate 2) for `first-day-of-winter-2026`, `power-bank-on-a-plane-tsa-faa` and `usps-informed-delivery-how-it-works`, with no changes requested. Gate 2 PASS is recorded in each QA record and in the backlog; the articles stay in `content/drafts/`. Next order set by the user: the winter article first, with the recommended source re-check, then a request for approval to move it to `ready`. The power-bank and Informed Delivery articles each need a mandatory official-source re-check right before their own ready-move approval. Counts: published 3; ready 0; draft 3; brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — first-day-of-winter-2026: pre-approval re-check done, approval requested

Claude re-ran the USNO query (seven time-zone offsets) and tested 13 NOAA phrases after Gate 2 passed. No difference from the draft. Claude asked the user to approve moving only this article to `content/ready/`. Nothing moved yet.

## 2026-10-07 — first-day-of-winter-2026: approved to move to ready

The user pushed `23c2394` and approved moving `first-day-of-winter-2026` to `content/ready/` (this article only). Claude moved the file, set `status: ready`, recorded Gate 3 in the QA record and set the backlog stage to `ready`. Next: WordPress draft by Claude, then the user previews and publishes. Counts: published 3; ready 1; draft 2; brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — first-day-of-winter-2026: WordPress draft created

After the user pushed `0f95e56` and asked for it, Claude created the WordPress draft through the logged-in browser: post 25, slug `first-day-of-winter-2026`, category "US dates, seasons and holidays", diagram (media 24) with alt text, Rank Math meta description and focus keyword. Body text on the preview matches the repository file exactly. Not published; the user previews on phone width and publishes. Counts: published 3; ready 1 (WordPress draft); draft 2; brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — first-day-of-winter-2026: published and live QA passed

The user pushed `20132c7`, previewed and published the winter article at https://statesideexplained.com/first-day-of-winter-2026/. Live QA by Claude passed (body text identical to the repository file; meta, canonical, category, sitemap, feed and home correct; the structured data has no `&#039;` because the title has no apostrophe). Moved to `content/published/`. Counts: published 4 (daylight saving time, TSA liquids rule, Forever stamp, first day of winter); ready 0; draft 2 (power bank, Informed Delivery); brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — power-bank-on-a-plane-tsa-faa: mandatory re-check done, approval requested

After the user's push of `50a1a5a`, Claude re-read the two TSA pages and the FAA page and tested 29 phrases and numbers: no difference, same page dates. Claude asked the user to approve moving only this article to `content/ready/`. Nothing moved yet.

## 2026-10-07 — power-bank-on-a-plane-tsa-faa: approved to move to ready; push rule changed

The user pushed `81318be` and approved moving `power-bank-on-a-plane-tsa-faa` to `content/ready/` (this article only). Claude moved the file, set `status: ready`, recorded Gate 3 in the QA record and set the backlog stage to `ready`. The mandatory re-check of the TSA and FAA pages is repeated right before publishing.

Rule change by the user (2026-10-07): Claude may now push local commits itself, by typing `git push origin main` in the user's own VS Code terminal through computer control, after showing the list of commits to be pushed and after the user has granted access to the app. Only `git push origin main`; never a forced push or another branch; Claude reads the result and reports it. Publishing on WordPress stays the user's step. Counts: published 4; ready 1; draft 1; brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — push rule: computer-control push does not work; user pushes

The push rule recorded above (Claude types `git push origin main` into the user's VS Code terminal) could not be used: when Claude checked the access it would get, VS Code is granted only at a click-only level (no typing or key presses), and Claude did not work around that block. The user pushed `a8ca13e` themselves (`81318be..a8ca13e`). Standing rule again: the user pushes; Claude shows the commit list and asks.

## 2026-10-07 — power-bank-on-a-plane-tsa-faa: WordPress draft created

At the user's request Claude created the WordPress draft (post id 28, media id 27): title, slug, category "Airport security rules", diagram with alt text, Rank Math meta description and focus keyword as in the front matter. Not published. Body text on the draft equals `content/ready/`. The user previews on a phone and publishes; mandatory re-check of the three TSA/FAA pages right before Publish. Counts: published 4; ready 1 (on WordPress as a draft); draft 1 (Informed Delivery); brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — usps-informed-delivery-how-it-works: mandatory re-check done, approval requested

After the power bank WordPress draft, Claude re-read the USPS FAQ "Informed Delivery - The Basics" and the usps.com Informed Delivery page and tested 36 + 8 phrases and numbers: no difference, same FAQ date (Sep 30, 2026). Claude asked the user to approve moving only this article to `content/ready/`. Nothing moved yet.

## 2026-10-07 — usps-informed-delivery-how-it-works: approved to move to ready

The user pushed `cafc738` and approved moving `usps-informed-delivery-how-it-works` to `content/ready/` (this article only). Claude moved the file, set `status: ready`, recorded Gate 3 in the QA record and set the backlog stage to `ready`. Not on WordPress yet. The mandatory re-check of the two USPS pages is repeated right before publishing. Counts: published 4; ready 2 (power bank on WordPress as a draft, id 28; Informed Delivery not yet on WordPress); draft 0; brief 6 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — usps-informed-delivery-how-it-works: WordPress draft created

At the user's request Claude created the WordPress draft (post id 30, media id 29): title, slug, category "Postal service and stamps", diagram with alt text, Rank Math meta description and focus keyword as in the front matter. Not published. Body text equals `content/ready/`. The user previews on a phone and publishes; mandatory re-check of the two USPS pages right before Publish.

Instruction for today (user, 2026-10-07): draft the six remaining pilot briefs in order, starting with the Thanksgiving date article. Each gets: official sources re-opened, source notes, draft with a photo-free diagram, Gate 1 factual QA, local commit. No WordPress upload, no move to `ready`, no publishing. If a source cannot be opened or checking is insufficient, the article is not forced; only a hold and its reason are recorded.

## 2026-10-07 — thanksgiving-2026-date: draft written, Gate 1 done

Under the user's instruction of 2026-10-07 (drafts only, up to Gate 1 and a local commit), Claude re-opened the OPM Federal Holidays page and 5 U.S.C. 6103 (2023 edition, govinfo.gov), wrote the source notes, the draft with its own calendar diagram, and the Gate 1 claim table (14 claims, all pass; two are computed and labeled). The OPM tables for 2024 to 2030 match the computed fourth Thursdays. No WordPress upload, no move to ready. Counts: published 4; ready 2; draft 1; brief 5 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — federal-holiday-weekend-observed: draft written, Gate 1 done

Claude re-opened the OPM Federal Holidays page and read 5 U.S.C. 6103 with Executive Order 11582 (govinfo.gov, 2023 edition), wrote the source notes, the draft with its own diagram, and the Gate 1 claim table (19 claims, all pass; weekday facts computed and labeled). No USPS source is used. Alt text is long (539 characters); Gate 2 may shorten it. No WordPress upload, no move to ready. Counts: published 4; ready 2; draft 2; brief 4 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — real-id-to-fly-what-tsa-accepts: draft written, Gate 1 done

Claude re-opened the three TSA pages (acceptable ID, REAL ID, ConfirmID), tested 34 quoted statements (all present, none changed), wrote the source notes, the draft with its own flowchart (no ID images, no fee amount), and the Gate 1 claim table (18 claims, all pass). Mandatory re-check before approval and before publishing stays. No WordPress upload, no move to ready. Counts: published 4; ready 2; draft 3; brief 3 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — tsa-precheck-what-it-changes: draft written, Gate 1 done

Claude re-opened the TSA PreCheck page and also read the PreCheck FAQ and the KTN benefits page (the brief had read only the first), tested 30 quoted statements (all present), wrote the source notes, the draft with its own three-step diagram, and the Gate 1 claim table (20 claims, all pass). The brief's open question 2 was not answered, so the 99% wait-time statement was left out as promotional; no prices or offers. Mandatory re-check before approval and publishing stays. No WordPress upload, no move to ready. Counts: published 4; ready 2; draft 4; brief 2 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — usps-hold-mail-how-it-works: draft written, Gate 1 done

Claude re-opened the three USPS pages (Hold Mail, the Hold Mail FAQ dated Sep 16, 2026, Standard Forward Mail), tested 35 quoted statements (all present, none changed), wrote the source notes, the draft with its own four-step timeline, and the Gate 1 claim table (20 claims, all pass). The brief's open question 2 was not answered; the in-person route (PS Form 8076) is one sentence attributed to the FAQ. Mandatory re-check before approval and publishing stays. No WordPress upload, no move to ready. Counts: published 4; ready 2; draft 5; brief 1 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Draft: usps-mail-forwarding-how-long

Sixth and last pilot draft. Three USPS pages re-read; extension prices and fee left out; periodicals difference between the pages reported separately; Gate 1 done; no WordPress upload, no ready move. Counts: published 4; ready 2; draft 6; brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Power bank and Informed Delivery: published, live QA, moved to `content/published/`

The user published both articles in WordPress and sent the live URLs: https://statesideexplained.com/power-bank-on-a-plane-tsa-faa/ (post 28) and https://statesideexplained.com/usps-informed-delivery-how-it-works/ (post 30). Claude read the live pages in the built-in browser: HTTP 200, canonical equals the URL, robots index/follow, Rank Math meta description present and equal to the front matter, one diagram with alt text, correct category, BlogPosting JSON-LD, no comment form, listed on the home page, in `/feed/` and in `post-sitemap.xml`, official source links present. The files moved from `content/ready/` to `content/published/` with `status: published`, `published_date: 2026-10-07` and `live_url` added; backlog stage set to `published`. The diagram text size on a real phone and the pre-publish re-check of the official pages are the user's steps and are not recorded here. Local commit only; the push is the user's step. Counts: published 6; ready 0; draft 6; brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Policy: no comments and no pingbacks (incoming or outgoing)

**Trigger.** The power bank article links to the TSA 3-1-1 liquids article, and WordPress created an automatic pingback on the liquids post (comment 2, type pingback, from the site's own post). It was not a reader comment.

**Decision (user).** The site does not use regular comments, incoming pingbacks/trackbacks or outgoing pingbacks.

**Done in WordPress 2026-10-07 (Claude, logged-in browser).**

1. The pingback (comment 2) was moved to the trash (not permanently deleted).
2. `ping_status` set to closed on post 19 (`tsa-3-1-1-liquids-rule`) and post 22 (`forever-stamp-how-it-works`), which were still open. All six published posts now show ping closed and comments closed.
3. Settings → Discussion, all three unchecked and saved ("Settings saved" confirmed on reload): "Attempt to notify any blogs linked to from the post" (outgoing pingbacks), "Allow link notifications from other blogs (pingbacks and trackbacks) on new posts" (incoming), and "Allow people to submit comments on new posts" (new-post comment default).

**Going forward.** New posts are created with comments and pings closed by default; still confirm both are closed when creating each WordPress draft and in live QA. Revisit this policy only if the user decides to open comments.

## 2026-10-07 — Gate 2 for the six new drafts, fixes applied

ChatGPT's Gate 2 result (reported by the user): PASS for `thanksgiving-2026-date`, `federal-holiday-weekend-observed` and `usps-hold-mail-how-it-works`; FIX REQUIRED for three.

1. `real-id-to-fly-what-tsa-accepts`: the first answer and the meta description now answer "is a REAL ID required?" directly ("No—not necessarily ...").
2. `tsa-precheck-what-it-changes`: the bold first sentence now reads "offers eligible travelers a speedier security experience"; the diagram label "Stays on you:" became "You can keep on:" (alt text updated to match).
3. `usps-mail-forwarding-how-long`: the 12 months is stated as the permanent-change figure in the first answer, the meta description and the diagram ("2. Permanent forwarding: 12 months"); the temporary-change wording ("the period you specify") is now in the first three sentences.

Each fix was re-checked against the source notes and recorded in the article's `editorial/qa/` file. Condition from Gate 2: the forwarding article keeps its internal link to the Hold Mail article only if Hold Mail is published first; otherwise the link is removed. Not done: the fixed articles have not gone back to Gate 2 (ChatGPT re-reviews the fix commit); no WordPress upload, no ready move, no publishing. Counts: published 6; ready 0; draft 6; brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Gate 2 final PASS for all six new drafts

ChatGPT re-reviewed the fix commit `4746e4a`: `tsa-precheck-what-it-changes` and `usps-mail-forwarding-how-long` passed. `real-id-to-fly-what-tsa-accepts` got one more sentence fix, applied locally: the REAL ID page sentence now reads "TSA's REAL ID page says that a traveler using a state-issued driver's license or ID card for a domestic flight must use one that is REAL ID compliant. TSA's identification page also lists other acceptable forms of ID, including a U.S. passport." Claude noted in the QA record that this narrows the REAL ID page's own wording (S2-2) using the identification page (S1-6). With the three earlier PASS results, all six drafts are recorded as Gate 2 final PASS. They are still drafts: not on WordPress, not in `content/ready/`, not published. Next steps: the user approves each move to `ready` separately; the mandatory official-page re-check comes right before approval for the REAL ID, PreCheck, Hold Mail and forwarding articles (recommended for the two lane-1 articles); Hold Mail is published before forwarding, or the forwarding article's internal link is removed.

Also on 2026-10-07: Informed Delivery (post 30) was found in `draft` status with a 404 for logged-out visitors (modified 03:43 site time, not by Claude). Per the user's instruction it was not recreated or republished; the user will check the preview and press Publish. The repository record `content/published/usps-informed-delivery-how-it-works.md` is unchanged until the post is live again.

## 2026-10-07 — Recommended re-check for the Thanksgiving and weekend-holiday drafts

At the user's request, Claude re-read the sources of `thanksgiving-2026-date` and `federal-holiday-weekend-observed` before asking for ready-move approval: the OPM "Federal Holidays" page (19 of 19 strings present) and 5 U.S.C. 6103 on govinfo (14 of 14 items present; three differ only in formatting), and recomputed the dates. No difference; no article change. Approval to move each article to `content/ready/` is requested separately. Order condition kept: `usps-hold-mail-how-it-works` is published before `usps-mail-forwarding-how-long`. Informed Delivery (post 30) is still a WordPress draft until the user publishes it; live QA and the `content/published/` record follow after that.

## 2026-10-07 — Thanksgiving date and weekend-holiday articles: moved to `content/ready/`

The user approved moving `thanksgiving-2026-date` and `federal-holiday-weekend-observed` to `content/ready/`, each for its own article, after Gate 2 final PASS and the recommended source re-check (no difference). Front matter set to `status: ready`; backlog stage `ready`; the weekend-holiday article's alt text was first kept at 539 characters (Gate 2 passed it). Not on WordPress and not published. Publish order kept: Hold Mail before mail forwarding. Counts (repository): published 6 (Informed Delivery is a WordPress draft again, not live); ready 2; draft 4; brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Weekend-holiday article: alt text shortened before the push

With the ready-move approval, the user asked for a shorter alt text for `federal-holiday-weekend-observed` and gave the wording: "Diagram of the federal-holiday weekend rule for most federal employees: Saturday holidays are observed Friday; Sunday holidays Monday. It shows OPM examples from 2026–2028, including July 4, 2026 observed July 3 and July 4, 2027 observed July 5." Applied in `content/ready/federal-holiday-weekend-observed.md` (front matter and body identical, 245 characters), checked against the diagram and OPM's wording, recorded in the QA file. The diagram image is unchanged. Both articles stay in `content/ready/`; not on WordPress, not published. The user pushes the local commits together.

## 2026-10-07 — Informed Delivery: republished, live QA passed again

After the status of post 30 changed to draft about 03:43 (not by Claude; 404 for logged-out visitors), the user previewed it and published it again at 04:10. Claude checked the live page: 200, canonical equals the URL, robots index/follow, meta description 151 characters, one diagram with alt text, correct category, the same seven headings and 4,496 characters of visible text as before, two USPS source links, comments and pings closed, listed on the home page, in the feed and in the sitemap. The repository file `content/published/usps-informed-delivery-how-it-works.md` needed no change. The cause of the 03:43 status change is not known; if a bulk edit in the posts list is the cause, avoid bulk status edits there. Counts: published 6 (all live); ready 2; draft 4; brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — WordPress drafts for the Thanksgiving date and weekend-holiday articles

Claude created the two WordPress drafts through the logged-in browser (no publishing): `thanksgiving-2026-date` as post 34 (media 33) and `federal-holiday-weekend-observed` as post 36 (media 35). Title, slug, category (US dates, seasons and holidays), diagram with alt text, Rank Math meta description and focus keyword were set; comments and pings are closed (per the no-comments policy). Checks: the text equals the repository text (1,967 and 2,960 letters and digits), the uploaded PNGs match the repository hashes, the Rank Math values were confirmed in the edit screens, and both drafts return 404 when logged out. Preview links: https://statesideexplained.com/?p=34 and https://statesideexplained.com/?p=36. The user previews on a phone and publishes; live QA and the move to `content/published/` follow. Counts: published 6; ready 2 (both with WordPress drafts); draft 4; brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Thanksgiving date and weekend-holiday articles published; Hold Mail re-check

The user published `thanksgiving-2026-date` (post 34) and `federal-holiday-weekend-observed` (post 36) at 04:15 site time and sent the live URLs. Claude's live QA passed for both: 200, canonical, robots index/follow, meta description equals the front matter, one diagram with identical alt text, body text equals the repository text, two official source links, BlogPosting JSON-LD, comments and pings closed, listed on the home page, in the feed and in the sitemap. Both files moved from `content/ready/` to `content/published/` with `status: published`, `published_date` and `live_url`; backlog stage `published`.

Then, as step 2 of the user's sequence, Claude ran the mandatory pre-approval re-check of the three USPS pages for `usps-hold-mail-how-it-works` (S1 6 of 6, S2 29 of 29, S3 3 of 3 strings present; FAQ date still Sep 16, 2026): no difference, no article change. The ready-move approval for Hold Mail is requested separately. Order condition kept: Hold Mail before mail forwarding. Counts: published 8; ready 0; draft 4 (REAL ID, PreCheck, Hold Mail, forwarding); brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-07 — Hold Mail: moved to `content/ready/`

The user approved moving `usps-hold-mail-how-it-works` to `content/ready/` after Gate 2 final PASS and the mandatory pre-approval re-check (S1 6 of 6, S2 29 of 29, S3 3 of 3 strings; no difference). Front matter set to `status: ready`; backlog stage `ready`. Not on WordPress and not published. Still mandatory: a fresh read of the three USPS pages right before publishing. Order kept: Hold Mail before mail forwarding. Counts: published 8; ready 1; draft 3 (REAL ID, PreCheck, forwarding); brief 0 (pilot) plus 2 deferred; idea 1.

## 2026-10-08 — Hold Mail WordPress draft; TSA re-check for REAL ID and PreCheck

Hold Mail: Claude created the WordPress draft (post 40, media 39; not published): title, slug, category (Postal service and stamps), diagram with alt text, Rank Math meta description and focus keyword set; comments and pings closed; text equals the repository text (3,137 letters and digits); Rank Math values confirmed in the edit screen; 404 when logged out. WordPress scaled the 1200x2667 diagram to 1152x2560, so the post's image block now points to the original file (hash equals the repository PNG). The draft was built from the draft-folder text as pushed, because the ready-move commit had not been pushed; the two differ only in the `status` line. Preview: https://statesideexplained.com/?p=40. Before publishing: mandatory USPS re-check; Hold Mail goes live before mail forwarding.

REAL ID and PreCheck: Claude ran the mandatory TSA re-check. REAL ID: identification page 25 of 25, REAL ID page 4 of 4, ConfirmID page 3 of 3. PreCheck: PreCheck page 9 of 9, FAQ 15 of 15 (three strings differed only in spacing), benefits page 7 of 7. No difference; no article change. The ready-move approval is requested separately for each. The mail forwarding article waits until Hold Mail is actually published (user instruction). Counts: published 8; ready 1 (Hold Mail, with a WordPress draft); draft 3 (REAL ID, PreCheck, forwarding); brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-08 — REAL ID and PreCheck: moved to `content/ready/`

The user approved moving `real-id-to-fly-what-tsa-accepts` and `tsa-precheck-what-it-changes` to `content/ready/`, each for its own article, after Gate 2 final PASS and the mandatory TSA re-check (2026-10-08, no difference). Front matter set to `status: ready`; backlog stage `ready`; QA files and briefs updated. Neither is on WordPress and neither is published; WordPress drafts are created only when the user asks, and each needs a fresh TSA re-check right before publishing. Hold Mail (post 40) stays a WordPress draft: the user previews it and asks for the USPS re-check right before Publish. The mail forwarding article waits until Hold Mail is actually published. Counts: published 8; ready 3 (Hold Mail with a WordPress draft; REAL ID and PreCheck without); draft 1 (forwarding); brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-07 — Hold Mail published; live QA passed

The user published `usps-hold-mail-how-it-works` (post 40) at 19:44 site time and sent the live URL https://statesideexplained.com/usps-hold-mail-how-it-works/ . Claude's live QA passed: 200, canonical, robots index/follow, meta description equals the front matter, one diagram with identical alt text and the original PNG, body text equals the repository text, three official USPS links, comments and pings closed, listed on the home page, in the feed and in the sitemap. The user published before asking for the pre-publish USPS re-check, so Claude ran it right after publishing: all three pages unchanged. The file moved from `content/ready/` to `content/published/` with `status: published`, `published_date` and `live_url`. Hold Mail is now live, so the mail forwarding article can start: its internal link to Hold Mail may stay. Next for forwarding: mandatory USPS re-check and the ready-move request (no WordPress draft until asked). Counts: published 9; ready 2 (REAL ID, PreCheck); draft 1 (forwarding); brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-08 — WordPress drafts for REAL ID and PreCheck; mail forwarding re-check finds a USPS change

The user pushed `3a634ab` (Hold Mail publish record) and asked for WordPress drafts of the REAL ID and PreCheck articles (not published), then the mandatory USPS re-check for mail forwarding.

Drafts: Claude created `real-id-to-fly-what-tsa-accepts` as post 43 (media 42) and `tsa-precheck-what-it-changes` as post 45 (media 44), both draft, category Airport security rules, comments and pings closed, title, slug, diagram with alt text, Rank Math meta description and focus keyword set. Checks: text equals the repository text (3,372 and 2,843 letters and digits), images equal the repository PNGs (the REAL ID diagram, 2,607 px tall, was scaled by WordPress; the block points to the original file), Rank Math values confirmed in the edit screens, 404 when logged out. Previews: https://statesideexplained.com/?p=43 and https://statesideexplained.com/?p=45 . Standing instruction: the user asks for a TSA re-check right before Publish for each; Claude does not publish.

Mail forwarding: the re-check found a difference. S2 and S3 unchanged. The USPS forwarding page (S1) now says to allow at least 7-10 business days after approval (the "3 business days / 2 weeks" sentence is gone), that periodicals are forwarded free for 60 days if prepaid by the sender, and that Marketing Mail is not forwarded unless the sender paid forwarding postage. The article and its diagram still use the old S1 wording, so the ready-move approval is not requested. Proposed fix (needs the user's decision, then a new Gate 2 check of the changed parts): (a) replace the start-timing sentence with S1's new "allow at least 7-10 business days for it to go into effect" and change the diagram's first step and the alt text the same way; (b) delete the paragraph about the two pages describing periodicals differently and state the shared 60-day wording for periodicals; (c) change "USPS Marketing Mail is not forwarded" to "not forwarded unless the sender has paid forwarding postage". The 12-month answer, meta description and Extended Mail Forwarding section stay. The user's Publish-time USPS re-check for this article also stays.

Counts: published 9; ready 2 (REAL ID and PreCheck, each with a WordPress draft, not published); draft 1 (forwarding, needs the fix above); brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-07 — REAL ID and PreCheck published; live QA passed

The user published `real-id-to-fly-what-tsa-accepts` (post 43) and `tsa-precheck-what-it-changes` (post 45) at 19:56 site time and sent the live URLs https://statesideexplained.com/real-id-to-fly-what-tsa-accepts/ and https://statesideexplained.com/tsa-precheck-what-it-changes/ . Claude's live QA passed for both: 200, canonical, robots index/follow, meta description equals the front matter, one diagram with identical alt text and the original PNG, body text equals the repository text, official TSA source links (and the one internal link in PreCheck), comments and pings closed, listed on the home page, in the feed and in the sitemap. The pre-publish TSA re-check was not requested before Publish, so Claude ran it right after publishing: all six TSA pages unchanged (identification 30 of 30, REAL ID 4 of 4, ConfirmID 4 of 4, PreCheck 7 of 7, FAQ 10 of 10, benefits 3 of 3). Both files moved from `content/ready/` to `content/published/` with `status: published`, `published_date` and `live_url`; backlog stage `published`. Counts: published 11 (lane 1: 4; lane 2: 4; lane 3: 3 of 4); ready 0; draft 1 (forwarding, being fixed after the USPS change); brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-08 — Mail forwarding article fixed after the USPS change

The user approved the three proposed fixes after the USPS forwarding page changed (start timing, periodicals, Marketing Mail). Claude changed `content/drafts/usps-mail-forwarding-how-long.md`: the start-timing sentence now says to allow at least 7-10 business days after approval; periodicals are forwarded for free for 60 days if fully prepaid by the sender (the old "the two pages disagree" paragraph is replaced by "the FAQ gives the same 60-day figure"); Marketing Mail is not forwarded unless the sender has paid forwarding postage. The diagram (cards 1 and 2 and the footer date), its alt text (366 characters, identical in front matter and body) and the as-of dates (October 8, 2026) were updated, and the source notes record the new S1 wording. The 12-month answer, meta description and Extended Mail Forwarding section are unchanged. The article stays in `content/drafts/`; Gate 2 of the changed parts comes next, then the mandatory USPS re-check and the ready-move request. The user's Publish-time USPS re-check also stays. Hold Mail is published, so the internal link to it stays.


## 2026-10-08 — Mail forwarding: Gate 2 PASS on the fix; re-check accepted; ready-move requested

ChatGPT's Gate 2 re-review of `usps-mail-forwarding-how-long` on commit `e323977` is PASS (reported by the user); body, diagram and alt text stay unchanged. The user decided that the 2026-10-08 USPS re-check (S2 and S3 unchanged, S1 changed and then fixed in the article) counts as the mandatory pre-approval re-check; Claude noted in the QA record that it was run before the fix and that no USPS page was re-read after it. QA record, backlog and briefs updated. Claude asks the user for the ready-move approval; nothing is moved until the user says yes. Still required later: a fresh USPS re-read right before Publish, on the user's request. Counts unchanged: published 11; ready 0; draft 1 (forwarding, waiting for the ready-move approval); brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-08 — Mail forwarding article moved to `content/ready/`

The user approved moving `usps-mail-forwarding-how-long` to `content/ready/` after Gate 2 PASS on the fix (commit `e323977`) and the accepted 2026-10-08 USPS re-check. Front matter set to `status: ready`; backlog stage `ready`; QA record and brief updated. Not on WordPress and not published; the WordPress draft is created only when the user asks, and a fresh USPS re-read is needed right before Publish. This was the last pilot article to reach `ready`. Counts: published 11; ready 1 (forwarding); draft 0; brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-08 — Mail forwarding WordPress draft

At the user's request Claude created the WordPress draft for `usps-mail-forwarding-how-long` (post 49, media 48; not published) from the `content/ready/` file as pushed (`a56b560`): title, slug, category Postal service and stamps, diagram with alt text, Rank Math meta description and focus keyword set; comments and pings closed. Checks: text equals the repository text (3,638 letters and digits), the image equals the repository PNG (WordPress scaled the 2,697 px tall upload; the block points to the original file), Rank Math values confirmed in the edit screen, 404 when logged out, one post with the slug. Preview: https://statesideexplained.com/?p=49 . The user previews and publishes; the USPS re-check right before Publish is on the user's request. Counts: published 11; ready 1 (forwarding, with a WordPress draft); draft 0; brief 0 (pilot) plus 2 deferred; idea 1.


## 2026-10-07 — Mail forwarding published; live QA passed; pilot content complete

The user published `usps-mail-forwarding-how-long` (post 49) at 20:11 site time and sent the live URL https://statesideexplained.com/usps-mail-forwarding-how-long/ . Claude's live QA passed: 200, canonical, robots index/follow, meta description equals the front matter, one diagram with identical alt text and the original PNG, body text equals the repository text, one internal link (Hold Mail) and three official USPS links, comments and pings closed (the site has no comments or pingbacks), listed on the home page, in the feed and in the sitemap. The pre-publish USPS re-check was not requested before Publish, so Claude ran it right after publishing: all three USPS pages unchanged since the 2026-10-08 fix (forwarding page 16 of 16, FAQ options page 2 of 2, Extended Mail Forwarding FAQ 7 of 7). The file moved from `content/ready/` to `content/published/` with `status: published`, `published_date` and `live_url`; backlog stage `published`. All 12 pilot articles are now published (lane 1: 4; lane 2: 4; lane 3: 4). Counts: published 12; ready 0; draft 0; brief 0 (pilot) plus 2 deferred (Thanksgiving, mid-November); idea 1. Next: the 1-week checkpoint and the 4-week evaluation, the DST source re-check before 2026-11-01, and the site cleanup items.

## 2026-10-08 — Pilot checkpoint and evaluation record frame created

At the user's request Claude wrote `docs/pilot-evaluation.md`: a checklist and record frame for the 1-week checkpoint (on or after 2026-10-14) and the 4-week evaluation (on or after 2026-11-04), counted from the publish date of all 12 pilot articles (2026-10-07, site time). The principle is kept: the pilot result is read only from the 12 `published` rows of `docs/content-backlog.md`; the deferred briefs, the idea, the home page, categories, About and Privacy Policy are recorded separately and not added to the 12. The document covers: Search Console setup steps for the user (property type, ownership, sitemap submission of `https://statesideexplained.com/sitemap_index.xml`, whether to use "Request indexing"), the index and Pages report items, URL inspection per article (indexed, last crawl, Google-selected canonical), sitemap submission and read status, the Performance report (7 days at the checkpoint, 28 days at the evaluation; Pages and Queries), manual search checks (title, focus keyword, no numeric rank, `site:` only as a rough hint), the four per-lane evaluation items from `docs/blog-c-site-structure.md` section 4, and a log of operating events (pingbacks, the Informed Delivery draft flip, post-publish re-checks, the USPS forwarding wording change). Tables A to E carry the 12 articles with URL, publish date and focus keyword pre-filled; check dates and values are blank and marked `—` when unknown.

Facts recorded as of 2026-10-08 (Claude, public pages): `sitemap_index.xml` returns 200 and lists `post-sitemap.xml` (13 URLs: the home page plus the 12 posts) and `category-sitemap.xml` (3 categories); `robots.txt` allows crawling except `/wp-admin/` and declares the sitemap; the `www` address does not load. Not known: whether a Search Console property exists (Rank Math's Google connection was skipped at setup); Claude has no access to the user's Search Console.

Noted for the evaluation: all 12 articles were published on one day instead of 3 per week, so whether 3 posts per week is sustainable cannot be read from the schedule; it can only be read from the user's own time record. No pass or fail thresholds were set; the user decides them before the evaluation and records them here. No article, diagram or WordPress setting was changed.

## 2026-10-08 — Site cleanup: inspection results and the user's decisions

**Inspection (Claude, read-only; nothing in WordPress, DNS or hosting was changed).**

- Author display `admin`: the visible byline (post-author-name block, linking to `/author/admin/`), the JSON-LD Person and BlogPosting author, the social meta "Written by admin" and the feed `dc:creator` all show `admin`. There is one user: login name, display name and URL slug are all `admin`, so the author URL discloses the login name. Already blocked: the public users REST list returns 401, `/?author=1` returns 404, no users sitemap (404). The author archive `/author/admin/` opens (200) and is `noindex` (Rank Math). The JSON-LD Person image is a Gravatar URL derived from the account email (a hash of the email is public).
- `www`: DNS answers for `www.statesideexplained.com` as a CNAME to `statesideexplained.com`; both resolve to `31.170.160.71` (so `www` is DNS-only, not proxied). The authoritative DNS answer shows Cloudflare name servers. HTTPS to `www` fails in the built-in browser (cause not confirmed: certificate not covering `www` or no `www` alias at the host). `http://statesideexplained.com` redirects to HTTPS and opens (200). WordPress Address and Site Address are `https://statesideexplained.com`; canonical and sitemap use the non-`www` address.
- About (page 9) and Privacy Policy (page 3) are drafts, linked nowhere (no header menu, no footer links); the Privacy Policy is set as the WordPress privacy page. The Privacy Policy matches the site in these respects: no advertising or analytics scripts; the Hostinger Reach script (`cdn-reach.hostinger.com`) does load. Points to fix before publishing: page 3 has pings `open` (policy: no pingbacks); the Comments paragraph is conditional ("if comments are turned on") although comments are off site-wide; no contact method; the cookie statement for visitors is not verified; About has no operator, contact or non-affiliation statement.

**Decisions (user, 2026-10-08).**

1. Public author name is `Stateside Explained`; the byline stays.
2. Create a new site-only administrator account (public display name `Stateside Explained`); move the 12 articles and the pages to it; propose how to retire `admin` separately, after the move is done and checked.
3. The personal Gmail is not published. A site-only address of the form `hello@statesideexplained.com` is created first; About and Privacy Policy are not published before it exists.
4. About gets a statement, in the gist of: "Stateside Explained is an independent informational website and is not affiliated with USPS, TSA, NIST, DOT, or any government agency."
5. About and Privacy Policy are linked in the footer only, not in the header.
6. `www` should 301-redirect to `https://statesideexplained.com/`; Claude gives the exact procedure first (below); no setting is changed yet.
7. The text of About and Privacy Policy is version-controlled in `content/pages/`; the existing WordPress drafts are moved there first and compared, then edited and published.

**Done in this step (repository only).** `content/pages/about.md` and `content/pages/privacy-policy.md` created from the WordPress drafts (page 9 and page 3, as last modified 2026-10-06). Check: the letters-and-digits text of each file equals the text of the WordPress draft (About 675 characters, Privacy Policy 1,654; same SHA-256 prefix on both sides). The only difference: the Hostinger link in the WordPress draft carries `rel="nofollow"`, which the Markdown file does not express. No wording was changed.

**Stages, each needing the user's separate approval before Claude touches WordPress.**

1. New account: create the administrator (username not `admin` and not guessable; public name and nickname `Stateside Explained`), set its URL slug so the author URL does not repeat the login name (for example `stateside-explained`), choose the account email. Open choices: the account email (the site-only address once it exists is preferred, so no personal address hash appears in the Gravatar URL), and whether the author archive stays (`noindex`) or is disabled.
2. Move authorship: the 12 articles (posts 14, 19, 22, 25, 28, 30, 34, 36, 40, 43, 45, 49), the 2 pages (9, 3) and the uploaded images. This updates each item's modified time (sitemap lastmod, JSON-LD dateModified), with no content change; recorded here so the 1-week and 4-week readings can account for it. Check afterwards on the public pages: byline, JSON-LD, social meta, feed, text unchanged, sitemap.
3. Retire `admin`: separate proposal after stages 1 and 2 are checked (including whether the hosting's WordPress login tools depend on that account).
4. Contact address: the user creates `hello@statesideexplained.com` (mailbox or forwarding); Claude records it. Claude does not enter any password.
5. Page text in the repository: update About (non-affiliation statement, contact) and Privacy Policy (contact and email handling, comments paragraph, cookie statement after the cookie check, pings) in `content/pages/`; optional English review; then Claude applies the text to the WordPress drafts, closes pings on page 3, and the user previews and publishes.
6. Footer links: after both pages are published, add the About and Privacy Policy links to the footer template part only.
7. `www`: redirect procedure below, done by the user (or by Claude only with explicit approval and access).

**`www` to non-`www` 301 redirect: procedure (not applied).**

0. Diagnose: open `https://www.statesideexplained.com/` in a normal browser and note the error (certificate warning, connection refused, timeout). Check in Cloudflare (the DNS answer shows Cloudflare name servers) that the zone exists and what the `www` record is.
1. Preferred path, in Cloudflare: make the `www` DNS record exist and be proxied (orange cloud); it is currently DNS-only. Leave the apex record as it is. Then create a Redirect Rule: when the hostname equals `www.statesideexplained.com`, redirect with status 301 to `https://statesideexplained.com` plus the same path, keeping the query string (Cloudflare's "redirect from www to root" template does this). A proxied `www` is answered by Cloudflare's own certificate, so the origin does not need a `www` certificate.
2. Fallback, at the host (Hostinger hPanel): make sure `www.statesideexplained.com` is attached to the site and the SSL certificate covers it, then redirect `www` to the root there (host redirect setting or `.htaccess`); WordPress's own canonical redirect would then also send `www` to the Site Address.
3. Do not add a second redirect for the same hostname (loop risk), and do not change WordPress Address or Site Address.
4. Test afterwards (Claude can check): `https://www.statesideexplained.com/` and `.../usps-mail-forwarding-how-long/` end at the non-`www` HTTPS URL with one 301 hop; `http://www...` ends at the same place; the apex pages, canonical, `robots.txt` and `sitemap_index.xml` are unchanged; no redirect loop.
5. Rollback: delete the Redirect Rule or set the `www` record back to DNS-only.
6. Search Console: use a URL-prefix property for `https://statesideexplained.com/`; a Domain property would need a DNS TXT record (in Cloudflare).

No article, diagram, page or WordPress setting was changed in this step. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — Author display: new account and authorship move put on hold; smaller path chosen

The user put stages 1 and 2 of the site cleanup (new administrator account, moving the 12 articles, the pages and the images to it) **on hold** and chose a smaller path: keep the existing `admin` account, change its public display name to `Stateside Explained`, and, once the site-only address `hello@statesideexplained.com` exists, change the account email to that address. About and Privacy Policy stay version-controlled in `content/pages/`. Decisions 1, 3, 4, 5, 6 and 7 of the previous entry are unchanged; decision 2 is replaced by this one. Retiring or renaming `admin` is not planned now.

**Investigation of the byline (Claude, read-only; nothing was changed).**

- Theme: Twenty Twenty-Five 1.5 (active, no child theme).
- The only template that outputs an author is the theme's `single` template (`twentytwentyfive//single`, source `theme`, not customized). It contains one block, inside the group "Written by": `<!-- wp:post-author-name {"isLink":true} /-->`, which renders "Written by [name linked to `/author/admin/`] in [category]". The home page, the page-2 listing, the category archive and the search results show no author (zero author blocks and zero `/author/admin/` links). The `footer` template part is already customized (stored in the database since 2026-10-06); no header or footer part contains an author block.
- On a post page `/author/admin/` appears 4 times: the byline link (1) and the JSON-LD (3: Person `@id`, Person `url`, BlogPosting author `@id`).
- Public pages are served from the LiteSpeed page cache (`x-litespeed-cache: hit`), so a template or profile change may not show to logged-out visitors until the cache is purged.

**Smallest change to the link.** In the `single` template, change that one block to `<!-- wp:post-author-name {"isLink":false} /-->`. Result: "Written by Stateside Explained in [category]" with the name as plain text (the "Written by" row, the category link and the layout stay). Done in the Site Editor (Appearance, Editor, Templates, the single-post template; select the author name; in the block settings turn off "Link to author archive"; Save) or through the templates REST endpoint with the same one-attribute change. Saving creates a customized copy of the template in the database (like the footer); theme updates will not overwrite it, and "Clear customizations" on that template restores the theme version. No post is edited, so no post modified time or sitemap lastmod changes. Hiding the whole row is a larger change (three blocks: "Written by", the author name, the word "in"; the category link would need to be kept), and hiding the name with CSS leaves the link in the HTML and is not recommended.

**What this does not change.** The `/author/admin/` URL stays in the JSON-LD (3 places) and the author archive stays open (`noindex`). Changing the author URL slug (not the display name) would remove the login name from those URLs; that is a separate, optional step.

**Changing the display name.** Done on the `admin` profile (nickname and the public display name set to `Stateside Explained`; in the profile screen the public-name dropdown only offers names built from the first name, last name, nickname and username, so the nickname is set first) or by the users REST endpoint (`name`). It changes the name text in the byline, the JSON-LD Person and BlogPosting author names, the social meta "Written by", the feed `dc:creator` and the author archive heading.

**Changing the account email later.** WordPress sends a confirmation message to the new address, so the `hello@` mailbox must exist and be readable first. The site Administration Email (Settings, General) is separate and is also a personal address; it is not public, but WordPress notices go there. The JSON-LD image is a Gravatar URL derived from the account email, so it changes with the email.

**Proposed order (each step only after the user's approval).**

1. Display name of `admin` to `Stateside Explained`; purge the LiteSpeed cache; verify.
2. Template change `isLink` true to false; purge the cache; verify.
3. After the `hello@` mailbox exists: account email change (confirm via the new inbox), then decide about the Administration Email.
4. Optional later: author URL slug, a separate decision.

**Verification after step 1 (logged-out requests, cache-busted).** Byline text, JSON-LD `name` values, `twitter:data1`, feed `dc:creator` and the author archive heading all read `Stateside Explained` on all 12 posts; no `admin` text remains in those places (the URL `/author/admin/` may remain); post text, canonical, meta description and post modified times unchanged.

**Verification after step 2.** On all 12 posts: the byline has no link (no `<a>` containing `/author/admin/` in the page body; `/author/admin/` appears 3 times, all in JSON-LD); the "Written by" row still shows "Written by", the name and "in" plus the category link, same order; no new elements; phone-width layout unchanged (screenshot of one post); home, category and search pages unchanged; the template record shows the new attribute and source `custom`; post modified times and sitemap lastmod unchanged; the 12 article texts equal the repository texts.

**Verification after step 3.** The profile shows the new email; the Gravatar URL in the JSON-LD changes; Search Console, Rank Math and Wordfence notices go to the intended address.

No WordPress setting, theme template, article or page was changed in this step. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — Author display name changed to `Stateside Explained` (step 1); cache purged; verified

With the user's approval for step 1, Claude changed the public name of the existing `admin` account through the users REST endpoint: `name` (public display name) and `nickname` both from `admin` to `Stateside Explained`. Nothing else in the profile was sent. Unchanged and re-read afterwards: login name `admin`, URL slug `admin` (author URL `/author/admin/`), account email, first and last name (empty), role administrator. No post, page, theme template or other setting was changed. (Noted, not changed: the profile's Website field is `http://statesideexplained.com`, with `http`.)

Cache: LiteSpeed "Purge All - LSCache" (page cache only) was run from the admin bar link; a public post page then returned `miss` and the next request `hit`.

Verification (logged-out requests, canonical URLs, after the purge, against a baseline taken before the change):

| Check | Result |
|---|---|
| Visible byline on all 12 posts | `Stateside Explained` (before: `admin`); still a link to `/author/admin/` (step 2 removes the link) |
| JSON-LD author Person `name`, BlogPosting author `name` (12 posts) | `Stateside Explained`; Person `url` still `/author/admin/` |
| Social meta `twitter:data1` (12 posts) | `Stateside Explained` |
| Feed `dc:creator` | `Stateside Explained` (no `admin` text left in the feed) |
| Author archive | heading `Author: Stateside Explained`; robots `follow, noindex`; title `Stateside Explained - Stateside Explained` (the site name repeats because the archive title format is name plus site name; noindex, left as is) |
| Visible text on a post page | no standalone `admin` outside styles and scripts; the 15 remaining occurrences in the HTML are CSS variable names (`--wp-admin-...`) and the `/wp-admin/*` path in the JSON |
| `/author/admin/` count per post page | still 4 (byline link and 3 in JSON-LD), as expected |
| Canonical, meta description, robots on 12 posts | unchanged (index, follow) |
| Article text on 12 posts (letters and digits) | same count as before the change |
| Post modified times (REST) | unchanged |
| Home page | no author links |

Open for the next steps: step 2 (remove the link in the `single` template; needs the user's approval), step 3 (account email after `hello@` exists), and the optional author URL slug. The 1-week checkpoint note: no post changed, so no sitemap lastmod changed. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — Byline link removed (step 2); profile Website corrected; cache purged; verified

With the user's approval for step 2, Claude made two WordPress changes and nothing else.

1. **Template `single` (twentytwentyfive//single).** Through the templates REST endpoint, the single occurrence `<!-- wp:post-author-name {"isLink":true} /-->` was replaced by `<!-- wp:post-author-name {"isLink":false} /-->`. The rest of the template content is byte-identical (length +1 character). The record now shows source `custom` (before: `theme`); it is the only customized template. To undo: Site Editor, Templates, Single Posts, Clear customizations.
2. **Profile Website (user id 1).** `url` changed from `http://statesideexplained.com` to `https://statesideexplained.com/`. Only `url` was sent. Re-read afterwards: login `admin`, slug `admin`, display name and nickname `Stateside Explained`, role administrator unchanged; email not touched.

Cache: LiteSpeed "Purge All - LSCache" run from the admin bar link, then verified.

Verification (logged-out requests, cache-busted, on all 12 posts; baseline taken before the change):

| Check | Result |
|---|---|
| Byline row text vs baseline | identical on 12/12 ("Written by Stateside Explained in [category]", same order) |
| Link to `/author/*` inside the byline row | 0 on 12/12 (before: 1) |
| Category link in the row | same URL as baseline on 12/12 |
| `/author/admin/` count per post page | 3 on 12/12, all in JSON-LD (before: 4) |
| JSON-LD author name occurrences | `Stateside Explained` present on 12/12 |
| Canonical equals the post URL; robots | 12/12; `index, follow` |
| Post modified times (REST) | unchanged on 12/12 |
| Home, page 2, three category pages, `?s=usps` | no author block and no `/author/admin/`; they were not affected by a `single` template change |
| Author archive | `noindex`, title unchanged; feed `dc:creator` `Stateside Explained`; post sitemap 13 URLs |
| Phone-width screenshot of one post | row reads "Written by Stateside Explained in Postal service and stamps"; name is plain text; layout intact |
| Pages 3 and 9 | still `draft`, modified times unchanged |

Not reproduced, stated honestly: the pre-change baseline stored a body text length/hash and per-page hashes of home, category and search pages, but the measuring method was not kept in a form that could be repeated exactly, so those numbers could not be compared. They were replaced by the checks above (modified times unchanged, REST content untouched because no post was written, byline row text and links compared directly, the non-post pages containing no author block). The planned comparison of the 12 article texts with the repository files was not run. No post was written, so a change there is not expected.

Still open: step 3 (account email after the `hello@statesideexplained.com` mailbox exists; the user will request it separately), the Administration Email, the optional author URL slug, About and Privacy edits, the `www` 301, Search Console. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — Site-only mailbox `hello@` created; account email and Administration Email changed (step 3); verified

**Mailbox.** Hostinger offered only a 12-month trial of a paid email product that auto-renews, so it was not started (no email subscription exists; the hosting plan is Premium Web Hosting, auto-renewal on). Instead the user enabled Cloudflare Email Routing for `statesideexplained.com`: a rule forwards `hello@statesideexplained.com` to the owner's personal mailbox; catch-all is disabled (Drop). Cloudflare added three MX records, one SPF TXT (`v=spf1 include:_spf.mx.cloudflare.net ~all`) and a DKIM TXT; these are locked (managed by Email Routing). The user confirmed that a test mail to `hello@` arrived. The unused Hostinger domain-verification TXT was selected for deletion by the user. The domain itself is registered at another provider (shown as such in the Hostinger panel); its renewal date has not been checked yet. Reply-from-`hello@` is not set up (receive only).

**Change (user chose "account email + administration email").** Through the REST endpoints: `users/1` `email` and `settings` `email` (Administration Email) both set to `hello@statesideexplained.com`; both calls returned 200 and applied immediately (no confirmation mail was involved on this route). Login `admin`, slug `admin`, display name `Stateside Explained`, role administrator, Website `https://statesideexplained.com/` unchanged. No post, page, template, plugin or other setting was touched. LiteSpeed "Purge All - LSCache" was run afterwards.

**Verification (logged-out, 12 posts plus home, feed, author archive, REST root).** All 12 posts HTTP 200 with the byline `Stateside Explained` and `/author/admin/` 3 times (JSON-LD only); no `gmail.com`, personal address text or `hello@` text appears in any of those pages (the address is not published yet); `/wp-json/wp/v2/users` is 401 for anonymous requests. The JSON-LD Gravatar hash is identical on all 12 posts and equals SHA-256 of `hello@statesideexplained.com`, so the old personal-address hash is gone from the markup.

Still open: About and Privacy edits (non-affiliation statement, contact `hello@`, comments paragraph, pings, cookie check), publish, footer links; `www` 301; Search Console; domain renewal date at the registrar; optional DMARC record; optional Gmail "send as" for replies; optional two-factor authentication on the hosting account. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — About and Privacy Policy source text revised in `content/pages/` (WordPress drafts not yet updated)

Edited only the repository files; the WordPress drafts (page 9 About, page 3 Privacy Policy) are unchanged and still drafts. Front matter gained `content_revised: 2026-10-08` and `wp_applied: false`.

**About.** Added the non-affiliation sentence ("Stateside Explained is an independent informational website and is not affiliated with USPS, TSA, NIST, DOT, or any government agency.") and a Contact section with `hello@statesideexplained.com`. No operator name was added (open decision for the user). The FAA is not in the user's list although one article cites it; left as decided.

**Privacy Policy.** Date set to October 8, 2026. Changes and the checks behind them:

| Change | Basis |
|---|---|
| "does not offer visitor accounts, newsletter signup, comments or contact form" | no forms on the home page or on two posts (0 `<form>`); comments disabled by policy |
| Hostinger Reach wording from "may load" to "loads" | `cdn-reach.hostinger.com` script and stylesheet found on the home page and on two posts |
| Added Cloudflare (DNS and email routing) | DNS is at Cloudflare in DNS-only mode; Email Routing forwards `hello@` |
| New section "If you email us" | the mailbox exists; text states what is received and that it is used only to answer; no retention period was claimed |
| Comments paragraph replaced by "comments are turned off" | the earlier conditional text was inaccurate for this site |
| Cookie paragraph: removed the commenter clause | comments off. The statement that readers get no login cookie is unchanged and is still not verified in a logged-out browser (needs the user's incognito check of Application, Cookies) |
| Changes section now lists comments and contact form | consistent with the above |
| No analytics or advertising script | external hosts found on the pages were only `cdn-reach.hostinger.com`; `secure.gravatar.com` appears only as an image URL string inside JSON-LD |

Front matter records `wp_ping_status_target: closed` (page 3 still has pings open in WordPress; to be closed when the text is applied).

Next, each only with the user's approval: optional English check by ChatGPT; apply the text to the two WordPress drafts and close pings on page 3; the user publishes; footer-only links; live QA. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — Cookie check result and Privacy Policy cookie wording

The user checked a logged-out private window (browser DevTools, Application, Cookies) on the home page. One cookie was present: `__cf_bm`, domain `.hostinger.com` (not `statesideexplained.com`), path `/`, Secure, HttpOnly, SameSite None, expiry about 30 minutes after setting (2026-10-08T03:48:59Z shown). No WordPress login or comment cookie. Conclusion: the statement that readers do not get a login cookie holds, and the only cookie comes from a Hostinger domain, consistent with the `cdn-reach.hostinger.com` script found earlier.

`content/pages/privacy-policy.md` Cookies section now says that the Hostinger Reach script may cause a short-lived bot-protection cookie (`__cf_bm`) from a Hostinger domain, that it is not used for tracking or ads by the site, and that the site does not control it. Not yet applied to WordPress (see the previous entry). Also noted, not changed: no site icon is set (`/favicon.ico` returns 404); an optional fix in Appearance, needs approval. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — About and Privacy Policy: five Gate 2 wording fixes applied to the repository text

Applied exactly as supplied by the user after ChatGPT's Gate 2 review: (1) About opening paragraph; (2) About disclaimer first sentence now "The content on Stateside Explained is for general information only. It is not legal, medical, financial, or travel advice." (the sentence after it, "For a decision that matters...", is unchanged); (3) About Contact paragraph; (4) Privacy opening paragraph; (5) Privacy cookie sentence now "We do not set or use this cookie for advertising or analytics, and we do not control it." Only `content/pages/about.md` and `content/pages/privacy-policy.md` changed. The WordPress drafts remain unchanged and unpublished; final Gate 2 check is by the commit SHA of this change. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — About and Privacy Policy text applied to the WordPress drafts (Gate 2 PASS at `5c72d19`)

ChatGPT's final Gate 2 for About and Privacy Policy passed at commit `5c72d19`. With the user's approval, Claude applied the text to the two WordPress **drafts** only: page 9 (About) and page 3 (Privacy Policy). Nothing was published and no footer link was added.

**What was written.** Through the pages REST endpoint: `content` for both pages, and `ping_status: closed` for page 3 (it was `open`; page 9 was already `closed`). No other field was sent. Status, slug, title, comment status, parent and template are unchanged (re-read and compared). The Markdown was fetched from `raw.githubusercontent.com` at the full SHA and its SHA-256 matched the local file (About `d589e71b…`, Privacy `b63d66dd…`) before conversion. Conversion to blocks follows the format of the earlier drafts (paragraph, heading, list blocks); the Hostinger privacy-policy link keeps `rel="nofollow"` as in the earlier draft; the cookie name is a `<code>` element.

**Verification.**

| Check | About (9) | Privacy (3) |
|---|---|---|
| Stored block content equals the generated content | yes | yes |
| Text of headings, paragraphs and list items vs repository Markdown (syntax removed by a separate routine) | identical, 11 items, 1,211 characters | identical, 21 items, 2,656 characters |
| Preview render (logged-in) matches the Markdown text after typographic-quote normalisation | yes, 11 of 11 | yes, 21 of 21 |
| Status | draft | draft |
| Ping status | closed | closed (changed from open) |
| Anonymous request to `?page_id=` | 404, no content | 404, no content |
| In the page sitemap | no | no |
| Hostinger link `rel=nofollow`, `<code>` present | n/a | yes |

The 12 published posts were not touched (latest modified time still 2026-10-07T20:11:36). Preview URLs (login required): `https://statesideexplained.com/?page_id=9&preview=true` and `https://statesideexplained.com/?page_id=3&preview=true`.

Front matter of both files was updated to `wp_applied: true`, `wp_applied_from_commit: 5c72d19`, `wp_modified_at_apply: 2026-10-08T01:19:42`; the body text is unchanged from `5c72d19`. Next, only with the user's approval: the user previews and publishes both pages, then footer-only links (template part `footer`), then live QA (logged-out render, sitemap, Rank Math noindex/index state, canonical). Open items elsewhere: `www` 301, Search Console, domain renewal date, favicon. Counts unchanged: published 12; ready 0; draft 0.

## 2026-10-08 — About and Privacy Policy published; live QA passed; footer links added; header side effect found

The user published page 9 (About, 2026-10-08 01:35:46 site time) and page 3 (Privacy Policy, 01:35:57). Live URLs: `https://statesideexplained.com/about/`, `https://statesideexplained.com/privacy-policy/`. (Earlier in the session the user was looking at the Posts list instead of Pages; the pages had still been drafts at that moment.)

**Live QA (logged-out).** Both pages: HTTP 200 (first request a cache miss, then hit); text of headings, paragraphs and list items identical to the repository text at `5c72d19` (11 and 21 items); one `h1` each; canonical equals the page URL; title `About - Stateside Explained` / `Privacy Policy - Stateside Explained`; robots `index, follow`; no comment form, no author block; `hello@statesideexplained.com` is shown, no personal address or `gmail.com` anywhere in the HTML; the Hostinger link is `nofollow noopener`; phone-width view of the Privacy page renders normally. `page-sitemap.xml` now lists the home page, `/privacy-policy/` and `/about/`; `robots.txt` points to `wp-sitemap.xml`, which redirects to `sitemap_index.xml` (works).

Notes (not changed): (a) Rank Math auto-generated meta descriptions are weak: About's is cut mid-sentence ("...how common services"), Privacy's is just "Last updated: October 8, 2026."; setting both by hand would need the user's approval. (b) Both pages carry `Article` among their JSON-LD types, Rank Math's default for pages; left as is. (c) Both pages are indexable; the Privacy Policy could be set to noindex if the user prefers (a choice, not applied).

**Footer.** With the user's approval, one paragraph block was inserted into the `footer` template part, after the `© 2026 Stateside Explained` paragraph: `About · Privacy Policy`, two absolute links. Nothing else in the part changed (the stored content equals the original plus exactly that block). LiteSpeed "Purge All - LSCache" was run. Check on 20 URLs (home, page 2, About, Privacy, three categories, search `usps`, the 12 posts): HTTP 200 on all; the footer contains each link exactly once; the `© 2026` text and the WordPress credit are intact; no personal address; both links return 200.

**Side effect found, not fixed.** The header navigation (Navigation post 5, content `<!-- wp:page-list /-->`) automatically lists every published page, so About and Privacy Policy now also appear in the header menu on all pages. This contradicts the decision that both links live in the footer only. Fix options, each needing the user's approval: (1) set Navigation 5 content to empty; (2) remove the navigation block from the header template part; (3) accept the header links. Option 1 is the smallest change but its effect on the empty mobile menu button must be checked after the change. Counts unchanged: published 12 posts, 2 pages; ready 0; draft 0.

## 2026-10-08 — Header Navigation block removed; Rank Math descriptions set for About and Privacy; verified

The user chose "remove the Navigation block from the header template part" for the header side effect (the page-list menu had started listing the two new pages after they were published), and supplied the meta descriptions for About and Privacy Policy.

**Changes (REST).**
1. Template part `header` (`twentytwentyfive//header`, was theme default, now `custom`): removed exactly one line, `<!-- wp:navigation {...} /-->` (160 characters; the stored content equals the original minus that line). The site title block and all other groups were left as they were. The wrapper group around the removed block remains (it is empty and takes no space). Navigation post 5 (`<!-- wp:page-list /-->`) was not touched and is simply no longer used by the header.
2. Rank Math description (`updateMeta`, only `rank_math_description`): About: "Learn how Stateside Explained uses official sources and clear diagrams to answer everyday U.S. questions." Privacy Policy: "Read the Stateside Explained Privacy Policy, including how this site handles email, cookies, hosting, and security." No robots or schema setting was sent.
3. LiteSpeed "Purge All - LSCache".

**Verification (logged-out, cache-busted, 20 URLs: home, page 2, About, Privacy, three categories, search `usps`, the 12 posts).** HTTP 200 on all; no `<nav>` and no menu button in the header; no link to About or Privacy in the header; the footer contains each of the two links exactly once; the site title is present; the WordPress credit is intact; no personal address in the HTML. About and Privacy: `description`, `og:description`, `twitter:description` and the JSON-LD description all equal the supplied text; title, canonical, robots (`index, follow, ...`) and the JSON-LD type list (including `Article`) are identical to the values measured before the change. Layout, measured in an embedded frame before and after (home, one post, About at 1280 px and 375 px width): header box and site title position identical to the pixel, page heading position identical, so no empty space or shifted content; no menu button remains. A phone-width view of About shows the site title alone in the header and the footer line `© 2026 Stateside Explained · About · Privacy Policy` followed by the WordPress credit. The 12 posts were not touched (latest modified still 2026-10-07T20:11:36). Note: the 375 px measurement reported horizontal scroll for the home page and one post both before and after the change; no element wider than the viewport was found at the pane width, so it looks like a measuring artifact of the embedded frame and is not related to this change.

Open items elsewhere: `www` 301, Search Console and sitemap submission, domain renewal date at the registrar, favicon, optional DMARC and Gmail send-as, optional two-factor authentication on the hosting account. Counts unchanged: published 12 posts, 2 pages; ready 0; draft 0.

## 2026-10-08 — Search Console setup recorded (user-reported facts only)

The user reported that on 2026-10-08 (user's local date) they completed three things in Search Console: domain-property verification, submission of `https://statesideexplained.com/sitemap_index.xml`, and an indexing request ("Request indexing") for the home page. Source label: `사용자`. Claude did not access Search Console and did not check these; no Search Console screen values (sitemap status, discovered URL count, coverage numbers) are recorded here. The user will record screen values at the 1-week checkpoint (on or after 2026-10-14).

Recorded in `docs/pilot-evaluation.md`: table E rows (property verification, property type = domain property, sitemap submission, new row for the home-page indexing request), the note under section 4 step 5, and the open-decision items in section 9. Caveat noted there: the indexing request was reported for the home page only (none reported for the 12 posts); because the home page links to the posts, an early home crawl can speed up discovery of the posts, so the 1-week notes in tables B/C should mention it. Table E's "홈·카테고리·About·Privacy 상태" cell still says About/Privacy are drafts (written before publication); the 1-week column will carry the current state. Counts unchanged: published 12 posts, 2 pages; ready 0; draft 0.

## 2026-10-08 — `www` to apex redirect (Cloudflare) verified, with one gap

The user changed the `www` CNAME to Proxied and deployed a `www` → apex 301 Redirect Rule in Cloudflare (done by the user; Claude made no change and has no Cloudflare access). Claude then checked from the built-in browser pane.

**Method and limits.** The pane can navigate and read the final page but cannot see redirect status codes or hop counts: the network log lists only the final document, the navigation timing `redirectCount` is 0 for cross-origin redirects, and scripted requests to the `www` host are blocked from the apex page. The device shell and cloud shell cannot reach the site (proxy 403). So final destinations and final status were verified; **the 301 status code and the "exactly one hop" part of the success criteria were not verified by Claude** and need a `curl -sIL` run by the user (or a Cloudflare rule screenshot showing status 301).

**Final destinations (navigation to the `www` URL; the final address, final status 200 unless noted).**
- `https://www.statesideexplained.com/` → `https://statesideexplained.com/` (200, canonical equals the final URL)
- `https://www.statesideexplained.com/usps-mail-forwarding-how-long/` → same path on the apex (200, canonical equals)
- `https://www.statesideexplained.com/category/postal-service-and-stamps/` → same path on the apex (200, canonical equals)
- `https://www.statesideexplained.com/?s=usps` → `https://statesideexplained.com/?s=usps` (200, query kept)
- `http://www.statesideexplained.com/` → `https://statesideexplained.com/` (200)
- `https://www.statesideexplained.com/robots.txt` → apex `robots.txt` (200, text/plain, content as before: disallows `/wp-admin/`, allows `admin-ajax.php`, `Sitemap: https://statesideexplained.com/wp-sitemap.xml`)
- `https://www.statesideexplained.com/sitemap_index.xml` → apex `sitemap_index.xml` (200; lists `post-sitemap.xml`, `page-sitemap.xml`, `category-sitemap.xml`, all on the apex)
- Extra: `https://www.statesideexplained.com/about/` → apex `/about/` (200); a nonexistent path on `www` → the same path on the apex with the WordPress 404 page (404 preserved, no redirect to the home page).
- No redirect loop appeared in any of these (every navigation ended on a loaded apex page).

**Apex unchanged (scripted fetch, no cookies, no redirect following, cache bypassed).** Home, the 12 posts, About, Privacy Policy, the 3 category pages: all 200 with no redirect; canonical equals the requested URL on all 18; robots meta `index, follow` (posts and pages also `max-snippet:-1,...`) as before. Apex `robots.txt` and `sitemap_index.xml`: 200, no redirect. Site Address and WordPress Address were not touched. No page content hash was compared (no baseline hash was stored), so "unchanged" means status, canonical and robots meta only.

**DNS (DoH, dns.google).** `www` now answers with Cloudflare proxy addresses (104.21.31.107, 172.67.176.57), no CNAME is exposed, i.e. it is proxied; the apex still answers `31.170.160.71` (DNS only, unchanged). Mail records preserved: MX route1 / route2 / route3 `.mx.cloudflare.net` (three records); SPF `v=spf1 include:_spf.mx.cloudflare.net ~all`; DKIM at `cf2024-1._domainkey` present (`v=DKIM1; h=sha256; k=rsa; p=...`); the `google-site-verification` TXT (Search Console) is also present. A mail delivery test to `hello@` was not repeated.

**Result.** Final-destination, query-string, http→https, `robots.txt` and sitemap criteria met; apex unchanged; mail DNS records preserved. Not verified: 301 (versus 302/308) and the single-hop count. Still open: that `curl` check by the user; Search Console may still show `www` URLs in its reports for a while (no action). Note: `docs/pilot-evaluation.md` table E row "`www` 주소" still says the address does not open (written before this change); update it at the 1-week checkpoint. Counts unchanged: published 12 posts, 2 pages; ready 0; draft 0.

## 2026-10-08 — `www` redirect: 301 status and single hop confirmed (user-run curl)

The user ran `curl.exe -sIL` from their own computer (output pasted in chat, 2026-10-08 06:18 GMT) and so closed the gap left in the previous entry. Results (source: user-run command; Claude did not run it):

| Request | Hop 1 | Hop 2 |
|---|---|---|
| `https://www.statesideexplained.com/usps-mail-forwarding-how-long/` | `301 Moved Permanently`, Location `https://statesideexplained.com/usps-mail-forwarding-how-long/` (Server: cloudflare) | `200 OK` (Server: LiteSpeed, `X-LiteSpeed-Cache: hit`) |
| `https://www.statesideexplained.com/?s=usps` | `301`, Location `https://statesideexplained.com/?s=usps` (query kept) | `200 OK` (not cached: `no-cache` headers on search) |
| `http://www.statesideexplained.com/` | `301`, Location `https://statesideexplained.com/` (straight to https apex, no intermediate http hop) | `200 OK` (cache hit) |

Success criteria from the procedure are now all met: 301 (not 302/308), exactly one redirect hop in each case, query string kept, final status 200, no loop, apex pages/canonical/`robots.txt`/`sitemap_index.xml` unchanged (previous entry), mail DNS records preserved (previous entry). Cloudflare's reporting headers in the output were not copied into the repository. `docs/pilot-evaluation.md`: table E row "`www` 주소" and the section 9 line on `www` were updated to this state. Remaining open items elsewhere: domain renewal date at the registrar, favicon (404), optional DMARC, Gmail send-as, two-factor authentication on the hosting account, the 1-week checkpoint (on or after 2026-10-14), DST source re-check before 2026-11-01, 4-week evaluation (on or after 2026-11-04). Counts unchanged: published 12 posts, 2 pages; ready 0; draft 0.

## 2026-10-13 — Homepage and navigation redesign: design decided, nothing applied

Context: the user is concerned that a site made only of articles and diagrams looks like an AI-generated blog (reference: the CleanSheetHQ homepage, which has an intro, category groups, a menu and a footer). Claude looked at the current homepage (read-only): it is the default "Blog" listing, with no intro, no category grouping and no header menu, and it shows full article text. This is treated as a structure problem (also duplicate full text on the homepage), not decoration. No change has been made to WordPress or the theme. Implementation starts only after the 1-week Search Console values (on or after 2026-10-14) are recorded in `docs/pilot-evaluation.md`, and each step needs the user's approval.

**Decisions by the user (2026-10-13).**
1. Homepage: build a new static Page and set it as the homepage (URL `/` unchanged). Consequence to handle: the homepage moves from the post sitemap to the page sitemap, so its Rank Math title and meta description must be set.
2. Cards show the real publication date in small text (no invented or backdated dates; all 12 posts are dated 2026-10-07, so the same date repeats).
3. Accent colour: dark teal `#2F5D62`; white background; no flag/seal/government-style imagery.
4. Intro copy: first check all 12 posts for a sources list and a stated check date; only claims that are true for all 12 stay in the final text. Draft: "Stateside Explained answers practical questions about U.S. mail, airport rules, and the calendar. Each article is based on official sources, lists them at the end, and says the date we checked them. This is an independent site and is not affiliated with USPS, TSA, or any government agency. For anything that affects your travel or mail, check the agency's own page." No operator name, credentials, testimonials or "expert" wording.
5. AI-use wording: not added to About for now.
6. Post-bottom links, first round: only `More in [category] →`. Same-category previous/next only if the default blocks can actually restrict it to the same category; Claude checks this and proposes it separately. Hand-picked related links in post bodies wait until after the 4-week evaluation (separate approval, edits published posts).

**Layout agreed.** Homepage: short intro, then three category sections (Airport security rules, Postal service and stamps, US dates seasons and holidays; names to be confirmed against the existing categories; the assignment of the 12 posts is inferred from slugs and must be checked), 4 text cards each in 2 columns on desktop and 1 on mobile; each card has category label, title link, excerpt of about 25-30 words taken from the first paragraph (no change to post bodies), small date, "Read →"; thin border, no shadow, no card images in round one; a link to the category archive per section. Category filter in the list blocks must set both `categoryIds` and `taxQuery` (lesson from CleanSheetHQ). Header: a hand-built menu of three category links (not an automatic page list, which caused the About/Privacy side effect on 2026-10-08), labels such as `Airport rules · Mail & stamps · Dates & holidays`; About and Privacy stay in the footer only; check the mobile menu button. Also check that category archive pages show excerpts and not full text.

**Planned order (each step with approval).** (1) Check the 12 posts for sources and check dates, finalize intro. (2) Build the static homepage as a draft, review, publish, purge LiteSpeed cache. (3) Header menu. (4) Date and `More in [category] →` on the post template. (5) Logged-out verification of the 12 posts, homepage, categories, About and Privacy, then a decision-log entry and local commit. Post bodies are not edited in this round. Pilot note: the homepage change does not alter post pages and every post stays linked from the homepage; record the change date next to the 1-week and 4-week observations.

## 2026-10-13 — New-article work resumed: article 13 selected (alcohol on a plane); brief, sources, draft and Gate 1 done

**User instruction (2026-10-13).** The 1-week checkpoint stays as planned (record the Search Console values on or after 2026-10-14), but new-article writing restarts today. Today: research 2-3 candidates for the 13th article from official sources, pick the safest evergreen question, take it to brief and draft. Thanksgiving articles may be prepared as drafts, but their publication requires re-reading this year's TSA/USPS notices. The homepage restructure still waits for the 1-week values.

**Candidates read (official pages opened in the built-in browser on 2026-10-13).**
1. Alcohol on a plane: TSA "Alcoholic beverages" (updated Feb 20, 2025), FAA PackSafe "Alcoholic Beverages" (updated Apr 13, 2026), 49 CFR 175.10(a)(4) on eCFR (title 49 up to date as of 10/08/2026). Short sources that agree on every number. **Selected.**
2. Lighters on a plane: five TSA pages with type-specific rules and special instructions; more nuance, overlaps the power-bank material. Kept as `idea` (reserve), row 17.
3. What is a ZIP+4 code: no clear consumer-facing official explainer; recorded as rejected with the reason.

**Selected: `alcohol-on-a-plane-tsa-faa`** ("Can You Bring Alcohol on a Plane? What TSA and the FAA Say", focus keyword `can you bring alcohol on a plane`, lane airport security rules, rule-type: mandatory re-check). Files: `research/briefs/`, `research/sources/`, `content/drafts/`, `editorial/qa/` (all `alcohol-on-a-plane-tsa-faa.md`). The draft is about 800 words including front matter. Quoted source statements were tested by script against the live pages (TSA 11 of 11, FAA 9 of 9, eCFR 6 of 6). Gate 1: 20 of 20 claims pass. Careful points: the article states **no rule for beverages over 70% alcohol** (the FAA page text under "Alcoholic Beverages Over 140 Proof" has a definition and a regulation link but no rule, and the TSA page is silent; the regulation's exception, as written, covers up to 70% alcohol by volume); "alcohol" (TSA) versus "alcohol by volume" (FAA, regulation) is said once; the 3-1-1 article is linked once for the general carry-on rule.

**Status and limits.** Stage `draft`. Not sent to Gate 2, not approved, not on WordPress, not published. No diagram or image alt text yet (front matter `pending`). Search demand and competition not measured. Post-pilot article: it is **not counted** in the pilot 12; if it is published during the pilot window, note its publication date next to the 1-week and 4-week observations. The 13th article does not change the pilot result, which is read from the 12 `published` rows only.

**Thanksgiving briefs.** Rows 8 (`tsa-thanksgiving-food-carry-on`) and 12 (`usps-post-office-thanksgiving`) now carry the condition in `docs/content-backlog.md`: draft preparation is allowed, but before any publication the 2026 TSA / USPS notice must be re-read (mandatory), not the 2025 text.

**Access note.** The built-in browser needed one-time access grants for ecfr.gov (two page loads); no other site-level changes were made. Counts: published 12 posts, 2 pages; ready 0; draft 1 (post-pilot); briefs 2 deferred; ideas 2.

## 2026-10-13 — Article 13 (alcohol-on-a-plane-tsa-faa) revised: over-70% rule stated, diagram and alt text made, Gate 1 re-run

**User instruction (2026-10-13).** Before Gate 2, add the over-70% beverages: using TSA's "Alcoholic beverages over 140 proof" entry and the FAA's official guidance, state in the body, table, source notes and Gate 1 that beverages over 70% alcohol (over 140 proof) are not allowed in carry-on or checked bags. Confirm that the 5 L for over 24% up to 70% is a total per passenger, limit the 24%-or-less wording to a scoped statement such as "TSA: no separate alcohol limit for checked bags", keep the airline-check line, then make the diagram and alt text and re-pass Gate 1; the user will request Gate 2 on the resulting commit.

**What was checked (2026-10-13).**
- TSA "Alcoholic beverages over 140 proof" (page shows "Last Updated on February 20, 2025"): "Carry On Bags: No", "Checked Bags: No", the definition (more than 70% alcohol, including grain alcohol and 151 proof rum), a reference to 49 CFR 175.10(a)(4). Opened in the built-in browser; 7 of 7 quoted statements found by script.
- FAA PackSafe web page "Alcoholic Beverages" (Apr 13, 2026): re-checked; the heading "Alcoholic Beverages Over 140 Proof" and the regulation link exist, but the page text states **no rule**. My earlier assumption that this page states the prohibition was wrong and is corrected in the article ("its text does not state a rule").
- FAA PackSafe printable chart (PDF, "Updated: 11/14/25"): row for over 140 proof says "Not allowed in Carry-On or Checked Bags"; under 140 proof: unopened retail packaging, 5 L per packaging and 5 L total per passenger, 100-ml carry-on footnote. **Read limit:** the PDF would not render in the browser pane (empty text, screenshot timeout), so it was read twice through a document-reader tool; the two reads agree. It was **not** opened directly and **not** script-tested. A direct open is mandatory before approval.
- 49 CFR 175.10(a)(4) (eCFR, up to date as of 10/08/2026): exception covers not more than 24% ABV, or more than 24% and not more than 70% in unopened retail packagings not exceeding 5 L, carry-on or checked, total net quantity 5 L per person. The article says the regulation's exception covers up to 70% and does **not** say the regulation itself prohibits stronger beverages.

**Changes in the article.** Lead and table now state the over-70% prohibition, attributed to TSA (lead) and TSA plus the FAA chart (section). New section "The 5-liter limit is a total per passenger" (TSA per passenger; FAA per packaging and total per passenger; regulation total net quantity per person). The 24%-or-less section is scoped: TSA's statement is about checked bags only, it does not change the carry-on limit or speak for any airline; the table row says TSA sets no separate alcohol limit for checked bags. The airline-check sentence is kept. Sources list: five pages. Meta description (134 characters) and alt text (313 characters) updated. Diagram `assets/raw/alcohol-on-a-plane-tsa-faa.svg` and `assets/optimized/alcohol-on-a-plane-tsa-faa.png` (1200 x 2286) made and viewed.

**Gate 1 (Claude, re-run).** 23 of 23 claims and 5 of 5 image checks pass; one open caveat (the FAA chart PDF read method; the over-70% rule is also stated by TSA's own entry). Files updated: brief, source notes (S4, S5 added), QA record, backlog row 16.

**Status and limits.** Stage `draft`. Not sent to Gate 2 by Claude, not approved, not on WordPress, not published; post-pilot, not counted in the pilot 12. Mandatory before approval: direct open of the FAA chart PDF and re-read of all five pages.

## 2026-10-13 — Article 13: pre-Gate-2 self-check by the writer; three wording fixes applied (not a Gate 2 pass)

**Context.** After commit `6ff8034`, Claude (the article's writer) checked the four points the user listed. This is a **self-check and is not recorded as Gate 2**; the independent Gate 2 is done by the user's other reviewer on the new commit, against the repository's actual draft, QA record and PNG.

**Decisions by the user (2026-10-13).** (1) Diagram: card title "over 24% to 70%" becomes "over 24% up to 70%". (2) Body: "without a quantity limit" becomes "does not state a quantity limit". (3) Alt text: include the "On board" card and the airline-check line, kept near 400 characters (now 402). (4) The focus keyword is not forced into the meta description or first sentence; the title and H1 carry it. (5) The FAA printable chart PDF stays a supporting source for this article; a direct open of the PDF is required right before publishing (the over-70% rule also rests on TSA's own entry). (6) Claude commits and pushes this revision and reports only the new SHA; the user explicitly asked for the push this time.

**Applied.** SVG and PNG regenerated (1200 x 2286, 115,201 bytes) and viewed; draft, alt (front matter and embed), QA record (Gate 1 re-run result unchanged: 23 of 23 claims, 5 of 5 image checks; new self-check section; Gate 2 still "not done"), brief and backlog row updated.

## 2026-10-13 — Article 13 (alcohol-on-a-plane-tsa-faa): independent Gate 2 PASS on `33aea2b`; conditions before `ready`

**Result (user-reported, 2026-10-13).** ChatGPT's independent Gate 2 on commit `33aea2b`: **PASS**. No change requested to the body, SEO, the diagram SVG or the alt text. Recorded in `editorial/qa/alcohol-on-a-plane-tsa-faa.md` and backlog row 16. The reviewer's own text is not stored in the repository; this entry records the result as relayed by the user.

**Stage.** Still `draft`. Not approved for `ready`, not on WordPress, not published. Post-pilot article, not counted in the pilot 12.

**Conditions kept (user decision).** Before the user approves the move to `ready`, re-read five pages: TSA "Alcoholic beverages", TSA "Alcoholic beverages over 140 proof", the FAA PackSafe web page, eCFR 49 CFR 175.10, and the FAA PackSafe printable chart. **The FAA PDF must be opened directly in a browser.** If it cannot be opened, the article is not published. A changed or missing statement sends the draft back to Gate 1. The same re-check is repeated right before publishing.

## 2026-10-13 — 1-week Search Console values recorded (user screenshots, 5)

**Source and timing.** Five Search Console screenshots sent by the user on 2026-10-13 (source label `사용자`), one day before the planned "on or after 2026-10-14" checkpoint. Search Console data in them runs only to 2026-10-10 ("last updated 9 hours ago"). Treated as the 1-week values; if the user wants a fresh read on or after 2026-10-14, add a second reading rather than overwriting. Recorded in `docs/pilot-evaluation.md` (table E "1주 점검" column, table B, checklist 5-1 and 5-3). Property: `statesideexplained.com` (domain property).

**Values.**
- Sitemaps: `sitemap_index.xml` submitted 2026-10-08, status **Success**, last read 2026-10-10, "sitemap index processed". Children: `category-sitemap.xml` 3 URLs (read 10-11), `page-sitemap.xml` 3 URLs (read 10-12), `post-sitemap.xml` 13 URLs (read 10-13). Discovered pages **19**, videos 0.
- Performance (web, window "3 months", data 2026-10-07 to 10-10): **clicks 0, impressions 496, CTR 0%, average position 16.2**. Queries: 103 rows; top `thanksgiving 2026` (227 impressions), then `cuando cae thanksgiving 2026` 8, `first day of winter 2026` 7, `fecha de thanksgiving 2026` 6, `start of winter 2026` 6; all with 0 clicks.
- Pages tab (impressions, clicks all 0): `thanksgiving-2026-date` 274, `first-day-of-winter-2026` 84, `usps-hold-mail-how-it-works` 53, `federal-holiday-weekend-observed` 36, `forever-stamp-how-it-works` 13, `usps-mail-forwarding-how-long` 12, `daylight-saving-time-end-2026-us` 9, `tsa-3-1-1-liquids-rule` 7, `real-id-to-fly-what-tsa-accepts` 5, home 3. The 10 rows sum to 496. Listed as 11 rows; the 11th was not visible.
- Home URL inspection (`https://statesideexplained.com/`): "URL is on Google", page indexing "page is indexed", HTTPS fine. Last-crawl date and canonical were collapsed on screen, not recorded. A "Request indexing" link is shown.

**Not received / not verified.**
- Pages (indexing) report: indexed / not indexed counts and reasons.
- URL inspection for the 12 posts (only home was sent), so table B's index, last-crawl and canonical columns stay empty.
- Content of the notification badge ("3") shown top right on every screen; Security and manual actions report.
- `power-bank-on-a-plane-tsa-faa`, `tsa-precheck-what-it-changes` and `usps-informed-delivery-how-it-works` are not among the 10 visible Pages rows; recorded as `—`, not as 0.
- The 7-day filter was not used (window was 3 months, which for a site live since 2026-10-07 covers the same days, assumed not verified).

**Open item.** `page-sitemap.xml` lists 3 URLs while the repo counts 2 pages (About, Privacy). The third URL is unknown from the screenshots. Post-sitemap 13 is consistent with "home + 12 posts" (Claude's inference, URL list not compared). Both matter for the homepage step (the home moves from the post sitemap to the page sitemap).

**Reading (Claude, not a decision).** One week is too early to judge: impressions exist, no clicks, nothing in these numbers says to change a post. Over half of the impressions (274 of 496) sit on the Thanksgiving date article, and the Spanish and "start of winter" queries show seasonal date queries are the first to be shown. The 12 posts' pass/fail thresholds for the 4-week evaluation are still undecided.

**Next (needs the user's approval each step).** Homepage restructure step 1: check the 12 posts for a sources list and a stated check date, then finalize the intro copy. No WordPress or theme change has been made.

## 2026-10-13 — Open item closed: public sitemap URLs checked against the 19 discovered

Claude opened the three child sitemaps in the built-in browser (logged out). `post-sitemap.xml` (13): `/` plus the 12 posts of table A. `page-sitemap.xml` (3): `/`, `/privacy-policy/`, `/about/` (last mod 2026-10-08 05:35 UTC). `category-sitemap.xml` (3): `/category/us-dates-seasons-holidays/`, `/category/airport-security-rules/`, `/category/postal-service-and-stamps/`. So the third page-sitemap URL is the home page, which is listed in both the post and the page sitemap: the 19 shown by Search Console counts it twice (18 unique URLs). Correction to the entry above: my inference that the home moves from the post sitemap to the page sitemap only after the redesign is not needed to explain the count; the home is already in both. Not a defect that was changed or fixed here; recorded for the homepage step (check what the sitemap lists after the static front page is set).

## 2026-10-13 — Search Console follow-up screenshots: second home indexing request; message list

**Source.** Two more user screenshots, 2026-10-13 (`사용자`).

**Home indexing request (second).** The home URL inspection screen shows the "Indexing requested" dialog ("URL added to the priority crawl queue; submitting repeatedly does not change the queue position or priority"). The dialog appears only right after the click, so the request is dated to the screenshot (2026-10-13), not stated on screen. This is the second request for the home page (first: 2026-10-08, user-reported). Claude had advised not pressing it; recorded as a fact, no harm assumed. Still no request for any of the 12 posts is known.

**Message list (3, all unread).**
1. 2026-10-12, type "page indexing": "New reason is preventing pages on statesideexplained.com from being indexed" (Korean title as shown in the screen). **The body, which names the reason and the affected URLs, has not been seen.** Until it is opened, nothing is known about which pages or why; this is not interpreted here.
2. 2026-10-11, general: Google Search traffic monitoring for the site.
3. 2026-10-08, general, sent directly: tips on raising the site's visibility.
No security-issue or manual-action message appears in the list (the Security and manual actions reports themselves were not seen).

**Needed next.** The body of message 1 and the Pages (indexing) report (indexed / not indexed counts and the reasons list). Table E rows for those stay `—`.

## 2026-10-13 — Pages (indexing) report and message bodies received; Claude's check of the 18 sitemap URLs

**Received (`사용자` screenshots, 2026-10-13).** Pages report "all known pages", last updated 2026-10-09: **indexed 12, not indexed 9 (4 reasons)**: "Page with redirect" 3 (source: website), "Excluded by 'noindex' tag" 2 (website), "Discovered – currently not indexed" 3 (Google systems), "Crawled – currently not indexed" 1 (Google systems); validation "not started" for all. Message 1 (2026-10-12) says the two new reasons are "Page with redirect" and "Excluded by 'noindex' tag"; no URLs are named. Message 2 (2026-10-11): Google Search impressions started being collected on 2026-10-09. Message 3 (2026-10-08): domain property verification and getting-started tips. No manual-action or security message in the list.

**Not known.** Which URLs are the 12 indexed and which are the 9 not indexed (the report's per-reason URL lists were not sent). So the 12 posts' individual index status is still unknown.

**Claude's check (read-only, built-in browser, same-origin fetch, logged out, 2026-10-13).** All 18 unique URLs of the three sitemaps (home, About, Privacy Policy, 3 category pages, 12 posts) return 200, declare `index, follow` in the robots meta and a self-referencing canonical, and send no `X-Robots-Tag` header. So none of the sitemap URLs is a "noindex" or canonical-pointing-elsewhere page. Pages that do carry `noindex` today: `/author/admin/` (200, "follow, noindex", the author archive whose link was removed from post bylines on 2026-10-08, JSON-LD still has some URLs) and `/author/stateside-explained/` (404, "follow, noindex"). These are candidates for the 2 noindex pages, **not confirmed** (the report's URL list is needed). The 3 "Page with redirect" URLs are most likely the non-canonical `www` or `http` variants that the 2026-10-08 Cloudflare 301 rule redirects, again **not confirmed**.

**Reading (Claude, not a decision).** Nothing seen so far points at a problem with the 12 posts: they are indexable, in the sitemap and canonical to themselves. "Discovered" and "Crawled – currently not indexed" (4 URLs) are common states for a one-week-old site and are recorded as observation, not as a defect. No change made to WordPress, the theme or Search Console; no indexing request for any post.

**Next.** The user clicks each of the four reasons in the Pages report and sends the URL lists (9 URLs in total); then the table E rows get filled and the 12 posts' individual status is settled.

## 2026-10-13 — Pages report: URLs behind each "not indexed" reason (user screenshots)

**Received (`사용자`, 2026-10-13; report last updated 2026-10-09; "first detected" 2026-10-10 for all four reasons).**
- **Page with redirect (3):** `http://www.statesideexplained.com/` (last crawl 10-10), `https://www.statesideexplained.com/` (10-10), `http://statesideexplained.com/` (10-08). These are the non-canonical address variants that the 2026-10-08 Cloudflare `www` → apex 301 rule and the http → https redirect send to `https://statesideexplained.com/`.
- **Excluded by 'noindex' tag (2):** `https://statesideexplained.com/author/admin/` (10-10) and `https://statesideexplained.com/?s={search_term_string}` (10-08). The first matches Claude's own check earlier today (`follow, noindex`). The second is the literal search-URL template (`{search_term_string}`), which comes from a site-search structured-data entry, not a real search; search result pages are normally `noindex`.
- **Discovered – currently not indexed (3):** `/power-bank-on-a-plane-tsa-faa/`, `/tsa-precheck-what-it-changes/`, `/usps-informed-delivery-how-it-works/`. Last crawl "not applicable": Google knows the URL (from the sitemap) but has not crawled it yet. These are exactly the three posts that had no impressions in the Pages tab of Performance.
- **Crawled – currently not indexed (1):** `https://statesideexplained.com/comments/feed/` (10-09), the WordPress comments feed.

**Reading (Claude, not a decision).** Nothing here is a defect to fix: three redirects, two intended noindex pages and a feed are expected states; none of the four is one of the 12 posts. Only the three "discovered" posts are a pilot observation: **3 of 12 posts not yet crawled as of the report date**. The other 9 posts appear in no "not indexed" list and all 9 had impressions in Performance, so they are very likely among the indexed 12 (inference: the indexed 12 URL list was not seen). Not changed: no indexing request, no WordPress or theme edit. Whether to request indexing for the 3 uncrawled posts is left open (a request would change the "natural discovery" observation); the user decides, at the latest at the 4-week evaluation. The next Pages report update (and a second reading on or after 2026-10-14) will show whether they get crawled.

**Closed from earlier today.** The message of 2026-10-12 ("new reasons: page with redirect and noindex") is explained by the first two items. The 2-noindex and 3-redirect candidates named in the previous entry are confirmed (noindex: author archive and the search-URL template; redirect: www and http variants).

## 2026-10-14 — 1-week checkpoint, second reading (user screenshots, 9)

**Received (`사용자`, 2026-10-14).** Performance (web, 7 days and 3 months give the same numbers): **clicks 0, impressions 710, CTR 0%, average position 15.1** (first reading, 2026-10-13: impressions 496, position 16.2). Chart covers 2026-10-07 to 2026-10-11, "last updated 10 hours ago". Top queries (7 days): `thanksgiving 2026` 249, `cuando es thanksgiving 2026` 32, `fecha de thanksgiving 2026` 11, `first day of winter 2026` 10, `winter kab se start hoga 2026` 8; all with 0 clicks. Pages (indexing) report unchanged and **still "last updated 2026-10-09"**: indexed 12, not indexed 9 (redirect 3, noindex 2, discovered 3, crawled 1), same URL lists as the first reading. Sitemaps: `sitemap_index.xml` success, last read 2026-10-10, 19 discovered (unchanged). The notification badge is gone (messages read).

**Not received.** The list of the 12 indexed URLs; per-post impressions for the 7-day view.

**Reading (Claude, not a decision).** The Pages report has not refreshed since the first reading, so there is no new information about the three posts Google has discovered but not crawled (`power-bank-on-a-plane-tsa-faa`, `tsa-precheck-what-it-changes`, `usps-informed-delivery-how-it-works`). Impressions rose (496 to 710, data one day longer), clicks stay 0. Nothing here asks for a change to a post, WordPress or Search Console. Recorded in `docs/pilot-evaluation.md` as a second reading below table B; the first reading was not overwritten. Suggested next look at the Pages report: when its "last updated" date moves past 2026-10-09 (not before about 2026-10-16), then decide whether to ask for indexing of the three posts.

## 2026-10-14 — Homepage restructure, step 1: do the 12 posts list sources and a check date? (read-only)

**Scope (user instruction, 2026-10-14).** Check only whether each of the 12 published posts really has a source list and a stated check date. No change to WordPress, the theme or any post. The user will finalize the intro copy from this result. Method: Claude, logged out, built-in browser, same-origin fetch of the 12 post pages on 2026-10-14; the "Sources" section and the date text were read from the page HTML. Not changed: anything on the site; not checked: whether each source statement still matches the live agency page (that is the separate DST re-check before 2026-11-01 and the 4-week evaluation).

**Result: 12 of 12 have both.** Each post has an H2 "Sources" with linked official pages (33 links in total: 2 to 4 per post) and a sentence in that section saying when the pages were checked ("All pages were checked on ..."). Each also says "as of [date]" in the body. All 33 links are on government or agency domains: nist.gov, transportation.gov, govinfo.gov, opm.gov, aa.usno.navy.mil, ncei.noaa.gov, tsa.gov, faa.gov and USPS sites (usps.com, faq., pe., store., facts.usps.com). Sources lines also note the page's own update date where the page shows one, and say "no update date" where it does not. The About page already says: facts come from official sources, each article lists its sources at the end and says when they were checked, independent site not affiliated with USPS, TSA, NIST, DOT or any government agency.

| Post | Sources | Check date stated |
|---|---|---|
| `daylight-saving-time-end-2026-us` | 4 | October 6, 2026 |
| `federal-holiday-weekend-observed` | 2 | October 7, 2026 |
| `first-day-of-winter-2026` | 2 | October 7, 2026 |
| `thanksgiving-2026-date` | 2 | October 7, 2026 |
| `power-bank-on-a-plane-tsa-faa` | 3 | October 7, 2026 |
| `real-id-to-fly-what-tsa-accepts` | 3 | October 7, 2026 |
| `tsa-3-1-1-liquids-rule` | 2 | October 7, 2026 |
| `tsa-precheck-what-it-changes` | 3 | October 7, 2026 |
| `forever-stamp-how-it-works` | 4 | October 7, 2026 |
| `usps-hold-mail-how-it-works` | 3 | October 7, 2026 |
| `usps-informed-delivery-how-it-works` | 2 | October 7, 2026 |
| `usps-mail-forwarding-how-long` | 3 | **October 8, 2026** |

**Consequence for the intro draft.** The sentence "Each article is based on official sources, lists them at the end, and says the date we checked them" is true for all 12 as written. Do not say "updated" or give one shared check date: the dates differ (Oct 6, 7 and 8).

**Finding for the user to decide (nothing changed).** Eleven posts carry the publish time 2026-10-07 20:11 (US Eastern) on the site and the daylight-saving post is dated Oct 6, 2026 (corrected 2026-10-14 after the draft home page showed real card dates); a date shown on a card displays Oct 7 for the eleven. `usps-mail-forwarding-how-long` says its sources were checked on October 8, 2026, a day after that displayed date. The likely cause is the date convention: the check was written in the user's local date (Oct 8 in Korea, still Oct 7 in US Eastern time). A reader could see a check date later than the publish date. Options for later, each needing the user's approval because it edits a published post: leave as is (low risk), or word that date with its time zone. Cards with a real publish date show Oct 7 for eleven posts and Oct 6 for the daylight-saving post. The daylight-saving post's check date (Oct 6) is earlier than the publish date, which is normal.

**Next step (needs approval).** Finalize the intro copy from this result, then step 2: build the static homepage as a draft.

**User decision (2026-10-14).** Leave the one-day difference between the check date (Oct 8) and the displayed publish date (Oct 7) as it is; the real check date is not changed to match the publish date, and no time zone is added now. Intro copy is final: headline "Everyday U.S. questions, explained simply"; "Stateside Explained answers practical questions about U.S. mail, airport rules, and the calendar. Each article is based on official sources, lists them at the end, and notes the date they were checked." / "This is an independent site and is not affiliated with USPS, TSA, or any government agency. For information that affects your travel or mail, check the relevant agency’s current page."

## 2026-10-14 — Homepage restructure, step 2: static home page built as a WordPress draft (not published)

**Scope (user instruction).** Build the static home page as a WordPress draft only. No switch to public, and the existing public home address, posts and theme stay unchanged until the draft is reviewed.

**What was done.** Claude, signed in to wp-admin in the built-in browser, created a new Page: ID 56, slug `home`, status `draft`, title "Everyday U.S. questions, explained simply". Built with core blocks only (saved with no invalid blocks): the two confirmed intro paragraphs; then, for each category, an H2 heading with a 2 px bottom border in `#2F5D62`, a Query Loop (4 posts, ordered by title A to Z, not inheriting the main query; category set by both the category id and the tax query), a grid post template (columns from a 17 rem minimum width, so one column on a phone), and a link `More in <category> →` to the category archive. Each card is a bordered group: category label, post title (link), a 28-word excerpt, the real post date (small, grey), and `Read →`. Categories: Airport security rules (id 5), Postal service and stamps (id 6), US dates, seasons and holidays (id 4).

**Not changed.** The home setting (Reading: still the latest-posts home), the theme and templates, the header, any of the 12 posts, the Rank Math title and description for the new page, the sitemap, LiteSpeed cache. Nothing was published.

**Checked in the preview (`https://statesideexplained.com/?page_id=56&preview=true`, login required).** Text read from the rendered page: headline, both intro paragraphs, three sections with four cards each (12 cards, each with label, title, excerpt, date, `Read →`) and three `More in … →` links. Dates are the real post dates: Oct 6, 2026 for the daylight-saving post and Oct 7, 2026 for the other eleven. A narrow (phone-like) pane showed a single column of bordered cards. A desktop-width view was not measured separately; the user should look at it in their own browser.

**Observations for the user (not decided).** (1) Each card repeats the category label already given by the section heading; it can be removed from the home cards. (2) Cards are ordered by title A to Z, so the order is stable but not by date. (3) Excerpts are cut at 28 words with an ellipsis. (4) With only four posts per section and 4 to 4 posts per category, `More in … →` leads to the archive that lists all of the category.

**Needs the user's approval next.** Review the draft; then, in this order and each with approval: set the Rank Math title and description for the page; publish; set it as the static front page (Settings, Reading) and check that `/home/` redirects or is canonical and that the sitemap moves it from the post sitemap to the page sitemap; purge the LiteSpeed cache; then header menu (step 3), post template date and `More in [category] →` (step 4), logged-out verification (step 5).

## 2026-10-14 — Homepage draft (Page 56) revised after the user's review notes; still a draft

**User decisions (2026-10-14).** (1) Remove the category label from the home cards; keep the real date on each card. (2) Card order: keep the native Query Loop ordering by publish date, newest first. The user chose this over a "date, then title" rule: posts on the same day have different real publish times, newest-first is natural, no PHP or manual ordering is added, and new posts appear automatically. (3) Meta title and description set on the draft first: title `Stateside Explained | Everyday U.S. Questions, Explained Simply`; description `Official-source explanations of U.S. airport rules, postal services, and dates, with sources and checked dates.` (4) Do not publish `/home/` on its own. The user previews on PC and phone and checks three things (3 categories with 4 cards each; excerpt length and card heights; card, date and `Read →` readable on a phone). When satisfied the user says "홈 공개 진행", and Claude then does, in one flow: publish the home page, set it as the static front page, purge the LiteSpeed cache, and check canonical and sitemap for `/` and `/home/`.

**Changes made to the draft (Page 56 only; nothing public changed).** Post-terms (category label) removed from the three card templates; the three Query Loops ordered by date, newest first; Rank Math title and description set (read back from the preview HTML: `<title>` and `meta description` equal the values above; robots `index, follow` because the page is a draft preview and is not yet public). Found while measuring at 1280 px: the grid layout of the card lists had not been saved (cards showed in one wide column). Fixed by setting the post template layout to grid with a 17 rem minimum column width.

**Measured on the draft preview (Claude, logged in, emulated viewports).** 1280 px wide: two columns, four cards per section, 12 cards, no horizontal scroll; card heights within a row are equal (rows 254, 273 and 296 px tall), so the grid looks even. 375 px wide: one column, 12 cards, each 315 px wide with a 30 px left margin, card heights 249 or 269 px, date and `Read →` at 14 px, no horizontal scroll (the only element past the viewport edge is the WordPress admin bar user name, which logged-out visitors do not see). Excerpts are about 28 words plus an ellipsis. Order in each section now: Airport security rules: PreCheck, REAL ID, Power bank, 3-1-1; Postal service and stamps: Forwarding, Hold, Informed Delivery, Forever Stamp; US dates, seasons and holidays: Federal holiday weekend, Thanksgiving, First day of winter, Daylight saving (Oct 6, last). Visual check by the user on a real PC and phone is still pending.

**Not changed.** Home setting (Reading), theme, header, the 12 posts, sitemap, LiteSpeed cache. Nothing published.

## 2026-10-14 — Homepage published as the static front page (steps 2 to 4 of the homepage plan done)

**Approval.** The user previewed the draft on PC and phone, found no problem and said to proceed ("홈 공개 진행"): publish, set as static home, purge LiteSpeed cache, check canonical and sitemap for `/` and `/home/`, in one flow.

**Done (Claude, built-in browser, signed in to wp-admin).** (1) Page 56 (`home`, title "Everyday U.S. questions, explained simply", Rank Math title and description as set on the draft) changed from draft to published. (2) Settings, Reading: "Your homepage displays" changed from latest posts to a static page, homepage = page 56; posts page left unset; "Discourage search engines" stays off. Settings saved. (3) LiteSpeed "Purge All - LSCache" run; the notice "Notified LiteSpeed Web Server to purge all LSCache entries" appeared. Not changed: theme, header, the 12 posts (latest modified still 2026-10-07T20:11:36), About, Privacy.

**Verification (logged out, cache-busted, same-origin fetch without credentials).** `/`: 200, title `Stateside Explained | Everyday U.S. Questions, Explained Simply`, description as set, canonical `https://statesideexplained.com/`, `og:url` the same, robots `index, follow, max-snippet:-1, max-video-preview:-1, max-image-preview:large`, H1 "Everyday U.S. questions, explained simply", 12 cards, three `More in … →` links to the three category archives, no admin bar. `/home/`: 200 after a redirect to `/` (WordPress redirect), same canonical, so there is no duplicate under `/home/`. Sitemaps: `sitemap_index.xml` lists post, page and category sitemaps; the page sitemap now contains `https://statesideexplained.com/` (with About and Privacy Policy) and not `/home/`; the post sitemap lists only the 12 posts; the category sitemap lists the 3 categories; `robots.txt` still points to `sitemap_index.xml`. About, Privacy, a category archive, one post, the feed and search all return 200.

**Observations (nothing changed).** (a) `/page/2/` still returns 200 and shows the same home page (WordPress serves the front page for a paged URL) with canonical `https://statesideexplained.com/`, so it is a canonical duplicate; it is not in the sitemap and no link points to it. (b) The home page's JSON-LD includes an `Article` type, the same as About and Privacy (Rank Math's default for pages). It is harmless; a plain WebPage type would be tidier and can be changed in Rank Math if the user wants. (c) The home URL moved from the post sitemap to the page sitemap; Search Console will pick this up on its next sitemap read. No indexing request was made; the user's plan is to re-check the Pages report around 2026-10-16.

**Next (each needs the user's approval).** Step 3: hand-built header menu with the three category links (About and Privacy stay footer-only). Step 4: real date and `More in [category] →` on the post template (and check whether previous/next blocks can be limited to the same category). Step 5: logged-out verification and decision-log entry.

## 2026-10-14 — Homepage plan step 3: header menu with the three categories

**Approval.** The user pushed `32a86d0` and approved step 3: the header gets a hand-built menu with only the three category links; About and Privacy stay footer-only; afterwards verify line breaks, menu button and link behavior on PC and phone.

**Done (Claude, built-in browser, signed in).** (1) A new Navigation (wp_navigation, ID 62, title "Header categories") with three taxonomy links in this order and with the full category names: Airport security rules, Postal service and stamps, US dates, seasons and holidays (category archive URLs). The older Navigation (ID 5) was not touched or used. (2) The Header template part (`twentytwentyfive//header`, customized copy) now contains a Navigation block that references ID 62, small font, `overlayMenu: mobile` (menu button under 600 px). (3) After the first check showed the links wrapping badly between 600 and about 900 px (third link alone on a second line, site title on two lines at 800 px), the header's outer group was changed from no-wrap to wrap, so on a medium-width screen the three links move together onto one second row under the site title. (4) LiteSpeed "Purge All - LSCache" was run after each header change. Not changed: the 12 posts (latest modified still 2026-10-07T20:11:36), the page content, Footer, About, Privacy, theme files.

**Verified, logged out (fetch without credentials).** On the home page, About, Privacy, one category archive, one post and a search page: the header contains the site title plus exactly the three category links (same URLs), no About or Privacy link in the header, and the footer still has About and Privacy Policy once each. The three category URLs return 200.

**Verified, rendered (built-in browser, emulated widths, logged in; admin bar adds 32 px at the top).** 1280 and 1024 px: title and the three links on one line, no menu button, no horizontal scroll. 800 and 600 px: title on one line (single line, about 180 px wide) and the three links on one row below it, no menu button, no horizontal scroll. 375 px (phone): title on one line, only the menu button (24 x 24 px, label "Open menu"). Opening it shows the three links one under another; the close button works and releases the page scroll lock; tapping "Postal service and stamps" opened `/category/postal-service-and-stamps/` with the menu closed and the button back. Not tested: a real touch device or Safari; the three overlay links are 20 px tall with about 30 px spacing and the menu button is 24 px, which is the theme's default and small for touch.

**Left for the user to decide (not changed).** Longer labels make the 600 to 900 px header two rows tall; shorter labels (for example "Airport rules", "Postal service", "Dates and holidays") would keep one row longer, but category names were kept as they are. The theme's overlay link size and button size can be made larger if wanted.

**Next (needs approval).** Step 4: real date and `More in [category] →` on the post template; check whether previous/next blocks can be limited to the same category (proposed separately). Step 5: logged-out verification of the whole round and decision-log entry.

## 2026-10-14 — Homepage plan step 4: investigation only (same-category previous/next, date, `More in [category] →`); nothing changed

**User instruction.** Keep the header as it is (a two-row header at 600 to 900 px is fine; the 20 px menu link height is to be checked once on a real phone: text height or real tap area). Pushed `278d26f`. For step 4, first only investigate whether previous/next links limited to the same category are possible, then decide the date display and `More in [category] →` blocks in one go. No template change now.

**Method.** Read-only: read the custom `single` template (`wp_template`, ID `twentytwentyfive//single`), checked the block definitions available in this site (WordPress 7.1.3, Twenty Twenty-Five), and fetched the 12 posts logged out. No save, no template edit, no cache purge.

**Findings.**
1. Same-category previous/next is possible with a core block and no code. `core/post-navigation-link` has a `taxonomy` attribute (the editor option "Filter by taxonomy"); setting it to `category` makes the link go only to the previous (older) or next (newer) post in the same category. The template already has the two navigation links (`previous` and `next`, title shown, arrow style) inside a "Post navigation" group; only the attribute would be added to both.
2. Today's links cross categories. Live previous/next on all 12 posts matched exactly the order by publish time over all posts (checked against the data: 12 of 12), so e.g. a Postal post links to an Airport post. That also validates the model used for the prediction below.
3. Predicted same-category links (previous = older, next = newer; by exact publish time): Airport security rules, newest to oldest: PreCheck, REAL ID, Power bank, 3-1-1. Postal service and stamps: Forwarding, Hold, Informed Delivery, Forever Stamp. US dates, seasons and holidays: Federal holiday weekend, Thanksgiving, First day of winter, Daylight saving time. Each category has four posts, so every post has at least one link; the newest and the oldest of each category would show one link only (no next, or no previous). The block renders nothing at the end of a chain. The REST block renderer returned nothing for this block, so the same-category result is predicted from the data and from WordPress's adjacent-post rule, not yet observed on the live pages; it would be verified on all 12 posts right after applying.
4. `More in [category] →` can be built dynamically with `core/post-terms` (term: category) using its prefix `More in ` and suffix ` →`. The link covers the category name only; the words and the arrow around it are plain text. Posts have exactly one category each, so no separator shows. A fully linked phrase would need a fixed link per category, which cannot follow the post's category by itself.
5. The template already shows, below the title and image, the line "Written by Stateside Explained in [category link]" (post-author-name plus post-terms). It has no date. Dates on a post page currently appear only in the "More posts" list at the bottom, not for the post itself. A `core/post-date` block (format as on the home cards: "October 7, 2026"; Oct 6 for the daylight-saving post) can be added next to that line, or under the title.
6. The "More posts" section at the bottom is the same site-wide list of the four newest posts on every post (checked on two posts), including the current post itself when it is among them (the forwarding post lists itself). It cannot follow the post's category without code; the Query block has an option to exclude the current post (`excludeCurrent`) if wanted.

**Options for the decision (nothing applied).** Date: (a) add the date to the existing "Written by ... in [category]" line, (b) show it under the title above the featured image. `More in [category] →`: (a) after the post content and above the previous/next navigation, (b) replace the "in [category]" part of the byline with it (not recommended: the byline would repeat the same words). Previous/next: add `taxonomy: category` to both blocks. Risk: the template change applies to all 12 posts at once; post bodies are not edited; rollback is restoring the template to the content read above (the current template content was read and is unchanged). After applying: purge LSCache and check logged out all 12 posts for date, `More in [category] →`, same-category links, then record and commit.

## 2026-10-14 — Homepage plan step 4 applied: post template (date, `More in [category] →`, same-category previous/next, "More posts" removed)

**Approval.** The user pushed `674bf69` and approved the options from the investigation: date at the end of the existing byline as `· October 7, 2026`; `More in [category] →` between the end of the post content and the previous/next links; category restriction on both previous/next links; the whole "More posts" block removed (not only the current post excluded). Post bodies not to be changed; purge the cache; check all 12 posts logged out (category-only movement, link counts at the first and last post, date, mobile layout).

**Done (Claude, site editor, one save of the customized `single` template, `twentytwentyfive//single`).** (1) Byline group "Written by [author] in [category]": added a "·" paragraph and a post-date block (default format, e.g. `October 7, 2026`). (2) New post-terms block (category, prefix `More in `, suffix ` →`, small, semibold, link color `#2F5D62`) placed after the tags group and before the "Post navigation" group. (3) `taxonomy: category` set on both post-navigation-link blocks (previous and next). (4) The "More posts" pattern group (heading plus the site-wide four-newest Query Loop) removed. The template was parsed and re-serialized (no invalid blocks); the previous template text (7,035 characters) was kept in the browser session before saving; the template history in the site editor can also restore it. LiteSpeed "Purge All - LSCache" was run after saving ("Notified LiteSpeed Web Server to purge all LSCache entries"). Not changed: the 12 posts (latest modified still 2026-10-07T20:11:36), header, footer, About, Privacy, theme files, home page.

**Verification, logged out, cache-busted, all 12 posts (fetch without credentials; results compared with values computed from the post data).** Previous/next: 12 of 12 equal the predicted same-category link (previous = older, next = newer by publish time). Link count: the newest and the oldest post of each category show one link, the other six posts show two (Postal: Forwarding has previous only, Forever Stamp has next only; Airport: PreCheck previous only, 3-1-1 next only; Dates: Federal holiday previous only, Daylight saving next only). Byline: all 12 read `Written by Stateside Explained in [category] · [date]` with the date equal to the post date (Oct 6, 2026 for daylight saving; Oct 7, 2026 for the other eleven). `More in [category] →` present on 12 of 12, linking to the post's category archive, placed after the post content and before "Post navigation". "More posts" text absent on 12 of 12. Post body text identical to the REST-rendered content on 12 of 12; one H1 and a canonical link on each. Header (3 category links) and footer (About, Privacy) unchanged on the home page, About, Privacy, a category archive and a search page.

**Verification, rendered (built-in browser, emulated widths).** 1280 px: byline on one line (`Written by Stateside Explained in Airport security rules · October 7, 2026`), `More in …` aligned with the text column, two navigation links left and right. 375 px: the byline wraps to two lines (the category name and date on the second line), 42 px tall on all 12 posts; the navigation links sit side by side (about 120 to 170 px each) or one full-width link (256 to 295 px), no overflow of the navigation or byline.

**Finding outside this change (nothing changed).** At 375 px, 11 of 12 posts scroll sideways by 15 to 128 px (scroll width 383 to 503 px). The cause is a long official URL printed as a link in the body's "Sources" list (for example the FAA battery page URL), which cannot wrap. Only `real-id-to-fly-what-tsa-accepts` fits. This is not caused by this round (the navigation and byline do not overflow) and was probably present before; the earlier note about a "measuring artifact" for one post should be read as this real overflow. A fix would be either a CSS rule letting long link text wrap in the post content (a theme/CSS change) or shortening the visible URL text in the bodies (a post edit); both need the user's approval.

**Next.** Step 5: a final logged-out round (home, header, posts, About, Privacy) and decision-log entry were largely covered by the checks above; remaining: the user's own look on a real phone, including the 20 px menu link height and the sideways scroll above. Search Console: re-check the Pages report around 2026-10-16.

## 2026-10-14 — Sideways scroll on phones fixed with CSS (post bodies not edited)

**Approval.** The user pushed `4a2a0b3` and decided: fix the sideways scroll with CSS, do not edit post bodies; apply only to body links and not to header, menu or footer: `.wp-block-post-content a { overflow-wrap: anywhere; }`; then purge the cache and re-check the 12 posts at 375 px logged out (no sideways scroll; short links, body text, tables, previous/next links, header menu not broken).

**Done (Claude, site editor).** The rule was added as Additional CSS in Styles (the site's user global styles record, ID 4, `styles.css`; the record had no other customizations before). No theme file, no post and no template was changed. LiteSpeed "Purge All - LSCache" was run ("Notified LiteSpeed Web Server to purge all LSCache entries").

**Verification (logged out: HTML fetched without credentials and rendered in a 375 px frame; 12 of 12 posts).** No sideways scroll on any post (document scroll width equals the visible width, no element past the right edge); previous/next navigation and header do not overflow; the 8 to 9 tables (1 or 2 on seven posts) are about 300 px wide inside the 330 px content area. Computed `overflow-wrap`: `anywhere` on body links, `normal` on header and previous/next links; the footer's `break-word` is the theme's own and unchanged. Effect isolated by switching the rule off in the same frame: short link text (non-URL links) has identical size on all 12 posts, header, footer and navigation heights identical on all 12; only the printed source URLs now wrap, and the body grows by 0 to 102 px in height (two posts, `real-id-to-fly-what-tsa-accepts` and `usps-informed-delivery-how-it-works`, unchanged). The home page, About, Privacy and the category archives were not part of this check; the rule targets `.wp-block-post-content` only, which they use for body text but with no printed URL.

**Not checked.** A real phone or Safari; the user's own look at the 20 px menu link height and tap area remains.

## 2026-10-20 — 1-week checkpoint, third reading (Claude read Search Console directly; read-only)

**How.** The built-in browser pane is signed in to Search Console; Claude opened the domain property `statesideexplained.com` (after the user's pane access was granted) and only read the Pages report, the four reason lists, the indexed list and Performance (7 days, by page). Nothing was clicked that changes data: no indexing request, no validation, no setting. Details recorded in `docs/pilot-evaluation.md` ("1주 점검 3차 값").

**Result.** Pages report last updated 2026-10-12 (it had been 10-09). Indexed 12 (home, 9 posts, About, Privacy), not indexed 15 (noindex 3, redirect 3, discovered 6, crawled 3). Indexed posts: 9 of 12; **not yet crawled: `power-bank-on-a-plane-tsa-faa`, `tsa-precheck-what-it-changes`, `usps-informed-delivery-how-it-works`** (discovered, last crawl "not applicable"). The 6 new not-indexed pages are not posts: the 3 category archives (discovered through the category sitemap), 2 feeds (`/feed/`, `/author/admin/feed/`) and `/author/admin/page/2/` (noindex). Performance 2026-10-11 to 10-17: clicks 1 (`tsa-3-1-1-liquids-rule`), impressions 2,340, average position 12.8; per page: Thanksgiving 843, first day of winter 527, 3-1-1 341, Hold Mail 203, weekend holidays 142, Forever stamp 117, forwarding 100, DST 40, REAL ID 14, home 13, Privacy 1; none for the three uncrawled posts and About.

**Reading (Claude, not a decision).** First click; all nine crawled posts have impressions; three posts still uncrawled about 13 days after publishing (they were discovered on 2026-10-10). Nothing says a post, WordPress or Search Console needs a change. The new not-indexed items are expected states (archives not yet crawled, feeds, a noindex author page).

**Open decision for the user (nothing done).** Whether to request indexing for the three uncrawled posts now or keep observing until the 4-week evaluation (on or after 2026-11-04). Requesting would change the "natural discovery" observation; waiting costs time on three posts that Google already knows from the sitemap. Option for later: inspect only those three URLs in the URL Inspection tool (read-only view) to see the sitemap/discovery state before deciding.

## 2026-10-20 — URL Inspection of the three uncrawled posts (read-only; no indexing request)

**User decision (2026-10-20).** Do not request indexing now. First inspect the three uncrawled posts with the URL Inspection tool only (known-to-Google status, last crawl date, indexability, discovery path); do not press "Request indexing". Keep observing natural crawling until the 4-week evaluation (on or after 2026-11-04). Reasons given: the pilot should keep showing whether natural crawling continues after the sitemap submission and the home restructure; nine posts are already indexed and shown, and the first click happened; "not yet crawled" as of 2026-10-12 is not an error signal. The user pushed `7abdb36`.

**Method.** Claude, in the signed-in built-in browser, typed each URL into the Search Console inspection box (domain property `statesideexplained.com`) and read the result page. The "Test live URL" and "Request indexing" buttons were not clicked. Nothing in Search Console or on the site was changed.

**Result (all three the same, 2026-10-20).** Status: "URL is not on Google" with the reason **"Discovered - currently not indexed"**. Discovery path: Sitemap `https://statesideexplained.com/sitemap_index.xml`; referring page `https://statesideexplained.com/` (the home page). Last crawl: not applicable; crawl agent, crawling allowed, page fetch, indexing allowed: not applicable (never crawled, so these are not assessed yet); user-declared canonical and Google-selected canonical: not applicable. So Google knows each URL from the sitemap and from the home page, has not crawled it, and shows no error, block or noindex for it. URLs: `/power-bank-on-a-plane-tsa-faa/`, `/tsa-precheck-what-it-changes/`, `/usps-informed-delivery-how-it-works/`.

**One odd reading.** The first inspection of `/usps-informed-delivery-how-it-works/` said "URL is unknown to Google" with no referring sitemap or page; running the same inspection again a minute later returned the same "Discovered - currently not indexed" result as the other two (sitemap and home page as referrers). Treated as a momentary inconsistency of the tool, not a change of state; the Pages report (2026-10-12) also lists this URL under "Discovered".

**Reading (Claude, not a decision).** The discovery path is clean: the home page now links to the posts and the sitemap lists them, so nothing on the site side blocks crawling. The state is a Google crawl-queue matter, not a site problem. No change to a post, WordPress or Search Console is suggested. Next look: the Pages report again after its "last updated" moves past 2026-10-12, and the 4-week evaluation (on or after 2026-11-04); the decision on requesting indexing is left to that point.

## 2026-10-29 — Daylight saving post: source re-check before the November 1 change (no change needed)

**Request (user, 2026-10-29).** Re-check the published post `daylight-saving-time-end-2026-us` against NIST, DOT Daylight Saving Time, DOT Uniform Time and 15 U.S.C. § 260a: the November 1, 2026 end at 2:00 a.m., the clock going back to 1:00 a.m., the non-observing places and the legal rule. If nothing changed, record the re-check date in the QA record and this log and make a local commit only; do not change the body, WordPress or SEO settings.

**Done.** Claude opened each page in the built-in browser (this time as a real page load, not through a summarizing tool) and compared it with the QA record (`editorial/qa/daylight-saving-time-end-2026-us.md`, new section "Re-check before 2026-11-01"). Result: **no source changed.** NIST (updated Feb 9, 2026) still says DST ends November 1, 2026 at 2 a.m. local time and clocks go back to 1 a.m.; its non-observing list is unchanged (no Northern Mariana Islands; Navajo Indian Reservation observes DST). DOT Daylight Saving Time (Sept 3, 2025) still lists Hawaii, American Samoa, Guam, Northern Mariana Islands, Puerto Rico, the Virgin Islands and most of Arizona. DOT Uniform Time (July 15, 2026): the exemption, no-permanent-DST and no-power-to-change sentences are unchanged. 15 U.S.C. § 260a (govinfo 2024 edition): same rule, latest amendment still Aug. 8, 2005. All page dates are the same as on 2026-10-06 and 2026-10-07. The article body, front matter, WordPress post and SEO settings were not touched. Limit: the statute link in the article opens a PDF whose text the browser could not extract, so the HTML copy of the same section on govinfo was read.

**Status.** The follow-up item "before 2026-11-01, re-open S1 to S4" is closed. Remaining: nothing for this post unless a source changes before November 1; the 4-week evaluation (on or after 2026-11-04) is next.

## 2026-10-29 — Article 13 (alcohol on a plane): five official sources re-checked before the `ready` approval request; no change; post-pilot cadence noted

**Request (user, 2026-10-29).** Re-check the five official sources of `alcohol-on-a-plane-tsa-faa` against the draft (two TSA pages, the FAA web page, eCFR, the FAA PDF chart), open the FAA PDF directly, report "not verified" if it cannot be opened, and if nothing is off, record the re-check and ask for approval to move to `ready`. No WordPress upload and no publishing yet.

**Done.** Claude opened each page in the built-in browser and compared it with the draft and the source notes. **No source changed, no statement of the draft is contradicted.** TSA pages: still Last Updated Feb 20, 2025, same text (carry-on 3.4 oz/100 ml; checked yes; over 24% up to 70%: 5 liters per passenger, unopened retail packaging; 24% or less not subject to limitations in checked bags; over 70%: no in carry-on and checked). FAA web page: still last updated April 13, 2026, 5 L per packaging and 5 L total per passenger, no drinking on board unless served by the air carrier. eCFR 49 CFR 175.10(a)(4): word for word the same; only the page's "up to date as of" date moved (10/08/2026 to 10/27/2026). **FAA PDF: opened directly in the browser (9 pages), "Updated: 11/14/25", alcohol rows read on page 3 and unchanged.** This closes the caveat that had travelled with C17 since 2026-10-13. One observation only: the PDF file's HTTP "Last-Modified" header says 2026-05-14 while its printed date and the alcohol rows are unchanged. Details: `editorial/qa/alcohol-on-a-plane-tsa-faa.md` (new section), `research/sources/alcohol-on-a-plane-tsa-faa.md`, `docs/content-backlog.md` row 16. The article text, WordPress and SEO settings were not touched.

**Status.** Article 13 stays `draft`. Claude asked the user for approval to move it to `ready`; not moved until the user says so. The same five-page re-check (FAA PDF opened directly) is required again right before publishing.

**Post-pilot cadence (user, 2026-10-29).** After the pilot, new posts continue at a target of 1 to 2 per week, recorded separately from the 12 pilot posts, and adjusted to the real workload. Article 13 is a post-pilot post (not counted in the 12). Search volume and any crawl effect of a faster cadence are not stated as facts; they are not measured.

## 2026-10-29 — Article 13 (alcohol on a plane): approved to move to ready

The user approved moving `alcohol-on-a-plane-tsa-faa` to `content/ready/` on 2026-10-29, after the five-page source re-check (no source changed; FAA PDF opened directly) recorded above, and pushed `9d09a1a`. Claude moved the file from `content/drafts/` to `content/ready/` and set `status: ready`; the article text, front matter fields other than status, image and alt text are unchanged. Backlog row 16 stage `ready` (post-pilot, not counted among the 12) and the stage table (deferred or reserve: ready 1, draft 0) updated; QA record updated. Not on WordPress and not published: the WordPress upload and publishing are separate steps the user will request. Before publishing the five-page re-check is mandatory again, with the FAA PDF opened directly; if it cannot be opened, the article is not published.

## 2026-10-29 — Article 13 (alcohol on a plane): WordPress draft created (not published)

At the user's request Claude created the WordPress draft for `alcohol-on-a-plane-tsa-faa` from the `content/ready/` file as pushed (`0b87786`): post id 69, media id 68, slug, title, category Airport security rules, diagram with alt text (402 characters), Rank Math meta description and focus keyword, comments and pings closed. The pane's wp-admin session had expired at first; the user signed in again (Claude does not enter passwords). Checks: 21 valid blocks; body text equals the repository text (3,662 letters and digits) and the link URLs match; the image equals the repository PNG by hash (1200 x 2286, not scaled); Rank Math values re-read after a fresh load of the edit screen; one post with the slug; 404 when logged out. Mobile preview at 375 px: no horizontal scroll, table and diagram fit and read; byline, `More in Airport security rules →` and no comment form as on the other posts. Details in `editorial/qa/alcohol-on-a-plane-tsa-faa.md`. Not published. Preview: https://statesideexplained.com/?p=69 . Before Publish the five-page re-check is mandatory (FAA PDF opened directly). Counts: published 12 (pilot, unchanged); post-pilot ready 1 (with a WordPress draft).

## 2026-10-29 — Article 13 (alcohol on a plane): pre-publish re-check of the five sources (no change)

At the user's request, right before publishing, Claude re-read the five official pages as real page loads in the built-in browser: TSA "Alcoholic beverages" (11 of 11 statements present, Last Updated February 20, 2025), TSA "over 140 proof" (7 of 7, same date), FAA PackSafe web page (9 of 9, last updated April 13, 2026; the "Over 140 Proof" section still states no rule), eCFR 49 CFR 175.10(a)(4)(i) and (ii) (3 of 3 word for word; up to date as of 10/27/2026), and the FAA printable chart PDF, **opened directly** (page 3, "Updated: 11/14/25"; under 140 proof: unopened retail packagings, 5 L per packaging and 5 L total per passenger; over 140 proof: not allowed in carry-on or checked bags; file size and Last-Modified unchanged since the check earlier the same day). **No source changed.** WordPress draft 69 re-read: still draft, text equal to the repository. Nothing was changed or published. Record: `editorial/qa/alcohol-on-a-plane-tsa-faa.md`. Publishing is the user's step; if it happens on a later day the re-check is repeated.

## 2026-10-29 — Article 13 (alcohol on a plane): published; live QA passed; moved to `content/published/`

The user published `alcohol-on-a-plane-tsa-faa` (post 69) on 2026-10-29 at 02:01:16 site time and pushed `3fb0082` (the pre-publish re-check record). The first message said it was published but left the URL as a placeholder; Claude checked and found the post still `draft` and the URL returning 404, said so, and ran the live QA after the user confirmed publishing; the post was then `publish` and returned 200. Live URL: https://statesideexplained.com/alcohol-on-a-plane-tsa-faa/ .

**Live QA (Claude, logged-out request plus a 375 px phone render): passed.** Title, H1, body text (3,662 letters and digits), table (5 x 2), diagram (repository PNG, 402-character alt), six links (internal link once; five official pages), meta description, canonical, robots `index, follow`, category Airport security rules, structured data, comments and pings closed (no form, no pingback tag or header), post and category sitemaps, feed, home card, category archive: all as expected; no horizontal scroll on a 375 px screen. Details in `editorial/qa/alcohol-on-a-plane-tsa-faa.md`. Nothing was changed on WordPress.

**Records.** File moved to `content/published/` with `status: published`, `published_date: 2026-10-29`, `live_url`; backlog row 16 stage `published` (post-pilot, not counted); stage table: pilot 12 published, 1 post-pilot published. `docs/pilot-evaluation.md`: new rule and table F keep the 13th post apart from the 12 pilot posts; the 12 pilot values are not mixed with it.

**Observation (not changed, for the user).** The home page shows four cards per category. With the fifth airport-security post, `tsa-3-1-1-liquids-rule` (the oldest in that category, and the first post to get a click) is no longer among the home cards; it stays in the category archive, sitemap, feed and body links of two articles. Options are the user's to decide (nothing applied): (a) leave it, since the structure was frozen unless the real-phone check finds a problem; (b) raise the card count for that section; (c) record it and read the 4-week values with this fact in mind (recorded in `docs/pilot-evaluation.md`). Claude does not claim an effect on search or crawling in either direction.

**Counts.** Live: 13 (12 pilot + 1 post-pilot). Pilot 12 unchanged. Post-pilot cadence stays: target 1 to 2 new posts per week, adjusted to the real workload.

## 2026-10-29 — Home cards: keep the newest 4 per category (user decision)

After reading the live QA and the publish record for article 13 (and pushing `6e412d4`), the user decided to keep the home page as it is: the newest 4 cards per category. The fact that `tsa-3-1-1-liquids-rule` is no longer among the home cards stays as recorded in `docs/pilot-evaluation.md` (table F note) and is to be looked at together with the 4-week evaluation (on or after 2026-11-04). Nothing changed on the site. Any new post in a category with four or more posts will push the oldest card off the home page the same way; this is expected under the chosen setting.

## 2026-10-29 — Cadence back to 3 posts per week; candidate research (nothing drafted)

**User decision.** From now on the English blog targets 3 new posts per week, spread across the week rather than published at once. The 4-week evaluation (on or after 2026-11-04) and new-article work run in parallel. This replaces the earlier post-pilot target of 1 to 2 per week. Post-pilot posts stay recorded separately from the 12 pilot posts.

**Research done (no brief, draft or WordPress work started).** Three candidates were compared on official sources, overlap with live posts, reader question, difficulty and whether demand can be checked: A lighters (`lighters-on-a-plane-tsa`, row 17), B Veterans Day post office (`usps-veterans-day-post-office`, new row 18), C TSA medications (`tsa-medications-liquids-carry-on`, new row 19). Full record: `docs/next-candidates-2026-10-29.md`. Search demand cannot be confirmed with the tools available; Google Trends gives relative, coarse values only and these are labelled estimates. Recommended order: B first (deadline), then A (hardest, start sources early), then C (swap-in).

**Thanksgiving notices.** No 2026 USPS or TSA Thanksgiving release found as of 2026-10-29. Rows 8 and 12 stay deferred; the 2026 notices must be re-read before publishing (earlier user rule unchanged). USPS notice expected around mid-November (estimate); the TSA release probably comes too late for indexing before the holiday (estimate).

**Waiting for the user** to choose the candidate(s) before any brief or draft starts.

## 2026-10-29 — Candidate selection: B first, A in parallel, C checked only

**User decision.** Start with B (Veterans Day post office), and run A (lighters) sources and brief in parallel. For B, re-check whether USPS published its 2026 notice; if not, report what can be written from confirmed official evidence, do not use last year's notice as this year's operating information, and hold publication if the 2026 evidence is not enough. For A, define first what one article can say accurately. For C (medications), check against the existing health exclusion and do not write it now. The 3-posts-per-week target stays, with no shortcut on source checks or review.

**Done (no draft, no WordPress work).**
- B: no 2026 USPS Veterans Day notice as of 2026-10-29 (newsroom, RSS, Sept. 22 and Oct. 22 holiday releases, "Holidays & events" page, ELM 518.1). The standing page lists Nov. 11, 2026 but does not say open or closed. Brief written, on hold: `research/briefs/usps-veterans-day-post-office.md`.
- A: scope set (disposable and Zippo-type, arc/electronic and lithium-battery, torch, unabsorbed-liquid lighters, lighter fluid in one row; DOT special-permit mechanics out). FAA FAQ PDF (2013) opened directly. Source conflicts recorded (checked bags for disposable/Zippo-type: TSA vs FAA; number of lighters; torch lighters: 2013 FAQ vs current FAA and TSA pages). DOT-SP 14415 shows an expiration date of Feb. 28, 2017. Brief and nine source notes written; all quotes tested against source text: `research/briefs/lighters-on-a-plane-tsa.md`, `research/sources/lighters-on-a-plane-tsa.md`.
- C: conflicts with `docs/blog-c-site-structure.md` (common criterion 3 and the lane-2 exclusion "medication rules (close to a health topic)"); outside current criteria; not drafted. Details in `docs/next-candidates-2026-10-29.md`.

**Waiting for the user.** Approval of the A scope and the 2013 FAQ handling; the B hold or fold-in decision; whether to research non-health replacement candidates for the third weekly slot.

## 2026-10-29 — Lighters draft and Gate 1; B monitoring; third-slot research

**User decision.** Proceed with A (lighters) to a draft and Gate 1; record the older 2013 FAA FAQ in source notes and QA first and propose before it enters the body; do not state a current special permit that cannot be confirmed; report the checked-bag and cabin rules that cannot be set out clearly. For B, check the USPS notice until about Nov. 5 and hold publication if 2026 operations are not confirmed. C is out this week; research 2 or 3 non-health third candidates; mark unverified demand as not measured. Commit locally; no WordPress upload or publishing.

**Done.**
- A: draft `content/drafts/lighters-on-a-plane-tsa.md`, diagram (`assets/raw/lighters-on-a-plane-tsa.svg`, `assets/optimized/lighters-on-a-plane-tsa.png`, 1200 x 2319), Gate 1 in `editorial/qa/lighters-on-a-plane-tsa.md`: 32 of 32 claims pass as attributed statements; sources re-read after drafting. Four open points reported (checked bags for disposable and Zippo-type lighters, the DOT exemption, number of lighters, torch label). The 2013 FAQ and DOT-SP 14415 are not used in the body; a proposal for one dated sentence is in the QA and awaits the user. Gate 2 not run; not in `content/ready/`; no WordPress upload.
- B: re-checked again on 2026-10-29 (about 08:00 UTC): still no 2026 USPS Veterans Day notice (RSS newest item Oct. 22). Three in-session reminders set for 2026-10-30, 2026-11-03 and 2026-11-05 (each at 02:00 UTC) to re-check; the final one reports and recommends holding or folding into row 12 if there is still no 2026 notice. Nothing drafted.
- Third slot: three non-health candidates researched (rows 20 to 22 of the backlog; table in `docs/next-candidates-2026-10-29.md`): USPS Certified Mail, federal holidays 2027, TSA laptops at the checkpoint. Demand: Trends relative only; volume not measured.

**Waiting for the user.** Gate 2 request after the push; decision on the 2013 FAQ sentence; choice of third candidate; whether to start B drafting if a 2026 notice appears.

## 2026-10-29 — Gate 2 FIX on lighters; Certified Mail brief; 2027 holidays as a late-November candidate

**User decisions.** (1) Start the Certified Mail brief and source notes: legal effect is not covered; no fee until the official USPS price list is confirmed. (2) Record the 2027 federal holidays article as a late-November preparation candidate. (3) Do not add the 2013 FAQ sentence to the lighters article; send the current version to ChatGPT Gate 2. (4) Lighters Gate 2 result: **FIX**, base `50ce2d8`, five items.

**Done (local commits only; no ready move, no WordPress).**
- Lighters FIX applied (commit `318b5b2`): lead and table now show the FAA carry-on guidance first and split the disposable and Zippo-type row into carry-on and checked bags; TSA's checked-bag answer is shown as conditional (without fuel allowed; with fuel prohibited unless the DOT exemption applies, up to two in a DOT approved case) against the FAA chart's "Not allowed in Checked Bags"; the limit that no current DOT permit was confirmed is kept in the lead, table, body, diagram and alt, and the article does not say the exemption applies today; the TSA officer wording is scoped to the checkpoint; the 2013 FAQ stays in the source note and QA only. Diagram redrawn (1200 x 2901) and alt rewritten (497 characters). All eight official pages (five TSA pages, FAA page, FAA chart PDF opened directly, eCFR) were re-read after the edits; 18 of 18 revised statements pass as attributed statements (QA, "Gate 2 FIX round"). Open limits P1 to P4 remain and are stated in the article.
- Certified Mail: brief `research/briefs/usps-certified-mail-how-it-works.md` and source notes `research/sources/usps-certified-mail-how-it-works.md`. Four USPS pages read (FAQ dated May 12, 2026; DMM 503 section 3.0; USPS.com extra-services page; Notice 123 effective October 4, 2026). The Certified Mail fee is recorded in the source note for reference and not used in any draft; Claude recommends the first draft states no number.
- 2027 federal holidays: backlog row 21 marked as a late-November preparation candidate; nothing started.

**Waiting for the user.** Push of `318b5b2` (and the earlier unpushed commits), then ChatGPT Gate 2 round 2 for lighters by SHA; approval of the Certified Mail scope, the fee option (no number recommended) and the go-ahead to draft; B re-checks continue (reminders 2026-10-30, 2026-11-03, 2026-11-05).

## 2026-10-29 — Certified Mail draft and Gate 1

**User decision.** Draft Certified Mail in the proposed scope: no legal effect, no Registered Mail comparison; no fee number in the body (point to the official price list); state the 15-day hold on the basis of the USPS FAQ with its conditions made clear; do not guess what "(PM only)" means. Then source check, Gate 1, records and a local commit; no WordPress upload or publishing. (The user's push `50ce2d8..41ab09f` is also on record.)

**Done (local commit only; no ready move, no WordPress).**
- Draft `content/drafts/usps-certified-mail-how-it-works.md` (about 1,265 words) and diagram (`assets/raw/usps-certified-mail-how-it-works.svg`, `assets/optimized/usps-certified-mail-how-it-works.png`, 1200 x 2697, no price, no logo).
- Gate 1 in `editorial/qa/usps-certified-mail-how-it-works.md`: the four USPS pages were opened again after drafting and tested by script (FAQ 36 of 36, DMM 503 16 of 16, USPS.com 2 of 2, Notice 123 4 of 4); 34 of 34 claims pass as attributed statements or stated limits.
- The 15-day hold is written as the FAQ states it, followed by what the FAQ does not say (what starts the 15 days, a notice, any change of the period); the DMM Certified Mail section does not repeat it; DMM 508 was not read. "(PM only)" is left out of the body and recorded as P3.
- Open points reported: 15-day hold trigger (P1), Priority Mail Express named in one FAQ sentence but not in its eligibility list (P2), "(PM only)" (P3), signature wording across pages (P4), the "Prove you sent it." quote (P5), no revision dates on two pages (P6).

**Waiting for the user.** Push, then ChatGPT Gate 2 by SHA for lighters round 2 and for Certified Mail; whether to read DMM 508 to settle P1 (optional); B re-checks continue (2026-10-30, 2026-11-03, 2026-11-05).

## 2026-10-29 — Gate 2 FIX on lighters (round 2) and Certified Mail (round 1)

**Gate 2 result (base `aa72f32`).** Both articles: FIX. Lighters: the SVG and PNG on GitHub were still the previous diagram; show the conditional checked-bag answer, the FAA chart difference and the unconfirmed DOT permit in the diagram; limit the TSA officer wording to the security checkpoint; open the files as committed and compare with the alt. Certified Mail: check DMM 508.1.1.7 against the FAQ for the 15-day conditions and the sender's shorter period; do not estimate the start of the count; revise body, diagram and alt together and separate ordinary signature from Restricted Delivery scope; fix the "prices must change" sentence; remove "Prove you sent it." and explain the mailing receipt plainly.

**Finding (Claude's error).** The lighters diagram files committed in `318b5b2` and `aa72f32` were the first diagram: the file transfer reused an earlier file under the same name, and the round 1 image check looked at the build folder rather than the repository file. Corrected by writing the files under new transfer names and reading them back from the repository (size, dimensions, pixel comparison with the render, SVG text). The files also carry a provenance manifest added by the transfer (PNG `caBX` chunk, SVG `<metadata>`); the earlier QA statement "no embedded metadata" is withdrawn. New rule: read every image back from the repository file before committing.

**Done (local commit only; no ready move, no WordPress).**
- Lighters: diagram footer "At the security checkpoint, the TSA officer decides whether an item is allowed through."; alt rewritten (521 characters) and matched to the diagram; QA section "Gate 2 FIX round 2".
- Certified Mail: DMM 508 read (1.1.1 to 1.1.8, source S5). 15-day period from the FAQ and DMM 508.1.1.7 together; the start of the count is stated by neither page and is not estimated; the sender may specify fewer days on the piece (how is not stated). Signature (508.1.1.7) and Restricted Delivery (508.1.1.8) scopes separated. "Prove you sent it." removed; fee sentence now "a newer version of the list may show different fees". New diagram (1200 x 3207) and alt (504 characters). 42 of 42 claims pass against the five USPS pages, re-read after the edits.

**Waiting for the user.** Push, then Gate 2 round 3 (lighters) and round 2 (Certified Mail) by SHA. B re-checks continue (2026-10-30, 2026-11-03, 2026-11-05).

## 2026-10-30 — B (Veterans Day) re-check 1 of 3

Scheduled check at about 02:00 UTC: no 2026 USPS Veterans Day notice. RSS newest item is still Oct. 22, 2026; the Holidays & events page lists Nov. 11, 2026 without open or closed. The 2025 notices are not used as 2026 information. Hold stands; nothing drafted. Next re-checks: 2026-11-03 and 2026-11-05 (final, with a recommendation to hold or fold into row 12 if there is still no 2026 notice).

## 2026-11-03 — B (Veterans Day) re-check 2 of 3

Scheduled check at about 02:00 UTC: still no 2026 USPS Veterans Day notice. RSS has 700 items; the only item newer than Oct. 22, 2026 is the Board of Governors meeting notice (Oct. 30). The Holidays & events page is unchanged (Nov. 11, 2026 listed, no open or closed). 2025 notices not used. Hold stands; nothing drafted. Final re-check 2026-11-05, with a recommendation to hold or fold into row 12 if there is still no 2026 notice.

## 2026-11-04 — 4주 평가 준비 (기록 틀 정리만, 숫자 없음)

**Request (user, 2026-11-04).** 4주 평가 준비를 먼저 시작한다. 대상은 기존 파일럿 12편뿐이고 13번째 글 이후는 따로 기록한다. 저장소에서 확인되는 발행일과 평가 기준을 정리하고, Search Console 수치가 필요한 칸은 비운다. 글과 WordPress 설정은 바꾸지 않는다.

**Done (repository only).** `docs/pilot-evaluation.md`에 10절을 추가했다. 표 A~F와 기존 값은 바꾸지 않았다. 확인한 것: 표 A의 12 slug가 백로그의 published + counted 12행과 일치(스크립트 대조), `content/published/` 13편은 12편 + 파일럿 이후 `alcohol-on-a-plane-tsa-faa`. 기록한 것: 발행 작업일 2026-10-07, 평가 가능일 2026-11-04, 서머타임 글의 사이트 표시 날짜는 10-06(표기 차이, 정정 아님), 공개 시각 기록 두 곳이 완전히 같은지는 재확인하지 않음, Search Console 28일 기간은 마지막 데이터 날짜를 끝으로 적는 규칙, 사용자가 채울 칸 목록, 평가 당일 순서, 파일럿 이후 글은 표 F에만 기록.

**Not done / open.** Search Console 값(색인, 크롤, 노출, 클릭, 쿼리)과 레인별 네 항목은 비어 있다. **판정 기준은 정해지지 않았다(9절, 10-5절). 숫자를 받기 전에 사용자가 정하는 것이 문서의 원칙에 맞다.** 수익 지표는 평가 범위 밖이고 확인된 광고·제휴·수익 값은 없다. 글, WordPress, 사이트 설정은 건드리지 않았다.

## 2026-11-04 — 4주 평가 방식: 판정 없이 현황·다음 작업 정리 (user decision)

**Decision (user, 2026-11-04).** 4주 평가는 합격·불합격 판정 없이 진행한다. 대상은 파일럿 12편이고 13번째 이후 글은 따로 기록한다. 색인·노출·클릭·검색어는 확인한 기간과 함께 기록하고 확인하지 못한 값은 비운다. 레인별 제작 시간·영어 검토·도식 제작·지속 의향은 근거가 있는 내용만 적고, 시간 기록이 없으면 미측정으로 둔다. 10월 27일까지의 일부 수치(글 3편의 28일 값)를 이미 본 상태라는 점을 기록하고, 최신 보고서를 본 뒤에도 기준을 소급해 만들지 않는다. 결과는 개선이 필요한 글, 추가 관찰할 글, 다음 후보로 정리하되 낮은 수치만으로 블로그나 주제의 중단을 결정하지 않는다. 글·WordPress 설정은 바꾸지 않는다.

**Done (repository only).** `docs/pilot-evaluation.md` 10-5절을 갱신(판정 기준을 만들지 않기로 함, 원문은 그대로 둠)하고 9절 첫 항목에 갱신 표시를 붙였으며, 10-7절(평가 방식, 기록 규칙, 이미 본 값, 결과 정리 표 G)을 추가했다. 표 A~F의 기존 값은 바꾸지 않았다. 10월 27일까지의 3편 수치는 이 저장소에 없어 옮겨 적지 않았다.

**Open.** Search Console 값과 레인별 네 항목은 비어 있다. 글별 제작 시간 기록은 평가 당일 다시 찾고, 없으면 미측정. 푸시 완료(`d1dc252..b224a26`)가 이 결정 이전 상태다.

## 2026-11-04 — Gate 2 FIX on lighters (round 3) and Certified Mail (round 2); production target of two posts per day

**Production target (user, 2026-11-04).** Two posts per day as a production target. The 4-week evaluation of the 12 pilot posts runs separately in parallel; new posts are recorded as post-pilot posts. Source checks, Gate 1 and Gate 2 are not skipped to meet the number. The earlier publishing cadence (3 posts per week, spread over the week, 2026-10-29) is a decision about publishing; it is not changed by this production target, and the user has not said otherwise.

**Gate 2 (ChatGPT, base 6415385): FIX on both.**

Lighters: alt text in the front matter and in the body now says "lighters with unabsorbed liquid fuel" instead of "liquid-fuel lighters" (identical strings, 537 characters); the unrendered SVG title was aligned. TSA/FAA checked-bag difference and the unconfirmed current DOT permit are unchanged. FAA PackSafe, eCFR 49 CFR 175.10, TSA torch and TSA lighter-fluid pages re-opened on 2026-11-04: no change. The repository PNG (unchanged) and SVG were read back and compared.

Certified Mail: the first answer, the signature section, diagram card 1 and the alt now show that ordinary delivery is signed by the recipient (FAQ: addressee; DMM 508.1.1.7: recipient signs and prints a name unless an electronic signature is used; delivery to another person at some addresses when delivery is not restricted); DMM 503 section 1.8 electronic-signature wording added with the limit that the pages do not say which services or recipients it covers; the alt (613 characters) carries the exception and the redelivery condition; Restricted Delivery stays separate. DMM 508, DMM 503 and the USPS FAQ re-opened on 2026-11-04: no source change. The diagram was regenerated; the repository PNG and SVG were read back, compared with the build and the render, and checked against the body and alt.

**Open.** Alt texts are long (537 and 613 characters); flagged for Gate 2. Not re-opened today: USPS.com extra-services page and Notice 123 (Certified Mail), five lighter pages whose statements did not change. Fresh re-check before approval and before publishing is still due for both. Not in `ready`, not on WordPress. Next: push, then Gate 2 round 4 (lighters) and round 3 (Certified Mail) by SHA.

## 2026-11-04 — Next two posts: Thanksgiving food at TSA and the 2027 federal holiday list (briefs and source notes only)

**Request (user, 2026-11-04).** Proceed with TSA Thanksgiving food and the 2027 federal holidays list. Check overlap, official sources and search-demand signals; write the brief and source notes first. The Thanksgiving post is not published until TSA's 2026 notice has been read. The 2027 post is scoped apart from the weekend-holiday post and researched as a priority preparation candidate. Lighters and Certified Mail continue after the new Gate 2 results. Both are post-pilot posts; no source check or gate is skipped for the production target.

**Done (repository only; no draft, WordPress or site change).**

TSA Thanksgiving food (backlog 8): `research/sources/tsa-thanksgiving-food-carry-on.md` (new) and a revision section in `research/briefs/tsa-thanksgiving-food-carry-on.md`. Read: all 59 Food-page items (page undated; no row for cranberry sauce, stuffing, casserole or turkey); the Harrisburg local release of Nov. 24, 2025 (the only place with the holiday food examples; sibling local releases of Nov. 24 and 25 not compared); the national release of Nov. 21, 2025 (no food list); the TSA press-release list (newest item Oct. 28, 2026; no 2026 Thanksgiving release). Overlap: none with live posts. Trends (relative only): exact Thanksgiving phrases near zero; "turkey on a plane" and "can you bring food on a plane" show a small November lift. Open for the user: scope; what counts as "the 2026 notice" (proposal: a TSA 2026 release that contains food guidance, since in 2025 only local releases did); Thanksgiving-specific or evergreen framing; start the draft now or after the notice.

2027 federal holidays (backlog 21): `research/briefs/federal-holidays-2027-list.md` and `research/sources/federal-holidays-2027-list.md` (new). Read: OPM 2027 tab (11 rows, footnotes), OPM 2028 tab (Dec. 31 row), 5 U.S.C. 6103 (2024 edition); all 11 dates recomputed and matched. Overlap: partial with the weekend-holiday post (four 2027 rows) and the Thanksgiving date post (Nov. 25, 2027); scope split proposed (full list with weekdays here; the rule and examples stay in the weekend post; no USPS, bank or school schedules). Trends (relative only): the phrase reads as last year's equivalent did on the same date and then rose to a January peak; plan to publish by early December (estimate). Open for the user: scope approval, timing, Inauguration Day sentence.

Quote check: strings in both source notes were tested against the live pages by script on 2026-11-04; all matched. Source-note sections "Quote check" record it.

**Not done.** No draft for either post. No publishing. Next: the user's decisions on both briefs; push; Gate 2 results for lighters and Certified Mail.

## 2026-11-04 — TSA holiday food draft (Gate 1 done; publication blocked until a 2026 TSA notice is read)

**User decision (2026-11-04).** Scope of both new posts approved. Food post: holiday-food framing; the 2025 local release is shown with its year and region; the Food page and the release are kept separate by source; no publication until a TSA 2026 notice containing food guidance has been read, then compared with the draft and re-reviewed if needed. 2027 federal holidays post follows (OPM full list as the base; linked to the weekend-holiday post; Dec. 31, 2027 kept apart from the 2027 legal holiday list). Neither post goes to WordPress or ready.

**Done (repository only).** `content/drafts/tsa-holiday-food-carry-on.md` (about 1,375 words, slug renamed from the backlog slug), diagram `assets/optimized/tsa-holiday-food-carry-on.png` and `assets/raw/tsa-holiday-food-carry-on.svg`, Gate 1 record `editorial/qa/tsa-holiday-food-carry-on.md`. After drafting, the Food page (59 rows), the Harrisburg release, the national release and the press-release list were re-opened and every statement tested by script; 31 of 31 claims pass. Both image files were read back from the repository (PNG pixel-identical to the build; SVG text identical). A clipped card title and an unsupported "Pennsylvania" label in the diagram were fixed before the commit. One sentence was made more exact ("in 2025 the national release had no food examples and the food examples were in local releases of Nov. 24 and 25").

**Open.** P1 the 2026 notice (blocks publication; none on TSA's list as of 2026-11-04); P4 focus keyword is Claude's choice (not a measured term; Trends are relative only and not used in the article). Gate 2 only after the user decides on these. Backlog row 8 updated (slug, stage).

## 2026-11-04 — 2027 federal holidays draft (Gate 1 done)

**Done (repository only).** `content/drafts/federal-holidays-2027-list.md` (about 916 words), diagram `assets/optimized/federal-holidays-2027-list.png` and `assets/raw/federal-holidays-2027-list.svg`, Gate 1 record `editorial/qa/federal-holidays-2027-list.md`. Built on OPM's full 2027 list (11 rows, weekdays, one-phrase statutory rule for each, the three moved days marked); Friday, Dec. 31, 2027 (observed New Year's Day 2028, OPM 2028 tab) is its own section and its own diagram card and is not counted in the 2027 list; links to the weekend-holiday post (rule and examples stay there) and the Thanksgiving date post. After drafting, the OPM tabs, the statute (a), (b)(1) and (c), and both linked live posts were re-opened and tested; 21 of 21 claims pass. Both image files were read back from the repository (PNG pixel-identical; SVG text identical). Trends are not used in the article (relative values stay in the source notes).

**Open.** Gate 2 by SHA after the user pushes; one link from the weekend post to this article would change a published post and needs the user's approval; publication timing (early December is an estimate); mandatory OPM re-read at approval and before publishing. Not in ready, not on WordPress.

## 2026-11-04 — Gate 2 results (ChatGPT, user-reported): lighters PASS, Certified Mail PASS, holiday food FIX, 2027 holidays FIX

**Lighters (`51e6a1d`): PASS (round 4).** The alt text now separates lighters with unabsorbed liquid fuel; the PNG was checked. Kept open as the user instructed: the TSA / FAA checked-bag difference (P1) and the unconfirmed DOT permit (P2). **Certified Mail (`51e6a1d`): PASS (round 3).** The first answer's signature scope, the electronic-signature exception, the redelivery condition, the PNG and the alt were checked. Both stay in draft, not in ready; the mandatory official-page re-check before approval and publication and the existing ready and publication steps apply.

**Holiday food (`a6de32c`): FIX.** Make clear in body, diagram and alt that 3.4 oz is a per-container limit (checked against TSA's Liquids page and the Harrisburg release); make the link text to the 3-1-1 post match its real title ("What Is the TSA 3-1-1 Liquids Rule? What's Exempt?"). Applied; publication hold until a 2026 TSA food notice is read is unchanged. **2027 holidays (`a6de32c`): FIX.** The PNG's Dec. 31, 2027 item and the alt must say "observed date for New Year's Day 2028". Applied (diagram card, alt, one body sentence).

**Done (repository only).** Both FIX rounds recorded in `editorial/qa/tsa-holiday-food-carry-on.md` and `editorial/qa/federal-holidays-2027-list.md`; PASS recorded in the lighters and Certified Mail QA files; backlog rows 8, 17, 20, 21 updated. Both changed PNG and SVG pairs were committed under new transfer names, staged back from the repository, compared pixel-for-pixel with the builds, viewed, and checked against body and alt (food alt 514 characters, holidays alt 333, each identical in front matter and body).

**Open.** New SHA for Gate 2 round 2 of the two new posts (user pushes first); the food post stays blocked until a TSA 2026 food notice is read; the food focus keyword is still Claude's choice and not a measured term; no ready move or WordPress step for any of the four posts.

## 2026-11-04 — Gate 2 round 2 on `0336d6b` (ChatGPT, user-reported): 2027 holidays PASS, holiday food FIX (one item)

**2027 federal holidays: PASS.** PNG, body and alt show Dec. 31, 2027 as the observed date for New Year's Day 2028. Recorded in the QA file and the backlog. The OPM re-read before ready and before publishing stays; no ready move, no WordPress.

**Holiday food: FIX (one item), applied.** The TSA "Liquids, Aerosols, and Gels Rule" page, on which the body and diagram rely for the per-container 3.4-ounce wording, is now in Sources with its check date (read 2026-11-04; the page shows no update date; re-opened the same day and the three relied-on strings found). The introduction now says the article covers two places for holiday food and uses the Liquids page only for what the 3.4-ounce limit refers to; one sentence in "What this article does not cover" was aligned. Diagram and alt unchanged. The hold on publication until a TSA 2026 food notice is read stays. QA section "Gate 2 FIX round 2" with claims C32 to C34 (34 of 34 pass); backlog row 8 updated.

**Open.** Gate 2 round 3 for holiday food on the new SHA (user pushes first). The Veterans Day USPS notice final re-check is on 2026-11-05 (scheduled).

## 2026-11-04 — Gate 2 round 3 on `7a7cbe3` (ChatGPT, user-reported): holiday food PASS; publication hold stays

The added TSA Liquids page in Sources, its check date, the adjusted introduction and the PNG (identical to `0336d6b`) were checked. Recorded in `editorial/qa/tsa-holiday-food-carry-on.md` and backlog row 8. **Decision kept: the post is not published until a TSA 2026 Thanksgiving notice with food guidance has been read, compared with the draft and, if needed, revised and re-reviewed.** No ready move, no WordPress. Status of the four recent posts: lighters PASS, Certified Mail PASS, 2027 holidays PASS, holiday food PASS (held); all in draft, none in ready.

## 2026-11-04 — Pre-ready official-source re-check: lighters, Certified Mail, 2027 holidays (no change found)

**Requested by the user** before asking for the ready move of the lighters and Certified Mail posts, and as the follow-up re-read of the 2027 holidays post. **Lighters:** the five TSA lighter pages (dates July 14, 2026; Nov. 4, 2024; Oct. 10, 2024 for three), FAA PackSafe (Apr. 13, 2026), the FAA chart (Updated 11/14/25) and 49 CFR 175.10 (now "up to date as of 11/02/2026") were re-read and tested; no statement relied on changed. **Certified Mail:** USPS FAQ (May 12, 2026), DMM 503, DMM 508 1.1.7 and 1.1.8, the USPS.com page and Notice 123 (Effective October 04, 2026) were re-read and tested; no change. **2027 holidays:** OPM 2027 and 2028 tabs and 5 U.S.C. 6103 re-read; no change. Records: a section in each of the three QA files.

**Not changed.** The articles' as-of date for lighters and Certified Mail (October 29, 2026) is left as it is because nothing changed; it is refreshed at the final pre-publication re-check, which also needs the user's approval. **Open and unchanged:** lighters P1 and P2; Certified Mail P1 to P6. **Requested from the user:** approval to move the lighters post and the Certified Mail post to `content/ready/`. Not moved. No WordPress step.

## 2026-11-04 — Ready moves approved: lighters, Certified Mail, 2027 federal holidays (user decision)

**User decision (2026-11-04).** Moving `lighters-on-a-plane-tsa`, `usps-certified-mail-how-it-works` and `federal-holidays-2027-list` to `content/ready/` is approved. The lighters post keeps stating the TSA / FAA difference and the unconfirmed DOT permit as open limits. All three posts are re-checked against their official sources right before publication (reported first if anything changed). **WordPress upload and publication are not approved yet** and have not been done.

**Done (repository only).** The three files were moved from `content/drafts/` to `content/ready/` (text, diagram and alt unchanged) with `status: ready`; each QA file has a "Move to ready" section and the changed path and stage; backlog rows 17, 20 and 21 and the stage counts were updated (ready 3 post-pilot; draft 1: the holiday food post, held). The holiday food post stays in `content/drafts/` and is not published until a TSA 2026 food notice is read. The as-of dates of the lighters and Certified Mail articles (October 29, 2026) are refreshed at the final re-check with the user's approval of that text change.

**Open.** Final official-source re-check right before publication for each of the three posts (plus the new as-of dates); publication order and dates; the user's separate approval for WordPress upload and for publishing; Veterans Day USPS notice re-check on 2026-11-05.

## 2026-11-04 — WordPress drafts created: Certified Mail (post 72) and 2027 federal holidays (post 75) (user decision)

**User decision (2026-11-04).** Create both posts in WordPress as drafts in one pass (Certified Mail first), with no repeat of Gate 1 or Gate 2 and no step-by-step re-approval; re-check the official sources right before handoff and report only changes; the user presses Publish. The lighters post comes later.

**Done.** Drafts created in the built-in browser with the user's login (the Claude Browser pane on the local PC, not the VM and not the external Chrome extension): post 72 (media 71) and post 75 (media 74), status `draft`, comments and pingbacks closed, Rank Math keyword and description set, bodies and images checked against the repository by hash, block editor shows no invalid block, logged-out 404 and not in the sitemap. Official sources re-read: no change for either post. Findings left for the user: the Certified Mail image is over WordPress's 2,560 px height limit (original used; no width/height or srcset); the holidays table breaks some words on a 375 px screen. Details in the two QA files.

**Open.** The user's decision on those two findings; the user publishes (publication dates); as-of date refresh only if the user approves a text change; lighters WordPress draft later; Veterans Day USPS notice re-check on 2026-11-05.

## 2026-11-04 — Mobile table in the 2027 holidays draft improved (user request)

**User request.** Find a way to stop words breaking in the middle in the phone table, check the result on mobile before applying, report the scope of the change, and say what text changes (if any); do not publish either post.

**Done (WordPress draft 75 only; nothing published).** Table block set to automatic column widths and a fluid block font size `clamp(13px, 3.8vw, 18px)`; checked at 320, 360, 375, 390 and 414 px: no broken word, no sideways scroll. **Text changes: none** (all 36 cell texts identical). The repository article was not changed. Side effect: on large screens the table text is 18 px instead of about 21.8 px, with content-based column widths. Revert is two settings in the block. Details in `editorial/qa/federal-holidays-2027-list.md`.

**Open.** The user's view of the large-screen side effect; publishing is still the user's step. The Certified Mail image-size finding (original file used; no width/height or srcset) is still open.

## 2026-11-04 — Decisions on the two WordPress draft findings; user previews and publishes (user decision)

**User decision (2026-11-04).** (1) The 2027 holidays table stays in its current changed form (automatic column widths, block font size `clamp(13px, 3.8vw, 18px)`; text unchanged; larger-screen text 18 px instead of about 21.8 px accepted). (2) The Certified Mail diagram keeps pointing to the original uploaded file (`.../2026/11/usps-certified-mail-how-it-works.png`, hash-checked; no width/height or srcset accepted). The user will preview both drafts (post 72 and post 75) and **publish them personally**; Claude does not publish. After publication Claude runs the live QA and records the results in the repository.

**Pending after the user publishes.** Live QA for each post (status 200 and canonical URL, title, meta description and og tags, `index, follow`, no comment form and no pingback link, diagram loads and alt text present, links, table on a phone, sitemap entry, text equal to the repository); backlog rows 20 and 21 set to published with the real dates; QA files and this log updated; local commit for the user to push. No indexing request (standing decision). The lighters WordPress draft is still to be started on the user's go-ahead. Veterans Day USPS notice re-check due 2026-11-05.

## 2026-11-04 — Certified Mail (post 72) and 2027 federal holidays (post 75) published by the user; live QA passed

**Published by the user** (Certified Mail 02:56, holidays 02:57, site time, 2026-11-04) after previewing both drafts, with the table change and the original-file diagram accepted. Claude did not publish. **Live QA (logged out) passed for both:** status 200 and canonical, title, meta description and og tags, `index, follow`, no comment form or pingback link, diagram and alt text (image hashes equal the repository PNGs), source and internal links, sitemap and RSS entries, stored body equal to the verified text, Rank Math keyword and description set, phone view at 375 px without sideways scroll and (holidays) without broken words. Details in the two QA files.

**Records updated.** Backlog rows 20 and 21 = published; stage counts: published 12 pilot + 3 post-pilot (15 live), ready 1 (lighters), draft 1 (TSA holiday food, held). The official-source re-check was done the same day before handoff (no change); no re-check after publication. No indexing request (standing decision).

**Open.** Lighters WordPress draft on the user's go-ahead; Veterans Day USPS notice re-check due 2026-11-05; optional link from `federal-holiday-weekend-observed` to the new 2027 post (needs approval); 4-week evaluation and Search Console values on or after 2026-11-04 are separate from these two post-pilot posts.

## 2026-11-05 — B (Veterans Day) final re-check: the 2026 USPS notice exists (dated Nov. 4)

Scheduled final check at about 02:00 UTC. **Result differs from the earlier checks: USPS published "USPS to observe Veterans Day on Nov. 11" on 2026-11-04** (RSS, 702 items). Read in full: all Post Office locations closed on Wednesday, November 11, 2026; regular mail delivery and retail services resume Thursday, November 12; self-service and usps.com options listed; **no sentence on Priority Mail Express delivery** (the 2025 notice had one; the 2026 text is silent and must not be read either way). The Holidays & events page is unchanged (lists Nov. 11, 2026; no open or closed statement). The 2025 notice is not used as 2026 information.

**Effect on the user rule.** The condition "do not publish until the 2026 notice is read" is now met, so the publication hold in the brief is lifted as a source problem. **No draft was started** (it needs the user's go-ahead). Timing is the issue: the holiday is 6 days away and the site's crawl pace makes indexing before the holiday unlikely (estimate). Options recorded in the brief: (a) draft now, (b) fold into the Thanksgiving USPS post (backlog row 12) as one holiday-schedule post once USPS's Thanksgiving notice appears (about Nov. 12 to 13, estimate), (c) keep for 2027. Claude's recommendation: (b). Waiting for the user's decision.

**Open.** The user's choice among (a), (b) and (c); Thanksgiving USPS notice watch (row 12); lighters WordPress draft on the user's go-ahead; optional link from `federal-holiday-weekend-observed` to the 2027 post (needs approval).


## 2026-11-06 — Lighters WordPress draft (post 78) and final source re-check

On the user's go-ahead the lighters article was put in WordPress as a draft (post 78, media 77) with the original image file, Rank Math keyword and description, comments and pings closed; Gate 1 and Gate 2 were not repeated. The article text is unchanged and still states the TSA / FAA checked-bag difference and that a current DOT permit is not confirmed. The table block has the same mobile fix as the 2027 holidays post (automatic widths, fluid font size); checked at 375 and 320 px. Final re-check of the eight official pages: no change in anything the article relies on (FAA chart file has a newer server timestamp, but its printed date "Updated: 11/14/25" and text are the same; eCFR dates moved only). The user presses Publish; live QA and records follow. Not published by Claude.


## 2026-11-06 — Veterans Day folded into the USPS Thanksgiving post

**User decision:** option (b). Veterans Day is not a separate post; it is covered together with Thanksgiving in one post (backlog row 12; row 18 closed as folded). Rule given: check each holiday's official 2026 USPS operating notice; write only confirmed content with date and source kept apart; where there is no notice, do not estimate, hold.

**Checked 2026-11-06 (USPS newsroom, built-in browser):** Veterans Day 2026 notice (Nov. 4, 2026) exists and was re-read: all Post Office locations closed Wed Nov 11, regular delivery and retail services resume Thu Nov 12, no Priority Mail Express sentence. Thanksgiving 2026: no notice (RSS 702 items, newest Nov. 4; the Holidays & events page lists Thu Nov 26 without open/closed). **Thanksgiving part on hold.**

**Prepared (no review, no WordPress):** source notes, combined-scope section in the brief, and a draft skeleton with `[[HOLD-...]]` markers. 2025 notices appear only as dated examples, never as 2026 information; the 2026 notice's silence on Priority Mail Express is stated as silence. Proposed title, slug and focus keyword await the user's confirmation. Effect of timing (estimate): Veterans Day 2026 will be past when the combined post goes live, so that section is a dated record and year-to-year comparison.

**Next:** re-check the USPS feed on request or at the expected date (about Nov. 12 to 13, estimate); fill the holds only from the 2026 Thanksgiving notice; then Gate 1 and the usual steps with the user's approvals.


## 2026-11-06 (later) — Veterans Day and Thanksgiving: separate posts again

**User decision:** the combined plan (same day, earlier entry) is dropped. Veterans Day is finished first as its own post because the 2026 USPS notice (Nov. 4) exists; Thanksgiving is finished separately after USPS's 2026 Thanksgiving operating notice is read. Both keep the official-source check and the review gates; already verified content is not re-checked without a reason.

**Veterans Day post (done):** uses only the closure on Wed Nov 11 and the resumption on Thu Nov 12; Priority Mail Express delivery is not in the notice and is stated as "the notice does not say, either way". The notice's usps.com and kiosk paragraph, the 2025 notice and the Holidays & events page are left out per the scope. Source notes, draft, own diagram (card 3 first said "does not mention it", changed because the notice does mention Priority Mail Express in its kiosk list, though not as a delivery statement) and Gate 1 (11 of 11 claims, 7 of 7 image checks) recorded; local commit; no review by ChatGPT, no WordPress.

**Thanksgiving:** skeleton renamed and reduced to Thanksgiving only (HOLD markers); no 2026 notice yet; check scheduled 2026-11-14 09:00 KST.

**Open:** Gate 2 for the Veterans Day post (user sends it to ChatGPT) and the user's approval to move it to ready; timing is tight (holiday is Nov. 11; indexing before it is unlikely, estimate); user pushes the commit.


## 2026-11-06 (later) — Veterans Day post: Gate 2 PASS, ready approval requested

Gate 2 (ChatGPT) PASS at `61113c6`, reported by the user; no FIX. The user asked to record it and to request approval for the move to ready; after approval the WordPress draft and mobile preview follow, and the user publishes. Rule for the pre-publication check: only whether USPS's Nov. 4, 2026 notice (and a newer Veterans Day item) changed; with no change, Gate 1 and Gate 2 are not repeated. The move to `ready` has **not** been made; it waits for the user's approval.


## 2026-11-06 (later) — Veterans Day post: ready, WordPress, publication and live QA

**User approval and instruction:** ready move and WordPress draft approved; the same message asked Claude to do the final Publish as well (earlier the user had said they would publish themselves; this latest instruction replaced that for this post). Lighters post 78 is unchanged: still a draft, to be published by the user.

**Done:** file moved to `content/ready/`; WordPress draft post 82 with media 81; mobile preview at 375 and 320 px; pre-publication check of the USPS Nov. 4 notice: no change (three sentences, no Priority Mail Express delivery statement, no newer Veterans Day item), so Gate 1 and Gate 2 were not repeated; published 2026-11-06 04:43:44 UTC; live QA passed. Counts: 16 live (12 pilot, 4 post-pilot). No indexing request. The QA record also corrects the diagram file size (221,867 bytes).

**Open:** the user pushes the commits; lighters publication by the user and its live QA; Thanksgiving notice check 2026-11-14 09:00 KST; the TSA holiday food draft stays held.


## 2026-11-06 (later) — Standing publishing rule; lighters post published

**Standing rule (user, 2026-11-06):** a post that passed review is checked against its official sources right before publishing and then published by Claude if nothing changed; live QA and repository records follow. The user no longer waits to press Publish. If official content changed or an important source conflict appears, Claude reports before publishing. The TSA holiday food post stays held until a 2026 TSA food notice is read.

**Lighters post (post 78) published:** re-check no change (TSA five pages, FAA page and chart, eCFR 175.10); draft text and image verified; the TSA / FAA checked-bag difference and "a current DOT permit was not confirmed" are in the live text; as-of date stays October 29, 2026. Published 2026-11-06 07:12:48 UTC; live QA passed; counts: 17 live (12 pilot, 5 post-pilot); ready stage empty. No indexing request.

**Open:** the user pushes the commits; Thanksgiving USPS notice check 2026-11-14 09:00 KST; TSA holiday food held.

## 2026-11-06 (later) — Two new candidates drafted: vape on a plane, USPS PO Box

**Request (user, 2026-11-06):** research next candidates around TSA/airport security and USPS that do not overlap the 17 live posts and have clear official sources; pick two; record demand signals and sources; draft, diagram and Gate 1; after a review pass and an unchanged pre-publication source check, publish directly, then live QA and records; report first on an important source conflict or regulation change; the Thanksgiving 2026 notice conditions stay.

**Chosen:** (1) `vape-on-a-plane-tsa-faa` (TSA page, FAA PackSafe page, FAA news item of 2020, 49 CFR 175.10(a)(19); no conflict); (2) `usps-po-box-how-it-works` (USPS.com page and DMM 508 section 4.0; wording differences on terms and identification are shown, not resolved). Demand signals are Google Trends relative indexes within one comparison, not search volumes; 'usps po box' is partly navigational and price-driven, so the article gives no fees. Package Intercept stays a backlog candidate.

**Status:** both drafts, diagrams and Gate 1 QA are done (vape 19 of 19 claims; PO Box 28 of 28, one keys sentence fixed). Rows 23 and 24 in the backlog. Not on WordPress; Gate 2 by commit SHA is next (user relays ChatGPT's result). After a Gate 2 PASS Claude moves each file to ready, makes the WordPress draft, re-reads all sources right before publishing and publishes if nothing changed.

**Open:** the user pushes the local commit and sends both posts to Gate 2; Thanksgiving USPS notice check 2026-11-14 09:00 KST; TSA holiday food held.

## 2026-11-06 (later) — Gate 2 results for the vape and PO Box posts (base `bed1e85`)

**Vape: PASS.** Proceeds under the standing rule (ready, WordPress draft, phone preview, re-read of the four sources right before publishing, publish if nothing changed, live QA, records).

**PO Box: FIX, applied.** (1) 10th and 11th now stated by the month the payment is due (USPS.com), in the body, diagram and alt; (2) the 3/6/12-month terms against the DMM's "two 6-month" prepaid periods are no longer called a conflict: USPS.com, the USPS FAQ (Oct. 16, 2026, added as a third source) and DMM 4.1.7, 4.4.3, 4.4.4, 4.7.5 compared; the article states that the pages do not say how the terms or the payment dates fit together and points to the Post Office where the box is; (3) refund wording is conditional with a link to USPS's refund details. Next: push; Gate 2 re-review of the changed parts by the new SHA.

## 2026-11-06 (later) — Vape post published

Under the standing rule: Gate 2 PASS on `bed1e85`; moved to ready; WordPress draft (post 85, media 84); phone preview clean; all four sources (TSA page, FAA PackSafe page, FAA news item, eCFR 175.10(a)(19)) re-read right before publishing with no change and no conflict; published 2026-11-06 08:24:50 UTC; live QA passed. Counts: 18 live (12 pilot, 6 post-pilot). The PO Box post waits for the Gate 2 re-review of the changed parts (new SHA after the user pushes `2ce096d`).

**Open:** the user pushes the commits and sends the PO Box changed parts to Gate 2; Thanksgiving USPS notice check 2026-11-14 09:00 KST; TSA holiday food held.

## 2026-11-06 (later) — PO Box Gate 2 round 2 (base `78ead03`): FIX applied

The diagram label "Pay-by date" made the FAQ's service-termination condition read like a payment deadline. The FAQ was re-read: service is terminated if payment has not been received by the 10th day after the due date. Diagram, alt and one body lead-in sentence now say that; the USPS.com "10th of the month the payment is due" statement is unchanged and labeled as USPS.com. Only the changed parts were checked and recorded. Next: push; Gate 2 re-review of the changed parts by the new SHA.

## 2026-11-09 (KST) — PO Box post published

Under the standing rule: Gate 2 round 3 PASS on `e30cc5d`; moved to ready; WordPress draft (post 88, media 87); phone preview clean at 375 and 320 px; USPS.com page, USPS FAQ and DMM 508 re-read right before publishing with no change and no conflict; published 2026-11-08 23:43:11 UTC; live QA passed. Counts: 19 live (12 pilot, 7 post-pilot). The as-of dates in the text stay November 6, 2026 because the three sources were unchanged.

**Open:** the user pushes the commit; Thanksgiving USPS notice check 2026-11-14 09:00 KST (a USPS Thanksgiving 2026 notice has not been read); TSA holiday food stays held until a 2026 TSA food notice is read; ready stage holds only already-published files (kept in `content/ready/`, as with the earlier post-pilot posts).

## 2026-11-09 (KST) — Two new drafts: razor on a plane and USPS Package Intercept

On the user's go-ahead (push of `0eed490` done), two new candidates were chosen from Google Trends relative indexes (vape phrase as anchor) and official-source readability: **razor** (four TSA pages; no conflict; the safety razor page's header and text differ and the article says so) and **Package Intercept** (USPS.com page, USPS FAQ dated Oct. 27, 2026 and a terms page updated 7/15/2016, which differ on mail classes, 130 vs 108 inches and postage). Both have brief, source notes, draft, diagram and Gate 1 QA (razor 17 of 17 claims, Package Intercept 27 of 27 with two fixes: the FAQ's 108-inch note and the relabel rule for Bound Printed Matter, Media Mail and Library Mail). Package Intercept gives no fee or postage amount (USPS.com shows one; not used). Backlog rows 25 and 26; draft stage count now 3 (one held). Not on WordPress; Gate 2 by commit SHA is next.

**Open:** the user pushes the local commit and sends both posts to Gate 2; under the standing rule each post is then moved to ready, drafted in WordPress, previewed on a phone (razor: five-column table; Package Intercept: four-column table), its official pages re-read right before publishing, and published if nothing changed. Thanksgiving USPS notice check 2026-11-14 09:00 KST; TSA holiday food stays held.

## 2026-11-09 (KST, later) — Gate 2 on `1dd0826`: razor PASS, Package Intercept FIX applied

**Razor: PASS** (proceeds under the standing rule; see the publication entry once done). **Package Intercept: FIX applied.** The lead, diagram card 4 and alt now say, per the USPS.com page re-read the same day, that if the shipment is intercepted the fee plus any applicable postage is charged and customers are not charged if it is not intercepted; the FAQ's "only if an intercept was possible" stays as attributed FAQ wording in the fees section. Only the changed parts were compared and recorded in the QA file. Re-check by Gate 2 on the new SHA is next; WordPress draft and the four-column table phone check follow the PASS.

## 2026-11-09 (KST, later) — Razor post published

Under the standing rule: Gate 2 PASS on `1dd0826`; moved to ready; WordPress draft (post 92, media 91); phone preview: the five-column table was widened past the box at 375 px with the first font setting, so the post-only table font was set to `clamp(11px, 3.2vw, 18px)` (fits at 375 px, scrolls inside the table box at 320 px, no page overflow); the four TSA pages and the TSA item search "razor" re-read right before publishing with no change and no conflict; published 2026-11-09 01:06:26 UTC; live QA passed. Counts: 20 live (12 pilot, 8 post-pilot). Package Intercept stays in Gate 2 (FIX applied in `1731948`).

**Open:** the user pushes the commit(s) and sends Package Intercept's changed parts to Gate 2 by SHA; Thanksgiving USPS notice check 2026-11-14 09:00 KST; TSA holiday food stays held.

## 2026-11-09 (KST, later) — USPS Package Intercept post published

Under the standing rule: Gate 2 re-check PASS on `f09fe67`; moved to ready; WordPress draft (post 95, media 94; original file URL used because WordPress scaled the tall image); phone preview: the four-column table fits at 375 px and scrolls inside its own box at 320 px (no page overflow); the USPS.com page, the USPS FAQ (Oct. 27, 2026) and the terms page (7/15/2016) re-read right before publishing with no change and no new conflict; published 2026-11-09 01:15:16 UTC; live QA passed. Counts: 21 live (12 pilot, 9 post-pilot). The article gives no fee or postage amount.

**Open:** the user pushes the commit; Thanksgiving USPS notice check 2026-11-14 09:00 KST (a 2026 USPS Thanksgiving notice has not been read); TSA holiday food stays held until a 2026 TSA food notice is read; next candidates are not chosen (the user decides when to start another cycle).

## 2026-11-09 (KST, later) — New cycle: TSA deodorant and USPS Media Mail drafted

On the user's go-ahead (push of `988794a` done), about 20 TSA and USPS phrases were compared in Google Trends against the vape phrase (relative indexes only). **Chosen:** TSA deodorant (0.7 of the vape phrase; three TSA pages plus 49 CFR 175.10(a)(1); no overlap) and USPS Media Mail (2.8 to 2.9 times the vape phrase; USPS.com Mail & Shipping Services section plus DMM 173; no overlap). **Rejected:** USPS change of address (largest signal, about 21 times, but it overlaps the live mail forwarding post), flat rate box (price-driven), snacks (overlaps the held holiday food post), batteries (overlaps the power bank post), several phrases that measured near zero. Both have brief, source notes, draft, diagram and Gate 1 QA (deodorant 14 of 14 claims, Media Mail 23 of 23). Backlog rows 27 and 28; draft stage count now 3 (one held). Not on WordPress; Gate 2 by commit SHA is next. Media Mail's phrase is probably price-driven; the article gives no price (a risk for Gate 2 to judge).

**Open:** the user pushes the local commit and sends both posts to Gate 2; Thanksgiving USPS notice check 2026-11-14 09:00 KST; TSA holiday food stays held.

## 2026-11-09 (KST, later) — Gate 2 on `7c150b1`: deodorant and Media Mail FIX applied

**Deodorant:** TSA's "Liquids, Aerosols, and Gels Rule" page added as a source; the 3.4 oz figure is now stated as the limit per item (per container) in the lead, scope, table, carry-on section, sources list, diagram and alt; the deodorant pages' silence on what the figure applies to and on the quart-sized bag is stated. **Media Mail:** the "2-8 days" and "no guarantee" lines are no longer presented as a conflict (the pages do not say whether the range is an estimate); "large and lightweight" now matches USPS.com in the diagram and alt; links to USPS.com's Price Calculator and to Notice 123 added (no amounts). Only changed parts were compared and recorded in each QA file. Re-check by Gate 2 on the new SHA is next; WordPress drafts and the table phone checks follow a PASS.



## 2026-11-09 (KST, later) — Deodorant and Media Mail published under the standing rule

Gate 2 re-check PASS on `f3cfe91` for both posts; moved to ready; WordPress drafts (deodorant post 99, media 98; Media Mail post 102, media 101); phone preview of the tables at 375 and 320 px (the five-column deodorant table needed a smaller post-only font size, `3vw`, to fit at 375 px); official sources re-read right before publishing with no change or conflict; both published 2026-11-09 02:53 UTC; live QA passed. 23 articles are live (12 pilot, 11 post-pilot). No indexing request. Remaining: TSA holiday food (held until a 2026 TSA food notice), USPS Thanksgiving (brief; scheduled notice check 2026-11-14), TSA shoe policy (idea).

## 2026-11-09 (KST, later still) — New cycle: TSA shoes and laptops, USPS Package Pickup drafted

On the user's request (TSA/airport security and USPS, no overlap with live posts, interest and reader questions and official sources checked, brief to Gate 1), a second survey was run (`docs/next-candidates-2026-11-09.md`). **Demand:** Google Trends relative indexes only (US, 12 months, up to five phrases per comparison, every comparison including the vape phrase as an anchor); **search volume was not checked** and is not claimed. **Chosen:** TSA shoes and laptops by lane (eight TSA pages; a real tension between the July 2025 shoes release and the PreCheck-only shoe sentence; CT lanes) and USPS Package Pickup (FAQ plus two USPS.com pages; no price needed). **Not chosen:** topics overlapping live posts (REAL ID, PreCheck, mail forwarding), health-adjacent topics, price-driven topics. Both have brief, source notes, draft, diagram and Gate 1 QA (TSA 16 of 16 claims, USPS 24 of 24). Backlog rows 29 and 30; draft stage count now 3 (one held). **Holiday posts unchanged:** TSA holiday food stays held until a 2026 TSA food notice is read; USPS Thanksgiving needs the 2026 USPS notice (scheduled check 2026-11-14 09:00 KST).

**Open:** the user pushes the local commit and sends both posts to Gate 2 by SHA; after a PASS, the standing rule applies (ready, WordPress draft, phone-width table check, re-read of the official pages right before publishing, publish if unchanged, live QA, records).

## 2026-11-09 (KST, later still) — Gate 2 on `5010b89`: TSA shoes and laptops, USPS Package Pickup FIX applied

**TSA:** standard screening, CT equipment and PreCheck are no longer written as exclusive lanes (CT is equipment, PreCheck is a program, the pages do not say how they combine); a section on the officer's instructions was added from TSA's Security Screening page (the article's advice to follow the officer is marked as its own); the PreCheck shoe sentences on three pages are described as PreCheck wording, not as a shoe rule for other passengers; the Juneau bin and liquids statements are scoped to the two new Juneau machines; title lost "by Lane". **USPS:** the 10 oz and 1/2 inch limit now carries the DMM condition (only postage stamps; DMM 116 1.0, 126 1.2, 136 1.0; other classes not covered); the FAQ's fragile and liquid sentence is shown as the FAQ words it, without saying those items are hazardous, with DMM 601 3.1.1, 3.4 and 3.6 as the separate packaging rules. Diagrams and alt rebuilt for both. Only changed parts were compared against the pages (TSA 9 of 9, USPS 7 of 7 changed claims). Search volume still not checked; only Trends relative indexes were recorded. Holiday posts unchanged.

**Open:** the user pushes and sends the changed parts of both posts to Gate 2 by SHA.

## 2026-11-09 (KST, later still) — TSA shoes and laptops and USPS Package Pickup published under the standing rule

Gate 2 re-check PASS on `8fbce79` for both posts; moved to ready; WordPress drafts (TSA post 107, media 106; USPS post 109, media 108); phone preview of the tables at 375 and 320 px (the post-only table font `clamp(11px, 3.2vw, 18px)` fits at 375 px for both; the four-column TSA table scrolls inside its own box at 320 px, no page overflow); official sources re-read right before publishing (eight TSA pages; USPS FAQ, USPS.com packages and scheduling pages, DMM 116, 126, 136, 601, Notice 123) with no change or conflict; both published 2026-11-09 05:30 UTC; live QA passed. 25 articles are live (12 pilot, 13 post-pilot). No indexing request. Search volume was never checked for these two; only Trends relative indexes were recorded.

**Remaining:** TSA holiday food (held until a 2026 TSA food notice is read); USPS Thanksgiving (brief; scheduled notice check 2026-11-14 09:00 KST, `trig_017rf6xBD3Q6qcWnbb4j5Q9B`). The user pushes the local commit.

## 2026-11-13 (KST) — New cycle: TSA locks and checked bags, USPS 2026 holiday shipping deadlines drafted

On the user's request (TSA/airport security and USPS, no overlap with the 25 live posts, interest and reader questions and official sources checked, brief to Gate 1), a third survey was run (`docs/next-candidates-2026-11-13.md`). **Demand:** Google Trends relative indexes only (US, 12 months, up to five phrases per comparison, every comparison including the vape phrase as an anchor); **search volume was not checked** and is not claimed. **Chosen:** TSA locks and checked bags (three TSA pages; "tsa lock" about 7.4 x the anchor; a wording tension shown, not resolved) and USPS 2026 holiday shipping deadlines (three USPS sources that agree on every date; the 12-month average is low but the 2025 daily series ramps from mid-November, so the choice rests on seasonality, and this is stated). **Not chosen:** how to address an envelope or package (highest evergreen reading, but the FAQ is partly mailer-oriented and was read only in part), USPS missing mail (official process pages not read), USPS free boxes (official page not located), parcel locker, TSA claim and lost and found as separate posts. Both have brief, source notes, draft, diagram and Gate 1 QA (TSA 18 of 18 claims, USPS 17 of 17). Backlog rows 31 and 32; draft stage count is now 3 (one held). **Tool note:** the file transfer tool added C2PA provenance metadata to the PNG and SVG files; it was removed on the device and the four asset hashes equal the files built here. **Holiday posts unchanged:** TSA holiday food stays held until a 2026 TSA food notice is read; USPS Thanksgiving needs the 2026 USPS notice (scheduled check 2026-11-14 09:00 KST).

**Open:** the user pushes the local commit and sends both posts to Gate 2 by SHA; after a PASS, the standing rule applies (ready, WordPress draft, phone-width table check, re-read of the official pages right before publishing, publish if unchanged, live QA, records). The USPS holiday post is date-sensitive: publish soon after Gate 2.

## 2026-11-13 (KST, later) — Gate 2 on `cd35086`: TSA locks and USPS holiday dates FIX applied

**TSA locks:** the diagram line about soft-sided bags and zippers read as a guarantee; it is removed from the diagram and the alt. The Travel Tips sentence stays in the body only, quoted and attributed to TSA, with a note that the page says nothing about hard-sided bags or how a lock is cut, next to TSA's liability sentence. **USPS holiday dates:** the Priority Mail Express refund notes are now named with the table each one is attached to (checked in the page markup of both pages): the USPS.com and FAQ footnote 5 are on the Alaska, Hawaii, Puerto Rico and territories table; the FAQ's 1-Day Dec. 22 to 25 note is on its Lower 48 row and top of page, absent from USPS.com. Only the changed parts were compared against the pages and recorded in the QA files. Search volume was not checked; Trends relative indexes only. Holiday posts unchanged (TSA holiday food held; USPS Thanksgiving notice check 2026-11-14 09:00 KST).

**Open:** the user pushes and sends the changed parts of both posts to Gate 2 by the new SHA. The USPS holiday post is date-sensitive: publish soon after a PASS.

## 2026-11-13 (KST, later still) — TSA locks and USPS holiday shipping deadlines published under the standing rule

Gate 2 re-check PASS on `baa6d7d` for both posts; moved to ready; WordPress drafts (TSA locks post 115, media 113; USPS holiday dates post 116, media 114); the post bodies were generated by script from the drafts on `main` and matched the local conversion by hash; phone preview of the tables at 375 and 320 px (the post-only table font `clamp(11px, 3.2vw, 18px)` fits, no page overflow); official sources re-read right before publishing (TSA Security Screening, Travel Tips and Claims; USPS.com page, Sept. 22 release and FAQ) with no change or conflict, including the footnote placement on the USPS pages; both published 2026-11-13 02:29 UTC; live QA passed (200, canonical, meta, Open Graph, robots, JSON-LD, one H1, no comment form or pingback, image hash equal to the repository, alt, internal links, sitemap, feed, home and category pages). 27 articles are live (12 pilot, 15 post-pilot). No indexing request. Search volume was never checked for these two; only Trends relative indexes were recorded.

**Remaining:** TSA holiday food (held until a 2026 TSA food notice is read); USPS Thanksgiving (brief; scheduled notice check 2026-11-14 09:00 KST, `trig_017rf6xBD3Q6qcWnbb4j5Q9B`). The USPS holiday post is dated content: re-read the three USPS sources before any later republish. The user pushes the local commit.

## 2026-11-13 (KST, later still) — Fourth survey: USPS Missing Mail search and how to address an envelope chosen; drafted through Gate 1

User's request: find two candidates that do not overlap the existing 27 posts, compare again envelope addressing, missing mail and free boxes (recorded in `docs/next-candidates-2026-11-13.md`), check search interest and official sources before choosing, take the two chosen through brief, draft, diagram and Gate 1, and report the commit SHA; the Thanksgiving posts keep their official-notice condition.

Measured: Google Trends relative indexes (US, 12 months, within-comparison multiples of the vape anchor); **search volume was not checked**. Readings: how to address an envelope about 6.2 x, how to address a package about 3.9 x, usps missing mail about 4.5 x, usps lost package about 2.8 x, usps free boxes about 2.0 x, USPS tracking statuses 1.7 to 2.5 x. Recorded in `docs/next-candidates-2026-11-13-b.md`.

Chosen: `usps-missing-mail-search-how-it-works` (row 33; FAQ 000007968 dated May 19, 2026 and USPS.com "Find Missing Mail") and `how-to-address-an-envelope-usps` (row 34; five USPS pages, none with an update date; mailer rules and all prices left out). Not chosen: free boxes (a store listing of $0.00 products, no rules page), USPS tracking statuses (a strong dated source, kept as a next candidate), parcel locker and returns (pages not read), TSA ID topics (overlap with the REAL ID post or low).

Both drafts, source notes, QA records (Gate 1: 16 of 16 and 19 of 19 claims; script phrase tests on every source; absence tests; internal links 200 and new slugs 404) and diagrams (render check `[]`, C2PA metadata stripped, hashes verified) were made. Differences between pages are shown and not resolved. No claims or fee advice; no prices.

**Open:** the user pushes and sends both drafts to Gate 2 by SHA. After a PASS: ready, WordPress draft, 375 and 320 px table check, re-read the official sources right before publishing, publish directly if unchanged, live QA and records. Holiday posts unchanged: TSA holiday food held until a 2026 TSA food notice is read; USPS Thanksgiving waits for the 2026 USPS notice (scheduled check 2026-11-14 09:00 KST, `trig_017rf6xBD3Q6qcWnbb4j5Q9B`).

## 2026-11-13 (KST, evening) — USPS Missing Mail search and how to address an envelope published under the standing rule

Gate 2 on `a2f1755` was FIX for both posts. Missing Mail: the 60-day claim sentence was scoped to damaged or missing contents (USPS.com's own wording), the application name became a link to https://missingmail.usps.com/, and USPS "File a Claim" (https://www.usps.com/help/claims.htm) was read and added as a pointer (6 of 6 phrases, no table values used). Envelope: the lead, the diagram card and both alt texts now say ZIP+4 only if known (FAQ: "Use a ZIP+4 ZIP Code (if known)... Otherwise, use the ZIP Code"), and a fictional addressed-envelope example with a second image was added. Fixes applied in `fbdf9b3`; Gate 2 re-check PASS on `fbdf9b3`.

Moved to ready; WordPress drafts (Missing Mail post 123, media 120; envelope post 124, media 121 and 122); bodies generated by script from the drafts on `main` and matched the local conversion by hash; phone preview of the tables at 375 and 320 px with no overflow; all eight official pages re-read right before publishing (FAQ 62 of 62, USPS.com missing mail 20 of 20, claims 6 of 6, addressing FAQ 21 of 21, letters 18 of 18, popup 5 of 5, transcript 14 of 14, package page 3 of 3) with no change or conflict; both published 2026-11-13 03:13 UTC; live QA passed (200, canonical, meta, Open Graph, robots, JSON-LD, one H1, no comment form or pingback, image hashes equal to the repository, alt, internal links, sitemap, feed, home and category pages). 29 articles are live (12 pilot, 17 post-pilot). No indexing request. Search volume was never checked; Trends relative indexes only.

**Remaining:** TSA holiday food (held until a 2026 TSA food notice is read); USPS Thanksgiving (brief; scheduled notice check 2026-11-14 09:00 KST, `trig_017rf6xBD3Q6qcWnbb4j5Q9B`). Both new posts are rule-type: re-read their sources before any later republish. Next candidate kept on file: USPS tracking status help (FAQ 000006077, dated Sep 29, 2026). The user pushes the local commit.

## 2026-11-13 (KST, night) — Fifth survey: USPS tracking status and USPS passport services drafted

After `2a9fee1` was pushed, the user asked for two more non-overlapping candidates, including USPS tracking status help, with reasons and official sources checked, taken through draft, diagram and Gate 1. Google Trends relative indexes only (search volume not checked) were read in several comparisons; the survey is recorded in `docs/next-candidates-2026-11-13-c.md`.

Chosen: `usps-tracking-status-what-it-means` (row 35; USPS FAQ 000006077 dated Sep 29, 2026 and FAQ 000007991 dated Sep 17, 2026; about 1.7 x the anchor) and `usps-passport-services-what-the-post-office-does` (row 36; USPS.com "Passports" with no update date and FAQ 000007488 dated Nov 5, 2026; highest reading of the survey). Not chosen: redelivery (covered inside the tracking post), money order (financial product), general delivery, Smart Locker, tracking number (navigational), returns (pages not read), TSA medication and other TSA phrases (health-adjacent or low), free boxes (store listing).

Decision on the passport source gap: the State Department's passport pages returned a Cloudflare challenge (HTTP 403); it was not bypassed. The article is limited to what the two USPS pages say, attributes every rule to USPS, says the State Department pages were not read in full, and gives no dollar amounts. The re-check before publishing will try the State Department pages again and report any conflict before publishing.

Both drafts, source notes, QA records (Gate 1: 20 of 20 and 19 of 19 claims; script phrase tests S1 73, S2 22, P1 45, P2 47, all found; absence tests; internal links 200 and new slugs 404) and diagrams (render check `[]`, C2PA metadata stripped, hashes verified) were made. Differences between pages are shown and not resolved. No prices; wording avoids guarantees.

**Open:** the user pushes and sends both drafts to Gate 2 by SHA. After a PASS: ready, WordPress draft, 375 and 320 px table check (the tracking post has two 3-column tables), re-read the official sources right before publishing, publish directly if unchanged, live QA and records. Holiday posts unchanged: TSA holiday food held until a 2026 TSA food notice is read; USPS Thanksgiving waits for the 2026 USPS notice (scheduled check 2026-11-14 09:00 KST, `trig_017rf6xBD3Q6qcWnbb4j5Q9B`).

## 2026-11-13 (KST, night) — Gate 2 on `27cde5e`: tracking status held, passport FIX

Tracking status: the reviewer could not open the two USPS FAQs and so could not check the waits and redelivery conditions; recorded as held, not as an independent PASS. Two wording fixes: the diagram and alt card now separate Notice Left (options) from Available for Pickup and Held at Post Office (a redelivery cannot be scheduled); the lead and the Out for Delivery section and diagram now put the FAQ's "delivered by a carrier today" beside "USPS Tracking does not expedite or guarantee delivery".

Passport: FIX. The lead, meta, diagram and alt are limited to "thousands of Post Offices ... most of those" for applications and photos; expedited renewal (by mail, USPS.com) is separated from urgent travel and life-or-death cases (State Department appointments) with no time thresholds stated; two State Department pages the reviewer found are linked as pointers. Claude's access to them was again blocked (Cloudflare 403); a summarizing fetch gave a paraphrase of the mail-renewal page only, which is not used for claims. The paraphrase suggests the State Department's urgent-travel appointment window may differ from USPS.com's "less than 10 weeks"; unverified, so no threshold is stated and the re-check must compare the two pages directly.

## 2026-11-13 (KST, late night) — Gate 2 re-check on `8953bd9`: two scope fixes

Tracking status: the diagram and alt now use the full status name "Held at Post Office, At Customer Request". Passport: "A child's passport is not renewable" became "A passport issued under 16 is not renewable" in the diagram and alt, and the body says USPS.com's "minor's passport" sentence gives no age and is read as covering passports issued to children under 16 only. Recorded in both QA files. The tracking post is still held for an independent FAQ check; the State Department urgent-travel threshold is still to be compared directly before publishing.

## 2026-11-13 (KST, late night) — USPS tracking status published; passport post held on a source conflict

Gate 2 PASS on `17a6018` for both posts; the tracking post's independent-check hold was lifted (the reviewer compared the FAQ through another official USPS address). Moved both to ready (`072721e`). Tracking status: WordPress draft (post 128, media 127), editor check (35 blocks, none invalid), phone check of two tables at 375 and 320 px (no overflow), both FAQs re-read right before publishing (73 of 73 and 22 of 22 phrases, unchanged), published 2026-11-13 05:17 UTC, live QA passed (30 posts live).

Passport: per the user's condition the State Department pages were tried directly. The built-in browser was still blocked, but the pages opened in the user's Chrome after an automatic security check cleared by itself (no bypass action). They show timing rules that differ from USPS.com ("Less than 10 Weeks", 72 hours) against the State Department's 14 days, 2 to 3 weeks and 6 weeks. Not published; the user was told before publishing. Proposed: revise the article to say the pages were read, show the difference, and send it through Gate 2 again, unless the user prefers to publish as is. Search volume was never checked.

## 2026-11-13 (KST, night) — Passport post revised after the State Department read; still held

The user chose to keep the post unpublished and revise it. Changes: the scope paragraph and in-person pointer now say the State Department pages were opened on Nov. 13, 2026 in a translated view with the English wording not verified; a rewritten "Expedited service and urgent travel" section separates what USPS.com says (quoted from the live page, re-tested today) from the numbers the State Department pages showed in translation (14 days, 2 to 3 weeks, 6 weeks; 3 weeks and 14 days), says the article did not confirm what each number refers to and does not say which source applies, and links the State Department's get-a-passport-faster page for current guidance; no State Department sentence is quoted or interpreted. The Sources list gained three State Department entries; the diagram Renew card and footer and the alt were updated to match (render check `[]`, C2PA stripped, hashes verified). The QA record documents the access method (security check cleared by itself in the user's Chrome; no action taken on it). Waiting for Gate 2 of the changed parts; not published. Search volume was never checked.

## 2026-11-13 (KST, night) — Passport Gate 2 FIX on `ad63d00`: urgent travel rewritten from the English State Department text

The reviewer (GPT) checked the State Department's English page text with a search tool and asked that the unexplained numbers be removed, that readers be sent to the State Department's latest guidance, that USPS's 10 weeks and 72 hours be marked as different from the State Department's, and that each State Department number be tied to what it measures. This time the three pages loaded in English in the user's Chrome and Claude read the text directly. The section now lists life-or-death (travel in less than 14 days), urgent (less than 2-3 weeks; appointment within 14 calendar days of travel, or 28 days with a foreign visa), expedited (less than 6 weeks from submission; 2-3 weeks plus up to 2 weeks mailing) and routine (6 weeks or more; 4-6 weeks plus mailing), with the appointment-slot and mailing limits, then USPS.com's numbers beside the note that they do not match; no reason for the difference is claimed. Scope, in-person paragraph, Sources, diagram card and footer, and alt were aligned; "translated view" wording is gone. The QA record separates the reviewer's search-tool check from Claude's own English read. Not published; waiting for Gate 2 of the changed parts.

## 2026-11-13 (KST, night) — Passport Gate 2 re-check on `759b40f`: two scope sentences

The reviewer accepted the urgent-travel section and the diagram and alt, and asked to correct two sentences: the scope paragraph's "does not cover ... processing times" and the closing "neither page says how long a passport takes", both of which ignored the expedited and urgent timing the article reports. Both now state the actual scope (no current processing times; timing limited to what the USPS pages say about expedited renewal, urgent travel and when processing starts, and the State Department page's service options) and send readers to the State Department for the latest processing times. Post still held, not published.

## 2026-11-13 (KST, night) — USPS passport services published

Gate 2 PASS on `230c4b1`. Right before publishing, the two USPS pages (the article's quotes and facts; FAQ still dated Nov 5, 2026) and the State Department get-a-passport-faster page (read in English; Last Updated Sep 30, 2026) were re-read: no change, so the post was published as agreed (post 132, media 131, 2026-11-13 06:10 UTC). Draft, editor check (35 blocks, none invalid), 375 and 320 px check (no sideways scroll) and logged-out live QA all passed; 31 articles are live (12 pilot plus 19 post-pilot). The article attributes USPS statements to USPS, gives the State Department's options with what each number measures, and shows USPS.com's different urgent-travel numbers beside a note that they do not match. Open limits: which dates apply is not resolved; search volume was never checked. Holiday posts unchanged: TSA holiday food held until a 2026 TSA food notice is read; USPS Thanksgiving waits for the 2026 USPS notice (scheduled check 2026-11-14 09:00 KST, `trig_017rf6xBD3Q6qcWnbb4j5Q9B`).

## 2026-11-17 (KST) — Priority Mail vs Ground Advantage and USPS claims drafted

Sixth survey (`docs/next-candidates-2026-11-17.md`) approved by the user for both candidates, with conditions: explain delivery time by checking the guarantee and the footnotes and do not assert what cannot be confirmed; check insurance, pickup and size limits per service; for claims, check start and end days per service, the damage and loss difference, the role split from the Missing Mail post (linked both ways), and insurance and evidence exceptions; keep prices out; record that search volume was not checked. Both drafts and diagrams are done, Gate 1 passed against the live official pages (Priority Mail 30 of 30, Ground Advantage 25 of 25, insurance page 11 of 11; claims page 52 of 52, FAQ 44 of 44, DMM 609 26 of 27 with the one miss carried over from the published Certified Mail article). Choices: for Ground Advantage the article says its page is silent on a guarantee instead of saying there is none; no Ground Advantage FAQ was found and the article says so; all dollar limits except $100 and $5,000 coverage amounts are left out; the two posts do not link to each other until both are published; the Missing Mail article is not edited until the user approves a link-only change. Holds unchanged: USPS Thanksgiving waits for the 2026 USPS notice and TSA holiday food for a 2026 TSA food notice; the scheduled check is 2026-11-18 09:00 KST (`trig_01Bj9WAUDCPwXzVFW9J7MppC`), confirm only, no publishing. Not published; waiting for Gate 2.

## 2026-11-17 (KST) — Gate 2 FIX on `745ec39` applied to both USPS drafts

Reviewer asked for: Priority Mail vs Ground Advantage — expected (not fixed) delivery times in the diagram and alt, and the insurance limits kept as limits with conditions; USPS claims — separate "no insurance bought separately" from "no insurance at all" and from Missing Mail Search in the diagram and alt, show the appeal-clock difference in the diagram and alt with a pointer to the USPS claims page, change the meta "after day 15" to "no sooner than day 15", and record who checked the DMM 503 Certified Mail sentence. All applied; Claude also read DMM 609.6 (appeals count from the original decision date; the final-review start is not stated) and DMM 503 directly. The reviewer approved a link-only edit of the published Missing Mail article after both posts are published; it is not applied yet. Both posts stay unpublished and waiting for the re-check of the changed parts. Holds unchanged: USPS Thanksgiving and TSA holiday food; check at 2026-11-18 09:00 KST, confirm only.

## 2026-11-17 (KST) — Priority Mail vs Ground Advantage published; USPS claims fix re-made

Gate 2 PASS on `754b40d` for the Priority Mail vs Ground Advantage post. The three USPS pages were re-read right before publishing with no change, so it was published as agreed (post 135, media 134, 2026-11-17); draft, editor check (24 blocks, none invalid), 375 and 320 px check and logged-out live QA passed; 32 articles are live (12 pilot plus 20 post-pilot). For the USPS claims post the reviewer asked that "A claim needs insurance" be limited to the claims it applies to: the diagram card, the alt and one body sentence now list insured mail, COD, Registered Mail with insurance and Priority Mail Express (USPS.com's eligible items and DMM 609.1.1) and keep the included-insurance and Missing Mail Search lines. That post stays unpublished until the changed parts pass; the link-only edit of the Missing Mail article waits for its publication. Holds unchanged: USPS Thanksgiving and TSA holiday food; check at 2026-11-18 09:00 KST, confirm only.

## 2026-11-17 (KST) — USPS claims published; A, B and Missing Mail cross-linked

Gate 2 PASS on `b2340b5` for the USPS claims post. The four USPS sources were re-read right before publishing with no change, so it was published as agreed (post 138, media 137, 2026-11-17); draft, editor check (28 blocks, none invalid), 375 and 320 px check and logged-out live QA passed (33 posts live). As the user asked, three link-only edits were applied to the repository files and WordPress: claims post to the Priority Mail vs Ground Advantage post (insurance section), Priority Mail vs Ground Advantage post to the claims post (end of "Insurance and tracking"), and Missing Mail post to the claims post (end of "Claims and refunds"). No fact, title or meta description changed; each was checked logged out and in the editor. Locations and results are in `editorial/qa/usps-claim-how-it-works.md`.

## 2026-11-18 (KST) — USPS Thanksgiving: notice found, post drafted, Gate 1 done

The scheduled check found USPS's 2026 Thanksgiving release (Nov. 17, 2026): all Post Office locations closed Thursday, Nov. 26; regular mail delivery and retail services resume Friday, Nov. 27; silent on Priority Mail Express. The user approved the draft, diagram and Gate 1 on that release only, with Priority Mail Express handled as "not confirmed by the notice" and the 2025 notice not applied. Draft `usps-post-office-thanksgiving` (about 610 words, one table, two internal links: Hold Mail and holiday shipping deadlines), diagram (1200 x 1980) and Gate 1 (22 of 22 claims, 8 of 8 image checks) done; waiting for the user's push and Gate 2. The release and the Holidays and Events page must be re-read right before publishing. The TSA holiday food post stays on hold until a 2026 TSA food notice is read.

## 2026-11-18 (KST) — USPS refunds approved, drafted and Gate 1 done

The user approved the second candidate (USPS refunds; `docs/next-candidates-2026-11-18.md`, pushed at `1f1bd77`) and asked for the Click-N-Ship 30 and 60 days to be separated by application route and condition against the USPS.com page and DMM 604.9, for refund and claim to be kept apart, and for conflicts with the published posts to be reported. Draft `usps-refund-how-it-works` (about 2,240 words, two tables, seven internal links), diagram (1200 x 2751) and Gate 1 (41 of 41 claims, 9 of 9 image checks) done. Click-N-Ship: on USPS.com the 30 days are the online account route and up to 60 days the older-label email route, both from the print date; the DMM's 30 and 60 days (604.9.3.10 and 604.9.3.11) are PC Postage rules that do not name Click-N-Ship, so they are not applied to it. No direct conflict with published posts; differences (PO Box wording, Package Intercept refund wording, extra-service counting date) are recorded in the QA file; link-only edits to the claims post and others are proposed after publication, not applied. The Thanksgiving post's Gate 2 proceeds separately and first (user decision). The TSA holiday food post stays on hold.

## 2026-11-18 (KST) — USPS Thanksgiving published

Gate 2 on `be17de1` was PASS for the Thanksgiving post. The USPS release of Nov. 17, 2026 (20 of 20 phrases) and the Holidays & events page were re-read right before publishing with no change (RSS: no newer notice), so the post was published as agreed (post 144, media 143, 2026-11-18 05:16 UTC). Editor check (17 blocks, none invalid), 375 and 320 px check and logged-out live QA passed (34 posts live: 12 pilot + 22 post-pilot). The file moved to `content/ready/` with `status: ready`. Priority Mail Express delivery on Nov. 26 stays "not in the notice". No link-only follow-ups were made on other posts (none approved).

## 2026-11-18 (KST) — USPS refunds: Gate 2 FIX applied

Gate 2 on `be17de1` was FIX for the refund post (three items). Applied: (1) the Click-N-Ship diagram, alt and SVG title now show the email route as a label printed more than 30 but less than 60 days ago, and say that the page also says up to 60 days and does not say what applies on day 60 (the body explanation is kept; day 60 is not asserted either way); (2) the first sentence, the refund/claim table, the diagram and the alt no longer limit a refund to no service rendered or overcharge: a refund is money back when a service's own conditions are met (USPS at fault, too much charged, a paid service not provided, a Priority Mail Express guarantee missed), with DMM 604.9.5.1 added for Priority Mail Express; (3) the body and diagram now say next to the windows that a window is not a guarantee of eligibility or approval and point to the USPS.com refund page and DMM 604.9 (604.9.2, 604.9.5) for conditions and exceptions. USPS.com refund page and DMM 604 were re-read and the new statements tested (17 of 17 phrases). Length not cut. Not published; waiting for the user's re-check of the changed parts.

## 2026-11-18 (KST) — USPS refunds published

Gate 2 on `f6acd07` was PASS. The USPS.com refund page (11,306 characters, unchanged), DMM 604.9 and the PO Box FAQ (dated Nov. 13, 2026) were re-read right before publishing with no important change, so the post was published as agreed (post 147, media 146, 2026-11-18 05:27 UTC). Editor check (32 blocks, none invalid), 375 and 320 px check and logged-out live QA passed (35 posts live: 12 pilot + 23 post-pilot). The file moved to `content/ready/` with `status: ready`. Link-only follow-ups to the Claims, Missing Mail, Certified Mail, PO Box, Package Intercept, Package Pickup and holiday deadlines posts were written up as proposals (wording and place, in the QA record) and are not applied; the Claims post's sentence "which this article did not read" is the first to change. The backlog table's draft count was also corrected (the Thanksgiving draft was still listed).

## 2026-11-18 (KST) — Links to the USPS refunds article added to four posts

The user approved proposals 1 to 4 (Claims 138, Missing Mail 123, Certified Mail 72, PO Box 88) and declined 5 to 7 for now. One sentence each was added to the repository files and WordPress. The Certified Mail sentence was reworded from the proposal because the refunds article did not read the Certified Mail FAQ; the Claims sentence keeps "which this article did not read" so it still describes the Claims article's own sources. Repository text, WordPress raw text, link target (200), editor validity (0 invalid in all four) and the logged-out public pages were compared. No facts, dates or checked-state lines changed. Places and results are in each post's QA record and in the refunds QA record.

## 2026-11-20 (KST) — USPS redelivery drafted; second candidate held

The user proposed two posts: USPS redelivery and misdelivered USPS mail, asked for overlap, official sources and Trends checks, and for drafts of the suitable ones. Redelivery was excluded on 2026-11-13 as covered inside the tracking status post, before its FAQs had been read. The four USPS pages were read on 2026-11-20 (FAQ 000005320, 000006169, 000006180 and the USPS.com page): they hold scheduling methods, cutoffs, change and cancel rules, who can accept, return dates by mail type and eligibility rules that the tracking post does not have, so redelivery was drafted as its own post (about 2,380 words, two tables, three internal links, diagram 1200 x 3447, Gate 1 41 of 41 claims, 10 of 10 image checks). Trends (relative, not search volume): redelivery about 0.6 x the tracking-status phrase over 90 days. Misdelivered mail was held: the FAQ (000006175) is mostly about undeliverable mail, and the misdelivered phrases read 0 to 0.14 x the anchor; "usps return to sender" read about 0.95 x redelivery, so a reframed post on undeliverable and misdelivered mail (sender side and receiver side apart) is proposed and waits for the user's decision. TSA food post stays on hold; the three optional links (Package Intercept, Package Pickup, holiday deadlines) stay unapplied. Source differences left open in the draft: the return-date wording, COD 10 against 30 days, the change deadline against a 2 AM CST cutoff, and an unexplained status list.

## 2026-11-20 (KST) — USPS return to sender drafted as the second new post

The user chose the reframed `usps return to sender` plan for the second post (Trends relative indexes were judged worth reviewing; search volume not checked) and asked for three situations kept apart: mail that reached the wrong person, mail the addressee wants to refuse, and a sender's mail that comes back, each checked against USPS pages without merging different rules. Read on 2026-11-20: FAQ 000006175, FAQ 000006162, DMM 508.1.1, DMM 507.1.8 and 1.9, DMM 604.8.1. The draft is about 2,470 words (seven H2 sections, one table, four internal links), diagram 1200 x 3366, Gate 1 43 claims and 108 of 110 phrase checks at once (the two others were my phrasing), 8 image checks. Findings kept visible in the article: the refusal FAQ cites DMM 604.8.1.2 and 507.1.8.2 while the refusal text read is in DMM 508.1.1.2 and 508.1.1.3 (604.8.1.2 covers insufficient postage); the FAQ lists four non-refusable types and the DMM five; "Refused" is used on a misdelivered redelivery notice but "Not at this address" on a letter; "reasonable time" is not defined; the pages do not say whether "Not at this address" mail may be opened. One diagram line was reworded after a check ("Keep the address legible" was not the FAQ's wording; now "Do not erase the address"). The overlap check against Missing Mail, Mail Forwarding, Tracking status and Certified Mail found no conflict; each gets one sentence and one link. The redelivery post is not mentioned in the body because it is not live; a link is proposed after it is published. Redelivery (`5662d08`) still waits for the user's push and Gate 2; the user has not judged PASS from the report. TSA food post stays on hold; the three optional links stay unapplied.

## 2026-11-20 (KST) — Gate 2 round 1 on the redelivery and return to sender drafts: FIX, applied

Both commits (`5662d08`, `ec2de70`) were on the remote `main`. The reviewer's FIX on redelivery: the diagram, alt and a body sentence said signature mail needs you or your agent there, without the USPS Electronic Signature Online exception in the PS Form 3849 FAQ ("Maybe"; Informed Delivery subscribers; domestic Priority Mail Express, Signature Confirmation and insured items over a stated value); fixed in the body, diagram, front-matter alt and image alt, with the exception limited to the FAQ's words. The COD 10 against 30 days display is kept. The FIX on return to sender: the sender card joined "goes to the return address" with "not arrived in 7 days"; now a return (cannot be delivered) and a piece that has not arrived are separate in the diagram, alt, table and body, and the refuse row of the table shows the exceptions after delivery. The three-situation split, the two markings and the explanation of the cited section numbers stay as written. Neither post is published; PASS is needed first. TSA food post stays on hold; the three optional links stay unapplied.

## 2026-11-20 (KST) — USPS redelivery and return to sender published (posts 155 and 157)

Gate 2 round 2 on `39202d9` was PASS for both. Right before publishing, the four redelivery sources and the five return to sender sources were read again; dates and key text were unchanged, so nothing was reported first. The WordPress login had expired and the user signed in again. Drafts were built from the repository files (converted block content and PNG hashes matched), checked in the editor (0 invalid blocks) and at 375 px and 320 px, and published; logged-out live QA passed (page, SEO tags, JSON-LD, image hash, links, sitemap, feed, home, category). Public posts: 37 (12 pilot, 25 post-pilot). Files moved to `content/ready/` with `status: ready`. Four link-only proposals are recorded in the two QA files and are not applied: tracking status to redelivery, redelivery to return to sender, return to sender to redelivery, and mail forwarding to return to sender. TSA holiday food stays on hold; the three optional refund links (Package Intercept, Package Pickup, holiday shipping deadlines) stay unapplied.


## 2026-11-24 (KST) — TSA holiday food draft revised for the 2026 TSA releases

The hold condition (a 2026 TSA Thanksgiving notice read) is met: TSA's list on 2026-11-24 shows eight local Thanksgiving releases (seven dated Nov. 23, one Nov. 18, 2026) and no national one. All eight were read; their food lists match. The draft was rewritten around them (the 2025 Harrisburg release is now a comparison only), the diagram rebuilt, the date set to 2026-11-24, and Gate 1 re-run (0 misses). The earlier Gate 2 PASS (`7a7cbe3`) applied to the 2025-based text, so the new text needs Gate 2 round 4 before any publishing. Facts that shaped the text: the 2026 checked-bag list carries "over 3.4 oz" in its heading, the 2025 list had no figure beside the items, the 3-1-1 casserole sentence is gone, and the canned-goods item is in both years. Not changed: the three optional refund links and the four link proposals stay unapplied; nothing is published.

## 2026-11-24 (KST) — Gate 2 round 4 on the TSA holiday food draft: FIX, applied

Round 4 on `f4be038` was FIX: the text, table, diagram and alt set the Food page's "3.4 oz or less" carry-on statement beside the releases' "over 3.4 oz" checked-bag statement and called them different or undecided, though they cover different size ranges. Fixed: each statement is given with its own condition, the lead and the Food page section show the 3-1-1 carry-on condition (container of 3.4 oz or less, in a quart-sized bag; clear and resealable wording attributed to the 2025 Harrisburg release because the Liquids page does not say it) and that the rule is about container size, and the canned-food and fruit and vegetable conditions are kept. The reviewer's travel checklist PDF could not be fetched on our side and is not used as a source. Re-checked against the Liquids page, the Harrisburg release and the earlier phrase tests (0 misses). Nothing is published; Gate 2 round 5 is needed.

## 2026-11-24 (KST) — TSA holiday food published (post 162)

Gate 2 round 5 on `2a5bb07` was PASS. Right before publishing, the Food page, the Liquids page, the Harrisburg 2025 release, the eight 2026 local releases and the press-release list were read again; nothing had changed and no national Thanksgiving release had appeared, so nothing was reported first. Built from the repository files (converted content and PNG hashes matched), checked in the editor (0 invalid blocks) and at 375 px and 320 px, published, and passed logged-out live QA (page, SEO tags, JSON-LD, image hash, links, sitemap, feed, home, category). Public posts: 38 (12 pilot, 26 post-pilot). File moved to `content/ready/` with `status: ready`; the backlog draft count is now 0. The three optional refund links and the four link proposals stay unapplied. Next: the second post of the day (candidate survey), then the Search Console check when the user asks.

## 2026-11-24 (KST) — Smart Locker draft written (Gate 1 done, Gate 2 pending)

The user approved USPS Smart Locker as the second post of the day, asking for the difference from a general parcel locker, hold periods and feature conditions from official pages, a comparison with the redelivery and PO Box posts, and the Trends index not to be read as Smart Locker interest alone. Nine official pages were read. Decision: frame the article on the searched phrase "usps parcel locker" (title "USPS Smart Locker vs. Parcel Locker: Three Kinds of USPS Lockers", slug `usps-smart-locker-vs-parcel-locker`) and keep three kinds apart (Smart Locker, gopost, cluster box parcel locker), because the pages use "parcel locker" for more than one of them. Priority Mail Express timing, hours and sizes differ between USPS pages and are shown, not resolved. Four internal links, one sentence each. No prices or search-volume claims. Gate 1 by script (135 phrase checks, 1 paraphrase miss). Draft committed locally; waiting for the push and Gate 2. The Priority Mail Express post is moved to the next candidate list. The three optional refund links and the four link proposals stay unapplied.

## 2026-11-24 (KST) — Gate 2 round 1 on the Smart Locker draft: FIX, applied

Round 1 on `6ddb13c` kept the three-locker structure and the four internal links and found one problem: the 5 + 10 + 15 day timeline was written as a rule for every package, but Priority Mail Express has its own count on the pages, and the text said the pages do not give the starting day although the FAQ names the first delivery attempt. Fixed in the lead, the table, the Picking up section, the diagram (two cards), the alt text and the differences paragraph: other packages keep the 5 + 10 + 15 timeline; Priority Mail Express is shown by source (FAQ: returned to sender 5 calendar days after the first delivery attempt; USPS.com: after 5 days in the locker; redelivery FAQ table: held 5 days after the first attempt); the article does not say which applies and tells a reader near the deadline to ask the Post Office that holds the package. The three pages were re-read first and the wording follows theirs ("returned to sender"). Nothing is published; Gate 2 round 2 is needed.

## 2026-11-24 (KST) — Gate 2 round 2 on the Smart Locker draft: FIX, applied

Round 2 on `7dd55bb` accepted the body, table and alt and found one problem: the lower diagram card said the 5 days start at the first delivery attempt or after 5 days in the locker, which mixed a start point with a return point. The card now states each source's return rule (FAQ: returned 5 days after the first delivery attempt; USPS.com: returned after 5 days in the locker). Only the PNG and SVG changed. Nothing is published; Gate 2 round 3 is needed.

## 2026-11-24 (KST) — Smart Locker vs. parcel locker published (post 165)

Gate 2 round 3 on `3bb374d` was PASS for the diagram card. Right before publishing, all nine USPS sources were read again; nothing important had changed, so nothing was reported first (two differences from my phrasing: the gopost FAQ says "picture ID" and the Smart Locker FAQ lists "Day Old Poultry"; neither changes the article). Built from the repository files (hashes matched), checked in the editor (0 invalid blocks) and at 375 px and 320 px (no page overflow; the 4-column table scrolls inside its figure at 320 px), published, and passed logged-out live QA. Public posts: 39 (12 pilot, 27 post-pilot). File moved to `content/ready/` with `status: ready`; the backlog draft count is 0. The three optional refund links and the four link proposals stay unapplied; the redelivery, PO Box, tracking status and Informed Delivery posts are not edited (no new link to the Smart Locker post was added there). Next: the Priority Mail Express candidate and the Search Console check when the user asks.

## 2026-11-24 (KST) — Priority Mail Express and Return Receipt drafts written (Gate 1 done, Gate 2 pending)

The user relayed a report that two private WordPress drafts (Priority Mail Express, post 153; Return Receipt, post 168) had been made outside the repository workflow and that no publication slots (2026-11-25, 9 AM and 3 PM KST) were set. The drafts were one block each, about 500 words, in the category Uncategorized and without a slug; they were read only and not changed. The user said to follow the usual workflow. Both posts were researched from official pages, written from scratch in the repository with diagrams, and tested by script (Priority Mail Express: 4 sources, 114 phrase checks; Return Receipt: 3 sources, 87 phrase checks). No prices, fees or insurance amounts; Trends relative only, search volume not checked. After Gate 2 PASS the posts go into new WordPress drafts and are scheduled (the site clock looks like UTC, so 9 AM and 3 PM KST are 00:00 and 06:00 UTC on 2026-11-25, to be confirmed after scheduling); posts 153 and 168 stay untouched until the user decides. The three optional refund links and the four link proposals stay unapplied.

## 2026-11-24 (KST) — Gate 2 round 1 on the Priority Mail Express and Return Receipt drafts: FIX, applied

Round 1 on `f839045` was FIX for both. Priority Mail Express: the signature card is split into "the carrier leaves the item where the area is secured and weather-protected" and, separately, "an item not claimed within 5 days is returned" (the article says the FAQ does not say how the two connect), and the guarantee is tied to the receipt, the Service Commitments tool and its exceptions in the lead and the diagram. Return Receipt: the 48-hour condition (request made before delivery) and the already-delivered case are in the diagram and alt; the refund exceptions are in the diagram; 48 hours and 3 to 5 days are explained side by side and no longer listed as a difference; Priority Mail Express "Form 3811 only" is tied to the green card, with the DMM note's scope kept to its own sentence. Nothing is published; no publication slot is set; Gate 2 round 2 is needed for both before scheduling.

## 2026-11-24 (KST) — Gate 2 round 2 on the Priority Mail Express and Return Receipt drafts

Round 2 on `ee58248`: Return Receipt = PASS for the changed parts (48-hour condition, refund exceptions, 3 to 5 days, Priority Mail Express Form 3811 explanation). The reviewer could not screen-check the Return Receipt PNG (both attached images were Priority Mail Express diagrams); the PNG in the repository was viewed by Claude and is unchanged (`3497373ec6f530e2`). Priority Mail Express = FIX, one item: the diagram, alt and lead said the receipt shows guarantee availability, but the FAQ says only that the Service Commitments tool shows whether USPS can offer the money-back guarantee for a shipment and that the receipt carries the delivery commitment. The two roles are now stated separately in the lead, diagram card 1 and the alt text; nothing else changed. Nothing is published and no slot is set; Gate 2 round 3 (changed part only) is needed for Priority Mail Express, and the Return Receipt PNG should be confirmed from the repository. After PASS the plan stands: Priority Mail Express at 9 AM KST and Return Receipt at 3 PM KST on 2026-11-25 (scheduled posts). The three optional refund links and the four link proposals stay unapplied.

## 2026-11-24 (KST) — Priority Mail Express and Return Receipt scheduled for 2026-11-25

Gate 2 round 2 on `ee58248` was PASS for Return Receipt; Priority Mail Express round 3 on `45dc057` (Service Commitments tool and receipt roles separated) was PASS. The Return Receipt PNG, which the reviewer could not screen-check, was viewed by Claude and is unchanged. Right before scheduling, all seven USPS sources (four for Priority Mail Express, three for Return Receipt) were read again; dates and key lines are unchanged, so nothing was reported first. Both posts were built from the repository files on `main` (hashes equal), checked in the editor (0 invalid blocks) and at 375 px and 320 px, and saved as scheduled posts: Priority Mail Express (post 173) for 2026-11-25 09:00 KST and Return Receipt (post 174) for 15:00 KST. Correction to an earlier note: the site timezone is America/New_York (UTC-5), not UTC, so the slots were set by GMT date (00:00 and 06:00 UTC); the site shows 2026-11-24 19:00 and 2026-11-25 01:00. Both files are in `content/ready/` with `status: ready`. Public posts stay 39 until the slots pass; live QA follows once each appears. WordPress drafts 153 and 168 (older quick drafts) are untouched. The three optional refund links and the four link proposals stay unapplied.

## 2026-11-24 (KST) — General Delivery and Registered Mail drafts taken over and rewritten (Gate 1 done, Gate 2 pending)

The user handed over two drafts with brief, source notes and QA from another environment (bundle, commit `6e09600`, parent `4d0e82b`) and chose to continue from them; slots chosen by the user: 2026-11-26, General Delivery 9 AM KST and Registered Mail 3 PM KST. The bundle was fetched into this repository and fast-forwarded. The handed-over notes said Gate 1 was incomplete (the General Delivery FAQ could not be opened). Claude read every source directly (General Delivery FAQ 000006989 and DMM 508.6 and 11.1; Registered Mail FAQ 000006061, DMM 503.2 and the Missing Mail FAQ 000007968 row), rewrote both articles in the house structure with a diagram and a "Where the USPS pages differ" section, and tested them by script (General Delivery 44 phrase checks with 0 misses; Registered Mail 86 with 3 misses that were spacing artifacts or my own typo). Corrections to the handed-over text: the Registered Mail FAQ date was missing and the FAQ's statement that internal receipts are not readily available was missing; the 30-day hold is stated by both General Delivery pages but the longer-hold sentence and the 10 and 15 day note are FAQ only; link texts now match live titles. No prices, fees or insurance amounts. The Return Receipt link in the Registered Mail post depends on post 174 being public (scheduled 2026-11-25 15:00 KST). Nothing is built in WordPress and nothing is scheduled; Gate 2 comes first. The three optional refund links and the four link proposals stay unapplied.

## 2026-11-25 (KST) — Gate 2 round 1 on the General Delivery and Registered Mail drafts

Round 1 on `d955818` (pushed to `main`): General Delivery = PASS; the article and diagram keep the facility, identification and hold period apart by source and give the FAQ's longer-hold note and the DMM's 30-day wording to their own pages. Registered Mail = FIX, two items, both about the diagram and alt text: "no scans from facility to facility" is limited to what the FAQ says about customer updates for Registered Mail alone, and the Missing Mail FAQ's 14 or more days (search request and/or claim) and the DMM's 15 days (mailer inquiry for no declared value) are marked as different procedures, with no statement that the claim filing period equals the search time. The body bullet was aligned. Only Registered Mail files changed; General Delivery files are unchanged. The Return Receipt link in the Registered Mail post stays subject to post 174 being public (scheduled 2026-11-25 15:00 KST). Nothing for 2026-11-26 is built in WordPress or scheduled yet. Next: Gate 2 round 2 (changed part only) for Registered Mail; for General Delivery, the pre-publication source re-read, then WordPress draft and 2026-11-26 09:00 KST schedule.

## 2026-11-25 (KST) — General Delivery scheduled for 2026-11-26

Gate 2 round 1 on `d955818` was PASS for General Delivery. Right before scheduling, FAQ 000006989 and DMM 508.6 and 11.1.1 were read again; dates and key lines are unchanged, so nothing was reported first. The post was built from the repository files on `main` (hashes equal), checked in the editor (0 invalid blocks) and at 375 px and 320 px, and saved as a scheduled post (WordPress post 178, media 177) for 2026-11-26 09:00 KST (00:00 UTC; the site shows 2026-11-25 19:00 because its timezone is America/New_York). The file is in `content/ready/` with `status: ready`. A follow-up check is set for 09:20 KST on 2026-11-26. Registered Mail is not scheduled: round 1 was FIX (applied in `0f54285`), and round 2 on the changed part is needed first; its slot stays 2026-11-26 15:00 KST, and the Return Receipt link depends on post 174 being public. The three optional refund links and the four link proposals stay unapplied.

## 2026-11-25 (KST) — Gate 2 round 2 on the Registered Mail draft: FIX, applied

Round 2 on `0f54285` (pushed in `7277bcb`) accepted the customer-update wording and found one remaining problem in the diagram: the 14 days (Missing Mail FAQ), the 15 days (DMM mailer inquiry for no declared value) and the insurance claim filing period were not clearly three separate things. The diagram, alt text, the body bullet and one sentence in "If it is lost" now keep them apart and say the claim filing period is a separate rule that this article does not give (our claims article covers it); no number or claim was added. Only the Registered Mail files changed. Nothing is published or scheduled for Registered Mail; Gate 2 round 3 (changed part only) is next, then the pre-publication source re-read, the WordPress draft, the mobile checks, and the 2026-11-26 15:00 KST schedule (the Return Receipt link depends on post 174 being public).

## 2026-11-25 (KST) — Gate 2 round 3 on the Registered Mail draft: FIX, applied

Round 3 on `029925b` (pushed) accepted the diagram and alt text and found one body sentence in "Where the USPS pages differ" that could still read as a claim being possible on day 14. The bullet now lists three separate things: the Missing Mail FAQ's 14 or more days is its guidance on when to submit a search request (the same sentence names a claim, which the article does not read as the claim filing date); the DMM's mailer inquiry after 15 days for no declared value; and the insurance claim's own eligibility and filing period, left to our claims article. Only the Markdown file changed. Nothing is published or scheduled for Registered Mail; Gate 2 round 4 on the changed sentence is next.

## 2026-11-25 (KST) — Registered Mail: Gate 2 PASS, WordPress draft built, scheduled for 2026-11-26 15:00 KST

Round 4 on `750caf5` was PASS. After re-reading the three official sources (no change), the pushed files were fetched from GitHub main (hashes equal), the WordPress draft (post 181, media 180) was built and checked in the editor (0 invalid blocks) and at 375 and 320 px, and the post was scheduled with `date_gmt` 2026-11-26T06:00:00 (15:00 KST). The saved status `future` and time were re-read from WordPress. The article links to the Return Receipt article (post 174), which is scheduled to go live 2026-11-25 15:00 KST; if it does not, that link must be removed before the Registered Mail slot. Live QA follows publication.

## 2026-11-25 (KST) — Priority Mail Express published and live QA passed

WordPress post 173 went public on schedule (09:00 KST). The logged-out live QA passed on all points (200, canonical, meta 146 characters, og tags, index robots, BlogPosting JSON-LD, one H1, no comment form or pingback, image hash `ed83c481c8b1b4e4`, five internal links 200, external links `_blank noopener`, sitemap, feed, home, category page, `x-wp-total` 40). The first fetch at about 09:20 KST returned a cached-looking 404 although REST, sitemap, feed, home and category already showed the post; later fetches returned 200 and nothing was changed. Next: Return Receipt (post 174) at 15:00 KST, then General Delivery and Registered Mail on 2026-11-26.

## 2026-11-25 (KST) — Return Receipt published and live QA passed; Registered Mail link target is now public

WordPress post 174 went public on schedule (15:00 KST). The logged-out live QA passed on all points (200, canonical, meta 149 characters, og tags, index robots, BlogPosting JSON-LD, one H1, no comment form or pingback, image hash `3497373ec6f530e2`, table present, three internal links 200, external links `_blank noopener`, sitemap, feed, home, category page, `x-wp-total` 41). As with Priority Mail Express, the first fetch returned a short-lived 404 before later fetches returned 200; nothing was changed. The Registered Mail post (181, scheduled 2026-11-26 15:00 KST) links to this article, so that link now resolves and no edit to post 181 is needed. Next: General Delivery 09:00 KST and Registered Mail 15:00 KST on 2026-11-26.

## 2026-11-26 (KST) — General Delivery published and live QA passed

WordPress post 178 went public on schedule (09:00 KST). The logged-out live QA passed on all points (200 on the first fetch, canonical, meta 130 characters, og tags, index robots, BlogPosting JSON-LD, one H1, no comment form or pingback, image hash `83d9e59e8461c6ab`, table present, two internal links 200, external links `_blank noopener`, sitemap, feed, home, category page, `x-wp-total` 42). No 404 appeared this time. Next: Registered Mail (post 181) at 15:00 KST; its Return Receipt link already resolves.

## 2026-11-26 (KST) — Four topics approved for 2026-11-27 and 2026-11-28; Change of Address drafted

The user approved four topics and slots (all KST): 11-27 9 AM USPS change of address, 11-27 3 PM USPS Money Order, 11-28 9 AM USPS Insurance, 11-28 3 PM USPS free shipping supplies. Money Order: the single-order limit amount is left out (no fee amounts either). For Insurance and free shipping supplies the official sources are read and the overlap with published posts checked before drafting; if either cannot stand as its own post it is swapped for another candidate and reported. Each post goes through Gate 2 before it is scheduled. Change of Address drafted the same day (backlog row 47): Gate 1 passed, no fee amounts, linked to the forwarding, Informed Delivery and Hold Mail posts; waiting for Gate 2.

## 2026-11-26 (KST) — Money Orders drafted without amounts

USPS Money Orders drafted (backlog row 48): Gate 1 passed on the FAQ, the USPS.com page and DMM 509.3. Following the user's instruction, the single-order limit is left out; the article also omits fees, the inquiry and replacement fees, the daily totals that need extra paperwork and the international maximum, and says the pages state them. The DMM's traveler's-check share is written in words. Waiting for Gate 2.

## 2026-11-26 (KST) — Insurance swapped for a contact-USPS article; Customer Service drafted

Before drafting the third slot (2026-11-28 9 AM KST) the official Insurance pages were read and compared with published posts. They are mostly coverage amounts and fee tiers, which the standing rule keeps out, and the rest overlaps the claims post and the Priority Mail vs Ground Advantage post, so it cannot stand as its own article. As the user allowed, it is swapped for "USPS Customer Service: How to Phone, Email or File a Complaint" (backlog row 49): sources are USPS.com Contact Us, USPS Email Us and the USAGov complaint page; Gate 1 passed; no prices or fees; phone numbers and hours are dated and must be re-read before publishing. Waiting for Gate 2.

## 2026-11-26 (KST) — Free Shipping Supplies drafted

The fourth slot (2026-11-28 3 PM KST) was read and compared with published posts before drafting, as the user asked: the Postal Store listing, nine product pages and the Contact Us supply line give clear rules and no published post covers them, so it stands as its own article (backlog row 50), "USPS Free Boxes and Envelopes: What You Can Order and the Rules That Apply". Gate 1 passed (87 of 87); no prices, fees or insurance amounts. It links to the customer-service post, which must go public first (9 AM KST slot). Waiting for Gate 2.

## 2026-11-26 (KST) — Change of Address: Gate 2 round 1 FIX applied

The user relayed Gate 2 on `10872f5`: Change of Address = FIX; the other three posts were not judged PASS (Gate 2 and the pre-publication source check not finished; the Free Boxes post needs the customer-service post public before its link opens). The fix: the section that called the 7-10 days and the temporary forwarding periods differences between the pages is rewritten, because the pages describe different points (after approval vs after the start date) and the FAQ's 364-day total and 185 + 179 extension are consistent with USPS.com's 15 days up to 1 year. Body, diagram and alt text changed together; nothing else. Nothing is scheduled; the post waits for Gate 2 on the changed parts.

## 2026-11-26 (KST) — Change of Address: Gate 2 round 2 FIX applied (diagram card)

Gate 2 on `3cf9bce` accepted the body and alt text but found the bottom diagram card had dropped conditions: "at least" and "business days" (USPS.com, 7-10 days after approval) and "within" and "business days" (FAQ, mail starts arriving within 7-10 postal business days of the start date). The card and card 4 are rewritten to the pages' wording and the alt text matches. Body unchanged. Waiting for Gate 2 on the changed parts; nothing scheduled.

## 2026-11-26 (KST) — Registered Mail published, live QA passed

Post 181 (USPS Registered Mail) published on schedule at 15:00 KST. Logged-out live QA about 15:20 KST passed (200 on the first fetch, canonical, 141-character meta, og, robots, JSON-LD, one H1, image hash equal, no dollar or percent sign, 5 internal links 200 including Return Receipt, 3 external links noopener, sitemap, feed, home, category). Backlog row 46 set to published. No action needed.

## 2026-11-26 (KST) — Money Orders: Gate 2 round 1 FIX applied

Gate 2 asked for two corrections. Payees: the DMM states a single identifiable payee when the order is completed (3.2.4) and rules for several payees when it is cashed (3.3.5); the article now separates the clauses and situations and says the DMM does not reconcile them. Lost receipt: the FAQ's "you may still complete the inquiry form" sentence belongs to its damaged or spoiled steps, not its lost or stolen steps (which say to take the receipt); body, diagram and alt text now say so. Waiting for Gate 2 on the changed parts; nothing scheduled.

## 2026-11-26 (KST) — Change of Address scheduled for 2026-11-27 9 AM KST

After two Gate 2 FIX rounds and the user's whole-article PASS, both sources were re-read (no change) and the post was built from the pushed files: media 183, post 184, editor 0 invalid blocks, 375 and 320 px checked, scheduled `future` for 2026-11-27T00:00:00 UTC = 09:00 KST and re-read from WordPress. The file moved to `content/ready/`. Live QA is due about 09:20 KST on 2026-11-27. The other three posts are not scheduled (Money Orders and Customer Service/Free Boxes await Gate 2).

## 2026-11-26 (KST) — Money Orders: ID wording corrected in the pre-publication re-read

Gate 2 passed the changed parts of Money Orders (`91d5b5f`). Re-reading the sources before building the WordPress draft showed one imprecision: the FAQ requires an "acceptable primary form of identification" while USPS.com says to take a primary photo ID, and the article had merged them and called the two pages identical. The body, diagram card 2 and alt text now state each page's wording; "PS Form 6387" became "Form 6387" (DMM 509.3 wording). No other change. The post is not built in WordPress or scheduled until Gate 2 has checked this change; the slot stays 2026-11-27 3 PM KST.

## 2026-11-26 (KST) — Money Orders scheduled for 2026-11-27 3 PM KST

Gate 2 passed the changed parts of `0bdda77`. The three sources were re-read (the four spot-a-fake checks and verification options on USPS.com included; no other change), the post was built from the pushed files (media 186, post 187), editor 0 invalid blocks, 375 and 320 px checked, scheduled `future` for 2026-11-27T06:00:00 UTC = 3 PM KST and re-read from WordPress. The file moved to `content/ready/`. Live QA is due about 3:20 PM KST on 2026-11-27. Customer Service and Free Boxes still await Gate 2.

## 2026-11-26 (KST) — Customer Service: Gate 2 round 1 FIX applied

Gate 2 said the "Where the pages differ" section framed ordinary alternative routes as source conflicts (for example "TTY: 711" and the 7-1-1 relay description are not conflicting rules; tracking has an Email Us topic and a phone line as different intake routes; USAGov splits theft by USPS staff from theft or fraud by outsiders). The section, introduction sentence, meta description, diagram card and alt text now group the routes by problem ("Which route fits which problem") and no longer call anything a difference between pages. The USAGov page was re-read to confirm the wording. Not built in WordPress or scheduled until Gate 2 checks the changed parts; the slot stays 2026-11-28 9 AM KST. Free Boxes (3 PM KST) still awaits Gate 2.

## 2026-11-27 (KST) — Free Boxes: Gate 2 round 1 FIX applied; Customer Service changed parts PASS

Gate 2 passed the changed parts of Customer Service (`bdf12d7`) and asked for two fixes in Free Boxes: "business days" on the 2 to 5 day delivery time, and real product-page links in the sources. The USPS FAQ "Ordering Free Shipping Supplies" (September 29, 2026) was read and added as a source: expected delivery 2-5 business days after shipping within one business day. Re-fetching the nine product pages showed they word timing three ways (Shipping & Returns: one business day to ship, 2 - 5 days based on distance; description: 5-7 business days to ship, 2-5 business days), so the article keeps the FAQ's "expected 2 to 5 business days" for delivery and states the shipping-time difference in "Where the pages differ" without reconciling it. The Sources list now links all nine product pages. Not built in WordPress or scheduled until Gate 2 checks the changed parts; the slot stays 2026-11-28 3 PM KST, after the Customer Service post is public.

## 2026-11-27 (KST) — Customer Service scheduled for 2026-11-28 9 AM KST

Gate 2 passed the changed parts of `bdf12d7`. Contact Us, Email Us and the USAGov page were re-read (no change), the post was built from the pushed files (media 189, post 190), editor 0 invalid blocks, 375 and 320 px checked, internal links 200, scheduled `future` for 2026-11-28T00:00:00 UTC = 9 AM KST and re-read from WordPress. The file moved to `content/ready/`. Live QA is due about 9:20 AM KST on 2026-11-28. Free Boxes (3 PM KST) links to this post and still awaits Gate 2 on its fix (`d7c2e80`).

## 2026-11-27 (KST) — Free Boxes: Gate 2 round 2 FIX applied

Gate 2 on `d7c2e80` asked that the store page's "allow one business day from order receipt ... to be shipped" and the FAQ's "shipped within one business day from order receipt" not be presented as the same wording. The body, the "Time to ship" bullet, diagram cards 3 and 4 and the alt text now state each source's wording separately. The business-days wording, the FAQ source and the nine product-page links were accepted. Not built in WordPress or scheduled until Gate 2 checks the changed parts; slot stays 2026-11-28 3 PM KST.

## 2026-11-27 (KST) — Free Boxes: Gate 2 round 3 FIX applied

Gate 2 on `b99c464` accepted the separated shipping wording and found one wrong sentence: the article said the pages do not say what happens if a free box is used with a different service, but the FAQ says Priority Mail or Priority Mail Express packaging used on any other class of mail is charged the applicable Priority Mail or Priority Mail Express price. The FAQ was re-read; the body now states that rule (no amounts) and the "do not say" paragraph no longer claims otherwise. Diagram and PNG unchanged. Not built in WordPress or scheduled until Gate 2 checks the changed parts; slot stays 2026-11-28 3 PM KST.

## 2026-11-27 (KST) — Free Boxes scheduled for 2026-11-28 3 PM KST

Gate 2 passed the round 3 changed parts of `b3e0e76`. The listing, nine product pages, Contact Us supply line and FAQ were re-read (no change), the post was built from the pushed files (media 192, post 193), editor 0 invalid blocks, 375 and 320 px checked, scheduled `future` for 2026-11-28T06:00:00 UTC = 3 PM KST and re-read from WordPress. The file moved to `content/ready/`. The customer-service link returns 404 until post 190 publishes at 9 AM KST on 2026-11-28; a check at 2:30 PM KST confirms it is public before this post goes live, and live QA follows about 3:20 PM KST. All four posts of the 2026-11-27 and 2026-11-28 plan are now scheduled or published (Change of Address published 2026-11-27 9 AM KST; its live QA was due about 9:20 AM KST).

## 2026-11-27 (KST) — Change of Address published, live QA passed

Post 184 (USPS Change of Address) published on schedule at 09:00 KST. Logged-out live QA about 09:20 KST passed (200 on the first fetch, canonical, 147-character meta, og, robots, JSON-LD, one H1, no comment form or pingback, image hash `f9d7b3f46a4befa1` equal to the repository file, alt 1,298 characters, "Two timing details", "7-10" and "364" present, no dollar or percent sign, 3 internal links 200, external links noopener, sitemap, feed, home, category; public posts 44). Backlog row 47 set to published. No action needed.

## 2026-11-27 (KST) — Money Orders published, live QA passed

Post 187 (USPS Money Orders) published on schedule at 3 PM KST. Logged-out live QA about 3:20 PM KST passed. The first two fetches returned a cached 404 although the post was already `publish` and listed in the sitemap, feed, home page and category page; later fetches returned 200 (known first-fetch cache behaviour for a new post). Canonical, 137-character meta, og, robots, JSON-LD, one H1, no comment form or pingback, image hash `d747d458a2e76edd` equal to the repository file, alt 1,209 characters, the FAQ and USPS.com ID wordings, "Form 6387", DMM 3.2.4 and 3.3.5 payee wording, no dollar or percent sign, the Claims link 200, external links noopener. Backlog row 48 set to published; public posts 45. No action needed.

## 2026-11-28 (KST) — Customer Service published, live QA passed

Post 190 (USPS Customer Service) published on schedule at 9 AM KST. Logged-out live QA about 9:20 AM KST passed (200, canonical, 144-character meta, og, robots, JSON-LD, one H1, no comment form or pingback, image hash `e02240bd3773738b` equal to the repository file, alt 920 characters, the "Which route fits which problem" section, the three phone numbers and their dated hours, no dollar or percent sign, tracking and missing-mail links 200, external links noopener, sitemap, feed, home, category; public posts 46). Backlog row 49 set to published. The customer-service URL returns 200, so the link in the Free Boxes post (3 PM KST) resolves; the 2:30 PM KST check still runs before that post goes live. No action needed.

## 2026-11-28 (KST) — Free Boxes published, live QA passed; four-post plan complete

Post 193 (USPS Free Boxes and Envelopes) published on schedule at 3 PM KST. Logged-out live QA about 3:20 PM KST passed (200, canonical, 143-character meta, og, robots, JSON-LD, one H1, no comment form or pingback, image hash `59ec10ac3aecd01d` equal to the repository file, alt 900 characters, the business-days wording, the store-text and FAQ shipping wordings kept separate, the FAQ rule on packaging used for another class of mail, the "Time to ship" bullet, the FAQ and nine product-page links, no dollar or percent sign, four internal links 200 including customer service, external links noopener, sitemap, feed, home, category; public posts 47). Backlog row 50 set to published. The 2026-11-27 and 2026-11-28 plan (Change of Address, Money Orders, Customer Service, Free Boxes) is complete: all four published and live-QA'd. No action needed.

## 2026-11-30 (KST) — Six-post plan for 2026-11-30 to 2026-12-02; slots already past; Click-N-Ship rewritten

The user supplied `click-n-ship-draft.bundle` (commit `344cadf`, based on `d3e4d71`) and asked for six posts, two per day at 9 AM and 3 PM KST from 2026-11-30 to 2026-12-02, with past slots reported. Survey time was 08:36 KST on 2026-11-30: the 2026-11-30 9 AM slot cannot be met and the 3 PM slot needs Gate 2 by about 2 PM KST. Basic plan: Click-N-Ship 2026-11-30 3 PM (or the next free slot), TSA scissors 2026-12-01 9 AM, Label Broker 2026-12-01 3 PM, TSA knives 2026-12-02 9 AM, Signature Confirmation 2026-12-02 3 PM, and a sixth post (mail theft) on 2026-12-03 9 AM only if the user approves a slot outside the requested range. The report to the user says the 2026-11-30 9 AM slot is past and asks for no answer before work continues. Topics and rejected candidates: `docs/next-candidates-2026-11-30.md`.

The bundle draft was re-read against the three USPS pages (103 of 103 phrase checks), corrected where its wording differed from the sources (stale-date wording, conditional pickup, Label Broker location wording, paper), and rewritten into house style with a diagram and long alt text. It is a draft until Gate 2 passes; nothing is scheduled.

## 2026-11-30 (KST) — TSA scissors article drafted (second of six)

Drafted from three TSA What Can I Bring pages (Scissors, Multi-tools, Sewing Needles); Gate 1 done (21 of 21 phrase checks). The pages are dated 2017 and 2018, which the article states; it makes no claim about current checkpoint practice. Planned slot 2026-12-01 9 AM KST, after Gate 2 and a pre-publication re-read. Backlog row 52.

## 2026-11-30 (KST) — USPS Label Broker article drafted (third of six)

Drafted from the USPS.com Label Broker page and USPS FAQ 000006815; Gate 1 done (54 of 54 phrase checks). Kept separate from the Click-N-Ship article by centring on the Label Broker ID, the printer and no-printer routes, and the FAQ's limits; the return-label phrase is covered through the store-sent QR code instead of a separate article. The body links to the Click-N-Ship article, which must be public first (otherwise the link is removed before publishing). Planned slot 2026-12-01 3 PM KST. Backlog row 53.

## 2026-11-30 (KST) — TSA knives article drafted (fourth of six)

Drafted from six TSA What Can I Bring pages (Knives, Pocket Knife, Swiss Army Knife, Utility Knives/Knife, Meat Cleavers, Utensils); Gate 1 done (34 of 34 phrase checks, absence checks on the item text). Two drafting errors were caught in review and fixed before commit: the count of pages carrying the sheathed advice (four, not five) and an overstated "three ways" for the butter-knife wording. Planned slot 2026-12-02 9 AM KST; it links to the scissors article, whose slot comes first. Backlog row 54.

## 2026-11-30 (KST) — USPS Signature Confirmation article drafted (fifth of six)

Drafted from two USPS FAQ articles (Signature Confirmation 000007319, Proof of Delivery 000007102) and the USPS.com extra services page; Gate 1 done (43 of 43 phrase checks, absence checks for the three differences). Demand is weak by the relative Trends index (reported to the user); it was kept because the topic is distinct from Certified Mail, Return Receipt and Registered Mail. All three pages state fees; the article gives none. Planned slot 2026-12-02 3 PM KST. Backlog row 55.

## 2026-11-30 (KST) — USPS Mail Theft article drafted (sixth of six)

Drafted from the USPS FAQ "Mail Theft" (000007940) and two Postal Inspection Service pages (Mail & Package Theft, Report); Gate 1 done (71 of 71 phrase checks, absence checks for the tip-detail, tracking-number and "do not say" items). Demand is low by the relative Trends index; kept because the three official pages are clear and the topic is distinct from the other USPS posts. The article gives no amounts and does not repeat the arrest figures on the USPIS page. Planned slot 2026-12-03 9 AM KST is outside the requested range and needs the user's approval; if the user declines, it waits for the next free slot. Backlog row 56.

## 2026-11-30 (KST) — Click-N-Ship Gate 2 round 1 = FIX applied

Gate 2 (user relay, checked at `55a3a91`) returned FIX on the Click-N-Ship article: (1) refund timeframe boundaries, (2) source differences read as conflicts, (3) print-after-ship-date sentence. Re-read the live FAQ 000007500 refund section and fixed only those parts: the three refund conditions are stated as the page words them, the differences section is retitled and framed as detail or scope (diagram gray card and alt updated), and the Shipping History print deadline is stated without extending it to Label Broker. Nothing else changed. The other five drafts have no Gate 2 verdict yet.

## 2026-11-30 (KST) — FAQ dates added to three USPS drafts before publishing

While re-reading sources before publishing Click-N-Ship, the FAQ article view (faq.usps.com/s/article/...) turned out to show update dates that the older /articles/Knowledge/ URLs used for Gate 1 do not: 000007274 May 19, 2026; 000007500 Nov 19, 2026; 000006815 May 28, 2026; 000007319 Oct 17, 2024; 000007102 Jul 12, 2023. The statements "no update date shown" in the Click-N-Ship, Label Broker and Signature Confirmation drafts were corrected (intro and Sources only; no claim text changed). The mail theft draft already used the dated article view (Oct 5, 2026). Needs a quick Gate 2 check with the next push.

## 2026-11-30 (KST) — Click-N-Ship scheduled

After Gate 2 PASS on `00aff33` and on the FAQ date edits in `e982c45`, the three source pages were re-read right before publishing (FAQ 000007274 and 000007500 key passages incl. the refund timeframe, USPS.com page return-label and pickup lines; no content changes). The post was built from the pushed `e982c45` files: media 195 (SHA-256 prefix `5fbc139e26590d13` matched), post 196 in Postal service and stamps, Rank Math description and focus keyword set, editor 0 invalid blocks, 375 and 320 px previews without horizontal overflow, three internal links public. Scheduled for 2026-11-30 15:00 KST (06:00 UTC, status `future` read back). Live QA reminder set for 15:20 KST. Moved to `content/ready/`.

## 2026-11-30 (KST) — Scissors article: sewing-tools scope aligned with TSA wording

A pre-review comment (user relay, `e982c45`) found that the diagram, alt text and table said "other tools with blades" while the body and the TSA Sewing Needles page limit the checked-bag rule to circular thread cutters and "any other cutter or needlepoint tools that contain blades". Re-read the TSA page (updated April 25, 2017) and aligned the table, alt text and diagram to that wording; no other claim changed.

## 2026-12-01 slot — Scissors article scheduled (recorded 2026-11-30 KST)

After Gate 2 PASS on the scope fix in `36741ba`, the three TSA pages were re-read right before publishing (Scissors May 11, 2017; Multi-tools April 17, 2018; Sewing Needles April 25, 2017; wording unchanged). Built from the pushed `36741ba` files: media 198 (SHA-256 prefix `810c120f5c4bded0` matched), post 199 in Airport security rules, Rank Math description (147 characters) and focus keyword set, editor 0 invalid blocks, 375 and 320 px previews without page-level overflow (the table scrolls inside its figure, as the other TSA table posts do), razor link public. Scheduled for 2026-12-01 09:00 KST (00:00 UTC, status `future` read back). Live QA reminder set for 09:20 KST. The knife article may link to this post only after it is public.

## 2026-11-30 (KST) — Label Broker Gate 2 round 1 = FIX applied

Gate 2 (user relay, `36741ba`) returned FIX on the Label Broker article: (1) the customs/First-Class Mail/11-label limits are Click-N-Ship rules, not rules for every Label Broker label; (2) "most" must stay "most automated Post Office locations"; (3) counter and kiosk are two routes, not an unresolved conflict; plus a note on the 11:59 PM Central Time print deadline in the FAQ screenshot. Re-read the live FAQ (including the screenshot image descriptions) and fixed those parts in the article, the diagram and the alt text. Nothing else changed.

## 2026-11-30 (KST) — Label Broker Gate 2 round 2 = FIX applied

Gate 2 (user relay, `3229b6a`) found one remaining issue: the diagram card "Click-N-Ship labels only: ..." could be read as Label Broker being limited to Click-N-Ship labels, although the USPS.com page also describes IDs from stores and ecommerce platforms. The card now reads "For Click-N-Ship labels: ..." (text and alt already scoped). No other change.

## 2026-11-30 (KST) — Mail theft: slot decision and Gate 2 round 1 FIX applied

Slot: because the 2026-11-30 9 AM KST slot had already passed, the user decided to add an evening slot: mail theft at 2026-11-30 9 PM KST, so six posts run from 11/30 to 12/2 (Click-N-Ship 3 PM, mail theft 9 PM, scissors 12/1 9 AM, Label Broker 12/1 3 PM, knife 12/2 9 AM, Signature Confirmation 12/2 3 PM). Gate 2 round 1 on `55a3a91` = FIX: (1) the vandalism table columns were merged; the live FAQ table was re-read and each column is now stated separately; (2) diagram card 3 said "Tracking number" for every item; it now says "Package with tracking number" and "Letter mail or package without tracking". Nothing else changed.

## 2026-11-30 (KST) — Mail theft Gate 2 round 2 FIX applied

Gate 2 (user relay, `eb0a078`) found the same tracking-number scope issue once more in the body bullet "Where to report" (it said the two forms depend on whether the item has a tracking number) and the front matter date still 2026-12-03. The bullet now names the two FAQ forms by what they are for (package with a tracking number; letter mail or package without one) and the date is 2026-11-30 for the 9 PM KST slot. No other change.

## 2026-11-30 (KST) — Mail theft scheduled for 9 PM KST

After Gate 2 PASS on `25d2140`, the three source pages were re-read (FAQ 000007940 dated Oct 5, 2026 and the two USPIS pages; unchanged). Built from the pushed `25d2140` files: media 203 (SHA-256 prefix `7fa8543bee8a370c` matched), post 204 in Postal service and stamps, Rank Math description (142 characters) and keyword set, editor 0 invalid blocks, 375 and 320 px previews without overflow, the three internal links public. Scheduled for 2026-11-30 21:00 KST (12:00 UTC, status `future` read back). Live QA reminder set for 21:20 KST. Moved to `content/ready/`.

## 2026-11-30 (KST) — Knife and Signature Confirmation Gate 2 FIX applied

Knife (user relay, `ca88657`): the Knives page exception was joined with "or" in one place and "and" elsewhere. After re-reading the six TSA pages in the built-in browser, the article now quotes the page's own phrase ("rounded-blades, blunt edges without serration/teeth such as butter knives, or plastic cutlery") in the alt, table, body, differences bullet and diagram, without saying whether its parts are separate alternatives, and describes the Utensils header as the answer for utensils as a category with the text limiting knives in carry-on. The reviewer cannot open the TSA pages (403), so all six are re-read at publication. Signature Confirmation (user relay, `e982c45`): the diagram's "No USPS Tracking" now names Signature Confirmation itself as the subject and says tracking may come with the mail's base service (USPS.com lists USPS Tracking as a separate service depending on mail class; the FAQ tells you to track the item to request the signature); the Proof of Delivery description now says the email can be requested with or without the delivery address (FAQ 000007102). Nothing else changed. Not yet scheduled: waiting for re-review PASS.

## 2026-11-30 (KST) — Signature Confirmation Gate 2 follow-up FIX

Gate 2 (user relay, `90996cc`) found that the body sentence "The pages do not say which items carry it" conflicted with the USPS.com comparison table, which lists USPS Tracking by mail class. The table was re-read: USPS Tracking is "Included" for Priority Mail Express, Priority Mail, USPS Ground Advantage, Media Mail, Parcel Select Non-presort, Library Mail and Bound Printed Matter, and "Available" for First-Class Mail (letters and flats) and USPS Marketing Mail with the purchase of a trackable extra service such as Certified Mail or Registered Mail. The sentence was replaced by that table summary. The knife article passed on `90996cc`; the Signature Confirmation article is still not scheduled.

## 2026-11-30 (KST) — Knife and Signature Confirmation scheduled for 12/2

After Gate 2 PASS (knife on `90996cc`, Signature Confirmation on `379c642`), both articles were built from the pushed `379c642` files. Knife: the six TSA pages were re-read (Knives dated Sep 14, 2023, Utility Knives/Knife May 3, 2023, Pocket Knife Jun 12, 2017, Swiss Army Knife Aug 22, 2017, Meat Cleavers May 4, 2017, Utensils May 23, 2017; wording unchanged), media 206 (SHA-256 prefix `4fb4b67ae6aa8fab` matched), post 207 in Airport security rules, Rank Math description (147 characters) and keyword set, editor 0 invalid blocks, 375 and 320 px previews without page overflow, scheduled for 2026-12-02 09:00 KST (00:00 UTC, status `future` read back). The scissors link target is a post still waiting for its 12/1 9 AM KST slot, so the 12/1 9:20 AM live QA must confirm it is public; if scissors did not publish, remove the link from post 207 before 12/2 9 AM. Signature Confirmation: media 208 (`11dd048983cca284` matched), post 209 in Postal service and stamps, Rank Math description (140 characters) and keyword set, editor 0 invalid blocks, previews without overflow, three internal links public, scheduled for 2026-12-02 15:00 KST (06:00 UTC, status `future` read back). Both moved to `content/ready/`.

## 2026-11-30 (KST) — Label Broker scheduled for 12/1 3 PM KST

Click-N-Ship (WP 196) published at 3 PM KST and a logged-out fetch returned 200 with the expected canonical, one H1, robots index and image (the full 3:20 PM live QA is still to be run). The Label Broker links (Click-N-Ship and package pickup) returned 200 logged out. Before scheduling, the FAQ (Article 000006815, dated May 28, 2026, same wording on the checked passages) and the USPS.com Label Broker page (free printing, 8-10 character ID, counter or kiosk, no update date) were re-read and match the article. Post 202 was set to `future` for 2026-12-01 06:00 UTC (15:00 KST), status and date re-read after saving, moved to `content/ready/`. Live QA reminder for 12/1 3:20 PM KST.

## 2026-11-30 (KST) — Click-N-Ship live QA

At 3:20 PM KST the published post (WP 196) was checked logged out: HTTP 200, canonical as expected, title, meta description 136 characters, og title and image, robots index, BlogPosting JSON-LD, one H1, no comment form or pingback, image with alt, no $ or %, three internal links 200, three external links with `_blank noopener`, present in the post sitemap (48 posts), feed, home and the Postal service and stamps category. No problems found.

## 2026-11-30 (KST) — Mail theft live QA

At 9:20 PM KST the published post (WP 204) was checked logged out: HTTP 200, canonical as expected, title, meta description 142 characters, og title and image, robots index, BlogPosting JSON-LD, one H1, no comment form or pingback, image with alt, no $ or %, the three internal links 200, three external links with `_blank noopener`, key reporting phrases present, present in the post sitemap (49 posts), feed, home and the Postal service and stamps category. No problems found. The scissors post returns 404 logged out until its 12/1 9 AM KST slot, as expected.

## 2026-11-30 — December 3 two-post authorship exception

At the user’s explicit request, ChatGPT authors the two December 3 drafts and associated source, QA and diagram files; Claude is the independent final reviewer for these two articles. This exception applies to December 3 posts only. Neither draft is approved or scheduled. Search demand has not been measured.

## 2026-11-30 (KST) — Independent review of the December 3 kiosk and APV drafts

Claude reviewed both ChatGPT-authored drafts (`de05919`) against the USPS pages re-read in the browser. The factual claims matched the sources. Fixes applied in the repository: kiosk article (Label Broker kiosk locator link, source dates, Sources list in house form, PO Box wording) and APV article (unclear lead sentence, source dates, Sources list in house form, leading-zero rule for the adjustment ID, postage-due wording); both diagrams rebuilt at 800 px without the internal "verify before publication" footer. Neither article is scheduled; each needs the user's relay of Gate 2, then the pre-publication source re-read, WP draft, editor and mobile checks. The kiosk article links the Label Broker article (scheduled 12/1 3 PM KST), which must be public first.

## 2026-11-30 (KST) — December 3 kiosk and APV posts scheduled

After Gate 2 PASS on `beccb3f` (the user relayed the reviewer's final PASS; the reviewer's own check of the FAQ dates and of the WordPress rendering rests on Claude's report), both articles were built from the pushed `beccb3f` files after re-reading all seven USPS sources (FAQ dates unchanged: 000007104 May 21, 2026; 000007829 May 19, 2026; 000007268 May 6, 2026; 000006175 May 19, 2026; the two USPS.com pages show no date; all checked phrases found). Kiosk: media 217 (SHA-256 prefix `00491a077d875a0f` matched), post 218, scheduled for 2026-12-03 09:00 KST (00:00 UTC). APV: media 219 (`2564e42ef43a94da` matched), post 220, scheduled for 2026-12-03 15:00 KST (06:00 UTC). Both in Postal service and stamps with Rank Math description (121 and 139 characters) and keyword, editor 0 invalid blocks, 375 and 320 px previews without overflow, status `future` read back. The media files carry a `-1` suffix in their URLs because two earlier uploads of the same filenames already existed in the media library (IDs 215 and 216, uploaded at 14:19 UTC, not attached to any post, not created in this session); they were left untouched. The kiosk article links the Label Broker article, which returned 404 logged out until its 12/1 3 PM KST slot, so the 12/1 3:20 PM QA must confirm it is public.

## 2026-12-01 (KST) — Scissors live QA

At 9:20 AM KST the published post (WP 199) was checked logged out: HTTP 200, canonical as expected, title, meta description 147 characters, og title and image, robots index, BlogPosting JSON-LD, one H1, no comment form or pingback, image with alt, no $ or %, the sewing-tools scope sentence present, the razor link 200, three external links with `_blank noopener`, present in the post sitemap (50 posts), feed, home and the Airport security rules category. No problems found. The knife post (WP 207) correctly returns 404 logged out until its 12/2 9 AM KST slot, and now has a public scissors link target.

## 2026-12-01 (KST) — Label Broker live QA

At 3:20 PM KST the published post (WP 202, status `publish`, date_gmt 06:00:00) was checked logged out: HTTP 200, canonical as expected, title, meta description 134 characters, og title, image and type article, robots index, BlogPosting JSON-LD with datePublished 2026-12-01T01:00:00-05:00, one H1, no comment form or pingback, image src and alt as in the article, no $ or % in the body. Key sentences present: Click-N-Ship-only limits worded as "for Click-N-Ship labels", counter and kiosk routes described, and the ID validity period is not claimed (the article says the FAQ does not give one and does not say whether the 11:59 PM Central deadline is the ID validity). Internal links to Click-N-Ship and package pickup returned 200; both external links open in a new tab with noopener. The post is in the post sitemap, feed, home page and the Postal service and stamps category page. Public post count 51. The kiosk article (WP 218, scheduled 12/3 9 AM KST) links this post, so that link target is now public.

## 2026-12-02 (KST) — Knife live QA

At 9:20 AM KST the published post (WP 207, status `publish`, date_gmt 00:00:00) was checked logged out: HTTP 200, canonical as expected, title, meta description 147 characters, og title, image and type article, robots index, BlogPosting JSON-LD with datePublished 2026-12-01T19:00:00-05:00, one H1, no comment form or pingback, image src and alt as in the article, no $ or % in the body. Key sentences present: the Knives page exception quoted as written ("rounded-blades, blunt edges without serration/teeth such as butter knives, or plastic cutlery") and the Utensils page explained as the answer for utensils as a category, with the six page dates. The internal link to the scissors article returned 200 (public); all six external links open in a new tab with noopener. The post is in the post sitemap, feed, home page and the Airport security rules category page. Public post count 52.

## 2026-12-02 (KST) — December 4 slots: two Claude-written drafts

The user asked to fill the schedule through December 4 (the Excel blog's list already runs to December 4). The Stateside blog had posts scheduled through December 3 3 PM KST, so two new articles were drafted for December 4 9 AM KST (TSA, baby formula and breast milk) and 3 PM KST (USPS insurance). Claude wrote both, chose the topics (published articles do not cover them; the USPS.com insurance page and the TSA infant-liquids pages are official sources) and ran Gate 1 (43 of 43 and 42 of 42 phrase checks). The user chose to stop at drafts and wait for the ChatGPT Gate 2 review before any scheduling. Search demand was not measured for either topic. Nothing was uploaded to WordPress.

## 2026-12-02 (KST) — December 4: USPS insurance scheduled, TSA formula on hold

ChatGPT Gate 2 on `da017ba` found that the over-$500 signature record excludes returns products (DMM 503 4.3.1) and that APO/FPO/DPO items over $500 get signature service only with a hardcopy return receipt (1.4.2 footnote 3). Claude read both in the DMM page and fixed the body (`4abbb87`); a second Gate 2 check then asked for the image and alt to separate the delivery scan (includes qualifying returns products) from the signature record (excludes them), fixed in `8d86a76` (the first attempt, `fa569aa`, carried stale image files and is superseded). ChatGPT passed `8d86a76`. On the user's instruction the USPS insurance article was built from the pushed `8d86a76` (media 230, post 231) and scheduled for December 4, 3 PM KST (`future`, date_gmt 06:00:00, category Postal service and stamps, comments and pingbacks closed, Rank Math description and focus keyword set; editor 29 blocks, none invalid; 375 and 320 px preview without page overflow). The TSA baby formula and breast milk article stays on hold: Claude re-read all four TSA pages and found no change needed, but ChatGPT could not open the TSA pages and does not record an independent PASS. The 9 AM slot on December 4 is empty.

## 2026-12-02 (KST) — TSA formula: source-excerpt file for ChatGPT

ChatGPT cannot open the TSA pages, so at the user's direction (option 2) Claude wrote `research/sources/baby-formula-breast-milk-tsa-excerpts-2026-12-02.md`: the four pages' URLs, tab titles, page dates, the full relevant text copied on 2026-12-02, and a 24-row table of article claims against excerpts. ChatGPT will compare the draft with that file. This checks that the quoted wording and the draft agree; it is not an independent read of the live TSA site and is not recorded as one. The article stays on HOLD and is not scheduled; the December 4 9 AM slot stays empty until the review comes back.

## 2026-12-02 (KST) — TSA formula: Gate 2 FIX on the excerpt comparison

ChatGPT compared the draft (`da017ba`) with the excerpt file (`95b70cd`) and found one sentence to fix: the draft said the FAQ 'says the same' about cooling accessories, but the FAQ's list (formula, breast milk, juice) differs from the Baby Formula page's list (adds toddler drinks and baby/toddler food). Claude revised the sentence to give the FAQ's own list and to say the FAQ separately allows teethers, and noted in the QA file that the review compared copied excerpts and was not an independent read of the live TSA site. The article stays on HOLD for a Gate 2 re-check on the fix commit; the December 4 9 AM slot stays empty.

## 2026-12-02 (KST) — December 4 9 AM: TSA formula and breast milk scheduled

ChatGPT passed the article on the pushed `657709c` after the FAQ cooling-accessory sentence was fixed. The review compared the draft with the TSA excerpt file Claude copied on 2026-12-02; ChatGPT did not open the TSA site, so the pass is not recorded as an independent check of the live pages (Claude's own re-read of all four pages found no change needed). On the user's instruction the article was built from `657709c` (media 233, post 234) and scheduled for December 4, 9 AM KST (`future`, date_gmt 2026-12-04 00:00:00, WordPress local 2026-12-03 7 PM, category Airport security rules, comments and pingbacks closed, Rank Math description and focus keyword set; editor 23 blocks, none invalid; 375 px preview with no page overflow; 320 px preview with no page overflow, the table scrolls inside its box). Both December 4 slots are now scheduled (WP 234 at 9 AM, WP 231 at 3 PM). Live QA set for 9:20 AM KST.

## 2026-12-02 (KST) — Signature Confirmation live QA

At 3:20 PM KST the published post (WP 209, scheduled 3 PM KST) was checked logged out with a cache-buster: HTTP 200, canonical as expected, title, meta description 140 characters, og title, image and type article, robots index, BlogPosting JSON-LD with datePublished 2026-12-02T01:00:00-05:00, one H1, no comment form or pingback, one image (src as uploaded; alt 896 characters), no $ or % in the body. Key sentences present: the FAQ says Signature Confirmation itself does not provide USPS Tracking; the USPS.com comparison-table list of mail classes with tracking included or available; the Proof of Delivery email with or without a delivery address. The three internal links (Tracking Status, Registered Mail, Return Receipt) returned 200 and their H1s equal the link text; the three external links open in a new tab with noopener. The post is in the post sitemap, feed, home page and the Postal service and stamps category page. Public post count 53 (the REST total logged out). The kiosk article (WP 218, 9 AM KST on December 3) is next.

## 2026-12-03 (KST) — Kiosk live QA

At 9:20 AM KST the published post (WP 218, scheduled 9 AM KST) was checked logged out with a cache-buster: HTTP 200, canonical as expected, title, meta description 121 characters, og title, image and type article, robots index, BlogPosting JSON-LD with datePublished 2026-12-02T19:00:00-05:00, one H1, no comment form or pingback, one image (alt 396 characters, equal to the article), no $ or % in the body. The opening sentence and the Label Broker sentence are present. Both internal links returned 200 and their H1s match: the Label Broker article (public since 2026-12-01) and the Tracking Status article. Five external links (two USPS locator links, the Self-Service Kiosks FAQ, the Label Broker page and the tracking-number FAQ) open in a new tab with noopener; the reminder text said four, but the article has five. The post is in the post sitemap, feed, home page and the Postal service and stamps category page. Public post count 54. Next: APV (WP 220) at 3 PM KST.

## 2026-12-03 (KST) — APV live QA

At 3:20 PM KST the published post (WP 220, scheduled 3 PM KST) was checked logged out with a cache-buster: HTTP 200, canonical as expected, title, meta description 139 characters, og title, image and type article, robots index, BlogPosting JSON-LD with datePublished 2026-12-03T01:00:00-05:00, one H1, no comment form or pingback, one image (alt 407 characters, equal to the article), no $ or % in the body. Key sentences present: the 60-day dispute window is attributed to the USPS.com page, and the FAQ's Revenue Assurance ID or USPS Adjustment ID is described as a 15-digit number that may begin with up to five zeroes, with the instruction not to include those leading zeroes. Both internal links (Click-N-Ship and Free Boxes and Envelopes) returned 200 and their H1s match; the four external links open in a new tab with noopener. The post is in the post sitemap, feed, home page and the Postal service and stamps category page. Public post count 55. Next: TSA formula and breast milk (WP 234) at 9 AM KST on December 4, then USPS insurance (WP 231) at 3 PM.

## 2026-12-03 (KST) — keyword check, Click-N-Ship FAQ re-read, candle draft

- Search Console (US, Nov 4 to Dec 1): the daily table sums to the headline (7 clicks, 3,875 impressions); the page table and the query table each sum to 4 clicks and about 2.29K impressions. The cause of the gap is not determined (Google says summary and table totals can differ by aggregation; that is not confirmed as the cause here). No Label Broker or Click-N-Ship page or query appears in this window.
- Click-N-Ship FAQ 000007274 now shows "Dec 2, 2026" (our Click-N-Ship post cites May 19, 2026). Re-read on 12/3: every point the post relies on still matches. The FAQ also mentions a Batch option and a USPS Label Delivery alternative that the post does not cover; whether these are new on Dec 2 is unknown (earlier source notes did not record them). No edit made. Label Broker FAQ 000006815 is unchanged (May 28, 2026). One gap in the Label Broker post: the FAQ's last bullet (an ineligible label in the cart hides the Label Broker option; eligible labels can get a code from Shipping History) is not stated in the post. Proposed one-sentence addition, not applied (published post; needs approval).
- Candle draft created for 12/5 9 AM KST; Gate 1 only; no scheduling.
- AdSense: Stateside is not in the site list (cleansheethq.com and ratebox.tistory.com only, both "Getting ready"). Stateside privacy policy still says no ad or analytics scripts; no change made.

## 2026-12-03 (KST) — candle article scheduled, Hold for Pickup drafted

- TSA candle article: ChatGPT Gate 2 PASS on `c664897` (excerpt comparison; limit recorded). WP draft built from `c664897` (post 238, media 237; PNG hash matched `c7b20d31504d9a04`), editor 19 blocks 0 invalid, 375 and 320 px no overflow, scheduled 2026-12-05 9 AM KST (date_gmt 2026-12-05T00:00:00, status `future` re-read). Live QA reminder registered for 9:20 AM KST on 12/5.
- Hold for Pickup: new draft for the 12/5 3 PM slot; Gate 1 done; Gate 2 and scheduling pending. Demand unconfirmed (stated in brief, QA and backlog). Noted: the Redelivery article's source date (April 7, 2026) is now stale because the Second and Final Notice FAQ shows Dec 1, 2026; not edited.
- Label Broker: one-sentence proposal written in `docs/proposed-edit-label-broker-2026-12-03.md`; later applied the same day after Gate 2 PASS (see the next entry).
- AdSense readiness document revised after ChatGPT's review: no "ads already shown" wording before they are; a plugin is not assumed; provider, cookies, opt-out links and consent settings are to be confirmed before publishing the policy.

## 2026-12-03 (KST) — Gate 2 on 158a9c9: Hold for Pickup fixes, Label Broker sentence applied

- Hold for Pickup (draft, still not scheduled): ChatGPT Gate 2 on `158a9c9` = FIX (3 items), applied in the next commit: (a) scope: "in the usual case" the sender requests it at mailing; Package Intercept named as a separate, fee-based, conditional route in the lead, comparison table, image card 1 and alt; (b) day-count basis kept by source (Hold for Pickup FAQ and DMM 507 give none; the Second and Final Notice FAQ gives "after first attempt" only in the Priority Mail Express Hold for Pickup row); (c) commercial Priority Mail Express exclusions added (FAQ: Military Service, Open and Deposit); DMM 507 refers to 213.4.2 or 213.4.3, and DMM 213 lists 4.3 Military Service and 4.4 Open and Distribute; both shown side by side, not reconciled. The Priority Mail Express second-notice difference stays side by side. Demand unconfirmed (not a blocker per Gate 2). 320 px not checked yet (no WP draft). Next: push, Gate 2 re-review.
- Label Broker (WP post 202, published): Gate 2 PASS on the proposed sentence. FAQ 000006815 re-read right before editing (unchanged). Added at the end of the "Which Click-N-Ship labels qualify" bullet: "For the eligible labels in such a cart, the FAQ says you can open the Label Details in Click-N-Ship Shipping History and request a Label Broker code." Updated via REST (status stayed publish; modified 2026-12-03 03:29 site time); editor 27 blocks, 0 invalid, not dirty; public page logged out: HTTP 200, canonical, one H1, sentence present, BlogPosting JSON-LD, no comment form; the four content links unchanged. Repo `content/ready/usps-label-broker-how-it-works.md` updated to match.
- AdSense readiness document revised again after Gate 2: Version A split into A1 (nothing installed yet: ads not shown, no ad code installed, provider and possible cookies and opt-out explained, update promised before code goes in) and A2 (code installed, review pending, ads not shown); a separate record of states (site added, connection method, review, consent setting, ads served, revenue); Version B now follows Google AdSense Help article 1348695 (read 2026-12-03, Korean machine-translated copy): adds the Google advertising-cookie sentence, aboutads.info and a place for other vendors. Nothing applied to the site.
- Redelivery article: all four cited sources re-read and compared in full (`docs/redelivery-source-recheck-2026-12-03.md`). Only the date of FAQ 000006169 changed (now Dec 1, 2026; article cites Apr 7, 2026); no contradiction with the published text found. Article not edited; a refresh needs approval.

## 2026-12-04 (KST) — Gate 2 re-review of 0698153 (pushed): two remaining items

- Hold for Pickup: removed "not by the recipient" from the Package Intercept sentence (an authorized representative could be the recipient); the draft now says the pages read do not say who the representative can be. Still a draft, not scheduled; needs Gate 2 re-review of the new commit.
- AdSense readiness: Version A2 split so that publishing only an ads.txt file (no script or meta tag on the pages) is separate from A3, where an AdSense script or meta tag is installed in the page head; each has its own wording and the policy sentence on "no advertising code" is tied to what the page source shows. Nothing applied to the site.
- Redelivery: no public edit. The re-check of the four cited sources is recorded internally (`docs/redelivery-source-recheck-2026-12-03.md`); the cited date of FAQ 000006169 stays unchanged in the published post unless the user later approves a refresh.
- Re-review of 9dd563f (ChatGPT): FIX on Hold for Pickup, applied in the next commit: the sentence after the Package Intercept sentence no longer says a recipient cannot add the service (it could clash with a recipient who is an authorized representative); it now says the pages read describe no step for a recipient acting as recipient and do not say who can be an authorized representative. AdSense readiness: A2 and A3 now say "Google is reviewing the site" only if the AdSense screen shows review status on the day. Nothing applied to the site. Hold for Pickup stays unscheduled until the next re-review.

## 2026-12-04 (KST) — Hold for Pickup scheduled

- ChatGPT Gate 2 PASS on `bc50725` (pushed; raw files and PNG hash `68968668a53a865f` verified). WP draft built from that commit: post 241, media 240 (title = article title, alt 1,045 characters), category Postal service and stamps, comments and pings closed, Rank Math description (147 characters) and focus keyword set. Editor: 28 blocks (8 headings, 14 paragraphs, 3 lists, 2 tables, 1 image), 0 invalid, not dirty.
- Mobile preview: 375 px no overflow; 320 px no page overflow, image 260 px wide, nothing clipped, tables readable at 11 px. Note: the comparison table at 320 px is 6 px wider than its scroll box (266 vs 260), so its right border is slightly cut and the box scrolls by that amount; caused by the longer "Who asks" cell for Hold for Pickup. Not changed after Gate 2; a shorter cell would need a new commit and re-review.
- Sources re-read right before scheduling: FAQ 000008085 (May 19, 2026) unchanged ("Open and Deposit" present), FAQ 000006169 (Dec 1, 2026) unchanged (Priority Mail Express Hold for Pickup row present). Three internal links return 200 with H1 equal to link text.
- Scheduled for 2026-12-05 3 PM KST: status `future`, date 2026-12-05T01:00:00 (site time), date_gmt 2026-12-05T06:00:00, re-read after saving. Live QA reminder `trig_01QeZqkYb8HNWCFTi9Uo7sS3` at 2026-12-05T06:20:00Z (expects public count 59 if WP 234, 231 and 238 also publish). Demand unconfirmed.

## 2026-12-04 (KST) — design and AdSense preparation review (nothing applied)

- Request: design improvement proposal and AdSense preparation, report before any site change.
- Read-only checks: home and an article at 375 px; AdSense sites list (Stateside still absent); live source (no ad code, ads.txt 404); plugins and theme; Privacy Policy (unchanged since Oct 8, 2026).
- Preview made by temporary in-browser changes only (no WordPress save, no CSS, no plugin): home "Start here" box and title-only lists (page about 4,770 px to 2,680 px), article "sources read" line, "Short answer" box, "In this article" jump list, and two placeholder ad slots. Delivered as a single HTML review file. Slot B should sit above the Sources heading, not right under the source links. No revenue estimate made.
- Pending the user's decision: which design pieces to apply, how ads would be connected, and the policy version to publish when the site is connected.


## 2026-12-04 (KST) — design pilot and AdSense application package (private drafts only; nothing applied)

- Request (user relay of the reviewer's advice): prepare home, article and AdSense work together, stop only before public application, keep the scheduled posts and live QA, record `56ad260` together with what was needed. `56ad260` itself (design preview log, AdSense re-check) changed no public page; it is kept as the first review. Its "title-only lists" idea was rebuilt as real drafts below; it did not say that the live cards already carry an excerpt, date and "Read" line, which this entry corrects.
- Private drafts created (not public, not scheduled): pages 243 (variant A), 244 (variant B), 253 (variant C = live page plus Start here B); posts 247 (Label Broker pilot) and 248 (knife pilot). Live pages 56, 202, 207, the privacy page and the scheduled posts 231, 238 and 241 were not changed. WP 234 published at 9:00 AM KST (public count 56); its live QA is the scheduled 9:20 AM check.
- Pilot additions (articles): Short answer box (the article's own bold lead sentence), "Official sources last read: December 4, 2026", collapsed table of contents with heading anchors, two placeholder ad slots. Only changed body sentence: Sources date line. Editor 0 invalid blocks (247, 248, 243, 244, 253); 375 and 320 px no overflow; text and link comparison against the live posts matched.
- Source re-read for the pilot dates (2026-12-04): six TSA pages (dates and exception wording unchanged), USPS FAQ 000006815 and the USPS.com Label Broker page (statements used by the article still present; the FAQ page text shown did not display its article date, so "May 28, 2026" rests on the 12/3 read).
- AdSense: account state re-read (Stateside not added, ads.txt 404, no ad code, policy unchanged). Application order, policy edits, consent settings, ads.txt and risks written in `docs/adsense-application-package-2026-12-04.md`; adssettings.google.com and aboutads.info open and redirect (My Ad Center, YourAdChoices). Nothing applied or submitted.
- Files: `docs/design-pilot-2026-12-04.md`, `docs/design-pilot-2026-12-04-preview.html` (screens), `docs/adsense-application-package-2026-12-04.md`.
- Pending the user's decision: home variant (A, B or C), whether Short answer/TOC/read date go on all existing posts, the start of the AdSense steps (each needs an instruction), and whether to move the five private drafts to the trash.

## 2026-12-04 (KST) — Baby formula and breast milk live QA

At 9:20 AM KST the published post (WP 234, scheduled 9 AM KST, not published manually) was checked logged out with a cache-buster: HTTP 200, canonical as expected, title, meta description 149 characters, og title, image and type article, robots index, BlogPosting JSON-LD with datePublished 2026-12-03T19:00:00-05:00, one H1, no comment form or pingback, one image with alt of 760 characters, no $ or % in the body. Key sentences present: 3.4 ounces and no quart-sized bag needed, "tell the officer at the start of screening", the FAQ line naming formula, breast milk and juice, the cooling-accessories entry and the pumping-equipment sentence (in the FAQ row). Internal link to tsa-3-1-1-liquids-rule returns 200; the four external links open with `_blank noopener`. The post is in post-sitemap.xml (56 URLs), the feed, the home page and the Airport security rules category page. Public post count 56 (55 + this post). The 320 px table scroll and demand remain as recorded before; no search demand measured. Remaining scheduled: WP 231 (12/4 3 PM), WP 238 (12/5 9 AM), WP 241 (12/5 3 PM).

## 2026-12-04 (KST) — reviewer's note on the design pilot: B2 home, source-date rule, connection methods (nothing applied)

- Reviewer's direction (user relay): home based on variant B with shorter descriptions; keep the Label Broker and knife pilots and check that Short answer, TOC and read date match the body and the real check records; continue AdSense preparation, compare connection methods (WPCode not fixed), prepare policy and consent for the real applied state, record revenue as not confirmed until a screen shows it; keep the private drafts; keep scheduled posts and live QA; one report right before any public design change or AdSense application.
- Built: private draft page 254 (B2): descriptions are the first sentence(s) of each article's existing meta description, small grey text, titles as plain paragraphs; editor 0 invalid; 375 px page 3,444 px (B 3,867, live 4,831), no overflow. Pages 243, 244, 253 and posts 247, 248 kept. No public page, scheduled post or AdSense setting changed.
- Source-date rule written in `docs/design-pilot-2026-12-04.md`: the shown "last read" date must equal the day the named pages were re-read; re-read right before applying, otherwise keep the existing November 30 sentence.
- AdSense: connection methods compared in `docs/adsense-application-package-2026-12-04.md` section 2a from Google AdSense Help answers 7584263 and 7527509 (code snippet, ads.txt snippet, meta tag; Site Kit recommended for WordPress; Insert Headers and Footers, Advanced Ads and Ad Inserter listed). No method chosen; WPCode is one candidate. Revenue: not confirmed.
- Pending the user's decision: apply B2 or not; connection method; start of the AdSense steps (each needs an instruction).

## 2026-12-04 (KST) — B3 home draft; no public application yet

- The reviewer's message recommended applying B2, two pilot posts and AdSense add-site/review request, and asked the user whether to proceed. That is a question to the user, not an instruction; no public change and no AdSense action was taken. Waiting for the user's own answer.
- Built private draft page 256 (B3): description colour #4a5558 (7.69:1, calculated) at weight 400; Thanksgiving pick replaced by `first-day-of-winter-2026`. Editor 0 invalid; 375 px no overflow. Demand claim limited to the Search Console impressions and Trends notes already on record; no search volume measured.
- Not changed: home page 56 (modified 2026-10-14), privacy page, posts 202 and 207, scheduled posts 231, 238 and 241, AdSense account.

## 2026-12-04 (KST) — approved scope applied: home B3, two article pilots, privacy policy, AdSense site add and review request

- Instruction: the user approved the scope in chat (home B3, Short answer/TOC/source date on WP 202 and WP 207 without ad placeholders, privacy policy matching the real state, AdSense site add, connection, needed consent settings, review request; free plugin allowed; Google sign-in left to the user).
- Home (page 56): replaced with B3 content (28 blocks, Start here with 6 picks, descriptions #4a5558 weight 400). Rollback: revision 59. Posts 202 and 207: Short answer, "On this page" TOC and "Official sources last read: December 4, 2026" added after the pages were re-read on 2026-12-04; Sources sentence reads "read on November 30, 2026, and read again on December 4, 2026". No ad placeholders. Rollback revisions: post 202 -> 239, post 207 -> 210. Editor: 0 invalid blocks on all three.
- Privacy policy (page 3): published text A1, then A3 (date December 4, 2026) matching what was actually set up (AdSense code in the header only; no ads served; consent message not yet published).
- Plugins: WPCode Lite 2.4.3 installed for the AdSense header script (the only snippet; script src with client=ca-pub-4331639069009098). Ads.txt Manager 1.4.6 installed and active (ads.txt not working yet, see below).
- AdSense (read on screen): site statesideexplained.com added; code verified; review requested. Sites list shows "준비 중", status details "—", Ads.txt status "찾을 수 없음"; site page shows "사이트의 광고 게재 가능 여부 검토 중" and "리뷰가 요청됨". Not approved. No ads served. Revenue: not confirmed.
- Consent: the European regulations message was opened and filled in (site name and privacy policy URL saved for statesideexplained.com in AdSense), but publishing needs a logo (PNG/JPG, 150 KB or less). The site has no logo, so nothing was published or created; the logo is a brand choice left to the user. US state message not created. Privacy policy wording matches this (no consent tool claimed).
- ads.txt: Ads.txt Manager reports an existing ads.txt file on the server; `/ads.txt?x=1` returns 200 text/plain with 0 bytes while `/ads.txt` returned a cached 404. The existing empty file takes precedence over the plugin, so the line `google.com, pub-4331639069009098, DIRECT, f08c47fec0942fa0` is not live. Fixing needs the file removed or edited in the hosting file manager (user), then a LiteSpeed purge of /ads.txt.
- Public check (logged out, cache-buster): home, privacy page, posts 202/207 return 200; AdSense script present once on home and privacy page, no ad slots; home internal links 18/18 return 200; 375/320/1280 px no horizontal page overflow (knife table scrolls inside its own wrapper); sitemap 56 URLs. Scheduled posts 231, 238, 241 still `future`; drafts 243, 244, 253, 254, 256 and posts 247, 248 still `draft`. Wordfence banner "installation is incomplete" was already present; not touched.
- Not changed: scheduled posts and live QA plan, other AdSense sites (cleansheethq.com, ratebox.tistory.com).

## 2026-12-04 (KST) — ads.txt created by the user; European consent message published with a text logo (three statuses recorded separately)

- ads.txt (made by the user in the hosting file manager; there was no existing file, the earlier plugin warning was a false positive): logged out, `https://statesideexplained.com/ads.txt` returns 200, `text/plain`, body is exactly `google.com, pub-4331639069009098, DIRECT, f08c47fec0942fa0`. AdSense sites list (read on screen, about 10 minutes later): Ads.txt status for statesideexplained.com still "찾을 수 없음" (last update 2026-12-04 9:43 AM KST, not refreshed yet). This is a lag in AdSense's check, not a result; re-read later. Ads.txt Manager 1.4.6 stays installed but unused (inactive in effect; deactivate only if the user asks).
- Review status (read on screen): sites list "준비 중", status details "—"; site page "사이트의 광고 게재 가능 여부 검토 중", "사이트 소유권을 확인하세요" and "리뷰가 요청됨" both ticked. Not approved. No ads served. Revenue: not confirmed.
- Consent message (read on screen): created and published "Stateside EEA consent" for statesideexplained.com only (the other two sites were left unchecked and untouched). Privacy & messaging page shows the European regulations card with "활성화된 메시지 1개". AdSense said it can take up to 1 hour to appear on the site; it shows only to visitors in the EEA, UK and Switzerland, so it was not checked from the public site. The US state regulations message is still not created. This is a status of its own, separate from the review and from ads.txt.
- Logo: text logo "Stateside Explained" (Inter 600 `#2F5D62` + Inter 400 `#4A5558`, 96 px, white, 1000x200 PNG, 29 KB as uploaded) drawn in the browser with the same font as the approved preview; the preview in the editor shows it. No logo file was added to the repository (reproducible from this description).
- Settings chosen in the message: consent, manage options and "do not consent" shown (do not consent turned on for all listed countries because the choice was required; AdSense warns this can lower the consent rate); consent message optimisation left on (default); AdSense site name "Stateside Explained" and privacy policy URL `https://statesideexplained.com/privacy-policy/` saved for the site.
- Privacy policy text was not changed; it does not claim that no consent tool exists, but it does not mention the consent message either. Adding one sentence about it needs a WordPress login (the session expired; passwords are not entered by Claude).
- Not changed: scheduled posts 231, 238, 241, live QA plan, private drafts (pages 243, 244, 253, 254, 256; posts 247, 248).

## 2026-12-04 (KST) — consent display check and ads.txt serving path (follow-up to 8ffada7)

- Consent message display: not confirmed. About 20 minutes after publishing, a page load with `?fc=alwaysshow` on the home page showed no consent element (only the AdSense script and `show_ads_impl` were loaded). AdSense said it can take up to 1 hour, and a direct request to the Funding Choices endpoint was blocked by the browser, so this is "not confirmed", not "failed". A real check needs a browser located in the EEA/UK/Switzerland (or a later retry). Retry scheduled for 14:30 KST.
- ads.txt serving path: `/ads.txt` is answered as a static file by LiteSpeed (`content-type: text/plain` without charset, ETag and Last-Modified present), body is the single AdSense line. It is not served by the Ads.txt Manager plugin (PHP output would normally carry a charset), so the plugin is not needed. Deactivating it needs the WordPress admin login (session expired); left as is until the user logs in.
- Privacy policy vs real settings: still to be compared at the next admin login (text now says nothing about the consent message; it does not claim there is none).
- The three statuses stay separate: review (not approved, requested), consent message (published in AdSense, display not confirmed), ads.txt (file public and correct, AdSense list still "찾을 수 없음" at last read). Revenue: not confirmed.

## 2026-12-04 (KST) — read-only design audit (site unchanged)

- Scope: home, regular posts and the two pilot posts compared at mobile 320/375 px and about 800 px (PC pane); 1280 px measured numerically only. No site, theme, global style, scheduled post or AdSense setting was changed; viewport emulation reset to desktop.
- Findings: one real overflow (usps-holiday-shipping-deadlines-2026 at 320 px, unbreakable URL token); tables use 11–13 px text with weak borders and no scroll hint; 8 of 46 tables scroll at 320 px and 4 at 375 px today; text-heavy tables (knife, scissors, baby-formula, smart-locker) stay hard to read even when they scroll; post navigation is chronological.
- Simulated common CSS (browser only): `overflow-wrap` removes the one overflow (0 pages after); table text 13 px leaves 14 tables scrolling at 320 px and 8 at 375 px (14 px: 23 and 10). Common CSS cannot fix long-sentence tables; those need per-post card-style rebuilds.
- Recommended management: WPCode Lite CSS snippet scoped to `.wp-block-post-content` (render-time only, no post content change, rollback = switch the snippet off and purge LiteSpeed). Global Styles additional CSS is the alternative (revision history). Not applied: WordPress login expired and approval pending.
- Must-have (proposed): common overflow-wrap + table CSS; knife table rebuild. Optional: remaining 13 scrolling tables, topical related-posts list in the template, body weight/line-height review, class-based pilot elements. Not done: ad slots, bulk Short answer/TOC, any change to scheduled posts 231/238/241 or live QA.
- No evidence that design changes affect AdSense review either way. Review status unchanged ("리뷰가 요청됨"); approval, ad serving and revenue not confirmed.
- Files: `docs/design-audit-2026-12-04.md`, `docs/design-audit-2026-12-04-preview.html` (private, noindex, not published).

## 2026-12-04 (KST) — common CSS applied (WPCode snippets 267 and 268); knife table rebuild proposed, not yet applied

- Approved by the user ("진행해줘"). Before state: WPCode Lite had only the two inactive sample snippets (262, 263); the AdSense script sits in the header settings (unchanged); published page HTML had no table or wrap rules.
- Applied (WordPress admin, logged in by the user): snippet 267 "Stateside - long text wrap fix" (`overflow-wrap:break-word` on p, li, figcaption inside `.wp-block-post-content`), snippet 268 "Stateside - table readability" (13 px table text, light borders, header tint, first-column weight, horizontal scroll with edge-shadow hint). LiteSpeed page cache purged after each. Table size chosen at 13 px: razor table scroll width 319 / 350 / 391 px at 12 / 13 / 14 px.
- Checked logged out, no cache-buster: home, knife, claim and privacy pages serve both rules; AdSense script still appears once per page; no ad slots. 59 published URLs at 320 px: 0 horizontal overflow (holiday-deadlines fixed); tables 46, scrolling 14 at 320 px; at 375 px 56 posts: 0 overflow, 8 scrolling tables — same as the simulation. Scheduled posts 231, 238, 241 are still `future`; their previews (logged in) show 13 px table text and no overflow at 320/375 px.
- Rollback: switch snippets 267/268 off in WPCode and purge LiteSpeed (page cache toolbox). No post content was changed by this step.
- Not applied yet: knife table (WP 207) vertical rebuild. Proposal and markup in `docs/knife-table-vertical-proposal-2026-12-04.md` (class `ss-stacked` so six other posts that use row headers `th` in the table body are not affected); preview at 320 px has no horizontal scroll and all 34 remaining cell texts are verbatim. Rollback anchor if applied: WP 207 revision 260 (identical to current content). Waiting for the user's confirmation.
- Not done: ad slots, bulk Short answer/TOC, related-posts list, body font/line-height change, other scrolling tables (13 more posts), scheduled posts untouched.
- AdSense unchanged: review requested (not approved), consent message published/display not confirmed, ads.txt file public and correct; revenue not confirmed. No evidence that these design changes affect the review either way.

## 2026-12-04 (KST) — knife post (WP 207) table rebuilt as a vertical table and published

- Approved by the user. Before applying: current raw of WP 207 had revision 260 (2026-12-03 19:39:55) as its latest, no `ss-stacked` yet. Checked the proposed table against the original raw: 54 new cells equal the original cells position by position (original header "Page" is replaced by the per-page title rows), 0 links in the old and new table, text outside the table byte-identical.
- Snippet 268 got two rules scoped to `.ss-stacked` (row-label column and page title rows); LiteSpeed cache purged; both new rules and the earlier two snippets serve on the public pages. Six other posts that use `th` in table bodies (tsa-holiday-food-carry-on, usps-redelivery-how-it-works, usps-refund-how-it-works, usps-tracking-status-what-it-means, usps-holiday-shipping-deadlines-2026, first-day-of-winter-2026) are not affected: `ss-stacked` appears only on the knife page.
- Applied via REST: new content saved as revision 269 (2026-12-03 23:49:19 site time), content equals the prepared markup; the previous version stays as revision 260 (rollback: restore 260, then purge LiteSpeed).
- Editor check: block editor loaded WP 207 with 44 blocks, 0 invalid, table block valid with class `ss-stacked`, post not marked as edited. Nothing was saved from the editor.
- Public check (cell texts fetched logged out vs revision 260): all original cell texts present, 54 cells, heading "The six pages in one table" unchanged, AdSense script once, no ad slot. Knife page 320 px: table fits (260/260), page width 320/320, text 13 px; 375 px: 315/315; about 375 px pane and 1280 px iframe: 645/645, no overflow. Screenshot `docs/knife-table-vertical-live-320.jpg`. PC screenshot was limited to a narrow pane; 1280 px measured numerically only.
- Sweep after the change: 59 public URLs at 320 px, 0 horizontal overflow; scrolling tables 13 (was 14). Scheduled posts 231, 238, 241 remain `future` and untouched; WP 202 unchanged.
- Remaining scrolling tables (13 posts) not touched; priority to be decided from this result. AdSense status unchanged (review requested, not approved; consent display unconfirmed; ads.txt public and correct; revenue not confirmed).

## 2026-12-04 (KST) — scissors (WP 199) and baby formula (WP 234) tables rebuilt as vertical tables and published

- Approved by the user as the next priority after the knife post. Both tables had the same 5-column layout, no links, and already scrolled sideways at 320 and 375 px. Comparison before applying (table height, current → vertical): scissors 320 px 1096 → 1011 px, 375 px 1096 → 884 px; baby formula 320 px 1329 → 1305 px, 375 px 1329 → 1142 px. The vertical form is not longer than the scrolling table, so both were rebuilt.
- Before applying: state checked (WP 199 modified 2026-11-30 01:11:15, WP 234 modified 2026-12-02 00:43:08, no `ss-stacked`); new cells equal the original cells position by position (original "Page" header replaced by the per-page title rows); text outside the table identical. Saved via REST: WP 199 revision 270, WP 234 revision 271 (2026-12-03 23:54 site time). Rollback revisions: WP 199 -> 200, WP 234 -> 235; both were compared with the content that was replaced (table cells and outside text identical, no `ss-stacked`). Restore the revision and purge LiteSpeed to roll back.
- Editor: WP 199 loads 26 blocks, WP 234 31 blocks, 0 invalid blocks, table blocks valid (`ss-stacked`, 15 and 20 body rows), no unsaved edits. Nothing was saved from the editor.
- Public check (logged out cell texts vs the replaced revisions): all original cell texts present (27 and 36 cells); headings "The three pages in one table" / "The four pages in one table" still accurate; AdSense script once per page. Tables fit without horizontal scroll at 320 px (260/260), 375 px (315/315) and 1280 px (645/645, iframe numbers); page width unchanged; text 13 px. Screenshot `docs/baby-formula-table-vertical-live-320.jpg`. PC screenshot not possible in the narrow pane; 1280 px measured numerically only.
- Sweep after the change: 59 public URLs at 320 px, 0 horizontal overflow; scrolling tables 11 (was 13), left: usps-smart-locker-vs-parcel-locker 357, tsa-holiday-food-carry-on 287, usps-tracking-status-what-it-means 263, tsa-shoes-laptops-what-tsa-says 330, usps-media-mail-what-qualifies 295, deodorant-on-a-plane-tsa 360, usps-package-intercept-how-it-works 342, razor-on-a-plane-tsa 350, usps-po-box-how-it-works 265, lighters-on-a-plane-tsa 284, federal-holidays-2027-list 266 (table widths in px at a 260 px column). `ss-stacked` is on three pages only (knife, scissors, baby formula). Scheduled posts 231, 238, 241 remain `future` and untouched.
- Next tables to decide: the TSA 5-column pages (deodorant, razor, lighters, shoes/laptops) probably share this layout; the USPS and holiday tables need a look at their own structure first (several use row headers). Not changed in this step.
- Checks as scheduled: `/ads.txt` read at 13:56 KST still returns 200, `text/plain`, LiteSpeed, exactly the single AdSense line. The 14:30 KST re-check of the AdSense sites list, the consent message display and ads.txt stays scheduled. No AdSense approval, ad serving, consent display or revenue is confirmed.

## 2026-12-04 (KST) — 14:30 scheduled re-check: AdSense status, consent message display, ads.txt (no change)

- AdSense sites list (read on screen at 14:30 KST): statesideexplained.com approval status "준비 중", status details "—", Ads.txt status "찾을 수 없음", last update 2026-12-04 9:43 AM KST (unchanged since the earlier read, so this is the same snapshot, not a new result). Site detail: "사이트의 광고 게재 가능 여부 검토 중", "사이트 소유권을 확인하세요" and "리뷰가 요청됨" ticked. Not approved. Ad serving and revenue: not confirmed. cleansheethq.com and ratebox.tistory.com rows also unchanged ("준비 중").
- ads.txt (logged out, cache-buster): 200, `text/plain`, LiteSpeed, ETag present, Last-Modified Fri, 04 Dec 2026 02:09:18 GMT, body exactly `google.com, pub-4331639069009098, DIRECT, f08c47fec0942fa0` (one line). Still a static file. AdSense's "찾을 수 없음" has not refreshed yet; no reason is claimed.
- Consent message display: not confirmed. Home page with `?fc=alwaysshow`, waited 8 s: no `fc-*` elements, no `googlefc` object, no Funding Choices script loaded; only `adsbygoogle.js` and `show_ads_impl` plus Google ad frames from `googleads.g.doubleclick.net` (no ad slot exists in the page; an ad being shown is not confirmed). The message is meant for visitors in the EEA, UK and Switzerland, so a real check needs a browser in one of those regions or a later retry. This is "unconfirmed", not "failed".
- Changes in this check: none to the site, AdSense or WordPress. Admin-only items (privacy policy wording vs the consent message, Ads.txt Manager deactivation, US state message decision) remain open.

## 2026-12-04 (KST) — privacy policy vs real settings (read-only) and Ads.txt Manager deactivated

- Privacy policy (page 3, published, last modified 2026-12-03 19:43 site time) compared with what the public site actually loads (logged out HTML plus a browser resource list): no analytics or tag-manager code in the page; external hosts in the page HTML are `cdn-reach.hostinger.com` (Hostinger Reach script, as the policy says) and `pagead2.googlesyndication.com` (AdSense script, as the policy says). Plugins: Hostinger plugins, LiteSpeed Cache, Wordfence, Rank Math, WPCode (policy names LiteSpeed, Wordfence, Hostinger Reach). Comments, accounts, newsletter and contact form: the policy says none; not contradicted by what was checked. Not verified: the `__cf_bm` cookie claim and cookie behavior for a first-time logged-out visitor (only the admin browser was available).
- Differences found (no text was changed; proposals only, need the user's approval): (1) the policy does not mention the European consent message that is now published in AdSense (shown only to visitors in the EEA, UK and Switzerland; display not yet confirmed), suggested wording to be conditional, e.g. that a Google consent message may appear for visitors in those regions; (2) when the AdSense code loads, the browser also contacts Google ad-quality and ad-frame hosts (`adtrafficquality.google`, `googleads.g.doubleclick.net`, a reCAPTCHA frame); the policy says it has not confirmed what the code sets or reads, which is still accurate, but could name that these Google requests happen. The statement "Ads are not shown yet" still matches (no ad slot, AdSense review pending, not approved).
- Ads.txt Manager 1.4.6: `/ads.txt` is a static file (200, `text/plain`, LiteSpeed, ETag `"3a-6b1220ce-f829d5ef89e5e0ba;;;"`, Last-Modified Fri, 04 Dec 2026 02:09:18 GMT, body exactly the single AdSense line), so the plugin was not serving it. Deactivated through WordPress (the user asked for this earlier if it was not needed). Re-read after deactivation: same ETag, Last-Modified and body; home page 200; AdSense script still once; both CSS snippets still output. Rollback: reactivate the plugin in WordPress (nothing was deleted).
- AdSense, consent display and revenue unchanged: review requested, not approved; consent message display unconfirmed; ads.txt public and correct while AdSense's list still shows "찾을 수 없음".

## 2026-12-04 (KST) — privacy policy edit (WP page 3 rev 272), US state message check, deodorant and razor tables (WP 99 rev 273, WP 92 rev 274)

- Privacy policy (WP page 3, Advertising section only; rest unchanged; "Last updated: December 4, 2026"): new revision 272, rollback revision 264. Added (a) AdSense code is installed for review and ads are not shown; because the code loads from Google, the browser sends requests to Google servers; Google says sites using its services send the page address and IP address, which Google may use to deliver and measure ads and to protect against fraud and abuse, and may set or read cookies (link to Google's partner-sites page); the policy states that we have not checked which cookies Google's code sets on this site, so none are listed; (b) when ads start, Google and others may use cookies for ads, with the Google Ads Settings and aboutads.info opt-out routes, and the page will be updated before ads are shown; (c) one conditional sentence that visitors in the EEA, UK and Switzerland may see a Google consent message. The policy does not say the message is displayed; actual display stays recorded as unconfirmed below.
- Comparison with Google's guidance (read via the web-fetch agent; treated as data): publisher privacy policies should say third-party vendors including Google use cookies to serve ads based on prior visits, with the Ads Settings and aboutads.info opt-outs; AdSense cookies can be sent whenever ad tags call Google servers, even when no ad is shown. The wording above matches this without claiming which cookies are set or what is collected beyond Google's own statement.
- US state regulations message (AdSense Privacy & messaging): read-only check, nothing created or saved. Google's page covers 24 states with visitor choices "Dismiss" / "Opt out of sale or sharing"; whether a publisher needs one is the publisher's own legal call, not mandated by that page. Settings show "활성 광고 파트너 사용 (347)" and a restricted-data-processing option. The policy does not describe any US state message as applied. Options for the user: (1) leave as is for now; (2) after confirming target regions and ad partner settings, create a message later; (3) ask a lawyer first. No change made.
- Deodorant (WP 99) and razor (WP 92) tables rebuilt as vertical tables (class `ss-stacked`, title row per page + four label/value rows; original "Page" header replaced by title rows, all other cells verbatim). New revisions 273 (WP 99) and 274 (WP 92); rollback revisions 103 and 93. Table cells equal the originals position by position; after quote/apostrophe normalization the public page contains every original cell text (the three cells flagged earlier were a curly/straight quote artifact). Editor: 0 invalid blocks, table blocks valid, nothing saved from the editor.
- Height tradeoff (table height, scrolling → vertical, iframe measure): deodorant 320 px 604 → 775, 375 px 604 → 702; razor 320 px 838 → 1142, 375 px 838 → 996. The vertical form is longer than the scrolling one but needs no sideways scroll and shows every column; on PC the vertical form is also taller (deodorant 262 → 538, razor 313 → 760 at 645 px), so the PC reading is less compact. Judged more readable on phones; PC compactness is the cost.
- Sweep after the change: 60 public URLs at 320 px, 0 horizontal overflow. Scrolling tables 10 (usps-insurance-how-it-works 351, smart-locker 357, tsa-holiday-food-carry-on 287, usps-tracking-status 263, tsa-shoes-laptops 330, usps-media-mail 295, usps-package-intercept 342, usps-po-box 265, lighters 284, federal-holidays-2027 266); usps-insurance is a new post (WP 231), not a regression. `ss-stacked` is now on five pages (knife, scissors, baby formula, deodorant, razor).
- Scheduled posts: WP 231 published automatically at its scheduled time 2026-12-04 06:00 UTC (not published manually); WP 238 (2026-12-04 19:00 site time) and WP 241 (2026-12-05 01:00) remain `future`. Live QA reminders stay as scheduled.
- Three AdSense statuses, recorded separately: (1) review: "리뷰가 요청됨", not approved; ad serving and revenue unconfirmed. (2) ads.txt: public and correct (static file, single AdSense line, unchanged), while the AdSense sites list last showed "찾을 수 없음". (3) consent message display: "Stateside EEA consent" is published but the actual display to EEA/UK/Swiss visitors is unconfirmed (no Funding Choices elements seen from here; needs a browser in those regions).

## 2026-12-04 (KST) — shoes/laptops table (WP 107) rebuilt as a vertical table; lighters table (WP 78) compared and held

- Comparison before applying (iframe measure; table height, current scrolling table → vertical; page height at 320/375/1280 px): shoes/laptops (3 situations × 4 columns): 320 px 1132 → 1093, 375 px 1132 → 930, PC (645 px column) 462 → 602; the current table scrolls sideways at both 320 and 375 px. Lighters (6 types × 3 columns): 320 px 1322 → 1314, 375 px 1107 → 1114, PC 525 → 732; the current table scrolls only at 320 px (284 vs 260 px, 24 px over) and fits at 375 px.
- Shoes/laptops: applied. Mobile is shorter and shows every column; PC is 140 px taller (cost accepted, same trade as deodorant/razor). WP 107 new revision 275 (saved 2026-12-04 01:09:33 site time), rollback revision 110 (verified identical to the content replaced; no `ss-stacked`). Table cells equal the original cells position by position (situation → title row, three header labels → row labels, other cells verbatim; the "Situation" header is replaced by the title rows); text outside the table identical; the sentence before the table ("the rows below are not three lanes a traveler picks between") still accurate.
- Verification: editor 34 blocks, 0 invalid, table block valid (`ss-stacked`), no unsaved edits, nothing saved from the editor; public page (logged out) contains all original cell texts (quote-normalized), AdSense script once; table fits at 320 (260/260), 375 (315/315), 1280 (645/645, iframe numbers), 13 px text, page width unchanged. Screenshot `docs/shoes-laptops-table-vertical-live-320.jpg`. LiteSpeed page cache purged.
- Lighters (WP 78): NOT changed. Mobile length is equal (-8 / +7 px) and the sideways scroll exists only at 320 px by 24 px, while PC becomes 207 px (+40%) taller. Held for the user's decision; a smaller fix (column width adjustment) is the alternative.
- Scheduled posts: WP 238 and WP 241 remain `future`. WP 231 auto-published 2026-12-04 06:00 UTC; its 15:20 KST live QA was not run yet when this was written, so it is recorded as unconfirmed.
- Remaining scrolling tables after this change (to re-measure in the next sweep): usps-insurance 351, smart-locker 357, tsa-holiday-food-carry-on 287, usps-tracking-status 263, usps-media-mail 295, usps-package-intercept 342, usps-po-box 265, lighters 284, federal-holidays-2027 266 (9); `ss-stacked` on six pages (knife, scissors, baby formula, deodorant, razor, shoes/laptops).
- AdSense, ads.txt and consent display unchanged and recorded separately: review requested, not approved (no serving or revenue confirmed); ads.txt public and correct, AdSense list "찾을 수 없음" at last check; consent message published, actual display unconfirmed. US state regulations message not created.

## 2026-12-04 (KST) — live QA of USPS insurance (WP 231), run 15:21 KST after the scheduled publication

- Status: WP 231 `publish`, date_gmt 2026-12-04T06:00:00 (scheduled time), published by the scheduler, not manually; modified_gmt 2026-12-02T05:43:15 (unchanged since scheduling). Comments closed.
- Logged-out fetch with cache-buster, all as expected: URL `/usps-insurance-how-it-works/` 200; canonical equals the URL; title "USPS Insurance: What Is Included, What You Can Add and What It Covers - Stateside Explained"; one H1; meta description 157 characters; og:title, og:description, og:image present (og:image is the post PNG); robots "index, follow, max-snippet:-1, max-video-preview:-1, max-image-preview:large"; JSON-LD contains BlogPosting (with WebSite, WebPage, ImageObject, Person, Organization); no comment form, no pingback link; AdSense script once on the post and once on the home page.
- Image: `/wp-content/uploads/2026/12/usps-insurance-how-it-works.png` 200, image/png, SHA-256 prefix `0c66c349b8d686da` (equals the Gate 2 PASS PNG; the earlier 207357-byte figure in the QA file belonged to the earlier version), alt text 768 characters.
- Content: returns-products wording present; APO, FPO and DPO present; $500 signature-record wording present. Dollar figures on the page are only coverage limits ($100, $500, $5,000, $50,000), no percentage and no fee amount. About 1,285 words of post content.
- Links: three internal links return 200 and their H1s match (Priority Mail vs. Ground Advantage; Registered Mail; Claims); two external links (usps.com Insurance & Extra Services, pe.usps.com DMM 503) have target `_blank` and rel `noopener`. External pages were not re-read in this QA.
- Discovery: `sitemap_index.xml` (the site's sitemap; `/wp-sitemap.xml` and `/sitemap.xml` return 404) lists the post in `post-sitemap.xml`; the feed contains the post; the home page and the Postal service and stamps category page link to it. Public counts: REST posts 57, pages 3, post sitemap 57 URLs (earlier "60 URLs" counted posts plus pages).
- Not checked: Rank Math focus keyword saved, real-phone readability, indexing status, search demand. Nothing was changed on the site by this QA; no publishing or edits.
- Scheduled posts WP 238 (12/4 19:00 site time) and WP 241 (12/5 01:00) remain `future`.

## 2026-12-04 (KST) — lighters table (WP 78): column spacing adjusted for 320 px only (CSS), table content unchanged

- Why: the current scrolling table at 320 px was 284 px wide in a 260 px column, so the TSA column was cut off (only "Carry-on: Ye" visible in the first row). At 375 px and on PC it already fits. Vertical form was rejected (PC +207 px); this is the smaller alternative the user asked to compare.
- Variants measured at 320 / 375 px (iframe, no clipped cells counted by `scrollWidth > clientWidth`): base 284 px wide, height 1322 / 1107; fixed table layout with 34/36/30 % columns: 270 px wide, 2 cells clipped, height 1541 / 1162 (rejected); 12 px text: 265 px wide at 320 (still scrolls), shorter but smaller text across the table (rejected); horizontal padding 5 px: 266 px wide (still scrolls); horizontal padding 4 px: 260 px wide, 0 clipped, height 1293 / 1002; 12 px + 5 px padding: fits but smaller text (rejected).
- Applied: horizontal cell padding 8 px → 4 px, only for post 78 (`.postid-78`) and only below 360 px viewport width, appended as the last rule of WPCode snippet 268 "Stateside - table readability" (still active): `@media (max-width:359px){.postid-78 .wp-block-post-content .wp-block-table th,.postid-78 .wp-block-post-content .wp-block-table td{padding-left:4px;padding-right:4px}}`. The snippet was 1,356 characters before and 1,524 after; vertical padding and 13 px text unchanged. The post content was not edited (WP 78 still modified 2026-11-06). LiteSpeed page cache purged.
- Result (public, logged out, iframe measure): 320 px table 260/260 px with no sideways scroll, no clipped cell, height 1322 → 1307; 343 px 283/283, height 1144; 375 px (1107 px) and 1280 px (525 px) unchanged, padding 8 px there. WP 107 (shoes/laptops) and WP 99 (deodorant) tables at 320 px unchanged (padding 8 px, heights 1093 and 775). Screenshot `docs/lighters-table-colwidth-live-320.jpg` (all three columns visible, text readable at 13 px). Columns are narrower (83/86/90 px versus 91/94/98), words wrap the same way.
- Rollback: in WPCode edit snippet 268 and delete the last `@media (max-width:359px){…}` line (or turn the snippet off), then purge LiteSpeed. Nothing else was changed.
- Remaining scrolling tables (not re-swept after this change): usps-insurance 351, smart-locker 357, tsa-holiday-food-carry-on 287, usps-tracking-status 263, usps-media-mail 295, usps-package-intercept 342, usps-po-box 265, federal-holidays-2027 266 (lighters now fits at 320 px). The other four tables 263–266 px wide overflow by only 3–6 px, so the same small spacing fix could be tested for them.
- Unchanged and recorded separately: AdSense review requested, not approved (no serving or revenue confirmed); ads.txt public and correct while the AdSense list showed "찾을 수 없음" at last check; consent message published, display unconfirmed. WP 231 live QA passed (15:21 KST, `0b96ef9`); WP 238 and 241 remain `future`.

## 2026-12-04 (KST) — spacing comparison for three nearly fitting tables; no change made

- Push state checked before the comparison: `git status -sb` shows `main...origin/main` with no unpushed commits; `8113e21` (lighters spacing record) is the latest and is on the remote. Untracked files (`Claude outputs/`, two `.bundle` files) are unchanged and not part of the records.
- Compared (temporary CSS inside hidden iframes only; nothing saved): horizontal cell padding 6 / 5 / 4 px against the current 8 px for usps-tracking-status (2 tables), usps-po-box (1 table) and federal-holidays-2027 (1 table), at 320 / 343 / 375 px. No variant clipped a cell.
- Current state at 320 px: tracking-status table 1 is 263 px wide in a 260 px column (the last cell overhangs by 3 px; table 2 already fits), po-box 265/260, holidays 266/260. The overhang only hides the right border and the last cell's right padding (8 px); the text itself is fully visible (checked on tracking-status with a screenshot: text and column headings intact, right border cut and a faint scroll shadow). All three already fit at 343 and 375 px.
- Table heights at 320 px (current → 6 px / 5 px / 4 px padding): tracking-status table 1 1147 → 1096 / 986 / 986, table 2 710 → 619 / 601 / 601; po-box 762 → 710 / 674 / 638; holidays 888 → 873 / 855 / 855. At 6 px all three tables fit (260/260). The 5 and 4 px variants shorten more but tighten the text beyond what the lighters table needed.
- Decision: kept the current state, no CSS or content change. Reason: the problem is 3–6 px of right border, text is not cut, and the 6 px variant that fixes it shortens the tables by only about 2–8 %. If a clean fit at 320 px is wanted anyway, one more `@media (max-width:359px)` rule for the three post IDs with 6 px padding would do it (same rollback as the lighters rule).
- Unchanged and recorded separately: AdSense review requested, not approved (no serving or revenue confirmed); ads.txt public and correct while the AdSense list showed "찾을 수 없음" at last check; consent message published, display unconfirmed. WP 238 and 241 remain `future`.

## 2026-12-07 (KST) — late live QA of the candle post (WP 238) and the Hold for Pickup post (WP 241)

- Why late: the 12/5 09:20 KST (WP 238) reminder was read in the session but not executed, and the 12/5 15:20 KST (WP 241) reminder reached the session only on 12/7 (about 41 hours after it fired, because the session was idle). The QA ran on 2026-12-07 about 08:40 KST (2026-12-06 23:39 UTC), so it checks the live pages at that time, not at the first minutes after publication. Nothing was published or edited by this QA.
- Status: WP 238 `publish`, date_gmt 2026-12-05T00:00:00; WP 241 `publish`, date_gmt 2026-12-05T06:00:00; both are the scheduled times (auto-published, not manual); modified_gmt 2026-12-04T08:12:40 and 08:12:49 (unchanged since scheduling).
- Candle post (`/candles-on-a-plane-tsa/`): 200; canonical equals the URL; title "Can You Bring a Candle on a Plane? What TSA Says About Solid and Gel Candles - Stateside Explained"; one H1; meta description 148 characters; og title, description and image present; robots "index, follow, …"; BlogPosting JSON-LD present; no comment form, no pingback; image `/wp-content/uploads/2026/12/candles-on-a-plane-tsa.png` 200, SHA-256 prefix `c7b20d31504d9a04` (equals the recorded PNG), alt 660 characters. Key sentences present: solid candles Yes/Yes (May 23, 2017), gel-type candles No/Yes (March 22, 2017), "The rule page does not mention candles", and the not-covered line naming FAA pages, lighters and matches. No `$` or `%` in the body (608 words). Internal links `/tsa-3-1-1-liquids-rule/` and `/lighters-on-a-plane-tsa/` 200, H1 equals link text; three external links (tsa.gov pages, one repeated) `_blank` + `noopener`. Listed in `post-sitemap.xml`, the feed, the home page and the Airport security rules category page. AdSense script once.
- Hold for Pickup post (`/usps-hold-for-pickup-how-it-works/`): 200; canonical equals the URL; title "USPS Hold for Pickup: What It Is, Who Chooses It and How Long a Package Is Held - Stateside Explained"; one H1; meta description 147 characters; og tags present; robots index; BlogPosting JSON-LD; no comment form, no pingback; image 200, SHA-256 prefix `68968668a53a865f` (equals the Gate 2 PASS image), alt 1045 characters. Phrases present: "in the usual case", "Package Intercept", "acting as recipient", "Open and Deposit", "after the first attempt". No `$` or `%` (1,537 words). Internal links `/usps-hold-mail-how-it-works/`, `/usps-redelivery-how-it-works/`, `/usps-package-intercept-how-it-works/` all 200 with H1 equal to link text; external links to faq.usps.com (two) and pe.usps.com DMM 507 are `_blank` + `noopener`. Listed in `post-sitemap.xml`, the feed, the home page and the Postal service and stamps category page. AdSense script once.
- Public counts: REST published posts 61 (the reminder expected 58–59): beyond the posts known from this session, two more were published after 12/5: WP 276 `doordash-data-breach-december-2026` (2026-12-06T00:00:14 UTC) and WP 279 `where-can-you-print-a-shipping-label-without-a-printer-usps-ups-and-fedex-options` (2026-12-06T06:00 UTC). They were not made by this session and were not checked here. Pages 3; `post-sitemap.xml` lists 61 URLs.
- Not checked: Rank Math focus keyword saved, real-phone readability, indexing status, search demand (Hold for Pickup demand was unconfirmed at scheduling: 9 impressions, no clicks; candle demand is only an estimate). External pages not re-read. Source-page changes since 12/4 were not re-checked in this QA.
- Scheduled tasks: all Stateside live-QA reminders have fired and are disabled; no scheduled Stateside post remains `future` (WP 238 and 241 are published). The weekly news-keyword check is the only enabled scheduled task on the account.

## 2026-12-08: keyword-led posts for December 8 to 11 (six drafts; two slots open)

- **Instruction (user, 2026-12-08):** write up to eight posts for 12/8 21:00 through 12/11 21:00 KST, choose topics from US readers' questions using Google Trends (US), Search Console (US) and free tools, do not reuse a draft topic just because a draft exists, re-evaluate the three HOLD drafts, report empty slots with reasons, and keep Trends, volume estimates and our own impressions separate.
- **Evidence:** Trends (relative index, five batches read 2026-12-08), Search Console US (28 days to 12/5: 7 clicks, 4.67K impressions), no usable free volume tool (every volume: unconfirmed). Full table: `docs/candidates-2026-12-08-to-12-11.md`.
- **Drafted (Gate 1 done by Claude; waiting for the user's push and ChatGPT Gate 2):** `usps-christmas-eve-christmas-day-2026` (12/8 21:00), `usps-letters-to-santa-operation-santa` (12/9 09:00), `wrapped-gifts-and-snow-globes-on-a-plane-tsa` (12/9 15:00), `tsa-precheck-touchless-id-how-to-use` (12/10 09:00), `tsa-precheck-renewal-how-it-works` (12/10 15:00). Each has brief, source notes with verbatim excerpts, QA record, SVG and PNG (C2PA chunk removed).
- **HOLD drafts:** wrapped gifts superseded by the new combined post; snow globe folded into it; missing apartment number skipped (still duplicates return-to-sender). Their files were not edited.
- **Sources:** every official page was read directly in the built-in browser. Two fetch-agent summaries were wrong or unreliable (TSA PreCheck renewal prices; a 2025 USPS operations memo) and were not used.
- **Known limit:** USPS had not published its 2026 Christmas notice on 12/8; the Christmas post says so and labels 2025 notices as 2025. It must be re-read and updated when USPS publishes the 2026 notice.
- **Not decided here:** scheduling in WordPress waits for Gate 2 and the user's push. 12/11 09:00 is pending TSA ConfirmID; 12/11 15:00 and 21:00 are open.
- **Added later on 2026-12-08:** `tsa-confirmid-45-fee-how-it-works` (12/11 09:00; Gate 1 done; overlap with the REAL ID post flagged for Gate 2). 12/11 15:00 and 21:00 remain open.

## 2026-12-08: Gate 2 fix round for the six drafts (after ChatGPT review of ada7be3)

- **Christmas:** replaced "USPS has not published its 2026 Christmas notice" with a limited statement ("no national 2026 notice found in the pages read") and added the USPS Greater Los Angeles release of Nov 27, 2026 (ZIP Codes 90090-90098 may close at noon on Dec 24; delivery normal), labeled local. Meta, image, alt, sources, QA and brief updated.
- **Santa:** removed "the larger one"; stated the Dec 12 8 p.m. ET adopter deadline; added Postal Bulletin 22714 (two North Pole postmark programs, Forever stamp, Priority Mail Flat Rate packaging, Priority Mail Express fallback) and reconciled it with the Letters from Santa page. Image, alt, meta, QA, sources updated.
- **Gifts:** image and alt now carry the 3.4 oz (100 ml) and base-included quart bag condition.
- **TSA posts (Touchless ID, renewal, ConfirmID):** sources re-read directly on tsa.gov; no text change needed; they stay "TSA claims not independently verifiable by Gate 2" because ChatGPT cannot open TSA pages. ConfirmID kept as a separate post per ChatGPT.
- **Links:** Santa to Christmas and renewal to Touchless ID are kept only if the target is public at scheduling.
- **Slots:** 12/11 15:00 and 21:00 stay empty. No WordPress state was changed in this round.

## 2026-12-08: Christmas hours post scheduled; Santa fix; TSA posts on hold

- ChatGPT Gate 2 on a0d0b4d: Christmas = PASS; Santa = one FIX (card program wording); the four TSA posts = HOLD because ChatGPT cannot open tsa.gov (independent check impossible; Claude's direct re-read is recorded but not counted as Gate 2).
- Santa: "getting these to Anchorage by December 1" changed to "putting the greetings in the mail by December 1" after re-reading Postal Bulletin 22714 ("USPS recommends putting your greetings in the mail by December 1, 2026"). Local commit 04c2e89, waiting for the user's push and a re-review.
- Christmas post: WP 299 (media 298) scheduled for 2026-12-08 21:00 KST (date_gmt 12:00, site time 07:00), status `future` re-read. Details in `editorial/qa/usps-christmas-eve-christmas-day-2026.md`. Live QA reminder at 21:20 KST. A Dec 13 reminder (trig_01Pwq54ax5a6H2fE7eGNPk4C) re-reads Operation Santa after the Dec 12 8 p.m. ET adoption deadline.
- Not scheduled: Santa, gifts, Touchless ID, renewal, ConfirmID. Slots 12/9 09:00 onward are empty in WordPress until Gate 2 and the user's decision on the TSA posts.

## 2026-12-08: Santa post scheduled (WP 302)

- ChatGPT Gate 2 PASS on 7b232d0 for the Santa post. Built from that commit; scheduled for 2026-12-09 09:00 KST (date_gmt 2026-12-09T00:00:00, site time 2026-12-08 19:00), status `future` re-read. The Christmas-post link is left out until WP 299 is confirmed public (reminder at 12:35 UTC adds it from the repository text). Live QA at 00:20 UTC on 12/9. Details in `editorial/qa/usps-letters-to-santa-operation-santa.md`.
- Still on HOLD: the four TSA posts (ChatGPT cannot open tsa.gov); waiting for the user's decision on whether to proceed on Claude's direct re-read, recorded as "no independent Gate 2".

## 2026-12-08: gifts post scheduled (WP 305)

- Gate 2: the user copied four TSA pages into ChatGPT (independent of Claude's excerpts); ChatGPT asked for four edits (3.4 oz header versus text wording, drop "856 links" and narrow the "only statement" claim, drop the Holiday lights row, check the image); applied in be95e5e; ChatGPT PASS on be95e5e for this post only.
- WP 305 (media 304) scheduled 2026-12-09 15:00 KST (date_gmt 06:00, site time 01:00), `future` re-read; TSA sources re-read right before scheduling, no change. Live QA 06:20 UTC on 12/9. Details in the QA file.
- Remaining TSA posts (Touchless ID 12/10 09:00, renewal 12/10 15:00, ConfirmID 12/11 09:00) are not scheduled: independent check still pending (see `docs/tsa-independent-check-2026-12-08.md`).

## 2026-12-08: Touchless ID post scheduled (WP 308)

- ChatGPT Gate 2 PASS on be04e1f for the Touchless ID post only. Scheduled for 2026-12-10 09:00 KST (date_gmt 00:00, site time 2026-12-09 19:00), `future` re-read. Live QA at 00:20 UTC on 12/10. Details in `editorial/qa/tsa-precheck-touchless-id-how-to-use.md`.
- Renewal and ConfirmID are not scheduled: they need user-copied TSA text and their own Gate 2. The renewal-to-Touchless link is added only after WP 308 is public.

## 2026-12-08: PreCheck renewal post scheduled (WP 311)

- ChatGPT Gate 2 PASS on 341ac3f for the renewal post only. Scheduled for 2026-12-10 15:00 KST (date_gmt 06:00), `future` re-read. Built without the Touchless ID link because WP 308 is not public yet; the link is added at 2026-12-10 00:35 UTC only if WP 308 is public. Live QA at 06:20 UTC. Details in `editorial/qa/tsa-precheck-renewal-how-it-works.md`.
- ConfirmID (12/11 09:00 KST) still needs its own Gate 2; slots 12/11 15:00 and 21:00 stay empty.

## 2026-12-08: ConfirmID post scheduled (WP 314) on a partial Gate 2

- ChatGPT checked the ConfirmID page, Pay.gov, the Federal Register and the 2025-12-17 press release; it did not read the TSA FAQ answers. Per the user's relayed instruction, Claude read the FAQ directly and found no differences; recorded as a partial Gate 2, not a full independent pass (see `editorial/qa/tsa-confirmid-45-fee-how-it-works.md`).
- Scheduled for 2026-12-11 09:00 KST (date_gmt 00:00), `future` re-read. Live QA at 00:20 UTC on 12/11. Slots 12/11 15:00 and 21:00 stay empty (no candidate with enough evidence; backlog notes).

## 2026-12-08: 12/11 empty slots, two drafts written

- After ChatGPT proposed perfume mail and APO/FPO, Claude compared candidates in one Trends batch (same-batch values only; relative index, not volume; Search Console has no data for these topics). The user, relaying ChatGPT, chose perfume and cologne for 12/11 15:00 and toothpaste for 12/11 21:00, with APO/FPO as the fallback if toothpaste is not independent of the 3-1-1 post.
- Drafts: `perfume-cologne-on-a-plane-tsa` (TSA Perfume and Cologne pages, liquids rule and FAQ, 49 CFR 175.10(a)(1); units kept as mass versus volume) and `toothpaste-on-a-plane-tsa` (TSA Toothpaste page, liquids rule and FAQ; one quart bag per passenger; pages do not address partly used tubes). Gate 1 by Claude; overlap of the toothpaste post with the 3-1-1 post is flagged for Gate 2. Waiting for the push and ChatGPT Gate 2; not scheduled.

## 2026-12-08: Gate 2 round 1 on the 12/11 drafts (4cbf3ff)
- Perfume and cologne: FIX (FAA total is per person across carry-on and checked baggage; limited to the articles the rule covers; eCFR date removed; FAA PackSafe added as a source). Fixes applied, waiting for the push and re-review.
- Toothpaste: HOLD (overlaps the published 3-1-1 post); draft kept with `status: hold`. 12/11 21:00 moves to APO/FPO, to be researched and drafted.
- Limit: ChatGPT read eCFR, FAA and the 3-1-1 post itself but did not open the TSA item pages; the TSA item text check is Claude's direct read only.

## 2026-12-08: 12/11 21:00 slot replaced with APO/FPO
- Draft `how-to-ship-to-apo-fpo-address-usps` written from USPS pages read directly (Military & Diplomatic Mail, Customs Forms, FAQ, Restrictions tool). Demand: Trends relative index, lower than perfume, seasonal; volume unconfirmed. Toothpaste stays on HOLD. Nothing created in WordPress for perfume or APO yet; both wait for ChatGPT Gate 2 after the push.

## 2026-12-08: Gate 2 round 2 on the 12/11 drafts (1d524ce)
- Perfume and cologne: FAA per-person fix passed; one wording fix (aerosol release device) applied with new image and alt. ChatGPT still did not read the TSA item pages.
- APO/FPO: FIX applied (rank and ZIP wording, 2976-R vs 2976/2976-A explained from IMM 123 and the 2019 Postal Bulletin, 09021 list shortened with exceptions, tool screen not claimed as independently verified). Waiting for the push and re-review. WordPress not touched.

## 2026-12-08: perfume (WP 317) and APO/FPO (WP 319) scheduled
- ChatGPT Gate 2 on 0c52ee9: perfume PASS (Claude re-read TSA pages, liquids rule, FAQ and FAA PackSafe before scheduling); APO/FPO FIX (meta description, meats) applied, then scheduled as instructed.
- Perfume: 2026-12-11 15:00 KST (06:00 UTC). APO/FPO: 2026-12-11 21:00 KST (12:00 UTC). Toothpaste stays on HOLD. Future list: 299, 302, 305, 308, 311, 314, 317, 319.
- Live QA reminders: trig_01KiaZjZANpTHzfUZM51P6Ly (06:20 UTC) and trig_017wRSiz1enjvd1QNTB52y4h (12:20 UTC) on 2026-12-11.

## 2026-12-08: live QA, WP 299 (Christmas Eve and Christmas Day)
- Published at 12:00 UTC; all checks pass (see `editorial/qa/usps-christmas-eve-christmas-day-2026.md`). Content equals the repository; USPS holiday and national release pages show no new Christmas notice; no edit proposed.
- Observation: `modified_gmt` moved to 06:49:17 UTC without a new revision or a content difference; cause not identified.

## 2026-12-08: Christmas link added to the Santa post (WP 302)
- WP 299 was public at 12:00 UTC, so the held-back sentence linking to it was added to WP 302 (content only; status future, scheduled 12/9 09:00 KST unchanged). See `editorial/qa/usps-letters-to-santa-operation-santa.md`.

## 2026-12-09: live QA, WP 302 (Letters to Santa)
- Published at 00:00 UTC; all checks pass (see `editorial/qa/usps-letters-to-santa-operation-santa.md`). Operation Santa site (adopters until 8 p.m. ET on Dec. 12) and Postal Bulletin 22714 re-read: no change. No edit needed.
- ee20443 (WP 299 QA) and 169fc31 (WP 302 link record) were already pushed; only this record is local.

## 2026-12-09: live QA, WP 305 (wrapped gifts and snow globes)
- Published at 06:00 UTC; all checks pass (see `editorial/qa/wrapped-gifts-and-snow-globes-on-a-plane-tsa.md`). TSA pages and the Dec 17, 2025 release re-read: no change. No edit.
- Observation: all seven Stateside posts (299, 305, 308, 311, 314, 317, 319) show `modified_gmt` between 06:49 and 06:58 UTC on 12/8 with no new revision and unchanged content, status and dates. Cause not identified. WP 311 still lacks the Touchless sentence by design (reminder trig_01BFdEsSLqyMaFNgHiyuyGpm, 12/10 00:35 UTC).

## 2026-12-10: live QA, WP 308 (Touchless ID)
- Published at 00:00 UTC by the scheduler; all checks pass (see `editorial/qa/tsa-precheck-touchless-id-how-to-use.md`). TSA Touchless ID page and two FAQ answers re-read: no change. No edit.
- WP 308 is public, so the Touchless sentence can be added to WP 311 (task at 00:35 UTC).

## 2026-12-10: Touchless ID link added to WP 311
- WP 308 was public at 00:00 UTC, so the Touchless ID sentence was added to the renewal post (WP 311, still `future`, 06:00 UTC) via REST at 00:36 UTC. Only that clause changed; status and date unchanged; link returns 200. Repo `content/ready` already had the text. See `editorial/qa/tsa-precheck-renewal-how-it-works.md`.

## 2026-12-10: live QA, WP 311 (PreCheck renewal)
- Published at 06:00 UTC; all checks pass (see `editorial/qa/tsa-precheck-renewal-how-it-works.md`), including the Touchless ID link added at 00:36 UTC. TSA renewal page prices and the eight FAQ answers re-read: no change. No edit.
