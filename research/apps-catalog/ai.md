# AI tools — Frappe / ERPNext Apps

> Part of the [Apps Catalog](../apps-catalog.md) — 26 apps in this category. Each app is short: what it does, why it helps, one **How we can use it** line for NexTash work, and the GitHub link + install command. Test on staging first.


### ERPSmith — AI dev copilot for ERPNext (MCP)
- **What/why:** lets Claude (or any MCP client) build and debug customizations on your site, with the user approving every change — less hand-written boilerplate.
- **How we can use it:** drive DocType and script work from Claude on client projects, with the approval gate as our review step; offer "AI-assisted customization" as a faster fixed-price service.
- **GitHub:** https://github.com/abhinavprakash1992/erpsmith — `bench get-app https://github.com/abhinavprakash1992/erpsmith` (Frappe v15/v16, free MIT)

### Ask ALYF — in-Desk AI assistant
- **What/why:** users ask questions and get help with documents inside the Desk, instead of raising a support ticket for every "where is…" question.
- **How we can use it:** bundle it into the handover package for first-time ERP users — it cuts our post-go-live support tickets.
- **GitHub:** https://github.com/alyf-de/ask_alyf — `bench get-app https://github.com/alyf-de/ask_alyf`

### ERPNext Copilot — plain-English queries, actions, charts, scheduled reports
- **What/why:** managers query data, get charts and scheduled reports in plain English — no SQL, no developer per report.
- **How we can use it:** sell it to owners and finance heads who ask for "just one more report" every week; a phase-2 add-on right after go-live, when report requests peak.
- **GitHub:** https://github.com/byt3crafter/erpnext-copilot — `bench get-app https://github.com/byt3crafter/erpnext-copilot`

### NextAssist — multi-provider AI chat assistant
- **What/why:** AI chat assistant running on OpenAI, Claude or Gemini (whichever the client already pays for), with a sandboxed code runner.
- **How we can use it:** propose it to clients who already pay for ChatGPT/Claude and ask "can the AI use our ERP data?" — no new vendor to sell.
- **GitHub:** https://github.com/navdeepghai/nextassist — `bench get-app https://github.com/navdeepghai/nextassist`

### Frappe Crema — LLM toolkit for Frappe (OCR + NL list views + scheduled AI tasks)
- **What/why:** one toolkit for OCR/document extraction into records, natural-language list views and edits, and scheduled AI tasks.
- **How we can use it:** make it our standard AI toolkit on client sites — OCR supplier bills in, plain-language list edits, nightly draft reports — one toolkit to learn instead of a different AI app per client.
- **GitHub:** https://github.com/amsys/crema — `bench get-app https://github.com/amsys/crema`

### HUF AI — open-source AI infrastructure for any Frappe app
- **What/why:** reusable multi-agent / AI-workflow layer for building bespoke AI features instead of one-off scripts.
- **How we can use it:** build custom AI workflows (auto-triage support emails, approve routine POs) on HUF instead of one-off scripts — the work becomes repeatable and billable as a productised service.
- **GitHub:** https://github.com/tridz-dev/huf — `bench get-app https://github.com/tridz-dev/huf`

### Frappe MCP — turn Frappe apps into MCP servers (official Frappe)
- **What/why:** the official building block for exposing any Frappe app to AI agents (Claude etc.) in a controlled way.
- **How we can use it:** the standard way to expose a client's custom app to Claude/ChatGPT — official Frappe code, so it is the safe choice to propose.
- **GitHub:** https://github.com/frappe/mcp — `bench get-app https://github.com/frappe/mcp`

### MCP ERPNext — MCP server with 97 tools (Casys-AI)
- **What/why:** the broadest ready-made tool surface (97 tools, 11 categories) for connecting agents to ERPNext, zero-config via npx.
- **How we can use it:** use it for quick AI-agent demos to clients ("ask Claude about your live stock") in a first meeting; move them to the official Frappe MCP route for production.
- **GitHub:** https://github.com/Casys-AI/mcp-erpnext — not a bench app; MCP server via npx.

