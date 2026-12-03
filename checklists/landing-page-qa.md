# Landing page QA (before ads go live, and after every page change)

- [ ] H1 matches the ad group intent; ad Headline 2 claim appears on the page
- [ ] 200+ words in the server HTML: `curl -s URL | sed 's/<[^>]*>//g' | tr -s ' \n' | wc -w`
- [ ] Mobile: CTA visible without scrolling; loads fast (PageSpeed Insights mobile, LCP < 2.5 s)
- [ ] Booking/form completes on mobile; thank-you page loads and fires the conversion (test it)
- [ ] UTMs and `gclid` survive into the booking/CRM record
- [ ] Prices, hours, address, ratings, review count, results match live sources **today**
- [ ] Proof present: reviews with names, case studies "from X to Y (+Z %)", logos (permission given)
- [ ] Who it's for / not for is stated (B2B)
- [ ] No fake urgency or scarcity; offer terms match the ads exactly
- [ ] Ad-only duplicate pages: `noindex,follow`
- [ ] Consent banner (EU/UK) doesn't block booking or the conversion tag
- [ ] No navigation leaks (header menu, footer links to unrelated pages) on dedicated ad pages
- [ ] Keyword in `<title>`, H1, first ~100 words, one subheading (playbook 05.5 alignment map filled)
- [ ] Transparency: business name, contact/address, privacy policy link, clear offer + terms
- [ ] `robots.txt` allows AdsBot-Google / AdsBot-Google-Mobile
