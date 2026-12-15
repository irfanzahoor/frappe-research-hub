# Localisations — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 23 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### Pakistan Localisation (official, ERPNext 15+)
- **What/why:** official Pakistan app — Pakistani businesses ke liye tax setup, compliance aur reporting.
- **Hum isay kaise istemal kar sakte hain:** har Pakistani implementation par by default install karein — ye generic ERP vendors ke muqable mein hamari home-market advantage hai.
- **GitHub:** https://github.com/frappe/pakistan — `bench get-app https://github.com/frappe/pakistan`

### Saudi ZATCA e-Invoicing — e-invoicing compliance (Beveren)
- **What/why:** Saudi ZATCA standard ke liye e-invoicing.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jo Saudi Arabia mein bechte hain (ya Saudi exporters) — wahan compliance sakht requirement hai, aur app ki pricing ek conversation hai jise hum upsell ke liye use kar sakte hain.
- **GitHub:** https://github.com/Beveren-Software-Inc/ZATCA_Integration — `bench get-app https://github.com/Beveren-Software-Inc/ZATCA_Integration` (repo URL case is inconsistent between sources — verify exact path before installing)

### UAE VAT / ZATCA — Tax Authority e-invoicing for UAE
- **What/why:** UAE-based businesses ke liye e-invoicing compliance (paid, licence per company per year).
- **Hum isay kaise istemal kar sakte hain:** UAE clients ko offer karein — ek compliance add-on jo humein Gulf market ko theek se serve karne deta hai.
- **GitHub:** no public repo verified — Marketplace only (https://frappecloud.com/marketplace/apps/uae-zatca-e-invoicing)

### Bahrain VAT — VAT integration for Bahrain
- **What/why:** Bahrain ke liye VAT handling (paid app).
- **Hum isay kaise istemal kar sakte hain:** Bahraini clients ko UAE app ke saath Gulf-market package ke tor par offer karein.
- **GitHub:** no public repo verified — Marketplace only (search "Bahrain VAT" on https://cloud.frappe.io/marketplace)

### Indonesia Localisation — local accounting rules
- **What/why:** Indonesian businesses ke liye local compliance (paid app).
- **Hum isay kaise istemal kar sakte hain:** Indonesian clients ke liye use karein — ek under-served market jahan localisation sale jeetwa deti hai.
- **GitHub:** no public repo verified — Marketplace only (search "Indonesia Localisation" on https://cloud.frappe.io/marketplace)

### Kenya Compliance (KRA eTIMS) — Kenya Revenue Authority integration
- **What/why:** Kenyan businesses ke liye KRA eTIMS e-invoicing integration (paid).
- **Hum isay kaise istemal kar sakte hain:** Kenyan clients ko offer karein — us market mein compliance hi deciding factor hai.
- **GitHub:** no public repo verified — Marketplace only (search "Kenya Compliance" on https://cloud.frappe.io/marketplace)

### Portugal Localisation (Dokos) — PT tax + SAF-T
- **What/why:** Portuguese tax configuration, SAF-T reporting aur related compliance.
- **Hum isay kaise istemal kar sakte hain:** Portuguese clients ko offer karein — ek European market jahan localisation ki asli zaroorat hai.
- **GitHub:** https://github.com/dokos-io/portugal — `bench get-app https://github.com/dokos-io/portugal`

### EU VAT (OSS) — EU VAT One Stop Shop
- **What/why:** cross-border sales ke liye EU VAT OSS handle karta hai.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jo EU bhar mein bechte hain — iske baghair ye ek genuine blocker hai.
- **GitHub:** https://github.com/alyf-de/eu_vat — `bench get-app https://github.com/alyf-de/eu_vat` (free, GPL-3.0)

### German Localisation (official Frappe) — German compliance
- **What/why:** official German localisation — DATEV aur local tax handling.
- **Hum isay kaise istemal kar sakte hain:** German clients ko offer karein — official Frappe code isay propose karne ke liye safe choice banata hai.
- **GitHub:** https://github.com/frappe/german_localization — `bench get-app https://github.com/frappe/german_localization` (verify URL in repo README before installing)

### French Localisation (Dokos) — FEC reporting and French compliance
- **What/why:** FEC accounting files aur French compliance (paid, ~€100/month).
- **Hum isay kaise istemal kar sakte hain:** French clients ko offer karein — compliance sakht requirement hai, aur monthly price justify karna aasan hai.
- **GitHub:** https://github.com/dokos-io/france — `bench get-app https://github.com/dokos-io/france` (Frappe v15/v16)

### DACH Region / Swiss Localisation (Dokos) — Switzerland / DACH compliance
- **What/why:** Swiss/DACH accounting aur compliance.
- **Hum isay kaise istemal kar sakte hain:** Swiss/Austrian/German clients ko German app ke saath DACH package ke tor par offer karein.
- **GitHub:** https://github.com/dokos-io/dach — `bench get-app https://github.com/dokos-io/dach`

### ERPNext Sri Lanka (Hashnate) — Sri Lanka payroll, VAT aur bank payments
- **What/why:** ERPNext + HRMS ke liye Sri Lanka localisation — EPF, ETF aur APIT statutory payroll, EPF C-Form / ETF Return / APIT Schedule reports, VAT settings aur returns Sri Lanka tax-invoice print formats ke saath, aur SLIPS/COMBANK/SAMPATH/HNB/BOC bank payment exports. MIT, ERPNext required hai. (Kuch ghante purana, 0 stars — propose karne se pehle staging par test karein; ye October 2026 Marketplace wali "ERPNext Sri Lankan Localisation" se alag app hai.)
- **Hum isay kaise istemal kar sakte hain:** Sri Lankan clients ya Sri Lanka payroll wale South-Asian businesses ko offer karein — statutory payroll aur bank exports woh sakht requirements hain jo localisation deal jeetwate hain.
- **GitHub:** https://github.com/sivathees/erpnext_sri_lanka — `bench get-app https://github.com/sivathees/erpnext_sri_lanka`

### erp_enhancements — Frappe / ERPNext v16 ke liye Arabic base
- **What/why:** Almarai font app se hi serve hota hai (offline bhi chalta hai), core Frappe/ERPNext/HRMS/Insights strings ki Arabic wording, RTL chart fix aur chhoti Desk improvements — ek install mein Arabic-ready ERPNext, core mein koi change nahi. MIT, sirf v16.
- **Hum isay kaise istemal kar sakte hain:** Arabic-speaking prospects ke har demo par install karein aur Middle East implementations ki standard checklist mein shamil karein — ERPNext un ke liye bana hua lagta hai.
- **GitHub:** https://github.com/ahmadibrahimdev47/erp_enhancements — `bench get-app https://github.com/ahmadibrahimdev47/erp_enhancements.git`

### alad-frappe — Ethiopia ke liye Alad payment gateway (Telebirr, CBE, bank payments)
- **What/why:** Frappe/ERPNext v15/v16 mein Alad payment gateway — customers Payment Requests Telebirr, CBE aur doosre Ethiopian banks aur wallets se pay kar sakte hain; Alad har payment bank/wallet se confirm karta hai phir ERPNext record karta hai, aur webhook payload par kabhi trust nahi karta. MIT, tests + CI ke saath. Sirf ETB.
- **Hum isay kaise istemal kar sakte hain:** Ethiopian clients ko offer karein jo online payments lete hain — har client ke liye custom integration ki bajaye tayyar Telebirr/CBE gateway.
- **GitHub:** https://github.com/aladpay/alad-frappe — `bench get-app https://github.com/aladpay/alad-frappe` (MIT; bilkul naya, 0 stars — Payments app + Alad API key chahiye; sirf ETB)

### frappe-euer — German EÜR cash-basis profit report + VAT annual return (ERPNext v16)
- **What/why:** German sole traders ke liye EÜR profit report, VAT annual return figures aur AVEÜR banata hai, seedha ERPNext ledger se. GPL-3.0, CI ke saath.
- **Hum isay kaise istemal kar sakte hain:** DACH package mein shamil karein — German sole-trader prospect ko custom-build estimate ki bajaye EÜR ka tayyar jawab mile; quote karne se pehle aik dafa German tax adviser se output verify karwa lein.
- **GitHub:** https://github.com/hotfix/frappe-euer — `bench get-app https://github.com/hotfix/frappe-euer` (sirf Germany; bilkul naya, 0 stars)

### NBrain MENA Compliance — Pan-MENA e-invoicing (Saudi ZATCA, Egypt ETA, 8 VAT jurisdictions)
- **What/why:** Frappe v15/v16 aur ERPNext ke liye drop-in app — 8 MENA VAT jurisdictions mein e-invoicing compliance: Saudi ZATCA Phase 1 aur 2 (TLV Base64 QR + PIH hash chain), Egypt ETA v1.0 (canonical serializer + SHA-256 hash), 2- aur 3-decimal MENA VAT (SA 15%, EG 14%, AE 5%, BH 10%, OM 5%, JO 16%, MA 20%, TN 19%), aur Arabic Tafqeet, ZATCA QR, ETA hash, exact VAT aur IBAN validation ke liye Jinja2 print-format filters. Sales Invoice aur POS Invoice submit par validate hote hain.
- **Hum isay kaise istemal kar sakte hain:** Saudi clients ko fixed-price "ZATCA-ready" service offer karein — valid QR + hash chain qanooni zaroorat hai, nice-to-have nahi — aur wahi app Egypt, UAE, Bahrain, Oman, Jordan, Morocco aur Tunisia ke liye reuse karein; quote karne se pehle QR aur PIH chain ko ZATCA ke apne validator se verify karein.
- **GitHub:** https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance — `bench get-app https://github.com/NBrain-Studio/frappe-nbrain-mena-compliance` (MIT; bilkul naya, 0 stars — validation hooks + print-format helpers, koi naya DocType nahi; pehle dev bench par test karein)

### Japan Banking (japan_banking) — Zengin bank transfers and deposit reconciliation for ERPNext
- **What/why:** ERPNext v16 ke liye Japanese banking — Zengin-format transfer files (general/salary/bonus, 120-byte Shift_JIS), payment runs jo unpaid Purchase Invoices ko supplier ke hisaab se group karke transfer data + draft Payment Entries banate hain, aur Bank Statement Import se deposit reconciliation jo payer ke kana naam + amount ko open Sales Invoices se match karti hai, sender ke kaate hue transfer fee ke saath bhi. Author ki japan_compliance app se alag hai, akeli bhi install ho sakti hai.
- **Hum isay kaise istemal kar sakte hain:** sirf Japan-facing leads ke liye rakhein — agar koi Japanese company ya partner ERPNext ka poochay to implementation aur pehli transfer file ki verification paid kaam ke tor par offer karein; Pakistan/Gulf clients ke liye is ka koi use nahi.
- **GitHub:** https://github.com/lifegence/japan_banking — `bench get-app https://github.com/lifegence/japan_banking` (GPL-3.0; 12 Dec 2026 ko bilkul naya, 0 stars, README Japanese mein, sirf Japan ke liye; tests ko japan_compliance masters chahiye — bank ko bhejne se pehle transfer files verify karein)

---

### frappe-rtl-shield — Desk ke liye Urdu/Arabic RTL hygiene
- **What/why:** Frappe & ERPNext v15/v16 ke liye scoped Urdu (ur) & Arabic (ar) RTL utility — Desk grid alignment, LTR technical-field inversion (phone, email, invoice codes, IBAN, currency), breadcrumb/sidebar mirroring, print-format alignment aur label clipping ko paanch toggleable layers mein theek karta hai, English/LTR sessions aur core templates ko chhuye baghair.
- **Hum isay kaise istemal kar sakte hain:** har Urdu/Arabic client rollout (Pakistan + Gulf) mein bundle karein taake phone/IBAN/invoice numbers ulta render na hon — ye visible polish NexTash install ko alag dikhati hai.
- **GitHub:** https://github.com/maxfuzion/frappe-rtl-shield — `bench get-app https://github.com/maxfuzion/frappe-rtl-shield` (MIT; brand-new 12 Dec 2026, 0 stars — pehle dev bench par Urdu user ke saath test karein)

### Green E-Invoicing FBR — Pakistan FBR / PRAL digital invoicing
- **What/why:** ERPNext v15/v16 Sales + POS Invoices ke liye FBR/PRAL Digital Invoicing (DI API v1.12) — Valid/Invalid/Failed status, FBR number + QR, Sandbox/Production/Offline Test simulator, auto-send ya bulk manual send, 10-minute auto-retry, returns Debit Note ke tor par, mukammal Pakistan tax structure (18%/17%, Further/Extra Tax, FED, withholding, provincial PRA/SRB/KPRA/BRA/ICT, 236G/236H) FBR reports aur print formats ke saath.
- **Hum isay kaise istemal kar sakte hain:** is hafte Offline Test mode mein test karein, phir har Pakistan proposal mein "FBR digital invoicing setup" fixed-price line ke tor par add karein, custom development quote karne ke bajaye.
- **GitHub:** https://github.com/greendigitize/green_einvoicing_fbr — `bench get-app https://github.com/greendigitize/green_einvoicing_fbr` (MIT; bilkul naya 13 Dec 2026, 0 stars — pehle dev bench par Offline/Sandbox test karein, Production FBR par untested kabhi nahi)

### Green E-Invoicing KSA — ERPNext ke liye Saudi ZATCA Phase 1 + 2
- **What/why:** ERPNext v15/v16 ke liye muft MIT ZATCA (Fatoora) e-invoicing, Green Digitize author ki (Pakistan wali Green E-Invoicing FBR ki hi suite): Phase 1 QR, Phase 2 UBL 2.1 XML + hash chain + XAdES signature, B2B clearance aur B2C reporting, credit/debit notes, Sales + POS Invoice, Company form se guided onboarding encrypted secrets ke saath, EN/AR A4 + 80mm print formats, VAT summary/status reports.
- **Hum isay kaise istemal kar sakte hain:** Gulf clients ko Pakistan (FBR) + Saudi (ZATCA) e-invoicing ek hi NexTash compliance story ke tor par pitch karein; compliance ka wada karne se pehle ZATCA sandbox par validate karein, NBrain MENA comparison option rakhein.
- **GitHub:** https://github.com/greendigitize/green_einvoicing_ksa — `bench get-app https://github.com/greendigitize/green_einvoicing_ksa.git` (13 Dec 2026 ko naya — pehle sandbox test)

### UAE E-Invoicing for ERPNext — Peppol PINT AE bhejna + receive karna (EmiraIT)
- **What/why:** UAE e-invoicing ke liye free MIT app, Peppol PINT AE format mein accredited service provider ke through: Sales Invoices aur credit notes bhejta hai (single, bulk, ya submit par auto), bhejne se pehle free check missing fields ke naam batata hai, har invoice par status rejection reasons ke saath (har 15 minute update), e-invoice PDF/compliance record, aur received e-invoices har ghante draft Purchase Invoices ban kar aati hain (kabhi auto-submit nahi). UAE VAT category mapping item/tax template par; ERPNext v15/v16.
- **Hum isay kaise istemal kar sakte hain:** Pakistan FBR + Saudi ZATCA + UAE Peppol e-invoicing trio mukammal karta hai NexTash Gulf pitches ke liye; EmiraIT sandbox key le kar dev bench par send + receive test karein quote se pehle — live service plan paid hai, price mein shamil karein.
- **GitHub:** https://github.com/emirait/uae-einvoice-erpnext — `bench get-app https://github.com/emirait/uae-einvoice-erpnext` phir `bench --site <site> install-app emirait_uae_einvoice` (MIT; bilkul naya 14 Dec 2026, 1 star — EmiraIT API key chahiye, pehle sandbox)

### Tremol Fiscalization — Tremol TIMS fiscal-device integration (Kenya)
- **Kya/kyun:** MIT app jo ERPNext v16 Sales Invoices ko ZFPLabServer service ke zariye Tremol TIMS fiscal devices se jodta hai; default disabled, Redis locks concurrent device commands rokte hain, scheduler Processing mein atki transactions ko Uncertain mark karta hai manual reconciliation ke liye; invoices, credit notes, cancellation aur device timeouts ki staging checklist shamil hai.
- **Hum isay kaise istemal kar sakte hain:** Kenya TIMS ko NexTash compliance pitch mein shamil karein (Pakistan FBR + Saudi ZATCA + UAE Peppol + Kenya fiscal devices); physical-device staging ka time alag se quote karein aur Lab Server sirf trusted network par rakhein.
- **GitHub:** https://github.com/pius-mn/tremol-fiscalization — `bench get-app https://github.com/pius-mn/tremol-fiscalization --branch version-16` (MIT; brand-new 14 Dec 2026, 0 stars — submit/cancel par synchronous hai, pehle asal device ke saath staging-test karein)

### Japan Workplace — Japanese workplace practices Frappe v16 par
- **Kya/kyun:** GPL-3.0 Lifegence app jo wo cheezein jodta hai jo stock Frappe/HR/Raven mein nahi hain: facility booking, date-sealed printouts ke saath ringi approval workflows, circulation aur surveys, bulletin board, group schedule, employee directory, whereabouts/phone memos, LINE clock-in aur receipt-photo expense claims — standard User/Employee/Company masters par; optional HR, Raven aur japan_hr_compliance.
- **Hum isay kaise istemal kar sakte hain:** Japan-facing rollouts (subsidiaries, trading companies) ke liye haan keh sakte hain jahan ringi aur circulation sab se pehle check hote hain; forms aur approval rules validate karne ke liye Japanese-speaking champion chahiye.
- **GitHub:** https://github.com/lifegence/japan_workplace — `bench get-app https://github.com/lifegence/japan_workplace` (GPL-3.0; brand-new 15 Dec 2026, 0 stars — Japanese-first UI/docs, Frappe/ERPNext v16)
