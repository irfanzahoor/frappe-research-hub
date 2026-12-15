# Localisations — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 23 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### Pakistan Localisation (official, ERPNext 15+)
- **What/why:** the official Pakistan app — tax setup, compliance and reporting for Pakistani businesses.
- **How we can use it:** install it on every Pakistani implementation by default — it is our home-market advantage over generic ERP vendors.
- **GitHub:** https://github.com/frappe/pakistan — `bench get-app https://github.com/frappe/pakistan`

### Saudi ZATCA e-Invoicing — e-invoicing compliance (Beveren)
- **What/why:** e-invoicing for the Saudi ZATCA standard.
- **How we can use it:** offer it to clients selling in Saudi Arabia (or Saudi exporters) — compliance is a hard requirement there, and the app's pricing is a conversation we can use to upsell.
- **GitHub:** https://github.com/Beveren-Software-Inc/ZATCA_Integration — `bench get-app https://github.com/Beveren-Software-Inc/ZATCA_Integration` (repo URL case is inconsistent between sources — verify exact path before installing)

### UAE VAT / ZATCA — Tax Authority e-invoicing for UAE
- **What/why:** e-invoicing compliance for UAE-based businesses (paid, licence per company per year).
- **How we can use it:** offer it to UAE clients — a compliance add-on that lets us serve the Gulf market properly.
- **GitHub:** no public repo verified — Marketplace only (https://frappecloud.com/marketplace/apps/uae-zatca-e-invoicing)

### Bahrain VAT — VAT integration for Bahrain
- **What/why:** VAT handling for Bahrain (paid app).
- **How we can use it:** offer it to Bahraini clients as part of a Gulf-market package alongside the UAE app.
- **GitHub:** no public repo verified — Marketplace only (search "Bahrain VAT" on https://cloud.frappe.io/marketplace)

### Indonesia Localisation — local accounting rules
- **What/why:** local compliance for Indonesian businesses (paid app).
- **How we can use it:** use it for Indonesian clients — an under-served market where localisation wins the sale.
- **GitHub:** no public repo verified — Marketplace only (search "Indonesia Localisation" on https://cloud.frappe.io/marketplace)

### Kenya Compliance (KRA eTIMS) — Kenya Revenue Authority integration
- **What/why:** KRA eTIMS e-invoicing integration for Kenyan businesses (paid).
- **How we can use it:** offer it to Kenyan clients — compliance is the deciding factor in that market.
- **GitHub:** no public repo verified — Marketplace only (search "Kenya Compliance" on https://cloud.frappe.io/marketplace)

### Portugal Localisation (Dokos) — PT tax + SAF-T
- **What/why:** Portuguese tax configuration, SAF-T reporting and related compliance.
- **How we can use it:** offer it to Portuguese clients — a European market with real localisation needs.
- **GitHub:** https://github.com/dokos-io/portugal — `bench get-app https://github.com/dokos-io/portugal`

### EU VAT (OSS) — EU VAT One Stop Shop
- **What/why:** handles EU VAT OSS for cross-border sales.
- **How we can use it:** offer it to clients selling across the EU — a genuine blocker without it.
- **GitHub:** https://github.com/alyf-de/eu_vat — `bench get-app https://github.com/alyf-de/eu_vat` (free, GPL-3.0)

### German Localisation (official Frappe) — German compliance
- **What/why:** official German localisation — DATEV and local tax handling.
- **How we can use it:** offer it to German clients — official Frappe code makes it the safe choice to propose.
- **GitHub:** https://github.com/frappe/german_localization — `bench get-app https://github.com/frappe/german_localization` (verify URL in repo README before installing)

### French Localisation (Dokos) — FEC reporting and French compliance
- **What/why:** FEC accounting files and French compliance (paid, ~€100/month).
- **How we can use it:** offer it to French clients — compliance is a hard requirement, and the monthly price is easy to justify.
- **GitHub:** https://github.com/dokos-io/france — `bench get-app https://github.com/dokos-io/france` (Frappe v15/v16)

### DACH Region / Swiss Localisation (Dokos) — Switzerland / DACH compliance
- **What/why:** Swiss/DACH accounting and compliance.
- **How we can use it:** offer it to Swiss/Austrian/German clients as part of a DACH package with the German app.
- **GitHub:** https://github.com/dokos-io/dach — `bench get-app https://github.com/dokos-io/dach`

### ERPNext Sri Lanka (Hashnate) — Sri Lanka payroll, VAT & bank payments
- **What/why:** Sri Lanka localisation for ERPNext + HRMS — EPF, ETF and APIT statutory payroll, EPF C-Form / ETF Return / APIT Schedule reports, VAT settings and returns with Sri Lanka tax-invoice print formats, and SLIPS/COMBANK/SAMPATH/HNB/BOC bank payment exports. MIT, requires ERPNext. (Hours old, 0 stars — test on staging before proposing; a different app from the October 2026 Marketplace "ERPNext Sri Lankan Localisation".)
- **How we can use it:** offer it to Sri Lankan clients or South-Asian businesses with Sri Lanka payroll — statutory payroll and bank exports are the hard requirements that win a localisation deal.
- **GitHub:** https://github.com/sivathees/erpnext_sri_lanka — `bench get-app https://github.com/sivathees/erpnext_sri_lanka`

### erp_enhancements — Arabic base for Frappe / ERPNext v16
- **What/why:** Almarai font served locally (works offline), Arabic wording of core Frappe/ERPNext/HRMS/Insights strings, an RTL chart fix and small Desk improvements — Arabic-ready ERPNext in one install, no core edits. MIT, v16 only.
- **How we can use it:** install it on every demo for Arabic-speaking prospects and add it to the standard checklist for Middle East implementations — it makes ERPNext look built for them.
- **GitHub:** https://github.com/ahmadibrahimdev47/erp_enhancements — `bench get-app https://github.com/ahmadibrahimdev47/erp_enhancements.git`

### alad-frappe — Alad payment gateway for Ethiopia (Telebirr, CBE, bank payments)
- **What/why:** adds Alad as a payment gateway to Frappe/ERPNext v15/v16 — customers pay Payment Requests with Telebirr, CBE and other Ethiopian banks and wallets; Alad confirms each payment before ERPNext records it, and the webhook payload is never trusted. MIT, tests + CI. ETB only.
- **How we can use it:** offer it to Ethiopian clients that take online payments — a ready-made Telebirr/CBE gateway instead of a custom integration per client.
- **GitHub:** https://github.com/aladpay/alad-frappe — `bench get-app https://github.com/aladpay/alad-frappe` (MIT; brand-new, 0 stars — needs the Payments app + an Alad API key; ETB only)

### frappe-euer — German EÜR cash-basis profit report + VAT annual return (ERPNext v16)
- **What/why:** produces the German EÜR profit report, VAT annual return figures and AVEÜR for sole traders, reading straight from the ERPNext ledger. GPL-3.0, with CI.
- **How we can use it:** add it to the DACH package for German sole-trader prospects — a concrete EÜR answer instead of a custom-build estimate; verify the output with a German tax adviser once before quoting.
- **GitHub:** https://github.com/hotfix/frappe-euer — `bench get-app https://github.com/hotfix/frappe-euer` (Germany-only; brand-new, 0 stars)

### NBrain MENA Compliance — Pan-MENA e-invoicing (Saudi ZATCA, Egypt ETA, 8 VAT jurisdictions)
- **What/why:** drop-in Frappe v15/v16 & ERPNext app for e-invoicing compliance across 8 MENA VAT jurisdictions — Saudi ZATCA Phase 1 & 2 (TLV Base64 QR + PIH hash chain), Egypt ETA v1.0 (canonical serializer + SHA-256 hash), 2- and 3-decimal MENA VAT (SA 15%, EG 14%, AE 5%, BH 10%, OM 5%, JO 16%, MA 20%, TN 19%), plus Jinja2 print-format filters for Arabic Tafqeet, ZATCA QR, ETA hash, exact VAT and IBAN validation. Hooks validate Sales Invoice and POS Invoice at submit.
- **How we can use it:** package it as a fixed-price "ZATCA-ready" service for Saudi clients — valid QR + hash chain is a legal requirement, not a nice-to-have — and reuse the same app for Egypt, UAE, Bahrain, Oman, Jordan, Morocco and Tunisia; verify the QR and PIH chain against ZATCA's own validator before quoting.
- **GitHub:** https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance — `bench get-app https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance` (MIT; brand-new, 0 stars — validation hooks + print-format helpers, no new DocTypes; test on a dev bench first)

### Japan Banking (japan_banking) — Zengin bank transfers and deposit reconciliation for ERPNext
- **What/why:** Japanese banking for ERPNext v16 — Zengin-format transfer files (general/salary/bonus, 120-byte Shift_JIS), payment runs grouping unpaid Purchase Invoices by supplier into transfer data + draft Payment Entries, and deposit reconciliation from Bank Statement Import matching payer kana name + amount to open Sales Invoices, including sender-deducted transfer fees. Separate from the author's japan_compliance app, installable on its own.
- **How we can use it:** keep it for Japan-facing leads — if a Japanese company or partner asks about ERPNext, offer implementation plus verification of the first transfer file as the paid work; no use for Pakistan/Gulf clients.
- **GitHub:** https://github.com/lifegence/japan_banking — `bench get-app https://github.com/lifegence/japan_banking` (GPL-3.0; brand-new 12 Dec 2026, 0 stars, README in Japanese, Japan-only; tests need japan_compliance masters — verify transfer files before sending to a bank)

---

### frappe-rtl-shield — Urdu/Arabic RTL hygiene for Desk
- **What/why:** scoped Urdu (ur) & Arabic (ar) RTL utility for Frappe & ERPNext v15/v16 — fixes Desk grid alignment, LTR technical-field inversion (phones, emails, invoice codes, IBANs, currency), breadcrumb/sidebar mirroring, print-format alignment and label clipping in five toggleable layers, without touching English/LTR sessions or core templates.
- **How we can use it:** bundle into every Urdu/Arabic client rollout (Pakistan + Gulf) so phone/IBAN/invoice numbers stop rendering backwards — visible polish that differentiates a NexTash install.
- **GitHub:** https://github.com/maxfuzion/frappe-rtl-shield — `bench get-app https://github.com/maxfuzion/frappe-rtl-shield` (MIT; brand-new 12 Dec 2026, 0 stars — test with an Urdu user on a dev bench first)

### Green E-Invoicing FBR — Pakistan FBR / PRAL digital invoicing
- **What/why:** FBR/PRAL Digital Invoicing (DI API v1.12) for ERPNext v15/v16 Sales + POS Invoices — Valid/Invalid/Failed status, FBR number + QR, Sandbox/Production/Offline Test simulator, auto-send or bulk manual send, 10-minute auto-retry, returns as Debit Note, full Pakistan tax structure (18%/17%, Further/Extra Tax, FED, withholding, provincial PRA/SRB/KPRA/BRA/ICT, 236G/236H) with FBR reports and print formats.
- **How we can use it:** test in Offline Test mode this week, then add "FBR digital invoicing setup" as a fixed-price line in every Pakistan proposal instead of quoting custom development.
- **GitHub:** https://github.com/greendigitize/green_einvoicing_fbr — `bench get-app https://github.com/greendigitize/green_einvoicing_fbr` (MIT; brand-new 13 Dec 2026, 0 stars — test Offline/Sandbox on a dev bench first, never untested against Production FBR)

### Green E-Invoicing KSA — Saudi ZATCA Phase 1 + 2 for ERPNext
- **What/why:** free MIT ZATCA (Fatoora) e-invoicing for ERPNext v15/v16 by the Green Digitize author (same suite as Green E-Invoicing FBR for Pakistan): Phase 1 QR, Phase 2 UBL 2.1 XML + hash chain + XAdES signature, B2B clearance and B2C reporting, credit/debit notes, Sales + POS Invoice, guided onboarding from the Company form with encrypted secrets, bilingual EN/AR A4 + 80mm print formats, VAT summary/status reports.
- **How we can use it:** pitch Pakistan (FBR) + Saudi (ZATCA) e-invoicing as one NexTash compliance story for Gulf clients; validate against the ZATCA sandbox before promising compliance, with NBrain MENA as the comparison option.
- **GitHub:** https://github.com/greendigitize/green_einvoicing_ksa — `bench get-app https://github.com/greendigitize/green_einvoicing_ksa.git` (brand-new 13 Dec 2026 — sandbox-test first)

### UAE E-Invoicing for ERPNext — Peppol PINT AE send + receive (EmiraIT)
- **What/why:** free MIT app for UAE e-invoicing in the Peppol PINT AE format via an accredited service provider: sends Sales Invoices and credit notes (single, bulk, or auto on submit), free pre-send check naming missing fields, status with rejection reasons on every invoice updated every 15 minutes, e-invoice PDF/compliance record, and received e-invoices arrive hourly as draft Purchase Invoices (never auto-submitted). UAE VAT category mapping per item/tax template; ERPNext v15/v16.
- **How we can use it:** completes the Pakistan FBR + Saudi ZATCA + UAE Peppol e-invoicing trio for NexTash Gulf pitches; get an EmiraIT sandbox key and test send + receive on a dev bench before quoting — the live service plan is paid, price it in.
- **GitHub:** https://github.com/emirait/uae-einvoice-erpnext — `bench get-app https://github.com/emirait/uae-einvoice-erpnext` then `bench --site <site> install-app emirait_uae_einvoice` (MIT; brand-new 14 Dec 2026, 1 star — needs EmiraIT API key, sandbox first)

### Tremol Fiscalization — Tremol TIMS fiscal-device integration (Kenya)
- **What/why:** MIT app connecting ERPNext v16 Sales Invoices to Tremol TIMS fiscal devices via the ZFPLabServer service; disabled by default, Redis locks prevent concurrent device commands, scheduler flags transactions stuck in Processing as Uncertain for manual reconciliation; staging checklist for invoices, credit notes, cancellation and device timeouts.
- **How we can use it:** add Kenya TIMS to the NexTash compliance pitch (Pakistan FBR + Saudi ZATCA + UAE Peppol + Kenya fiscal devices); quote physical-device staging time explicitly and keep the Lab Server on a trusted network only.
- **GitHub:** https://github.com/pius-mn/tremol-fiscalization — `bench get-app https://github.com/pius-mn/tremol-fiscalization --branch version-16` (MIT; brand-new 14 Dec 2026, 0 stars — synchronous on submit/cancel, staging-test with the actual device first)

### Japan Workplace — Japanese workplace practices on Frappe v16
- **What/why:** GPL-3.0 Lifegence app adding what stock Frappe/HR/Raven do not cover: facility booking, ringi approval workflows with date-sealed printouts, circulation and surveys, bulletin board, group schedule, employee directory, whereabouts/phone memos, LINE clock-in and receipt-photo expense claims — on standard User/Employee/Company masters; optional HR, Raven and japan_hr_compliance.
- **How we can use it:** say yes to Japan-facing rollouts (subsidiaries, trading companies) where ringi and circulation are checked first; needs a Japanese-speaking champion to validate forms and approval rules.
- **GitHub:** https://github.com/lifegence/japan_workplace — `bench get-app https://github.com/lifegence/japan_workplace` (GPL-3.0; brand-new 15 Dec 2026, 0 stars — Japanese-first UI/docs, Frappe/ERPNext v16)
