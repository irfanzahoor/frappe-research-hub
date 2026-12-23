# Integrations — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 29 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### Frappe WhatsApp Suite — WhatsApp Business API + chat UI + chatbot (3 apps)
- **What/why:** three free apps that work together — WhatsApp Business Cloud API (direct via Meta, no middleman), a chat UI inside Desk, and a chatbot with keyword triggers and AI fallback.
- **How we can use it:** make it our standard WhatsApp offer — order updates, invoice alerts and support chats from inside ERPNext, no paid middleman. Demo the in-Desk chat UI to trading/distribution clients; it replaces the shared phone their sales team passes around.
- **GitHub:** https://github.com/shridarpatil/frappe_whatsapp · https://github.com/shridarpatil/whatsapp_chat · https://github.com/shridarpatil/frappe_whatsapp_chatbot — `bench get-app` each repo (all three on Frappe Cloud Marketplace)

### WABA Integration — WhatsApp Business Cloud API (official Frappe)
- **What/why:** the official Frappe WhatsApp route — the conservative choice when a client wants Frappe-maintained code.
- **How we can use it:** propose it when a client insists on official code; use the community suite above when they also want the chat UI and chatbot.
- **GitHub:** https://github.com/frappe/waba_integration — `bench get-app https://github.com/frappe/waba_integration`

### Payment Core — provider-neutral payment layer (Aerele)
- **What/why:** shared foundation for payment integrations — references, transaction lifecycle, settlement, payment pages, idempotency — so checkout/webhook code is not rewritten per gateway.
- **How we can use it:** adopt it as the foundation for every payment integration we build — payment work becomes repeatable instead of custom per client.
- **GitHub:** https://github.com/aerele/payment-core — `bench get-app https://github.com/aerele/payment-core --branch develop` (Frappe/ERPNext v16, free MIT)

### Stripe Payment — Stripe gateway on Payment Core (Aerele)
- **What/why:** hosted checkout, 3D Secure, subscriptions, signed webhooks — the modern Stripe route for Frappe/ERPNext.
- **How we can use it:** offer it to clients taking international payments/subscriptions through Stripe. Note: Stripe is not available locally in Pakistan, so this fits exporters and Gulf/UK/US-facing businesses, not local PKR collection.
- **GitHub:** https://github.com/aerele/stripe-payment — `bench get-app https://github.com/aerele/stripe-payment --branch develop` (requires Payment Core, free MIT)

### Razorpay Integration — Razorpay payments (official Frappe)
- **What/why:** the standard gateway for Indian clients — UPI/cards through Razorpay, wired into ERPNext Payment Requests.
- **How we can use it:** offer it to Indian clients (or Pakistani exporters selling into India) taking online payments.
- **GitHub:** https://github.com/frappe/razorpay_integration — `bench get-app https://github.com/frappe/razorpay_integration`

### Multi Payment Gateway — payment-choice page for the Webshop
- **What/why:** lists every enabled gateway (Razorpay, Stripe, PayPal, Braintree, Paytm, GoCardless, Cashfree, PayU, COD, bank transfer) at Webshop checkout instead of forcing one.
- **How we can use it:** add it to every Webshop build where the client wants to offer more than one payment option — a small add-on that removes a real checkout objection.
- **GitHub:** https://github.com/Kalvyai-erpnext/ki_erp_multi_payment — `bench get-app https://github.com/Kalvyai-erpnext/ki_erp_multi_payment --branch version-16` (ERPNext 16 only, free MIT)

### ERPNext Shipping — Packlink / LetMeShip / SendCloud shipping
- **What/why:** turns delivery notes into booked shipments with labels and rates instead of a separate shipping portal.
- **How we can use it:** offer it to e-commerce/retail clients who book shipments in a separate portal today — it closes the loop between selling and dispatch.
- **GitHub:** https://github.com/frappe/erpnext-shipping — `bench get-app https://github.com/frappe/erpnext-shipping`

### Twilio Integration — SMS/voice/WhatsApp via Twilio (official Frappe)
- **What/why:** the established SMS route for OTPs, order alerts and reminders when WhatsApp alone is not enough.
- **How we can use it:** use it for OTPs and delivery confirmations where SMS is still needed; Twilio charges per message, so price it into the client's running costs.
- **GitHub:** https://github.com/frappe/twilio-integration — `bench get-app https://github.com/frappe/twilio-integration`

