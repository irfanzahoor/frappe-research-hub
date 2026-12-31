# AI Tools — Frappe / ERPNext Apps

> [Apps Catalog](../apps-catalog.md) ka hissa — is category mein 26 apps hain. Har app mukhtasar hai: ye kya karta hai, kyun faida-mand hai, NexTash ke kaam ke liye ek **Hum isay kaise istemal kar sakte hain** line, aur GitHub link + install command. Pehle staging par test karein.


### ERPSmith — AI dev copilot for ERPNext (MCP)
- **What/why:** Claude (ya kisi bhi MCP client) ko aapki site par customizations banane aur debug karne deta hai, har change user ki approval se hota hai — haath se likha hua boilerplate kam ho jata hai.
- **Hum isay kaise istemal kar sakte hain:** client projects par DocType aur script ka kaam Claude se karwayein, approval gate hamara review step ban jaye; "AI-assisted customization" ko ek tez fixed-price service ke tor par offer karein.
- **GitHub:** https://github.com/abhinavprakash1992/erpsmith — `bench get-app https://github.com/abhinavprakash1992/erpsmith` (Frappe v15/v16, free MIT)

### Ask ALYF — in-Desk AI assistant
- **What/why:** users Desk ke andar hi sawal pooch kar documents mein madad le sakte hain, har "kahan hai…" wale sawal par support ticket banane ki zaroorat nahi.
- **Hum isay kaise istemal kar sakte hain:** pehli dafa ERP use karne wale clients ke handover package mein shamil karein — is se hamare post-go-live support tickets kam ho jayenge.
- **GitHub:** https://github.com/alyf-de/ask_alyf — `bench get-app https://github.com/alyf-de/ask_alyf`

### ERPNext Copilot — plain-English queries, actions, charts, scheduled reports
- **What/why:** managers sada English mein data pooch sakte hain, charts aur scheduled reports le sakte hain — na SQL, na har report ke liye developer.
- **Hum isay kaise istemal kar sakte hain:** un owners aur finance heads ko bechein jo har hafte "bas ek aur report" mangte hain; go-live ke foran baad phase-2 add-on, jab report ki requests peak par hoti hain.
- **GitHub:** https://github.com/byt3crafter/erpnext-copilot — `bench get-app https://github.com/byt3crafter/erpnext-copilot`

### NextAssist — multi-provider AI chat assistant
- **What/why:** AI chat assistant jo OpenAI, Claude ya Gemini par chalta hai (client pehle se jis ki payment karta ho), sandboxed code runner ke saath.
- **Hum isay kaise istemal kar sakte hain:** un clients ko propose karein jo pehle se ChatGPT/Claude ki payment karte hain aur poochte hain "kya AI hamara ERP data use kar sakta hai?" — koi naya vendor bechne ki zaroorat nahi.
- **GitHub:** https://github.com/navdeepghai/nextassist — `bench get-app https://github.com/navdeepghai/nextassist`

### Frappe Crema — LLM toolkit for Frappe (OCR + NL list views + scheduled AI tasks)
- **What/why:** ek hi toolkit — OCR/document extraction se records banana, natural-language list views aur edits, aur scheduled AI tasks.
- **Hum isay kaise istemal kar sakte hain:** client sites par isay hamara standard AI toolkit banayein — supplier bills OCR se andar, sada zuban mein list edits, raat ko draft reports — har client ke liye alag AI app seekhne ki bajaye ek hi toolkit seekhna hai.
- **GitHub:** https://github.com/amsys/crema — `bench get-app https://github.com/amsys/crema`

### HUF AI — open-source AI infrastructure for any Frappe app
- **What/why:** bespoke AI features banane ke liye reusable multi-agent / AI-workflow layer, one-off scripts ki bajaye.
- **Hum isay kaise istemal kar sakte hain:** HUF par custom AI workflows banayein (support emails ki auto-triage, routine POs ki approval) one-off scripts ki bajaye — kaam repeatable ho jata hai aur productised service ke tor par bill ho sakta hai.
- **GitHub:** https://github.com/tridz-dev/huf — `bench get-app https://github.com/tridz-dev/huf`

### Frappe MCP — turn Frappe apps into MCP servers (official Frappe)
- **What/why:** kisi bhi Frappe app ko AI agents (Claude waghera) ke samne controlled tareeqe se expose karne ka official building block.
- **Hum isay kaise istemal kar sakte hain:** client ki custom app ko Claude/ChatGPT ke samne expose karne ka standard tareeqa — official Frappe code hai, is liye propose karne ke liye safe choice hai.
- **GitHub:** https://github.com/frappe/mcp — `bench get-app https://github.com/frappe/mcp`

