# TSA posts: independent-check attempt (2026-12-08)

Why: ChatGPT cannot open tsa.gov, so Gate 2 cannot independently check the four TSA drafts. Claude read the pages directly in the built-in browser (recorded in each QA file) and then tried other routes. Nothing here is a ChatGPT verification.

## Routes tried

| Route | Result |
|---|---|
| Separate fetch agents reading tsa.gov | Unreliable. They return stored copies of unknown age. Six TSA URLs failed outright ("client_error"): the Dec 17, 2025 release, the Christmas crackers, Christmas lights and Holiday lights item pages, `/touchless-id`, `/tsaconfirm-id`, `/confirmid-faqs`. Stored copies were stale: the renewal page showed old prices (IDEMIA $70 / $78, Telos $70 / $70, CLEAR $68.95 / $77.95), the Touchless page listed three airlines, and the "same KTN" FAQ carried a one-year clause that the live page (last-modified 2026-12-07 18:48 GMT) no longer has. A stored copy is therefore not a check of the current page. |
| Federal Register notice 2025-21830 (90 FR 55754) and the Pay.gov ConfirmID form | Worked. Official, not tsa.gov. |
| IDEMIA's own renewal site | Worked (live fetch). Telos and CLEAR sites did not render prices. |
| News and company coverage (Google blog, Help Net Security, AirlineGeeks, Yahoo Finance, iHeart) | Worked as corroboration of wording, not as official text. |
| Wayback or other archives | Not used. |

## Per-post result (A = confirmed by a source other than Claude's own read of tsa.gov; B = only Claude's direct read of the live tsa.gov page, recorded in QA; C = not confirmed or conflicting)

### ConfirmID
- A: $45 fee; non-refundable; no guarantee of verification; optional; valid 10 days from the travel date entered ("per individual, per 10-day use" in the FR); each traveler 18 or older without an acceptable ID completes it separately; payment by ACH, debit or credit card, Venmo, PayPal; someone else may pay if the traveler's exact legal name is entered. Sources: Federal Register 2025-21830 (effective Dec 3, 2025) and Pay.gov form 1820857221.
- B: children under 18 need no ID for domestic flights (FAQ; the Pay.gov form implies it); the Feb 1, 2026 start date (Dec 17, 2025 release); receipt shown at the checkpoint; legal name, address and date of birth at the checkpoint; "TSA recommends paying early".
- C: none conflicting.

### PreCheck renewal
- A: IDEMIA $58.75 online and $66.75 in person; 5 years (IDEMIA's own site, live). CLEAR+ is $219 on CLEAR's site (stored copy, Dec 7); $219 minus $72.95 is about $146, consistent with the TSA page but not a direct confirmation of the $146 code.
- A (weak, stored copy of tsa.gov with the same wording): renew online up to six months early; TSA recommends 60 days; notices at six months, three months, one month and two weeks; expired KTN gets no PreCheck on the boarding pass; any provider; name change up to 45 days; fee covers 5 years.
- B: Telos $69.95 online and $58.75 in person; CLEAR $72.95 online and $84.95 in person; the CLEAR+ $146 code and its terms; same KTN kept through renewal.
- C: the FAQ "Will I keep my same KTN after I renew?" differs between the stored copy (adds "within one year of expiration; after one year apply as a new applicant") and the live page (short answer). The draft says only that you keep your KTN through renewal and that the pages read give no grace period. TSA edited renewal pages as late as Dec 7; re-read before scheduling.

### Touchless ID
- A (weak: Google blog of June 24, 2026, Help Net Security, AirlineGeeks of June 25, 2026, stored TSA copy): three requirements (PreCheck, valid passport, airline profile or Google Wallet); boarding-pass indicator; Google Wallet steps (ID pass from a U.S. passport, check in, save boarding pass, "Get started", share ID pass and boarding pass); deletion within 24 hours of scheduled departure; images not used for law enforcement.
- B: the six airlines (American, Alaska, Delta, Hawaiian, Southwest, United); KTN, passport number and "OPT IN" steps; the 3 to 5 minute activation time; "REAL ID-compliant" physical ID wording (stored copy says only "physical ID"); Google Wallet activation without airline mileage membership.
- C: the airline list is disputed. A stored TSA copy lists Delta, United and Alaska (with airports); AirlineGeeks (June 2026) lists United, Delta, American, Alaska and Southwest; the live page read by Claude lists six. Google and Help Net say "100 participating airlines" without names. Google, Help Net and AirlineGeeks say a physical ID is not needed at the checkpoint; TSA says carry one. The draft follows TSA and attributes the list to TSA's page as read on Dec 8.

### Wrapped gifts and snow globes
- A (stored TSA copy, HTTP 200): snow globe item page: carry-on allowed only if the whole globe, base included, fits the one quart bag and appears to hold 3.4 oz (100 ml) or less; larger in checked; final decision rests with the officer. The all-list rows: English Christmas Crackers No / No; Christmas Lights Yes / Yes; no entry named wrapped, gift or present.
- A (wording only, Yahoo Finance Nov 16, 2026, which quotes an unnamed TSA press release): "gift bags ... or gift boxes with lids they can remove, so TSA officers can inspect those gifts"; "Snow globes ... should be in checked bags due to the liquid inside them"; liquids over 3.4 oz go in checked bags; AskTSA text 275-872. This does not confirm the Dec 17, 2025 Rochester release itself; a 2024 TSA release carries similar language.
- B: the Dec 17, 2025 release (date, airport, the sauces, jam, preserves and wine sentence, MyTSA); the three item pages' last-updated dates (2017); crackers and lights item pages (the list rows agree, the item pages could not be fetched); "Holiday lights" Yes / Yes.
- C: the article says the all-list "has 856 links". A stored copy suggests about 335 entries (a model summary, so unreliable). The count measures something different (links versus entries); the sentence can drop the number without losing meaning.

## What is still blocked, and ways around it
- Blocked for any non-browser route: the Dec 17, 2025 release page; the crackers, lights and holiday-lights item pages; `/touchless-id`; the ConfirmID page and FAQ (covered by the FR and Pay.gov except the B items above).
- A human route that counts as independent of Claude's excerpts: the user opens the listed tsa.gov pages in their own browser and pastes the page text (not Claude's quotes) to ChatGPT.
