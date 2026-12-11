# HR — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 6 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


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
