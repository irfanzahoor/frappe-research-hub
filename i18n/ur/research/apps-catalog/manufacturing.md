# Manufacturing — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 7 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


Note: ERPNext core mein pehle se multi-level BOMs, work orders, job cards, Production Plan/MRP, subcontracting aur quality inspection hain — ye apps industry ya planning depth add karte hain.

### Apparelo — garment manufacturing workflow
- **What/why:** cutting/stitching/packing stage workflows jo generic work orders model nahi karte — garment clients ke liye industry layer.
- **Hum isay kaise istemal kar sakte hain:** garment/textile exporters (Lahore, Faisalabad) ko stage workflows custom-build karne ki bajaye ye pitch karein — ye generic manufacturing sale ko industry-specific sale mein badal deta hai.
- **GitHub:** https://github.com/aerele/apparelo — `bench get-app https://github.com/aerele/apparelo`

### AuMMS — gold manufacturing management
- **What/why:** gold/jewellery manufacturing (purity, wastage, making charges) — Pakistan/India/Gulf mein ERPNext ka ek asal niche.
- **Hum isay kaise istemal kar sakte hain:** Pakistan aur Gulf ke gold/jewellery manufacturers ko offer karein — ek aisa niche jahan kam ERP vendors compete karte hain.
- **GitHub:** https://github.com/efeone/aumms — `bench get-app https://github.com/efeone/aumms`

### ERPNext Frepple Integration — advanced production planning / APS
- **What/why:** ERPNext ko Frepple ke saath pair karta hai, jo open-source advanced planning & scheduling engine hai, built-in MRP se aage constraint-based planning ke liye.
- **Hum isay kaise istemal kar sakte hain:** bari factories ko phase-2 sale ke tor par offer karein jo ERPNext ke apne Production Plan se aage nikal gayi hain.
- **GitHub:** https://github.com/msf4-0/ERPNext-Frepple-Integration — `bench get-app https://github.com/msf4-0/ERPNext-Frepple-Integration`

### Agriculture — agriculture domain for ERPNext (official Frappe)
- **What/why:** agri-business clients ke liye crop/livestock management domain, usi ERP ke andar.
- **Hum isay kaise istemal kar sakte hain:** sugar mills, dairy farms aur seed companies ko offer karein — ek bara Pakistani segment jise zyada tar ERP vendors ignore karte hain.
- **GitHub:** https://github.com/frappe/agriculture — `bench get-app https://github.com/frappe/agriculture`

### Rebuilds — rebuild jobs for Frappe/ERPNext (ECUs, gearboxes, …)
- **What/why:** rebuild/remanufacturing service jobs — customer web form se unit rebuild karne ki request karta hai, foran job number, price aur shipping instructions ke saath reply milta hai, aur job 8-stage workflow se guzar kar invoice + payment link aur rebuilder ko payable tak jata hai. ERPNext ke apne Web Forms, Workflow, Email Templates aur Item Prices istemal karta hai.
- **Hum isay kaise istemal kar sakte hain:** electronics aur auto rebuild/repair shops (ECU, gearbox, industrial equipment) ko pitch karein — ek aisa niche jise zyada tar ERP vendors ignore karte hain — aur request-form-se-Paid-tak ka flow staging bench par demo karein.
- **GitHub:** https://github.com/JamesonRGrieve/frappe-rebuilds — `bench get-app https://github.com/JamesonRGrieve/frappe-rebuilds` (AGPL-3.0; 5 Dec 2026 ko publish hua, 0 stars — pehle dev bench par test karein; ERPNext chahiye)

### Warehouse Labels — barcode/QR labels + hierarchical storage locations (ERPNext v16)
- **What/why:** hierarchical physical storage locations (4 levels tak, bulk creation, native Warehouse integration) aur configurable barcode labels (Code 128 aur QR, batch generation, rendered previews) — print PDF, PNG, ZPL ya direct CUPS/IPP se, printer profiles aur print-job history ke saath. Brother PT-P700 par hardware-tested; ZPL se Zebra-compatible.
- **Hum isay kaise istemal kar sakte hain:** spare-parts, workshop aur warehouse clients ko chhota fixed-price "warehouse labelling" job offer karein — ERPNext ke Warehouse tree par labelled, scannable locations, Brother ya Zebra printer ke saath; pehle client ke printer model ko tested profiles se match karein.
- **GitHub:** https://github.com/bebbo666/warehouse-labels — `bench get-app https://github.com/bebbo666/warehouse-labels` (MIT, v0.2.0; bilkul naya, 0 stars — ERPNext v16 chahiye; README ke mutabiq Zebra hardware validation abhi pending hai — pehle dev bench par test karein)

### frappe-part11 — FDA 21 CFR Part 11 compliance for ERPNext
- **What/why:** regulated production mein ERPNext sites ke liye FDA 21 CFR Part 11 compliance — hash-chained audit trails, electronic signatures, immutable records.
- **Hum isay kaise istemal kar sakte hain:** pharma aur life-science clients ko fixed-price "Part 11 readiness" service offer karein — e-signatures + tamper-evident audit trails, pehle dev bench par verify kar ke; pharma-warehouse story ke liye Warehouse Labels ke saath pair karein.
- **GitHub:** https://github.com/GuapoCloud69/frappe-part11 — `bench get-app https://github.com/GuapoCloud69/frappe-part11.git` (koi licence file nazar nahi aa rahi; 1 commit, bahut mukhtasar README — kisi client ko Part 11 compliance promise karne se pehle hash chain aur e-signature flow dev bench par verify karein)

---