### chat_assistant — AI chat assistant that answers from your own ERPNext data
- **What/why:** answers questions from the site's own data — every doctype and field the user may read, with Frappe permissions applied — using Anthropic or any OpenAI-compatible API; every question logged, optional daily cap per user.
- **How we can use it:** offer "ask your ERP anything" to clients who want AI on their existing ERPNext, no data export and no separate app to maintain.
- **GitHub:** https://github.com/pritheeS/chat_assistant — `bench get-app https://github.com/pritheeS/chat_assistant.git` (MIT)

### a2frappe — MCP Apps + A2UI engine: AI agents that render live ERPNext screens
- **What/why:** a pure-Frappe Streamable HTTP MCP Apps engine for v16+ — any MCP Apps-compatible AI host renders live, schema-validated ERPNext components inside Desk, permissions enforced, no core patches, Frappe Cloud compatible.
- **How we can use it:** the infrastructure for offering "an AI agent that actually works inside your ERP" — demo it to clients asking about agentic ERP before competitors do.
- **GitHub:** https://github.com/ludobouan/a2frappe — `bench get-app https://github.com/ludobouan/a2frappe.git` (MIT, v16+)

### erpnext-agent-tools — QuickBooks Online to ERPNext migration with full history, plus AI bookkeeping agents
- **What/why:** migrates a QuickBooks Online company to ERPNext with full history, verified against QuickBooks' own numbers (CLI dry-runs every document first); AI agents then work the books read-only by default, writing only through proposals a person approves.
- **How we can use it:** our QuickBooks-to-ERPNext migration offer gets a verified full-history tool plus a safe "AI bookkeeper" upsell — strong demo for winning migration clients.
- **GitHub:** https://github.com/nschwermann/erpnext-agent-tools — Frappe app in `frappe_app/` (app `agent_tools`); migration CLI `eat` per the repo README (MIT)

### erpnext-ai-assistant (Desk Dictation) — voice dictation + AI assistant inside ERPNext Desk
- **What/why:** dictate or type inside Desk; an optional AI assistant works out the task and prepares leads and quotes — nothing is created until you Confirm, quotations stay drafts.
- **How we can use it:** demo voice-to-lead/quote capture to sales-heavy clients — dictate a visit note, get a draft lead to confirm; offer it as a small AI add-on for field sales teams.
- **GitHub:** https://github.com/BrasidasVI/erpnext-ai-assistant — `bench get-app https://github.com/BrasidasVI/erpnext-ai-assistant.git` (GPL-3.0; needs Whisper large-v3, 3.1 GB, or an external STT service, plus a Claude/Codex CLI login — test on a dev bench first)

### frappe_voice_ai — conversational payment reminders: AI voice agents phone customers about overdue invoices
- **What/why:** build a voice agent in ERPNext (ElevenLabs or Bolna); it dials the customer through a Plivo SIP trunk, verifies them, looks up the invoice and extracts the outcome plus any promised payment date — transcript, audio and a follow-up ToDo stay in ERPNext.
- **How we can use it:** offer "AI collections" as a paid add-on to clients with receivables trouble — pilot it on our own overdue invoices first, then sell the same setup.
- **GitHub:** https://github.com/Sandeepambala/frappe_voice_ai — non-standard install: `bench get-app https://github.com/Sandeepambala/frappe_voice_ai.git`, then `env/bin/python -m pip install -e apps/frappe_voice_ai`, add to `sites/apps.txt`, then `install-app frappe_voice_ai` (no licence stated; needs an ElevenLabs key + Plivo number — test on a dev bench first)

### frappe-flow-batch — run Frappe Flow agents on documents selected from Desk
- **What/why:** pick up to 25 rows in a Desk list (or a saved form) and run a Flow agent on all of them — Actions → Process with Flow — with live per-document progress under Flow → Batches. Turns Flow from one-document-at-a-time into batch processing.
- **How we can use it:** pair it with the v16.62.0 Flow builder in demos — build the flow, then run it on a batch of draft invoices and show the live receipts; offer batch agent runs as part of an AI-automation package.
- **GitHub:** https://github.com/aXeTech-NL/frappe-flow-batch — `bench get-app --branch feat/run-selected-trigger https://github.com/aXeTech-NL/frappe-flow-batch.git` (Apache-2.0; needs Frappe v16.60.2+ with native Flow — install from the feature branch until PR #2 is merged)

