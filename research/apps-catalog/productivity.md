# Productivity — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 17 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### Frappe Learning — LMS / academy inside Frappe (official Frappe)
- **What/why:** courses, lessons and quizzes inside the ERP — for training staff and clients.
- **How we can use it:** build the client training academy on it — onboarding courses for new users, with progress tracked. Also use it for NexTash's own onboarding.
- **GitHub:** https://github.com/frappe/learning — `bench get-app https://github.com/frappe/learning` (verify exact bench command in the repo README)

### Frappe Insights — BI dashboards (official Frappe)
- **What/why:** the official BI tool for Frappe/ERPNext — dashboards on live data, self-service for managers.
- **How we can use it:** sell an Insights dashboard package as the phase-2 sale after every go-live — sales, stock and finance dashboards, no more Excel exports. Note: v3.50 (Nov 2026) removed v2 — migrate v2 dashboards before upgrading.
- **GitHub:** https://github.com/frappe/insights — `bench get-app https://github.com/frappe/insights` (free MIT)

### Frappe Drive — file management + Google Docs clone (official Frappe)
- **What/why:** file storage and collaborative docs inside Frappe — a Google Drive/Docs replacement in the same system.
- **How we can use it:** offer it to clients paying for Google Workspace/SharePoint just for shared files — it keeps documents inside the ERP.
- **GitHub:** https://github.com/frappe/drive — `bench get-app https://github.com/frappe/drive`

### Frappe Gameplan — project management inside Frappe (official Frappe)
- **What/why:** project planning and tracking inside Frappe — for clients who run projects in a separate tool.
- **How we can use it:** offer it to service/project clients as a replacement for their separate project tool — one system instead of two.
- **GitHub:** https://github.com/frappe/gameplan — `bench get-app https://github.com/frappe/gameplan`

### Frappe Wiki — wiki / knowledge base (official Frappe)
- **What/why:** a wiki inside Frappe — documentation and SOPs where the team already works.
- **How we can use it:** build the client's SOP library on it during implementation — it becomes part of the handover and reduces support calls.
- **GitHub:** https://github.com/frappe/wiki — `bench get-app https://github.com/frappe/wiki`

### Frappe Email Flow — visual email automation builder
- **What/why:** visual builder for email flows — welcome sequences, reminders, follow-ups — without writing server scripts.
- **How we can use it:** offer it to sales/service clients who send the same emails manually every day — it automates the repetitive follow-ups.
- **GitHub:** https://github.com/Alex-Yablonsky/frappe-email-flow — `bench get-app https://github.com/Alex-Yablonsky/frappe-email-flow`

### Frappe Builder — no-code website & page builder (official Frappe)
- **What/why:** build marketing pages and customer portals visually — frappe.io itself is built with it; AI assistant "Bob" in the editor (Nov 2026); MIT licence from v1.31.0.
- **How we can use it:** deliver client marketing pages and portals as a fixed-price add-on to any implementation — no separate website project.
- **GitHub:** https://github.com/frappe/builder — `bench get-app https://github.com/frappe/builder`

### Frappe Cloud 2.0 — hosting rebuild (Pilot / Atlas / Central)
- **What/why:** the new Frappe Cloud — VMs with root/SSH, one-click apps, Object Storage, LLMs; public beta 24 Nov 2026, target Jan 2027; Bench archived.
- **How we can use it:** move hosting-migration clients to Cloud 2.0 VMs when it goes live — isolated VMs answer downtime complaints. Offer "Bench to Cloud 2.0" migration as a service.
- **GitHub:** no repo — Frappe Cloud product, https://discuss.frappe.io/t/frappe-cloud-2-0-is-in-public-beta/165969

### contract_management — Contract Lifecycle Management for ERPNext
- **What/why:** contracts with a counterparty portal API, built with CI (install + unit tests on every push) and Frappe Semgrep linting.
- **How we can use it:** offer it to clients who still track supplier and customer contracts in spreadsheets — the counterparty portal lets the other side see their contract without email chains.
- **GitHub:** https://github.com/susan2610/contract_management — `bench get-app https://github.com/susan2610/contract_management --branch develop` (MIT)

### lily-productivity — ERPNext enhancement suite: toolbar, themes, direct payment vouchers
- **What/why:** a universal toolbar with 37 context-sensitive functions, a Theme Manager with 10 presets, and a Direct Payment Voucher for cash/bank/cheque expense payments that posts native Journal Entries with duplicate protection. MIT, tested on v16.61.0.
- **How we can use it:** try the Direct Payment Voucher on the dev bench for small cash expenses — one-screen expense payments with native accounting; if it holds up, add it to the standard site setup for accounts-heavy clients.
- **GitHub:** https://github.com/Nuwankcs/lily-productivity — `bench get-app https://github.com/Nuwankcs/lily-productivity.git` (MIT; brand-new, 0 stars — test on a dev bench first; Direct Payment Voucher is company-currency only, no foreign currency, does not settle invoices)

