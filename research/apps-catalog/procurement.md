# Procurement — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 2 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### ProcuraNest — supplier portal with sealed bidding for ERPNext v16
- **What/why:** a supplier-facing portal (`/supplier`, React built with Doppio) plus sealed bidding on Request for Quotation — set Bid Start, Bid End and Bid Opening, and supplier quotations stay hidden from procurement users until Bid Opening; quantities are fixed to the RFQ (suppliers enter rates only, and can edit a draft until Bid End); Item Tax Templates are honoured in the portal; portal users reach only the portal and the `procuranest.portal_api` methods.
- **How we can use it:** offer it as a fixed-price procurement module to tender-driven clients — government suppliers, construction, pharma, textiles — where sealed bids are the rule and ERPNext has no sealed bidding out of the box; run one full RFQ → bid → opening cycle on a dev bench first and confirm the licence with the author.
- **GitHub:** https://github.com/akshaykrish264/procuranest — `bench get-app https://github.com/akshaykrish264/procuranest` (no licence declared — confirm with the author before client work; brand-new, 0 stars, 1 commit; Frappe/ERPNext v16 — test on a dev bench first)

---

### ProcureAwesome — one fast purchasing screen for ERPNext v16, Pakistan retail tax columns
- **What/why:** Purchase Order, Purchase Receipt and Purchase Invoice on one keyboard-driven screen over normal ERPNext documents (Vue.js, GPL-3.0, announced 28 Dec 2026, tested on ERPNext 16.64): barcode/Enter entry, Procurement Profile for users/companies/warehouses/item groups, per-row trade discount, GST, advance tax and special discount following retail practice in Pakistan, last purchase/vendor rates, stock and gross profit while entering, optional sale/MRP price-list update on submit.
- **How we can use it:** demo it to Lahore super-store/trading clients whose buyers enter long supplier bills daily — trial on a v16 test site with one real anonymised bill and compare time/totals against the standard Purchase Invoice form before pitching.
- **GitHub:** https://github.com/ggraza/procureawesome — `bench get-app https://github.com/ggraza/procureawesome --branch version-16` (early release, brand-new repo, 0 stars; no purchase returns/batch/serial/landed costs yet, bypasses Pricing Rule/Item Tax Template — test site first)
