# Google Ads: From 0 to Hero

A ready-to-use operating system for running **Google Search ads for lead gen** (booked calls, appointments, form
leads) and the **landing pages** behind them, written for Claude Code to follow.

Open this folder in Claude Code and Claude becomes a disciplined Google Ads operator. It knows the settings,
structure, tracking, bidding phases, weekly optimisation routine and landing page standards, and it pushes back
when you try to skip a step.

## Install (1 minute)
Paste this into Claude Code:

> Clone https://github.com/cyborg-jeppe/google-ads-0-to-hero into my home folder, then tell me to run
> `cd ~/google-ads-0-to-hero && claude` and start with /gads-onboard.

Or in Terminal: `git clone https://github.com/cyborg-jeppe/google-ads-0-to-hero ~/google-ads-0-to-hero && cd ~/google-ads-0-to-hero && claude`

Updates later: `cd ~/google-ads-0-to-hero && git pull`

## Setup details
1. Open the folder in Claude Code (`cd ~/google-ads-0-to-hero && claude`).
2. Claude reads `CLAUDE.md` automatically. Nothing else to install.
3. Optional: connect Google Ads and Google Search Console data (MCP servers or the APIs). Without them, CSV
   exports work fine; see `data/README.md`. Claude uses Search Console first for keyword research and landing pages.

## Use it: from 0 to hero

| Step | Type this in Claude Code | What happens |
|---|---|---|
| 1 | `/gads-onboard` | Claude interviews you for your numbers (deal value, close rate, show rate) and creates `accounts/<name>/account.md` with your max affordable CPC and cost per booked call |
| 2 | `/gads-audit` | Existing account: drop the exports listed in `data/README.md`, and Claude audits every setting, keyword, ad, page and tracking point, ranked by money wasted. New account: it runs the readiness gate |
| 3a | `/gads-keywords` | Colosseum keyword research: the few buying-intent terms that drive most results, tiered A/B/Never and checked against what you can afford per click |
| 3b | `/gads-build` | Full campaign build sheet: settings, ad groups, keywords, negatives, every headline with its character count, assets |
| 4 | `/gads-landing-page` | Audits your page against the standard and writes the new one, one page per ad group |
| 5 | Build it in Google Ads | Follow the build sheet + `checklists/launch.md`. Make a test conversion |
| 6 | `checklists/daily.md` for the first 30 days | 15 min a day: bids up if budget unspent, +negatives, +keywords |
| 7 | `/gads-weekly` every Monday | Drop this week's exports; Claude runs the Monday checklist and gives one decision per campaign, logged |

**First 30–60 days:** the account collects data (Phase 2). Make no changes between Mondays.

## What's inside
- `playbook/`: the standard, in 15 short files (equations, readiness, settings, keywords, ads, landing pages incl.
  Ad Rank alignment, tracking, bidding phases, rhythm, diagnostics, lessons, Google Ads fundamentals, Colosseum
  keywords, KPIs and metrics, scaling)
- `checklists/`: account audit, launch, daily, Monday, monthly, landing page QA
- `templates/`: build sheet, landing page brief, account file
- `.claude/skills/`: the six slash commands above

## Privacy
`data/` is gitignored, so client exports never get pushed. Keep the repo **private** if `accounts/` holds client names or numbers.
