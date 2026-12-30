# POS & Retail — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 15 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### POSNext — modern offline POS for ERPNext (Vue 3)
- **What/why:** fast billing, multiple payments, discounts, offline mode, touchscreen UI, split payments, coupons/gift cards, shift cash reconciliation — the most credible built-in POS replacement.
- **How we can use it:** make it our default POS offer for retail and pharmacy clients — offline mode sells itself where internet is unreliable, and shift reconciliation replaces manual till counting.
- **GitHub:** https://github.com/BrainWise-DEV/POSNext — `bench get-app https://github.com/BrainWise-DEV/POSNext` (ERPNext v15+, free AGPL-3.0)

### POS Prime — modern POS, zero ERPNext modifications (v14/v15/v16)
- **What/why:** modern Vue 3 POS using only standard DocTypes — no custom fields or DocTypes, installs/uninstalls cleanly, so upgrades stay clean.
- **How we can use it:** propose it to risk-averse clients and clients still on v14 — "zero core changes" is the line that gets a yes from owners worried about upgrade breakage.
- **GitHub:** https://github.com/ravindu2012/pos-prime — `bench get-app https://github.com/ravindu2012/pos-prime` (v14/v15/v16, free)

### POS Awesome — open-source POS (Vue.js + Vuetify)
- **What/why:** the established community POS — widely deployed, so client teams already know it.
- **How we can use it:** use it when a client or their staff already knows POS Awesome from a previous site — no retraining. For v15 sites use the V15 fork.
- **GitHub:** https://github.com/yrestom/POS-Awesome — `bench get-app https://github.com/yrestom/POS-Awesome` · V15 fork: https://github.com/defendicon/POS-Awesome-V15

### TailPOS — offline-first POS
- **What/why:** simple offline-first POS for shops with unreliable internet.
- **How we can use it:** keep as a fallback for small shops where POSNext feels too heavy — but verify first: last activity noted Oct 2022, may be unmaintained. Only propose after a staging test.
- **GitHub:** https://github.com/bailabs/tailpos — `bench get-app https://github.com/bailabs/tailpos`

### X POS — offline-first POS, web / PWA / Electron
- **What/why:** fast, keyboard-driven, fully offline POS, also deployable as a desktop (Electron) app.
- **How we can use it:** offer it to retail/restaurant counters that want a real desktop till app rather than a browser tab.
- **GitHub:** https://github.com/kodlyft/xpos — `bench get-app https://github.com/kodlyft/xpos.git`

### mypos — POS for coffee shop chains on Frappe/ERPNext v16
- **What/why:** full counter operation on native POS Invoices — menu by Price List with sizes and paid toppings, takeaway/dine-in, loyalty, kitchen screen, table cards, QR self-ordering, customer display and order-status TV board; one install serves many branches.
- **How we can use it:** offer it to cafes, juice bars and small restaurant chains as a complete, documented POS — accounting stays clean because it builds on native POS Invoices.
- **GitHub:** https://github.com/bvt1207/mypos — `bench get-app https://github.com/bvt1207/mypos.git --branch version-16` (MIT; payments are Vietnam-specific VietQR/SePay — swap for Pakistani banks/QR)

### servepos — open-source restaurant POS for ERPNext (Frappe app + desktop + waiter app)
- **What/why:** restaurant POS — the Frappe app (41 doctypes) plus a Windows/macOS desktop POS and an Android waiter app, with guest menu and QR ordering; desktop releases already at v2.19.3.
- **How we can use it:** a credible whole-flow package for restaurant clients (tables, kitchen, payments, guest menu) instead of just a web screen.
- **GitHub:** https://github.com/badeeltechnology/servepos — `bench get-app https://github.com/badeeltechnology/servepos --branch version-16` (AGPL-3.0; desktop POS and waiter APK from the README)

### clover-payment — Clover card payments for ERPNext POS
- **What/why:** routes standard POS card payments to Clover terminals (Canada, REST Pay Display via Clover Cloud) without editing ERPNext core files.
- **How we can use it:** for a retail client already on Clover, this closes the loop between the POS screen and the card terminal — pilot it first, it is still in test status.
- **GitHub:** https://github.com/LeoKogan/clover-payment — `bench get-app https://github.com/LeoKogan/clover-payment.git` (MIT; v0.2.0-test — test site only for now)

### erpnext_sci (mx51_sci) — Australian EFTPOS terminal integration for ERPNext POS
- **What/why:** connects ERPNext POS with Australian EFTPOS terminals powered by mx51 (e.g. CommBank Smart Sync, Westpac Presto).
- **How we can use it:** the ready answer for any Australian retail or hospitality client — card-terminal integration is the missing piece in most POS rollouts.
- **GitHub:** https://github.com/shodgson/erpnext_sci — `bench get-app https://github.com/shodgson/erpnext_sci.git --branch develop` (MIT; Australia-only, install from `develop`)

### frappe_van_sales — van-sales backend API for ERPNext v15/v16
- **What/why:** the backend for a Van Sales Flutter app — token-auth login, POS Profile access, one-call bootstrap (items, images, prices, stock) and order sync, so a delivery rep's van route runs off ERPNext data.
- **How we can use it:** pair it with a small Flutter front end and offer it as a route-sales package to FMCG/distribution clients — orders, stock and pricing straight from ERPNext, no paper route sheets.
- **GitHub:** https://github.com/hafeesk/frappe_van_sales — `bench get-app https://github.com/hafeesk/frappe_van_sales` (no licence stated; backend only — needs the companion Flutter app)

