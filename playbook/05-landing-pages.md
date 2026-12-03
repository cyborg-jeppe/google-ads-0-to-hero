# 5. Landing pages

## 5.1 Principles
1. **Message match:** search term → ad H1/H2 → page H1 say the same thing. Optionally echo the search
   (`?kw={keyword}` → small kicker above the H1 showing what they searched).
2. **One page per ad group**, one goal per page (book / call / form). No navigation menu leaking traffic.
3. **Google must be able to read it.** Page builders that render text with JavaScript can leave Google seeing only
   ~50–80 words. Then "landing page experience" shows *below average*, Quality Score drops to 3–5 and CPC goes up. Fix:
   **200+ words of real text in the server HTML** (check with `curl -s URL | sed 's/<[^>]*>//g' | wc -w`).
4. **Mobile first:** fast (LCP < 2.5 s), CTA visible without scrolling, booking in as few taps as possible.
5. **Ad-only duplicate pages** get `noindex,follow` so they don't compete with the main site in organic search.
6. **Every fact on the page comes from a live source** (prices from the booking system, hours confirmed by the owner,
   review count re-read on deploy day).

## 5.2 B2B "book a call" page: section order
1. **Hero:** keyword kicker + H1 = the headline result/promise (same as ad Headline 2) + one-line subhead + CTA "Book a call".
2. **Logo band:** "Brands that grow with us".
3. **Problem:** the searcher's pain in their own words (e.g. "You sell more on Google, but do you keep more?").
4. **Method:** 3–4 named steps (find the truth → rebuild → teach the algorithm → scale what holds).
5. **Results:** case studies, "from X to Y (+Z %)", named only with the client's permission; video testimonials if available.
6. **Comparison:** "A typical [agency/consultant] does X; we do Y".
7. **Offer + guarantee:** what we do for you (stack), plus risk reversal in the exact billing terms.
8. **Who it's for / not for:** a two-column filter. This cuts unqualified bookings.
9. **Final CTA:** cost of waiting ("Every month you wait, you pay Google for…") + booking.

Decisions we made for this type: **no price on the page** for high-ticket services; CTA = book a call (no "free
audit" step for search traffic, because searchers want the solution); real capacity cap stated if true; founder's
phone number in the footer.

**Booking form:** multi-step, with 2–3 qualifying fields (website URL, revenue/budget band). The thank-you page
(`/booked`) fires the conversion. Low bands can still book, but they're tagged for triage.

## 5.3 Local "book an appointment" page: section order
1. **Hero:** H1 = the ad group keyword ("Barbers in [Town]") + keyword subheading + a "Tired of…" hook as lead-in to
   the offer CTA ("Claim [offer] on your first visit").
2. **Direct booking:** a deep link to the right service calendar (not a generic booking page).
3. **Facts block (~200 words, server-readable):** prices, opening hours, address + parking, walk-in vs booking,
   rating + review count, 2 real review quotes copied from the Google Business Profile.
4. **Keyword paragraph:** unique per page, naturally using the ad group's terms 2–3 times.
5. **Offer + guarantee** ("not happy, we fix it free"), evergreen. No weekly-cap counters.
6. **Map / find us + call button.**

## 5.4 Landing page QA before ads go live
- [ ] H1 matches the ad group; Headline 2 claim appears on the page
- [ ] 200+ words in server HTML (curl check above)
- [ ] CTA works on mobile; booking completes; thank-you page fires the conversion (tag assistant / test booking)
- [ ] Prices, hours, address, ratings match the live sources today
- [ ] noindex on ad-only duplicates; page loads < 2.5 s on mobile
- [ ] Consent banner (EU/UK) doesn't block the booking or the conversion tag
