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

## 5.5 Build the page so Ad Rank favours it (Quality Score alignment)

Ad Rank rewards relevance: the **same intent from keyword → ad → page** raises expected CTR, ad relevance and
landing page experience, so you show higher for less money. Build the chain on purpose:

**The alignment map (one row per ad group, filled before writing anything):**

| Ad group | Tier A keywords | Ad H1 (pinned) | Ad H2 (pinned) | Page `<title>` | Page H1 | First paragraph must contain | CTA |
|---|---|---|---|---|---|---|---|
| e.g. Emergency plumber | "emergency plumber [city]" | Emergency Plumber [City] | At your door in 60 minutes | Emergency Plumber [City], 60-Minute Call-Out | Emergency plumber in [City], at your door in 60 minutes | emergency plumber, [city], 24/7, price | Call now / Book |

**On the page:**
1. **Keyword in the places that carry meaning:** `<title>`, H1, the first ~100 words, one subheading, the CTA area.
   Natural language, no stuffing. Use the ad group's main term and 1–2 close variants.
2. **The ad's promise is visible above the fold.** If Headline 2 says "at your door in 60 minutes", the page says
   it right under the H1, in the same words.
3. **One page per ad group.** A generic homepage serving five themes scores "Average" at best.
4. **Server-readable text** (not only JavaScript-rendered): 200+ words. Swapping text per search with JavaScript
   (`?kw=`) is fine for people, but Google may only see the static text. Make the static H1 match the ad group on its own.
5. **Google's landing page experience factors** (from Google Ads help), each one checkable:
   - *Relevant, useful, original content:* answers the search; specific facts, not filler.
   - *Transparency and trust:* clear what you offer and the price/terms; business name, address/contact, privacy
     policy link; real reviews/case studies; say what happens with form data.
   - *Easy navigation on mobile:* tap targets, no pop-ups covering the CTA, short form.
   - *Speed:* fast mobile load (LCP < 2.5 s; PageSpeed Insights). Remove unused scripts/apps.
6. **Don't block Google's ad crawler:** `robots.txt` must allow `AdsBot-Google` (and `AdsBot-Google-Mobile`).
   A blocked or broken landing page gets ads disapproved ("destination not working/crawlable").
7. **Keep the page and the ad in sync:** when an offer, price or claim changes, change both the same day.

**Measure it:** keyword report → `Landing page exp.` column. "Below average" on a spend-carrying keyword = fix the page
for that ad group first (words, match, speed, trust), then wait 1–2 weeks for the score to update. Track QS per
Tier A keyword in the account file before/after.
