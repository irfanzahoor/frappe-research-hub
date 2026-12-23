# Integrations — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 29 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### Frappe WhatsApp Suite — WhatsApp Business API + chat UI + chatbot (3 apps)
- **What/why:** teen free apps jo mil kar kaam karti hain — WhatsApp Business Cloud API (direct Meta se, koi middleman nahi), Desk ke andar chat UI, aur keyword triggers aur AI fallback wala chatbot.
- **Hum isay kaise istemal kar sakte hain:** isay apni standard WhatsApp offer bana lein — order updates, invoice alerts aur support chats ERPNext ke andar se, koi paid middleman nahi. Trading/distribution clients ko Desk ke andar wali chat UI demo karein; ye woh shared phone replace kar deta hai jo unki sales team aapas mein ghumati hai.
- **GitHub:** https://github.com/shridarpatil/frappe_whatsapp · https://github.com/shridarpatil/whatsapp_chat · https://github.com/shridarpatil/frappe_whatsapp_chatbot — `bench get-app` each repo (all three on Frappe Cloud Marketplace)

### WABA Integration — WhatsApp Business Cloud API (official Frappe)
- **What/why:** official Frappe WhatsApp tareeqa — conservative choice jab client Frappe-maintained code chahta hai.
- **Hum isay kaise istemal kar sakte hain:** jab client official code par zor de to ye propose karein; jab unhein chat UI aur chatbot bhi chahiye to upar wali community suite use karein.
- **GitHub:** https://github.com/frappe/waba_integration — `bench get-app https://github.com/frappe/waba_integration`

### Payment Core — provider-neutral payment layer (Aerele)
- **What/why:** payment integrations ke liye shared foundation — references, transaction lifecycle, settlement, payment pages, idempotency — taake checkout/webhook code har gateway ke liye dobara na likhna pare.
- **Hum isay kaise istemal kar sakte hain:** har payment integration jo hum banayein, uski foundation ke tor par isay adopt karein — payment ka kaam har client ke liye custom hone ke bajaye repeatable ban jayega.
- **GitHub:** https://github.com/aerele/payment-core — `bench get-app https://github.com/aerele/payment-core --branch develop` (Frappe/ERPNext v16, free MIT)

### Stripe Payment — Stripe gateway on Payment Core (Aerele)
- **What/why:** hosted checkout, 3D Secure, subscriptions, signed webhooks — Frappe/ERPNext ke liye modern Stripe tareeqa.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jo Stripe ke through international payments/subscriptions lete hain. Note: Stripe Pakistan mein locally available nahi hai, is liye ye exporters aur Gulf/UK/US-facing businesses ke liye fit hai, local PKR collection ke liye nahi.
- **GitHub:** https://github.com/aerele/stripe-payment — `bench get-app https://github.com/aerele/stripe-payment --branch develop` (requires Payment Core, free MIT)

### Razorpay Integration — Razorpay payments (official Frappe)
- **What/why:** Indian clients ke liye standard gateway — UPI/cards Razorpay ke through, ERPNext Payment Requests se wired.
- **Hum isay kaise istemal kar sakte hain:** Indian clients ko offer karein (ya Pakistani exporters jo India mein bechte hain) jo online payments lete hain.
- **GitHub:** https://github.com/frappe/razorpay_integration — `bench get-app https://github.com/frappe/razorpay_integration`

### Multi Payment Gateway — payment-choice page for the Webshop
- **What/why:** Webshop checkout par har enabled gateway (Razorpay, Stripe, PayPal, Braintree, Paytm, GoCardless, Cashfree, PayU, COD, bank transfer) list karta hai, ek par majboor karne ke bajaye.
- **Hum isay kaise istemal kar sakte hain:** har Webshop build mein add karein jahan client ek se zyada payment option dena chahta hai — chhota add-on jo checkout ki asli rukawat khatam kar deta hai.
- **GitHub:** https://github.com/Kalvyai-erpnext/ki_erp_multi_payment — `bench get-app https://github.com/Kalvyai-erpnext/ki_erp_multi_payment --branch version-16` (ERPNext 16 only, free MIT)

