# Productivity — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 17 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### Frappe Learning — LMS / academy inside Frappe (official Frappe)
- **What/why:** ERP ke andar courses, lessons aur quizzes — staff aur clients ki training ke liye.
- **Hum isay kaise istemal kar sakte hain:** client training academy isi par banayein — naye users ke liye onboarding courses, progress tracked ke saath. NexTash ki apni onboarding ke liye bhi use karein.
- **GitHub:** https://github.com/frappe/learning — `bench get-app https://github.com/frappe/learning` (verify exact bench command in the repo README)

### Frappe Insights — BI dashboards (official Frappe)
- **What/why:** Frappe/ERPNext ke liye official BI tool — live data par dashboards, managers ke liye self-service.
- **Hum isay kaise istemal kar sakte hain:** har go-live ke baad Insights dashboard package ko phase-2 sale ke tor par bechein — sales, stock aur finance dashboards, Excel exports ki zaroorat nahi. Note: v3.50 (Nov 2026) removed v2 — migrate v2 dashboards before upgrading.
- **GitHub:** https://github.com/frappe/insights — `bench get-app https://github.com/frappe/insights` (free MIT)

### Frappe Drive — file management + Google Docs clone (official Frappe)
- **What/why:** Frappe ke andar file storage aur collaborative docs — same system mein Google Drive/Docs ka replacement.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jo sirf shared files ke liye Google Workspace/SharePoint ke paise de rahe hain — ye documents ko ERP ke andar rakhta hai.
- **GitHub:** https://github.com/frappe/drive — `bench get-app https://github.com/frappe/drive`

### Frappe Gameplan — project management inside Frappe (official Frappe)
- **What/why:** Frappe ke andar project planning aur tracking — un clients ke liye jo projects alag tool mein chalate hain.
- **Hum isay kaise istemal kar sakte hain:** service/project clients ko unke alag project tool ki jagah offer karein — do systems ke bajaye ek system.
- **GitHub:** https://github.com/frappe/gameplan — `bench get-app https://github.com/frappe/gameplan`

### Frappe Wiki — wiki / knowledge base (official Frappe)
- **What/why:** Frappe ke andar ek wiki — documentation aur SOPs wahin jahan team pehle se kaam karti hai.
- **Hum isay kaise istemal kar sakte hain:** implementation ke doran client ki SOP library isi par banayein — ye handover ka hissa ban jati hai aur support calls kam kar deti hai.
- **GitHub:** https://github.com/frappe/wiki — `bench get-app https://github.com/frappe/wiki`

### Frappe Email Flow — visual email automation builder
- **What/why:** email flows ka visual builder — welcome sequences, reminders, follow-ups — server scripts likhe baghair.
- **Hum isay kaise istemal kar sakte hain:** un sales/service clients ko offer karein jo har roz wahi emails haath se bhejte hain — ye repetitive follow-ups automate kar deta hai.
- **GitHub:** https://github.com/Alex-Yablonsky/frappe-email-flow — `bench get-app https://github.com/Alex-Yablonsky/frappe-email-flow`

### Frappe Builder — no-code website & page builder (official Frappe)
- **What/why:** marketing pages aur customer portals visually banayein — frappe.io khud isi se bana hai; editor mein AI assistant "Bob" (Nov 2026); v1.31.0 se MIT licence.
- **Hum isay kaise istemal kar sakte hain:** client marketing pages aur portals ko kisi bhi implementation ke saath fixed-price add-on ke tor par deliver karein — alag website project ki zaroorat nahi.
- **GitHub:** https://github.com/frappe/builder — `bench get-app https://github.com/frappe/builder`

### Frappe Cloud 2.0 — hosting rebuild (Pilot / Atlas / Central)
- **What/why:** naya Frappe Cloud — root/SSH wale VMs, one-click apps, Object Storage, LLMs; public beta 24 Nov 2026, target Jan 2027; Bench archived.
- **Hum isay kaise istemal kar sakte hain:** hosting-migration clients ko Cloud 2.0 VMs par move karein jab ye live ho — isolated VMs downtime complaints ka jawab hain. "Bench to Cloud 2.0" migration ko ek service ke tor par offer karein.
- **GitHub:** no repo — Frappe Cloud product, https://discuss.frappe.io/t/frappe-cloud-2-0-is-in-public-beta/165969