### MCP ERPNext — MCP server with 97 tools (Casys-AI)
- **What/why:** agents ko ERPNext se connect karne ke liye sab se bara ready-made tool surface (97 tools, 11 categories), npx se zero-config.
- **Hum isay kaise istemal kar sakte hain:** pehli meeting mein clients ko quick AI-agent demos ke liye use karein ("apne live stock ke bare mein Claude se poochein"); production ke liye unhein official Frappe MCP route par le jayein.
- **GitHub:** https://github.com/Casys-AI/mcp-erpnext — not a bench app; MCP server via npx.

### chat_assistant — AI chat assistant that answers from your own ERPNext data
- **What/why:** site ke apne data se sawalon ke jawab deta hai — har doctype aur field jo user parh sakta hai, Frappe permissions ke saath — Anthropic ya kisi bhi OpenAI-compatible API se; har sawal log hota hai, per-user daily cap bhi lag sakta hai.
- **Hum isay kaise istemal kar sakte hain:** un clients ko "apne ERP se kuch bhi poochhein" offer karein jo apne maujooda ERPNext par AI chahte hain — na data export, na alag app maintain karni.
- **GitHub:** https://github.com/pritheeS/chat_assistant — `bench get-app https://github.com/pritheeS/chat_assistant.git` (MIT)

### a2frappe — MCP Apps + A2UI engine: AI agents that render live ERPNext screens
- **What/why:** pure-Frappe Streamable HTTP MCP Apps engine, v16+ ke liye — koi bhi MCP Apps-compatible AI host live, schema-validated ERPNext components Desk ke andar render karta hai, permissions enforced, na core patches, Frappe Cloud compatible.
- **Hum isay kaise istemal kar sakte hain:** yeh woh infrastructure hai jis se "AI agent jo waqai aapke ERP ke andar kaam kare" offer kar sakte hain — competitors se pehle clients ko demo dikhayein.
- **GitHub:** https://github.com/ludobouan/a2frappe — `bench get-app https://github.com/ludobouan/a2frappe.git` (MIT, v16+)

### erpnext-agent-tools — QuickBooks Online to ERPNext migration with full history, plus AI bookkeeping agents
- **What/why:** QuickBooks Online company ko full history ke saath ERPNext mein migrate karta hai, QuickBooks ke apne numbers se verify karke (CLI pehle har document ko dry-run karta hai); phir AI agents books par kaam karte hain — by default read-only, likhte sirf us proposal se hain jo koi shakhs ERPNext mein approve kare.
- **Hum isay kaise istemal kar sakte hain:** hamari QuickBooks-to-ERPNext migration offer ko verified full-history tool mil gaya, plus safe "AI bookkeeper" upsell — migration clients jeetne ke liye strong demo.
- **GitHub:** https://github.com/nschwermann/erpnext-agent-tools — Frappe app `frappe_app/` mein hai (app `agent_tools`); migration CLI `eat`, repo README ke mutabiq (MIT)

### erpnext-ai-assistant (Desk Dictation) — ERPNext Desk ke andar voice dictation + AI assistant
- **What/why:** Desk ke andar bol kar ya likh kar kaam karein; optional AI assistant task samajh kar leads aur quotes tayyar karta hai — Confirm kiye baghair kuch create nahi hota, quotations draft hi rehti hain.
- **Hum isay kaise istemal kar sakte hain:** sales-heavy clients ko voice-to-lead/quote capture demo karein — visit note bol kar draft lead banwayein aur confirm karein; field sales teams ke liye chhota AI add-on offer karein.
- **GitHub:** https://github.com/BrasidasVI/erpnext-ai-assistant — `bench get-app https://github.com/BrasidasVI/erpnext-ai-assistant.git` (GPL-3.0; Whisper large-v3, 3.1 GB, ya external STT service chahiye, plus Claude/Codex CLI login — pehle dev bench par test karein)

