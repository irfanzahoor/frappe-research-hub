# Invoicing & OCR — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 4 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### ERPNext OCR — Tesseract OCR inside Frappe (Monogramm)
- **What/why:** free, self-hosted OCR building block — no AI vendor, no per-page fee.
- **How we can use it:** use it as the free OCR layer inside custom builds (scanned delivery notes, CNIC copies) for price-sensitive Pakistani clients.
- **GitHub:** https://github.com/Monogramm/erpnext_ocr — `bench get-app https://github.com/Monogramm/erpnext_ocr`

### ERP OCR Integration — AI invoice import via Drive / email / upload
- **What/why:** supplier invoices (PDF/photo) read by AI — supplier, lines, amounts, VAT extracted and matched — arriving via Drive, email or upload, nothing auto-posted.
- **How we can use it:** sell it to accounts teams drowning in supplier bills as a paid AP-automation add-on; the accountant stays in control because nothing posts automatically.
- **GitHub:** https://github.com/wphamman/erpocr_integration — no `bench get-app` stated in source; see the repo README / OCR Quick Start Guide.

### ERPNext Archive — invoice PDFs locked in S3, unchanged, for as long as the law demands
- **What/why:** each submitted Sales Invoice is rendered once, stored as a private File with its SHA-256, and uploaded to S3 (or any S3-compatible store) with Object Lock until the retention date passes; a daily check verifies every invoice has a matching locked object, missing objects are re-uploaded from the stored file (never re-rendered), and cancelling never deletes. Built for German retention rules (GoBD, 8 years), but the render-once + hash + lock pattern is universal for audit-proof retention.
- **How we can use it:** offer it to clients who invoice heavily and would struggle if a tax officer asked for the exact invoice a customer received years ago — start in Preview mode on a test bucket, switch to Production only when invoice data is final, since a compliance lock cannot be undone by anyone.
- **GitHub:** https://github.com/clicktrend/erpnext_archive — `bench get-app https://github.com/clicktrend/erpnext_archive` (GPL-3.0; brand-new, hours old — test on a dev bench first; default branch is `develop`)

### Lifegence Scanner — Vision AI document scanning into structured ERPNext data
- **What/why:** reads receipts, business cards, quotations, purchase orders and delivery notes from images/PDFs with Vision AI and saves the extracted fields as structured data in Lifegence Drive; scan templates define fields, model instructions and a JSON Schema.
- **How we can use it:** offer it to clients whose accounts team still types supplier invoices by hand — a half-day pilot scanning ten real invoices is the pitch; check the Lifegence Drive companion app and Vision AI pricing first.
- **GitHub:** https://github.com/lifegence/lifegence_scanner — `bench get-app https://github.com/lifegence/lifegence_scanner` (Apache-2.0; brand-new, 0 stars — test on a dev bench first; needs the Lifegence Drive companion app)

---
