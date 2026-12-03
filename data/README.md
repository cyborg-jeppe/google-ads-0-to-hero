# Data drop

Put Google Ads exports in `data/<account>/<YYYY-MM-DD>/`. CSV files, any names; Claude reads the headers.
This folder is gitignored: client data never goes to GitHub.

## How to export
In Google Ads, open any table → set the date range → **Download** icon → CSV. Add the columns listed below first
(Columns icon). Segments (device, day, hour) via the **Segment** icon.

## Weekly set (for `/gads-weekly`), date range: last 28 days
| File | Table | Must-have columns |
|---|---|---|
| campaigns.csv | Campaigns | Campaign, Status, Bid strategy, Budget, Impr., Clicks, CTR, Avg. CPC, Cost, Conversions, Conv. rate, Cost/conv., Search impr. share, Search lost IS (budget), Search lost IS (rank) |
| search-terms.csv | Search terms | Search term, Match type, Added/Excluded, Campaign, Ad group, Keyword, Clicks, Cost, Conversions |
| keywords.csv | Keywords | Keyword, Match type, Campaign, Ad group, Status, Clicks, Cost, Conversions, Quality Score, Exp. CTR, Ad relevance, Landing page exp. |
| crm-leads.csv | From your CRM | Date, source/UTM, status (booked / showed / qualified / closed), value. Even a hand-typed count works |

## Keyword set (for `/gads-keywords`)
| File | Source | Notes |
|---|---|---|
| gsc-queries-16m.csv / gsc-queries-3m.csv | Search Console → Performance → Search results → Queries → Export | Last 16 months and last 3 months; right country filter if the site serves several |
| gsc-pages.csv | Same report → Pages tab → Export | Which pages already rank |
| keyword-planner.csv | Google Ads → Keyword Planner → Get search volume and forecasts → Download | Right location + language |
| search-terms-90d.csv | Google Ads search terms, last 90 days | Existing accounts only |

## Audit set (for `/gads-audit`): the weekly set over the **last 90 days**, plus:
| File | Table |
|---|---|
| ads.csv | Ads (RSAs): headlines, descriptions, final URL, status, policy status |
| assets.csv | Assets: type, text, level, status |
| conversions.csv | Goals → Conversions → Summary: action, category, primary/secondary, count, source |
| change-history.csv | Tools → Change history, last 60–90 days |
| segments-device.csv / -hour.csv / -day.csv / -location.csv | Campaigns table segmented by device / hour of day / day of week; Locations report |
| negatives.csv | Shared negative keyword lists + campaign negatives |
| settings.txt | Screenshot text or notes: networks, location option (Presence?), language, schedule, auto-apply status |

**Faster alternative:** Google Ads Editor → download the account → File → Export → whole account (CSV). That covers
settings, keywords, ads, assets and negatives in one go; add search terms + change history from the UI.

**Connected data:** if this machine has a Google Ads MCP server or API access, Claude reads directly and you can
skip the exports. Claude still saves a snapshot here so decisions are reproducible.
