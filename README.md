# n8n Support Email Triage (Lite)

A free n8n workflow that reads incoming support emails, asks an LLM to classify each one, and logs the result to Google Sheets. It never replies to anyone; it only sorts and records.

## What it does

1. **Trigger:** a new Gmail message, or a POST to the Webhook node (handy for testing or for helpdesk/form input).
2. **Normalize:** pulls sender, subject and body into one consistent shape.
3. **Classify:** sends the ticket to OpenAI and asks for strict JSON: category, urgency (P1 to P4), sentiment, language and a one-line summary. The expected shape is in `prompts/output-schema.json`.
4. **Parse:** strips markdown fences, validates the JSON, and falls back to a "needs human review" row if the model returns something unusable.
5. **Log:** appends one row per ticket to a Google Sheet.

## Setup

1. In n8n, go to **Workflows > Import from File** and pick `workflow-lite.json`.
2. Add credentials: OpenAI API key, Gmail (OAuth), Google Sheets (OAuth). The file only contains placeholders, no keys.
3. Create a Google Sheet with a tab named `Tickets` whose first row has these headers: `ticket_id, received_at, source, sender_name, sender_email, subject, category, urgency, sentiment, language, summary, status`. Paste the sheet's ID into the Sheets node where it says `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID`.
4. Test before going live: POST a few tickets from `sample-tickets/sample-tickets.json` to the Webhook URL and check the Sheet.
5. Activate the workflow.

## Sample data

`sample-tickets/` has 24 fictional tickets (12 English, 12 Brazilian Portuguese) spread across P1 to P4, in JSON and CSV.

## Cost

With a small current OpenAI model, a typical ticket (around 900 input and 350 output tokens) costs a fraction of a cent. Check your provider's pricing and set a spending limit while testing.

## Notes

- Email content is sent to the LLM provider you connect. Check your privacy obligations before using it on real customer data.
- AI can misclassify. Treat the urgency as a suggestion and keep a person in the loop.

## License

MIT. See `LICENSE`.
