---
name: gads-keywords
description: Colosseum keyword research for Google Search lead gen, starting from the site's Google Search Console queries. Finds the few buying-intent keywords that drive most results, tiers them A (80 % budget) / B (20 %) / Never, checks each against the affordable CPC, writes halo-research ad angles and the negative lists. Use before a build, when an account has no clear core keywords, or to find new keywords to scale.
---

# Colosseum keywords

1. Read `accounts/<account>/account.md` (max CPC, area, language, what's sold) and `playbook/12-colosseum-keywords.md`.
2. Build the seed list with the owner: their words, customers' words from sales calls, service + buyer modifiers.
3. **Search Console first:** read the site's Search Console data (connected source, or ask for the Performance →
   Queries + Pages CSV exports, last 16 months and last 3 months, saved in `data/<account>/<date>/gsc-*.csv`).
   Mine it per the table in `playbook/12` "Search Console mining": position 5–30 buying-intent queries = Tier A/B
   candidates; informational queries = negatives; pages already ranking = landing page candidates.
   If the site has no Search Console, say so and recommend setting it up (free, 10 min) before relying on guesses.
4. Get data: ask for a Keyword Planner export (searches/month + top-of-page bid low/high) for the seeds in the right
   location and language, plus 90 days of search terms if the account exists. Don't invent volumes or CPCs.
   Missing → ask, or mark "estimate" clearly.
5. Tier every keyword A / B / Never with a one-line reason. 3–10 Tier A terms max.
6. Affordability: for each Tier A term compare the top-of-page high bid with max CPC. Flag the ones you can't afford
   at today's CR and say what CR would make them work (`playbook/00`).
7. Group Tier A into themes → one ad group + one landing page each. Note the H1 each page needs.
8. Negatives: four shared lists (`playbook/03`) + the "Never" tier, with all word forms.
9. Halo research: look up (or ask the owner for) forum/review/sales-call language → hopes, fears, pains,
   objections → 40+ headline angles (true and sourced only).
10. Save `accounts/<account>/keywords-<YYYY-MM-DD>.md`, then hand off to `gads-build` and `gads-landing-page`.
