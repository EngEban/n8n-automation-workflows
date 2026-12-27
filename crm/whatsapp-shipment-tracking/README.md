# WhatsApp Shipment Tracking Assistant

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Webhook-driven WhatsApp assistant (Evolution API) that identifies the customer, checks shipment status via a tracking API, and replies on WhatsApp.

## What it does

- 6 n8n nodes (agent, httpRequest, httpRequestTool, lmChatOpenAi, set, webhook).

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials in n8n for the services this workflow uses; no credentials are included here.
3. Replace every `YOUR_...` placeholder (chat/sheet/feed IDs and service hosts) with your own values.
4. Set the environment variables in `.env.example` (COMPANY_API_KEY, EVOLUTION_API_BASE_URL) in your n8n environment.

## Notes

- Sanitized export: credential references, instance/workflow/webhook IDs, personal chat and sheet IDs, private service hosts, and any hardcoded keys were removed or replaced with placeholders/environment variables before publishing.
- External services and trademarks belong to their respective owners.