### Frappe Files MCP — MCP gateway + ChatGPT file exchange + report/document exports (Frappe v16+)
- **What/why:** wraps Frappe's built-in MCP server and adds bidirectional ChatGPT file exchange, Desk-parity private attachment reading (native MCP image vision, pure-Python extraction for PDF/DOCX/XLSX/CSV/TXT/JSON) and on-demand report/document exports — 21 tools behind one OAuth-protected endpoint. SSRF-hardened downloads, files default to private with SHA-256 proof.
- **How we can use it:** build the AI-assistant demo that touches real documents — show a client ChatGPT reading their attached invoice and exporting a report as XLSX/PDF, with Desk permissions enforced; keep the endpoint on a dev bench until the OAuth/host-allowlist settings are reviewed.
- **GitHub:** https://github.com/ztechnium/frappe_files_mcp — `bench get-app https://github.com/ztechnium/frappe_files_mcp` (MIT; brand-new, 0 stars — enable MCP in System Settings first; test on a dev bench first)

### CremaFrappe — AI brochure writer + in-Desk AI chat
- **What/why:** a Frappe app (`frappe_crema`) with two Desk pages — a Brochure page that writes a full company brochure in markdown from a company name + website (Save as PDF stores it as a Company Brochure record), and a CremaChat page with markdown replies, Stop/Copy/Regenerate/New chat, each chat saved as a Crema Assistant record. LLM configured in Crema Setting: Ollama, Gemini, OpenAI, Claude or Deepseek.
- **How we can use it:** run the instant AI demo in client meetings — feed a prospect's own website and hand them a brochure PDF, then chat in Desk; run it on Ollama locally so the demo costs nothing; offer "AI company profile from your website" as a small fixed-price service.
- **GitHub:** https://github.com/PatelAasif-Official/CremaFrappe — `bench get-app https://github.com/PatelAasif-Official/CremaFrappe` (MIT; brand-new, 0 stars — README's `--branch version-1` flag does not exist, install from the plain URL; the `openai` package is not in pyproject.toml yet — test on a dev bench first; not the same app as the "Frappe Crema" LLM toolkit already listed here)

### Audrey — Gemini Live voice co-worker for the factory floor, linked to ERPNext
- **What/why:** a standalone FastAPI + Gemini Live voice co-worker that turns spoken Hindi/Tamil-English floor requests into rule-checked, human-approved transactions in the plant's own systems — including a real ERPNext beside it. Gemini suggests the action; deterministic code decides whether it is allowed (the model never writes to a plant system directly); every sentence passes a commit protocol (draft → read back → confirmed → approval → committed → final, 60-second undo) with risk tiers, a named approver, re-checks at approval and an append-only audit trail. The recorded demo runs one customer order through seven chapters in ten minutes with no API key — Sales Order, Purchase Receipt, Warranty Claim, Quality Inspection — plus a live 3D digital twin per area and camera reads.
- **How we can use it:** run the recorded demo in the next manufacturing-client meeting — one spoken sentence becoming a Sales Order, a Purchase Receipt and a Quality Inspection, with approvals and an audit trail — then scope a small paid pilot: a voice layer on the ERPNext the client already runs, on one area of one plant. Use it as the reference for wiring Gemini Live to ERPNext REST APIs safely.
- **GitHub:** https://github.com/jaidevk04/Audrey (no licence file visible; built for the Build with Google Gemini: Voice & Conversational AI Challenge — a demo/reference build, not a supported product; live model calls can incur charges; not a Frappe app, no `bench get-app` — standalone Python 3.11+ service, `.venv/bin/python -m audrey.server`; test the recorded demo first, wire a real ERPNext only on a dev site)

### ai-bookkeeping-erpnext — tested template for AI agents running double-entry books on ERPNext
- **What/why:** a template (Python, stdlib only) for running real double-entry books for several small companies with ERPNext and AI agents — bank feed, payee rules, transfer pairing, separation of duties, an independent auditor, reconciliation to the cent, a gated poster idempotent by bank transaction id, month-end close calendar, period locks and a Monday CFO summary. AI prepares; a person approves every post. A Claude Code plugin (eight role agents, four skills, a gate hook that denies ledger writes without an approval tied to a backup) is included; `python examples/demo.py` runs one invented month end to end.
- **How we can use it:** the starting point for an "AI bookkeeping" service for small clients — the template plus a bank feed (SimpleFIN, already in Integrations) turns monthly bookkeeping into a repeatable, sellable job; reuse the eight role agents and the gate hook in other automation work.
- **GitHub:** https://github.com/ginogeorge/ai-bookkeeping-erpnext — not a bench app; clone and run `python examples/demo.py` (MIT; a reference template, not a drop-in product — sample data only; not accounting advice, check with a licensed CPA before posting real entries)

