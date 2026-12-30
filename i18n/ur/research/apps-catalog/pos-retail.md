# POS & Retail — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 15 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### POSNext — modern offline POS for ERPNext (Vue 3)
- **What/why:** tez billing, multiple payments, discounts, offline mode, touchscreen UI, split payments, coupons/gift cards, shift cash reconciliation — sab se credible built-in POS replacement.
- **Hum isay kaise istemal kar sakte hain:** retail aur pharmacy clients ke liye isay hamara default POS offer banayein — offline mode un jagah par khud bik jata hai jahan internet unreliable hai, aur shift reconciliation se manual till counting khatam ho jati hai.
- **GitHub:** https://github.com/BrainWise-DEV/POSNext — `bench get-app https://github.com/BrainWise-DEV/POSNext` (ERPNext v15+, free AGPL-3.0)

### POS Prime — modern POS, zero ERPNext modifications (v14/v15/v16)
- **What/why:** modern Vue 3 POS jo sirf standard DocTypes use karta hai — na custom fields, na DocTypes, install/uninstall saaf tareeqe se hota hai, is liye upgrades saaf rehte hain.
- **Hum isay kaise istemal kar sakte hain:** risk-averse clients aur abhi bhi v14 par chalne wale clients ko propose karein — "zero core changes" woh line hai jo upgrade breakage se pareshan owners se haan karwa leti hai.
- **GitHub:** https://github.com/ravindu2012/pos-prime — `bench get-app https://github.com/ravindu2012/pos-prime` (v14/v15/v16, free)

### POS Awesome — open-source POS (Vue.js + Vuetify)
- **What/why:** established community POS — widely deployed, is liye client teams isay pehle se janti hain.
- **Hum isay kaise istemal kar sakte hain:** jab kisi client ya unke staff ko POS Awesome pehle se kisi site se pata ho to isay use karein — koi retraining nahi. v15 sites ke liye V15 fork use karein.
- **GitHub:** https://github.com/yrestom/POS-Awesome — `bench get-app https://github.com/yrestom/POS-Awesome` · V15 fork: https://github.com/defendicon/POS-Awesome-V15

### TailPOS — offline-first POS
- **What/why:** un shops ke liye simple offline-first POS jahan internet unreliable hai.
- **Hum isay kaise istemal kar sakte hain:** chhoti shops ke liye fallback ke tor par rakhein jahan POSNext zyada heavy lagay — lekin pehle verify karein: last activity Oct 2022 note hui thi, ho sakta hai unmaintained ho. Sirf staging test ke baad propose karein.
- **GitHub:** https://github.com/bailabs/tailpos — `bench get-app https://github.com/bailabs/tailpos`

### X POS — offline-first POS, web / PWA / Electron
- **What/why:** tez, keyboard-driven, mukammal offline POS, desktop (Electron) app ke tor par bhi deploy ho sakta hai.
- **Hum isay kaise istemal kar sakte hain:** retail/restaurant counters ko offer karein jo browser tab ki bajaye asli desktop till app chahte hain.
- **GitHub:** https://github.com/kodlyft/xpos — `bench get-app https://github.com/kodlyft/xpos.git`

### mypos — POS for coffee shop chains on Frappe/ERPNext v16
- **What/why:** native POS Invoices par full counter operation — Price List se menu, sizes aur paid toppings, takeaway/dine-in, loyalty, kitchen screen, table cards, QR self-ordering, customer display aur order-status TV board; ek install kai branches chala sakta hai.
- **Hum isay kaise istemal kar sakte hain:** cafes, juice bars aur chhoti restaurant chains ko complete, documented POS offer karein — accounting saaf rehti hai kyun ke ye native POS Invoices par banta hai.
- **GitHub:** https://github.com/bvt1207/mypos — `bench get-app https://github.com/bvt1207/mypos.git --branch version-16` (MIT; payments Vietnam-specific VietQR/SePay hain — Pakistani banks/QR ke liye badalne honge)

