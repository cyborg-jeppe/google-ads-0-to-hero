# Account audit checklist

Run it top to bottom. For each line: **PASS / FAIL / N/A** + evidence (which export, which row). Rank the FAILs by
estimated monthly money impact. Report the top 5 fixes first, the rest after.

## A. Tracking (audit first: if tracking is wrong, nothing else can be judged)
- [ ] Exactly ONE primary conversion action, and it's a qualified lead / booking (not page views, clicks, scrolls)
- [ ] Count = One for leads
- [ ] Conversions in Ads vs leads/bookings in CRM from Google (last 30 d) within ±15 %
- [ ] Test conversion recorded in the last 30 days, or recent real conversions visible
- [ ] Auto-tagging ON; GCLID captured in the CRM if bookings happen in an iframe/CRM
- [ ] Offline import / Enhanced conversions for leads set up if the booking can't be tagged on the page
- [ ] No duplicate firing (two actions counting the same lead)
- [ ] GA4 linked; GA4 conversions imported as **secondary** only

## B. Account + campaign settings
- [ ] Auto-apply recommendations OFF
- [ ] Search Partners OFF on every Search campaign
- [ ] Display expansion OFF on every Search campaign
- [ ] Location option = Presence (not "Presence or interest")
- [ ] Locations match the area the business actually serves; excluded areas set
- [ ] Language correct
- [ ] Ad schedule matches when leads can be handled (local: opening hours)
- [ ] Brand and non-brand in separate campaigns; own brand negative in non-brand
- [ ] Bid strategy fits the phase (playbook 07): no smart bidding below 15 conv/30 d
- [ ] Budget gives ≥10–20 clicks/day per campaign; no campaign starved by too many splits
- [ ] No PMax / Display / Demand Gen running before the Search gates pass

## C. Keywords + search terms
- [ ] Match types: phrase + exact only (unless Phase 3+ with broad next to smart bidding)
- [ ] Each ad group = one intent, 5–12 keywords
- [ ] Search terms last 30–90 d: % of spend on irrelevant terms (jobs, courses, DIY, wrong audience, wrong area). Estimate the wasted money
- [ ] Shared negative lists exist (Universal, Wrong audience, Own brand, Competitors) and are attached to every campaign
- [ ] No negative blocks a converting term (check negatives against converting search terms)
- [ ] Terms with high clicks and 0 conversions flagged
- [ ] Converting search terms not yet keywords → add as exact
- [ ] Search Console linked to Google Ads; Paid & organic report checked: buying queries with organic position
      5–30 that ads don't cover yet
- [ ] Quality Score per keyword: count of keywords with QS ≤4; which component is Below average

## D. Ads + assets
- [ ] Each ad group has 1–2 RSAs with 10–15 headlines and 4 descriptions
- [ ] Headline 1 carries the search's words; Headline 2 = the landing page H1 claim
- [ ] Ads say who it's for, a real offer, specific proof, a clear CTA
- [ ] No unsourced claims: prices, ratings, results match live sources
- [ ] Disapproved or limited ads: none
- [ ] Assets: ≥4 sitelinks, ≥4 callouts, structured snippet, call (if calls are wanted), location (local), price (if public)

## E. Landing pages
- [ ] One page per ad group; H1 matches the ad group intent (message match)
- [ ] 200+ words in server HTML (`curl -s URL | sed 's/<[^>]*>//g' | wc -w`)
- [ ] Mobile: loads fast, CTA above the fold, booking completes in few taps
- [ ] Proof on page: reviews / case studies / logos, sourced
- [ ] Form asks 2–3 qualifying questions; thank-you page fires the conversion
- [ ] Ad-only duplicate pages set to noindex

## F. Performance read (last 30 d vs previous 30 d, latest week excluded)
- [ ] Per campaign: spend, clicks, CTR, avg CPC, conversions, CR, CPL, cost per booked call vs target (playbook 00)
- [ ] Lost IS budget vs lost IS rank. Which is the real constraint?
- [ ] Device, hour-of-day, day-of-week, location: any segment far worse than average with meaningful spend?
- [ ] Change history last 60 d: frequent changes (14-day rule broken)? Google-applied changes?

## Output
`accounts/<account>/audits/<YYYY-MM-DD>-audit.md`: summary (phase, verdict in 3 lines) → top 5 fixes with estimated
monthly impact → full checklist with evidence → set the account's phase.
