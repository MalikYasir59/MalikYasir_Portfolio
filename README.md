# Hi, I'm Malik Yasir (Muhammad Yasir Ramzan)

**AI Automation Engineer | n8n Workflow Architect | GoHighLevel (GHL) Specialist | Full Stack Developer**

I build production automation ecosystems, LLM agent pipelines, and multi-source CRM/data workflows. I connect GoHighLevel, self-hosted n8n (AWS EC2), Supabase/PostgreSQL, WhatsApp Business API, LinkedIn, Google Sheets, and LLMs (OpenAI, Claude, Gemini, Groq, OpenRouter) with strict guardrails, idempotency, budget limits, and explicit error handling.

* **LinkedIn:** [linkedin.com/in/malikyasir](https://www.linkedin.com/in/malikyasir)
* **Email:** malikyasirramzan59@gmail.com
* **Location:** Islamabad, Pakistan (Remote)

---

## Featured Production Automation Builds (13 Sanitized n8n Workflows)

> **Start Here (Featured Build — 7 Modular Workflows + Canvas):** [`01-linkedin-outreach-engine`](./01-linkedin-outreach-engine)
> **Live Loom Walkthrough:** `[PASTE_YOUR_LOOM_LINK_HERE]`

| # | Project | Workflows | Core Stack | Key Production Features |
| :- | :--- | :-: | :--- | :--- |
| **01** | [**Enterprise LinkedIn Outreach Engine**](./01-linkedin-outreach-engine) | 7 JSONs + Canvas + [Demo Folder](https://drive.google.com/drive/folders/1Ld5W6CPxSpuwf_Bh20WKz4WVmDCzdDmU?usp=sharing) | n8n, GoHighLevel, Supabase (PostgreSQL), Unipile, Sales Navigator, Groq/OpenRouter LLMs | Multi-tenant onboarding, daily Sales Nav sync with atomic SQL dedup (`ON CONFLICT DO NOTHING RETURNING`), per-account daily send caps, dynamic GHL Custom Values ICP prompting, strict JSON LLM guardrails, 24h reply check & follow-up routing (+70% reply rate across 20+ accounts) |
| **02** | [**AI WhatsApp Sales Agent & HVAC Receptionist**](./02-whatsapp-ai-receptionist-sdr) | 4 JSONs + Canvas + [Demo Folder](https://drive.google.com/drive/folders/15MHxQiGknQ_235jd09Y10p-ANwfcUbga) | n8n, WhatsApp Cloud API (Kapso), OpenRouter LLMs, Serper, Google Sheets | Dubai HVAC scraper + LinkedIn decision-maker enrichment, `DEMO_MODE` compliance safeguard, interactive 2-button WhatsApp outreach with plain-text fallback, AI receptionist with booking tool, real-time owner handoff cards & dedicated `Errors` tab logging |
| **03** | [**AU B2B Cold Calling Lead Extraction Engine**](./03-au-cold-calling-lead-extraction) | 1 JSON (25 nodes) | n8n, Apify Google Places, Serper Search, Google Sheets | Pre-flight monthly USD budget hard-stop, Pilot Search + 20% pass-rate Quality Gate, AU mobile parser, hidden-website detection & 10-point tech-need scoring, zero-hallucination decision-maker extraction, 3-tab audit trail (`AU Leads`, `AU Rejected`, `AU Search Log`) |
| **04** | [**UAE B2B Lead Extraction (Maps + Yellow Pages)**](./04-uae-maps-yellowpages-extractor) | 1 JSON (18 nodes) + Canvas | n8n, Apify Google Places, Yellow Pages UAE HTML Scraper, Serper, Google Sheets | Dual-source entity matching (Google Maps + Yellow Pages UAE) by phone & normalized company name, UAE mobile confidence scoring, strict no-website/anti-spam filtering, 3s rate limiting, Serper decision-maker lookup & 3-key deduplication |

---

## Production Engineering Standards

* **Idempotency & deduplication:** PostgreSQL `ON CONFLICT` upserts, atomic prospect claiming (`RETURNING`), and multi-key deduplication (phone, Place ID, normalized entity name) so retries never create duplicate rows or double-message prospects.
* **Cost & account protection:** Pre-flight monthly spend caps, pilot-first Quality Gates, SQL-enforced daily sending limits, `DEMO_MODE` compliance routing, and explicit rate-limit waits.
* **Deterministic guardrails outside the LLM:** Strict `json_object` parsing with safe `stop` fallbacks, deterministic business-rule overrides (e.g., never sending a connection request to an existing 1st-degree contact), and conservative fallbacks instead of hallucinated names.
* **Observability & fallback paths:** `onError: continueErrorOutput` routing into dedicated `Errors` / `Rejected` / `Search Log` audit tabs, automatic interactive-to-plain-text WhatsApp fallback, and `retryOnFail` on external API calls.

---

## Core Tech Stack

* **Automation & Orchestration:** n8n (self-hosted on AWS EC2 & cloud), Make.com, Zapier, webhooks, sub-workflows, error-handling pipelines
* **CRM & Messaging:** GoHighLevel (sub-accounts, workflows, funnels/Sites, Custom Values, LeadConnector API), HubSpot, WhatsApp Business API (Kapso / Meta Cloud), Unipile, Sales Navigator, Apollo, PhantomBuster
* **AI & LLMs:** OpenAI, Claude, Gemini, Groq, OpenRouter, RAG (Pinecone, ChromaDB), GPT-4 Vision document parsing, self-hosted LLaMA/Mistral
* **Backend & Data:** Python (FastAPI), Node.js, Next.js, PostgreSQL, Supabase, AWS EC2, Docker, Apify, Serper, Airtable, Google Sheets

---

## Security & Sanitization Note
All 13 exported n8n workflow JSONs in this repository have been audited and sanitized for public review. API keys, Private Integration Tokens, Apify tokens, personal/test phone numbers, Google Sheet IDs, live webhook domains, credential IDs, and pinned test payloads (`pinData`) have been replaced with `REPLACE_WITH_*` / `YOUR_*` placeholders.
