# InboxPilot AI 🚀

<p align="center">
  <img src="assets/readme_assets/header.svg" alt="InboxPilot AI" width="100%" />
</p>

<p align="center">
  <a href="https://developers.google.com/apps-script"><img src="https://img.shields.io/badge/Google%20Apps%20Script-V8-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Apps Script"></a>
  <a href="https://developers.google.com/gmail/api"><img src="https://img.shields.io/badge/Gmail%20API-Read--Only-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail API"></a>
  <a href="https://ai.google.dev"><img src="https://img.shields.io/badge/Gemini%20API-Developer-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini API"></a>
  <a href="https://core.telegram.org/bots/api"><img src="https://img.shields.io/badge/Telegram%20Bot%20API-0088CC?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot API"></a>
  <a href="https://www.google.com/sheets/about/"><img src="https://img.shields.io/badge/Google%20Sheets-Database-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge" alt="License"></a>
  <a href="https://github.com/abhiram-tekulapalli/InboxPilot-AI/actions"><img src="https://img.shields.io/badge/Cost-Free%20Tier-brightgreen?style=for-the-badge" alt="Free Tier"></a>
</p>

---

## 🎯 Overview

**InboxPilot AI** is a serverless, 100% free-tier autonomous email intelligence agent built on **Google Apps Script (V8)**, **Gmail API (Read-Only)**, **Google Gemini API**, **Google Sheets**, and the **Telegram Bot API**.

Designed for university students and developers receiving high volumes of daily emails, InboxPilot AI continuously monitors your Gmail inbox every 5 minutes in the background — without requiring your laptop to stay on or paying for external cloud servers.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🔒 **Strict Read-Only Gmail Security** | `gmail.readonly` for Google mail — uses Gmail History API for fast incremental sync of `INBOX` and `SPAM` without ever modifying, deleting, archiving, or marking emails as read. The script also holds `spreadsheets`, `script.external_request` and `script.scriptapp`; see the security section |
| 🧠 **Dual AI Classification Engine** | **4 Priority Levels**: `CRITICAL`, `HIGH`, `NORMAL`, `LOW` (anti-hype guards prevent marketing "URGENT SALE" from being marked critical) • **15 Subject Categories**: University/Academics, Placement/Recruitment, GitHub/Dev Tools, Finance/Banking, Bills/Payments, Government/Official, Personal Communication, Security Notifications, Shopping/Orders, Travel/Bookings, Newsletters, Promotions, Social/Events, Spam/Phishing, Other |
| 🕵️ **Sender Intelligence & Anti-Spoofing** | 8 sender groups, lifetime frequency tracking in **Sender Directory**, manual overrides in **Sender Rules** (exact email > domain rules), display-name spoofing detection |
| ✅ **Action Required & Deadline Extraction** | `Asia/Kolkata` timezone — identifies actionable tasks (`PENDING`/`COMPLETED`/`DISMISSED`), extracts explicit/relative deadlines to ISO-8601, flags ambiguous deadlines |
| 🚨 **Immediate Critical Telegram Alerts** | Instant mobile alerts within 5 minutes for `CRITICAL` emails (exam registration closing, interview within 24h), clickable **View in Gmail** link |
| 📊 **8:30 PM IST Daily Telegram Digest** | 7-section mobile-friendly report: Overall Stats, Category Breakdown, Sender-Group Breakdown, Critical/High Emails, Today's Action Items, Outstanding/Overdue Actions, AI Executive Overview — auto-splits long digests |
| 🛡️ **Fault-Tolerant Durable Queue** | Enqueues message IDs in Google Sheets *before* calling Gemini, `LockService` prevents overlapping runs, bypasses AI for Gmail Spam-labelled messages, gracefully defers on `HTTP 429` |

---

## 🏗️ System Architecture

```text
Gmail Inbox & Spam (Read-Only OAuth)
        │
        ▼
Scheduled 5-Minute Polling (Apps Script Time-Driven Trigger + LockService)
        │
        ▼
Incremental Gmail History API Sync (Auto-Recovery on HTTP 404 Expired Cursor)
        │
        ▼
Durable Queue & Message ID Deduplication (Google Sheets "Emails" Tab)
        │
        ├──► [Gmail SPAM Label?] ──► Fast-Path Spam Classification (Zero AI Quota Used)
        │
        ▼
Untrusted Email Sanitization (HTML Strip, Attachment Ignore, 12k Char Cap)
        │
        ▼
Gemini Structured JSON Engine + Sender Rules Precedence + Spoofing Guard
        │
        ▼
Google Sheets Database (6 Tabs: Dashboard, Emails, Sender Directory, Sender Rules, Daily Reports, Logs)
        │
        ├──► CRITICAL Priority Email ──► Immediate Telegram Alert (with Retry Queue)
        │
        └──► Daily @ 20:30 IST ────────► 7-Section Daily Telegram Digest (Multi-Part Splitting)
```

---

## 📂 Repository Structure