### frappe_voice_ai — conversational payment reminders: AI voice agents overdue invoices par customers ko phone karte hain
- **What/why:** ERPNext mein voice agent banayein (ElevenLabs ya Bolna); Plivo SIP trunk se customer ko call karta hai, verify karta hai, invoice lookup karta hai aur outcome + promised payment date extract karta hai — transcript, audio aur follow-up ToDo ERPNext mein hi rehte hain.
- **Hum isay kaise istemal kar sakte hain:** receivables wale clients ko "AI collections" paid add-on ke tor par offer karein — pehle apni overdue invoices par pilot karein, phir wohi setup bechein.
- **GitHub:** https://github.com/Sandeepambala/frappe_voice_ai — non-standard install: `bench get-app https://github.com/Sandeepambala/frappe_voice_ai.git`, phir `env/bin/python -m pip install -e apps/frappe_voice_ai`, `sites/apps.txt` mein add karein, phir `install-app frappe_voice_ai` (koi licence nahi likhi; ElevenLabs key + Plivo number chahiye — pehle dev bench par test karein)

### frappe-flow-batch — Desk se select kiye hue documents par Frappe Flow agents chalaiye
- **What/why:** Desk list mein 25 rows tak select karke (ya saved form par) Flow agent chalaiye — Actions → Process with Flow — Flow → Batches mein har document ki live progress. Flow ko ek-ek document se batch processing bana deta hai.
- **Hum isay kaise istemal kar sakte hain:** v16.62.0 ke Flow builder ke saath demo mein pair karein — flow banayein, phir 25 draft invoices par ek saath chalakar live receipts dikhayein; batch agent runs ko AI-automation package ka hissa banakar offer karein.
- **GitHub:** https://github.com/aXeTech-NL/frappe-flow-batch — `bench get-app --branch feat/run-selected-trigger https://github.com/aXeTech-NL/frappe-flow-batch.git` (Apache-2.0; Frappe v16.60.2+ with native Flow chahiye — PR #2 merge hone tak feature branch se install karein)

### Frappe Files MCP — MCP gateway + ChatGPT file exchange + report/document exports (Frappe v16+)
- **What/why:** Frappe ke built-in MCP server ko wrap karta hai aur bidirectional ChatGPT file exchange, Desk-parity private attachment reading (native MCP image vision, PDF/DOCX/XLSX/CSV/TXT/JSON ke liye pure-Python extraction) aur on-demand report/document exports add karta hai — 21 tools, ek OAuth-protected endpoint ke peeche. SSRF-hardened downloads, files by default private hoti hain (SHA-256 proof ke saath).
- **Hum isay kaise istemal kar sakte hain:** AI-assistant demo banayein jo asal documents ko touch kare — client ko dikhayein ke ChatGPT un ka attached invoice parh kar report XLSX/PDF mein export kar sakta hai, Desk permissions ke saath; OAuth/host-allowlist settings review karne tak endpoint dev bench par hi rakhein.
- **GitHub:** https://github.com/ztechnium/frappe_files_mcp — `bench get-app https://github.com/ztechnium/frappe_files_mcp` (MIT; bilkul naya, 0 stars — pehle System Settings mein MCP enable karein; dev bench par test karein)

### CremaFrappe — AI brochure writer + in-Desk AI chat
- **What/why:** ek Frappe app (`frappe_crema`) jis mein do Desk pages hain — Brochure page company name + website se mukammal company brochure markdown mein likhta hai (Save as PDF se Company Brochure record mein PDF attach ho jata hai), aur CremaChat page markdown replies, Stop/Copy/Regenerate/New chat ke saath, har chat Crema Assistant record ke tor par save hoti hai. LLM Crema Setting mein configure hota hai: Ollama, Gemini, OpenAI, Claude ya Deepseek.
- **Hum isay kaise istemal kar sakte hain:** client meetings mein foran AI demo chalayein — prospect ki apni website se brochure PDF bana kar dein, phir Desk mein chat karein; Ollama par locally chalayein to demo ki koi cost nahi; "aapki website se AI company profile" ek chhoti fixed-price service ke tor par offer karein.
- **GitHub:** https://github.com/PatelAasif-Official/CremaFrappe — `bench get-app https://github.com/PatelAasif-Official/CremaFrappe` (MIT; bilkul naya, 0 stars — README wala `--branch version-1` flag maujood nahi, plain URL se install karein; `openai` package abhi pyproject.toml mein nahi — pehle dev bench par test karein; ye woh "Frappe Crema" LLM toolkit nahi hai jo is category mein pehle se listed hai)