### MSG91 Integration — MSG91 SMS gateway
- **What/why:** direct gateway app for MSG91, a widely used SMS provider in India.
- **How we can use it:** offer it to Indian clients already on MSG91 — SMS alerts on their existing provider and rates.
- **GitHub:** https://github.com/dhwani-ris/frappe_msg91_integration — `bench get-app https://github.com/dhwani-ris/frappe_msg91_integration`

### Frappe Microsoft 365 — Outlook / Teams / OneDrive sync
- **What/why:** two-way Outlook calendar sync, Teams meetings from Frappe Events, transcripts/recordings, Outlook mail over OAuth, Microsoft sign-in.
- **How we can use it:** offer it to corporate clients who live in Outlook/Teams — calendar and mail sync removes the "ERP is a separate island" objection.
- **GitHub:** https://github.com/Bizmap-Technologies-Pvt-Ltd/frappe_microsoft365 — `bench get-app https://github.com/Bizmap-Technologies-Pvt-Ltd/frappe_microsoft365` (Frappe v15/v16)

### ALYF Banking — bank integration & reconciliation (EBICS)
- **What/why:** bank feeds via EBICS plus a modern Bank Reconciliation tool — beats manual statement imports.
- **How we can use it:** only after verifying its status — Awesome Frappe flags this repo as "Archived", so test on staging first and do not promise it to a client until confirmed working.
- **GitHub:** https://github.com/alyf-de/banking — `bench get-app https://github.com/alyf-de/banking`

### automatisierungsbote — rules-based bookkeeping automation for ERPNext 16 (bank + PayPal)
- **What/why:** automates business transactions by fixed rules — uncertain decisions land in a review queue and every decision is recorded in a log; first pack books from bank and PayPal data (transfers, invoice payments, fees, authority and payroll payments).
- **How we can use it:** the automation clients ask for most — bank/PayPal booking with a human review queue and an audit log instead of a black box; test it now, sell it once it leaves construction.
- **GitHub:** https://github.com/encircle360-oss/automatisierungsbote — `bench get-app https://github.com/encircle360-oss/automatisierungsbote.git` (AGPL-3.0; under construction — test sites only, not production yet)

### GoHighLevel Connector — two-way GoHighLevel ↔ Frappe/ERPNext contact sync
- **What/why:** two-way contact sync between GoHighLevel (leads, tags, owners, conversations) and Frappe/ERPNext (customers, quotes, invoices, projects) — names, email, phone and address sync both ways with a conflict policy, without either side overwriting the other's business data.
- **How we can use it:** test it on a dev bench against a GoHighLevel trial, then sell it as a fixed-price "GoHighLevel ↔ ERPNext sync" service to agency clients — the sync itself is the demo.
- **GitHub:** https://github.com/Get-Growth-Venture/gohighlevel_app — `bench get-app https://github.com/Get-Growth-Venture/gohighlevel_app` (MIT; hours old, 0 stars — test on a dev bench first)

### Shopify Integration — standalone Shopify connector, now GraphQL (Aerele)
- **What/why:** connects ERPNext with Shopify over GraphQL with webhooks — orders, invoices, payments and delivery notes flow in the moment Shopify records them; items and stock publish back to Shopify locations; historical order import and multi-store support. GPL-3.0.
- **How we can use it:** quote it as a packaged Shopify ↔ ERPNext offer (fixed scope, fixed price) for any client selling on Shopify — the modern replacement for the old bundled REST connector.
- **GitHub:** https://github.com/aerele/shopify — `bench get-app https://github.com/aerele/shopify.git --branch develop` (needs Ecommerce Core first; install `ecommerce_core` before `shopify_integration`)

### Unicommerce Integration — standalone Unicommerce Uniware connector (Aerele)
- **What/why:** connects ERPNext with Unicommerce Uniware — catalogue and stock push to every channel, order/invoice/fulfilment import, cancellations and RTO/returns with draft Credit Notes, shipment manifests, and GRN upload. GPL-3.0.
- **How we can use it:** offer it to sellers on Indian marketplaces already running Uniware — ERPNext becomes their back office without double entry.
- **GitHub:** https://github.com/aerele/unicommerce — `bench get-app https://github.com/aerele/unicommerce.git --branch develop` (needs Ecommerce Core first)

### Ecommerce Core — shared foundation for the standalone ecommerce connectors (Aerele)
- **What/why:** the shared foundation the Shopify and Unicommerce apps sit on — product mapping, integration logs, warehouse mapping, inventory sync, scheduling, customer/address mapping and shared tax/pricing utilities. GPL-3.0.
- **How we can use it:** adopt it as the base for any future ecommerce connector we build (WooCommerce, Daraz) — the next integration becomes a week of work instead of a month.
- **GitHub:** https://github.com/aerele/ecommerce-core — `bench get-app https://github.com/aerele/ecommerce-core --branch develop` (not a connector by itself — install a connector app after it)

