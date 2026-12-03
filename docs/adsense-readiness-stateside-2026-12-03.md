# Stateside AdSense readiness (prepared 2026-12-03, revised twice after ChatGPT Gate 2; nothing applied to the site)

## Current state (read-only, 2026-12-03)

- AdSense site list (account pub-4331639069009098): cleansheethq.com ("Getting ready", ads.txt not found, updated 2026-12-03 4:09 PM KST) and ratebox.tistory.com (connected to Tistory, "Getting ready"). **statesideexplained.com is not in the list.** Confirmed states for Stateside: site added = no; review = none; ads served = none (no ad code on the site); revenue = not viewed.
- Public pages (home, About, Privacy) contain no adsbygoogle, ca-pub, gtag or analytics code. `/ads.txt` returns 404. `/contact/` returns 404; the contact address (hello@statesideexplained.com) is on About and Privacy.
- Privacy Policy, "Last updated: October 8, 2026". Parts that stop matching reality once ad or analytics code is added:
  1. "We do not currently run advertising or analytics scripts on the site." (section "What we do not ask for")
  2. The Cookies section covers the Hostinger Reach cookie and login cookies only; an advertising-cookie paragraph is needed once ads are served.
  3. "Changes to this page": the page promises to update it first and change the date before analytics or advertising is added. This fixes the order: policy first, code second.

## Order of work

1. Confirm what will really be used before writing anything: which ad provider(s) (AdSense only, or others), whether Google's consent message will be turned on, whether any analytics tool will be added. The wording below depends on these answers.
2. Add statesideexplained.com in AdSense (Sites > New site). Use the connection method that the AdSense screen offers (ad code snippet, ads.txt or meta tag); do not assume a plugin is required. A header snippet or meta tag needs some way to insert code into the page head; an ads.txt file can be placed through the hosting file manager (Blog B did this). Any site change needs the user's approval.
3. Publish the policy wording that matches the state at that moment (see the versions below). Do not state that ads are running before they are.
4. Privacy & messaging: set up the consent message for the EEA, UK and Switzerland before personalised ads serve there (Google requires a certified consent tool for personalised ads in those regions).
5. Request review. Record three states separately: under review, approved, ads actually served. Revenue only from reports that exist.
6. After approval and before ads show: re-read the live settings, update the policy to the "ads are served" version, and change the "Last updated" date.

## Draft policy wording (not legal advice; links and requirements must be checked against current Google AdSense Help before publishing)

**Version A1, before any ad or connection code is on the site (ads not shown):** use this when the plan to use AdSense is settled enough to say, but nothing has been installed. Fill the bracketed parts only with what is actually decided on the day; do not say a cookie is set until code is there.

> **Advertising.** This site does not show ads yet, and no advertising code is installed on it. We plan to apply to show ads served by Google AdSense. If that goes ahead, Google and other companies that serve ads through it may place or read cookies in your browser to show ads based on your earlier visits to this site or other sites. Before any ad or related code is added, we will update this page to name the companies involved, explain the cookies and how to opt out, and change the date at the top. [Optional, only if decided: Visitors in the European Economic Area, the United Kingdom and Switzerland will be asked for consent before personalised ads are served.]

**Version A2, only an ads.txt file is published (no script or meta tag on the pages):** use this only on the day the file is live at /ads.txt and a check of the page source shows no AdSense script or meta tag.

> **Advertising.** We have added a Google AdSense ads.txt file to this site, which lists the companies authorised to sell ads here, and [use "Google is reviewing the site" only if the AdSense screen shows the site under review that day; otherwise say "we plan to ask Google to review the site"]. No advertising code runs on our pages and ads are not shown yet. When ads start, Google and other companies that serve ads through it may use cookies to show ads based on your earlier visits to this site or other sites, and you will be able to manage personalised ads at https://adssettings.google.com [link to be opened and checked first]. This page will be updated, and its date changed, before ads are shown.

**Version A3, an AdSense script or meta tag is installed in the page head, ads not shown yet (review pending):** use this only on the day the code is actually on the pages (check the page source logged out).

> **Advertising.** A Google AdSense code is installed on this site [use "while Google reviews it" only if the AdSense screen shows the site under review that day; otherwise say "before we ask Google to review the site"]. Ads are not shown yet. [Say here, only if confirmed from the live settings and a check of the page, whether the code itself sets or reads cookies; if it is not confirmed, say "We have not yet confirmed whether this code sets cookies."] When ads start, Google and other companies that serve ads through it may use cookies to show ads based on your earlier visits to this site or other sites, and you will be able to manage personalised ads at https://adssettings.google.com [link to be opened and checked first]. This page will be updated, and its date changed, before ads are shown.

