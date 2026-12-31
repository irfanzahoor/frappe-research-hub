# Changelog

All notable changes to the Frappe Research Hub. Dates are in Asia/Karachi.

## Unreleased

### Added

- **Apps catalog: automatio_web_research (181 → 182)** — Automatio Web Research AI web research on ERPNext records (ask a plain-words question about a customer/supplier/lead/contact, sourced answer lands as a comment; record details sent only if ticked, email/phone/notes never sent; MIT, brand-new 30 Dec 2026, needs capped automatio.ai key/credits + scheduler — staging first) to AI tools (25 → 26).

- **Apps catalog: raven-desktop + foss_price_tags (179 → 181)** — Raven Desktop native Mac/Windows chat client for Raven workspaces (channels/DMs/voice notes/ERP document cards/desktop notifications/offline; MIT v0.8.0, brand-new 30 Dec 2026, installers unsigned via Google Drive — build from source, never production passwords) to Productivity (16 → 17); foss_price_tags markup repricing on Purchase Receipt submit + Price Tag 65x37 / Label 58x40 barcode labels for ERPNext v16 (AGPL-3.0, brand-new 30 Dec 2026, prices move down too and cancel does not restore — staging first) to POS & Retail (14 → 15).

- **Apps catalog: deal_room + punchcore (177 → 179)** — Deal Room quotation sales room for ERPNext v16 (personal expiring/revocable link instead of a PDF, questions/change requests/acceptance tied to the exact version, visit tracking; MIT, brand-new 29 Dec 2026, early release, acceptance is not an e-signature) to CRM & Support (6 → 7); PunchCore biometric attendance → HR exception approval → overtime payroll for Frappe HR v16 (idempotent checkins, missing-OUT/weekday 1.5x/holiday 2.0x exceptions, Salary Slip overtime with double-pay lock; MIT, brand-new 29 Dec 2026, built-in overtime rules to confirm per client) to HR (8 → 9).

- **Apps catalog: procureawesome (176 → 177)** — one keyboard-driven purchasing screen for ERPNext v16 (Purchase Order/Receipt/Invoice, Procurement Profile, per-row trade discount/GST/advance tax/special discount following Pakistan retail practice, last rates + gross profit while entering, optional sale/MRP price update; GPL-3.0, announced 28 Dec 2026, early release, no returns/batch/serial/landed costs yet — test site first) to Procurement (1 → 2).

- **Apps catalog: watchtower (175 → 176)** — Frappe Watchtower live intrusion alerts (new admin/API key/Server Script/2FA-off, Critical escalation when two or more risky changes land within 60 minutes), daily 17-check security score, stored-secrets rotation tracking via salted fingerprints and Frappe Cloud "Report to Frappe" drafter (MIT; brand-new v0.1.0 announced 28 Dec 2026 after the 23 Dec Frappe Cloud incident, single author, not Frappe-endorsed, Frappe v16 only — review source, staging first) to Developer tools (19 → 20).

- **Apps catalog: daybox_adapter (174 → 175)** — native desktop POS till (macOS today) for ERPNext v16, sales as standard Sales Invoices + POS Opening/Closing Entries, one-click/Docker demo shop (GPL-3.0; brand-new 27 Dec 2026, 0 stars; till is a separate download, Frappe Cloud needs a private bench) to POS & Retail (13 → 14).

- **Apps catalog: workshop_dealership + fleet_roadcall + promo_theme (171 → 174)** — A1ITS automotive workshop/dealership ERP with TV wallboard, WhatsApp quote approval and CSI surveys (MIT; announced 24 Dec 2026, 0 stars, SA defaults) to Manufacturing (9 → 10); fleet maintenance, driver SOS/DVIR, spend control and cost-per-km (MIT; announced 24 Dec 2026, 0 stars) to Rental (2 → 3); B2B/B2C storefront with quote engine, Merchant feed and pixels on ERPNext Webshop (MIT; announced 24 Dec 2026, 0 stars, South Africa defaults) to E-commerce (6 → 7).

- **Apps catalog: arabybot (170 → 171)** — WhatsApp template messages from any ERPNext/Frappe document with no-code Desk rules, invoice PDF links and due-date reminders (MIT; brand-new 23 Dec 2026, 0 stars; needs a paid ArabyBot account with Developer tools + Meta-approved templates) to Integrations (28 → 29).

- **Apps catalog: frappe_provisioning (169 → 170)** — configuration as code for Frappe apps: JSON manifests in Git, plan/apply with drift detection for Custom Fields, Property Setters, documents, Singles and child tables (Apache-2.0; announced 16 Dec 2026, pre-1.0 v0.6.0 — pin the version) to Developer tools (18 → 19).

- **Apps catalog: easypost_shipping + approval_matrix + migration_checker + frappe_espresso (165 → 169)** — EasyPost carrier rates/labels/tracking in ERPNext v16 (GPL-3.0; brand-new 15 Dec 2026, use instead of erpnext-shipping) to Integrations (27 → 28); amount-based multi-level approvals with stand-ins and Arabic RTL (MIT; brand-new 15 Dec 2026) to Productivity (15 → 16); go-live migration rehearsal checker with sign-off sheet (MIT; brand-new 15 Dec 2026) and Espresso typed document helpers + Semgrep rules (MIT; announced 15 Dec 2026, beta) to Developer tools (16 → 18).

- **Apps catalog: shopify_integration (UnifyXperts) + tremol_fiscalization + japan_workplace (162 → 165)** — Shopify orders into ERPNext v16 with exact sales tax for TaxJar, tracking/stock/payouts opt-in (GPL-3.0; brand-new 14 Dec 2026) to E-commerce (5 → 6); Kenya Tremol TIMS fiscal-device integration (MIT; brand-new 14 Dec 2026) and Japanese workplace suite with ringi approvals/circulation/facility booking (GPL-3.0; brand-new 15 Dec 2026, Japanese-first) to Localisations (21 → 23).

