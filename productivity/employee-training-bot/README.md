# Employee Training Bot

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Superchat training bot that cleans incoming employee questions, retrieves training information with OpenAI, and replies in the same conversation.

## What it does

- 5 n8n nodes (openAi, superchat, superchatTrigger, wait).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
