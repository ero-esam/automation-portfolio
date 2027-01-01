# 02 · Social Lead Intake and Routing

Receives social lead form submissions, checks them, removes duplicates and routes each lead to the right response, so consultation requests are answered first and every enquiry is recorded once.

**Status:** tested end to end on invented data. Not yet used with live leads.

| | |
|---|---|
| **Problem** | Social lead forms send enquiries at any hour. Repeat, incomplete and invalid submissions clutter the CRM, and consultation requests wait behind routine enquiries. |
| **Result** | Each submission is validated, matched against existing leads, routed, notified and recorded. Consultation requests trigger an alert in the same run. |
| **Stack** | Make · Airtable · Gmail · Slack · Hoppscotch (testing) |
| **Data** | Invented test data only |

## Architecture

```mermaid
flowchart TD
    A[Webhook: social lead form] --> B{Valid email?}
    B -->|No| C[Slack: blocked submission alert]
    B -->|Yes| D{Request of at least 10 characters?}
    D -->|No| E[Email: resubmission request, Slack: incomplete submission alert]
    D -->|Yes| F[Airtable search by email]
    F -->|Record found| G[Status Returning, Slack: returning lead alert]
    F -->|No record| H[Create record, Status New]
    H --> I{Service interest is a consultation?}
    I -->|Yes| J[Priority email, internal alert, Slack alert, Status Contacted]
    I -->|No| K[Standard confirmation email, Status Auto-Replied]
```

## How it works

- **Capture:** a custom webhook receives each form submission and passes the fields to the scenario.
- **Validation:** the email must match a valid address pattern, and the request must be at least 10 characters. Invalid submissions are blocked and alerted. Incomplete submissions are not recorded, and the lead is asked to resubmit.
- **Deduplication:** the email is normalised (lower case, trimmed) and searched in Airtable. A match updates the existing record to Returning, so a repeat submission never creates a second record.
- **Routing:** new leads with a consultation request take the priority path, which sends a priority email, an internal alert and a Slack alert, and sets the status to Contacted. All other new leads take the standard path, which sends a confirmation email and sets the status to Auto-Replied.
- **Source handling:** any capitalisation of Instagram is stored as Instagram. Every other source is stored as Facebook.

## Reliability

- Airtable and email steps retry automatically: three attempts, one minute apart.
- A run that still fails is saved in Incomplete Executions with its data, and it can be replayed once the cause is fixed.
- The lead's email is sent before the internal notifications.

## Testing

- [TESTS.md](tests/TESTS.md): the nine test cases and their expected outcomes
- [TEST_RESULTS.md](tests/TEST_RESULTS.md): what happened on each run
- [tests/hoppscotch/](tests/hoppscotch/): the Hoppscotch collection used to send the test requests
- [docs/](docs/): a summary and a screenshots document for each test
- [evidence/](evidence/): screenshots and the link to the raw recording

## Full documentation

- [Project documentation (PDF)](overview/social_lead_intake_project_documentation.pdf)
- [Demonstration recording: timestamps (PDF)](evidence/social_lead_intake_video_timestamps.pdf)

![Full workflow](overview/social_lead_intake_workflow_full_scenario.png)

## Limitations

- Deduplication matches on email. A lead who submits with a different email is recorded as a new lead.
- Routing depends on the service interest the form provides.

## Repository contents

| Path | Contents |
|---|---|
| `overview/` | Full project documentation and the workflow screenshot |
| `scenario/scenario-export.json` | Make blueprint, with secrets removed |
| `scenario/social_lead_intake_placeholders.pdf` | The values to replace before importing the scenario |
| `tests/TESTS.md` | Test cases |
| `tests/TEST_RESULTS.md` | Results for each test |
| `tests/hoppscotch/` | Hoppscotch collection with the nine requests |
| `docs/` | Summary and screenshots document for each test |
| `evidence/` | Screenshots, the recording link and the timestamps PDF |

## Reuse

Import the scenario into Make, then replace the placeholders: the Airtable base and table, the Slack channel, the internal owner address, the company name, and the Gmail, Airtable and Slack connections.
