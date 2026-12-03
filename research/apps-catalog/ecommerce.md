# E-commerce — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 4 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### Ecommerce Integrations — Shopify / Amazon / Unicommerce (official Frappe)
- **What/why:** official connectors — Shopify orders in as Sales Orders, stock syncs to Shopify, items upload as drafts; ERPNext stays the source of truth.
- **How we can use it:** the standard answer for any client with a Shopify store; offer it to e-commerce sellers reconciling Shopify and ERPNext manually today.
- **GitHub:** https://github.com/frappe/ecommerce_integrations — `bench get-app https://github.com/frappe/ecommerce_integrations`

### CAZ WooSync — real-time two-way WooCommerce ↔ ERPNext sync
- **What/why:** two-way sync of products, orders, customers, inventory, prices, invoices, refunds, coupons — real-time webhooks with polling fallback, multi-store, queue dashboard. Fills the gap (no maintained Frappe WooCommerce connector for v15/v16).
- **How we can use it:** offer it to every client running a WooCommerce store; the sync-health dashboard lets us support it properly.
- **GitHub:** https://github.com/codeatozcom/CAZ_WOOSYNC — `bench get-app https://github.com/codeatozcom/CAZ_WOOSYNC` (v14–v16, free MIT)

### WooCommerce Connector — WooCommerce sync (Libracore)
- **What/why:** the long-running alternative WooCommerce connector — worth comparing against CAZ WooSync before committing a client.
- **How we can use it:** test both connectors on a staging store and pick the one that fits the client's order volume and product count.
- **GitHub:** https://github.com/libracore/WooCommerceConnector — `bench get-app https://github.com/libracore/WooCommerceConnector`

### erpnext-ecommerce-integrations-shopify-extensions — refunds, payouts and fulfilment back to Shopify
- **What/why:** fills the gaps in the old `ecommerce_integrations` Shopify connector (v15) — fulfilment and tracking pushed back to Shopify, delivery updates as the parcel moves, Shopify refunds becoming credit notes and refund payments with restocked items back in stock, return labels, Shopify Payments payouts and fees booked against the bank. MIT.
- **How we can use it:** offer it as a fix-up for clients still on the old v15 Shopify connector whose refunds and payouts never reach the books — new Shopify clients go on the standalone Aerele app instead.
- **GitHub:** https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions — `bench get-app https://github.com/candemiralp/erpnext-ecommerce-integrations-shopify-extensions` (under construction — each feature behind its own setting, off by default; does NOT work with the new standalone Aerele Shopify app)

---
