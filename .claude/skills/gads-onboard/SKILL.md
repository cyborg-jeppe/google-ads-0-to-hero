---
name: gads-onboard
description: Set up a new Google Ads account in this repo. Interviews the owner for the economics (deal value, close rate, show rate) and verified business facts, computes target CPL and max CPC, and creates accounts/<account>/account.md. Use for a new client, a new ad account, or when account.md is missing.
---

# Onboard an account

1. Ask the account name. Create `accounts/<account>/account.md` from `templates/account-file.md`, plus `accounts/<account>/audits/`.
2. Interview **one question at a time**, waiting for each answer:
   - What do you sell, to whom, in which area/market? What does a client pay in their first year, and what's left after delivery costs?
   - Of booked calls/appointments, how many show up? Of those, how many buy?
   - Of leads, how many book? (Unknown → use 50 % and mark it "assumption".)
   - What is a new client worth to you, and how much would you pay to get one?
   - What happens after someone books (CRM / calendar tool)? Can Google's tag see the booking confirmation page?
   - Is there an existing Google Ads account? Spend, results, who built it?
   - Landing page URL(s)?
3. Compute with `playbook/00-equations.md` and show the working:
   max cost per client → target cost per booked call → target CPL → max CPC at an assumed page CR
   (B2B call page 5–10 %, local booking page 8–15 %; mark as assumption until real data replaces it).
4. **Sanity check:** look up (or ask for) typical CPCs for the core keywords (Keyword Planner). If typical CPC > max
   CPC, say so plainly. The fix is page CR, offer or deal value, not bids. Recommend whether to run Google at all.
5. Fill the "Verified facts" section only with what the owner states or what you read from a live source (note
   source + date). Leave unknowns blank.
6. Set **Phase: 0**. Then point to the next step: existing account → `/gads-audit`; new account → `checklists/launch.md` readiness items, then `/gads-build`.
