# Accounts

One folder per ad account: `accounts/<account>/account.md` (copy `templates/account-file.md`) and
`accounts/<account>/audits/` for audit reports.

`account.md` is Claude's memory for that account: phase, economics, verified facts, campaigns and the change
log. Claude reads it before every task and appends to the change log after every decision.