### contract_management — Contract Lifecycle Management for ERPNext
- **What/why:** contracts, counterparty portal API ke saath; CI ke saath bana hai (har push par install + unit tests) aur Frappe Semgrep linting.
- **Hum isay kaise istemal kar sakte hain:** un clients ko offer karein jo supplier aur customer contracts abhi bhi spreadsheets mein track karte hain — counterparty portal se doosri party apna contract email chains ke baghair dekh sakti hai.
- **GitHub:** https://github.com/susan2610/contract_management — `bench get-app https://github.com/susan2610/contract_management --branch develop` (MIT)

### lily-productivity — ERPNext enhancement suite: toolbar, themes, direct payment vouchers
- **What/why:** universal toolbar 37 context-sensitive functions ke saath, 10 presets wala Theme Manager, aur Direct Payment Voucher — cash/bank/cheque expense payments jo native Journal Entries post karte hain, duplicate protection ke saath. MIT, v16.61.0 par tested.
- **Hum isay kaise istemal kar sakte hain:** dev bench par Direct Payment Voucher se chhoti cash expenses try karein — ek screen mein expense payments, accounting native; agar theek chale to accounts-heavy clients ki standard site setup mein shamil karein.
- **GitHub:** https://github.com/Nuwankcs/lily-productivity — `bench get-app https://github.com/Nuwankcs/lily-productivity.git` (MIT; bilkul naya, 0 stars — pehle dev bench par test karein; Direct Payment Voucher sirf company currency mein, foreign currency nahi, invoices settle nahi karta)

### Benchpress Scheduler — apni Frappe site par self-hosted booking links (Frappe v16)
- **What/why:** Frappe v16 ke liye booking aur scheduling — booking links, team round robin, Google Meet aur Zoho integrations, kisi bhi page par embeds, aur reports. Vue + Reka UI frontend, wiki user guide.
- **Hum isay kaise istemal kar sakte hain:** intro calls aur support slots ke booking links external scheduler ke bajaye NexTash ki apni Frappe site par lagayein; phir yehi setup clinics, consultants aur training clients ko offer karein jo appointments lete hain.
- **GitHub:** https://github.com/Venkateshvenki404224/benchpress_scheduler — `bench get-app https://github.com/Venkateshvenki404224/benchpress_scheduler` (MIT; bilkul naya, 0 stars — pehle dev bench par test karein; sirf Frappe v16)

### Project From Sales Order — submit par templated projects
- **What/why:** submitted Sales Order ke liye us ke Project Template se project banata hai, to project apni tasks ke saath start hota hai — ERPNext ka built-in Create → Project template khali chhor deta hai, aur baad mein lagaya hua template kabhi tasks nahi banata. Order kabhi block nahi hota (creation commit ke baad queue hoti hai), idempotent hai, Administrator ke tor par chalta hai.
- **Hum isay kaise istemal kar sakte hain:** project-based clients (engineering, services, construction) ko offer karein — Sales Order → Project handover automatic ho jata hai; ek asal project template ke saath demo bench par dikhayein ke order submit hote hi project tasks ke saath ban jata hai.
- **GitHub:** https://github.com/openso-de/project-from-sales-order — `bench get-app https://git.openso.de/openso/project-from-sales-order` (MIT; canonical repo git.openso.de hai, GitHub us ka mirror hai — app install ke baad switched off rehta hai jab tak settings mein enable na karein; ERPNext v15, v16 aur v17)

### My Alerts — har bell notification real-time popup ke tor par, plus desktop notifications
- **What/why:** ERPNext ki har bell notification (Alert, Assignment, Mention, Share, Energy Point) bottom-right popup ke tor par real time mein, plus desktop notification jab browser minimised ho; popup par click karne se document khulta hai.
- **Hum isay kaise istemal kar sakte hain:** NexTash bench par aur har us client site par install karein jahan "mujhe assignment nazar nahi aayi" baar baar sunne ko mile — paanch minute ki install, foran nazar aane wala farq.
- **GitHub:** https://github.com/SarveshLahare/my_alerts — `bench get-app https://github.com/SarveshLahare/my_alerts` (MIT; bilkul naya hai, 0 stars — pehle dev bench par test karein; install ke baad `bench build --app my_alerts` aur `bench restart` chalayein)