- **Apps catalog: uae-einvoice-erpnext + dtk_finance + travel_reimbursement (159 → 162)** — UAE Peppol PINT AE e-invoicing send + receive via EmiraIT (MIT; brand-new 14 Dec 2026, needs API key/sandbox) to Localisations (20 → 21); per-invoice VAT expense claims with clean GL lines + CWIP project rows (MIT; brand-new, ERPNext/HRMS v15) and local travel/conveyance reimbursement with effective-dated per-km rates (MIT; brand-new) to HR (6 → 8).

- **Apps catalog: Commera + green_einvoicing_ksa + dev_grab (156 → 159)** — open-source ERPNext storefront + merchant dashboard, EN/AR RTL, Telr/Tabby/COD payments (AGPL-3.0; brand-new 14 Dec 2026, needs Builder) to E-commerce (4 → 5); Saudi ZATCA Phase 1+2 e-invoicing with guided onboarding (MIT; brand-new 13 Dec 2026) to Localisations (19 → 20); dev-only Desk element grabber copying field context for AI coding agents (MIT; brand-new 13 Dec 2026) to Developer tools (15 → 16).

- **Apps catalog: green_einvoicing_fbr + green_expense + next_fcm + frappe_ai + erpnext_ui (151 → 156)** — Pakistan FBR/PRAL digital invoicing for Sales + POS with Offline Test simulator and full Pakistan tax templates (MIT; brand-new 13 Dec 2026, 0 stars) to Localisations (18 → 19); native-style expense management with auto Journal Entry (MIT; brand-new, 0 stars) to Finance (2 → 3); Firebase FCM push notifications with device registry and event rules (MIT; brand-new, 0 stars) to Integrations (26 → 27); in-Desk AI chat inside Bench with your own provider key (MIT; brand-new, 0 stars) to AI tools (24 → 25); SKYDOTERP design-token Desk theme engine (MIT; brand-new, 0 stars) to Themes (4 → 5).

- **Apps catalog: frappe-sec-audit + frappe-rtl-shield + Caffyne Connect + Helcim Integration (147 → 151)** — read-only security/RBAC auditor with scorecard PDF (MIT; brand-new 12 Dec 2026, 0 stars) to Developer tools (14 → 15); Urdu/Arabic RTL Desk fixes (MIT; brand-new, 0 stars) to Localisations (17 → 18); AI assistant acting with the user's own permissions via the external Caffyne service (AGPL-3.0; brand-new, 0 stars) to AI tools (23 → 24); card-present Helcim POS payments for ERPNext v16 (MIT, v0.1.0; Canada/US hardware) to POS & Retail (12 → 13).

- **Apps catalog: vormela_fleet + japan_banking (145 → 147)** — car rental and fleet management for ERPNext v16 (reservations → contracts → inspections → Sales Invoice + deposit settlement, double-booking-proof allocation ledger; MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench first, README asks for Python 3.14) to Rental (1 → 2); and Japanese Zengin bank transfer files + deposit reconciliation for ERPNext v16 (GPL-3.0; brand-new, 0 stars, README in Japanese, Japan-only) to Localisations (16 → 17).

- **Apps catalog: frappe_agent_guard (144 → 145)** — a governance layer over Frappe v16's built-in MCP server: Agent Profile per agent user, per-DocType Allow / Require Approval / Deny policy, Monitor then Enforce modes, immutable Agent Action Log (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench in Monitor mode first) to AI tools (22 → 23).

- **Apps catalog: erpilot + telegram_approvals_alerts + hr_requests (141 → 144)** — a free AI copilot for ERPNext (MIT; standalone Python tool, not a bench app — read-only by default, mock mode needs zero keys) to AI tools (21 → 22); Telegram approvals and alerts for POs, leave and expense claims with inline Approve/Reject buttons, daily summary and overdue-invoice reminders (no licence declared — confirm with the author before client work; Docker-first README, ERPNext v15 + HRMS; test in Mock Mode first) to Integrations (25 → 26); and overtime + work-from-home requests for HRMS with manager/HR approval, escalation and Attendance marking (MIT; written for v15 — check v16 on a dev bench first) to HR (5 → 6).

- **Apps catalog: procuranest + meetflow (139 → 141), new Procurement category** — a supplier portal with sealed bidding on RFQs for ERPNext v16 (no licence declared — confirm with the author before client work; brand-new, 0 stars — test on a dev bench first) as the new Procurement category; and real-time video conferencing inside Frappe powered by LiveKit (MIT; needs a LiveKit server; brand-new, 0 stars — test on a dev bench first) to Integrations (24 → 25).

- **Apps catalog: package_desk (133 → 134)** — a Frappe 15 app for the security-guard package desk — receive packages, search for them, collect with a native signature and photo, and notify residents over WhatsApp via WAHA (MIT; brand-new, 0 stars — test on a dev bench first; installs from the `develop` branch; phone numbers normalise to the Malaysian form, adapt to Pakistan `92` first; needs a WAHA WhatsApp gateway) to Productivity (13 → 14).

- **Apps catalog: ai_quantumberg + frappe_nodecode + frappe_api_contract + raven_chat + pibigmao (134 → 139)** — a permission-aware AI chat agent in Desk with your own LLM key (MIT; Frappe v16 only — test on a dev bench first) and a zero-data-retention AI workbench with offline security screening (MIT; needs a Nodecode API key) to AI tools (19 → 21); an OpenAPI 3 + TypeScript generator for Frappe APIs (GPL-3.0; installs from the `develop` branch) to Developer tools (13 → 14); a floating Raven chat drawer for any Desk page (MIT; needs Raven) to Productivity (14 → 15); and a maintenance-management (GMAO) app for HVAC with AI and IoT (MIT; README is two lines, much of the repo in Spanish — inspect doctypes on a dev bench first) to Manufacturing (8 → 9).

- **Apps catalog: stagesafe + lifegence_scanner + my_alerts (130 → 133)** — one command that turns a restored production backup into a safe staging site (`bench sanitize`, with `--dry-run` first; MIT; Frappe v15/v16, MariaDB only; also on the Frappe Cloud Marketplace) to Developer tools (12 → 13); Vision AI document scanning — receipts, POs, quotations into structured data in Lifegence Drive (Apache-2.0; needs the Lifegence Drive companion app — test on a dev bench first) to Invoicing & OCR (3 → 4); and every bell notification as a real-time popup plus desktop notifications (MIT; brand-new — test on a dev bench first) to Productivity (12 → 13).

