# Automated AI Intake & Triage Workflow

An end-to-end AI automation pipeline built with **n8n**, **Google Gemini API**, **Google Sheets**, and **Gmail** that classifies incoming client and support inquiries into strict JSON, logs 100% of submissions for auditing, and sends instant email alerts only for high-priority issues.

## Live Demo Videos

### 1. High-Priority Path (Form → Gemini → Google Sheets → Gmail Alert)
*Simulates a production checkout `500` error (`Shyam`). Gemini classifies it as `Bug Report` / `High`, logs the row in Google Sheets, routes through the `IF` `true` branch, and sends an instant Gmail alert.*

<!-- DRAG AND DROP "High-priority message workflow.mp4" HERE IN GITHUB'S EDITOR -->

### 2. Low-Priority Path (Form → Gemini → Google Sheets → Silent Stop)
*Simulates a general brochure and office-hours request (`parimal`). Gemini classifies it as `Sales` / `Low`, logs the row in Google Sheets, and routes through the `IF` `false` branch so no alert email is sent.*

<!-- DRAG AND DROP "low priority message workflow.mp4" HERE IN GITHUB'S EDITOR -->

## Architecture Preview

### n8n Workflow Canvas
![n8n Workflow Canvas](workflow-canvas.png)

### Structured Google Sheets Audit Log
![Google Sheets Triage Log](sheet-output.png)

## How It Works

1. **Form Trigger (`On form submission`):** Captures `Sender Name`, `Email`, and raw inquiry `Message`.
2. **AI Triage (`Basic LLM Chain` + `Google Gemini Chat Model`):** Analyzes the incoming message and assigns a `category` (`Bug Report`, `Sales`, `Support`, `Internship`, `Other`), `priority` (`High`, `Medium`, `Low`), and a 1-sentence `summary`.
3. **Schema Enforcement (`Structured Output Parser`):** Forces Gemini to return exact JSON keys (`category`, `priority`, `summary`) so downstream automation nodes never fail on conversational text.
4. **Central Audit Log (`Google Sheets` — `Append row in sheet`):** Writes every inquiry—High, Medium, and Low—into a structured tracker before any filtering occurs.
5. **Conditional Escalation (`IF` + `Gmail`):** Checks whether `priority == "High"`. Urgent items trigger a formatted `[HIGH PRIORITY]` Gmail alert on the `true` branch; non-urgent items terminate silently on the `false` branch to prevent alert fatigue.

## Engineering Highlights

* **Audit trail before filtering:** Logging to Google Sheets happens *before* the `IF` node so low-priority inquiries are still tracked without flooding the inbox.
* **Modular LLM architecture:** Keeping the chat model and structured output parser as separate sub-nodes allows swapping Gemini models (for example, switching to a Flash model to avoid `503` demand spikes) without changing downstream logic.
* **Zero exposed secrets:** API keys and Google OAuth tokens live inside n8n's encrypted credential store and are stripped automatically from the exported workflow JSON.

## Setup & Import

1. Open n8n (Cloud or self-hosted), create a blank workflow, and import `ai-intake-triage-workflow.json` from the top-right menu.
2. Create a Google Sheet with Row 1 headers: `Timestamp`, `Sender Name`, `Email`, `Message`, `Category`, `Priority`, `Summary`.
3. Connect your own **Google Gemini API**, **Google Sheets OAuth2**, and **Gmail OAuth2** credentials in their respective nodes, then select your spreadsheet and alert recipient email.
4. Click **Execute workflow** and test with both urgent and routine messages.