### ERPNext Shipping — Packlink / LetMeShip / SendCloud shipping
- **What/why:** delivery notes ko labels aur rates ke saath booked shipments mein badal deta hai, alag shipping portal ke bajaye.
- **Hum isay kaise istemal kar sakte hain:** un e-commerce/retail clients ko offer karein jo aaj shipments alag portal mein book karte hain — ye selling aur dispatch ke darmiyan ka loop band kar deta hai.
- **GitHub:** https://github.com/frappe/erpnext-shipping — `bench get-app https://github.com/frappe/erpnext-shipping`

### Twilio Integration — SMS/voice/WhatsApp via Twilio (official Frappe)
- **What/why:** OTPs, order alerts aur reminders ke liye established SMS tareeqa, jab WhatsApp akela kaafi na ho.
- **Hum isay kaise istemal kar sakte hain:** OTPs aur delivery confirmations ke liye use karein jahan SMS abhi bhi chahiye; Twilio har message par charge karta hai, is liye isay client ke running costs mein shamil karke price karein.
- **GitHub:** https://github.com/frappe/twilio-integration — `bench get-app https://github.com/frappe/twilio-integration`

### MSG91 Integration — MSG91 SMS gateway
- **What/why:** MSG91 ke liye direct gateway app, jo India mein widely used SMS provider hai.
- **Hum isay kaise istemal kar sakte hain:** un Indian clients ko offer karein jo pehle se MSG91 par hain — unke existing provider aur rates par SMS alerts.
- **GitHub:** https://github.com/dhwani-ris/frappe_msg91_integration — `bench get-app https://github.com/dhwani-ris/frappe_msg91_integration`

### Frappe Microsoft 365 — Outlook / Teams / OneDrive sync
- **What/why:** two-way Outlook calendar sync, Frappe Events se Teams meetings, transcripts/recordings, OAuth par Outlook mail, Microsoft sign-in.
- **Hum isay kaise istemal kar sakte hain:** un corporate clients ko offer karein jo Outlook/Teams mein rehte hain — calendar aur mail sync "ERP alag island hai" wali objection khatam kar deta hai.
- **GitHub:** https://github.com/Bizmap-Technologies-Pvt-Ltd/frappe_microsoft365 — `bench get-app https://github.com/Bizmap-Technologies-Pvt-Ltd/frappe_microsoft365` (Frappe v15/v16)

### ALYF Banking — bank integration & reconciliation (EBICS)
- **What/why:** EBICS ke through bank feeds aur modern Bank Reconciliation tool — manual statement imports se behtar hai.
- **Hum isay kaise istemal kar sakte hain:** sirf iski status verify karne ke baad — Awesome Frappe is repo ko "Archived" flag karta hai, is liye pehle staging par test karein aur client ko promise na karein jab tak working confirm na ho jaye.
- **GitHub:** https://github.com/alyf-de/banking — `bench get-app https://github.com/alyf-de/banking`

### automatisierungsbote — rules-based bookkeeping automation for ERPNext 16 (bank + PayPal)
- **What/why:** fixed rules se business transactions automate karta hai — jo faisla certain nahi hota woh review queue mein jata hai aur har faisla decision log mein record hota hai; pehla pack bank aur PayPal data se booking karta hai (transfers, invoice payments, fees, authority aur payroll payments).
- **Hum isay kaise istemal kar sakte hain:** yeh woh automation hai jo clients sab se zyada mangte hain — human review queue aur audit log ke saath bank/PayPal booking, black box ki bajaye; abhi test karein, construction se nikalne par bechein.
- **GitHub:** https://github.com/encircle360-oss/automatisierungsbote — `bench get-app https://github.com/encircle360-oss/automatisierungsbote.git` (AGPL-3.0; under construction — sirf test sites, abhi production ke liye nahi)

