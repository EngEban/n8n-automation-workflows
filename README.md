# n8n Automation Workflows

Automation workflows by **Eban Tbail** ([@EngEban](https://github.com/EngEban)) — Software & AI Engineer building AI-powered automation with n8n, LLMs, and APIs.

## Workflows (27)

| Workflow | What it does | Nodes |
|---|---|---|
| [AI Multi-Agent Council](ai-agents/ai-multi-agent-council/) | Multi-agent council: an investigator gathers facts, then analyst, risk, and devil's-advocate agents (different models) debate before a chairman agent issues the final report. | 18 |
| [Redis Telegram AI Agent](ai-agents/redis-telegram-ai-agent/) | Telegram AI assistant that buffers and merges rapid-fire messages in Redis before answering with an OpenAI agent, so multi-part questions get one coherent reply. | 14 |
| [Telegram Voice Assistant](ai-agents/telegram-voice-assistant/) | Telegram assistant that transcribes voice notes, answers with an AI agent, and can reply with generated audio. | 11 |
| [Three AI Nodes Lab](ai-agents/three-ai-nodes-lab/) | Synthetic request lab demonstrating three n8n AI nodes side by side: information extraction, sentiment analysis, and text classification. | 8 |
| [VEO3 Video Generator by fal.ai](ai-agents/veo3-video-generator/) | Form + AI agent that writes a detailed VEO3 prompt, generates an 8s 16:9 video via fal.ai, polls status, downloads the MP4, and saves it to Google Drive. | 14 |
| [WhatsApp AI Assistant](ai-agents/whatsapp-ai-assistant/) | Webhook-based WhatsApp assistant that transcribes voice notes, answers with a Groq-powered agent with memory, and replies through an external WhatsApp gateway. | 11 |
| [Customer Voice Feedback (صوت العميل)](crm/customer-voice-feedback/) | Arabic customer-feedback form workflow: an AI agent analyzes each rating, saves it to Google Sheets, and sends a WhatsApp notification via Evolution API. | 6 |
| [Optics Data Telegram Assistant](crm/optics-data-telegram-assistant/) | Telegram AI assistant for an optics store that verifies customers and fetches their data from the store API before answering. | 7 |
| [Telegram Shipment Tracking Assistant](crm/telegram-shipment-tracking/) | Telegram AI agent that answers shipment-tracking questions by calling a tracking API tool and replying in chat. | 7 |
| [WhatsApp Shipment Tracking Assistant](crm/whatsapp-shipment-tracking/) | Webhook-driven WhatsApp assistant (Evolution API) that identifies the customer, checks shipment status via a tracking API, and replies on WhatsApp. | 6 |
| [Market Data Extraction Agent](data-pipelines/market-data-extraction-agent/) | Chat agent that fetches a market technical-summary page, converts it to Markdown, and answers questions with an OpenAI model. | 5 |
| [PostgreSQL SQL Analysis Agent](data-pipelines/postgres-sql-analysis-agent/) | Chat agent that answers data questions by generating and running SQL against PostgreSQL through a database tool, with conversation memory. | 6 |
| [Synthetic Invoice Field Extraction](data-pipelines/synthetic-invoice-field-extraction/) | Extracts structured fields from synthetic invoice text with an LLM chain and structured output parser. | 5 |
| [WooCommerce AI Store Assistant](e-commerce/woocommerce-ai-store-assistant/) | Chat agent for an online store that looks up WooCommerce products, creates orders, and can delete orders through tool calls, with conversation memory. | 7 |
| [Job Alert to Telegram](lead-generation/job-alert-telegram/) | Scheduled workflow that reads a LinkedIn jobs RSS feed, filters out jobs already sent using Google Sheets, formats new postings, and sends them to Telegram. | 8 |
| [LinkedIn Jobs Alert with Sheets Dedup](lead-generation/linkedin-jobs-alert-dedup/) | Three scheduled LinkedIn job RSS feeds deduplicated against Google Sheets, with new postings formatted and sent to Telegram. | 20 |
| [AI Interview Analysis](productivity/ai-interview-analysis/) | Receives completed AI-interview webhooks, analyzes answers with OpenAI, and logs structured results to Google Sheets. | 9 |
| [AI Interview Setup](productivity/ai-interview-setup/) | One-click setup that creates a Beyond Presence AI interview avatar from a job description and saves the agent details to Google Sheets. | 10 |
| [Calendar Free-Busy Check](productivity/calendar-free-busy-check/) | Read-only sub-workflow that validates a time window and checks Google Calendar free/busy availability. | 4 |
| [Employee Training Bot](productivity/employee-training-bot/) | Superchat training bot that cleans incoming employee questions, retrieves training information with OpenAI, and replies in the same conversation. | 5 |
| [Leave Request Routing Demo](productivity/leave-request-routing-demo/) | Demo form workflow that validates leave requests and routes them for human review. | 2 |
| [Report Type Routing Preview](productivity/report-type-routing/) | Validates incoming report requests and routes them by type (sales, project, unsupported) with preview outputs. Demo data only. | 7 |
| [Subscription Renewal Review](productivity/subscription-renewal-review/) | Reviews sample subscriptions and flags which are due for renewal. Demo data only. | 3 |
| [Workshop ICS Generator](productivity/workshop-ics-generator/) | Builds a downloadable .ics calendar file with explicit UTC conversion for a workshop. | 3 |
| [AI Social Media Content Factory](social-media/ai-social-media-content-factory/) | Form-driven workflow that researches a topic, writes social content, generates an image, uploads it, and sends results to Telegram. | 12 |
| [Hacker News to Arabic Content Ideas](social-media/hacker-news-arabic-content-ideas/) | Fetches Hacker News trends and turns them into Arabic content ideas with OpenAI. | 4 |
| [Telegram Idea to Remotion Video](social-media/telegram-idea-to-remotion-video/) | Turns a Telegram idea message into a structured video script, asks for approval in chat, renders it with a Remotion service, and sends the finished video back. | 16 |

## Categories

`ai-agents/` · `rag/` · `lead-generation/` · `crm/` · `email/` · `social-media/` · `e-commerce/` · `data-pipelines/` · `devops/` · `productivity/`

## How to use

1. Open a workflow folder and read its README.
2. Import `workflow.json` into your n8n instance.
3. Add your own credentials and environment variables (`.env.example` in each folder). No credentials or API keys are included in this repository.
4. Replace `YOUR_...` placeholders with your own IDs, hosts, and paths.

## Security

Every export here was sanitized before publishing: credential references, instance/workflow/webhook IDs, hardcoded Authorization/API keys, personal chat/sheet/feed IDs, private service hosts, and phone numbers were removed or replaced with placeholders/environment variables. If you fork this, keep it that way — never commit real keys. Rotate any key that was ever shared in an unsanitized export.

## License

All rights reserved unless a workflow folder states otherwise. External services and trademarks belong to their respective owners.