Also change "We do not currently run advertising or analytics scripts on the site" to match the actual state on the day: in A1 and A2 it can stay true if the page source really shows no advertising or analytics script ("no advertising or analytics code runs on our pages"); in A3 it must be replaced by the A3 sentence above. An ads.txt file alone is not an ad script, but whether it is enough to change the policy wording is a decision for the site owner; record which of the three situations applies, with the date and what the page source showed.

**Record of states (keep these as separate lines, each with the date and what was seen):** site added in AdSense (yes/no) | connection method used and where the code or file is | review status shown in AdSense | consent message setting (set up / not set up, and for which regions) | ads actually served on a public page (checked on the live page, logged out) | revenue (only from a report that exists). A line stays "not confirmed" until it has been read from the screen or the live page.

**Version B, once ads are actually served:**

> **Advertising.** This site shows ads served by Google AdSense. Google and third-party vendors use cookies to serve ads based on a visitor's prior visits to this site or other sites. Google's use of advertising cookies lets it and its partners show ads based on visits to this site and/or other sites on the internet. You can read how Google uses data from sites that use its services at https://policies.google.com/technologies/partner-sites and opt out of personalised advertising at https://adssettings.google.com , or opt out of some third-party vendors' use of cookies for personalised advertising at https://www.aboutads.info . [Name any other third-party vendor or ad network that serves ads here, with a link to its website and, if it offers one, its opt-out.] [If a consent message is shown: Visitors in the European Economic Area, the United Kingdom and Switzerland see a consent message before personalised ads are served.] [Add any other ad provider and its opt-out link, only if used.]
>
> **Analytics.** [Only if an analytics tool is added: name it, what it collects and how to opt out. Otherwise: We do not run analytics scripts on the site.]

Link checks: `https://policies.google.com/technologies/partner-sites` was opened on 2026-12-03 and exists. `https://adssettings.google.com` was not opened. Google AdSense Help article 1348695 ("Required content", Google ad cookies) was opened on 2026-12-03; the copy the browser showed was a Korean, machine-translated page, and no English copy was read. It says a publisher's privacy policy must say that Google and third-party vendors use cookies to serve ads based on prior visits to the site; that Google's advertising cookies let Google and its partners serve ads based on visits to the site and/or other sites; that users can opt out of personalised advertising in Ads Settings (or the publisher can point to www.aboutads.info for third-party vendors); and, if other third-party vendors or ad networks may serve ads, that visitors must be told which, with links to their sites and a note that they can opt out there. It also says Google cannot provide exact policy wording. Version B above follows those points; the exact wording is the site owner's decision, and the current page should be re-read before publishing.

## Re-check 2026-12-04 (KST, read only)

- AdSense sites list (pub-4331639069009098): two sites, cleansheethq.com ("Getting ready", ads.txt not found, updated 2026-12-03 4:09 PM KST) and ratebox.tistory.com (connected to Tistory, "Getting ready", updated 2026-12-01). **statesideexplained.com is still not in the list.** Confirmed states for Stateside: site added = no; review = none; ads served = none; revenue = not viewed.
- Live site: no AdSense, gtag or tag-manager code in the home page source; `/ads.txt` 404; `/contact/` 404; About 200. Active plugins: Hostinger Easy Onboarding, Hostinger Reach, Hostinger Tools, LiteSpeed Cache, Rank Math SEO, Wordfence Security. No plugin that inserts head code or manages consent was seen. Theme: Twenty Twenty-Five 1.5 (block theme).
- Privacy Policy still "Last updated: October 8, 2026". The three mismatches listed above still apply once code or ads go in. The "Hostinger Reach" and Cloudflare paragraphs are separate from advertising and stay.
- Work list before applying (each needs the user's instruction): 1) decide providers (AdSense only?), consent message for EEA/UK/Switzerland, analytics yes/no; 2) choose how the site is connected (code snippet, ads.txt or meta tag, whichever AdSense offers) and how that code gets into the page head, since no plugin for it is installed; 3) publish the matching policy version (A1, A2 or A3) on the day, with the date changed; 4) add the site in AdSense; 5) request review; 6) record the states separately; 7) only after approval, place ads (see the design preview for slot candidates).

## Not done

Site added to AdSense, code inserted, ads.txt created, consent tool configured, review requested, policy changed: none. Each needs the user's instruction.
