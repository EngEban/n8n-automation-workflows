# Market Data Extraction Agent

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Chat agent that fetches a market technical-summary page, converts it to Markdown, and answers questions with an OpenAI model.

## What it does

- 5 n8n nodes: agent, chatTrigger, httpRequest, lmChatOpenAi, markdown.
- Import `workflow.json` into n8n, then add your own credentials — none are included in this export.

## Setup

1. Import `workflow.json` into n8n.
2. Create the credentials the nodes ask for (OpenAI/Groq/Telegram/Google as applicable) in your own n8n instance.
3. Set the variables listed in `.env.example` in your n8n environment if the workflow references them.
4. Replace any `YOUR_...` placeholders (webhook/form paths, chat or folder IDs) with your own values.

## Notes

- Sanitized export: credentials, instance IDs, webhook IDs, and hardcoded keys were removed before publishing.
- External services (OpenAI, Groq, fal.ai, Google, Telegram, etc.) remain the property of their respective owners; usage is subject to their terms and pricing.
