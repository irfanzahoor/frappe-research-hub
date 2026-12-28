# Developer tools — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 20 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### Print Designer — drag-and-drop print format designer (frappe v14/v15 only)
- **What/why:** visual print format builder — no HTML/Jinja coding for invoices and reports.
- **How we can use it:** use it to design invoice/quotation formats quickly on v14/v15 clients. For v16, use the built-in print format designer (v16.50+) instead — Print Designer's v16 compatibility is unconfirmed, verify on staging first.
- **GitHub:** https://github.com/frappe/print_designer — `bench get-app https://github.com/frappe/print_designer`

### Bench Companion — VS Code extension for bench
- **What/why:** manages bench sites and development from VS Code — less terminal work for the team.
- **How we can use it:** install it for every NexTash developer — it standardises how the team works with bench sites.
- **GitHub:** https://github.com/vineetjacob/bench-companion — VS Code extension, not a bench app.

### Frappe VS Code — Frappe extension for VS Code (official Frappe)
- **What/why:** official VS Code tooling for Frappe development.
- **How we can use it:** standardise the team's editor setup on it — every developer works the same way.
- **GitHub:** https://github.com/frappe/vscode — VS Code extension, not a bench app.

### Frappe S3 Attachment — store attachments on S3
- **What/why:** moves attachments to S3, saving local disk and keeping backups clean.
- **How we can use it:** use it for clients with heavy attachments (photos, PDFs) — it keeps their servers lean and is a standard part of our hosting setup.
- **GitHub:** https://github.com/frappe/s3-attachment — `bench get-app https://github.com/frappe/s3-attachment`

### ERPNext Excel — Excel as a low-code layer
- **What/why:** lets users manage and analyse data in Excel while ERPNext stays the source of truth.
- **How we can use it:** offer it to finance teams that live in Excel — they keep their workflow, we keep the data in ERPNext.
- **GitHub:** https://github.com/frankmoney/erpnext_excel — `bench get-app https://github.com/frankmoney/erpnext_excel`