### Package Desk — security-guard package desk: parcels receive, search aur collect karein, WhatsApp notices ke saath
- **What/why:** security-guard package desk ke liye Frappe 15 app — packages receive karein, unhein search karein ("Where is it?"), native signature aur photo ke saath collect karein, aur residents ko WAHA ke zariye WhatsApp par notify karein; Security Guard, Package Desk Manager aur System Manager roles, retries ke saath background sends.
- **Hum isay kaise istemal kar sakte hain:** housing societies, offices aur hospitals ko offer karein jo parcels abhi bhi register mein likhte hain — guard desk digital ho jata hai aur resident ko parcel aate hi WhatsApp notice mil jata hai; pehle phone format Malaysia (60) se Pakistan (92) par adapt karein.
- **GitHub:** https://github.com/hisham733/package_desk — `bench get-app https://github.com/hisham733/package_desk --branch develop` (MIT; bilkul naya hai, 0 stars — pehle dev bench par test karein; sirf Frappe 15; WAHA WhatsApp gateway chahiye)

### Floating Raven — kisi bhi Desk page par floating Raven chat drawer
- **What/why:** aik chhoti v16 app jo Frappe Chat launcher wapas lati hai — aap ke Raven account ke liye floating drawer, direct messages aur instant clickable notifications ke saath, kisi bhi Desk page se, drawer band honay par bhi (Alt+R se khulta hai).
- **Hum isay kaise istemal kar sakte hain:** har Raven rollout mein bundle karein — team form chhode baghair coworker ko jawab de sakti hai; walkthrough mein Alt+R drawer demo karein.
- **GitHub:** https://github.com/Amankumar022001/Floating_Raven — `bench get-app https://github.com/Amankumar022001/Floating_Raven` phir `bench --site your-site install-app raven_chat` (MIT; bilkul naya hai, 2 stars — pehle dev bench par test karein; Raven install hona zaroori hai)

---

### Approval Matrix — ERPNext ke liye amount-based, multi-level approvals
- **What/why:** kisi bhi submittable document ke liye amount, company aur department ke hisaab se approval rules; jab tak required levels approve na karein submit block rehta hai, document baad mein change ho to approval khatam, separation of duties, chhutti ke liye dated stand-ins, reminders, audit trail, Pending Approvals report, English + Arabic RTL.
- **Hum isay kaise istemal kar sakte hain:** "PO X se oopar manager, Y se oopar finance bhi" wali demand ka standard jawab — Workflow ki uljhan ke bajaye woh rules jo finance manager khud edit kar sake; built-in sample data se demo dein.
- **GitHub:** https://github.com/Mernakhalil/approval_matrix — `bench get-app https://github.com/Mernakhalil/approval_matrix` (MIT; 15 Dec 2026 ko bilkul nayi, 0 stars, Frappe/ERPNext v16 — pehle ek document type par pilot karein, ye submit block karti hai)

### Raven Desktop — Raven workspaces ke liye native Mac/Windows chat client
- **Kya hai / kyun faida:** MIT Electron client (v0.8.0, 30 Dec 2026 ko bana) Raven team chat ke liye — channels, DMs, threads, voice notes, ERP document cards, Do Not Disturb ke saath desktop notifications, offline recent chats, 17 themes; networking main process mein hoti hai is liye session cookie UI tak nahi jati.
- **Hum isay kaise use kar sakte hain:** client ko Raven pitch karte waqt "ERP ke andar chat koi check nahi karega" wala objection khatam karein — desktop notifications se yeh asal team chat ban jata hai, WhatsApp groups ki jagah. Pehle source se build kar ke test workspace par trial karein.
- **GitHub:** https://github.com/syedhaseeb16/raven-desktop — bench install nahi, desktop download ya `git clone https://github.com/syedhaseeb16/raven-desktop.git` kar ke build karein (installers unsigned hain Google Drive se — production passwords ke saath kabhi use na karein; site par Raven installed hona chahiye)
