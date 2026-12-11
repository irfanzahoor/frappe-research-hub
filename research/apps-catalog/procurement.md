# Procurement — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 1 app in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### ProcuraNest — supplier portal with sealed bidding for ERPNext v16
- **What/why:** a supplier-facing portal (`/supplier`, React built with Doppio) plus sealed bidding on Request for Quotation — set Bid Start, Bid End and Bid Opening, and supplier quotations stay hidden from procurement users until Bid Opening; quantities are fixed to the RFQ (suppliers enter rates only, and can edit a draft until Bid End); Item Tax Templates are honoured in the portal; portal users reach only the portal and the `procuranest.portal_api` methods.
- **How we can use it:** offer it as a fixed-price procurement module to tender-driven clients — government suppliers, construction, pharma, textiles — where sealed bids are the rule and ERPNext has no sealed bidding out of the box; run one full RFQ → bid → opening cycle on a dev bench first and confirm the licence with the author.
- **GitHub:** https://github.com/akshaykrish264/procuranest — `bench get-app https://github.com/akshaykrish264/procuranest` (no licence declared — confirm with the author before client work; brand-new, 0 stars, 1 commit; Frappe/ERPNext v16 — test on a dev bench first)

---