### servepos — open-source restaurant POS for ERPNext (Frappe app + desktop + waiter app)
- **What/why:** restaurant POS — Frappe app (41 doctypes) plus Windows/macOS desktop POS aur Android waiter app, guest menu aur QR ordering ke saath; desktop releases pehle se v2.19.3 par hain.
- **Hum isay kaise istemal kar sakte hain:** restaurant clients ke liye poora flow wala credible package (tables, kitchen, payments, guest menu), sirf ek web screen nahi.
- **GitHub:** https://github.com/badeeltechnology/servepos — `bench get-app https://github.com/badeeltechnology/servepos --branch version-16` (AGPL-3.0; desktop POS aur waiter APK README se)

### clover-payment — Clover card payments for ERPNext POS
- **What/why:** standard POS card payments ko Clover terminals ki taraf bhejta hai (Canada, REST Pay Display via Clover Cloud), ERPNext core files edit kiye baghair.
- **Hum isay kaise istemal kar sakte hain:** jo retail client pehle se Clover par hai, us ke liye POS screen aur card terminal ke darmiyan ka loop band ho jata hai — pehle pilot karein, abhi test status mein hai.
- **GitHub:** https://github.com/LeoKogan/clover-payment — `bench get-app https://github.com/LeoKogan/clover-payment.git` (MIT; v0.2.0-test — abhi sirf test site ke liye)

### erpnext_sci (mx51_sci) — Australian EFTPOS terminal integration for ERPNext POS
- **What/why:** ERPNext POS ko Australian EFTPOS terminals se jorta hai, mx51 ke zariye (jaise CommBank Smart Sync, Westpac Presto).
- **Hum isay kaise istemal kar sakte hain:** kisi bhi Australian retail ya hospitality client ke liye tayyar jawab — card-terminal integration aksar POS rollouts mein missing piece hota hai.
- **GitHub:** https://github.com/shodgson/erpnext_sci — `bench get-app https://github.com/shodgson/erpnext_sci.git --branch develop` (MIT; sirf Australia, `develop` branch se install karein)

### frappe_van_sales — ERPNext v15/v16 ke liye van-sales backend API
- **What/why:** Van Sales Flutter app ka backend — token-auth login, POS Profile access, aik call mein bootstrap (items, images, prices, stock) aur order sync, taake delivery rep ki van route ERPNext data par chale.
- **Hum isay kaise istemal kar sakte hain:** is ke saath aik chhota Flutter front end bana kar FMCG/distribution clients ko route-sales package offer karein — orders, stock aur pricing seedha ERPNext se, paper route sheets ke baghair.
- **GitHub:** https://github.com/hafeesk/frappe_van_sales — `bench get-app https://github.com/hafeesk/frappe_van_sales` (koi licence nahi likhi; sirf backend — companion Flutter app chahiye)

### tillpost — chhoti clothing shops ke liye offline-first POS (Android + Linux counter, ERPNext backend)
- **What/why:** chhoti clothing shops ke liye offline-first POS — aik Flutter codebase se Android phone app aur Linux counter app, backend ERPNext. Offline selling (outbox, kabhi double count nahi), photos wali offline catalog, camera barcode scan, Bluetooth label printing; counter par keyboard-first selling, held carts, discounts, split payment, bKash/Nagad mobile payments SMS se match, landed costs wali purchasing, customers/loyalty/halkhata credit, cash shifts aur reports. Asli bookkeeping ERPNext karta hai.
- **Hum isay kaise istemal kar sakte hain:** retail aur clothing clients ko "bina internet ke chalne wala POS" package offer karein — meeting mein Docker demo shop chalayein, fixed setup price dein; bKash/Nagad matching wohi pattern hai jo JazzCash/Easypaisa flow ke liye chahiye hoga.
- **GitHub:** https://github.com/sbferdous/tillpost — direct `bench get-app` nahi (Frappe app `backend/` mein hai); demo shop `docker compose up -d` se (GPL-3.0; Bangladesh ki aik family clothing shop mein Nov 2026 se production mein chal raha hai — bKash/Nagad Bangladesh ki mobile money hai, JazzCash/Easypaisa ke liye adapt karna kaam hai; pehle dev bench par test karein)

