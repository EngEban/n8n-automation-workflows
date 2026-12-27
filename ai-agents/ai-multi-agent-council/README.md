# AI Multi-Agent Council

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Multi-agent council: an investigator gathers facts, then analyst, risk, and devil's-advocate agents (different models) debate before a chairman agent issues the final report.

## What it does

- 18 n8n nodes (agent, chatTrigger, code, if, lmChatDeepSeek, lmChatOpenAi, lmChatOpenRouter, memoryBufferWindow, merge).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
