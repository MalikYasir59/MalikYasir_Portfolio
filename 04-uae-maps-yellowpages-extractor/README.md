# 04 — UAE B2B Lead Extraction (Google Maps + Yellow Pages Cross-Match)

> **Sanitized n8n Workflow Export:** [`./workflows/uae-b2b-maps-yellowpages-extractor.json`](./workflows/uae-b2b-maps-yellowpages-extractor.json)

## Overview
An 18-node multi-source B2B data pipeline built on **n8n** for UAE cold-calling teams targeting local businesses without websites (Used Car Showrooms & Real Estate Brokerages across Dubai, Sharjah, Ajman, and Abu Dhabi). It combines **Apify Google Places** with live HTML scraping of **Yellow Pages UAE**, cross-matches records by phone and normalized company name to boost mobile number confidence, scores lead authenticity, enriches decision makers via **Serper**, deduplicates, and separates clean vs. rejected records in Google Sheets.

---

## Workflow Canvas

![UAE B2B Lead Extraction n8n Canvas](./canvas-screenshot.png)

---

## Architecture Flow

```text
Form Trigger (Test / Full Mode) or Manual Trigger
        |
        v
Plan Searches (10 UAE Commercial Zones x Target Niches)
        |
        v
Apify Google Places Crawler (Retry x2, Continue on Error)
        |
        v
Normalize & Extract Apify Places
        |
        v
Prepare Yellow Pages UAE URLs -> Fetch HTML -> 3s Rate-Limiter Wait -> Parse & Index (byPhone + byName)
        |
        v
Cross-Match & Standardize UAE Phone Numbers (+971 5X Mobile vs. Landline, Confidence = High / Low / No Mobile)
        |
        v
Active & Authentic Filter + Authenticity Score (0-100)
   ├── Rejected (Has Website / Closed / Corporate Chain / Shared Agency Phone / Spam) -> Rejected Tab
   └── Valid Leads -> Serper Decision-Maker Search -> Regex Name Parser -> Final Deduplication -> Target Sheet
```

---

## Key Engineering Highlights
* **Dual-Source Entity Resolution:** Indexes Yellow Pages UAE listings both by normalized phone digits (with and without `971` / `0` prefixes) and cleaned legal-entity business names (stripping `LLC`, `FZE`, `Est`, `Trading`, etc.), upgrading mobile confidence to `High` when both Google Maps and Yellow Pages confirm the same number.
* **Strict No-Website & Anti-Spam Filtering:** Distinguishes real company websites from social/directory pages (`facebook.com`, `instagram.com`, `bayut.com`, `dubizzle.com`, `propertyfinder.ae`, `wa.me`), flags agency numbers shared across 3+ listings, and scores authenticity (0–100) using Yellow Pages presence, review volume, rating, and phone confidence.
* **Rate Limiting & Retry Resilience:** Enforces a 3-second wait between Yellow Pages HTML requests and configures `retryOnFail` + `continueRegularOutput` on external crawlers and Google Sheets appends.

---

## What I Built Myself
* **Complete 18-Node n8n Workflow:** Search planner, Apify + Yellow Pages dual ingestion, rate limiting, branching, and Google Sheets output.
* **Custom JavaScript Processing (9 Code Nodes):** HTML parsing and dual indexing for Yellow Pages UAE, UAE phone standardization (`+971 5X` formatting), cross-source matching, authenticity scoring, decision-maker regex extraction with role fallback, and final 3-key deduplication (phone, cleaned name, Place ID).
* **Third-Party Infrastructure Used:** Apify Google Places API, Yellow Pages UAE, Serper Search API, Google Sheets.

---

## Security & Sanitization Note
The exported JSON has been sanitized: hardcoded Apify API tokens, Google Sheet IDs, webhook IDs, n8n instance IDs, and credential IDs have been replaced with `REPLACE_WITH_*` placeholders.