### GoHighLevel Connector — GoHighLevel ↔ Frappe/ERPNext two-way contact sync
- **What/why:** GoHighLevel (leads, tags, owners, conversations) aur Frappe/ERPNext (customers, quotes, invoices, projects) ke darmiyan two-way contact sync — names, email, phone aur address dono taraf sync hote hain, conflict policy ke saath, kisi bhi side ka business data overwrite kiye baghair.
- **Hum isay kaise istemal kar sakte hain:** GoHighLevel trial ke saath dev bench par test karein, phir agency clients ko fixed-price "GoHighLevel ↔ ERPNext sync" service ke tor par bechein — sync khud demo hai.
- **GitHub:** https://github.com/Get-Growth-Venture/gohighlevel_app — `bench get-app https://github.com/Get-Growth-Venture/gohighlevel_app` (MIT licence; chand ghante purana, 0 stars — pehle dev bench par test karein)

### Shopify Integration — standalone Shopify connector, ab GraphQL (Aerele)
- **What/why:** ERPNext ko Shopify se GraphQL aur webhooks ke zariye jorta hai — orders, invoices, payments aur delivery notes Shopify par record hote hi ERPNext mein aa jate hain; items aur stock wapas Shopify locations par publish hote hain; historical order import aur multi-store support bhi hai. GPL-3.0.
- **Hum isay kaise istemal kar sakte hain:** Shopify par bechne wale kisi bhi client ko packaged Shopify ↔ ERPNext offer dein (fixed scope, fixed price) — purane bundled REST connector ki modern replacement.
- **GitHub:** https://github.com/aerele/shopify — `bench get-app https://github.com/aerele/shopify.git --branch develop` (pehle Ecommerce Core chahiye; `ecommerce_core` ko `shopify_integration` se pehle install karein)

### Unicommerce Integration — standalone Unicommerce Uniware connector (Aerele)
- **What/why:** ERPNext ko Unicommerce Uniware se jorta hai — har channel par catalogue aur stock push, order/invoice/fulfilment import, cancellations aur RTO/customer returns draft Credit Notes ke saath, shipment manifests, aur Auto GRN API se GRN upload. GPL-3.0.
- **Hum isay kaise istemal kar sakte hain:** Indian marketplaces par bechne wale aur Uniware chalane wale sellers ko offer karein — ERPNext un ka back office ban jata hai, double entry ke baghair.
- **GitHub:** https://github.com/aerele/unicommerce — `bench get-app https://github.com/aerele/unicommerce.git --branch develop` (pehle Ecommerce Core chahiye)

### Ecommerce Core — standalone ecommerce connectors ki shared foundation (Aerele)
- **What/why:** woh shared foundation jis par Shopify aur Unicommerce apps khari hain — product mapping, integration logs, warehouse mapping, inventory sync, scheduling, customer/address mapping aur shared tax/pricing utilities. GPL-3.0.
- **Hum isay kaise istemal kar sakte hain:** isay har future ecommerce connector (WooCommerce, Daraz) ki base banayein — agla integration aik mahine ki bajaye aik hafte ka kaam ban jata hai.
- **GitHub:** https://github.com/aerele/ecommerce-core — `bench get-app https://github.com/aerele/ecommerce-core --branch develop` (khud connector nahi hai — is ke baad connector app install karein)

