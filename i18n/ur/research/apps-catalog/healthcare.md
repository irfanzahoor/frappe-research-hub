# Healthcare — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 1 app hai. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### Fossible HIS (Biograph) — open-source hospital information system on Frappe/ERPNext
- **What/why:** Frappe aur ERPNext par bana hua production-grade Hospital Information System — EHR, OPD/IPD, ADT aur bed management, lab (LIS with LOINC), radiology (RIS with DICOM), pharmacy, billing aur insurance/RCM, inventory, HR/payroll aur accounting ek hi database par; standards FHIR R4, HL7, DICOM, LOINC, ICD-10, SNOMED-CT; HIPAA-ready, ABDM aur NABH support; har doctype REST expose karta hai aur Hydra MCP se AI agents ko typed, permissioned tool surface milta hai. Frappe Cloud par one-click install bhi available hai.
- **Hum isay kaise istemal kar sakte hain:** hospital implementations offer karein clinical side scratch se banaye baghair — OPD/IPD, pharmacy, lab, billing aur HR ek hi system mein, aur maujooda ERPNext Healthcare knowledge seedha transfer ho jata hai.
- **GitHub:** https://github.com/Tacten/HealthCentral — `bench get-app https://github.com/Tacten/HealthCentral` (GPL-3.0; repo ka naam `biograph` se badal kar `HealthCentral` hua, default branch `biograph-fh`, app ka naam `healthcare`)

---
