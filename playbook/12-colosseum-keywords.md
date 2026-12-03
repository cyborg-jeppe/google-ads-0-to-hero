# 12. Keyword research: the Colosseum method

**Idea (from Sabri Suby's Google playbook, adapted to lead gen):** a handful of buying-intent keywords drive most
of the results. Find them, win the top of the page on them, protect them daily, and ignore the long tail until
they're saturated. These keywords are the arena where the money is fought over, hence "Colosseum".

## Step 1: Find the arena (one session)
1. **Seed list:** what would a buyer type the moment they're ready to pay? Service + "near me" / city / "company" /
   "agency" / "consultant" / "price" / "cost" / "best" / "hire". Add the owner's own words and the words customers
   use on sales calls.
2. **Keyword Planner** (Tools → Keyword Planner → Get search volume and forecasts): monthly searches + top-of-page
   bid range (low/high) for each seed, in the right location + language.
3. **Look at the real results page** for the top 5 seeds: who advertises, what they promise, what their landing
   pages look like. Note the gaps (nobody names numbers, nobody offers a guarantee, nobody says who it's for).
4. **Existing account:** pull 90 days of search terms. Converting terms beat any planner estimate.
5. **Google Search Console (always, if the site has it):** the real searches people already use to find this
   site, with impressions, clicks, CTR and position. This is free, market-specific demand data. See "Search Console
   mining" below.

### Search Console mining (do this before Keyword Planner)
Export: Search Console → Performance → Search results → last 16 months (and last 3 months) → **Queries** and
**Pages** tabs → Export (CSV). Or read it directly if this machine has a Search Console connection.

| What you find in the queries | What to do |
|---|---|
| Buying-intent queries with impressions but position 5–30 (page 1 bottom / page 2+) | **Prime Tier A/B candidates.** Real demand the site doesn't win organically. Ads buy the top spot now |
| Buying-intent queries already at position 1–3 with good CTR | Usually lower priority for ads; test later whether paid adds leads or just takes organic clicks |
| Queries with many impressions and a very low CTR | The title/snippet doesn't match the intent. Ad copy angle + landing page H1 test |
| Informational queries ("how to", "what is", "diy", "free") | Not ad keywords. Add to negative lists; good for content/SEO instead |
| Queries mentioning a city/area/service the owner didn't list | New ad groups / geo ideas. Confirm the business serves it before using |
| Brand queries + misspellings | Brand campaign keywords + the own-brand negative list |

**Pages tab:** which page Google already ranks for each query = the page Google sees as relevant. Use it as the
landing page for that theme (or copy its winning words into the ad page), so Ad Rank's landing page relevance starts strong (`05` 5.5).

**Link Search Console to Google Ads** (Google Ads → Tools → Data manager / Linked accounts → Search Console). The
**Paid & organic** report then shows, per query, where you show in ads, organic or both. Use it to find queries
you rank for but don't advertise on, and the reverse.

Search Console shows **impressions, not search volume**, and hides rare queries. Use it to choose and prioritise
keywords; use Keyword Planner for volume and top-of-page bid ranges.

## Step 2: Tier it

| Tier | What | Budget share | Example (B2B) | Example (local) |
|---|---|---|---|---|
| **A: Colosseum** | 3–10 core buying terms, highest volume × intent | **~80 %** | "google ads agency", "ppc agency" | "plumber [city]", "emergency plumber" |
| **B: Supporting** | Buying but narrower: specific service, comparison, problem-aware | ~20 % (only once A is saturated) | "switch ppc agency", "ppc audit" | "boiler repair [city]", "leak repair cost" |
| **Never** | Price hunters, DIY, jobs, learners, wrong audience | Negative lists | "free", "course", "jobs", "how to" | "diy", "apprenticeship", "parts" |

**Affordability check per Tier A keyword:** compare the planner's *top-of-page high bid* with your max CPC from
`00-equations.md`. If the top position costs more than you can afford at today's page CR, it's a page/offer
problem first (see `05`, `13`), not a keyword to drop.

## Step 3: Build it
- One Search campaign for Tier A (`MARKET | Search | Colosseum | Theme`), exact + phrase, **one ad group per Tier-A
  theme**, each with its own message-matched landing page (`05`).
- Tier B in its own campaign later, so it can't eat Tier A's budget.
- Brand in its own campaign (`02`).

## Step 4: Ads that win the click ("halo" research)
Before writing ads, spend 30 minutes where buyers talk: Reddit, forums, review sites, competitor reviews, sales
call notes. List their **hopes, fears, pains and objections** in their own words. Then write 40+ headlines on
those angles (each claim must be true and sourced), and keep the best 15 per ad group (`04`).

## Step 5: Win the top (bidding)
- Phase 2 (`07`): Manual CPC or Max clicks with a cap on Tier A. **Every day the budget isn't spent, raise bids
  10–20 %** until you're showing at the top.
- Target **80–85 % search impression share and a high absolute-top share on Tier A**, but **never above the
  affordable CPC** from `00`. Recalculate it weekly as real CR comes in.
- Only when Tier A is saturated (impression share at target, budget still unspent) → open Tier B.

## Step 6: Bonsai pruning, 15 minutes a day (see `checklists/daily.md`)
- +3–5 new buying-intent keywords from converting/relevant search terms (exact).
- +10–20 negatives from the search terms report (all word forms).
- In the first 2 weeks this daily habit decides whether the account makes money.

## Step 7: Ignore the upsells
No PMax, AI Max, broad match, Display or auto-applied recommendations while you're building the Colosseum. They come
later, if ever (`14-scaling.md`).

## Step 8: Competitor conquest (later)
Only after Tier A is profitable: 5–10 % of Search budget on competitor names, with **one comparison landing page
per competitor** (not your generic page). Never use a competitor's trademark in ad text, and check local
comparative-advertising law before naming competitors on the page.
