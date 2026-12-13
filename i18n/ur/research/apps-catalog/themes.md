# Themes — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 5 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### fizmoh-theme — Frappe Desk ke liye modern ERPNext v16 theme
- **What/why:** ERPNext v16 ke liye saaf blue theme — side menu wala home dashboard, nayi login page, styled forms, lists, workspaces, POS aur HR/CRM/Helpdesk screens; core files mein koi change nahi, kabhi bhi remove ho sakta hai.
- **Hum isay kaise istemal kar sakte hain:** agle client demo se pehle demo/staging site par install karein — ERPNext ki pehli impression core change kiye baghair badal jati hai; maujooda clients ko low-cost "Desk refresh" ke tor par offer karein.
- **GitHub:** https://github.com/uiuxnick/fizmoh-theme — `bench get-app https://github.com/uiuxnick/fizmoh-theme.git` (MIT, sirf ERPNext v16; pehle backup lein)

### swift_theme — Frappe v16 ke liye theming layer: barah presets, custom colours, themed login
- **What/why:** poora desk ek palette se colour hota hai — barah presets (chhe light, chhe dark, har aik 4.5:1 contrast floor par checked), custom brand colours, teen layouts mein themed login page, per-user density/fonts, focus mode, command palette aur optional desk home page. MIT.
- **Hum isay kaise istemal kar sakte hain:** agle demo site par lagayein aur client ko apne brand colours chunne dein — pehle paanch minute mein modern-looking Desk, core mein koi change nahi.
- **GitHub:** https://github.com/spandit230496/swift_theme — `bench get-app https://github.com/spandit230496/swift_theme.git` (README ke mutabiq MIT; bilkul naya, 0 stars)

### festival_themes — festival decorations aur dus professional colour themes
- **What/why:** Frappe site ke liye festival decorations (Christmas, Ramazan, Vesak, Deepavali aur zyada, date window par) aur dus professional colour themes, har aik light aur dark look ke saath. MIT, tests ke saath.
- **Hum isay kaise istemal kar sakte hain:** dus professional colour themes ko client site ke liye quick, reversible Desk refresh ke tor par use karein; festival decorations tab hi on karein jab client seasonal fun maange.
- **GitHub:** https://github.com/pasinduthambugala/Frappe-Theme-App — `bench get-app https://github.com/pasinduthambugala/Frappe-Theme-App.git` (MIT; bilkul naya, 0 stars)

### erpnext_ui_theme — Desk ke liye design-token theme engine
- **What/why:** Desk ke liye design system aur theme engine — central `--ui-*` token registry, chhe restrained presets (chaar light, do dark), Light/Dark/Automatic appearance, per-user preferences aur live preview. MIT; professional look, decorative effects nahi.
- **Hum isay kaise istemal kar sakte hain:** agle client walkthrough se pehle demo site par lagayein aur maujooda clients ko bhi wahi "Desk refresh" low-cost add-on ke tor par offer karein.
- **GitHub:** https://github.com/Kunalgadgi/erpnext_ui_theme — `bench get-app https://github.com/Kunalgadgi/erpnext_ui_theme` (bilkul naya, 0 stars; default branch `master` — pehle staging par test karein)

---

### ERPNext UI (erpnext_ui) — Desk v16 ke liye SKYDOTERP design-token theme engine
- **What/why:** Frappe/ERPNext v16 Desk ke liye design system + theme engine — `--ui-*` token registry, chhe presets (chaar light, do dark), Light/Dark/Automatic, per-user preferences admin defaults ke saath, live preview, aur layout layer (cards, sidebar filter, saaf forms/lists/reports) jo sirf presentation badalta hai.
- **Hum isay kaise istemal kar sakte hain:** NexTash demos aur client Desk ko fragile per-project CSS overrides ke baghair premium dikhayein; pehle staging par phone + desktop widths test karein.
- **GitHub:** https://github.com/Anshum25/ERPNEXT-THEME — `bench get-app https://github.com/Anshum25/ERPNEXT-THEME` phir `bench build --app erpnext_ui` (MIT; bilkul naya 13 Dec 2026, 0 stars — README mein `version-16` branch hai lekin sirf `main` maujood hai)
