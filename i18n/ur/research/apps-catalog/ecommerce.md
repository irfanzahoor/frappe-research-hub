# E-commerce — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 7 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### Ecommerce Integrations — Shopify / Amazon / Unicommerce (official Frappe)
- **What/why:** official connectors — Shopify ke orders Sales Orders ban kar aa jate hain, stock Shopify se sync hota hai, items drafts ke tor par upload hote hain; ERPNext hi source of truth rehta hai.
- **Hum isay kaise istemal kar sakte hain:** kisi bhi client ke liye standard jawab hai jiski Shopify store hai; un e-commerce sellers ko offer karein jo aaj Shopify aur ERPNext ko haath se mila rahe hain.
- **GitHub:** https://github.com/frappe/ecommerce_integrations — `bench get-app https://github.com/frappe/ecommerce_integrations`

### CAZ WooSync — real-time two-way WooCommerce ↔ ERPNext sync
- **What/why:** products, orders, customers, inventory, prices, invoices, refunds, coupons ka two-way sync — real-time webhooks, polling fallback ke saath, multi-store, queue dashboard. Ye khaali jagah bharta hai (v15/v16 ke liye koi maintained Frappe WooCommerce connector nahi hai).
- **Hum isay kaise istemal kar sakte hain:** har us client ko offer karein jo WooCommerce store chala raha hai; sync-health dashboard se hum isay theek se support kar sakte hain.
- **GitHub:** https://github.com/codeatozcom/CAZ_WOOSYNC — `bench get-app https://github.com/codeatozcom/CAZ_WOOSYNC` (v14–v16, free MIT)

### WooCommerce Connector — WooCommerce sync (Libracore)
- **What/why:** lamba arsa chalne wala alternative WooCommerce connector — client ko commit karne se pehle CAZ WooSync se compare karna chahiye.
- **Hum isay kaise istemal kar sakte hain:** staging store par dono connectors test karein aur woh chunein jo client ke order volume aur product count ke hisab se fit baithta hai.
- **GitHub:** https://github.com/libracore/WooCommerceConnector — `bench get-app https://github.com/libracore/WooCommerceConnector`

### erpnext-ecommerce-integrations-shopify-extensions — refunds, payouts aur fulfilment wapas Shopify tak
- **What/why:** purane `ecommerce_integrations` Shopify connector (v15) ke gaps bharta hai — fulfilment aur tracking wapas Shopify par, parcel move hote hi delivery updates, Shopify refunds se credit notes aur refund payments jin mein restocked items wapas stock mein, return labels, Shopify Payments payouts aur fees bank ke against book. MIT.
- **Hum isay kaise istemal kar sakte hain:** purane v15 Shopify connector par chalne wale clients ko fix-up ke tor par offer karein jin ke refunds aur payouts books tak nahi pohanchte — naye Shopify clients standalone Aerele app par jayein.
- **GitHub:** https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions — `bench get-app https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions` (under construction hai — har feature apni setting ke peeche, default off; nayi standalone Aerele Shopify app ke saath kaam NAHI karta)

### Commera — ERPNext ke liye open-source storefront + merchant dashboard
- **What/why:** ERPNext site ko mukammal online shop bana deta hai — do-zabaan EN/AR RTL-ready storefront (SEO, sitemap, llms.txt) aur Vue 3 merchant dashboard (orders, products/variants, analytics, theme editing); stock, pricing, tax aur accounting ka record ERPNext hi rehta hai. Payments: Razorpay, Stripe, Telr (GCC), Tabby BNPL (MENA), cash on delivery; shipping Shiprocket/AfterShip se. AGPL-3.0, 14 Dec 2026 ko naya, Frappe/ERPNext >=16 + Builder chahiye.
- **Hum isay kaise istemal kar sakte hain:** retail/trading clients ke liye fixed-price "ERPNext + online shop" offer — ek hi catalogue, Shopify/WooCommerce ki reconciliation nahi; Gulf clients ke liye Arabic RTL + GCC payments, Pakistan ke liye COD. Pehle dev bench par demo banayein.
- **GitHub:** https://github.com/callmevan1120/commera — `bench get-app https://github.com/callmevan1120/commera` (Builder installed hona chahiye; bilkul naya, 0 stars — quote se pehle test karein)

### Shopify Integration (UnifyXperts) — Shopify orders exact sales tax ke saath, TaxJar ke liye
- **Kya/kyun:** ERPNext v16 app jahan har naya Shopify order submitted Sales Order ban jata hai aur Shopify ka exact charged tax copy hota hai (dobara calculate ya split nahi hota), POS orders ko serial numbers ke saath Delivery Note/Sales Invoice milta hai, aur baaki sab opt-in hai: shipment tracking wapas Shopify ko, Payment Entries, invoicing, payouts Journal Entries ke saath, stock sync, order-edit amendments, missing records auto-create, aur Frappe ki TaxJar Integration app ke saath TaxJar handling. Guided five-step store setup.
- **Hum isay kaise istemal kar sakte hain:** US-facing Shopify sellers ke liye fixed-price "Shopify ERPNext ke andar, tax bilkul Shopify jaisa" offer — pehle sirf orders, phir tracking/stock/payouts phase two mein; pehle dev store par demo karein.
- **GitHub:** https://github.com/UnifyXperts/Shopify_Integration — `bench get-app https://github.com/UnifyXperts/Shopify_Integration --branch version-16` (GPL-3.0; brand-new 14 Dec 2026, 0 stars — v16/Python 3.14, scheduler + Shopify Admin API token chahiye)

### B2B/B2C Storefront (promo_theme) — ERPNext Webshop par retail + wholesale e-commerce
- **Kya/kyun:** ERPNext/Webshop ko un businesses ke liye barhati hai jo retail aur bulk dono bechte hain — B2C checkout ke saath B2B request-a-quote tiered bulk discounts ke saath, Google Merchant Center feed, Product JSON-LD, GA4/Google Tag aur Meta Pixel, captcha-protected quote/merchant APIs jo CRM aur Quotations se judi hain.
- **Hum isay kaise istemal kar sakte hain:** trading/distribution clients ko ek hi storefront dein retail orders aur wholesale quote requests ke liye, payments/courier/tax local providers se alag line item ke tor par badal kar.
- **GitHub:** https://github.com/ravi854/promo_theme — `bench get-app https://github.com/ravi854/promo_theme --branch version-16` (MIT; 24 Dec 2026 announce hui, 0 stars, South Africa ke liye bani hai — Payfast/Bob Go/SARS VAT — pehle dev bench par test karein)
