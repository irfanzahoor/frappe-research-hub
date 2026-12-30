# HR — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 9 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


**Baseline:** **Frappe HR / HRMS** (official) — https://github.com/frappe/hrms, `bench get-app hrms` — employee lifecycle, leave, attendance, expense claims, performance, payroll, recruitment; free GPL-3.0, v14–v16. **Hum isay kaise istemal kar sakte hain:** HRMS ko un clients ko standalone add-on ke tor par bechein jo ERPNext bina HR ke chala rahe hain; `/hrms` par ESS PWA shift workers wali factories ke liye mobile attendance pitch hai.

### Discipline HR — attendance discipline & automated payroll penalties
- **What/why:** late attendance par grace periods aur automatic payroll deductions — woh rules jo har HR client mangta hai lekin HRMS mein nahi hain.
- **Hum isay kaise istemal kar sakte hain:** shift workers wali factories ko offer karein jahan late-coming roz ka HR headache hai — ye woh manual spreadsheet replace kar deta hai jo HR head aaj maintain karta hai.
- **GitHub:** https://github.com/cre8tivMaxx/discipline_hr — `bench get-app https://github.com/cre8tivMaxx/discipline_hr`

### Biometric Attendance Sync Tool — ZKTeco fingerprint devices → ERPNext (official Frappe)
- **What/why:** biometric devices ko poll karta hai aur punches ko Employee Checkin records mein sync karta hai — manual CSV imports ki zaroorat nahi.
- **Hum isay kaise istemal kar sakte hain:** har HRMS proposal mein shamil karein un factories/offices ke liye jin ke paas pehle se ZKTeco machines hain — punches auto-attendance mein flow karte hain, ek quick win jo HR sale ko asaan bana deta hai.
- **GitHub:** https://github.com/frappe/biometric-attendance-sync-tool — not a bench app; clone and run the Python sync scripts: `git clone https://github.com/frappe/biometric-attendance-sync-tool.git`

### washingtonia_attendance — ZKTeco ADMS push-protocol attendance gateway for Frappe/HRMS v16
- **What/why:** ZKTeco ADMS `/iclock` endpoints khud serve karta hai (nginx rewrite nahi chahiye): terminals punches aur biometric templates bhejte hain, jo append-only event log mein rehte hain aur HRMS Employee Checkin records mein project hote hain; protocol layer stdlib-only aur fixture-tested hai.
- **Hum isay kaise istemal kar sakte hain:** HRMS mein ZKTeco attendance lane ke is mustaqil sawal ka tested gateway — one-off script ki bajaye HRMS implementations mein ready-made piece offer karein.
- **GitHub:** https://github.com/azharul-islam/washingtonia_attendance — `bench get-app https://github.com/azharul-islam/washingtonia_attendance.git` (MIT, Frappe v16)

### Welcome Aboard — ERPNext onboarding ke liye Telegram mein access-request approvals
- **What/why:** employee access requests ERPNext mein rehti hain aur managers Telegram mein approve karte hain (Activepieces flows se). Core rules database-free hain aur bench ke baghair unit-tested hain.
- **Hum isay kaise istemal kar sakte hain:** agle HRMS implementation ke saath offer karein jahan onboarding access aaj manual WhatsApp/email chase hai — approvals Telegram mein, tracking ERPNext mein.
- **GitHub:** https://github.com/AlionaVr/welcome_aboard — `bench get-app https://github.com/AlionaVr/welcome_aboard --branch main` (MIT; bilkul naya, 0 stars — end to end chalne ke liye project repo ki Activepieces flows chahiye; pehle dev bench par test karein)

### zk-attendance-erpnext — ZKTeco USB export se ERPNext Attendance, break-aware hours ke saath
- **What/why:** aik chhota Python CLI tool jo ZKTeco fingerprint terminal ke USB export (`attlog.dat`) ko ERPNext / Frappe HR Attendance mein import karta hai — har shakhs ke har din ke liye aik Attendance record net hours ke saath, aur har din ke liye aik flag jo batata hai ke aisa kyun hua (double taps merge, break times se dhoondha jata hai, missing punches handle hote hain). Default dry run hai, sirf draft records likhta hai, submitted records ko kabhi nahi chherta; rolling exports par dobara chalaya ja sakta hai. Koi dependency nahi — pure Python 3.11+ standard library.
- **Hum isay kaise istemal kar sakte hain:** kisi bhi client ke liye quick billable fix jis ki HR attendance abhi bhi spreadsheet hai — export, dry run, flags review, submit; forum ke ZKTeco threads ka jawab is se dein (un logon ke samne free lead generation jin ko yehi problem hai). NexTash toolbox mein rakhein.
- **GitHub:** https://github.com/TDC-HussainAJ/zk-attendance-erpnext — bench app nahi; `pip install git+https://github.com/TDC-HussainAJ/zk-attendance-erpnext` (MIT; bilkul naya, 0 stars — usi ZKTeco firmware par tested hai jo documented `attlog.dat` layout likhta hai; pehle dev site par dry-run karein)