### ERPNext Import Tool — import via Excel + S3 (paid)
- **What/why:** a guided import tool for bulk data migration — for teams that struggle with the built-in Data Import.
- **How we can use it:** use it on migrations where the client's data is messy spreadsheets — it pays for itself in one go-live.
- **GitHub:** no public repo verified — Marketplace only (search "ERPNext Import Tool" on https://cloud.frappe.io/marketplace)

### Frappe Manager — local Docker-based Frappe development
- **What/why:** Docker-based local development without a full bench install — quicker onboarding for new developers.
- **How we can use it:** use it to onboard new NexTash developers fast — a working local site in minutes instead of a bench setup day.
- **GitHub:** https://github.com/rtcamp/Frappe-Manager — not a bench app; local development tool.

### ERPNext Admin Tools — bulk delete + cache controls for admins
- **What/why:** admin utilities (bulk delete, cache clearing) for support work.
- **How we can use it:** use it internally on client support calls — bulk cleanup without custom scripts.
- **GitHub:** https://github.com/brianlam38/erpnext-admin-tools — `bench get-app https://github.com/brianlam38/erpnext-admin-tools`

### frappe_swagger_ui — interactive Swagger UI for your Frappe site's APIs
- **What/why:** scans the site's whitelisted API methods and serves interactive Swagger UI docs — try endpoints, see request/response shapes, share API docs with anyone integrating against the site.
- **How we can use it:** put it on every client project with a mobile app, website or third-party integration — "what APIs does the site expose?" gets a live browsable answer instead of a stale document.
- **GitHub:** https://github.com/jaihindkushwah/frappe_swagger_ui — `bench get-app https://github.com/jaihindkushwah/frappe_swagger_ui.git` (MIT, Frappe v15/v16)

### launch_check — read-only go-live readiness checks for ERPNext v16
- **What/why:** a Launch Readiness report that checks opening balances, company defaults, stock valuation, duplicate masters and draft documents before a site posts real transactions — each check Pass, Warning or Blocker. Read-only, it changes nothing. MIT.
- **How we can use it:** run it on every client site the day before go-live and fix the Blockers first — make it a standard step in the NexTash go-live checklist.
- **GitHub:** https://github.com/s1dharthpv/launch_check — `bench get-app https://github.com/s1dharthpv/launch_check --branch develop` (MIT; brand-new, 0 stars — tested only on a small demo company with the Indian chart of accounts; reports ignore per-user company permissions)

### frappe-web-form-recaptcha — Google reCAPTCHA v2 on public Frappe Web Forms
- **What/why:** Google reCAPTCHA v2 (checkbox) on every public Web Form, including ones created later — no per-form setup. The token is verified with Google before anything is saved; a missing, invalid or reused token, a wrong hostname or an unreachable Google refuses the form. MIT, Frappe v16.
- **How we can use it:** put it on the demo site and every client site with a public lead form — a five-minute install that stops form spam.
- **GitHub:** https://github.com/team-obi-wan/frappe-web-form-recaptcha — `bench get-app https://github.com/team-obi-wan/frappe-web-form-recaptcha` (needs a Google reCAPTCHA site key + secret in site config; without both keys the app does nothing)

### closeout — pre-close checklist before you post a Period Closing Voucher
- **What/why:** a read-only "Close Readiness" report for one company and fiscal year: GL balanced to year end, no drafts, bank reconciled, no unallocated payments, earlier years closed, no pending/failed repost jobs, Stock Closing Entry done, depreciation booked, FX balances vs the year-end rate. It reads the ledger and posts nothing.
- **How we can use it:** sell a year-end close service — run Closeout, fix what it flags, then post the Period Closing Voucher; a small repeatable job for every client with a December year end.
- **GitHub:** https://github.com/s1dharthpv/closeout — `bench get-app https://github.com/s1dharthpv/closeout --branch develop` (MIT; announced on the forum 7 Dec 2026; depreciation check flags rows booked with your own journal entries; FX uses only the site's Currency Exchange records; tested on a small demo company only)

### StageSafe — one command that makes a restored production backup safe to stage on
- **What/why:** `bench sanitize` disables outbound integrations, locks outgoing mail, removes stored secrets, resets passwords and masks personal data (users, contacts, addresses, employees, party and transaction doctypes) — with `--dry-run` first and a `sanitize-protect` guard for production. Frappe v15/v16, MariaDB only.
- **How we can use it:** install it on the NexTash bench and run it on the next client restore — "your staging site can never email a real customer" is a trust point in every proposal; always `--dry-run` first, since large sites are untested.
- **GitHub:** https://github.com/s1dharthpv/stagesafe — `bench get-app https://github.com/s1dharthpv/stagesafe` (MIT; announced on the Forum 9 Dec 2026; also on the Frappe Cloud Marketplace; `User.name` and document names are not masked)

### Frappe API Contract — OpenAPI specs + TypeScript declarations from your Frappe APIs
- **What/why:** generates an OpenAPI 3 spec from the whitelisted Frappe methods you select, plus optional TypeScript declarations for the frontend — with two bench commands and a read-only `/swagger` page, no DocTypes, no tables, no hooks; nothing is generated at install time, only on demand or in CI.
- **How we can use it:** hand the next mobile/PWA/integration team an OpenAPI spec plus TypeScript types generated from the code itself, and give the client a browsable `/swagger` API page — no more hand-written API docs drifting from the code.
- **GitHub:** https://github.com/dgitau-icrc/frappe_api_contract — `bench get-app https://github.com/dgitau-icrc/frappe_api_contract --branch develop` then `bench --site your-site install-app frappe_api_contract` (GPL-3.0; brand-new — test on a dev bench first; developer tool, installs from the `develop` branch)

---

### frappe-sec-audit — read-only security, RBAC and database-health auditor
- **What/why:** read-only auditor for ERPNext & Frappe v15/v16 — 24 controls across 6 domains (site_config permissions, developer_mode, leaked .sql/.env files, MariaDB/Redis binding, wildcard CORS, Administrator API-key misuse), with an in-Desk HTML security scorecard, printable board PDF and optional bench CLI runner.
- **How we can use it:** run it on every self-hosted NexTash client site after the Dec 2026 attack campaign and hand over the scorecard PDF as a paid security-review deliverable; read-only means safe on production.
- **GitHub:** https://github.com/maxfuzion/frappe-sec-audit — `bench get-app https://github.com/maxfuzion/frappe-sec-audit` (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench first)

### Dev Grab — copy Desk element context for AI coding agents
- **What/why:** dev-only element grabber for Frappe Desk (active only with developer_mode on): Ctrl+Shift+X, click any element to copy its route/doctype/docname/fieldname/label/section/tab/selector context, or drag a rectangle to copy everything inside it — so an AI coding agent knows exactly which field you mean, no codebase search needed. MIT, brand-new 13 Dec 2026.
- **How we can use it:** install on Irfaan's dev bench and paste grabbed context into AI pair-coding sessions for client customizations instead of describing forms in words. Dev benches only, never production.
- **GitHub:** https://github.com/techountant/dev_grab — `bench get-app https://github.com/techountant/dev_grab`

### Go-Live Migration Checker — rehearse an ERPNext data migration before go-live
- **What/why:** opening-data migration as one unit: seven Excel files (customers, suppliers, items, unpaid invoices, opening stock, trial balance), row-level error checks without touching data, a full rehearsal import compared line-by-line with the old system then undone, and a real import only if it passes — plus a printable sign-off sheet. English/Arabic headings.
- **How we can use it:** add it to the NexTash go-live checklist — rehearse, fix errors, get finance to sign the sheet before the real import; the sheet doubles as sales material.
- **GitHub:** https://github.com/Mernakhalil/migration_checker — `bench get-app https://github.com/Mernakhalil/migration_checker` (MIT; brand-new 15 Dec 2026, 0 stars, Frappe/ERPNext v16 — rehearse on staging with real client files first)

### Espresso (frappe_espresso) — typed document helpers and Semgrep rules for Frappe
- **What/why:** `espresso.get_doc(Note, name)` returns the controller class so mypy/editor know every field; a type exporter writes field types and Select enums into controllers; Semgrep rules flag untyped loaders and risky calls; sendmail logs emails as Communications. No DocTypes added. Tested Frappe 15/16, MariaDB/Postgres.
- **How we can use it:** trial on one NexTash custom app to catch field typos in editor/CI instead of at runtime on a client site; if it holds, make it part of the standard app template.
- **GitHub:** https://github.com/gaia-family/frappe_espresso — `bench get-app https://github.com/gaia-family/frappe_espresso --branch v0.2.0` (MIT; announced 15 Dec 2026, beta until 1.0 — pin the version)

### Frappe Provisioning (frappe_provisioning) — configuration as code for Frappe apps
- **What/why:** declare site configuration in JSON manifests kept in Git, preview with `provisioning plan`, apply through Frappe's native APIs, and detect drift when a site changes by hand. Manages Custom Fields, Property Setters, documents, Single DocTypes and child tables, with dependencies between resources and `default` / `managed` / `validate` policies. Runs as an installed app or embedded Python library; CI on Frappe v15/v16.
- **How we can use it:** write NexTash's standard custom fields/settings as a manifest once, review the plan diff in Git for every new client site, and let the next plan surface hand-edits as drift instead of finding them during an upgrade.
- **GitHub:** https://github.com/DEV-ASSESSORIA-TECH/frappe-provisioning — `bench get-app --branch v0.6.0 https://github.com/DEV-ASSESSORIA-TECH/frappe-provisioning` (Apache-2.0; announced 16 Dec 2026, pre-1.0 — pin the version, pilot on dev/staging first)

### Frappe Watchtower (watchtower) — live intrusion alerts and daily security score
- **What/why:** runs inside a Frappe v16 site (Cloud or self-hosted) and alerts System Managers in the desk and by email/Slack/Telegram the moment risky changes happen — new admin/privileged role, new API key, Server/Client Scripts, 2FA off, weakened settings, webhooks/OAuth/LDAP, bulk deletions, password guessing, new-IP admin logins; two or more different ones within 60 minutes raise one Critical "possible attack in progress" alert. Daily 17-check security score with fix links, `/watchtower` dashboard, stored-secrets rotation tracking via salted fingerprints (values never stored/shown/sent), Frappe Cloud "Report to Frappe" ticket drafter.
- **How we can use it:** after the 23 Dec 2026 Frappe Cloud incident, trial v0.1.0 on a NexTash v16 staging site (create a test API key + Server Script, confirm alerts fire), then offer it as the monitoring layer of the client security-hardening package — live warning within minutes plus proof of when each secret was last rotated.
- **GitHub:** https://github.com/skyasir/watchtower — `bench get-app https://github.com/skyasir/watchtower --branch v0.1.0` (MIT; brand-new v0.1.0 announced 28 Dec 2026, single author, not made/endorsed by Frappe, Frappe v16 only — it decrypts stored Password fields to fingerprint them, so review the source and test on staging first; not a replacement for Frappe's rotation checklist)
