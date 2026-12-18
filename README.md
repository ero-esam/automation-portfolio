# 01 · AI Lead Scoring and Routing

Make · Google Gemini · Airtable · Gmail · Slack

**Status:** Tested end to end on sample data. Not yet used with live leads.

## The problem

Not every enquiry deserves the same response. A team that reads every message by hand is slow on the ones that matter and spends time on the ones that don't.

## What it does

An AI model reads each incoming contact-form message, scores the buyer's intent as High, Medium, or Low, and the score decides what happens next.

## How it works

1. **Capture:** a custom webhook receives the contact-form message.
2. **Deduplication:** the Airtable lookup is by email. The new message is compared with the latest one on file. A repeated submission is caught, while a new question from the same person is processed as a new lead.
3. **AI scoring:** Gemini reads the message against a rubric (urgency, budget, timeline) and returns an intent score and a one-sentence summary, in a fixed format.
4. **Routing:** High-intent leads get a personalised HTML reply, an internal alert with the AI summary, and a Slack message. Other leads get a standard reply. Each CRM record ends with a tier and a status.

## Reliability

- Every action step has automatic retries (3 attempts, 1 minute apart).
- Failed runs are stored so they can be replayed.
- The customer reply is sent before internal notifications.

## Tools

- Make (scenario and webhook)
- Google Gemini API (structured output)
- Airtable (CRM table, lookup and update)
- Gmail (customer reply and team alert)
- Slack (team notification)

## Known limitations

- Deduplication compares email, then the latest message. A normalised hash of email and message, which would also catch older repeats, is planned but not yet built.
- The score is not yet restricted to a fixed set of values before routing.
- There is no owner alert when retries are exhausted yet.
- All data used in testing is invented.

## Test results

See [TESTS.md](TESTS.md) and [TEST_RESULTS.md](TEST_RESULTS.md). Evidence screenshots are in [evidence/](evidence/).

## Files

- `scenario-export.json`: the Make blueprint, with secrets removed
- `TESTS.md`: the test cases
- `TEST_RESULTS.md`: what happened when each test ran
- `evidence/`: screenshots from the test runs

Built and tested on invented data only.
