# 03 — AU B2B Cold Calling Lead Extraction Engine (Budget-Guarded n8n Pipeline)

> **Sanitized n8n Workflow Export:** [`./workflows/au-cold-calling-lead-extraction.json`](./workflows/au-cold-calling-lead-extraction.json)

## Overview
A 25-node production lead extraction and qualification pipeline for Australian B2B trades and service businesses (NSW & VIC) without websites. Built specifically for outbound cold-calling teams, it enforces **strict cost controls before any paid scrape runs**, validates yield with a **Pilot Search + Quality Gate**, verifies hidden websites and buying signals via Serper, extracts decision makers without hallucinating names, and writes full audit logs across 3 Google Sheets tabs (`AU Leads`, `AU Rejected`, and `AU Search Log`).

---

## Architecture Flow

```text
Form Trigger (Quick Test / Small Batch / Full Run) or Manual Test
        |
        v
Read AU Search Log + Read AU Leads (State & Dedup Bootstrap)
        |
        v
Plan Searches (Monthly USD Budget Guard -> Hard Stop if Over Cap)
        |
        v
Apify Pilot Search (1 Search per Niche, website = withoutWebsite)
        |
        v
Qualify Pilot Results (Free Local Filter: AU Mobile Only, State Check,
                       Franchise Exclusion, Review Band, Spam Filter)
        |
        v
Quality Gate (Checks Pass Rate >= 20% & Calculates Remaining Queries Needed)
   ├── Pass -> Prepare & Run Apify Remaining Searches -> Qualify Remaining
   └── Fail / Test Mode -> Skip Extra Spend
        |
        v
Combine & Deduplicate (Phone + Place ID + Cleaned Business Name)
   ├── Rejected Leads -----------------------------------> AU Rejected Tab
   ├── Search Stats & Gate Notes ------------------------> AU Search Log Tab
   └── Qualified Leads -> Serper Business Research (Hidden Website & Tech-Need Signals)
        |
        v
Score Tech Need (0-10 Score: No Website, Social-Only, Paid Lead Platforms, Hiring, Pty Ltd)
   ├── Low Score / Hidden Website Found -----------------> AU Rejected Tab
   └── Best Leads -> Serper Decision-Maker Lookup -> Conservative Name Parser -> AU Leads Tab
```

---

## Key Production Engineering Decisions
* **Pre-Flight Monthly Budget Guard:** Reads historical `AU Search Log` spend for the current month (`YYYY-MM`), calculates worst-case cost for the requested execution mode, and throws an explicit `Budget stop` error before calling Apify if the run would exceed `monthlyBudgetUsd`.
* **Pilot-First Quality Gate:** Runs one pilot search per niche first. If a niche yields below a 20% local qualification rate, the workflow halts extra searches for that niche automatically instead of burning API credits.
* **Zero-Cost Local Filtering & AU Phone Normalization:** Validates and formats Australian numbers (`+61 4XX XXX XXX` mobiles vs. landlines / `1300` / `1800` business lines), strips major franchises/chains, filters spam names, and enforces mid-market review thresholds locally in JavaScript.
* **Zero-Hallucination Decision-Maker Extraction:** Uses deterministic regex patterns and a blocklist of non-person terms; if no real person is confirmed in search snippets, it explicitly outputs `Ask for the owner` (`Name Status: Not found`) rather than guessing.
* **Full Auditability:** Every rejected lead (with exact rejection reason) and every search execution (places returned, qualified count, gate decision) is logged to `AU Rejected` and `AU Search Log`, with `retryOnFail` enabled on external HTTP and Google Sheets writes.

---

## What I Built Myself
* **Complete 25-Node n8n Workflow:** Trigger form, budget-control planner, pilot/batch branching, error-tolerant HTTP calls, and 3-tab Google Sheets sync.
* **Custom JavaScript Engine (11 Code Nodes):** Budget enforcement math, Australian phone normalization, franchise/spam filtering, Quality Gate yield estimator, cross-run deduplication, hidden-website detection + 10-point tech-need scorer, and conservative decision-maker parser.
* **Third-Party Infrastructure Used:** Apify Google Places Actor, Serper Search API, Google Sheets.

---

## Security & Sanitization Note
The exported JSON has been sanitized: Google Sheet URLs/IDs, webhook IDs, and credential IDs have been replaced with `REPLACE_WITH_*` placeholders.
