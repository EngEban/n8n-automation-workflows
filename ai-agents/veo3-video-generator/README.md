# VEO3 Video Generator by fal.ai

By **Eban Tbail** ([@EngEban](https://github.com/EngEban)). Form + AI agent that writes a detailed VEO3 prompt, generates an 8s 16:9 video via fal.ai, polls status, downloads the MP4, and saves it to Google Drive.


## What it does

- 14 n8n nodes: form trigger, AI agent (OpenAI GPT-4.1 Mini) with structured output parser, fal.ai queue API create/poll/download, Google Drive save, form completion output.

## Setup

1. Import `workflow.json` into n8n.
2. Add your own OpenAI and Google Drive credentials in n8n.
3. Set `FAL_API_KEY` in your n8n environment (see `.env.example`); the HTTP nodes read it via `$env.FAL_API_KEY`.
4. Replace `YOUR_GOOGLE_DRIVE_FOLDER_ID` with your own Drive folder.

## Notes

- Sanitized export: the original hardcoded fal.ai Authorization header, credential references, Drive folder ID, and instance IDs were removed before publishing. Rotate any key that was ever shared in an unsanitized export.
- fal.ai, Google VEO3, OpenAI, and Google Drive remain the property of their respective owners.
