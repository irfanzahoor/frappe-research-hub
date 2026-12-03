# POS & Retail — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 10 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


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

---