### erpnext-shipping-integrations — Delivery Note se PostNL shipping labels
- **What/why:** ERPNext se seedha carrier shipping labels banata hai, shuru mein PostNL se Netherlands, Belgium aur Germany ke parcels ke liye official PostNL APIs par — Delivery Note se aik click mein label, thermal (A6) printer ke liye bulk print runs, void aur reprint, tracking wapas ERPNext mein, return labels. Carrier-neutral hai — doosri apps carriers add kar sakti hain aur is ke shipping events subscribe kar sakti hain. MIT.
- **Hum isay kaise istemal kar sakte hain:** NL/BE/DE se ship karne wale Europe-facing ecommerce clients ko quote karein; carrier-neutral event design ko Pakistani carrier (TCS, Leopards, M&P) add karne ka template banayein.
- **GitHub:** https://github.com/candemiralp/erpnext-shipping-integrations — `bench get-app https://github.com/candemiralp/erpnext-shipping-integrations` (filhaal sirf PostNL, sirf NL/BE/DE — Europe-facing offer hai, Pakistan ki nahi)

### express_tally — Tally Prime → ERPNext migration (masters + transactions)
- **What/why:** Tally Prime se ERPNext mein data migrate karta hai Frappe REST API se — masters (Account, Customer, Supplier, Contact, Address) aur transactions (Purchase Invoice, Sales Invoice, Payment Entry, Journal Entry), Tally Prime mein load ki gayi TDL files se driven. laxmantandon/express_tally ka fixed fork hai.
- **Hum isay kaise istemal kar sakte hain:** Tally Prime trial company par poori migration test karein, phir isay fixed-price "Tally → ERPNext migration" service ke tor par bechein — Pakistan/India market mein sab se repeatable lead source hai.
- **GitHub:** https://github.com/omthakuralera/express_tally — `bench get-app https://github.com/omthakuralera/express_tally` (fork hai — README ki install command ab bhi original ki taraf point karti hai; pehle india-compliance install hona chahiye)

### ZoomOps — Frappe Desk se multi-account Zoom meetings + webinars
- **What/why:** Desk se taqreeban 10 alag Zoom accounts ki meetings aur webinars manage karein — schedule, edit aur cancel; two-way sync; attendance tracking; har Zoom API call aur meeting change ka audit trail. Ek DocType mein meetings aur webinars dono; panelists ko personal join links; registration approve/deny bulk mein. Har account ke liye Server-to-Server OAuth, encrypted secrets. Frappe v15 ke liye bana hai, v16 bhi target karta hai.
- **Hum isay kaise istemal kar sakte hain:** training sessions aur client demos Desk se schedule karein, attendance customer record ke saath — agle service-client proposal mein isay "training & webinar" workflow ke tor par offer karein.
- **GitHub:** https://github.com/sharif-basha/zoomops — `bench get-app https://github.com/sharif-basha/zoomops` (MIT; bilkul naya, 0 stars — pehle dev bench par test karein; har account ke liye Zoom Server-to-Server OAuth app chahiye)

### Frappe S3 Integration — S3-compatible attachment storage (AWS S3, R2, MinIO, B2)
- **What/why:** attachments ko S3-compatible storage par shift karta hai — zero core modifications, native hooks, DocType include/exclude lists, 8 MB+ files ke liye multipart upload, two-way migration (Local ↔ S3), private files Frappe permission checks + short-lived pre-signed URLs ke peeche, audit logging, aur live counts wala settings dashboard. Cloudflare R2 aur custom CDN support — zero-egress delivery.
- **Hum isay kaise istemal kar sakte hain:** un clients ko infra add-on offer karein jin ke backups attachments ki wajah se balloon ho gaye hain — files cheap object storage par, database backups tez; R2 ki zero egress se running cost taqreeban zero; NexTash ke apne demo benches par bhi use karein.
- **GitHub:** https://github.com/b0yx/frappe_s3_integration — `bench get-app https://github.com/b0yx/frappe_s3_integration` (MIT; bilkul naya, 0 stars — Frappe v16, Python 3.14+, CI hai; Developer tools mein pehle se listed official frappe/s3-attachment se mukhtalif, zyada feature-full app hai — pehle dev bench par test karein, aur maujooda local files ki migration plan karein)