- **Apps catalog: 12 new apps (66 → 78), new Healthcare category** — from the 27–30 Nov daily updates: chat_assistant, a2frappe, erpnext-agent-tools (AI); mypos, servepos, clover-payment, erpnext_sci (POS & Retail); washingtonia_attendance (HR); contract_management (Productivity); automatisierungsbote (Integrations); frappe_swagger_ui (Developer tools); Fossible HIS (new Healthcare category). Each with the honest caveat from the daily check (test-only, region-specific, subfolder install). **Daily sync set up:** the morning (09:00) and evening (21:00) update runs now also add newly verified apps to this catalog, so it stays current without a separate catch-up.

- **Apps catalog: payment_recovery (78 → 79), new Finance category** — customer payment recovery management for ERPNext v16 (payment commitments, follow-ups, recovery accounts, allocations; MIT). README is minimal — test on a dev bench before proposing.

- **Apps catalog: erpnext-ai-assistant + fizmoh-theme (79 → 81), new Themes category** — voice dictation + AI assistant inside ERPNext Desk (GPL-3.0; needs Whisper large-v3, 3.1 GB, or an external STT service, plus a Claude/Codex CLI login — test on a dev bench first) and a modern ERPNext v16 Desk theme (MIT, v16 only; take a backup first).

- **Apps catalog: erpnext_sri_lanka (81 → 82)** — Sri Lanka localisation for ERPNext + HRMS (EPF/ETF/APIT statutory payroll, VAT returns and tax-invoice print formats, SLIPS and local bank payment exports; MIT). Hours old, 0 stars — test on a dev bench with a sample payroll before proposing; a different app from the October 2026 Marketplace "ERPNext Sri Lankan Localisation".