### Audrey — factory floor ke liye Gemini Live voice co-worker, ERPNext se linked
- **What/why:** ek standalone FastAPI + Gemini Live voice co-worker jo factory floor par boli gayi Hindi/Tamil-English requests ko rule-checked, human-approved transactions mein badal deta hai — plant ke apne systems mein, jin mein aik real ERPNext bhi shamil hai. Gemini action suggest karta hai; deterministic code faisla karta hai ke allowed hai ya nahi (model kabhi seedha plant system mein nahi likhta); har sentence aik commit protocol se guzarta hai (draft → read back → confirmed → approval → committed → final, 60-second undo), risk tiers, named approver, approval par dobara check aur append-only audit trail ke saath. Recorded demo baghair API key ke das minute mein aik customer order ko saat chapters se guzarta hai — Sales Order, Purchase Receipt, Warranty Claim, Quality Inspection — har area ka live 3D digital twin aur camera reads ke saath.
- **Hum isay kaise istemal kar sakte hain:** agli manufacturing-client meeting mein recorded demo chalayein — aik boli hui sentence se Sales Order, Purchase Receipt aur Quality Inspection, approvals aur audit trail ke saath — phir aik chhota paid pilot scope karein: client ke maujooda ERPNext par aik voice layer, aik plant ke aik area mein. Gemini Live ko ERPNext REST APIs se safely wire karne ki reference ke tor par bhi use karein.
- **GitHub:** https://github.com/jaidevk04/Audrey (koi licence file nazar nahi aa rahi; Build with Google Gemini: Voice & Conversational AI Challenge ke liye bana hai — demo/reference build hai, supported product nahi; live model calls par charges lag sakte hain; Frappe app nahi, `bench get-app` nahi — standalone Python 3.11+ service, `.venv/bin/python -m audrey.server`; pehle recorded demo test karein, real ERPNext sirf dev site par wire karein)

### ai-bookkeeping-erpnext — ERPNext par AI agents se double-entry books chalane ka tested template
- **What/why:** aik template (Python, sirf standard library) jo kayi chhoti companies ke real double-entry books ERPNext aur AI agents se chalata hai — bank feed, payee rules, transfer pairing, separation of duties, independent auditor, cent tak reconciliation, gated poster jo bank transaction id se idempotent hai, month-end close calendar, period locks aur Monday CFO summary. AI tayyar karta hai; har post par aik insan approve karta hai. Claude Code plugin bhi hai (aath role agents, chaar skills, gate hook jo backup se juri approval ke baghair ledger writes rok deta hai); `python examples/demo.py` aik invented month end to end chala deta hai.
- **Hum isay kaise istemal kar sakte hain:** chhote clients ke liye "AI bookkeeping" service ki bunyad — template + bank feed (SimpleFIN, Integrations mein pehle se hai) monthly bookkeeping ko repeatable, sellable kaam bana deta hai; aath role agents aur gate hook doosri automation mein bhi reuse karein.
- **GitHub:** https://github.com/ginogeorge/ai-bookkeeping-erpnext — bench app nahi; clone karke `python examples/demo.py` chalayein (MIT; reference template hai, drop-in product nahi — sirf sample data; accounting advice nahi, real entries post karne se pehle licensed CPA se check karwayein)

### Solvronix Pilot Connector — read-only AI assistant jo ERPNext data ke baare mein plain-language sawalon ka jawab deta hai
- **What/why:** har ERPNext desk page par aik "Ask Pilot" button plain-language sawalon ka jawab deta hai ("kaun se customers 60 din se zyada overdue hain?") aur un lists, records aur reports ke links dikhata hai jin se jawab aaya, taake har number check ho sake. Read-only hai — kabhi document create, edit ya submit nahi karta — aur users ERPNext ke apne OAuth 2.0 se sign in karte hain, is liye role permissions waise hi lagti hain. Assignments, mentions aur approvals ke phone alerts bhi saath milte hain.
- **Hum isay kaise istemal kar sakte hain:** demo site par install karke prospect ke saamne client ka sawal poochein — sourced jawab khud bikta hai; maujooda clients ko "apne data se kuch bhi poochein" add-on ke tor par offer karein, kyun ke read-only hone ki wajah se data-risk ki baat hi nahi.
- **Marketplace:** https://frappecloud.com/marketplace/apps/solvronix_pilot_connector — Frappe Cloud Marketplace; Pilot account zaroori hai, try karne ke liye free plan hai (sirf v16, koi public GitHub repo nahi; self-hosted bench steps pilot.solvronix.com par hain)

