# Launch checklist (Phase 0 → Phase 1)

## Before building
- [ ] `accounts/<account>/account.md` has economics: deal value, close rate, show rate, target cost per booked call, max CPC
- [ ] Business facts verified from live sources (prices, hours, address, ratings, offer terms)
- [ ] Landing page per ad group live and through `checklists/landing-page-qa.md`
- [ ] Primary conversion action created; test conversion seen in Ads AND in the CRM
- [ ] Advertiser verification + billing details match the legal entity exactly

## Build (one sitting)
- [ ] New Search campaign **without** goal guidance; one primary conversion goal
- [ ] Naming `MARKET | Search | Brand/Non-brand | Theme`
- [ ] Networks: Search Partners OFF, Display OFF
- [ ] Locations + **Presence**; language; ad schedule
- [ ] Bidding: Maximize clicks + CPC cap (= target CPL × expected CR)
- [ ] Budget ≥10–20 clicks/day at the expected CPC
- [ ] Ad groups, keywords (phrase + exact), RSAs from the build sheet; H1/H2 pinned
- [ ] Shared negative lists created and **attached**
- [ ] Assets: sitelinks, callouts, structured snippet, call/location/price where relevant
- [ ] Final URL suffix with UTMs (+ `kw={keyword}` if the page echoes it); auto-tagging ON
- [ ] Auto-apply recommendations OFF

## Within 24 hours of launch
- [ ] Ads approved (no "Disapproved" / "Eligible (limited)" surprises)
- [ ] Campaign is spending; clicks arriving
- [ ] Click an ad's final URL: page loads, UTMs + gclid present, booking works
- [ ] Negative lists attached to every campaign
- [ ] Change log entry: launch date, settings, review date (+14 days)
- [ ] Set `Phase: 2` in account.md
