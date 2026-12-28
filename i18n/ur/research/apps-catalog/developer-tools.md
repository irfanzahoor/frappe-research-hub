# Developer tools — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 20 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida deta hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### Print Designer — drag-and-drop print format designer (frappe v14/v15 only)
- **What/why:** visual print format builder — invoices aur reports ke liye HTML/Jinja coding ki zaroorat nahi.
- **Hum isay kaise istemal kar sakte hain:** v14/v15 clients par invoice/quotation formats jaldi design karne ke liye use karein. v16 ke liye built-in print format designer (v16.50+) use karein — Print Designer ki v16 compatibility unconfirmed hai, pehle staging par verify karein.
- **GitHub:** https://github.com/frappe/print_designer — `bench get-app https://github.com/frappe/print_designer`

### Bench Companion — VS Code extension for bench
- **What/why:** VS Code se bench sites aur development manage karta hai — team ke liye kam terminal work.
- **Hum isay kaise istemal kar sakte hain:** har NexTash developer ke liye install karein — ye standardise karta hai ke team bench sites ke saath kaise kaam karti hai.
- **GitHub:** https://github.com/vineetjacob/bench-companion — VS Code extension, not a bench app.

### Frappe VS Code — Frappe extension for VS Code (official Frappe)
- **What/why:** Frappe development ke liye official VS Code tooling.
- **Hum isay kaise istemal kar sakte hain:** team ka editor setup isi par standardise karein — har developer ek hi tareeqe se kaam kare.
- **GitHub:** https://github.com/frappe/vscode — VS Code extension, not a bench app.

### Frappe S3 Attachment — store attachments on S3
- **What/why:** attachments ko S3 par move kar deta hai, local disk bachata hai aur backups clean rakhta hai.
- **Hum isay kaise istemal kar sakte hain:** un clients ke liye use karein jinke attachments heavy hain (photos, PDFs) — ye unke servers ko lean rakhta hai aur hamari hosting setup ka standard hissa hai.
- **GitHub:** https://github.com/frappe/s3-attachment — `bench get-app https://github.com/frappe/s3-attachment`

### ERPNext Excel — Excel as a low-code layer
- **What/why:** users ko data Excel mein manage aur analyse karne deta hai, jabke ERPNext source of truth rehta hai.
- **Hum isay kaise istemal kar sakte hain:** un finance teams ko offer karein jo Excel mein rehti hain — woh apna workflow rakhte hain, hum data ERPNext mein rakhte hain.
- **GitHub:** https://github.com/frankmoney/erpnext_excel — `bench get-app https://github.com/frankmoney/erpnext_excel`

