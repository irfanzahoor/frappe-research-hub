# Invoicing & OCR — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 4 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### ERPNext OCR — Tesseract OCR inside Frappe (Monogramm)
- **What/why:** free, self-hosted OCR building block — na AI vendor, na per-page fee.
- **Hum isay kaise istemal kar sakte hain:** custom builds ke andar free OCR layer ke tor par use karein (scanned delivery notes, CNIC copies) price-sensitive Pakistani clients ke liye.
- **GitHub:** https://github.com/Monogramm/erpnext_ocr — `bench get-app https://github.com/Monogramm/erpnext_ocr`

### ERP OCR Integration — AI invoice import via Drive / email / upload
- **What/why:** supplier invoices (PDF/photo) AI se parhe jate hain — supplier, lines, amounts, VAT extract aur match ho jata hai — Drive, email ya upload se aate hain, kuch bhi auto-post nahi hota.
- **Hum isay kaise istemal kar sakte hain:** supplier bills mein doobi hui accounts teams ko paid AP-automation add-on ke tor par bechein; accountant control mein rehta hai kyun ke kuch bhi automatically post nahi hota.
- **GitHub:** https://github.com/wphamman/erpocr_integration — no `bench get-app` stated in source; see the repo README / OCR Quick Start Guide.

### ERPNext Archive — invoice PDFs S3 mein lock, tabdeel kiye baghair, jitni dair qanoon kahe
- **What/why:** har submitted Sales Invoice aik dafa render hoti hai, private File ke tor par store hoti hai aur us ka SHA-256 record hota hai, phir S3 (ya kisi S3-compatible store) mein Object Lock ke saath upload hoti hai jab tak retention date na guzar jaye; rozana check karta hai ke har invoice ka matching locked object hai, missing objects stored file se dobara upload hote hain (kabhi dobara render nahi), aur cancel karne se kuch delete nahi hota. German retention rules (GoBD, 8 saal) ke liye bana hai, lekin render-once + hash + lock pattern audit-proof retention ke liye har jagah kaam aata hai.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jo bohat invoicing karte hain aur tax officer ke saalon purani invoice maangne par pareshan ho jayein ge — pehle test bucket par Preview mode mein shuru karein, Production mein sirf tab jayein jab invoice data final ho, kyun ke compliance lock koi bhi undo nahi kar sakta.
- **GitHub:** https://github.com/clicktrend/erpnext_archive — `bench get-app https://github.com/clicktrend/erpnext_archive` (GPL-3.0; bilkul naya hai, ghanton purana — pehle dev bench par test karein; default branch `develop` hai)

### Lifegence Scanner — Vision AI document scanning: receipts, POs aur quotations structured ERPNext data mein
- **What/why:** receipts, business cards, quotations, purchase orders aur delivery notes ko images/PDFs se Vision AI se parhta hai aur nikale hue fields ko structured data ke tor par Lifegence Drive mein save karta hai; scan templates fields, model instructions aur JSON Schema define karte hain.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jin ki accounts team abhi bhi supplier invoices haath se type karti hai — das asal invoices scan kar ke dikhana hi pitch hai; pehle Lifegence Drive companion app aur Vision AI pricing check karein.
- **GitHub:** https://github.com/lifegence/lifegence_scanner — `bench get-app https://github.com/lifegence/lifegence_scanner` (Apache-2.0; bilkul naya hai, 0 stars — pehle dev bench par test karein; Lifegence Drive companion app chahiye)

---