### Q Agent — Desk mein permission-aware AI chat agent (apni LLM key ke saath)
- **What/why:** Frappe v16 ke liye AI chat app jo ERPNext, CRM, HRMS, Education, Healthcare aur custom apps par kaam karta hai — Q Agent page, side panel aur floating bot (Alt+Q), providers mein Anthropic, OpenAI, OpenAI-compatible, Gemini, Mistral aur aur bhi (apni key se). LLM database ko seedha kabhi touch nahi karta; sirf registered tools call kar sakta hai aur har result current user ki Frappe permissions aur Q agent restrictions se guzarta hai. Writes pehle propose hoti hain aur sirf confirm karne par chalti hain.
- **Hum isay kaise istemal kar sakte hain:** us client ko demo karein jo poochta hai "kya AI hamare data se jawab de sakta hai?" — Item/Bin se live stock sawal ka jawab, phir aik write propose aur confirm hote hue dikhayein; confirmed-write card hi trust ki kahani hai.
- **GitHub:** https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant — `bench get-app https://github.com/erp-quantumberg/erpnext-qdynamics-ai-assistant` phir `bench --site your-site install-app ai_quantumberg` (MIT; bilkul naya hai, 0 stars — pehle dev bench par test karein; sirf Frappe v16; apni LLM API key chahiye)

### Nodecode AI — zero-data-retention AI workbench + security screening
- **What/why:** Frappe v15/v16 ke liye AI workbench (Nodecode Cyber v1 + Decide v1), memory-only zero data retention ke saath — ERP records, tickets aur audits kabhi log, store ya train nahi hote. DocTypes par scoped prompt templates, analysis, drafting, translation aur security review ke liye Workbench Desk page, plus secrets, XSS aur SSRF ke liye offline deterministic screener, aur site se data nikalne se pehle sensitive fields ki automatic redaction.
- **Hum isay kaise istemal kar sakte hain:** un clients ke liye pitch jo ERP data AI ko bhejne se inkar karte hain — tickets aur contracts Desk mein analyse karein, kuch bhi store kiye baghair; pehle offline screener chalakar kisi bhi site ka free security check lein.
- **GitHub:** https://github.com/nodecode-ai/frappe_nodecode — `bench get-app https://github.com/nodecode-ai/frappe_nodecode` phir `bench --site your-site install-app frappe_nodecode` (MIT; bilkul naya hai, 0 stars — pehle dev bench par test karein; Nodecode API key chahiye, pricing nahi batayi gayi)

### ERPilot — ERPNext ke liye free AI copilot: sawal poochhein, anomalies flag karein, docs draft karein
- **What/why:** ERPNext ke liye free, self-hostable AI copilot — aik standalone Python tool (bench app nahi) jo REST API se connect hota hai. Seedha zaban mein sawal poochhein ("kya overdue hai?", "kaun se SKUs low hain?") aur apne data se computed asal jawab lein; anomalies scan karta hai (overdue receivables, low stock, thin/negative margins, duplicate invoices) severity ke saath; payment-reminder emails aur reorder lists draft karta hai; plain-text order email ko structured Sales Order proposal mein badal deta hai. Default read-only hai — writes ke liye explicit opt-in aur confirmation chahiye, aur v1 mein write path sirf aik stub hai. Mock mode mein zero API keys se chalta hai; optional Claude routing.
- **Hum isay kaise istemal kar sakte hain:** `python3 -m erpilot demo` chalayein (na keys, na install) aur anomaly-scan output ko agle client call ke demo script ke tor par rakhein — "AI jo aap ke duplicate invoices, below-cost SKUs aur 90-din overdue receivables dhoondta hai, read-only, aap ka data aap ke server se bahar nahi jata"; kisi asal client site se read-only connect karke yehi scan paid diagnostic ban jata hai.
- **GitHub:** https://github.com/DM-WebSoft-LLP/erpilot — bench app nahi; `git clone https://github.com/DM-WebSoft-LLP/erpilot && cd erpilot && python3 -m erpilot demo` (MIT; bilkul naya, 0 stars — asal site connect karne ke liye ERPNEXT_URL, ERPNEXT_API_KEY, ERPNEXT_API_SECRET set karein; pehle dev site par test karein)
---

