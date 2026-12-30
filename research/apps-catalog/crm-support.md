# CRM & Support — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 7 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


**Baselines:** **Frappe CRM** (official) — https://github.com/frappe/crm, `bench get-app https://github.com/frappe/crm` — leads/deals, Kanban pipeline, ERPNext invoicing link. **Frappe Helpdesk** (official) — https://github.com/frappe/helpdesk, `bench get-app https://github.com/frappe/helpdesk` (v14/v15/v16) — email tickets, SLAs, assignment rules, customer portal, knowledge base. **How we can use them:** make CRM the default sales app instead of ERPNext's legacy CRM module, and Helpdesk the default desk for any client whose support runs on a shared inbox (unlimited agents, no per-seat fee).

### WATI Integration — WhatsApp Business API via WATI, for CRM follow-ups
- **What/why:** sends WhatsApp messages on ERPNext events (new/save/submit/change) with templates — the channel clients in Pakistan/India/Gulf actually read.
- **How we can use it:** offer it to sales teams that chase leads on WhatsApp manually — follow-ups go out automatically on lead/order events.
- **GitHub:** https://github.com/bhavesh95863/wati_integration — `bench get-app https://github.com/bhavesh95863/wati_integration` (verify in repo README; also on Frappe Cloud Marketplace)

### IndiaMART Integration — IndiaMART enquiries → ERPNext Leads
- **What/why:** pulls IndiaMART enquiries into ERPNext as Leads automatically — no re-typing from spreadsheets.
- **How we can use it:** offer it to Indian manufacturers/traders (and Pakistani exporters listing on IndiaMART) — enquiries land in the CRM pipeline by themselves.
- **GitHub:** no public repo verified — Marketplace only (search "Indiamart ERPNext Integration" on https://cloud.frappe.io/marketplace)

### Mautic Integration — marketing automation (Dokos)
- **What/why:** contacts/leads sync with Mautic for campaigns, lead scoring and nurture emails — real marketing automation instead of ERPNext's basic email tools.
- **How we can use it:** offer it to B2B clients with a real sales pipeline who run campaigns from a spreadsheet or a separate tool.
- **GitHub:** https://github.com/dokos-io/mautic — `bench get-app https://github.com/dokos-io/mautic`

### GitHub Helpdesk Integration — GitHub issues/PRs ↔ Frappe Helpdesk
- **What/why:** links GitHub issues, PRs, comments and commits with Helpdesk tickets — no copy-pasting between helpdesk and repo.
- **How we can use it:** use it for NexTash's own support flow and offer it to software-company clients who run Helpdesk.
- **GitHub:** no public repo verified — Marketplace only (https://cloud.frappe.io/marketplace)

### sales_commission_management — complete sales-commission engine
- **What/why:** multi-tier commission plans, rules and slabs; contributor pools splitting commissions across sales persons/partners; accrual and collection-based tracking; automatic clawbacks on returns; settlements with GL reconciliation; 15+ reports. 124 test functions; neutralises native commissions so nothing is double-counted. MIT.
- **How we can use it:** propose it instead of a custom build the next time a sales-heavy client asks for commissions beyond ERPNext's native fields — test the accrual → settlement flow on a dev bench with their real commission structure first.
- **GitHub:** https://github.com/Manaa-Soft/sales_commission_management — `bench get-app https://github.com/Manaa-Soft/sales_commission_management.git` (author's expanded features are on the `feature/improvment_commission` branch — test before proposing)

### rfm_erpnext — RFM customer segmentation, churn alerts and win-back
- **What/why:** scores every customer on Recency, Frequency and Monetary value from submitted Sales Invoices, places them in segments (Champions, Loyal Customers, At Risk, Cannot Lose Them) and shows the result in a visual workspace and on the Customer list/form. Configurable quantile or threshold scoring, churn alerts and win-back follow-ups. MIT.
- **How we can use it:** run it against a copy of a real client's database and take the "At Risk / Cannot Lose Them" list into the next sales review — it turns a routine install into a retention conversation.
- **GitHub:** https://github.com/OneBook-ERP/rfm_erpnext — `bench get-app https://github.com/OneBook-ERP/rfm_erpnext --branch develop` (hours old, 1 star — sanity-check the segments on real data first)

---

### Deal Room (deal_room) — ERPNext Quotation as a private sales-room page instead of a PDF
- **What/why:** MIT app for Frappe/ERPNext v16 (CRM not required): a submitted Quotation becomes a personal, passwordless, expiring/revocable customer link (only a hash stored); amounts come from ERPNext, one link survives published revisions, documents/videos sit beside the quote, and questions/change requests/acceptance stay tied to the exact version, with seller-side visit tracking (first/return visit, estimated section time, opened documents).
- **How we can use it:** demo quotation follow-up with a signal to trading/manufacturing prospects — know when the client opened the quote and what they read; pairs with a quotation-agent flow (draft, approve, track response). Acceptance is a recorded declaration, not an e-signature, and creates no Sales Order.
- **GitHub:** https://github.com/logedosoft/deal-room — `bench get-app https://github.com/logedosoft/deal-room --branch version-16` then `bench --site <site> install-app deal_room`, `bench build --app deal_room` (MIT; brand-new 29 Dec 2026, 0 stars, early release; HTTPS required, keep link tokens out of Nginx logs, choose tracking/privacy mode for local law)
