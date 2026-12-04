# Stateside AdSense application package (prepared 2026-12-04 KST; nothing applied, nothing submitted)

Builds on `docs/adsense-readiness-stateside-2026-12-03.md` (policy wording versions A1, A2, A3, B and the record of states). This file adds the real-state check of 2026-12-04, the step order from adding the site to requesting review, the settings to read on the day, and the exact page edits. Every step below needs the owner's instruction; none was done. Not legal advice; Google's requirements must be re-read on the day.

## 1. Real state, read 2026-12-04

| Item | State read | Source |
|---|---|---|
| Account | pub-4331639069009098 (reached through the pub-ID path URLs; the default AdSense URLs showed "access denied") | AdSense, 12/4 |
| Stateside in AdSense sites list | **Not added.** The list shows cleansheethq.com ("Getting ready", ads.txt not found) and ratebox.tistory.com ("Getting ready") | AdSense sites list, 12/4 |
| Review requested for Stateside | No (the site is not in the list) | same |
| Ads served on Stateside | None; the home page source has no adsbygoogle, googlesyndication or google-adsense-account text | live page, 12/4 |
| `/ads.txt` | HTTP 404 | live, 12/4 |
| `/robots.txt` | 200; allows everything except /wp-admin/ (admin-ajax allowed); sitemap line present; no rule blocks the Google ad crawler | live, 12/4 |
| Privacy Policy (page id 3) | "Last updated: October 8, 2026"; still says "We do not currently run advertising or analytics scripts on the site." | live, 12/4 |
| Consent messages (AdSense > Privacy & messaging) | Not created as of the last read (2026-12-03/04). Read again on the day. | AdSense |
| Plugins that insert head code or manage consent | None active (Hostinger Easy Onboarding, Hostinger Reach, Hostinger Tools, LiteSpeed Cache, Rank Math SEO, Wordfence Security) | wp-admin, 12/4 |
| Theme | Twenty Twenty-Five 1.5, a block theme: there is no header.php to paste into; head code needs a plugin or the site editor's code route | wp-admin |
| Public posts | 56 on 12/4 after WP 234 went live; WP 231, 238, 241 still scheduled | REST, 12/4 |
| Contact | hello@statesideexplained.com on About and Privacy; `/contact/` is 404 (no form, by design) | live |

Revenue, review result and any "approved" state: none exist. Do not write any of them down until a screen shows them.

## 2. Order of work from registration to the review request

