# Leave Request Routing Demo

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Demo form workflow that validates leave requests and routes them for human review.

## What it does

- 2 n8n nodes: code, formTrigger.
- Import `workflow.json` into n8n, then add your own credentials — none are included in this export.

## Setup

1. Import `workflow.json` into n8n.
2. Create the credentials the nodes ask for (OpenAI/Groq/Telegram/Google as applicable) in your own n8n instance.
3. Set the variables listed in `.env.example` in your n8n environment if the workflow references them.
4. Replace any `YOUR_...` placeholders (webhook/form paths, chat or folder IDs) with your own values.

## Notes

- Sanitized export: credentials, instance IDs, webhook IDs, and hardcoded keys were removed before publishing.
- External services (OpenAI, Groq, fal.ai, Google, Telegram, etc.) remain the property of their respective owners; usage is subject to their terms and pricing.