### VEX Pay — payment gateway for ERPNext (Venezuela, VES/USDT)
- **What/why:** ERPNext v15/v16 mein VEX Pay ko payment gateway ke tor par add karta hai — customers Payment Request VEX Pay ke hosted checkout par bolívares ya USDT mein pay karte hain, aur ERPNext Payment Entry record kar leta hai; save par webhook register hota hai, aur missed webhooks ke liye 10-minute ka scheduled check bhi hai. v0.1.0 beta, tests shamil hain.
- **Hum isay kaise istemal kar sakte hain:** sirf Venezuela ke liye hai, to hamare clients ke liye product nahi — Pakistani clients ke liye JazzCash/Easypaisa gateway banane se pehle isay reference build ke tor par parhein: webhook + reconciliation-check pattern samajh kar phir gateway code likhein.
- **GitHub:** https://github.com/chuventures/vexpay-erpnext — `bench get-app https://github.com/chuventures/vexpay-erpnext` (MIT; sirf Venezuela, beta — is ke liye `payments` app usi site par chahiye; refunds haath se record hote hain; read-only mirror hai, PRs merge nahi ho sakte — pehle Test key se test karein)

### frappe-simplefin — SimpleFIN Bridge se ERPNext mein US bank feeds
- **What/why:** SimpleFIN Bridge ($15/saal, read-only) ke zariye US/Canadian bank transactions ERPNext mein pull karta hai — Bank, GL Account aur Bank Account records khud bana leta hai, settled transactions ko submitted Bank Transaction rows ke tor par Bank Reconciliation Tool mein daal deta hai, dedup, idempotent syncs aur balance-checksum fields ke saath. Free public demo bridge se poora flow bank credentials ke baghair test kar sakte hain.
- **Hum isay kaise istemal kar sakte hain:** kisi bhi US-based client (ya US entity wale client) ko fixed-price "automated bank feed" job offer karein — meeting mein demo sync chalayein, phir unka real SimpleFIN account connect karein; alag se is ka sync pattern (scheduled sync, dedup keys, checksum fields, reconciled-row protection) parh kar samjhein, phir koi Pakistani bank-feed ya JazzCash reconciliation feature banayein.
- **GitHub:** https://github.com/KANNAHWORLD/frappe-simplefin — `bench get-app https://github.com/KANNAHWORLD/frappe-simplefin.git` (MIT; bilkul naya, 0 stars, 1 commit — Frappe v16.62.2 / ERPNext v16.62.0 par tested hai; sirf US/Canadian banks ke liye, Pakistani bank accounts ke liye directly koi faida nahi — pehli real sync se pehle Sync Start Date opening balance date par set karein; pehle dev bench par test karein)

### wasal_erpnext — ERPNext documents customers ko WhatsApp par bhejein
- **What/why:** Sales Invoice, Quotation, Sales Order, Delivery Note aur Payment Entry customers ko WhatsApp par PDF + message ke tor par bhejta hai, WAsal service ke zariye. Company number aik dafa QR scan se link karein (na Meta approval, na templates); submit par auto-send; ERPNext Notifications mein WhatsApp channel (payment reminders samet); har company ka apna number; Jinja messages; customer WhatsApp numbers auto-fill; delivery log (sent/delivered/read/failed).
- **Hum isay kaise istemal kar sakte hain:** trading aur services clients ko fixed-price "invoices on WhatsApp" add-on offer karein — meeting mein client ke apne phone par test invoice bhejein, phir auto-send on kar dein; pehle WAsal plan aur message limits confirm karein.
- **GitHub:** https://github.com/UsmanSanawar/wasal_erpnext_whatsapp — `bench get-app --branch version-16 https://github.com/UsmanSanawar/wasal_erpnext_whatsapp` (branches version-14/15/16; MIT; bilkul naya, 0 stars, 4 commits — third-party WAsal service par depend karta hai, free API key, plans/limits apply hote hain; QR-linked sessions official WhatsApp Business API se kam stable ho sakte hain; pehle dev bench par test karein)