1. **Decisions first (owner).** (a) Ad provider: AdSense only. (b) Analytics: none (the policy says none; adding one changes the policy). (c) Consent: use Google's own certified consent message for the EEA, UK and Switzerland, and decide on the US state-law message separately. (d) Connection route: see step 3.
2. **Publish policy version A1** (plan stated, nothing installed). The page itself promises to be updated before anything is added, so this goes first. Edit page 3 through the REST API or the editor; change "Last updated". Check the logged-out page.
3. **Install the connection code.** Recommended route, the same one used on cleansheethq.com: WPCode (free) with a site-wide header snippet holding the exact snippet AdSense shows for statesideexplained.com. Needs the owner's approval to install a plugin. Note from the earlier site: Wordfence's firewall can answer 403 when saving a snippet; the owner then allowlists the request in Wordfence. Alternatives that AdSense offers on the Add site screen (meta tag or ads.txt-only) still need code in the head or a file at the root; use whatever the screen offers that day and do not assume.
4. **Add the site in AdSense** (Sites > Add site, enter statesideexplained.com), choose the connection route offered, place the snippet, view the page source logged out to confirm the snippet is there, then use AdSense's own verify step.
5. **Publish policy version A3** as soon as the code is really on the pages (A3 text is conditional on whether AdSense shows "under review" that day).
6. **ads.txt.** Create the file at the site root (Hostinger File Manager, public_html/ads.txt, as for Blog B) with the one line `google.com, pub-4331639069009098, DIRECT, f08c47fec0942fa0`; confirm the exact line on the AdSense ads.txt prompt that day; then check `https://statesideexplained.com/ads.txt` logged out (expect 200, text/plain). A WordPress virtual route is not used.
7. **Consent message.** In Privacy & messaging create the European regulations message (Google's consent tool) and, if the owner decides so, the US state message. Read each setting on screen after saving; record "set up" only for what the screen shows.
8. **Request review** (button on the site row once verification passes). Record the date and the status text shown.
9. **After the request:** record states as separate lines (see the record of states in the 12/3 file). Wait for Google's result; the result, its timing and any reason given cannot be predicted and are written down as received.
10. **Only after approval and before ads show:** re-read Auto ads and ad-load settings (do not assume Auto ads is off or on), move to policy Version B, change the date, and only then place manual slots as in the design pilot.

## 3. What changes on the Privacy Policy page (page 3), by step

- Date line: "Last updated: <date of that edit>."
- Section "What we do not ask for", last sentence: keep as written only in A1/A2 if the page source really shows no advertising or analytics script that day; in A3 replace with the A3 sentence.
- New section "Advertising" (H2 plus one paragraph) after "Cookies", with the wording of A1, A2, A3 or B.
- Section "Cookies": add one sentence pointing to "Advertising" once ads are served; the Hostinger Reach / `__cf_bm` paragraph stays.
- Section "Changes to this page": unchanged.
- Links in the wording checked on 2026-12-04: `https://policies.google.com/technologies/partner-sites` (opened 12/3, exists), `https://adssettings.google.com` (opened 12/4; it redirects to Google's "My Ad Center" page, so the policy text should say "Google's ad settings" and use the link that works that day), `https://www.aboutads.info` (opened 12/4; it redirects to YourAdChoices.com).

Block markup for the "Advertising" section in Version A1 (replace the bracketed choice with the actual decision on the day; the final text is the owner's):

```
<!-- wp:heading -->
<h2 class="wp-block-heading">Advertising</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>This site does not show ads yet, and no advertising code is installed on it. We plan to apply to show ads served by Google AdSense. If that goes ahead, Google and other companies that serve ads through it may place or read cookies in your browser to show ads based on your earlier visits to this site or other sites. Before any ad or related code is added, we will update this page to name the companies involved, explain the cookies and how to opt out, and change the date at the top.</p>
<!-- /wp:paragraph -->
```

For A2, A3 and B swap the paragraph text for the versions in the 12/3 file; the heading block stays the same.

## 4. Ad positions (preview only, see `docs/design-pilot-2026-12-04.md`)

- Slot A: mid-article, between two sections, after a plain paragraph and before an H2. Slot B: above the "Sources" heading, with about 100 px between it and the first source link at 375 px.
- Never above the Short answer box, never inside a table or list, never touching a source link; the home page and category pages get no slot in the first step.
- The preview slots are 250 px tall; real ad sizes are chosen by Google when Auto ads is used, so the final spacing must be re-checked with a real ad (or Google's preview) at 375 and 320 px after approval.
- No ad is placed, and no ad code other than the site connection code is added, before approval.

## 5. Facts for the review request (as the AdSense form would see them)

- Site: https://statesideexplained.com, English, independent explainer site about everyday U.S. questions (mail, airport rules, dates and holidays), each article based on named official sources with the date read.
- 56 public articles on 12/4 (more scheduled); About, Privacy Policy and a contact email are present; no comments, no accounts.
- The site is not affiliated with USPS, TSA or any agency (stated on the home page).
- Do not describe traffic, demand or expected earnings: Search Console shows only a few clicks in the first month (Nov 4 to Dec 1: 7 clicks, 3,875 impressions) and no promise can be built on that.

## 6. Risks to state plainly

- Google decides; approval, "needs attention" or a rejection reason cannot be predicted from here, and review time varies.
- A missing or wrong policy statement, a code that is not in the head, or a missing ads.txt can each hold the review; the steps above check each one on screen.
- Wordfence or a cache layer (LiteSpeed) can hide the new snippet from a logged-out check; purge the cache and re-read the page source before pressing verify.
- Pop-ups, ads near source links or inside tables would cut against the site's reading purpose; the pilot avoids all three.

## 7. Not done

Site added, plugin installed, snippet placed, ads.txt created, consent messages created, policy edited, review requested, ads placed: none. The AdSense account was only read. Each step needs the owner's explicit instruction.
