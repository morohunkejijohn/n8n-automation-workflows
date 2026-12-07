# 🎯 Automated Lead Generation, Scoring & AI Outreach System (n8n)

An end-to-end **n8n automation pipeline** that discovers local businesses via Google Maps, scrapes their websites in memory-safe batches, checks Google Reviews for missed-call complaints, scores leads (Tier A/B/C), runs AI-grounded research, drafts hyper-personalized cold emails in **English and German**, and manages automated multi-step follow-ups—all logged in Google Sheets.

Built and tested at **~100 leads/day**, achieving a **5–6% reply rate** and booked client calls.

---

## 🏗️ System Architecture (5 Modular Workflows)

```
┌───────────────────────────┐     ┌──────────────────────────────────┐
│ 1. Lead Finder            │────▶│ 2. Scan Website (Sub-workflow)   │
│ (Maps Search + Scoring)   │     │ (Batched HTML, Emails, Signals)  │
└─────────────┬─────────────┘     └──────────────────────────────────┘
              │ Writes scored Tier A/B/C leads
              ▼
       [ Google Sheets ]
              │
              ▼
┌───────────────────────────┐     ┌──────────────────────────────────┐
│ 3. AI Email Writer        │────▶│ 4. Approve All Drafts            │
│ (Groq Research + QA Gate) │     │ (Batch Review & Approval Gate)   │
└─────────────┬─────────────┘     └──────────────────────────────────┘
              │ Emails marked "sent"
              ▼
┌───────────────────────────┐
│ 5. Follow-Up Sender       │
│ (Reply/Bounce Detection)  │
└───────────────────────────┘
```

---

## 📂 Workflows Included

| File | Workflow | What It Does |
| :--- | :--- | :--- |
| [`workflows/01-lead-finder-maps-scraper.json`](workflows/01-lead-finder-maps-scraper.json) | **Lead Finder** | Queries Serper Google Maps across target cities & niches (HVAC, law firms, dental, real estate, solar), filters directories, checks Google Reviews for unanswered-call complaints, computes `need_score` / `timing_score` / `reach_score`, and writes Tier A/B/C leads to Google Sheets. |
| [`workflows/02-scan-website-subworkflow.json`](workflows/02-scan-website-subworkflow.json) | **Scan Website Sub-workflow** | Runs in batches of 10 to prevent n8n OOM crashes. Discovers `About/Team`, `Contact/Impressum`, and `Careers` pages, decodes Cloudflare-obfuscated emails (`data-cfemail`), detects online booking/chat widgets/24-7 claims/open front-desk roles. |
| [`workflows/03-ai-email-writer-draft-mode.json`](workflows/03-ai-email-writer-draft-mode.json) | **AI Email Writer** | Reads unemailed leads, scrapes homepage & about text, extracts quote-verified facts via Groq LLM, drafts a 50–85 word conversational email (English or German), and enforces strict regex QA rules (no spammy words, no hallucinated stats, US/UK spelling alignment). |
| [`workflows/04-approve-all-drafts.json`](workflows/04-approve-all-drafts.json) | **Approve All Drafts** | Human-in-the-loop helper that marks valid `drafted` rows with `approved = yes`. |
| [`workflows/05-follow-up-sender.json`](workflows/05-follow-up-sender.json) | **Follow-Up Sender** | Checks Gmail sent history (`10d`, `10-21d`, `3d`), skips replies and bounces (`mailer-daemon`), and sends up to 2 spaced follow-ups (includes `dry_run` safety toggle). |

---

## 🛠️ Tech Stack

* **Orchestration:** n8n (Code nodes, SplitInBatches, Execute Sub-workflow, Wait, Error Handling)
* **Lead Discovery & Reviews:** Serper API (`google.serper.dev/maps` & `/reviews`)
* **LLM Inference:** Groq API (`openai/gpt-oss-20b` for fact extraction, `openai/gpt-oss-120b` / `llama-3.3-70b-versatile` for drafting)
* **Storage & Tracking:** Google Sheets (`place_id` upsert deduplication)
* **Email Delivery & Threading:** Gmail OAuth2

---

## ⚙️ Setup Instructions

> **Security Note:** All personal email addresses, Google Sheet IDs, and n8n credential IDs have been sanitized with placeholders (`YOUR_GOOGLE_SHEET_ID`, `YOUR_*_CREDENTIAL_ID`).

1. Import [`workflows/02-scan-website-subworkflow.json`](workflows/02-scan-website-subworkflow.json) into n8n first and copy its Workflow ID.
2. Import [`workflows/01-lead-finder-maps-scraper.json`](workflows/01-lead-finder-maps-scraper.json) and link the **Scan Website (batch)** node to your sub-workflow ID.
3. Import workflows `03`, `04`, and `05`.
4. Connect your **Serper Header Auth**, **Groq Bearer Auth**, **Google Sheets OAuth2**, and **Gmail OAuth2** credentials.
5. Configure your target cities, niches, and sender settings in the Code nodes and run in `dry_run: true` mode first to verify outputs.