### BOTS4.me Connect — ERPNext ko BOTS4.me se jorne wala guided setup page (email orders + payment reminders)
- **What/why:** aik guided setup page (`/app/bots4me-connect`) jo System Manager ko batata hai ke apni ERPNext site ko BOTS4.me se kaise jorein — BOTS4.me TreeLab OÜ (Estonia) ki external service hai. Teen steps: sahi roles wala integration user banayein (Sales/Purchase Master Manager samet, warna ERPNext API se prices chhupa leta hai), API key aur secret generate karein, aur BOTS4.me mein enter karein. App khud mein koi business logic nahi hai aur koi network call nahi karta; asal services BOTS4.me ke servers par chalti hain: Mail2ERP (email se aane wale customer orders aur RFQs — PDF, Excel, scanned images, kisi bhi language mein — ERPNext mein aa jate hain) aur AutoCASH (overdue invoices dhoond kar payment reminders bhejta hai).
- **Hum isay kaise istemal kar sakte hain:** trading/distribution clients ko "email se orders, seedha ERPNext mein" offer karein — page install karein, meeting mein teen steps chalayein, aik asal emailed order feed karein aur Sales Order bante hue dikhayein; jin clients ki receivables haath se chase hoti hain, un ke liye AutoCASH ka wohi demo karein. Quote karne se pehle BOTS4.me ki pricing check karein.
- **GitHub:** https://github.com/support-bots4me/bots4me_connect — `bench get-app https://github.com/support-bots4me/bots4me_connect` (MIT; bilkul naya, 0 stars, 4 commits — app sirf setup page hai; Mail2ERP aur AutoCASH BOTS4.me ke servers par chalte hain aur BOTS4.me account chahiye, pricing nahi batayi gayi; Frappe Cloud Marketplace par bhi hai; ERPNext v15/v16 chahiye; pehle dev bench par test karein)

### MeetFlow — LiveKit se Frappe ke andar real-time video conferencing
- **What/why:** aik Frappe app jo site mein real-time video conferencing add karti hai, LiveKit ko media server ke tor par istemal kar ke — Meeting aur Admission DocTypes jin mein admission control hai ke kaun join kar sakta hai, plus aik API layer; standard `bench get-app` install.
- **Hum isay kaise istemal kar sakte hain:** staging bench par LiveKit server ke saath test karein aur aik asal internal meeting is ke zariye chalayein — agar flow theek chale to clients ko Helpdesk ticket ya training session par "join meeting" link offer karein, meeting record usi customer ya project ke saath.
- **GitHub:** https://github.com/Virus-0000/meetflow-backend — `bench get-app https://github.com/Virus-0000/meetflow-backend --branch main` phir `bench --site your-site install-app meetflow` (MIT; bilkul naya, 0 stars, 1 commit — LiveKit server chahiye, self-hosted ya LiveKit Cloud; ghanton purana — pehle dev bench par test karein)

### Telegram Approvals & Alerts — Telegram se POs, leave aur expenses approve karein
- **What/why:** aik Frappe/ERPNext app jo ERPNext (Purchase Orders, Sales Invoices, Payment Entries) aur HRMS (Leave Applications, Expense Claims) ko Telegram Bot API se jorta hai. Approvers ko Telegram message milta hai inline Approve / Reject buttons ke saath — faisla audit comment ke saath ERPNext mein wapas aa jata hai. Scheduled daily business summary (20:00) aur overdue Sales Invoice reminders (09:00) bhi bhejta hai, role/permission checks aur Telegram User Mapping enforce karta hai, duplicate clicks aur replayed callbacks block karta hai, aur secrets masked ke saath full audit trail rakhta hai. Mock Telegram API Mode se real bot token ke baghair sab kuch test kiya ja sakta hai.
- **Hum isay kaise istemal kar sakte hain:** dev bench par Mock Mode mein install karein, Telegram par aik PO approval aur aik Leave approval chalakar dekhein, aur manager ke phone se approve karte hue 60-second screen video record karein — ye video har us client ke liye pitch hai jin ki approvals inbox mein atki rehti hain; quote karne se pehle author se licence confirm karein.
- **GitHub:** https://github.com/AJFRISNA1219/telegram_approvals_alerts — `bench get-app https://github.com/AJFRISNA1219/telegram_approvals_alerts` phir `bench --site your-site install-app telegram_approvals_alerts` (koi licence declare nahi hai — client work se pehle author se confirm karein; bilkul naya, 0 stars — README Docker-first hai, ERPNext v15 + HRMS; pehle dev bench par Mock Mode mein test karein)
---

