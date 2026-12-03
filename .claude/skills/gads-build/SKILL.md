---
name: gads-build
description: Produce a complete Google Search campaign build sheet for lead gen (settings, ad groups, phrase+exact keywords, negative lists, pinned RSAs with character counts, assets, final URLs and tracking suffix) from templates/build-sheet.md. Use when launching a new campaign or rebuilding/restructuring one.
---

# Build a campaign

1. Read `accounts/<account>/account.md`. **Gate:** economics filled in and the Phase 0 readiness items in
   `checklists/launch.md` done or listed as open. If not, say so and stop at a draft.
2. Load `playbook/02`, `03`, `04`, `templates/build-sheet.md`.
3. Keyword research: ask for (or use) a Keyword Planner export / existing search terms. Group by **intent**, one ad
   group each, 5–12 keywords, phrase + exact. Drop city/geo duplicates the phrase match already covers.
4. Negatives: build the four shared lists from `playbook/03` adapted to this business and language. Add plurals
   and misspellings.
5. RSAs per ad group:
   - H1 pinned = keyword insertion or the ad group keyword · H2 pinned = the landing page H1 claim
   - 13 more headlines across outcome, proof, offer, who-it's-for, CTA, reputation. **Count characters (≤30)
     and list the count** next to each. Descriptions ≤90 with counts.
   - Every claim traces to "Verified facts" in account.md. Anything not verified → mark `[NEEDS SOURCE]`, don't publish.
6. Assets: sitelinks (to page anchors / booking), callouts, structured snippet, call/location/price where relevant.
7. Settings block: Search only, Partners OFF, Display OFF, Presence, language, schedule, Max clicks + CPC cap from
   account.md, budget ≥10–20 clicks/day at expected CPC, final URL suffix with UTMs, auto-apply OFF.
8. One landing page per ad group: if a page doesn't exist or fails message match → hand off to `gads-landing-page`.
9. Save as `accounts/<account>/build-<YYYY-MM-DD>.md`. Show it to the owner for approval. After building in
   Google Ads, walk `checklists/launch.md` "Within 24 hours". Set Phase 1 → 2 once the test conversion is seen.
