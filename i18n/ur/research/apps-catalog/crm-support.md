# CRM & Support — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 7 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


**Baselines:** **Frappe CRM** (official) — https://github.com/frappe/crm, `bench get-app https://github.com/frappe/crm` — leads/deals, Kanban pipeline, ERPNext invoicing link. **Frappe Helpdesk** (official) — https://github.com/frappe/helpdesk, `bench get-app https://github.com/frappe/helpdesk` (v14/v15/v16) — email tickets, SLAs, assignment rules, customer portal, knowledge base. **How we can use them:** CRM ko ERPNext ke legacy CRM module ki bajaye default sales app banayein, aur Helpdesk ko kisi bhi client ka default desk banayein jis ki support shared inbox par chalti hai (unlimited agents, no per-seat fee).

### WATI Integration — WhatsApp Business API via WATI, for CRM follow-ups
- **What/why:** ERPNext events (new/save/submit/change) par templates ke saath WhatsApp messages bhejta hai — woh channel jo Pakistan/India/Gulf ke clients asal mein parhte hain.
- **Hum isay kaise istemal kar sakte hain:** un sales teams ko offer karein jo leads ko WhatsApp par manually chase karti hain — lead/order events par follow-ups automatically chale jate hain.
- **GitHub:** https://github.com/bhavesh95863/wati_integration — `bench get-app https://github.com/bhavesh95863/wati_integration` (verify in repo README; also on Frappe Cloud Marketplace)

### IndiaMART Integration — IndiaMART enquiries → ERPNext Leads
- **What/why:** IndiaMART enquiries ko automatically ERPNext mein Leads ke tor par le aata hai — spreadsheets se dobara type karne ki zaroorat nahi.
- **Hum isay kaise istemal kar sakte hain:** Indian manufacturers/traders (aur IndiaMART par list karne wale Pakistani exporters) ko offer karein — enquiries khud CRM pipeline mein aa jati hain.
- **GitHub:** no public repo verified — Marketplace only (search "Indiamart ERPNext Integration" on https://cloud.frappe.io/marketplace)

### Mautic Integration — marketing automation (Dokos)
- **What/why:** contacts/leads Mautic ke saath sync hote hain campaigns, lead scoring aur nurture emails ke liye — ERPNext ke basic email tools ki bajaye asal marketing automation.
- **Hum isay kaise istemal kar sakte hain:** un B2B clients ko offer karein jin ki asal sales pipeline hai aur jo campaigns spreadsheet ya kisi alag tool se chalate hain.
- **GitHub:** https://github.com/dokos-io/mautic — `bench get-app https://github.com/dokos-io/mautic`

### GitHub Helpdesk Integration — GitHub issues/PRs ↔ Frappe Helpdesk
- **What/why:** GitHub issues, PRs, comments aur commits ko Helpdesk tickets ke saath link karta hai — helpdesk aur repo ke darmiyan copy-paste nahi.
- **Hum isay kaise istemal kar sakte hain:** NexTash ke apne support flow ke liye use karein aur un software-company clients ko offer karein jo Helpdesk chalate hain.
- **GitHub:** no public repo verified — Marketplace only (https://cloud.frappe.io/marketplace)

### sales_commission_management — mukammal sales-commission engine
- **What/why:** multi-tier commission plans, rules aur slabs; contributor pools jo commission sales persons/partners mein split karte hain; accrual aur collection-based tracking; returns par automatic clawbacks; GL reconciliation ke saath settlements; 15+ reports. 124 test functions; native commissions ko neutralise karta hai taake double-counting na ho. MIT.
- **Hum isay kaise istemal kar sakte hain:** agle sales-heavy client ko native fields se aagay commission chahiye ho to custom build ki bajaye ye propose karein — pehle un ki real commission structure ke saath dev bench par accrual → settlement flow test karein.
- **GitHub:** https://github.com/Manaa-Soft/sales_commission_management — `bench get-app https://github.com/Manaa-Soft/sales_commission_management.git` (author ki expanded features `feature/improvment_commission` branch par hain — propose karne se pehle test karein)

### rfm_erpnext — RFM customer segmentation, churn alerts aur win-back
- **What/why:** har customer ko Recency, Frequency aur Monetary value par score karta hai submitted Sales Invoices se, segments mein rakhta hai (Champions, Loyal Customers, At Risk, Cannot Lose Them) aur result visual workspace aur Customer list/form par dikhata hai. Configurable quantile ya threshold scoring, churn alerts aur win-back follow-ups. MIT.
- **Hum isay kaise istemal kar sakte hain:** kisi real client ke database ki copy par run karein aur "At Risk / Cannot Lose Them" list agle sales review mein le jayein — routine install retention ki conversation ban jati hai.
- **GitHub:** https://github.com/OneBook-ERP/rfm_erpnext — `bench get-app https://github.com/OneBook-ERP/rfm_erpnext --branch develop` (kuch ghante purana, 1 star — pehle real data par segments sanity-check karein)

---

### Deal Room (deal_room) — ERPNext Quotation PDF ki bajaye private sales-room page par
- **What/why:** Frappe/ERPNext v16 ke liye MIT app (CRM zaroori nahi): submitted Quotation customer ke liye personal, passwordless, expire/revoke hone wala link ban jati hai (sirf hash store hota hai); amounts ERPNext se aate hain, aik hi link published revisions par chalta rehta hai, documents/videos quote ke saath hote hain, aur sawal/change requests/acceptance exact version ke saath bandhe rehte hain, seller ko visit tracking milti hai (pehli/wapsi visit, section par takhmini waqt, khule documents).
- **Hum isay kaise istemal kar sakte hain:** trading/manufacturing prospects ko quotation follow-up signal ke saath demo karein — pata chale client ne quote kab kholi aur kya parha; quotation-agent flow ke saath jodta hai (draft, approve, response track). Acceptance recorded declaration hai, e-signature nahi, aur Sales Order nahi banata.
- **GitHub:** https://github.com/logedosoft/deal-room — `bench get-app https://github.com/logedosoft/deal-room --branch version-16` phir `bench --site <site> install-app deal_room`, `bench build --app deal_room` (MIT; bilkul naya 29 Dec 2026, 0 stars, early release; HTTPS zaroori hai, link tokens Nginx logs se bahar rakhein, tracking/privacy mode local law ke mutabiq chunein)
