---
name: gads-weekly
description: Weekly (Monday) Google Ads optimisation for lead gen. Reads this week's exports in data/<account>/, runs checklists/monday.md, checks the phase gate, makes exactly one logged decision per campaign and reports to the owner in 5 lines. Say "monthly" to also run checklists/monthly.md. Use every Monday or whenever the owner asks how the ads are doing.
---

# Weekly optimisation

1. Read `accounts/<account>/account.md`: phase, targets, change log (what changed <14 days ago = hands off).
2. Find the newest `data/<account>/<date>/` folder with the **weekly set** (`data/README.md`). Missing files → ask
   for exactly those. Never fill gaps with guesses.
3. Load `checklists/monday.md`, `playbook/07`, `08`, `09` (+ `checklists/monthly.md` if "monthly").
4. **Tracking first:** Ads conversions vs CRM leads from Google. Gap moved >15 % → stop; diagnose tracking (playbook 06)
   before any other decision.
5. Compute per campaign: spend, clicks/day, CTR, CPC, conversions, CR, CPL, cost per booked call vs target.
   Compare 2-week blocks, skipping the latest week for lagging conversions.
6. Search terms: list proposed negatives (with the cost they wasted) and proposed new exact keywords (with their
   conversions). These are housekeeping and allowed weekly, even inside the 14-day window.
7. Phase gate (playbook 07): has the campaign earned the next phase? Say PASS/FAIL with the number.
8. **One decision per campaign**, using the diagnostic tree (playbook 09). Format:
   `Phase N · playbook 0X § · gate PASS/FAIL → decision → why (equation) → expected effect → review date`.
   "No change, waiting until <date>" is a valid and often correct decision.
9. Show the proposed changes (old → new) and wait for "go". After the owner applies them, append each to the change
   log in account.md.
10. Report to the owner in the 5-line format at the bottom of `checklists/monday.md`, in business words.
