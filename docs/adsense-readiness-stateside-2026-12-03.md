# Stateside AdSense readiness (prepared 2026-12-03, revised after ChatGPT Gate 2; nothing applied to the site)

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
3. Publish the policy wording that matches the state at that moment (see the two versions below). Do not state that ads are running before they are.
4. Privacy & messaging: set up the consent message for the EEA, UK and Switzerland before personalised ads serve there (Google requires a certified consent tool for personalised ads in those regions).
5. Request review. Record three states separately: under review, approved, ads actually served. Revenue only from reports that exist.
6. After approval and before ads show: re-read the live settings, update the policy to the "ads are served" version, and change the "Last updated" date.

## Draft policy wording (not legal advice; links and requirements must be checked against current Google AdSense Help before publishing)

**Version A, while the code or review is in preparation (ads not yet shown):**

> **Advertising.** We are preparing to use Google AdSense to show ads on this site. Ads are not shown yet. Before they are, this page will be updated to say which companies set cookies, what those cookies do and how to opt out, and the date at the top will change.

Also change "We do not currently run advertising or analytics scripts on the site" to match the actual state on the day: if the connection code has been added but no ads show, say that a Google AdSense code is on the site while review is pending.

**Version B, once ads are actually served:**

> **Advertising.** This site shows ads served by Google AdSense. Third-party vendors, including Google, use cookies to serve ads based on a visitor's prior visits to this site or other sites. You can read how Google uses data from sites that use its services at https://policies.google.com/technologies/partner-sites and manage personalised advertising at https://adssettings.google.com . [If a consent message is shown: Visitors in the European Economic Area, the United Kingdom and Switzerland see a consent message before personalised ads are served.] [Add any other ad provider and its opt-out link, only if used.]
>
> **Analytics.** [Only if an analytics tool is added: name it, what it collects and how to opt out. Otherwise: We do not run analytics scripts on the site.]

Link checks: `https://policies.google.com/technologies/partner-sites` was opened on 2026-12-03 and exists. `https://adssettings.google.com` was not opened. ChatGPT pointed to Google AdSense Help article 1348695 for the disclosure Google asks publishers to make; that article was not opened by Claude and must be read before publishing Version B.

## Not done

Site added to AdSense, code inserted, ads.txt created, consent tool configured, review requested, policy changed: none. Each needs the user's instruction.
