# 6. Tracking

**Primary conversion (exactly one, Count = One):** the outcome you'd pay for: *qualified* lead, booked call or
booked appointment. Calls only count if ≥60–120 s. Everything else (scrolls, time on page, CTA clicks, form starts)
= **secondary**, for diagnosis only.

**Option A: thank-you page tag** (booking/form on your own domain): Google Ads tag fires on `/booked`.
Turn on Enhanced Conversions. Link GA4 + Search Console.

**Option B: offline conversion import via GCLID** (booking happens in a third-party iframe or CRM the browser tag
can't see, or you want to optimise for *qualified* / *showed* / *closed*):
1. Auto-tagging ON, so every ad click lands with `?gclid=…`.
2. Landing page / CRM stores the GCLID on the contact (most CRMs capture it as attribution).
3. A small job produces Google's offline-conversion CSV (`Google Click ID, Conversion Name, Conversion Time,
   Conversion Value, Conversion Currency`, with a `Parameters:TimeZone=…` header row) from bookings created in the last
   30 days that carry a GCLID. Guard the URL with a secret token.
4. Google Ads → Conversions → New → Import → "Conversions from clicks". Name it **exactly** as in the CSV,
   mark it Primary, Count = One.
5. Uploads → Schedules → HTTPS → the feed URL, **daily**. Do one manual upload first to check the rows.
6. Google de-duplicates on GCLID + name + time, so overlapping 30-day pulls never double-count.
7. Later: push the same rows through the API in real time, and add `gbraid`/`wbraid` if iOS volume matters.

**Weekly reconciliation:** conversions in Google Ads vs bookings in the CRM with `utm_source=google`. A gap that
moves more than 15 % gets investigated before any optimisation.