### Next FCM — ERPNext se Firebase push notifications
- **What/why:** Frappe/ERPNext v14/v15/v16 ke liye FCM HTTP v1 push — multiple Firebase projects (service-account JSON encrypted stored), device registry kisi bhi DocType se linked (Customer, Driver, Employee), user/role/group/device/topic targeting deduplication ke saath, bilingual EN/AR, deep links, scheduled/recurring sends, DocType event rules, dry-run mode aur invalid-token cleanup.
- **Hum isay kaise istemal kar sakte hain:** NexTash ki har customer/driver/staff mobile app ke liye standard push layer, har project mein token/targeting plumbing dobara banane ke bajaye.
- **GitHub:** https://github.com/Abdulrhman-Khaled/next_fcm — `bench get-app https://github.com/Abdulrhman-Khaled/next_fcm` (MIT; bilkul naya 13 Dec 2026, 0 stars, default branch `master` — pehle Firebase test project se dry-run mein test karein)

### EasyPost Shipping — ERPNext mein EasyPost se carrier rates, labels aur tracking
- **What/why:** UnifyXperts ki ERPNext v16 app: Shipment se tamam EasyPost carrier rates ek table mein, label khareedein, carrier + tracking Delivery Notes par wapas likha jata hai, har parcel ke liye ek label PDF, signed tracking webhook, tracking emails, Quotation/Sales Order par shipping estimates — har option opt-in hai.
- **Hum isay kaise istemal kar sakte hain:** isi author ki Shopify Integration ke saath mila kar mukammal US e-commerce offer banayein — orders andar, labels bahar, tracking customer tak, sab ERPNext ke andar.
- **GitHub:** https://github.com/UnifyXperts/EasyPost_Shipping — `bench get-app https://github.com/UnifyXperts/EasyPost_Shipping --branch version-16` (GPL-3.0; 15 Dec 2026 ko bilkul nayi, 0 stars — erpnext-shipping ke bajaye use karein, us ke saath nahi; pehle EasyPost test mode mein test karein)

### ArabyBot — kisi bhi document se WhatsApp template messages, bina code
- **What/why:** MIT app (Frappe/ERPNext v15/v16) jo Meta-approved WhatsApp templates kisi bhi document se bhejti hai — submitted invoice PDF link ke saath, delivery shipped, payment received, due-date reminders — Desk rules se configure hoti hai (document + moment + condition + `{field}` values), code nahi likhna parta; har message ka apna reference hai taake dobara na jaye, aur delivery/read/failure log hota hai.
- **How we can use it:** Pakistani trading/distribution clients ko WhatsApp invoice/payment reminders setup + template approval ke package ke tor par offer karein, har client ke liye custom code ki bajaye; official `frappe/whatsapp` route se compare kar ke client ke hisaab se chunein.
- **GitHub:** https://github.com/arabybot/frappe-arabybot — `bench get-app https://github.com/arabybot/frappe-arabybot` (brand-new 23 Dec 2026, 0 stars; paid ArabyBot account with Developer tools + Meta-approved templates chahiye; `{pdf_link}` share link hai jo message walay ke paas expiry tak khulta hai — pehle apne number par test karein)
