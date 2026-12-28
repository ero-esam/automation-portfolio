# Placeholders

Replace each placeholder with your own value before running the scenario in Make.

| Placeholder | What to enter | Where it is used |
|---|---|---|
| `<PUT_YOUR_GROQ_API_KEY>` | Your Groq API key (store it as a Make connection, not in the header) | Groq HTTP modules (fallback and update route) |
| `<PUT_YOUR_EMAIL>` | Internal owner or team inbox that receives high-priority alerts | Internal alert email modules |
| `<PUT_YOUR_AIRTABLE_BASE_ID>` | Airtable base ID (starts with `app`) | Airtable search, create, update modules |
| `<PUT_YOUR_AIRTABLE_TABLE_ID>` | Airtable table ID (starts with `tbl`) | Airtable search, create, update modules |
| `<PUT_FIELD_ID_FULL_NAME>` | Field ID of "Full Name" | Airtable mappings |
| `<PUT_FIELD_ID_EMAIL>` | Field ID of "Email" | Airtable mappings |
| `<PUT_FIELD_ID_MESSAGE>` | Field ID of "Message" | Airtable mappings |
| `<PUT_FIELD_ID_BUDGET_RANGE>` | Field ID of "budget range" | Airtable mappings |
| `<PUT_FIELD_ID_DATE_RECEIVED>` | Field ID of "Date Received" | Airtable mappings |
| `<PUT_FIELD_ID_AI_INTENT_SCORE>` | Field ID of "AI Intent score" (single select: High, Medium, Low) | Airtable mappings |
| `<PUT_FIELD_ID_SUMMARY>` | Field ID of "Summary" | Airtable mappings |
| `<PUT_FIELD_ID_STATUS>` | Field ID of "status" | Airtable mappings |
| `<PUT_FIELD_ID_SERVICE_TIER>` | Field ID of "Service Tier" (single select: Premium, Standard) | Airtable mappings |
| `<PUT_FIELD_ID_EXTRA_1>` | Any additional field the blueprint references; check the Airtable modules after import | Airtable mappings |
| `<PUT_YOUR_SLACK_CHANNEL_ID>` | Slack channel ID (for example, the team alerts channel) | Slack modules |
| `<PUT_YOUR_COMPANY_NAME>` | Your company or brand name, used in email signatures | Client and internal email templates |
| `<PUT_YOUR_NAME>` | Your name, used in connection labels | Connection labels only |
| `<PUT_YOUR_WEBHOOK_ID>` | Webhook ID created when you add the Custom webhook in Make | Module 1 (Custom webhook) |
| `<PUT_YOUR_CONNECTION_ID>` | Select your own connection in each module after import | Gemini, Groq, Airtable, Gmail and Slack modules |

## Setup order

1. Import `lead_qualification_blueprint.json` into a new Make scenario.
2. Create the Custom webhook in module 1 and copy its URL.
3. Connect Airtable, Gmail, Slack and Google Gemini. Select your connection in each module (the placeholder connection IDs will be flagged).
4. Create a Groq connection with your API key.
5. Replace the Airtable base and table IDs, then re-map the field IDs in each Airtable module to your fields.
6. Replace the Slack channel ID, the internal email address and the company name.
7. Turn the scenario on and run the test payloads.
