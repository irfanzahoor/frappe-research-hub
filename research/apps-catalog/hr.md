# HR — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 9 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


**Baseline:** **Frappe HR / HRMS** (official) — https://github.com/frappe/hrms, `bench get-app hrms` — employee lifecycle, leave, attendance, expense claims, performance, payroll, recruitment; free GPL-3.0, v14–v16. **How we can use it:** sell HRMS as a standalone add-on to clients running ERPNext without HR; the ESS PWA at `/hrms` is a mobile attendance pitch for factories with shift workers.

### Discipline HR — attendance discipline & automated payroll penalties
- **What/why:** grace periods and automatic payroll deductions for late attendance — the rules every HR client asks for but HRMS does not ship.
- **How we can use it:** offer it to factories with shift workers where late-coming is a daily HR headache — it replaces the manual spreadsheet the HR head maintains today.
- **GitHub:** https://github.com/cre8tivMaxx/discipline_hr — `bench get-app https://github.com/cre8tivMaxx/discipline_hr`

### Biometric Attendance Sync Tool — ZKTeco fingerprint devices → ERPNext (official Frappe)
- **What/why:** polls biometric devices and syncs punches into Employee Checkin records — no manual CSV imports.
- **How we can use it:** include it in every HRMS proposal for factories/offices that already have ZKTeco machines — punches flow into auto-attendance, a quick win that makes the HR sale easier.
- **GitHub:** https://github.com/frappe/biometric-attendance-sync-tool — not a bench app; clone and run the Python sync scripts: `git clone https://github.com/frappe/biometric-attendance-sync-tool.git`

### washingtonia_attendance — ZKTeco ADMS push-protocol attendance gateway for Frappe/HRMS v16
- **What/why:** serves the ZKTeco ADMS `/iclock` endpoints itself (no nginx rewrite): terminals push punches and biometric templates, kept as an append-only event log and projected into HRMS Employee Checkin records; protocol layer stdlib-only and fixture-tested.
- **How we can use it:** the tested gateway for the constant HRMS ask of pushing ZKTeco attendance in — offer it as a ready-made piece in HRMS implementations instead of a one-off script.
- **GitHub:** https://github.com/azharul-islam/washingtonia_attendance — `bench get-app https://github.com/azharul-islam/washingtonia_attendance.git` (MIT, Frappe v16)

### Welcome Aboard — access-request approvals in Telegram for ERPNext onboarding
- **What/why:** employee access requests live in ERPNext and managers approve them in Telegram (via Activepieces flows). Core rules are database-free and unit-tested without a bench.
- **How we can use it:** offer it with the next HRMS implementation where onboarding access is a manual WhatsApp/email chase — approvals in Telegram, tracked in ERPNext.
- **GitHub:** https://github.com/AlionaVr/welcome_aboard — `bench get-app https://github.com/AlionaVr/welcome_aboard --branch main` (MIT; brand-new, 0 stars — needs the Activepieces flows from the project repo to run end to end; test on a dev bench first)

### zk-attendance-erpnext — ZKTeco USB export → ERPNext Attendance, with break-aware hours
- **What/why:** a small Python CLI tool that imports a ZKTeco fingerprint terminal's USB export (`attlog.dat`) into ERPNext / Frappe HR Attendance — one Attendance record per person per day with net hours, and a flag explaining each day (double taps merged, break found from the times, missing punches handled). Dry run by default, only writes draft records, never touches submitted ones; re-runnable against rolling exports. No dependencies — pure Python 3.11+ standard library.
- **How we can use it:** the quick billable fix for any client whose HR attendance is still a spreadsheet — export, dry run, review the flags, submit; answer the forum's ZKTeco threads with it (free lead generation in front of people with the exact problem). Keep it in the NexTash toolbox.
- **GitHub:** https://github.com/TDC-HussainAJ/zk-attendance-erpnext — not a bench app; `pip install git+https://github.com/TDC-HussainAJ/zk-attendance-erpnext` (MIT; brand-new, 0 stars — tested with ZKTeco firmware that writes the documented `attlog.dat` layout; dry-run first on a dev site)

