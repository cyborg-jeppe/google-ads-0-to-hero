# 13. KPIs and metrics: the scoreboard

Targets come from **this account's economics** (`00-equations.md`, `accounts/<account>/account.md`), not from
industry averages. Benchmarks from other accounts mislead because CPCs and close rates differ too much by market.

## Level 1: the business KPIs (report these to the owner)

| KPI | Formula | Target comes from | Read |
|---|---|---|---|
| **Cost per client** (north star) | spend ÷ new clients from Google | max cost per client (first-year gross profit ÷ payback target) | Monthly, 30–90 d lag |
| **Cost per booked call / appointment** | spend ÷ bookings from Google | target in account.md | Weekly |
| **Cost per lead (CPL)** | spend ÷ primary conversions | target CPL | Weekly |
| **Revenue / gross profit from Google** | sum of closed deals sourced from Google | — | Monthly |
| **Return on ad spend (lead gen)** | gross profit from Google clients ÷ spend | > 1 within the payback window | Monthly / quarterly |

## Level 2: funnel rates (where it leaks; playbook 09)

| Rate | Formula | Low → look at |
|---|---|---|
| CTR | clicks ÷ impressions | Ad copy, H1 message match, assets, position |
| Landing page CR | conversions ÷ clicks | Page: offer, proof, form, speed (`05`) |
| Lead → booked | bookings ÷ leads | Speed to lead, follow-up, qualifiers |
| Show rate | showed ÷ booked | Confirmation + reminders |
| Close rate | clients ÷ showed | Sales process, lead quality (negatives, "not for") |

## Level 3: account health (Claude watches these weekly)

| Metric | Healthy (starting targets, our convention) | Where |
|---|---|---|
| Quality Score on Tier A keywords | 7+; anything ≤4 gets a fix | Keywords table + QS columns |
| QS components | No "Below average" on spend-carrying keywords | Exp. CTR / Ad relevance / Landing page exp. |
| Search impression share (Tier A) | 80–85 % once affordable | Campaigns table |
| Search lost IS (rank) | Falling over time | Campaigns table |
| Search lost IS (budget) | ~0 while CPL is above target; >10 % while on target = scale signal | Campaigns table |
| Absolute top IS (Tier A) | Rising; lead gen buyers click the top | Campaigns table |
| Wasted spend in search terms | < 10–15 % of spend on irrelevant terms | Search terms (n-grams) |
| Clicks/day per campaign | ≥ 10–20 in Phase 2 | Campaigns table |
| Ads vs CRM conversion gap | within ±15 % | Weekly reconciliation (`06`) |
| Changes per campaign | ≤ 1 per 14 days (+ negatives/keywords) | Change history |

## Reading rules
- **Never judge a day.** Use 2-week blocks and skip the latest week (conversion lag), or 30 d vs previous 30 d.
- **Small numbers lie.** Under ~30 conversions, a single lead swings CPL a lot. Look at clicks, CTR, CPC and QS
  trends, and don't over-read CPL.
- **Brand and non-brand always separately.** Blended numbers hide a losing non-brand campaign.
- **Optimization score and Ad strength are not KPIs.**

## The 5-line owner report (weekly)
Spent · leads · booked calls · cost per booked call vs target · one decision per campaign + next review date.
