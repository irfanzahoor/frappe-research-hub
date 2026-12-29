# Procurement — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 2 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### ProcuraNest — ERPNext v16 ke liye sealed bidding wala supplier portal
- **What/why:** supplier-facing portal (`/supplier`, Doppio se bana React portal) plus Request for Quotation par sealed bidding — Bid Start, Bid End aur Bid Opening set karein, aur supplier quotations Bid Opening tak procurement users se chhupi rehti hain; quantities RFQ se fixed hoti hain (supplier sirf rates enter karta hai, aur draft ko Bid End tak edit kar sakta hai); Item Tax Templates portal mein honour hote hain; portal users sirf portal aur `procuranest.portal_api` methods tak pohanchte hain.
- **Hum isay kaise istemal kar sakte hain:** tender-driven clients — government suppliers, construction, pharma, textiles — ko fixed-price procurement module ke tor par offer karein, jahan sealed bids rule hain aur ERPNext mein sealed bidding out of the box nahi hai; pehle dev bench par aik mukammal RFQ → bid → opening cycle chalayein aur licence author se confirm karein.
- **GitHub:** https://github.com/akshaykrish264/procuranest — `bench get-app https://github.com/akshaykrish264/procuranest` (koi licence nahi likhi — client work se pehle author se confirm karein; bilkul naya, 0 stars, 1 commit; Frappe/ERPNext v16 — pehle dev bench par test karein)

---

### ProcureAwesome — ERPNext v16 ke liye aik fast purchasing screen, Pakistan retail tax columns ke saath
- **What/why:** Purchase Order, Purchase Receipt aur Purchase Invoice aik hi keyboard-driven screen par, normal ERPNext documents ke upar (Vue.js, GPL-3.0, 28 Dec 2026 ko announce hua, ERPNext 16.64 par tested): barcode/Enter entry, users/companies/warehouses/item groups ke liye Procurement Profile, har row par trade discount, GST, advance tax aur special discount — Pakistan ki retail practice ke mutabiq — entry ke waqt last purchase/vendor rates, stock aur gross profit, submit par optional sale/MRP price-list update.
- **Hum isay kaise istemal kar sakte hain:** Lahore ke super-store/trading clients ko demo dein jin ke buyers roz lambi supplier bills enter karte hain — pehle v16 test site par aik asli (anonymised) bill enter karke standard Purchase Invoice form se time/totals compare karein, phir pitch karein.
- **GitHub:** https://github.com/ggraza/procureawesome — `bench get-app https://github.com/ggraza/procureawesome --branch version-16` (early release, bilkul naya repo, 0 stars; purchase returns/batch/serial/landed costs abhi nahi, Pricing Rule/Item Tax Template use nahi karta — pehle test site)