### Rx Delivery (rx_delivery) — ERPNext par pharmacy deliveries, till se door tak
- **What/why:** pharmacy deliveries ke liye aik Frappe app: har order ke liye aik Rx Delivery (Sales Invoice, Delivery Note ya Sales Order se), zone ke hisab se dispatch board, courier driver page Call/WhatsApp/Map aur Delivered/Not-delivered recording ke saath (offline bhi kaam karta hai), cash-up jo har courier ko Purchase Invoice aur Journal Entry se settle karta hai (Pay on Delivery account clear ho jata hai), customers ko WhatsApp messages, aur Deliveries + Courier Performance reports. Controlled drugs aur cold-chain flags bhi hain.
- **Hum isay kaise istemal kar sakte hain:** pharmacy, retail aur restaurant clients ko jo pehle se POS chala rahe hain, "deliveries in ERPNext" package offer karein — riders ko driver page, dispatch ko board, aur cash-up se har courier ka din ledger mein close; Pakistan adaptation (MoMo ki jagah JazzCash/Easypaisa, GhanaPost GPS ki jagah local address fields) paid kaam ke tor par scope karein.
- **GitHub:** https://github.com/AlexanderApps/rx_delivery — `bench get-app https://github.com/AlexanderApps/rx_delivery.git` (koi licence file nazar nahi aa rahi; jaisa likha hai Ghana-specific hai — MoMo, GhanaPost GPS, Bolt/Yango; README mein mentioned `rx_setup` companion public nahi hai, is liye us ki Guide features available nahi; pehle dev bench par test karein)

---

### Helcim Integration — ERPNext v16 POS ke liye card-present payments
- **What/why:** standard ERPNext v16 Desk POS mein Helcim Payment Hardware API (Smart Terminal / Card Reader Gen 3) se tap/chip/PIN payments; har till ek Helcim Terminal row hai jo POS Profile se linked hai, sirf card wala hissa reader ko jata hai, approval par amount + Helcim transactionId reference_no mein bhar jata hai, decline/cancel par invoice draft reh jati hai. v0.1.0, pehli store CAD.
- **Hum isay kaise istemal kar sakte hain:** Canada/US retail clients ke liye jo alag card machine ke bajaye ERPNext POS ke andar tap-to-pay chahte hain; local payment-terminal integration quote karne ke liye reference pattern bhi hai.
- **GitHub:** https://github.com/LeoKogan/helcim_integration — `bench get-app https://github.com/LeoKogan/helcim_integration` (MIT; brand-new 12 Dec 2026, 0 stars, v0.1.0 — Helcim hardware/account chahiye, sirf Canada/US)

### DayBox Adapter (daybox_adapter) — ERPNext v16 ke liye native desktop POS till
- **What/why:** server-side Frappe app jo DayBox native desktop POS till (aaj macOS) ko ERPNext v16 se jodti hai — site ke against live sale, payment aur shift close hota hai, aur sales normal Sales Invoices aur POS Opening/Closing Entries ban kar aati hain; Mac app mein one-click demo shop, wahi demo Docker se bhi chalta hai.
- **Hum isay kaise istemal kar sakte hain:** un retail clients ko demo dein jinhein browser POS counter hardware par bhari lagta hai — native till, standard ERPNext documents, koi parallel sales ledger nahi; pehle staging par ek counter pilot karein.
- **GitHub:** https://github.com/tridz-dev/daybox_adapter — `bench get-app https://github.com/tridz-dev/daybox_adapter` (GPL-3.0; bilkul nayi 27 Dec 2026, 0 stars; till aaj sirf macOS hai aur alag download hai; Frappe Cloud custom apps ke liye private bench chahiye)

### foss_price_tags — goods receipt par markup repricing + price tags/labels
- **Kya hai / kyun faida:** AGPL-3.0 ERPNext v16 app (30 Dec 2026 ko bana): har Item Group par Markup % set karein, Purchase Receipt submit hote hi default price list ki selling price cost x (1 + markup) ho jati hai (VAT ke saath/bagair rules ke saath), aur Price Tag 65x37 sheets aur Label 58x40 barcode roll labels print hote hain; jahan tax ki wajah se tag price ghalat ho sakti ho, wahan print refuse ho jata hai.
- **Hum isay kaise use kar sakte hain:** retail/trading demo — purchase aaye, shelf price aur tags usi flow mein update ho jayein, manual price-list editing khatam. Pehle client se agree karein ke price neeche bhi jati hai aur receipt cancel karne se purani price wapas nahi aati; pehle staging, barcode PDFs ke liye Chromium chahiye.
- **GitHub:** https://github.com/tasmail/foss_price_tags — `bench get-app https://github.com/tasmail/foss_price_tags`
