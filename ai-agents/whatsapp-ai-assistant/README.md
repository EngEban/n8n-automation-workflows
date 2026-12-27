# WhatsApp AI Assistant

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Webhook-based WhatsApp assistant that transcribes voice notes, answers with a Groq-powered agent with memory, and replies through an external WhatsApp gateway.

## What it does

- 11 n8n nodes: agent, code, httpRequest, lmChatGroq, memoryBufferWindow, openAi, set, switch, webhook.
- Import `workflow.json` into n8n, then add your own credentials — none are included in this export.

## Setup

1. Import `workflow.json` into n8n.
2. Create the credentials the nodes ask for (OpenAI/Groq/Telegram/Google as applicable) in your own n8n instance.
3. Set the variables listed in `.env.example` in your n8n environment if the workflow references them.
4. Replace any `YOUR_...` placeholders (webhook/form paths, chat or folder IDs) with your own values.

## Notes

- Sanitized export: credentials, instance IDs, webhook IDs, and hardcoded keys were removed before publishing.
- External services (OpenAI, Groq, fal.ai, Google, Telegram, etc.) remain the property of their respective owners; usage is subject to their terms and pricing.
