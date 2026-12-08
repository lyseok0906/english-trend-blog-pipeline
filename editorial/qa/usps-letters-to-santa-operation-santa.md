# QA record — usps-letters-to-santa-operation-santa

Article: `content/drafts/usps-letters-to-santa-operation-santa.md` (draft, 2026-12-08; about 765 words; one H1; five H2 sections incl. Sources; one table; one numbered list; two internal links). Sources S1 to S5 read directly 2026-12-08.
Stage: **drafted; Gate 1 by Claude; waiting for user push and ChatGPT Gate 2.** Dated-program post: re-read S2 to S5 right before scheduling.

## Gate 1 — Factual QA

| # | Claim | Source | Result |
|---|---|---|---|
| C1 | USPS runs two programs; Operation Santa letters had to be postmarked by Sat Dec 5, 2026; the site says it is no longer accepting letters | S1, S3, S4 | pass |
| C2 | Adopters have until Sat Dec 12 (website closes 8 p.m. Eastern) | S2, S3 | pass |
| C3 | The North Pole postmark page recommends sending between Nov 23 and Dec 1 | S5 | pass |
| C4 | Table addresses (Santa Claus, 123 Elf Road, North Pole, 88888; North Pole Postmark Postmaster, 4141 Postmark Dr, Anchorage AK 99530-9998) | S3/S4 (Elf Road; S1 writes "Rd."), S5 | pass |
| C5 | Release: accepts letters from the continental U.S., Hawaii, Puerto Rico; adopter registration Nov 2; adoption Nov 16 | S1 | pass |
| C6 | No guarantee a letter is posted, adopted, or answered with a gift | S3, S4 | pass |
| C7 | Writers: return address with apartment number on envelope and letter; First-Class stamp; change of address if you move | S3, S4 | pass |
| C8 | Adopters pay for shipping; under 70 lb; 108 in combined length and girth; up to six packages via Ground Advantage and up to six via Priority Mail per adoption; recommended ship date Dec 12 | S2, S3 | pass |
| C9 | Letters and correspondence may be published without personal identifying information on the site | S2 | pass |
| C10 | Six steps of the postmark page (child letter; response signed "From Santa"; both letters in an envelope addressed to the child; return address SANTA NORTH POLE; First-Class Mail stamp; larger envelope with postage to the Postmaster) | S5 | pass |
| C11 | The page gives a recommended window, not a cutoff; it does not say whether later letters are postmarked or when returned | S5 (no such text) | pass |
| C12 | Status row "Closed to letter writers; open to adopters" on Dec 8 | S2 to S4 (adoption runs to Dec 12) | pass |
| C13 | Weekdays: Dec 5 and Dec 12, 2026 are Saturdays | calendar; S3 names Saturday | pass |
| C14 | Internal links: deadlines post (published); Christmas Eve/Day post (scheduled 12/8 21:00 KST, before this post) | check both public before scheduling; remove the Christmas link if that post is not live | pending until scheduling |

## Image check
Card Operation Santa matches C1, C2; card North Pole postmark matches C3, C10; card "Not in USPS's pages" matches C11. No logos or photos; text 28 to 42 px on an 800 px canvas; rendered 1200 px wide and read on screen; alt equals the SVG title and the body image text.

## Front matter
Title 61 characters; meta description 150 characters; focus keyword `usps letters to santa` appears in the title word for word; category Postal service and stamps; no price; no HOLD marker.

## Open points for Gate 2
- **P1:** most of the 2026 dates have passed or are about to; the article states the status as of Dec 8 and gives no advice on what to do after the dates.
- **P2:** the "Santa Claus, 123 Elf Road" address is printed because USPS publishes it; the article does not suggest mailing after the deadline.
- **P3:** demand is a Trends relative index only; volume unconfirmed.

## Gate 2 fix round (2026-12-08, after ChatGPT review of ada7be3)

| # | Fix | Source | Result |
|---|---|---|---|
| F1 | Removed the unsupported "the larger one" comparison from the lead | n/a | done |
| F2 | Adopter deadline stated as Saturday Dec 12, site closes 8 p.m. Eastern (lead and table); the article is dated "as of December 8" and the status row says adopters until that time | Operation Santa FAQs, read 12/8 | pass |
| F3 | Added Postal Bulletin 22714 (Oct 29, 2026): official letter from Santa steps (unsealed envelope to "Santa Claus, North Pole"; adult reply; return address "Santa Claus, North Pole"; Forever stamp; Priority Mail Flat Rate envelope or box with postage; recommended Nov 23 to Dec 1) | PB 22714 cover story | pass |
| F4 | Added the holiday greeting card program (Forever stamp per card, one Priority Mail Flat Rate box or envelope, postage at a Post Office, recommended to be mailed by Dec 1; USPS says the window helps ensure arrival in Anchorage in time for postmark and return by Dec 25) | PB 22714 | pass |
| F5 | Reconciled the two sources: Letters from Santa page says First-Class Mail stamp and "SANTA NORTH POLE" return address and no fallback; the bulletin says Forever stamp, Priority Mail Flat Rate packaging, "Santa Claus, North Pole", and Priority Mail Express if the dates are missed. The article states both and says neither gives a later cutoff or a Dec 25 promise | both pages | pass |
| F6 | Image, alt, meta updated (third card "If you miss Dec. 1"; footer lists the Postal Bulletin); alt equals SVG title and body text | rendered and read | pass |

Operation Santa facts from the bulletin match the site: postmark by Dec 5, no guarantee, ship by Dec 12, adopters pay postage and get no tracking. Meta description under 160 characters. PNG SHA-256 prefix: a6ee13ec2a5b0085.

**Link check before scheduling:** the Christmas post (`/usps-christmas-eve-christmas-day-2026/`) must be publicly live (it is slotted 12/8 21:00 KST, before this post at 12/9 09:00 KST); if it is not live when this post is scheduled, remove that link.

## Gate 2 second round (2026-12-08, after ChatGPT review of a0d0b4d)

- FIX applied: the card program sentence said "getting these to Anchorage by December 1". The bulletin says "USPS recommends putting your greetings in the mail by December 1, 2026" (re-read directly 12/8). Now reads "putting the greetings in the mail by December 1, 2026", followed by USPS's statement that the recommended window helps ensure arrival in Anchorage in time to be postmarked and returned by December 25.
- Follow-up after 12/12 20:00 ET (12/13 10:00 KST): re-read Operation Santa; update body, meta, image and alt so the adopter deadline is stated as passed.
