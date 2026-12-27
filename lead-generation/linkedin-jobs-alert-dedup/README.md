# LinkedIn Jobs Alert with Sheets Dedup

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Three scheduled LinkedIn job RSS feeds deduplicated against Google Sheets, with new postings formatted and sent to Telegram.

## What it does

- 20 n8n nodes (code, googleSheets, rssFeedRead, scheduleTrigger, set, telegram).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
