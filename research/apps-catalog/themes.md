# Themes — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 5 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### fizmoh-theme — modern ERPNext v16 theme for Frappe Desk
- **What/why:** a clean blue theme for ERPNext v16 — home dashboard with side menu, redesigned login page, styled forms, lists, workspaces, POS and HR/CRM/Helpdesk screens; no core files changed, removable any time.
- **How we can use it:** install it on the demo/staging site before the next client demo — the first impression of ERPNext changes without any core change; offer it as a low-cost "Desk refresh" to existing clients.
- **GitHub:** https://github.com/uiuxnick/fizmoh-theme — `bench get-app https://github.com/uiuxnick/fizmoh-theme.git` (MIT, ERPNext v16 only; take a backup first)

### swift_theme — theming layer for Frappe v16: twelve presets, custom colours, themed login
- **What/why:** colours the whole desk from one palette — twelve presets (six light, six dark, each checked against a 4.5:1 contrast floor), custom brand colours, a themed login page in three layouts, per-user density/fonts, focus mode, command palette and an optional desk home page. MIT.
- **How we can use it:** put it on the next demo site and let the client pick their brand colours — a modern-looking Desk in the first five minutes of a demo, with no core changes.
- **GitHub:** https://github.com/spandit230496/swift_theme — `bench get-app https://github.com/spandit230496/swift_theme.git` (MIT per README; brand-new, 0 stars)

### festival_themes — festival decorations plus ten professional colour themes
- **What/why:** festival decorations for a Frappe site (Christmas, Ramazan, Vesak, Deepavali and more, on a date window) plus ten professional colour themes, each with a light and a dark look. MIT, with tests.
- **How we can use it:** use the ten professional colour themes as a quick, reversible Desk refresh for a client site; leave the festival decorations off unless a client asks for seasonal fun.
- **GitHub:** https://github.com/pasinduthambugala/Frappe-Theme-App — `bench get-app https://github.com/pasinduthambugala/Frappe-Theme-App.git` (MIT; brand-new, 0 stars)

### erpnext_ui_theme — design-token theme engine for Desk
- **What/why:** a design system and theme engine — a central `--ui-*` token registry, six restrained presets (four light, two dark), Light/Dark/Automatic appearance, per-user preferences and live preview. MIT; a professional look, no decorative effects.
- **How we can use it:** put it on the demo site before the next client walkthrough and offer the same "Desk refresh" to existing clients as a low-cost add-on.
- **GitHub:** https://github.com/Kunalgadgi/erpnext_ui_theme — `bench get-app https://github.com/Kunalgadgi/erpnext_ui_theme` (brand-new, 0 stars; default branch `master` — test on staging first)

---

### ERPNext UI (erpnext_ui) — SKYDOTERP design-token theme engine for Desk v16
- **What/why:** design system + theme engine for Frappe/ERPNext v16 Desk — `--ui-*` token registry, six presets (four light, two dark), Light/Dark/Automatic, per-user preferences with admin defaults, live preview, and a layout layer (cards, sidebar filter, cleaner forms/lists/reports) that changes presentation only.
- **How we can use it:** make NexTash demos and client Desk look deliberately premium without fragile per-project CSS overrides; test phone + desktop widths on staging first.
- **GitHub:** https://github.com/Anshum25/ERPNEXT-THEME — `bench get-app https://github.com/Anshum25/ERPNEXT-THEME` then `bench build --app erpnext_ui` (MIT; brand-new 13 Dec 2026, 0 stars — README mentions a `version-16` branch but only `main` exists)
