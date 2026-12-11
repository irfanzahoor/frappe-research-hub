# Procurement — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 1 app hai. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### ProcuraNest — ERPNext v16 ke liye sealed bidding wala supplier portal
- **What/why:** supplier-facing portal (`/supplier`, Doppio se bana React portal) plus Request for Quotation par sealed bidding — Bid Start, Bid End aur Bid Opening set karein, aur supplier quotations Bid Opening tak procurement users se chhupi rehti hain; quantities RFQ se fixed hoti hain (supplier sirf rates enter karta hai, aur draft ko Bid End tak edit kar sakta hai); Item Tax Templates portal mein honour hote hain; portal users sirf portal aur `procuranest.portal_api` methods tak pohanchte hain.
- **Hum isay kaise istemal kar sakte hain:** tender-driven clients — government suppliers, construction, pharma, textiles — ko fixed-price procurement module ke tor par offer karein, jahan sealed bids rule hain aur ERPNext mein sealed bidding out of the box nahi hai; pehle dev bench par aik mukammal RFQ → bid → opening cycle chalayein aur licence author se confirm karein.
- **GitHub:** https://github.com/akshaykrish264/procuranest — `bench get-app https://github.com/akshaykrish264/procuranest` (koi licence nahi likhi — client work se pehle author se confirm karein; bilkul naya, 0 stars, 1 commit; Frappe/ERPNext v16 — pehle dev bench par test karein)

---
