# Synthetic Invoice Field Extraction

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Extracts structured fields from synthetic invoice text with an LLM chain and structured output parser.

## What it does

- 5 n8n nodes: chainLlm, code, lmChatOpenAi, manualTrigger, outputParserStructured.
- Import `workflow.json` into n8n, then add your own credentials — none are included in this export.

## Setup

1. Import `workflow.json` into n8n.
2. Create the credentials the nodes ask for (OpenAI/Groq/Telegram/Google as applicable) in your own n8n instance.
3. Set the variables listed in `.env.example` in your n8n environment if the workflow references them.
4. Replace any `YOUR_...` placeholders (webhook/form paths, chat or folder IDs) with your own values.

## Notes

- Sanitized export: credentials, instance IDs, webhook IDs, and hardcoded keys were removed before publishing.
- External services (OpenAI, Groq, fal.ai, Google, Telegram, etc.) remain the property of their respective owners; usage is subject to their terms and pricing.
