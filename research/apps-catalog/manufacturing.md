# Manufacturing — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 10 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


Note: ERPNext core already ships multi-level BOMs, work orders, job cards, Production Plan/MRP, subcontracting and quality inspection — these apps add industry or planning depth.

### Apparelo — garment manufacturing workflow
- **What/why:** cutting/stitching/packing stage workflows that generic work orders do not model — the industry layer for garment clients.
- **How we can use it:** pitch it to garment/textile exporters (Lahore, Faisalabad) instead of custom-building stage workflows — it turns a generic manufacturing sale into an industry-specific one.
- **GitHub:** https://github.com/aerele/apparelo — `bench get-app https://github.com/aerele/apparelo`

### AuMMS — gold manufacturing management
- **What/why:** gold/jewellery manufacturing (purity, wastage, making charges) — a real ERPNext niche in Pakistan/India/Gulf.
- **How we can use it:** offer it to gold/jewellery manufacturers in Pakistan and the Gulf — a niche where few ERP vendors compete.
- **GitHub:** https://github.com/efeone/aumms — `bench get-app https://github.com/efeone/aumms`

### ERPNext Frepple Integration — advanced production planning / APS
- **What/why:** pairs ERPNext with Frepple, the open-source advanced planning & scheduling engine, for constraint-based planning beyond built-in MRP.
- **How we can use it:** offer it as a phase-2 sale to larger factories that outgrow ERPNext's own Production Plan.
- **GitHub:** https://github.com/msf4-0/ERPNext-Frepple-Integration — `bench get-app https://github.com/msf4-0/ERPNext-Frepple-Integration`

### Agriculture — agriculture domain for ERPNext (official Frappe)
- **What/why:** crop/livestock management domain for agri-business clients, inside the same ERP.
- **How we can use it:** offer it to sugar mills, dairy farms and seed companies — a large Pakistani segment most ERP vendors ignore.
- **GitHub:** https://github.com/frappe/agriculture — `bench get-app https://github.com/frappe/agriculture`

### Rebuilds — rebuild jobs for Frappe/ERPNext (ECUs, gearboxes, …)
- **What/why:** rebuild/remanufacturing service jobs — a customer asks for a unit to be rebuilt through a public web form, gets an instant reply with job number, price and shipping instructions, and the job moves through an 8-stage workflow to an invoice with a payment link and a payable to the rebuilder. Uses ERPNext's own Web Forms, Workflow, Email Templates and Item Prices.
- **How we can use it:** pitch it to electronics and auto rebuild/repair shops (ECU, gearbox, industrial equipment) — a niche most ERP vendors ignore — and demo the request-form-to-paid flow on a staging bench.
- **GitHub:** https://github.com/JamesonRGrieve/frappe-rebuilds — `bench get-app https://github.com/JamesonRGrieve/frappe-rebuilds` (AGPL-3.0; published 5 Dec 2026, 0 stars — test on a dev bench first; requires ERPNext)

### Warehouse Labels — barcode/QR labels + hierarchical storage locations (ERPNext v16)
- **What/why:** hierarchical physical storage locations (up to 4 levels, bulk creation, native Warehouse integration) plus configurable barcode labels (Code 128 and QR, batch generation, rendered previews) printed via PDF, PNG, ZPL or direct CUPS/IPP printing, with printer profiles and print-job history. Hardware-tested on Brother PT-P700; Zebra-compatible via ZPL.
- **How we can use it:** sell a small fixed-price "warehouse labelling" job to spare-parts, workshop and warehouse clients — labelled, scannable locations on top of ERPNext's Warehouse tree, paired with a Brother or Zebra printer; confirm the client's printer model against the tested profiles first.
- **GitHub:** https://github.com/bebbo666/warehouse-labels — `bench get-app https://github.com/bebbo666/warehouse-labels` (MIT, v0.2.0; brand-new, 0 stars — requires ERPNext v16; Zebra hardware validation still pending per the README — test on a dev bench first)

