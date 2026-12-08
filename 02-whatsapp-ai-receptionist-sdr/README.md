# 02 — AI WhatsApp Sales Agent & HVAC Receptionist (Multi-Workflow n8n System)

> **Live Demo & Backend Proof Folder:** [Watch WhatsApp Demo & Backend Proof](https://drive.google.com/drive/folders/15MHxQiGknQ_235jd09Y10p-ANwfcUbga)
> **Sanitized n8n Workflows (4 JSON exports):** [`./workflows/`](./workflows/)

## Overview
An end-to-end WhatsApp Business API (Kapso / Meta Cloud API) outbound qualification, sales handoff, and AI Receptionist automation built on **self-hosted n8n** with **Google Sheets** as the live operational dashboard (`Leads`, `Handoffs`, `Bookings`, and `Errors` tabs).

Designed for AC/HVAC service companies in Dubai, it scrapes and enriches low-rated local HVAC leads, sends compliance-guarded interactive WhatsApp openers with plain-text fallback, delivers an interactive AI Receptionist demo, qualifies decision makers, and pushes structured lead summary cards directly to the sales owner's WhatsApp in real time.

---

## Workflow Canvas (`02-outreach-sender.json`)

![WhatsApp Outreach Sender n8n Canvas](./canvas-screenshot.png)

---

## Modular Workflows Included

| # | Workflow File | Nodes | Responsibility |
| :- | :--- | :-: | :--- |
| **01** | [`01-lead-scraper-serper.json`](./workflows/01-lead-scraper-serper.json) | 24 | Scrapes Dubai HVAC businesses via Serper Google Maps (8 queries x 3 pages, 1s rate pacing), filters target ratings, normalizes UAE phone numbers to E.164 (`9715...`), flags landlines as `invalid`, dedupes by CID & phone, enriches mobile leads with LinkedIn decision makers + `dm_confidence` (`high`/`low`), upserts into `Leads`, and logs any API/Sheet failures to `Errors`. |
| **02** | [`02-outreach-sender.json`](./workflows/02-outreach-sender.json) | 15 | Reads eligible `new` mobile leads from `Leads`, enforces a `DEMO_MODE` compliance safeguard (round-robin routing to test numbers only when enabled), sends WhatsApp interactive 2-button openers (`Show me the demo` / `Not interested`), automatically falls back to plain text if interactive send fails, enforces a 5-second send delay, updates `Leads` to `contacted`, and logs failures to `Errors`. |
| **04** | [`04-boss-handoff.json`](./workflows/04-boss-handoff.json) | 8 | Sub-workflow executed by the AI Sales Agent once a lead is qualified: formats a structured WhatsApp lead card (company, contact, LinkedIn decision maker, `wa.me` link, Google rating, interest, pain points, best call time, Maps link), marks the lead `handed_off` in `Leads`, appends to `Handoffs`, sends the card to the sales owner on WhatsApp, and logs any 24h-window/API errors to `Errors`. |
| **05** | [`05-demo-product-hvac-ai-receptionist.json`](./workflows/05-demo-product-hvac-ai-receptionist.json) | 7 | Live AI Receptionist demo product (`CoolBreeze AC Services Dubai`) powered by n8n AI Agent + OpenRouter + 20-turn window memory. Answers HVAC service/pricing FAQs, collects 5 booking fields (Name, Phone, Dubai Area, AC Issue, Preferred Slot), and invokes the `book_service_slot` tool sub-workflow to register appointments in `Bookings`. |

---

## What I Built Myself
* **Multi-Workflow n8n Architecture:** Designed and built the modular workflows, custom JavaScript Code nodes (UAE E.164 normalization, CID/phone deduplication, LinkedIn decision-maker parser, `DEMO_MODE` compliance router, and WhatsApp lead card formatter), interactive-to-plain-text fallback paths, and `onError: continueErrorOutput` logging to a dedicated `Errors` tab.
* **AI Agent & Prompting:** Built the HVAC AI Receptionist system prompt, memory window configuration, and structured `$fromAI()` tool-calling contract.
* **Third-Party Infrastructure Used:** WhatsApp Cloud API (Kapso), Serper API, OpenRouter LLMs, Google Sheets.

---

## Security & Sanitization Note
All 4 JSON exports in `./workflows/` have been sanitized: WhatsApp Phone Number IDs, personal/test phone numbers, Google Sheet IDs, Drive demo URLs, webhook IDs, n8n instance IDs, and credential IDs have been replaced with `REPLACE_WITH_*` / `YOUR_*` placeholders.