### erpnext-shipping-integrations — PostNL shipping labels from the Delivery Note
- **What/why:** creates carrier shipping labels directly from ERPNext, starting with PostNL for parcels to the Netherlands, Belgium and Germany via the official PostNL APIs — one-click label from the Delivery Note, bulk print runs for a thermal (A6) printer, void and reprint, tracking polled back into ERPNext, return labels. Carrier-neutral — other apps can add carriers and subscribe to its shipping events. MIT.
- **How we can use it:** quote it for Europe-facing ecommerce clients shipping from NL/BE/DE; use the carrier-neutral event design as the template for adding a Pakistani carrier (TCS, Leopards, M&P) the same way.
- **GitHub:** https://github.com/candemiralp/erpnext-shipping-integrations — `bench get-app https://github.com/candemiralp/erpnext-shipping-integrations` (PostNL only for now, NL/BE/DE only — a Europe-facing offer, not a Pakistan one)

### express_tally — Tally Prime → ERPNext migration (masters + transactions)
- **What/why:** migrates data from Tally Prime to ERPNext over the Frappe REST API — masters (Account, Customer, Supplier, Contact, Address) and transactions (Purchase Invoice, Sales Invoice, Payment Entry, Journal Entry), driven by TDL files loaded in Tally Prime. A fixed fork of laxmantandon/express_tally.
- **How we can use it:** test the full migration on a Tally Prime trial company, then sell it as a fixed-price "Tally → ERPNext migration" service — the most repeatable lead source in the Pakistan/India market.
- **GitHub:** https://github.com/omthakuralera/express_tally — `bench get-app https://github.com/omthakuralera/express_tally` (a fork — the README's install command still points at the original; needs india-compliance installed first)

### ZoomOps — multi-account Zoom meetings + webinars from Frappe Desk
- **What/why:** manage meetings and webinars across about 10 separate Zoom accounts from Desk — schedule, edit and cancel; two-way sync; attendance tracking; audit trail of every Zoom API call and meeting change. One DocType holds meetings and webinars; panelists with personal join links; registration with approve/deny in bulk. Server-to-Server OAuth per account, encrypted secrets. Built for Frappe v15, also targets v16.
- **How we can use it:** schedule training sessions and client demos from Desk with attendance next to the customer record — offer it as the "training & webinar" workflow in the next service-client proposal.
- **GitHub:** https://github.com/sharif-basha/zoomops — `bench get-app https://github.com/sharif-basha/zoomops` (MIT; brand-new, 0 stars — test on a dev bench first; needs a Zoom Server-to-Server OAuth app per account)