### Solvronix Pilot Connector — read-only AI assistant that answers plain-language questions about your ERPNext data
- **What/why:** an "Ask Pilot" button on every ERPNext desk page answers plain-language questions ("which customers are overdue more than 60 days?") with links to the source lists, records and reports it used, so every number can be checked. Read-only — it never creates, edits or submits documents — and users sign in through ERPNext's own OAuth 2.0, so role permissions apply as normal. Phone alerts for assignments, mentions and approvals come free with it.
- **How we can use it:** install it on a demo site and ask it a client question in front of a prospect — the sourced answer sells itself; offer it to existing clients as a "ask your data anything" add-on with no data-risk conversation, since it is read-only.
- **Marketplace:** https://frappecloud.com/marketplace/apps/solvronix_pilot_connector — Frappe Cloud Marketplace; a Pilot account is required, free plan to try (v16 only, no public GitHub repo; self-hosted bench steps at pilot.solvronix.com)

### Q Agent — permission-aware AI chat agent in Desk (bring your own LLM key)
- **What/why:** an AI chat app for Frappe v16 that works across ERPNext, CRM, HRMS, Education, Healthcare and custom apps — a Q Agent page, side panel and floating bot (Alt+Q), with Anthropic, OpenAI, OpenAI-compatible, Gemini, Mistral and more as providers (your own key). The LLM never touches the database directly; it only calls registered tools, and every result passes the current user's Frappe permissions plus Q agent restrictions. Writes are proposed first and run only after you confirm.
- **How we can use it:** demo it to a client who asks "can AI answer from our data?" — a live stock question answered from Item/Bin, then a write proposed and confirmed on screen; the confirmed-write card is the trust story.
- **GitHub:** https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant — `bench get-app https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant` then `bench --site your-site install-app ai_quantumberg` (MIT; brand-new, 0 stars — test on a dev bench first; Frappe v16 only; bring your own LLM API key)

### Nodecode AI — zero-data-retention AI workbench + security screening
- **What/why:** an AI workbench for Frappe v15/v16 (Nodecode Cyber v1 + Decide v1) with memory-only zero data retention — ERP records, tickets and audits are never logged, stored or trained on. Prompt templates scoped to DocTypes, a Workbench Desk page for analysis, drafting, translation and security review, plus an offline deterministic screener for secrets, XSS and SSRF, and automatic redaction of sensitive fields before data leaves the site.
- **How we can use it:** the pitch for clients who refuse to send ERP data to an AI — analyse tickets and contracts in Desk with nothing stored; run the offline screener first, it is a free security check on any site.
- **GitHub:** https://github.com/nodecode-ai/frappe_nodecode — `bench get-app https://github.com/nodecode-ai/frappe_nodecode` then `bench --site your-site install-app frappe_nodecode` (MIT; brand-new, 0 stars — test on a dev bench first; needs a Nodecode API key, pricing not stated)

### ERPilot — free AI copilot for ERPNext: ask questions, flag anomalies, draft docs
- **What/why:** a free, self-hostable AI copilot for ERPNext — a standalone Python tool (not a bench app) that connects over the REST API. Ask plain-language questions ("what's overdue?", "which SKUs are running low?") and get real answers computed from your data; scans for anomalies (overdue receivables, low stock, thin/negative margins, duplicate invoices) with severity; drafts payment-reminder emails and reorder lists; turns a plain-text order email into a structured Sales Order proposal. Read-only by default — writes need explicit opt-in plus confirmation, and the write path is only a stub in v1. Runs with zero API keys in mock mode; optional Claude routing.
- **How we can use it:** run `python3 -m erpilot demo` (no keys, no install) and keep the anomaly-scan output as the demo script for the next client call — "AI that finds your duplicate invoices, below-cost SKUs and 90-day overdue receivables, read-only, your data never leaves your server"; connect it read-only to a real client site and the scan becomes a paid diagnostic.
- **GitHub:** https://github.com/DM-WebSoft-LLP/erpilot — not a bench app; `git clone https://github.com/DM-WebSoft-LLP/erpilot && cd erpilot && python3 -m erpilot demo` (MIT; brand-new, 0 stars — set ERPNEXT_URL, ERPNEXT_API_KEY, ERPNEXT_API_SECRET to connect a real site; test on a dev site first)
---

