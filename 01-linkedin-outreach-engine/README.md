# 01 — Enterprise LinkedIn Outreach Engine (7-Workflow n8n System)

> **Live Walkthrough (Loom):** `[PASTE_YOUR_LOOM_LINK_HERE]`
> **Architecture Overview & Media Folder:** [View Demo & Flowchart](https://drive.google.com/drive/folders/1Ld5W6CPxSpuwf_Bh20WKz4WVmDCzdDmU?usp=sharing)
> **Sanitized n8n Workflows (7 JSON exports):** [`./workflows/`](./workflows/)

## Overview
A multi-tenant LinkedIn outreach automation system that turns **GoHighLevel (GHL)** into the client control room while **n8n** and **Supabase (PostgreSQL)** orchestrate onboarding, Sales Navigator ingestion, deduplication, daily rate-limit enforcement, AI-personalized messaging, and reply-aware follow-ups across 20+ LinkedIn accounts.

* **Scale:** 20+ LinkedIn accounts operating under per-account daily sending caps
* **Impact:** +70% reply rate compared to generic templates; zero duplicate outreach across accounts

---

## Workflow Canvas (`07-linkedin-outreach-engine.json`)

![LinkedIn Outreach Engine n8n Canvas](./canvas-screenshot.png)

---

## System Architecture (7 Modular Workflows)

| # | Workflow File | Trigger | Responsibility |
| :- | :--- | :--- | :--- |
| **01** | [`01-n8n-intake-pipeline.json`](./workflows/01-n8n-intake-pipeline.json) | `POST /ghl-onboard-intake` | Parses GHL onboarding payload (`location_id`, `sales_nav_url`, `outreach_mode`), upserts into `pending_onboarding`, generates a Unipile hosted LinkedIn OAuth link, and returns `auth_url`. |
| **02** | [`02-unipile-callback-handler.json`](./workflows/02-unipile-callback-handler.json) | `POST /unipile-auth-complete` | Handles Unipile auth completion callback, promotes pending seat into `linkedin_accounts` (`status = 'active'`, `daily_cap = 15`), and cleans up `pending_onboarding`. |
| **03** | [`03-generate-unipile-auth-link.json`](./workflows/03-generate-unipile-auth-link.json) | Manual Trigger | Operator utility to generate ad-hoc Unipile hosted onboarding links. |
| **04** | [`04-campaign-update.json`](./workflows/04-campaign-update.json) | `POST /ghl-campaign-update` | Syncs live client updates to `sales_nav_url` and `outreach_mode` (`automated` vs `manual`) from GoHighLevel into Postgres. |
| **05** | [`05-phase-1-sales-nav-to-ghl-sync.json`](./workflows/05-phase-1-sales-nav-to-ghl-sync.json) | Cron (`0 2 * * *` — 2:00 AM daily) | Pulls Sales Navigator prospects per active account via Unipile Search, normalizes profile/job fields, atomically claims unseen leads in `synced_prospects` (`ON CONFLICT DO NOTHING RETURNING`), inserts into `leads`, and upserts tagged contacts (`New_Sales_Nav_Lead`) into GHL via LeadConnector API. |
| **06** | [`06-ghl-to-supabase-ingest.json`](./workflows/06-ghl-to-supabase-ingest.json) | `POST /ghl-start-outreach` | Triggered by GHL tag webhook; runs a 3-tier LinkedIn URL extractor (standard website field → custom fields → full-payload regex fallback), verifies account mapping, and upserts leads into `leads` with `status = 'ready_for_ai'`. |
| **07** | [`07-linkedin-outreach-engine.json`](./workflows/07-linkedin-outreach-engine.json) | Cron (`0 9-17 * * 1-5` — hourly) | Core outreach loop: pulls `ready_for_ai` leads, verifies active seat & enforces per-account `daily_cap` via SQL count, pulls ICP/offer/tone dynamically from GHL Custom Values, fetches LinkedIn profile + last 5 posts via Unipile, runs LLM decisioning (`json_object` strict output) with deterministic 1st-degree override, executes invite/DM, waits 24h, checks Unipile chats for replies, marks `replied` if answered, or drafts and sends an AI follow-up / stops cleanly. |

---

## Core Supabase Tables Referenced

* `pending_onboarding` — Temporary staging table bridging GHL intake to Unipile OAuth completion.
* `linkedin_accounts` — Multi-tenant account registry (`ghl_location_id`, `unipile_account_id`, `status`, `daily_cap`, `sales_nav_url`, `outreach_mode`).
* `synced_prospects` — Atomic deduplication ledger with `UNIQUE (linkedin_account_id, profile_url)` preventing repeat syncs.
* `leads` — State-machine pipeline (`ready_for_ai -> contacted -> replied | dead_lead`) with `contacted_at` and `last_followup_at` timestamps.

---

## What I Built Myself
* **All 7 n8n Workflows:** End-to-end orchestration, webhook contracts, batch loops, state transitions, and wait/reply checks.
* **Custom JavaScript Code Nodes:** Multi-fallback GHL payload parsing, LinkedIn public identifier extraction, dynamic ICP/tone prompt assembly from GHL Custom Values, strict JSON LLM response parsing with deterministic `1st-degree connection` guardrails, and Unipile chat reply evaluation.
* **PostgreSQL / Supabase Layer:** Parameterized `ON CONFLICT` upserts, atomic prospect claiming (`ON CONFLICT DO NOTHING RETURNING`), and real-time SQL daily sending-cap enforcement.
* **GoHighLevel Control Room:** Onboarding forms/webhooks, tag-triggered outreach starts, LeadConnector API contact sync, and per-location Custom Values for client ICP configuration.
* **Third-Party Infrastructure Used:** GoHighLevel, Unipile API, LinkedIn Sales Navigator, Supabase (PostgreSQL), Groq/OpenRouter LLM APIs.

---

## Security & Sanitization Note
All 7 JSON files in `./workflows/` have been sanitized for public inspection: Unipile API keys, GoHighLevel Private Integration Tokens, custom Unipile cluster endpoints, n8n webhook hostnames, credential IDs, and instance IDs have been replaced with `REPLACE_WITH_*` / `YOUR_*` placeholders.