### tillpost — offline-first POS for small clothing shops (Android + Linux counter, ERPNext backend)
- **What/why:** offline-first POS for small clothing shops — an Android phone app and a Linux counter app from one Flutter codebase, with ERPNext as the backend. Sells offline (outbox, never counted twice), offline catalog with photos, camera barcode scan, Bluetooth label printing; counter does keyboard-first selling, held carts, discounts, split payment, bKash/Nagad mobile payments matched from SMS, purchasing with landed costs, customers/loyalty/halkhata credit, cash shifts and reports. ERPNext does the real bookkeeping.
- **How we can use it:** offer retail and clothing clients a "POS that works without internet" package — run the Docker demo shop in the meeting, price it as a fixed setup; the bKash/Nagad matching is the pattern a JazzCash/Easypaisa flow would follow.
- **GitHub:** https://github.com/sbferdous/tillpost — no direct `bench get-app` (the Frappe app is in `backend/`); demo shop via `docker compose up -d` (GPL-3.0; running in production in a family clothing shop in Bangladesh since Nov 2026 — bKash/Nagad are Bangladesh mobile money, adapting to JazzCash/Easypaisa is work, not a given; test on a dev bench first)

### Rx Delivery (rx_delivery) — pharmacy deliveries on ERPNext, from the till to the door
- **What/why:** a Frappe app for pharmacy deliveries: one Rx Delivery per order (from a Sales Invoice, Delivery Note or Sales Order), a dispatch board by zone, a courier driver page with Call/WhatsApp/Map and Delivered/Not-delivered recording (offline-capable), cash-up that settles each courier with a Purchase Invoice and a Journal Entry clearing the Pay on Delivery account, WhatsApp messages to customers, and Deliveries + Courier Performance reports. Controlled-drug and cold-chain flags included.
- **How we can use it:** offer pharmacy, retail and restaurant clients that already run POS a "deliveries in ERPNext" package — riders get the driver page, dispatch sees the board, cash-up closes each courier's day in the ledger; scope the Pakistan adaptation (JazzCash/Easypaisa instead of MoMo, local address fields instead of GhanaPost GPS) as the paid part of the job.
- **GitHub:** https://github.com/AlexanderApps/rx_delivery — `bench get-app https://github.com/AlexanderApps/rx_delivery.git` (no licence file visible; Ghana-specific as written — MoMo, GhanaPost GPS, Bolt/Yango; the `rx_setup` companion mentioned in the README is not public, so its Guide features are unavailable; test on a dev bench first)

---

### Helcim Integration — card-present POS payments for ERPNext v16
- **What/why:** tap/chip/PIN payments in standard ERPNext v16 Desk POS via Helcim's Payment Hardware API (Smart Terminal / Card Reader Gen 3); each till is a Helcim Terminal row linked to a POS Profile, only the card portion goes to the reader, approval fills amount + Helcim transactionId as reference_no, decline/cancel leaves the invoice as a draft. v0.1.0, first store CAD.
- **How we can use it:** for Canada/US retail clients who want tap-to-pay inside ERPNext POS instead of a separate card machine; also a reference pattern for quoting a local payment-terminal integration.
- **GitHub:** https://github.com/LeoKogan/helcim_integration — `bench get-app https://github.com/LeoKogan/helcim_integration` (MIT; brand-new 12 Dec 2026, 0 stars, v0.1.0 — needs Helcim hardware/account, Canada/US only)

### DayBox Adapter (daybox_adapter) — native desktop POS till for ERPNext v16
- **What/why:** server-side Frappe app connecting the DayBox native desktop POS till (macOS today) to ERPNext v16 — sells, takes payments and closes shifts live against the site, sales landing as normal Sales Invoices and POS Opening/Closing Entries; one-click demo shop in the Mac app, same demo via Docker.
- **How we can use it:** demo it to retail clients who find the browser POS heavy on counter hardware — native till, standard ERPNext documents, no parallel sales ledger; pilot one counter on staging first.
- **GitHub:** https://github.com/tridz-dev/daybox_adapter — `bench get-app https://github.com/tridz-dev/daybox_adapter` (GPL-3.0; brand-new 27 Dec 2026, 0 stars; till is macOS-only today and a separate download; Frappe Cloud custom apps need a private bench)

### foss_price_tags — markup repricing on goods receipt + price tags/labels
- **What/why:** AGPL-3.0 ERPNext v16 app (created 30 Dec 2026): Markup % per Item Group reprices the default price list on Purchase Receipt submit (cost x (1 + markup), with/without VAT rules), and prints Price Tag 65x37 sheets and Label 58x40 barcode roll labels; printing is refused where tax would make the tag price wrong.
- **How we can use it:** retail/trading demo — purchase arrives, shelf price and tags update in the same flow instead of manual price-list editing. Agree first that prices drop as well as rise and cancelling a receipt does not restore the old price; staging first, barcode PDFs need Chromium.
- **GitHub:** https://github.com/tasmail/foss_price_tags — `bench get-app https://github.com/tasmail/foss_price_tags`