### Frappe Agent Guard — scope, log and approve what AI agents do in ERPNext
- **What/why:** a governance layer over Frappe v16's built-in MCP server — register an Agent Profile for the user an AI agent signs in as, set per-DocType policy (read/create/write/submit/cancel/delete = Allow / Require Approval / Deny), run Monitor mode first (log everything, block nothing) then Enforce; immutable Agent Action Log with field diffs, Require-Approval actions stopped for a Desk reviewer. No MCP patching, provider-agnostic, no AI key needed.
- **How we can use it:** the guardrail that makes AI-agent demos sellable — approvals on Payment Entry / Sales Invoice submit answer the client's "what stops it submitting a wrong payment?" objection; bundle with Q Agent / ERPilot-style demos as a controlled, auditable package.
- **GitHub:** https://github.com/0xsarfo/frappe-agent-guard — `bench get-app https://github.com/0xsarfo/frappe-agent-guard` (MIT; brand-new 12 Dec 2026, 0 stars — test on a dev bench in Monitor mode first)

### Caffyne Connect — AI assistant that acts with your own ERPNext permissions
- **What/why:** links a Frappe / ERPNext site to Caffyne (app.caffyne.ai) so staff can ask questions about their data, prepare/change records, send emails and set up routines through an AI assistant — always as the signed-in person, with that person's own site permissions; System Manager connects it from Desk, no command line, Frappe Cloud or self-hosted.
- **How we can use it:** the staff Q&A/routines option in an AI pitch, contrasted with Agent Guard's approval flow for controlled writes — pick one safety story per client.
- **GitHub:** https://github.com/caffyne-ai/caffyne-connect — `bench get-app https://github.com/caffyne-ai/caffyne-connect` (AGPL-3.0; brand-new 12 Dec 2026, 0 stars — depends on the external Caffyne service, check data handling/pricing first)

### Frappe AI — AI Chat button inside Desk (Frappe v16)
- **What/why:** in-Desk AI chat that uses the signed-in account to query standard/custom DocTypes, inspect records and child tables, aggregate data and run named Query/Script Reports; ERPNext/HRMS schemas discovered when installed; runs inside Bench with your own provider key (Gemini default).
- **How we can use it:** the self-hosted AI demo for clients who will not send data to a SaaS connector — compare against Caffyne Connect and Agent Guard per client.
- **GitHub:** https://github.com/abu-ferdous-shawon/Frappe_ai — `bench get-app https://github.com/abu-ferdous-shawon/Frappe_ai` (MIT; brand-new 13 Dec 2026, 0 stars — README mentions a `version-16` branch but only `main` exists; check what data goes to the AI provider before client use)

### Automatio Web Research — AI web research on ERPNext records, answer as a comment
- **What/why:** MIT app for Frappe 15/16 — open a customer, supplier, lead, opportunity, prospect or contact, press Ask Automatio, ask a plain-words question; an AI agent researches it on the web and the sourced answer lands as a comment on the record (bell notification, Automatio Task list, scheduler-delivered). Record details are sent only if ticked, with exact text shown first; email/phone/notes never sent.
- **How we can use it:** a contained AI demo for sales teams — research stays on the record with sources instead of browser tabs; trial on staging with a fresh, capped automatio.ai key (1,000 free credits to start, paid plans from $18/month per README), limit who can create an Automatio Task, and put credit cost in the proposal.
- **GitHub:** https://github.com/automatio-co/automatio_web_research — `bench get-app https://github.com/automatio-co/automatio_web_research` then `bench --site <site> install-app automatio_web_research` (MIT; brand-new 30 Dec 2026, 0 stars — needs automatio.ai account/API key + scheduler; staging first)
