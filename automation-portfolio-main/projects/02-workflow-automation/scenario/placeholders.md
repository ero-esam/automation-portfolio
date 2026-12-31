# Sanitization & Placeholders

All secrets, tokens, webhooks, and personal identifiers are removed before committing `scenario-export.json`:

- API keys / Bearer tokens -> `REDACTED_API_KEY`
- Webhook URLs -> `https://hooks.example.invalid/webhook/workflow-02`
- Recipient emails -> `qa-recipient@example.invalid`
- Workspace / Base / Channel IDs -> `REDACTED_WORKSPACE_ID`