### Benchpress Scheduler — self-hosted booking links on your own Frappe site (Frappe v16)
- **What/why:** booking and scheduling for Frappe v16 — booking links, team round robin, Google Meet and Zoho integrations, embeds on any page, and reports. Vue + Reka UI frontend, wiki user guide.
- **How we can use it:** put booking links for intro calls and support slots on NexTash's own Frappe site instead of an external scheduler; then offer the same setup to clinics, consultants and training clients who take appointments.
- **GitHub:** https://github.com/Venkateshvenki404224/benchpress_scheduler — `bench get-app https://github.com/Venkateshvenki404224/benchpress_scheduler` (MIT; brand-new, 0 stars — test on a dev bench first; Frappe v16 only)

### Project From Sales Order — templated projects on submit
- **What/why:** creates the project for a submitted Sales Order from its Project Template, so the project starts with its tasks — ERPNext's built-in Create → Project leaves the template empty and a template set later never creates tasks. Never blocks an order (creation is queued after commit), idempotent, runs as Administrator.
- **How we can use it:** offer it to project-based clients (engineering, services, construction) — the Sales Order → Project handover becomes automatic; demo it on a bench with a real project template and show the order-to-project flow end to end.
- **GitHub:** https://github.com/openso-de/project-from-sales-order — `bench get-app https://git.openso.de/openso/project-from-sales-order` (MIT; canonical repo is git.openso.de, GitHub is its mirror — the app installs switched off until enabled in settings; ERPNext v15, v16 and v17)

### My Alerts — every bell notification as a real-time popup, plus desktop notifications
- **What/why:** every ERPNext bell notification (Alert, Assignment, Mention, Share, Energy Point) as a bottom-right popup in real time, plus a desktop notification when the browser is minimised; clicking opens the document.
- **How we can use it:** install it on the NexTash bench and any client site where "I didn't see the assignment" is a recurring complaint — a five-minute install with an immediate, visible difference.
- **GitHub:** https://github.com/SarveshLahare/my_alerts — `bench get-app https://github.com/SarveshLahare/my_alerts` (MIT; brand-new, 0 stars — test on a dev bench first; run `bench build --app my_alerts` and `bench restart` after install)

### Package Desk — security-guard package desk: receive, search and collect parcels, WhatsApp notices
- **What/why:** a Frappe 15 app for the security-guard package desk — receive packages, search for them ("Where is it?"), collect them with a native signature and photo, and notify residents over WhatsApp via WAHA; roles for Security Guard, Package Desk Manager and System Manager, background sends with retries.
- **How we can use it:** offer it to housing societies, offices and hospitals that still log parcels in a paper register — the guard desk goes digital and residents get a WhatsApp notice the moment their parcel arrives; adapt the phone format from Malaysia (60) to Pakistan (92) first.
- **GitHub:** https://github.com/hisham733/package_desk — `bench get-app https://github.com/hisham733/package_desk --branch develop` (MIT; brand-new, 0 stars — test on a dev bench first; Frappe 15 only; needs a WAHA WhatsApp gateway running)

### Floating Raven — floating Raven chat drawer on any Desk page
- **What/why:** a small v16 app that brings back the Frappe Chat launcher — a floating drawer for the Raven account you already use, with direct messages and instant clickable notifications from any Desk page even when the drawer is closed (Alt+R to open).
- **How we can use it:** bundle it into every Raven rollout — teams answer a coworker mid-form without losing their place; demo the Alt+R drawer in the walkthrough.
- **GitHub:** https://github.com/Amankumar022001/Floating_Raven — `bench get-app https://github.com/Amankumar022001/Floating_Raven` then `bench --site your-site install-app raven_chat` (MIT; brand-new, 2 stars — test on a dev bench first; needs Raven installed)

---

### Approval Matrix — amount-based, multi-level approvals for ERPNext
- **What/why:** approval rules by amount, company and department for any submittable document; submit blocked until required levels approve, approvals break if the document changes afterwards, separation of duties, dated stand-ins for leave, reminders, audit trail, Pending Approvals report, English + Arabic RTL.
- **How we can use it:** standard answer to "PO above X needs manager, above Y needs finance" — rules a finance manager can edit instead of a Workflow state maze; demo with its built-in sample data.
- **GitHub:** https://github.com/Mernakhalil/approval_matrix — `bench get-app https://github.com/Mernakhalil/approval_matrix` (MIT; brand-new 15 Dec 2026, 0 stars, Frappe/ERPNext v16 — pilot on one document type first, it blocks submit)

### Raven Desktop — native Mac/Windows chat client for Raven workspaces
- **What/why:** MIT Electron client (v0.8.0, created 30 Dec 2026) for Raven team chat — channels, DMs, threads, voice notes, ERP document cards, desktop notifications with Do Not Disturb, offline recent chats, 17 themes; networking in the main process so the session cookie never reaches the UI.
- **How we can use it:** answer the "chat inside ERP won't be checked" objection when pitching Raven to a client — desktop notifications make it a real team chat instead of WhatsApp groups. Build from source and trial on a test workspace first.
- **GitHub:** https://github.com/syedhaseeb16/raven-desktop — no bench install, desktop download or `git clone https://github.com/syedhaseeb16/raven-desktop.git` and build (installers unsigned via Google Drive — never use with production passwords; site needs Raven installed)