### Frappe Agent Guard — AI agents ERPNext mein kya karein, scope, log aur approve karein
- **What/why:** Frappe v16 ke built-in MCP server ke upar ek governance layer — jis user se AI agent sign in karta hai us ke liye Agent Profile register karein, har DocType ke liye policy set karein (read/create/write/submit/cancel/delete = Allow / Require Approval / Deny), pehle Monitor mode chalain (sab log karein, kuch block na karein) phir Enforce; field diffs ke saath immutable Agent Action Log, Require-Approval actions Desk reviewer ke liye ruk jati hain. MCP patch nahi hota, provider-agnostic hai, AI key ki zaroorat nahi.
- **Hum isay kaise istemal kar sakte hain:** woh guardrail jo AI-agent demos ko bechne ke qabil banata hai — Payment Entry / Sales Invoice submit par approvals client ke "ghalat payment submit hone se kya rokega?" sawal ka jawab hain; Q Agent / ERPilot jaisay demos ke saath ek controlled, auditable package ke tor par bundle karein.
- **GitHub:** https://github.com/0xsarfo/frappe-agent-guard — `bench get-app https://github.com/0xsarfo/frappe-agent-guard` (MIT; bilkul naya 12 Dec 2026, 0 stars — pehle dev bench par Monitor mode mein test karein)

### Caffyne Connect — AI assistant jo aap ki apni ERPNext permissions se kaam karta hai
- **What/why:** Frappe / ERPNext site ko Caffyne (app.caffyne.ai) se link karta hai taake staff AI assistant se apne data par sawal pooch sakein, records tayyar/change kar sakein, emails bhej sakein aur routines set kar sakein — hamesha signed-in shakhs ke tor par, usi ki site permissions ke saath; System Manager Desk se connect karta hai, command line nahi chahiye, Frappe Cloud ya self-hosted.
- **Hum isay kaise istemal kar sakte hain:** AI pitch mein staff Q&A/routines wala option, Agent Guard ke approval flow (controlled writes) ke muqable mein — har client ke liye ek safety story chunein.
- **GitHub:** https://github.com/caffyne-ai/caffyne-connect — `bench get-app https://github.com/caffyne-ai/caffyne-connect` (AGPL-3.0; brand-new 12 Dec 2026, 0 stars — external Caffyne service par depend karta hai, pehle data handling/pricing check karein)

### Frappe AI — Desk ke andar AI Chat button (Frappe v16)
- **What/why:** in-Desk AI chat jo signed-in account se standard/custom DocTypes query karta hai, records aur child tables dekhta hai, data aggregate karta hai aur named Query/Script Reports chalata hai; ERPNext/HRMS schemas installed hon to khud discover ho jate hain; Bench ke andar apni provider key se chalta hai (Gemini default).
- **Hum isay kaise istemal kar sakte hain:** un clients ke liye self-hosted AI demo jo data SaaS connector ko nahi bhejna chahte — har client ke hisaab se Caffyne Connect aur Agent Guard se compare karein.
- **GitHub:** https://github.com/abu-ferdous-shawon/Frappe_ai — `bench get-app https://github.com/abu-ferdous-shawon/Frappe_ai` (MIT; bilkul naya 13 Dec 2026, 0 stars — README mein `version-16` branch hai lekin sirf `main` maujood hai; client use se pehle check karein ke AI provider ko kya data jata hai)

### Automatio Web Research — ERPNext records par AI web research, jawab comment ki surat mein
- **What/why:** Frappe 15/16 ke liye MIT app — customer, supplier, lead, opportunity, prospect ya contact kholein, Ask Automatio dabayein, seedhay alfaaz mein sawal poochhein; AI agent web par research karta hai aur sources ke saath jawab record par comment ki surat mein aa jata hai (bell notification, Automatio Task list, scheduler se delivery). Record ki details sirf tab jati hain jab tick karein, exact text pehle dikhaya jata hai; email/phone/notes kabhi nahi bheje jate.
- **Hum isay kaise istemal kar sakte hain:** sales teams ke liye aik contained AI demo — research browser tabs ke bajaye sources ke saath record par rehti hai; staging par fresh, capped automatio.ai key ke saath trial karein (shuru mein 1,000 free credits, paid plans $18/month se README ke mutabiq), tay karein ke Automatio Task kaun bana sakta hai, aur credit cost proposal mein likhein.
- **GitHub:** https://github.com/automatio-co/automatio_web_research — `bench get-app https://github.com/automatio-co/automatio_web_research` phir `bench --site <site> install-app automatio_web_research` (MIT; bilkul naya 30 Dec 2026, 0 stars — automatio.ai account/API key + scheduler chahiye; pehle staging)