### HR Requests — overtime and work-from-home requests for HRMS
- **What/why:** a Frappe app for Overtime Requests and Work From Home Requests in ERPNext / HRMS v15. Both follow the same flow: Draft → Pending Manager (approver from the employee's Reports To) → Approved/Rejected, escalating to Pending HR after a configurable number of days; nobody can approve their own request; after sending, only HR can change what the manager is approving. Overtime hours computed from From/To times (overnight handled), Day Type from the Holiday List, overtime must fall outside the shift. On approval, WFH days are marked Work From Home in Attendance (cancelling undoes it). Ships an Overtime Summary report, HR Requests Settings, and a test suite.
- **How we can use it:** add it to the standard HRMS implementation checklist — install on staging, run one overtime and one WFH request through the manager-approval flow, and bundle it into the HRMS package price; check v16 compatibility on a dev bench first, it is written for v15.
- **GitHub:** https://github.com/AbdulrahmanAloqayli-nss/hr_requests — `bench get-app https://github.com/AbdulrahmanAloqayli-nss/hr_requests` then `bench --site your-site install-app hr_requests` (MIT; brand-new, 0 stars — needs HRMS on the site; written for Frappe/ERPNext/HRMS v15; test on a dev bench first)
---

### DTK Finance — per-invoice VAT expense claims with clean GL lines
- **What/why:** ERPNext / Frappe HR expense claims where each row is one invoice with its own VAT rate/amount (15% default), attachment and supplier VAT number. The Taxes and Charges table is rebuilt on every save; one VAT GL line per invoice on the Input VAT Account, each line remarked with that invoice's description (stock HRMS posts one line per account with a single remark); project rows post to Capital Work in Progress; GL Preview included. Works via Desk, HR mobile app, REST API or Data Import.
- **How we can use it:** input-VAT recovery with per-invoice audit traceability for Saudi/UAE HRMS clients — test a multi-invoice claim (with a CWIP project row) on a v15 dev bench and keep screenshots for HRMS proposals.
- **GitHub:** https://github.com/t1nk333r/dtk_finance — `bench get-app https://github.com/t1nk333r/dtk_finance` then `bench --site <site> install-app dtk_finance` (MIT; brand-new 14 Dec 2026, 0 stars — needs ERPNext + HRMS v15, v16 not yet claimed)

### Travel Reimbursement — local conveyance claims for HRMS
- **What/why:** employees claim mileage (own car or two-wheeler) and actual fares (metro, rail, bus, auto, rickshaw, taxi, toll, parking); manager + Finance approval; reimbursement through standard ERPNext/HRMS documents. Per-km rates are effective-dated data (`Travel Rate Master`) with company/department overrides and a global fallback; the applied rate is copied onto each claim. No core files modified.
- **How we can use it:** conveyance/mileage claims are a near-universal Pakistan/Gulf HR ask — set up a sample rate master (car/bike per-km) on the demo bench so HRMS prospects see their own policy working instead of a slide.
- **GitHub:** https://github.com/Yaiphalemba/travel_reimbursement — `bench get-app https://github.com/Yaiphalemba/travel_reimbursement` then `bench --site <site> install-app travel_reimbursement` (MIT; brand-new 14 Dec 2026, 0 stars — evaluate on a dev bench first)

### PunchCore (punchcore) — biometric attendance, exception approval and overtime payroll for Frappe HR v16
- **What/why:** MIT app for Frappe/ERPNext/Frappe HR v16: token-authenticated punch API queues biometric check-ins into idempotent Employee Checkins (bad records isolated in Error Log); a daily job flags missing punch-out, weekday overtime (1.5x) and holiday overtime (2.0x) as draft Attendance Exceptions for HR approval; Salary Slip hooks inject approved overtime (`base / 240`), lock paid exceptions on submit and unlock on cancel. Analytics report + integration tests; core HRMS untouched.
- **How we can use it:** a ready biometric-to-payroll demo for factories/warehouses already running fingerprint devices — auditable HR corrections and overtime into payroll without monthly spreadsheets, instead of per-site custom code.
- **GitHub:** https://github.com/yashkarpe27/punchcore — `bench get-app https://github.com/yashkarpe27/punchcore --branch version-16` then `bench --site <site> install-app punchcore`, `bench --site <site> migrate` (MIT; brand-new 29 Dec 2026, 0 stars, single author; overtime multipliers and /240 divisor built in — confirm against client policy; needs Attendance Device IDs, Shift/Holiday List and an `Overtime Pay` component set up first)