### Frappe S3 Integration — S3-compatible attachment storage (AWS S3, R2, MinIO, B2)
- **What/why:** offloads attachments to S3-compatible storage with zero core modifications — native hooks, DocType include/exclude lists, multipart upload for files ≥ 8 MB, two-way migration (Local ↔ S3), private files behind Frappe permission checks + short-lived pre-signed URLs, audit logging, and a settings dashboard with live counts. Cloudflare R2 and custom CDN support for zero-egress delivery.
- **How we can use it:** offer it as an infra add-on to clients whose backups ballooned because of attachments — move files to cheap object storage (R2's zero egress keeps running costs near zero) and keep database backups fast; use it on NexTash's own demo benches too.
- **GitHub:** https://github.com/b0yx/frappe_s3_integration — `bench get-app https://github.com/b0yx/frappe_s3_integration` (MIT; brand-new, 0 stars — Frappe v16, Python 3.14+, has CI; a different, fuller-featured app than the official frappe/s3-attachment already listed in Developer tools — test on a dev bench first, and plan the migration of existing local files)

### VEX Pay — payment gateway for ERPNext (Venezuela, VES/USDT)
- **What/why:** adds VEX Pay as a payment gateway to ERPNext v15/v16 — customers pay a Payment Request on VEX Pay's hosted checkout in bolívares or USDT, and ERPNext records the Payment Entry; webhook registered on save plus a 10-minute scheduled check for missed webhooks. v0.1.0 beta, tests included.
- **How we can use it:** Venezuela-only, so not a product for our clients — use it as the reference build for a JazzCash/Easypaisa gateway for Pakistani clients: study the webhook + reconciliation-check pattern before writing gateway code.
- **GitHub:** https://github.com/chuventures/vexpay-erpnext — `bench get-app https://github.com/chuventures/vexpay-erpnext` (MIT; Venezuela-only, beta — needs the `payments` app on the same site; refunds are recorded by hand; read-only mirror, PRs can't be merged there — test with a Test key first)

### frappe-simplefin — US bank feeds into ERPNext via SimpleFIN Bridge
- **What/why:** pulls US/Canadian bank transactions into ERPNext through SimpleFIN Bridge ($15/year, read-only) — auto-creates Bank, GL Account and Bank Account records, inserts settled transactions as submitted Bank Transaction rows straight into the Bank Reconciliation Tool, with dedup, idempotent syncs and balance-checksum fields. A free public demo bridge lets you test the whole flow without bank credentials.
- **How we can use it:** offer it as a fixed-price "automated bank feed" job to any US-based client (or a client with a US entity) — run the demo sync in the meeting, then connect their real SimpleFIN account; separately, study its sync pattern (scheduled sync, dedup keys, checksum fields, reconciled-row protection) before building any Pakistani bank-feed or JazzCash reconciliation feature.
- **GitHub:** https://github.com/KANNAHWORLD/frappe-simplefin — `bench get-app https://github.com/KANNAHWORLD/frappe-simplefin.git` (MIT; brand-new, 0 stars, 1 commit — tested on Frappe v16.62.2 / ERPNext v16.62.0; US/Canadian banks only, no use for Pakistani bank accounts directly — set Sync Start Date to the opening balance date before the first real sync; test on a dev bench first)

### wasal_erpnext — send ERPNext documents to customers on WhatsApp
- **What/why:** sends Sales Invoice, Quotation, Sales Order, Delivery Note and Payment Entry to customers on WhatsApp as a PDF with a message, via the WAsal service. Link the company number once by QR scan (no Meta approval, no templates); auto-send on submit; WhatsApp as a channel in ERPNext Notifications (incl. payment reminders); one number per company; Jinja messages; customer WhatsApp numbers auto-filled; delivery log (sent/delivered/read/failed).
- **How we can use it:** offer it as a fixed-price "invoices on WhatsApp" add-on to trading and services clients — send a test invoice to the client's own phone in the meeting, then switch on auto-send; confirm the WAsal plan and message limits first.
- **GitHub:** https://github.com/UsmanSanawar/wasal_erpnext_whatsapp — `bench get-app --branch version-16 https://github.com/UsmanSanawar/wasal_erpnext_whatsapp` (branches version-14/15/16; MIT; brand-new, 0 stars, 4 commits — depends on the third-party WAsal service, free API key, plans/limits apply; QR-linked sessions can be less stable than the official WhatsApp Business API; test on a dev bench first)

### BOTS4.me Connect — guided setup page connecting ERPNext to BOTS4.me (email orders + payment reminders)
- **What/why:** a guided setup page (`/app/bots4me-connect`) that walks a System Manager through connecting their ERPNext site to BOTS4.me, an external service by TreeLab OÜ (Estonia) — create the integration user with the right roles (including Sales/Purchase Master Manager, or ERPNext hides prices from the API), generate the API key and secret, enter them in BOTS4.me. The app itself has no business logic and makes no network calls; the real services run on BOTS4.me's servers: Mail2ERP (customer orders and RFQs arriving by email — PDF, Excel, scanned images, any language — go into ERPNext) and AutoCASH (finds overdue invoices and sends payment reminders).
- **How we can use it:** offer trading/distribution clients "orders from email, straight into ERPNext" — install the page, walk the three steps in the meeting, feed it a real emailed order and show the Sales Order appearing; do the same for AutoCASH with any client whose receivables are chased by hand. Check BOTS4.me pricing before quoting.
- **GitHub:** https://github.com/support-bots4me/bots4me_connect — `bench get-app https://github.com/support-bots4me/bots4me_connect` (MIT; brand-new, 0 stars, 4 commits — the app is only a setup page; Mail2ERP and AutoCASH run on BOTS4.me's servers and need a BOTS4.me account, pricing not stated; also on the Frappe Cloud Marketplace; requires ERPNext v15/v16; test on a dev bench first)

### MeetFlow — real-time video conferencing inside Frappe, powered by LiveKit
- **What/why:** a Frappe app that adds real-time video conferencing to a site, using LiveKit as the media server — Meeting and Admission DocTypes with admission control for who may join, plus an API layer; standard `bench get-app` install.
- **How we can use it:** test it on a staging bench with a LiveKit server and run one real internal meeting through it — if the flow holds up, offer clients a "join meeting" link on a Helpdesk ticket or training session, with the meeting record next to the customer or project it belongs to.
- **GitHub:** https://github.com/Virus-0000/meetflow-backend — `bench get-app https://github.com/Virus-0000/meetflow-backend --branch main` then `bench --site your-site install-app meetflow` (MIT; brand-new, 0 stars, 1 commit — needs a LiveKit server, self-hosted or LiveKit Cloud; hours old — test on a dev bench first)

### Telegram Approvals & Alerts — approve POs, leave and expenses from Telegram
- **What/why:** a Frappe/ERPNext app bridging ERPNext (Purchase Orders, Sales Invoices, Payment Entries) and HRMS (Leave Applications, Expense Claims) with the Telegram Bot API. Approvers get a Telegram message with inline Approve / Reject buttons — the decision lands back in ERPNext with an audit comment. Also sends a scheduled daily business summary (20:00) and overdue Sales Invoice reminders (09:00), enforces role/permission checks plus Telegram User Mapping, blocks duplicate clicks and replayed callbacks, and keeps a full audit trail with secrets masked. A Mock Telegram API Mode tests everything without a real bot token.
- **How we can use it:** install on a dev bench in Mock Mode, run one PO approval and one Leave approval over Telegram, and record a 60-second screen video of the manager approving from their phone — that video is the pitch for every client whose approvals stall in inboxes; confirm the licence with the author before quoting it.
- **GitHub:** https://github.com/AJFRISNA1219/telegram_approvals_alerts — `bench get-app https://github.com/AJFRISNA1219/telegram_approvals_alerts` then `bench --site your-site install-app telegram_approvals_alerts` (no licence declared — confirm with the author before client work; brand-new, 0 stars — README is Docker-first, ERPNext v15 + HRMS; test on a dev bench in Mock Mode first)
---

### Next FCM — Firebase push notifications from ERPNext
- **What/why:** FCM HTTP v1 push for Frappe/ERPNext v14/v15/v16 — multiple Firebase projects (service-account JSON stored encrypted), device registry linked to any DocType (Customer, Driver, Employee), targeting by user/role/group/device/topic with deduplication, bilingual EN/AR, deep links, scheduled/recurring sends, DocType event rules, dry-run mode and invalid-token cleanup.
- **How we can use it:** standard push layer for every customer/driver/staff mobile app NexTash builds on ERPNext, instead of rebuilding token/targeting plumbing per project.
- **GitHub:** https://github.com/Abdulrhman-Khaled/next_fcm — `bench get-app https://github.com/Abdulrhman-Khaled/next_fcm` (MIT; brand-new 13 Dec 2026, 0 stars, default branch `master` — test with a Firebase test project in dry-run first)

### EasyPost Shipping — carrier rates, labels and tracking in ERPNext via EasyPost
- **What/why:** ERPNext v16 app by UnifyXperts: from a Shipment, fetch all EasyPost carrier rates in one table, buy the label, write carrier + tracking back to Delivery Notes, print one label PDF per parcel, signed tracking webhook, tracking emails, shipping estimates on Quotation/Sales Order — each option opt-in.
- **How we can use it:** pair it with the same author's Shopify Integration for a complete US e-commerce offer — orders in, labels out, tracking to the customer, all inside ERPNext.
- **GitHub:** https://github.com/UnifyXperts/EasyPost_Shipping — `bench get-app https://github.com/UnifyXperts/EasyPost_Shipping --branch version-16` (GPL-3.0; brand-new 15 Dec 2026, 0 stars — use instead of erpnext-shipping, not alongside it; test in EasyPost test mode first)

### ArabyBot — WhatsApp template messages from any document, no code
- **What/why:** MIT app (Frappe/ERPNext v15/v16) sending Meta-approved WhatsApp templates from any document — submitted invoice with PDF link, delivery shipped, payment received, due-date reminders — configured as Desk rules (document + moment + condition + `{field}` values), no code; per-message references stop double-sends and delivery/read/failure is logged.
- **How we can use it:** offer WhatsApp invoice/payment reminders to Pakistani trading/distribution clients as setup + template approval instead of custom code per client; weigh against the official `frappe/whatsapp` route per client.
- **GitHub:** https://github.com/arabybot/frappe-arabybot — `bench get-app https://github.com/arabybot/frappe-arabybot` (brand-new 23 Dec 2026, 0 stars; needs a paid ArabyBot account with Developer tools + Meta-approved templates; `{pdf_link}` is a share link anyone with the message can open until expiry — test on your own number first)
