# Stateside AdSense readiness (prepared 2026-12-03; nothing applied to the site)

## Current state (read-only, 2026-12-03)

- AdSense site list (account pub-4331639069009098): cleansheethq.com ("Getting ready", ads.txt not found, updated 2026-12-03 4:09 PM KST) and ratebox.tistory.com (connected to Tistory, "Getting ready"). **statesideexplained.com is not in the list.** Approval, ad serving and revenue for Stateside are all unconfirmed; there is no ad code on the site.
- Public pages (home, About, Privacy) contain no adsbygoogle, ca-pub, gtag or analytics code. `/ads.txt` returns 404. `/contact/` returns 404; the contact address (hello@statesideexplained.com) is on About and Privacy.
- Privacy Policy, "Last updated: October 8, 2026". Parts that stop matching reality once ads or analytics are added:
  1. "We do not currently run advertising or analytics scripts on the site." (section "What we do not ask for")
  2. "We do not set or use this cookie for advertising or analytics" refers only to the Hostinger Reach cookie and stays true; the Cookies section otherwise says visitors who only read the site get no login cookie and needs an added advertising-cookie paragraph.
  3. "Changes to this page": the page promises to update it first and change the date before analytics or advertising is added. This promise fixes the order: policy first, code second.

## Order of work (matches ChatGPT's 2026-12-03 advice; the AdSense screen decides the connection method)

1. Publish the revised policy only when the code is about to go live. Until then the current policy is correct. Do not write that ads are already running.
2. Add statesideexplained.com in AdSense (Sites > New site). Use the connection method the screen offers (ad code snippet, ads.txt or meta tag).
3. Site change (needs approval): a header-code route needs a plugin such as WPCode (Blog B needed a Wordfence allowlist step for the save). Create `/ads.txt` with the line AdSense shows and check it publicly (200, text/plain).
4. Privacy & messaging: set up the consent message for EEA, UK and Switzerland visitors before ads serve there (Google requires a certified consent tool for personalised ads in those regions).
5. Request review. Then record three states separately: under review, approved, ads actually served. Revenue only from reports that exist.

## Draft policy text (to publish at step 1; placeholders in brackets; not legal advice, check against current Google AdSense Help before publishing)

> **Advertising.** Starting on [date], Stateside Explained shows ads served by Google AdSense. Third-party vendors, including Google, use cookies to serve ads based on a visitor's prior visits to this site or other sites. You can learn how Google uses data from sites that use its services at https://policies.google.com/technologies/partner-sites and manage personalised advertising at https://adssettings.google.com . [If a consent message is shown: Visitors in the European Economic Area, the United Kingdom and Switzerland see a consent message before personalised ads are served.]
>
> **Analytics.** [Only if analytics is added: name the tool, what it collects and how to opt out. Otherwise: We do not run analytics scripts on the site.]
>
> Replace the sentence "We do not currently run advertising or analytics scripts on the site" in "What we do not ask for" with a pointer to the Advertising section, and update the cookies paragraph and the "Last updated" date.

The policy URL `https://policies.google.com/technologies/partner-sites` was opened on 2026-12-03 and exists; `https://adssettings.google.com` was not opened and must be checked at step 1.

## Not done

Site added to AdSense, code inserted, ads.txt created, consent tool configured, review requested: none. Each needs the user's instruction.
