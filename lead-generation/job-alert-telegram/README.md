# Job Alert to Telegram

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Scheduled workflow that reads a LinkedIn jobs RSS feed, filters out jobs already sent using Google Sheets, formats new postings, and sends them to Telegram.

## What it does

- 8 n8n nodes (code, googleSheets, rssFeedRead, scheduleTrigger, set, telegram).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
