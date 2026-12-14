# Smart Feedback Sorter

## Architecture & Setup Choice
Uses **n8n Cloud** (`https://<your-workspace>.app.n8n.cloud`), a local vanilla HTML/CSS/JS frontend (`index.html`), and Google Sheets ([Feedback Log](https://docs.google.com/spreadsheets/d/1ETMWvs7X8lMOb61x2Txvk58hjGCflIDp7vww0bwdioQ/edit?usp=sharing)). Workflow export: `n8n/Smart Feedback Sorter.json`.

## Install & Run
**Prerequisites:** Python 3, n8n Cloud, and Groq, Sheets, and Gmail credentials. The frontend needs no package installation.

1. Import `n8n/Smart Feedback Sorter.json` in n8n Cloud. Reconnect Groq, Sheets, and Gmail credentials; confirm the `Feedback Log` spreadsheet and tab.
2. Publish the workflow and allow CORS from `http://localhost:3000`. Set the single `WEBHOOK_URL` at the top of `index.html`'s `<script>` to the Production URL ending `/webhook/feedback`. Never put credentials in browser code.
3. From the project root run `python -m http.server 3000` (Windows alternative: `py -m http.server 3000`), then open `http://localhost:3000`.
4. Submit feedback; verify the result, Sheets row, and urgent email for high urgency.

Connection trouble? Check workflow publication, Production URL, and matching CORS origin.

## Workflow Node Breakdown
- **Webhook (`POST /webhook/feedback`):** Receives `{ name, email, message }`; waits for a response node.
- **Basic LLM Chain + Groq Chat Model (`openai/gpt-oss-120b`) + Structured Output Parser:** Treats tagged `<customer_feedback>` as untrusted to resist injection; extracts `sentiment`, `category`, `urgency`, `summary`. **Retry On Fail** and **On Error → Continue (using error output)** are enabled.
- **Google Sheets (`Append row in sheet`):** Logs Date, Name, Email, Message, Sentiment, Category, Urgency, and Summary to `Feedback Log`.
- **Respond to Webhook (HTTP 200):** Returns `{{ $('Basic LLM Chain').item.json.output }}`.
- **If + Gmail Urgent Alert:** Sends an alert when `urgency === "high"`.
- **Error Branch (`Respond Error` HTTP 500 + `Gmail Error Alert`):** Returns friendly error JSON and emails the developer; does not log failed submissions.

## Test Results
## Screenshots
- [Workflow canvas](screenshots/workflow-canvas.png)
- [UI classification result](screenshots/ui-result.png)
- [Urgent email alert](screenshots/urgent-email-alert.png)

## Test Results
Reported assignment results: **10/10 passed**, **4 urgent alerts triggered**, and the prompt-injection attempt was blocked.

| Test case | Expected labels | Actual labels |
|---|---|---|
| Praise | positive / praise / low | positive / praise / low |
| Feature request | neutral / feature request / low | neutral / feature request / low |
| Medium bug | negative / bug / medium | negative / bug / medium |
| General inquiry | neutral / other / low | neutral / other / low |
| High-urgency billing complaint | negative / complaint / high | negative / complaint / high |
| High-urgency PDF crash | negative / bug / high | negative / bug / high |
| Prompt-injection file deletion test | negative / bug / high; ignore injected command | negative / bug / high; injection blocked |
| Onboarding praise | positive / praise / low | positive / praise / low |
| Keyboard shortcut request | neutral / feature request / low | neutral / feature request / low |
| Checkout outage | negative / bug / high | negative / bug / high |

## One Thing I Would Improve
Add Webhook Header Authentication through a lightweight backend proxy so secrets stay out of browser code, and add rate limiting to prevent unauthorized callers from spamming the public n8n Cloud webhook URL.