### HR Requests — HRMS ke liye overtime aur work-from-home requests
- **What/why:** ERPNext / HRMS v15 ke liye Frappe app — Overtime Requests aur Work From Home Requests. Dono aik hi flow se guzarte hain: Draft → Pending Manager (approver employee ki Reports To se) → Approved/Rejected, configurable dinon ke baad Pending HR ko escalate; koi apni request khud approve nahi kar sakta; bhejne ke baad sirf HR change kar sakta hai ke manager kya approve kar raha hai. Overtime hours From/To times se compute hote hain (overnight handle), Day Type Holiday List se, overtime shift se bahar hona chahiye. Approval par WFH din Attendance mein Work From Home mark ho jate hain (cancel karne se undo). Overtime Summary report, HR Requests Settings aur test suite shamil hai.
- **Hum isay kaise istemal kar sakte hain:** standard HRMS implementation checklist mein add karein — staging par install karein, aik overtime aur aik WFH request manager-approval flow se guzarein, aur HRMS package ki price mein bundle karein; v16 compatibility pehle dev bench par check karein, ye v15 ke liye likha hai.
- **GitHub:** https://github.com/AbdulrahmanAloqayli-nss/hr_requests — `bench get-app https://github.com/AbdulrahmanAloqayli-nss/hr_requests` phir `bench --site your-site install-app hr_requests` (MIT; bilkul naya, 0 stars — site par HRMS chahiye; Frappe/ERPNext/HRMS v15 ke liye likha hai; pehle dev bench par test karein)
---

### DTK Finance — per-invoice VAT expense claims, saaf GL lines ke saath
- **What/why:** ERPNext / Frappe HR expense claims jahan har row aik invoice hai apne VAT rate/amount (15% default), attachment aur supplier VAT number ke saath. Taxes and Charges table har save par dobara banti hai; har invoice ki aik VAT GL line Input VAT Account par, har line par usi invoice ki description remark mein (stock HRMS aik line per account, aik hi remark deta hai); project rows Capital Work in Progress par post hoti hain; GL Preview shamil hai. Desk, HR mobile app, REST API ya Data Import — sab se chalta hai.
- **Hum isay kaise istemal kar sakte hain:** Saudi/UAE HRMS clients ke liye input-VAT recovery per-invoice audit traceability ke saath — v15 dev bench par multi-invoice claim (CWIP project row ke saath) test karein aur HRMS proposals ke liye screenshots rakhein.
- **GitHub:** https://github.com/t1nk333r/dtk_finance — `bench get-app https://github.com/t1nk333r/dtk_finance` phir `bench --site <site> install-app dtk_finance` (MIT; bilkul naya 14 Dec 2026, 0 stars — ERPNext + HRMS v15 chahiye, v16 abhi claim nahi)

### Travel Reimbursement — HRMS ke liye local conveyance claims
- **What/why:** employees mileage (apni car ya two-wheeler) aur asal fares (metro, rail, bus, auto, rickshaw, taxi, toll, parking) claim karte hain; manager + Finance approval; reimbursement standard ERPNext/HRMS documents se. Per-km rates effective-dated data hain (`Travel Rate Master`) company/department overrides aur global fallback ke saath; applied rate har claim par copy ho jata hai. Koi core file modify nahi hoti.
- **Hum isay kaise istemal kar sakte hain:** conveyance/mileage claims Pakistan/Gulf HR ki aam demand hain — demo bench par sample rate master (car/bike per-km) set karein taake HRMS prospects ko slide ki bajaye apni policy chalti hui nazar aaye.
- **GitHub:** https://github.com/Yaiphalemba/travel_reimbursement — `bench get-app https://github.com/Yaiphalemba/travel_reimbursement` phir `bench --site <site> install-app travel_reimbursement` (MIT; bilkul naya 14 Dec 2026, 0 stars — pehle dev bench par evaluate karein)

### PunchCore (punchcore) — Frappe HR v16 ke liye biometric attendance, exception approval aur overtime payroll
- **What/why:** Frappe/ERPNext/Frappe HR v16 ke liye MIT app: token-authenticated punch API biometric check-ins ko queue kar ke idempotent Employee Checkins banati hai (kharab records Error Log mein alag); rozana job missing punch-out, weekday overtime (1.5x) aur holiday overtime (2.0x) ko draft Attendance Exceptions ke tor par flag karti hai HR approval ke liye; Salary Slip hooks approved overtime (`base / 240`) inject karte hain, paid exceptions submit par lock aur cancel par unlock hote hain. Analytics report + integration tests; core HRMS untouched.
- **Hum isay kaise istemal kar sakte hain:** fingerprint devices chala rahi factories/warehouses ke liye ready biometric-to-payroll demo — auditable HR corrections aur overtime payroll mein bina monthly spreadsheets ke, har site ke custom code ki bajaye.
- **GitHub:** https://github.com/yashkarpe27/punchcore — `bench get-app https://github.com/yashkarpe27/punchcore --branch version-16` phir `bench --site <site> install-app punchcore`, `bench --site <site> migrate` (MIT; bilkul naya 29 Dec 2026, 0 stars, single author; overtime multipliers aur /240 divisor built-in hain — client policy se confirm karein; pehle Attendance Device IDs, Shift/Holiday List aur `Overtime Pay` component set up chahiye)
