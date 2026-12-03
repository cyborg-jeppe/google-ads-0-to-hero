---
name: gads-audit
description: Full Google Ads account audit for lead gen. Works through checklists/account-audit.md against the exports in data/<account>/ (or a connected Google Ads source), ranks every problem by monthly money impact, sets the account's phase and writes the report to accounts/<account>/audits/. Use for a new or inherited account, a quarterly review, or "why is this account not working".
---

# Audit an account

1. Read `accounts/<account>/account.md` (run `gads-onboard` first if it's missing; the audit needs the economics).
2. Check `data/<account>/` for the **audit set** in `data/README.md`. List what's missing and ask for it. You can
   start on what's there, but mark the checklist sections without data "NOT CHECKED", never PASS.
3. Load `checklists/account-audit.md`, `playbook/02`, `03`, `06`, `09`, `11`.
4. Work section A (tracking) **first**. If tracking FAILs, say that every performance number below is unreliable.
5. For each item: PASS / FAIL / N/A / NOT CHECKED + evidence (file + row or value).
6. **Quantify the waste** where data allows:
   - Irrelevant search terms: sum the cost of terms matching the negative themes in `playbook/03`.
   - Search Partners / Display spend (if segmented by network).
   - Segments (device/hour/location) with spend and CPL >2× the account average.
   - Keywords with QS ≤4: estimate the CPC premium.
   Mark estimates as estimates.
7. Landing pages: for each final URL run the word-count curl and check message match against the ad group (playbook 05).
8. Set the account's **phase** (playbook 07) and say which gate blocks the next phase.
9. Write `accounts/<account>/audits/<YYYY-MM-DD>-audit.md`:
   - 3-line verdict (phase, biggest leak, what to do first)
   - Top 5 fixes ranked by monthly money impact: problem → evidence → fix → expected effect
   - The full checklist with evidence
10. Update `account.md` (phase + a change-log line "audit done"). Propose the fix order, respecting the
    one-change-per-campaign-per-14-days rule: tracking and settings fixes can go together on day 1; bid and
    structure changes are staged.
11. Nothing goes live without the owner's explicit "go" on the specific change.
