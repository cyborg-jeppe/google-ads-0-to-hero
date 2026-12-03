# 11. Google Ads fundamentals (how the machine works)

Reference for concept questions. When the owner asks "why", answer from here plus the account's data.

## Account structure
```
Manager account (MCC, optional) → Ad account → Campaign → Ad group → Keywords + Ads
```
- **Campaign** holds: budget, bid strategy, networks, locations, language, ad schedule, campaign-level negatives, assets.
- **Ad group** holds: one keyword theme, its ads (RSAs) and its final URL.
- **Assets** (sitelinks, callouts, snippets, call, location, price, image) can sit at account, campaign or ad group level.

## The auction
- Every search runs an auction among eligible ads. Your position depends on **Ad Rank**: your bid, the quality of
  your ad and landing page (expected CTR, relevance, landing page experience), the expected impact of your assets,
  and the search context (device, location, time).
- You usually pay **less than your max CPC**: roughly what's needed to keep your position.
- Higher quality = same position for a lower CPC. That's why landing pages and message match lower your costs.

## Quality Score (keyword level, 1–10)
- A **diagnostic**, not an auction input as such. It has three components, each rated Above average / Average / Below average:
  1. **Expected CTR**: will people click this ad for this search? Fix: keyword in Headline 1, sharper offer, assets.
  2. **Ad relevance**: does the ad match the search's meaning? Fix: tighter ad groups (one intent), keyword in copy.
  3. **Landing page experience**: is the page relevant, useful, fast and readable? Fix: playbook 05 (message match,
     200+ server-readable words, mobile speed).
- Add the columns `Quality Score`, `Exp. CTR`, `Ad relevance`, `Landing page exp.` to the keyword report.

## Match types
| Type | Syntax | Matches |
|---|---|---|
| Exact | `[barber london]` | Searches with the same meaning (close variants included) |
| Phrase | `"barber london"` | Searches that include the meaning of the phrase |
| Broad | `barber london` | Related searches. Only next to smart bidding with enough conversion data |

**Negative keywords don't expand to close variants.** Add plurals and misspellings yourself.

## Search terms vs keywords
- **Keyword** = what you bid on. **Search term** = what the person actually typed.
- The Search terms report shows which searches triggered your ads. Some low-volume terms are hidden for privacy.
- The weekly job: harvest bad terms as negatives and good converting terms as new exact keywords.

## Impression share (why you're not showing)
| Metric | Meaning | Fix |
|---|---|---|
| Search impression share | % of eligible impressions you got | — |
| Search lost IS (budget) | Missed because the budget ran out | More budget **only if** CPL is on target |
| Search lost IS (rank) | Missed because Ad Rank was too low | Quality (ad/page) or CPC cap, not budget |
| Search top / abs. top IS | How often you were above the organic results / first | Matters for lead gen; low = rank problem |

## Conversions
- **Primary** actions are what bidding optimises toward and what shows in the "Conversions" column. **Secondary**
  actions only appear in "All conv." For lead gen there should be exactly one primary: the qualified lead or booking.
- **Count:** "One" for leads (one lead per click). "Every" is for purchases.
- **Conversion lag:** leads and offline imports arrive days after the click. Never judge the last few days. Judge
  2-week blocks and skip the most recent week.
- **Attribution:** data-driven by default. Leave it unless there's a reason.
- **Offline conversion import (GCLID)** and **Enhanced conversions for leads** let you send CRM outcomes (booked,
  showed, qualified, closed) back to Google so it bids for real customers, not just form fills.

## Bid strategies (lead gen)
| Strategy | When |
|---|---|
| Maximize clicks + max CPC cap | Launch / Phase 2, no conversion data yet |
| Manual CPC | Alternative for Phase 2 when you want keyword-level control |
| Maximize conversions | Phase 3, after 15–30 primary conversions in 30 days |
| Maximize conversions + Target CPA | After 2–4 stable weeks; set the target at the matured actual CPA |

- After a strategy change, a campaign shows **"Learning"**. Don't edit it during learning.
- **Target too tight = the campaign stops spending. Too loose = it spends on weak leads.** Move targets 10–20 % at a time.

## Recommendations and auto-apply
- **Optimization score** measures how many of Google's suggestions you've accepted, not your performance.
- Many recommendations raise spend (broad match, higher budgets, PMax, Display). Review each against the playbook.
- **Auto-apply OFF** (Recommendations → Auto-apply). Check it monthly.

## Ad strength
- A guide to how varied your RSA assets are, not a performance metric. "Good" is enough. Pinning lowers it, but
  pinning H1/H2 for message match is a deliberate trade.

## Where things live in the UI
- **Change history:** Tools → Change history. The first place to look when performance shifts.
- **Search terms:** Insights and reports → Search terms (or Keywords → Search terms).
- **Conversions setup:** Goals → Conversions → Summary.
- **Auto-apply:** Recommendations → Auto-apply.
- **Segments** (device, day, hour, location): the Segment icon above any table. **Download** icon = CSV export.
- Menu labels move from time to time. If a path doesn't match, search the UI for the item name.

## Lead-gen specifics
- Ask for what you'd pay for. Optimising to "form submitted" teaches Google to find form fillers, not customers.
- Lead quality is a feedback loop: listen to calls, read form answers, import outcomes, add negatives, and say who
  it's **not** for in ads and on the page.
- Speed to lead decides close rate as much as the ad does. Answer within 5 minutes, automated first touch.
- PMax and Demand Gen for lead gen bring more volume of lower quality. Only after 30–50 good conversions a month,
  and only with offline-imported qualified outcomes as the goal.
