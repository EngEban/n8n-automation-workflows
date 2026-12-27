# AI Interview Setup

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). One-click setup that creates a Beyond Presence AI interview avatar from a job description and saves the agent details to Google Sheets.

## What it does

- 10 n8n nodes (beyondPresence, code, googleSheets, manualTrigger, set, stickyNote).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
