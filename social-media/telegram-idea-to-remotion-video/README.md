# Telegram Idea to Remotion Video

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Turns a Telegram idea message into a structured video script, asks for approval in chat, renders it with a Remotion service, and sends the finished video back.

## What it does

- 16 n8n nodes (chainLlm, httpRequest, if, lmChatOpenAi, outputParserStructured, switch, telegram, telegramTrigger, wait).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.
4. Set the environment variables in `.env.example` (REMOTION_RENDER_BASE_URL) in your n8n environment.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