- **Apps catalog: frappe_voice_ai + frappe-flow-batch + erp_enhancements + sales_commission_management (82 → 86)** — conversational payment reminders via AI voice agents (ElevenLabs/Bolna + Plivo; no licence stated, needs an ElevenLabs key + Plivo number, non-standard install — test on a dev bench first) and batch runs for Frappe Flow agents (Apache-2.0; needs Frappe v16.60.2+, install from the `feat/run-selected-trigger` branch until PR #2 merges) to AI (12 → 14); an Arabic base for Frappe/ERPNext v16 — local Almarai font, Arabic wording, RTL fix (MIT, v16 only) to Localisations (12 → 13); and a complete sales-commission engine — multi-tier plans, contributor pools, accruals, clawbacks, GL reconciliation, 124 tests (MIT) to CRM & Support (4 → 5).

- **Apps catalog: lily-productivity + launch_check + alad-frappe + swift_theme + festival_themes (86 → 91)** — an ERPNext enhancement suite with a universal toolbar and a Direct Payment Voucher posting native Journal Entries (MIT; company-currency only, no foreign currency, does not settle invoices — test on a dev bench first) to Productivity (9 → 10); read-only go-live readiness checks (MIT; tested only on a small demo company with the Indian chart of accounts) to Developer tools (9 → 10); an Alad payment gateway for Ethiopia — Telebirr, CBE, bank payments (MIT, ETB only, needs the Payments app + Alad API key) to Localisations (13 → 14); and two Frappe v16 themes — twelve presets with a themed login (MIT) and festival decorations plus ten professional colour themes (MIT) to Themes (1 → 3).

- **Apps catalog: gohighlevel_connector + shopify + unicommerce + ecommerce-core + frappe-euer + frappe_van_sales + erpnext_ui_theme (91 → 98)** — two-way GoHighLevel ↔ Frappe/ERPNext contact sync (no licence stated; hours old — test on a dev bench first), the standalone Shopify connector now on GraphQL with webhooks and multi-store (GPL-3.0; needs Ecommerce Core first), the standalone Unicommerce Uniware connector with GRN upload and manifests (GPL-3.0; needs Ecommerce Core first), and the shared Ecommerce Core foundation (GPL-3.0; not a connector by itself) to Integrations (12 → 16); a German EÜR cash-basis profit report with VAT annual return figures (GPL-3.0; Germany-only, brand-new) to Localisations (14 → 15); a van-sales backend API for ERPNext v15/v16 (no licence stated; backend only — needs the companion Flutter app) to POS & Retail (9 → 10); and a design-token theme engine with six restrained presets (MIT; default branch `master` — test on staging first) to Themes (3 → 4).

- **Apps catalog: frappe-web-form-recaptcha + erpnext-shipping-integrations + express_tally + rfm_erpnext + shopify-extensions + Real-Estate + assets_addon (98 → 105), new Real Estate category** — Google reCAPTCHA v2 on every public Web Form (MIT, v16; needs a Google site key + secret in site config) to Developer tools (10 → 11); PostNL shipping labels from the Delivery Note with tracking and returns (MIT; NL/BE/DE only) and a Tally Prime → ERPNext migration of masters and transactions (fork of laxmantandon/express_tally; needs india-compliance) to Integrations (16 → 18); RFM customer segmentation with churn alerts and win-back follow-ups (MIT; default branch `develop`) to CRM & Support (5 → 6); refunds, payouts and fulfilment tracking back to Shopify for the old v15 connector (MIT; under construction, does not work with the new standalone Aerele Shopify app) to E-commerce (3 → 4); a full property-management suite — leasing, billing, maintenance, sales, tenant portal (no licence stated; README still points at a now-private original repo) as the new Real Estate category; and an Asset Card depreciation report (MIT; README in Arabic, default branch literally `N`) to Finance (1 → 2).

- **Apps catalog: benchpress_scheduler + zoomops + welcome_aboard (105 → 108)** — a self-hosted booking/scheduling app for Frappe v16 with booking links, team round robin, Google Meet and Zoho integrations (MIT; v16 only, brand-new — test on a dev bench first) to Productivity (10 → 11); multi-account Zoom meetings and webinars managed from Frappe Desk with attendance tracking and an audit trail (MIT; brand-new, needs a Zoom Server-to-Server OAuth app per account — test on a dev bench first) to Integrations (18 → 19); and Telegram approvals for employee access requests in ERPNext onboarding (MIT; brand-new, needs the Activepieces flows from the project repo — test on a dev bench first) to HR (3 → 4).

- **Apps catalog: rao_rental + frappe-rebuilds (108 → 110), new Rental category** — equipment rental for ERPNext v16 — deposits, serial-tracked issue and returns, damage/loss handling, daily/weekly billing (MIT; published 5 Dec 2026, 0 stars, built for one hire business — test on a dev bench first) as the new Rental category; and rebuild jobs for Frappe/ERPNext — web-form requests with instant pricing, an 8-stage workflow, invoice with payment link and a payable to the rebuilder (AGPL-3.0; published 5 Dec 2026, 0 stars — test on a dev bench first; requires ERPNext) to Manufacturing (4 → 5).

- **Apps catalog: frappe-nbrain-mena-compliance + frappe_s3_integration + warehouse-labels + frappe_files_mcp (110 → 114)** — Pan-MENA e-invoicing (Saudi ZATCA Phase 1/2 TLV QR + PIH hash chain, Egypt ETA SHA-256, 8 MENA VAT jurisdictions, Arabic Tafqeet print formats; MIT) to Localisations (15 → 16); S3-compatible attachment storage (AWS S3, R2, MinIO, B2, two-way migration, pre-signed URLs; MIT) to Integrations (19 → 20); barcode/QR labels with hierarchical storage locations and CUPS/ZPL printing (MIT, v0.2.0; Zebra hardware validation pending) to Manufacturing (5 → 6); and an MCP gateway with bidirectional ChatGPT file exchange and report/document exports (MIT; enable MCP in System Settings first) to AI (14 → 15). All four brand-new, 0 stars — test on a dev bench first.

- **Apps catalog: cremafrappe + frappe-part11 + vexpay-erpnext + project-from-sales-order (114 → 118)** — an AI brochure writer + in-Desk AI chat (Ollama/Gemini/OpenAI/Claude/Deepseek; MIT) to AI (15 → 16); FDA 21 CFR Part 11 compliance — hash-chained audit trails, e-signatures, immutable records (no licence file visible; 1 commit, very thin README — verify the hash chain and e-signature flow before promising compliance) to Manufacturing (6 → 7); a VEX Pay payment gateway (Venezuela, VES/USDT, v0.1.0 beta; MIT) to Integrations (20 → 21); and templated project creation from submitted Sales Orders (MIT; canonical repo git.openso.de) to Productivity (11 → 12). All four brand-new, 0 stars — test on a dev bench first.

- **Apps catalog: frappe-simplefin + mise + Audrey (118 → 121)** — US/Canadian bank feeds into ERPNext via SimpleFIN Bridge ($15/year, read-only; auto-creates Bank/GL Account/Bank Account, settled transactions straight into the Bank Reconciliation Tool; MIT) to Integrations (21 → 22); a phone companion for ERPNext stock — check stock, log waste, receive, close the shift (TypeScript/React/Capacitor, REST API; no licence file visible, v0.1.0 — not a bench app) to Manufacturing (7 → 8); and a Gemini Live voice co-worker for the factory floor that turns spoken Hindi/Tamil-English requests into rule-checked, human-approved ERPNext transactions (no licence file visible; hackathon demo/reference build, not a supported product — not a bench app) to AI (16 → 17). All three brand-new, 0 stars — test on a dev bench first.

- **Apps catalog: tillpost + wasal_erpnext + closeout (121 → 124)** — an offline-first POS for small clothing shops — Android phone + Linux counter apps over an ERPNext backend, running in a real shop in Bangladesh (GPL-3.0; no direct `bench get-app`, the Frappe app is in `backend/`; bKash/Nagad are Bangladesh mobile money) to POS & Retail (10 → 11); WhatsApp document sending — invoices, quotations and orders as PDFs via the WAsal service, QR-linked number, auto-send on submit (MIT; depends on the third-party WAsal service, free API key, plans/limits apply) to Integrations (22 → 23); and a read-only pre-close checklist before posting a Period Closing Voucher (MIT; announced on the forum 7 Dec 2026) to Developer tools (11 → 12). All three brand-new, 0 stars — test on a dev bench first.

- **Apps catalog: rx_delivery + ai-bookkeeping-erpnext + zk-attendance-erpnext (124 → 127)** — pharmacy deliveries on ERPNext — dispatch board, courier driver page, cash-up with Journal Entries (no licence file visible; Ghana-specific as written — MoMo, GhanaPost GPS; the `rx_setup` companion is not public) to POS & Retail (11 → 12); a tested template for AI agents running double-entry books on ERPNext — payee rules, transfer pairing, independent audit, reconciliation to the cent, gated idempotent poster (MIT; a reference template, not a drop-in product — sample data only) to AI (17 → 18); and a ZKTeco USB export importer into ERPNext Attendance with break-aware net hours (MIT; dry run by default, drafts only — not a bench app) to HR (4 → 5). All three brand-new, 0 stars — test on a dev bench first.

- **Apps catalog: solvronix_pilot_connector + erpnext_archive (127 → 129)** — a read-only AI assistant for ERPNext — an "Ask Pilot" button answers plain-language questions with links to the source records, under the user's own role permissions (Frappe Cloud Marketplace; v16 only, free plan, Pilot account required, no public GitHub repo) to AI (18 → 19); and invoice PDFs rendered once, hashed and locked in S3 with Object Lock until the retention date passes, with a daily reconciliation check (GPL-3.0; built for German GoBD rules, default branch `develop`) to Invoicing & OCR (2 → 3). Both brand-new, 0 stars — test on a dev bench first.

- **Apps catalog: bots4me_connect (129 → 130)** — a guided setup page connecting ERPNext to BOTS4.me — create the integration user with the right roles, generate the API key and secret, and the site can use Mail2ERP (customer orders and RFQs arriving by email go into ERPNext) and AutoCASH (overdue invoice payment reminders) (MIT; the app itself is only a setup page — Mail2ERP and AutoCASH run on BOTS4.me's servers and need a BOTS4.me account, pricing not stated) to Integrations (23 → 24). Brand-new, 0 stars — test on a dev bench first.

### Fixed

- **Roman Urdu pages showed Urdu-script UI chrome** — Material renders its built-in `ur` locale translations for the theme chrome, so on /ur/ pages the search box, language switcher button, skip-link and other labels were in Urdu script (اردو) even though all content is Roman Urdu. Added `overrides/partials/languages/ur.html` (a copy of Material's English strings, shadowing its `ur.html`) so the whole UI stays in English on the Roman Urdu version; verified 0 non-Latin-script characters on every built /ur/ page.
- **Language button no longer shows the "translate" icon** — Material's default icon draws a Latin "A" and a Devanagari "अ", which must not appear on this site. Set `theme.icon.alternate: material/earth` in `mkdocs.yml`, so the switcher now shows a globe; verified the translate path is gone from every built page (the only remaining non-Latin item on the site).

### Fixed

- **Dark mode links were unreadable** — links rendered in dark navy
  on the near-black background (Material 9.8 colours links with
  `--md-typeset-a-color`, which defaults to the primary colour, not
  the accent). Dark mode now uses bright teal `#2dd4bf` for links:
  body links, table links, the active nav/TOC item, heading
  permalinks, code-that-is-a-link and the footer credit link. The
  h1 title bar gradient also starts in teal in dark mode (its navy
  half was invisible), and blockquotes no longer dim their text.
  (First live check showed the old CSS still served — GitHub Pages
  CDN cache; direct element-level teal rules added as well so the
  fix does not depend on variable resolution alone.)
  Verified live in dark mode on the homepage, Framework overview and
  lesson 01 (2026-11-30): all links bright teal and readable.
  Inline code in dark mode also brightened to near-white
  (`--md-code-fg-color: #e8edf2`), it was a muted grey on a dark
  pill. Note: GitHub Pages' CDN serves the previous stylesheet for
  a few minutes after a deploy — a hard refresh after ~2 minutes
  shows the new colours.

### Added

- **Apps catalog: procureawesome (176 → 177)** — one keyboard-driven purchasing screen for ERPNext v16 (Purchase Order/Receipt/Invoice, Procurement Profile, per-row trade discount/GST/advance tax/special discount following Pakistan retail practice, last rates + gross profit while entering, optional sale/MRP price update; GPL-3.0, announced 28 Dec 2026, early release, no returns/batch/serial/landed costs yet — test site first) to Procurement (1 → 2).

- **Apps catalog: frappe_agent_guard (144 → 145)** — a governance layer over Frappe v16's built-in MCP server: Agent Profile per agent user, per-DocType Allow / Require Approval / Deny policy, Monitor then Enforce modes, immutable Agent Action Log (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench in Monitor mode first) to AI tools (22 → 23).

- **Page feedback + analytics wiring** — every content page has a
  "Was this page helpful?" widget (Material's built-in feedback,
  English + Roman Urdu): Yes opens a pre-filled "Helpful: …"
  Discussion, No opens a "Needs work: …" Discussion, both with the
  page URL in the body — no backend, no account needed. A small
  `javascripts/feedback.js` shim wires the widget until an analytics
  provider is set (Material only wires it from the provider JS).
  Google Analytics 4 is ready to switch on in `mkdocs.yml`
  (`extra.analytics`: uncomment `provider: google` + `property:` and
  paste the measurement ID) — no ID exists on file yet.
- **Docs website** — the hub now reads as a website at
  https://irfanzahoor.github.io/frappe-research-hub/ (MkDocs Material:
  search, sidebar navigation, dark/light mode, dark-blue brand).
  `mkdocs.yml` + `stylesheets/extra.css` + `scripts/sync-docs.sh`
  build it from the repo's own markdown — no content is duplicated.
  Deployed to the `gh-pages` branch (GitHub Pages, branch source) by
  `workspace/custom-connectors/custom.github-research-hub/bin/deploy_pages.py`;
  redeploy after every content push until the token gains the Workflows
  permission, when `.github/workflows/docs.yml` (already written, not
  yet pushed — GitHub blocks workflow files for tokens without that
  permission) can take over auto-deploy.
- **Docs UI polish** — Inter for text, JetBrains Mono for code; custom
  dark-blue logo + favicon; bolder headings with dark-blue titles;
  dark-blue table headers with zebra rows; rounded code blocks and
  admonitions; "Edit this page" / "View source" links on every page
  (GitHub edit).
- **Docs theme** — navy / gold / teal (the LinkedIn banner colours):
  navy gradient header with a gold rule, teal links, gold title bar
  under every page heading. Dark mode included.
- **Roman Urdu version** — the whole hub translated into Roman Urdu
  (62 files: all 21 Framework lessons, 14 ERPNext modules, 9 guides,
  research, root pages). Code, commands, DocType/field names and URLs
  stay in English; prose is Roman Urdu. Switch languages from the
  header: English at `/`, Roman Urdu at `/ur/`. The label
  "How we can use it" is standardised to
  "Hum isay kaise istemal kar sakte hain" across the Urdu version.
  CHANGELOG and ROADMAP stay in English (fallback) in the Urdu site.
- **Urdu site is LTR, like English** — the Roman Urdu version uses
  the same left-to-right layout as English (`dir="ltr"` forced in
  the theme config, overriding Material's automatic RTL for the `ur`
  locale). Roman Urdu is Latin script, so it reads like English.
  (It was briefly RTL; changed at the owner's request.)
  Blockquotes use logical CSS, so their accent bar stays correct
  in either direction.
- **SEO + social cards** — the docs site now generates one Open Graph
  card image per page (MkDocs Material `social` plugin, navy `#0b2a5b`
  background, white text, Inter, hub logo; needs Pillow + cairosvg in
  `.venv-docs`), so shared links show a proper preview on LinkedIn /
  X. Key pages (both homepages, guides index, research history +
  apps catalog, the four new guides) have a specific `description:`
  in front matter, in their own language (English / Roman Urdu),
  under 160 characters; other pages fall back to the site
  description. `site_url` is set, so cards and the sitemap use
  absolute URLs. Still manual: submit the sitemap in Google Search
  Console.
- **Troubleshooting / error library** — `guides/troubleshooting.md`
  (English + Roman Urdu): 22 real, common Frappe/ERPNext errors in
  three stages — Setup & Install (wrong versions, MariaDB access
  denied / not running, Redis refused, `bench build`, missing
  `frappe` module, port in use), Development (migrate patch failures,
  Unknown column, Not Permitted, Data too long, link validation,
  mandatory-but-hidden field, scripts not running, stale print
  format), and Production & Go-live (Something went wrong, scheduler
  not running, email queue stuck, `bench update` merge conflicts,
  restore version mismatch, 504 timeouts, blank Desk after update).
  Every entry has the same format — exact error, when it happens,
  why, the fix in order, and prevention — plus a "first 3 checks"
  section and a "still stuck?" section pointing at Lesson 16 and the
  Frappe Forum. Error text and fixes verified against Frappe docs,
  Frappe Cloud docs and the Forum; v16 requirements (Python 3.14,
  Node 24, MariaDB 11.8) from the `pyproject.toml` ranges.
- **Practice project / capstone guide** — `guides/practice-project.md`
  (English + Roman Urdu): build a spice factory end to end in 8 phases
  — bench/site/app and masters, Gate Pass register, BOM + Work Order +
  Stock Entry (Manufacture), Sales Order → Delivery Note → Sales
  Invoice, Quality Inspection gate before dispatch, Payment Entry +
  Gate Pass approval workflow, Order-to-Cash Script Report + invoice
  print format, then permissions, backup and go-live. Every phase names
  the lessons it uses, has concrete steps with real code and bench
  commands, a checkpoint, and common mistakes. DocType fields verified
  against ERPNext v16 source; the Gate Pass matches Lesson 03 exactly.
- **Case studies** — `guides/case-studies.md` (English + Roman Urdu):
  three anonymised production case studies in the same shape
  (background → problem → solution → what went wrong → results →
  what to take from it): a spice manufacturer (batch-wise stock,
  submit-blocking Quality Inspection gate, BOM costing), a
  trading/distribution business (order-to-cash flow, credit limits,
  delivery tracking, Gate Pass), and a services company (Projects +
  Timesheets + invoicing, approval workflows, client portal). No
  client names, company names, quotes or measured metrics — every
  number is framed as approximate, by design — plus a shared
  lessons section and an invitation to contribute your own case
  study. Each case links to the hub lessons it uses.
- **Cheat sheets** — `guides/cheat-sheets.md` (English + Roman
  Urdu): one-page quick reference in 5 scannable sections — bench
  commands (28, from `bench init` to `bench doctor`, with `<site>`
  placeholders), hooks (`hooks.py`: doc_events, scheduler_events,
  fixtures, permission hooks, jinja, page/app includes, route rules,
  one-line example each), Server Script / API essentials
  (`frappe.get_doc` / `get_list` / `get_all` / `new_doc`,
  `db.get_value` / `db.set_value` / parameterised `db.sql`,
  `msgprint` / `throw`, `@frappe.whitelist`, `frappe.call`,
  `frappe.ui.form.on` skeleton, `frm` vs `cur_frm`, filter
  operators), a DocType field-types table (18 types with "use when"),
  and a permissions & roles table (standard roles + the 3 most
  common permission mistakes from Lesson 09). Commands verified
  against the official Frappe bench cheatsheet; unconfirmed commands
  (`bench stop`, Postgres console) left out rather than guessed.
- **Language switch, visible** — both homepages now link to the other
  language at the top, and the header language selector has a gold
  outline so it is easy to spot on every page.
- **Fixed: Edit / View-source links** — with the en/ + ur/ folder
  layout, MkDocs built edit links as `.../edit/main/en/learn/...`
  and `.../edit/main/ur/learn/...`, neither of which exists on main.
  A build hook (`hooks/fix_edit_url.py`) now rewrites them per page:
  English pages point at `learn/...`, Roman Urdu pages at
  `i18n/ur/learn/...`. The View-source (raw) links are derived from
  the same URL, so they are fixed too. Verified: 0 broken GitHub
  links left across all 119 pages.
- **Community contributions setup** — `CONTRIBUTING.md` (English +
  Roman Urdu) expanded from 4 bullets into a full guide: ways to
  contribute (typo/link fix, new lesson, troubleshooting entry,
  anonymised case study, new app for the catalog), the PR flow
  (fork → branch → PR → owner review), content rules (lesson format,
  every claim needs a source, verify facts before writing, no
  invented names/quotes/numbers, every content PR needs BOTH
  English and Roman Urdu), and what not to change. New GitHub issue
  templates (`.github/ISSUE_TEMPLATE/`: lesson-request, bug-report,
  new-app) and a pull request template (`.github/pull_request_template.md`)
  with an EN+UR / links / facts checklist. The Contributing page is
  already in the docs nav (About → Contributing). GitHub Discussions
  was then enabled on the repo via the API (the token's Administration
  permission covers it) — verified `has_discussions: true`.
- **Interview prep guide** — `guides/interview-prep.md`
  (English + Roman Urdu): 36 interview questions with short model
  answers in 5 sections — Frappe Framework basics (10), ERPNext
  functional (8: order-to-cash, buying/stock, manufacturing, BOM,
  batch vs serial, HR, CRM), code & debugging (8: spot-the-bug with
  real snippets — f-string SQL injection, JS field-hiding is not
  security, `validate` vs `before_insert`, `None` from `get_value`,
  `frappe.enqueue`, `cur_frm`, `save` vs `submit`, N+1 queries),
  scenario questions (6: discount approval workflow, gate-pass
  register, custom report, Excel migration, slow report, production
  bug at 5pm), and HR / behavioural (4). Ends with a one-week
  revision plan mapping each day to the hub lessons to revise, and
  every section links to the lesson that teaches it. No invented
  salaries, companies or hiring claims — every answer verified
  against the hub's own lessons.
- **Page comments (giscus)** — every lesson and guide page now has a
  Comments section at the bottom, backed by GitHub Discussions
  (category "General", one discussion per page, `overrides/partials/comments.html`
  wired through the theme's `custom_dir`). Readers can ask questions
  right under the lesson they are reading. The giscus GitHub App
  still needs the owner to install it at https://github.com/apps/giscus
  on this repo — until then the widget shows a "giscus is not
  installed on this repository" message instead of a comment box.
- **Demo app code** — `demo-app/lal_mirch_foods/` (linked from the
  practice-project guide, English + Roman Urdu): the practice
  project's Gate Pass as a real, minimal, installable Frappe app —
  Gate Pass + Gate Pass Item DocType JSONs (fields exactly as Lesson
  03, structure modelled on the real Frappe v16 `ToDo`, `DocField`
  and `DocType Link` files), controller validation (no future dates,
  positive qty), the Phase 2 client script, a `doc_events` validate
  hook, a daily scheduler job that files ToDos for stale draft
  Delivery passes, two unit tests, and a `pyproject.toml` in the
  `bench new-app` form. Install is a manual copy into the bench's
  `apps/` folder (`bench get-app` cannot install a subfolder) —
  documented in `demo-app/README.md`. Left out on purpose: the print
  format (Jinja to paste into Desk, per the guide) and the rest of
  the project (BOMs, Work Orders, reports stay as guide steps).
- **Learning paths** — `guides/learning-paths.md` (English + Roman
  Urdu): two ordered tracks through the hub, top of the Guides
  section. The Developer Mastery Track runs Level 1 → 2 → 3 →
  ERPNext Operations → Level 4, with the ERPNext Core modules
  interleaved after Level 2, a hands-on checkpoint after each stage
  (done only when it can be completed without opening the hub), the
  practice project as capstone with the demo app as reference — not
  a shortcut — and interview prep as the final check; mastery is
  defined explicitly (build the Gate Pass app + the practice-project
  flow from a blank bench, without the hub). The Functional Guidance
  Track needs no code: what Frappe/ERPNext is, the business flows,
  choosing apps, case studies, working with developers, and what
  can go wrong — ending with how to use it in a real
  implementation. Time estimates are labelled rough. README intro
  reframed to the same purpose (a personal Noob-to-Pro mastery path:
  developers master Frappe by doing it, functional people use it
  for guidance); guides count is now 10.
- **Glossary** — `guides/glossary.md` (English + Roman Urdu): 56
  Frappe/ERPNext terms in plain language, alphabetical with an A–Z
  index — one or two lines each, with a link to the hub lesson that
  teaches it. Terms stay in English in the Roman Urdu version; only
  the definitions are translated. Built for both tracks: developers
  meet the terms in the lessons, functional people meet them in
  meetings. Guides count is now 11.

## v1.0 — 2026-11-26

The full path is written: all 21 Framework topics, all 14 ERPNext
modules, all 4 guides. A learner can go from zero to a production
ERPNext implementation using only this hub plus the linked skills repo.

### Added

- **Apps catalog: procureawesome (176 → 177)** — one keyboard-driven purchasing screen for ERPNext v16 (Purchase Order/Receipt/Invoice, Procurement Profile, per-row trade discount/GST/advance tax/special discount following Pakistan retail practice, last rates + gross profit while entering, optional sale/MRP price update; GPL-3.0, announced 28 Dec 2026, early release, no returns/batch/serial/landed costs yet — test site first) to Procurement (1 → 2).

- **Apps catalog: frappe_agent_guard (144 → 145)** — a governance layer over Frappe v16's built-in MCP server: Agent Profile per agent user, per-DocType Allow / Require Approval / Deny policy, Monitor then Enforce modes, immutable Agent Action Log (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench in Monitor mode first) to AI tools (22 → 23).

- **Learn: Frappe Framework — Level 4 (5 lessons)**
  - `learn/framework/level-4/17-studio-flow.md` — Studio mini-app
    (hands-on) and Flow (beta, permission-aware AI in Desk).
  - `learn/framework/level-4/18-insights.md` — Insights dashboards in
    Desk: Workbook, Query, Chart, Dashboard.
  - `learn/framework/level-4/19-website-portal.md` — Frappe Website,
    Web Forms, customer portal pages (`www/`, `get_context`).
  - `learn/framework/level-4/20-upgrades.md` — upgrades, lesson-length
    version (deep reference: upgrade guide).
  - `learn/framework/level-4/21-ops.md` — backups, monitoring,
    multi-site benches, Frappe Cloud vs self-hosted.
- **Guides**
  - `guides/choosing-apps.md` — when to install an app vs build it:
    the 5 questions, install/build/extend, red flags, worked example,
    upgrade cost of every app.

### Fixed

- Corrected the portal example in `learn/framework/level-4/19-website-portal.md`:
  Contact has no direct `customer` field — the Customer link lives in
  its Dynamic Link child table, resolved in two steps (verified against
  the Contact DocType in Frappe v16).
- Aligned Frappe Flow's status to **beta** (official docs) in
  `learn/erpnext/v16/13-studio-flow-insights.md` — it was called alpha
  in the v16.60 launch notes; the history entry for the launch keeps the
  original wording.

## v0.2.0-beta — 2026-11-26

### Added

- **Apps catalog: procureawesome (176 → 177)** — one keyboard-driven purchasing screen for ERPNext v16 (Purchase Order/Receipt/Invoice, Procurement Profile, per-row trade discount/GST/advance tax/special discount following Pakistan retail practice, last rates + gross profit while entering, optional sale/MRP price update; GPL-3.0, announced 28 Dec 2026, early release, no returns/batch/serial/landed costs yet — test site first) to Procurement (1 → 2).

- **Apps catalog: frappe_agent_guard (144 → 145)** — a governance layer over Frappe v16's built-in MCP server: Agent Profile per agent user, per-DocType Allow / Require Approval / Deny policy, Monitor then Enforce modes, immutable Agent Action Log (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench in Monitor mode first) to AI tools (22 → 23).

- **Learn: Frappe Framework — Level 2 (6 lessons)**
  - `learn/framework/level-2/05-server-scripts-events.md` — controller
    hooks, Server Scripts, `doc_events` in hooks.py.
  - `learn/framework/level-2/06-client-scripts.md` — form behaviour,
    validation hints, UX (`frm` events, `set_query`, buttons).
  - `learn/framework/level-2/07-apis.md` — `frappe.call`, whitelisted
    methods, REST API, `bench execute`.
  - `learn/framework/level-2/08-reports-print-formats.md` — Script Reports,
    Query Reports, Jinja print formats.
  - `learn/framework/level-2/09-permissions-roles.md` — Role Permissions,
    field-level permissions, User Permissions, sharing.
  - `learn/framework/level-2/10-workflows-assignments.md` — Workflows
    (states, transitions, docstatus rules) and Assignment Rules.
- **Learn: Frappe Framework — Level 3 (6 lessons)**
  - `learn/framework/level-3/11-scheduler-jobs.md` — Scheduler,
    background jobs, queues (`frappe.enqueue`, `scheduler_events`).
  - `learn/framework/level-3/12-notifications-email.md` — Notifications,
    `frappe.sendmail`, realtime, webhooks.
  - `learn/framework/level-3/13-testing.md` — unit/integration tests,
    test data, UI tests (Cypress).
  - `learn/framework/level-3/14-performance.md` — N+1 queries, indexes,
    caching, denormalizing.
  - `learn/framework/level-3/15-security.md` — SQL injection, XSS,
    permissions, secrets, files, audit.
  - `learn/framework/level-3/16-debugging.md` — tracebacks, logs,
    `bench console`, common errors, asking for help.
- **Learn: ERPNext — remaining 10 modules**
  - `learn/erpnext/operations/05-manufacturing.md` — BOM, Work Orders,
    Job Cards, Production Plan, subcontracting (fmc examples).
  - `learn/erpnext/operations/06-quality.md` — Quality Inspections,
    quarantine, Quality Goals and Actions.
  - `learn/erpnext/operations/07-projects.md` — Projects, Tasks,
    Timesheets, costing, profitability.
  - `learn/erpnext/operations/08-assets.md` — Asset lifecycle,
    depreciation, maintenance, movement.
  - `learn/erpnext/people/09-hr.md` — Employees, leave, attendance,
    payroll, shifts (Frappe HR in v16).
  - `learn/erpnext/people/10-crm.md` — Frappe CRM (leads, deals, web
    forms); legacy ERPNext CRM scheduled for removal in v17.
  - `learn/erpnext/people/11-helpdesk.md` — HD Tickets, SLAs, knowledge
    base (Frappe Helpdesk).
  - `learn/erpnext/people/12-support-portal.md` — customer portal,
    Portal Users, communication.
  - `learn/erpnext/v16/13-studio-flow-insights.md` — Studio mini-apps,
    Flow AI, Insights dashboards in Desk.
  - `learn/erpnext/v16/14-cross-module-flows.md` — forecast → MPS → MRP,
    sales → stock → accounts, production → QC → sales.

### Fixed

- Corrected the legacy ERPNext CRM removal claim: it is scheduled for
  removal in **v17**, not v16 (ERPNext docs, Frappe Blog Nov 2026).
  Fixed in `learn/erpnext/people/10-crm.md` and
  `research/history-2024-2026.md`.
- **Guides**
  - `guides/upgrade-v14-v15-v16.md` — upgrade rules, readiness check,
    backup + restore test, upgrade order, breaking changes v14→v15 and
    v15→v16, patches, staging test plan, rollback, checklists.
  - `guides/go-live-checklist.md` — data import order, opening balances,
    permissions, training, cutover, backups, monitoring, rollback,
    go-live day runbook, tickable checklist.

## v0.1.0-alpha — 2026-11-26

First real content. The beginner path is no longer an outline — it has
lessons you can actually follow.

### Added

- **Apps catalog: procureawesome (176 → 177)** — one keyboard-driven purchasing screen for ERPNext v16 (Purchase Order/Receipt/Invoice, Procurement Profile, per-row trade discount/GST/advance tax/special discount following Pakistan retail practice, last rates + gross profit while entering, optional sale/MRP price update; GPL-3.0, announced 28 Dec 2026, early release, no returns/batch/serial/landed costs yet — test site first) to Procurement (1 → 2).

- **Apps catalog: frappe_agent_guard (144 → 145)** — a governance layer over Frappe v16's built-in MCP server: Agent Profile per agent user, per-DocType Allow / Require Approval / Deny policy, Monitor then Enforce modes, immutable Agent Action Log (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench in Monitor mode first) to AI tools (22 → 23).

- **Learn: Frappe Framework — Level 1 (4 lessons)**
  - `learn/framework/level-1/01-what-is-frappe.md` — Framework vs ERPNext
    vs Frappe Cloud.
  - `learn/framework/level-1/02-bench-sites-apps.md` — bench install, first
    site, first app (v16 commands).
  - `learn/framework/level-1/03-first-doctype.md` — your first DocType:
    fields, field types, layout rules (Section / Column Breaks, 2 fields
    per row, child table in its own section, max 4–5 list columns).
  - `learn/framework/level-1/04-desk-list-form.md` — Desk, List View,
    Form View: how users actually work.
- **Learn: ERPNext — Core modules (4 lessons)**
  - `learn/erpnext/core/01-accounting.md` — Chart of Accounts, GL,
    invoicing, payments, tax.
  - `learn/erpnext/core/02-stock-inventory.md` — warehouses, batches,
    serials, FEFO, valuation.
  - `learn/erpnext/core/03-selling.md` — quotations, sales orders,
    delivery, pricing.
  - `learn/erpnext/core/04-buying.md` — purchase orders, receipts,
    supplier workflow (three-way match).
  - Every module lesson ends with a real use case and a "How we can use it"
    line for NexTash / client work.
- **Guides**
  - `guides/common-mistakes.md` — field layout, hooks in the wrong place,
    permission mistakes, performance mistakes (N+1, missing indexes),
    ledger/stock rules, plus a pre-ship checklist.
- **Research — complete as of 26 Nov 2026**
  - `research/history-2024-2026.md` — 18 major changes, Nov 2024–Nov 2026.
  - `research/apps-catalog.md` — 66 useful apps in 11 categories, each
    category in its own file under `research/apps-catalog/`.

## v0.1.0 — 2026-11-26

Skeleton live: README, learn outlines (21 framework topics, 14 ERPNext
modules), guides outline, CONTRIBUTING, research history + 66-app catalog.
No lessons yet — outlines only.
