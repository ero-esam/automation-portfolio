# 01 · AI Lead Scoring and Routing

Scores every inbound enquiry by buyer intent and routes it to the right response, so high-intent buyers are answered first and no lead is left unscored.

**Status:** tested end to end on invented data. Not yet used with live leads.

| | |
|---|---|
| **Problem** | Enquiries arrive in one queue. High-intent buyers wait behind low-intent ones. |
| **Result** | Each enquiry is scored, routed, notified and recorded automatically. High-intent leads receive an alert in the same run. |
| **Stack** | Make · Google Gemini · Groq · Airtable · Gmail · Slack |
| **Data** | Invented test data only |

## Architecture

```mermaid
flowchart TD
    A[Webhook: contact form] --> B[Airtable search by email]
    B -->|No record| C[Gemini scores the lead]
    B -->|Same message as before| D[Mark as Duplicate]
    B -->|New message from known email| E[Groq scores the update]
    C -->|Gemini fails| F[Groq scores the lead]
    C --> G{Score}
    F --> G
    G -->|High| H[Fast-track client email, internal alert, Slack alert]
    G -->|Medium or Low| I[Client confirmation email]
    E --> J[Log update, notify client and Slack]
```

## How it works

- **Capture:** a custom webhook receives each form submission.
- **Deduplication:** Airtable is searched by email. The new message is compared with the latest one on file. An identical message is marked as a duplicate. A different message from the same person is processed as an update.
- **Scoring:** Gemini reads the message and returns two fields: an intent score (High, Medium or Low) and a one-sentence summary. Groq scores the lead when Gemini fails, and it also scores updates.
- **Routing:** High-intent leads receive a fast-track email, an internal alert and a Slack message. Medium and Low leads receive a confirmation email. Every record ends with a service tier and a status.

## Reliability

- Key steps retry automatically: three attempts, one minute apart.
- A run that still fails is saved in Incomplete Executions and can be replayed after the fault is fixed.
- The client email is sent before the internal notifications.

## Testing

- [TESTS.md](tests/TESTS.md): the nine test cases and their expected outcomes
- [TEST_RESULTS.md](tests/TEST_RESULTS.md): what happened on each run
- [docs/](docs/): a summary and a screenshots document for each test
- [evidence/](evidence/): screenshots and the link to the raw recording

## Full documentation

- [Project documentation (PDF)](overview/Project_Documentation.pdf)
- [Demonstration recording: timestamps (PDF)](evidence/Video_Timestamps.pdf)

![Full workflow](overview/Workflow_FullScenario.png)

## Limitations

- Deduplication compares the email, then the latest message. A hash of normalised email and message would also catch older repeats. It is planned but not built.
- The score is not yet checked against a fixed set of values before routing.
- There is no owner alert when retries are exhausted.
- Retry coverage has been confirmed on the main path. Coverage on every module is still to be verified.
- A fault on a downstream write (Gmail, Slack or Airtable create) has not been tested yet.

## Repository contents

| Path | Contents |
|---|---|
| `overview/` | Full project documentation and the workflow screenshot |
| `scenario/scenario-export.json` | Make blueprint, with secrets removed |
| `scenario/placeholders.md` | The values to replace before importing the scenario |
| `tests/TESTS.md` | Test cases |
| `tests/TEST_RESULTS.md` | Results for each test |
| `docs/` | Summary and screenshots document for each test |
| `evidence/` | Screenshots, the recording link and the timestamps PDF |

## Reuse

Import the scenario into Make, then replace the placeholders: the Airtable base and table, the field IDs, the Slack channel, the owner email, the company name, and the Gemini and Groq connections.
