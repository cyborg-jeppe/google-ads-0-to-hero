# 2. Campaign build settings (hard defaults)

| Setting | Value | Why |
|---|---|---|
| Campaign type | Search | Bottom-funnel intent. PMax/Demand Gen come later, if ever |
| Networks | Google Search only. Partners OFF, Display OFF | Partners/Display inflate clicks and kill ROI |
| Location | Target area, **Presence** only | "Presence or interest" leaks spend to people elsewhere |
| Local radius | Tight (e.g. 5 mi / 8 km around the business) | "Near me" searches are geo-gated by the radius |
| Language | Language of the market | |
| Ad schedule | **Local business:** opening hours only. **B2B call booking:** all day | Don't pay for clicks the business can't serve |
| Devices | Local: consider +20 % mobile | "Near me" intent is mobile |
| Bidding (start) | Maximize clicks + max CPC cap (section 6) | No conversion data yet |
| Budget | Enough for **≥10–20 clicks/day** per campaign | Less than that and Google can't learn |
| Brand | Own brand terms in a **separate** campaign + brand as a negative in non-brand | Brand flatters CPL |
| Naming | `MARKET \| Search \| Brand/Non-brand \| Theme` | Readable reports |
| Final URL suffix | `utm_source=google&utm_medium=cpc&utm_campaign={campaign}&utm_term={keyword}` (or a `kw={keyword}` param the page reads) | Attribution + lets the page echo the search |
| Auto-tagging | ON | Needed for GCLID offline imports |
