# Finance — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 3 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### payment_recovery — customer payment recovery management for ERPNext v16
- **What/why:** overdue customer payments chased inside ERPNext — payment commitments, follow-ups, recovery accounts and payment allocations, so receivables follow-up stops living in spreadsheets.
- **How we can use it:** offer it as a small receivables add-on to accounts-heavy clients — structured payment chasing with a follow-up trail, demoed against their own overdue invoices.
- **GitHub:** https://github.com/defendicon/payment_recovery — `bench get-app https://github.com/defendicon/payment_recovery.git --branch main` (MIT, ERPNext v16; README is minimal — test on a dev bench before proposing)

### assets_addon — Asset Card depreciation report for ERPNext Assets
- **What/why:** adds an Asset Card report (monthly depreciation schedule + summary) to ERPNext Assets, with a button on the submitted Asset form and automatic linking into the Assets workspace; includes an optional demo seed of 5 assets. MIT.
- **How we can use it:** add it to the next asset-heavy demo (manufacturing, fleet, construction) — a small install that answers the recurring per-asset depreciation question.
- **GitHub:** https://github.com/wazen1/assets_addon — `bench get-app https://github.com/wazen1/assets_addon.git --branch N` (README is in Arabic; default branch is literally named `N`)

---

### Green Expense — native-style expense management for ERPNext
- **What/why:** rent, utilities, fuel and bank charges recorded directly in ERPNext v15/v16 — separate Expense Vendor list (not Supplier), Expense Heads auto-linked/created in the Chart of Accounts, monthly budget per head, any-country tax via native templates, duplicate bill warning, auto Journal Entry, approval limit, bill photo, Expense Voucher print and a live workspace; works alongside HRMS claims.
- **How we can use it:** bundle into small-company rollouts to kill the month-end expense spreadsheet — owner gets a live workspace, accounts get native postings.
- **GitHub:** https://github.com/greendigitize/green_expense — `bench get-app https://github.com/greendigitize/green_expense` (MIT; brand-new 13 Dec 2026, 0 stars — test posting/tax/approval on a dev bench first)