### frappe-part11 — FDA 21 CFR Part 11 compliance for ERPNext
- **What/why:** FDA 21 CFR Part 11 compliance — hash-chained audit trails, electronic signatures, immutable records — for ERPNext sites in regulated production.
- **How we can use it:** pitch a fixed-price "Part 11 readiness" service to pharma and life-science clients — e-signatures + tamper-evident audit trails verified on a dev bench first; pair it with Warehouse Labels for a pharma-warehouse story.
- **GitHub:** https://github.com/GuapoCloud69/frappe-part11 — `bench get-app https://github.com/GuapoCloud69/frappe-part11.git` (no licence file visible; 1 commit, very thin README — verify the hash chain and e-signature flow on a dev bench before promising Part 11 compliance to any client)

### mise — phone companion for ERPNext stock: check stock, log waste, receive, close the shift
- **What/why:** a mobile companion app (TypeScript/React/Capacitor for iOS, Android and web) that talks to a live ERPNext instance over Frappe's REST API — kitchen and floor staff check stock and low stock (search + native camera barcode scanning), log waste and spoilage in three steps (submits a Stock Entry — Material Issue — with reason Spoilage, Over-prep, Damaged or Expired), run a quick restock/receiving flow (Material Receipt), and work through a daily shift summary and closing checklist. A hidden offline demo mode lets you try it without a live server.
- **How we can use it:** offer restaurant, catering, bakery and small-manufacturing clients a "floor phone" add-on — waste and receipts land in ERPNext the same day instead of on paper; brand it per client and price it as a fixed setup on the client's own phones; use it as the working example of a Capacitor + REST API companion when a client asks for a mobile app without a full custom build.
- **GitHub:** https://github.com/Remgr12/mise — mobile companion, not a bench app: clone, `npm install`, `npm run dev` for web, `npm run cap:sync` + `npm run cap:ios` / `npm run cap:android` for native (no licence file visible; v0.1.0, brand-new, 0 stars, 17 commits — use a limited-permission API user for floor staff; test against a dev ERPNext site first)

### Pibigmao — maintenance management (GMAO) for HVAC, with AI and IoT
- **What/why:** a v15 maintenance-management app (GMAO) for HVAC — work orders, preventive schedules and asset history for building-services and facilities clients, with AI and IoT angles; ships GMAO, GMAO Settings and Mobilytics AIoT modules with fixtures and translations.
- **How we can use it:** pair it with Package Desk for a facility-management pitch (guard desk + maintenance in one Frappe site) for a housing society, hospital or office tower — but first inspect its DocTypes on a dev bench, the README does not document them yet.
- **GitHub:** https://github.com/pibico/pibigmao — `bench get-app https://github.com/pibico/pibigmao --branch v15` then `bench --site your-site install-app pibigmao` (MIT; brand-new, 0 stars — test on a dev bench first; README is two lines and much of the repo is in Spanish; installs from the `v15` branch)

---

### Workshop & Dealership ERP — automotive workshop, service bays, parts store and vehicle dealership
- **What/why:** standalone ERPNext v16 automotive vertical by A1ITS — live workshop control board + shop-floor TV wallboard (pricing hidden), 16-point vehicle check-in/outgoing QC with PDF gate passes, WhatsApp quote-approval links, post-service CSI survey with low-score alerts and technician leaderboard, serialized parts warranty tracking and trade-in/deal jackets.
- **How we can use it:** demo it to workshops/dealerships as a ready vertical instead of building job-card, inspection and quote-approval flows from scratch — quote the South-Africa-to-local adaptation (ID fields, VAT) as paid customisation.
- **GitHub:** https://github.com/ravi854/workshop_dealership — `bench get-app https://github.com/ravi854/workshop_dealership --branch version-16` (MIT; announced 24 Dec 2026, 0 stars, SA defaults — test on a dev bench first)
