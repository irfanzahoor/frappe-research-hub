# Healthcare — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 1 app in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### Fossible HIS (Biograph) — open-source hospital information system on Frappe/ERPNext
- **What/why:** production-grade Hospital Information System built natively on Frappe and ERPNext — EHR, OPD/IPD, ADT and bed management, lab (LIS with LOINC), radiology (RIS with DICOM), pharmacy, billing and insurance/RCM, inventory, HR/payroll and accounting on one database; standards FHIR R4, HL7, DICOM, LOINC, ICD-10, SNOMED-CT; HIPAA-ready, ABDM and NABH support; every doctype exposes REST and Hydra MCP gives AI agents a typed, permissioned tool surface. Also a one-click install on Frappe Cloud.
- **How we can use it:** offer hospital implementations without building the clinical side from scratch — OPD/IPD, pharmacy, lab, billing and HR in one system, and existing ERPNext Healthcare knowledge transfers directly.
- **GitHub:** https://github.com/Tacten/HealthCentral — `bench get-app https://github.com/Tacten/HealthCentral` (GPL-3.0; repo renamed from `biograph`, default branch `biograph-fh`, app name `healthcare`)

---