| # | File | Description |
|---|------|-------------|
| 1 | `appsscript.json` | Project manifest (`Asia/Kolkata` timezone, V8 runtime, Advanced Gmail Service v1; Gmail access is read-only, plus Sheets, external-request and trigger scopes) |
| 2 | `Config.gs` | Configuration keys, defaults, 15 categories, 8 sender groups, `validateConfiguration()` |
| 3 | `Utils.gs` | Timezone formatting, Base64URL decoding, HTML-to-text stripper, RFC 2822 sender parser, Telegram HTML escaper |
| 4 | `GmailService.gs` | Read-only Gmail API wrapper (`Users.getProfile`, `History.list`, `Messages.list`, `Messages.get`, MIME parser) |
| 5 | `SenderIntelligence.gs` | 8-group sender classifier, exact-email-over-domain rule precedence, display-name spoofing detector |
| 6 | `ActionService.gs` | Action status normalization (`PENDING`/`COMPLETED`/`DISMISSED`) and `Asia/Kolkata` deadline parser |
| 7 | `GeminiService.gs` | Gemini REST API client (`UrlFetchApp`), structured JSON schema, prompt-injection defense, daily overview generator |
| 8 | `ClassificationService.gs` | End-to-end priority/category validator, Gmail Spam fast-path, sender rule merger |
| 9 | `SheetsService.gs` | Auto-initialization, conditional formatting, dropdowns, batch I/O across all 6 tabs |
| 10 | `TelegramService.gs` | Telegram Bot API client, auto Chat ID discovery (`getUpdates`), critical alerts, multi-part message splitter |
| 11 | `DigestService.gs` | Daily 8:30 PM IST digest compiler (Sections A–G) and overdue pending action highlighter |
| 12 | `SyncService.gs` | Durable queue synchronization, bounded batch processor, `HTTP 429` deferral, critical alert retry queue |
| 13 | `Scheduler.gs` | Idempotent 5-minute trigger installer (`setupScheduledTriggersIdempotent()`) and status inspector |
| 14 | `Main.gs` | `onOpen()` custom menu (`InboxPilot AI`), `runScheduledAgentCycle()`, interactive handlers |
| 15 | `Tests.gs` | Automated 12-point verification suite + 8 realistic student email scenarios with `DRY_RUN` protection |

---

## 🛠️ Setup & Deployment

> **Detailed Step-by-Step Guide:** See [**SETUP.md**](./SETUP.md) for the full beginner-friendly walkthrough.

### Quick Start

1. **Create a Google Sheet** — [sheets.new](https://sheets.new) named **InboxPilot AI Database**, copy `SPREADSHEET_ID` from URL
2. **Create Bound Apps Script Project** — In Sheet: **Extensions → Apps Script** → **Project Settings (⚙️)** → check **Show "appsscript.json" manifest file** → copy all 14 `.gs` files + `appsscript.json`
3. **Enable Advanced Gmail Service** — Services **+** → **Gmail API (v1)** with identifier `Gmail` → **Add**
4. **Configure Script Properties** (Project Settings → Script Properties):

| Property | Value |
|----------|-------|
| `GEMINI_API_KEY` | From [Google AI Studio](https://aistudio.google.com/apikey) (free tier) |
| `GEMINI_MODEL` | `gemini-4-hydrogen` / `gemini-3.1-flash-lite` / `gemini-2.5-flash` |
| `TELEGRAM_BOT_TOKEN` | From `@BotFather` |
| `TELEGRAM_CHAT_ID` | Your numeric Telegram Chat ID |
| `SPREADSHEET_ID` | Your Google Sheet ID |
| `DIGEST_TIME` | `20:30` |
| `TIMEZONE` | `Asia/Kolkata` |
| `MAX_EMAILS_PER_EXECUTION` | `15` |
| `MAX_BODY_CHARACTERS` | `12000` |
| `DRY_RUN` | `false` |

5. **Initialize & Authorize** — Select `Main.gs` → `setupAndInitializeAgent` → **Run** → Approve read-only OAuth → auto-creates 6 sheets + installs 5-minute trigger!

---

## 📊 Google Sheets Management Interface

Reload your Sheet to access the custom **InboxPilot AI** menu:

| Menu Item | Action |
|-----------|--------|
| **1. Setup / Initialize** | Initializes all 6 tabs, ensures 5-minute trigger is active |
| **2. Run Agent Now** | Immediate sync & classification cycle |
| **3. Send Test Telegram Message** | Sends test ping to your Telegram chat |
| **4. Generate Test Daily Digest** | Compiles & delivers 7-section Daily Digest immediately |
| **5. Check Configuration** | Validates all Script Properties without exposing secrets |
| **6. Retry Failed Tasks** | Re-processes queued/rate-limited emails or unsent alerts |
| **7. View Execution Status** | Trigger status, Gmail History cursor, last sync timestamps |

---

## 🛡️ Security & Privacy

- **Least-Privilege OAuth**: `gmail.readonly`, plus `spreadsheets` (the Sheets database), `script.external_request` (Gemini and Telegram only) and `script.scriptapp` (trigger management). Gmail access is read-only; the script never modifies, deletes, archives or marks mail as read.
- **Zero Hardcoded Secrets**: All API keys/tokens in Apps Script `PropertiesService`
- **Prompt Injection Defense**: Email content wrapped in explicit untrusted delimiters, HTML/scripts stripped before classification
- **No Attachment Execution**: V1 strictly ignores email attachments during MIME traversal

---

## 📄 License

Released under the **Apache-2.0 License** — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <img src="assets/readme_assets/footer.svg" alt="Footer" width="100%" />
</p>