---
name: gads-landing-page
description: Audit and write Google Ads landing pages for lead gen. Checks message match, server-readable word count, mobile CTA, proof, form and conversion firing against playbook/05 and checklists/landing-page-qa.md, then writes the new page section by section (B2B book-a-call or local book-an-appointment structure). Use for any landing page audit, rewrite or new ad-group page.
---

# Landing page

1. Read `accounts/<account>/account.md` (verified facts, offer, economics) and the build sheet if there is one.
2. Load `playbook/05-landing-pages.md`, `checklists/landing-page-qa.md`, `templates/landing-page-brief.md`.
3. **Audit the current page** (if there is one):
   - Fetch it. Word count from server HTML: `curl -s URL | sed 's/<[^>]*>//g' | tr -s ' \n' | wc -w`.
     Under 200 → the page builder renders with JavaScript; flag "Google can't read this page".
   - Message match: compare H1 with the ad group keywords and the ad's H2.
   - Run every QA line; PASS/FAIL with evidence. Ask the owner to test booking on mobile if you can't.
   - Search Console (if available): which queries this page already gets impressions for. Those words belong
     in the H1/title/first paragraph; queries with high impressions and low CTR show a mismatch to fix.
4. **Fill the brief** (`templates/landing-page-brief.md`) for each ad group. Missing facts → ask, don't invent.
5. **Write the page** in the section order of playbook 05.2 (B2B call) or 05.3 (local appointment):
   - H1 = the ad group's intent / ad H2 claim. Subhead one line. CTA above the fold.
   - Proof only from verified facts; case studies as "from X to Y (+Z %)".
   - B2B: who it's for / not for, offer + exact guarantee terms, no price for high-ticket.
   - Local: facts block (prices, hours, address, parking, walk-in, rating + 2 real review quotes), evergreen offer.
   - Natural spoken language of the market. Read it aloud and cut anything that sounds generated.
6. Deliver: copy per section + implementation notes (keep text in native HTML, noindex for ad-only duplicates,
   thank-you page with the conversion tag, `kw` param echo if wanted).
7. After the owner publishes: re-run the QA checklist on the live URL before ads point at it.