### ERPNext Import Tool — import via Excel + S3 (paid)
- **What/why:** bulk data migration ke liye guided import tool — un teams ke liye jo built-in Data Import se struggle karti hain.
- **Hum isay kaise istemal kar sakte hain:** un migrations par use karein jahan client ka data messy spreadsheets mein hai — ye ek hi go-live mein apni cost nikal leta hai.
- **GitHub:** no public repo verified — Marketplace only (search "ERPNext Import Tool" on https://cloud.frappe.io/marketplace)

### Frappe Manager — local Docker-based Frappe development
- **What/why:** full bench install ke baghair Docker-based local development — naye developers ki onboarding tez hoti hai.
- **Hum isay kaise istemal kar sakte hain:** naye NexTash developers ko fast onboard karne ke liye use karein — bench setup ke ek din ke bajaye minutes mein working local site.
- **GitHub:** https://github.com/rtcamp/Frappe-Manager — not a bench app; local development tool.

### ERPNext Admin Tools — bulk delete + cache controls for admins
- **What/why:** support work ke liye admin utilities (bulk delete, cache clearing).
- **Hum isay kaise istemal kar sakte hain:** client support calls par internally use karein — custom scripts ke baghair bulk cleanup.
- **GitHub:** https://github.com/brianlam38/erpnext-admin-tools — `bench get-app https://github.com/brianlam38/erpnext-admin-tools`

### frappe_swagger_ui — interactive Swagger UI for your Frappe site's APIs
- **What/why:** site ke whitelisted API methods ko scan karke un ki interactive Swagger UI documentation serve karta hai — endpoints try karein, request/response shapes dekhein, aur API docs un sab ke saath share karein jo site se integrate kar rahe hain.
- **Hum isay kaise istemal kar sakte hain:** har client project par lagayein jis mein mobile app, website ya third-party integration ho — "site kaun se APIs expose karti hai?" ka live, browsable jawab mil jata hai, stale document ki bajaye.
- **GitHub:** https://github.com/jaihindkushwah/frappe_swagger_ui — `bench get-app https://github.com/jaihindkushwah/frappe_swagger_ui.git` (MIT, Frappe v15/v16)

### launch_check — ERPNext v16 ke liye read-only go-live readiness checks
- **What/why:** Launch Readiness report jo real transactions se pehle opening balances, company defaults, stock valuation, duplicate masters aur draft documents check karti hai — har check Pass, Warning ya Blocker. Read-only hai, kuch change nahi karti. MIT.
- **Hum isay kaise istemal kar sakte hain:** har client site par go-live se ek din pehle run karein aur Blockers pehle fix karein — NexTash go-live checklist ka standard step bana dein.
- **GitHub:** https://github.com/s1dharthpv/launch_check — `bench get-app https://github.com/s1dharthpv/launch_check --branch develop` (MIT; bilkul naya, 0 stars — sirf chhoti demo company aur Indian chart of accounts par tested; reports per-user company permissions apply nahi karti)

### frappe-web-form-recaptcha — public Frappe Web Forms par Google reCAPTCHA v2
- **What/why:** har public Web Form par Google reCAPTCHA v2 (checkbox) — baad mein banne wale forms par bhi, har form ki alag setup nahi. Token save hone se pehle Google se verify hota hai; missing, invalid ya reused token, ghalat hostname ya Google unreachable ho to form refuse ho jata hai. MIT, Frappe v16.
- **Hum isay kaise istemal kar sakte hain:** demo site aur har client site par lagayein jis ka public lead form hai — paanch minute ki install jo form spam rok deti hai.
- **GitHub:** https://github.com/team-obi-wan/frappe-web-form-recaptcha — `bench get-app https://github.com/team-obi-wan/frappe-web-form-recaptcha` (Google reCAPTCHA site key + secret site config mein chahiye; dono ke baghair app kuch nahi karti)

### closeout — Period Closing Voucher post karne se pehle pre-close checklist
- **What/why:** aik company aur fiscal year ke liye read-only "Close Readiness" report: saal ke end tak GL balanced, koi drafts nahi, bank reconciled, koi unallocated payments nahi, pehle saal closed, koi pending/failed repost jobs nahi, Stock Closing Entry done, depreciation booked, FX balances year-end rate se compare. Ledger parhta hai, kuch post nahi karta.
- **Hum isay kaise istemal kar sakte hain:** year-end close service bechein — Closeout chalayein, jo flag ho use fix karein, phir Period Closing Voucher post karein; December year end wale har client ke liye chhota repeatable kaam.
- **GitHub:** https://github.com/s1dharthpv/closeout — `bench get-app https://github.com/s1dharthpv/closeout --branch develop` (MIT; 7 Dec 2026 ko forum par announce hua; depreciation check apni journal entries se booked rows ko flag karta hai; FX sirf site ke Currency Exchange records use karta hai; sirf chhoti demo company par tested)

### StageSafe — aik command se restored production backup safe staging site ban jata hai
- **What/why:** `bench sanitize` outbound integrations band kar deta hai, outgoing mail lock kar deta hai, stored secrets hata deta hai, passwords reset kar deta hai aur personal data mask kar deta hai (users, contacts, addresses, employees, party aur transaction doctypes) — pehle `--dry-run`, aur production ke liye `sanitize-protect` guard. Frappe v15/v16, sirf MariaDB.
- **Hum isay kaise istemal kar sakte hain:** NexTash bench par install karein aur agle client restore par chalayein — "aap ki staging site kabhi asal customer ko email nahi kar sakti" har proposal mein trust point hai; hamesha pehle `--dry-run`, kyun ke bari sites par untested hai.
- **GitHub:** https://github.com/s1dharthpv/stagesafe — `bench get-app https://github.com/s1dharthpv/stagesafe` (MIT; 9 Dec 2026 ko Forum par announce hua; Frappe Cloud Marketplace par bhi hai; `User.name` aur document names mask nahi hote)

### Frappe API Contract — aapki Frappe APIs se OpenAPI specs + TypeScript declarations
- **What/why:** aap ke whitelisted Frappe methods se OpenAPI 3 spec generate karta hai, aur frontend ke liye optional TypeScript declarations bhi — do bench commands aur read-only `/swagger` page ke saath, koi DocTypes nahi, koi tables nahi, koi hooks nahi; install par kuch generate nahi hota, sirf demand par ya CI mein.
- **Hum isay kaise istemal kar sakte hain:** agle mobile/PWA/integration team ko code se generate hua OpenAPI spec aur TypeScript types dein, aur client ko browsable `/swagger` API page dikhayein — haath se likhi API docs ab code se peeche nahi rahein gi.
- **GitHub:** https://github.com/dgitau-icrc/frappe_api_contract — `bench get-app https://github.com/dgitau-icrc/frappe_api_contract --branch develop` phir `bench --site your-site install-app frappe_api_contract` (GPL-3.0; bilkul naya hai — pehle dev bench par test karein; sirf developer tool hai, `develop` branch se install hoti hai)

---

### frappe-sec-audit — read-only security, RBAC aur database-health auditor
- **What/why:** ERPNext & Frappe v15/v16 ke liye read-only auditor — 6 domains mein 24 controls (site_config permissions, developer_mode, leaked .sql/.env files, MariaDB/Redis binding, wildcard CORS, Administrator API-key misuse), Desk mein HTML security scorecard, printable board PDF aur optional bench CLI runner ke saath.
- **Hum isay kaise istemal kar sakte hain:** Dec 2026 attack campaign ke baad har self-hosted NexTash client site par chalain aur scorecard PDF ko paid security-review deliverable ke tor par dein; read-only hai is liye production par safe hai.
- **GitHub:** https://github.com/maxfuzion/frappe-sec-audit — `bench get-app https://github.com/maxfuzion/frappe-sec-audit` (MIT; brand-new 12 Dec 2026, 0 stars — pehle dev bench par test karein)

### Dev Grab — AI coding agents ke liye Desk element ka context copy karein
- **What/why:** Frappe Desk ke liye dev-only element grabber (sirf developer_mode on ho to active): Ctrl+Shift+X dabayein, kisi element par click karein to us ka route/doctype/docname/fieldname/label/section/tab/selector context copy ho jata hai, ya rectangle drag kar ke andar ki har cheez copy karein — AI coding agent ko bilkul pata chal jata hai ke aap kis field ki baat kar rahe hain, codebase search ki zaroorat nahi. MIT, 13 Dec 2026 ko naya.
- **Hum isay kaise istemal kar sakte hain:** Irfaan ke dev bench par install karein aur client customizations mein form describe karne ke bajaye grabbed context AI pair-coding session mein paste karein. Sirf dev benches par, production par kabhi nahi.
- **GitHub:** https://github.com/techountant/dev_grab — `bench get-app https://github.com/techountant/dev_grab`

### Go-Live Migration Checker — go-live se pehle ERPNext data migration ki rehearsal
- **What/why:** opening-data migration ek unit ki tarah: saat Excel files (customers, suppliers, items, unpaid invoices, opening stock, trial balance), data chhue baghair row-level error checks, poori rehearsal import jo purane system se line-by-line compare ho kar undo ho jati hai, aur asal import sirf pass honay par — saath mein printable sign-off sheet. English/Arabic headings.
- **Hum isay kaise istemal kar sakte hain:** NexTash go-live checklist mein shamil karein — rehearsal karein, errors theek karein, asal import se pehle finance se sheet sign karwayein; ye sheet sales material bhi hai.
- **GitHub:** https://github.com/Mernakhalil/migration_checker — `bench get-app https://github.com/Mernakhalil/migration_checker` (MIT; 15 Dec 2026 ko bilkul nayi, 0 stars, Frappe/ERPNext v16 — pehle staging par asal client files se rehearsal karein)

### Espresso (frappe_espresso) — Frappe ke liye typed document helpers aur Semgrep rules
- **What/why:** `espresso.get_doc(Note, name)` controller class wapas deta hai taake mypy/editor ko har field maloom ho; type exporter field types aur Select enums controllers mein likhta hai; Semgrep rules untyped loaders aur risky calls pakarte hain; sendmail emails ko Communications ke tor par log karta hai. Koi DocType add nahi hota. Frappe 15/16, MariaDB/Postgres par tested.
- **Hum isay kaise istemal kar sakte hain:** ek NexTash custom app par trial karein taake field typos client site par runtime ke bajaye editor/CI mein pakri jayein; theek rahe to standard app template ka hissa banayein.
- **GitHub:** https://github.com/gaia-family/frappe_espresso — `bench get-app https://github.com/gaia-family/frappe_espresso --branch v0.2.0` (MIT; 15 Dec 2026 ko announce hui, 1.0 tak beta — version pin karein)

### Frappe Provisioning (frappe_provisioning) — Frappe apps ke liye configuration as code
- **What/why:** site configuration ko Git mein rakhi JSON manifests mein declare karein, `provisioning plan` se preview dekhein, Frappe ki native APIs se apply karein, aur site par haath se ki gayi tabdeeli drift ke tor par pakrein. Custom Fields, Property Setters, documents, Single DocTypes aur child tables manage karta hai, resources ke darmiyan dependencies aur `default` / `managed` / `validate` policies ke saath. Installed app ya embedded Python library dono tarah chalta hai; Frappe v15/v16 par CI hai.
- **Hum isay kaise istemal kar sakte hain:** NexTash ke standard custom fields/settings ek dafa manifest mein likhein, har nayi client site ke liye plan ka diff Git mein review karein, aur haath ki edits agli plan mein drift ban kar samne aayein, upgrade ke darmiyan surprise na banein.
- **GitHub:** https://github.com/DEV-ASSESSORIA-TECH/frappe-provisioning — `bench get-app --branch v0.6.0 https://github.com/DEV-ASSESSORIA-TECH/frappe-provisioning` (Apache-2.0; 16 Dec 2026 ko announce hui, pre-1.0 — version pin karein, pehle dev/staging par pilot karein)

### Frappe Watchtower (watchtower) — live intrusion alerts aur rozana security score
- **What/why:** Frappe v16 site ke andar chalta hai (Cloud ya self-hosted) aur jese hi koi risky tabdeeli ho — naya admin/privileged role, nayi API key, Server/Client Scripts, 2FA band, settings kamzor, webhooks/OAuth/LDAP, bulk deletions, password guessing, naye IP se admin login — System Managers ko desk mein aur email/Slack/Telegram par foran alert bhejta hai; 60 minute ke andar do ya zyada mukhtalif risky tabdeeliyan ek Critical "possible attack in progress" alert banati hain. Rozana 17-check security score fix links ke saath, `/watchtower` dashboard, stored secrets ki rotation tracking salted fingerprints se (values kabhi store/show/send nahi hotin), aur Frappe Cloud par "Report to Frappe" ticket drafter.
- **Hum isay kaise istemal kar sakte hain:** 23 Dec 2026 ke Frappe Cloud incident ke baad v0.1.0 ko NexTash ki v16 staging site par trial karein (test API key + Server Script bana kar alerts confirm karein), phir isay client security-hardening package ki monitoring layer bana kar offer karein — minutes ke andar live warning aur har secret ki aakhri rotation ka saboot.
- **GitHub:** https://github.com/skyasir/watchtower — `bench get-app https://github.com/skyasir/watchtower --branch v0.1.0` (MIT; bilkul nayi v0.1.0, 28 Dec 2026 ko announce hui, single author, Frappe ki banayi/endorsed nahi, sirf Frappe v16 — fingerprint ke liye stored Password fields decrypt karta hai, is liye pehle source review karein aur staging par test karein; Frappe ki rotation checklist ka badal nahi hai)
