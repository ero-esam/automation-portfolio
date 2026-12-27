# Test Cases

Nine test cases cover every route and both AI paths. Each one is run through the live scenario, from the request to the Airtable row and the outputs.

Run them in order. Test 07 repeats test 04, and test 08 updates the same lead.

| No. | Test | Input | Expected route | Expected outputs |
|---|---|---|---|---|
| 01 | New lead, Premium (Gemini) | Urgent data migration before Friday, budget $6,000, range $5k+ | New Lead, Gemini High | Fast-track client email, internal alert, Slack alert, row Premium |
| 02 | New lead, Standard Medium (Gemini) | Interest in weekly reporting over the next month or two, range $1k-$3k | New Lead, Gemini Medium | Confirmation email, row Standard |
| 03 | New lead, Standard Low (Gemini) | Request for a brochure, budget Unsure | New Lead, Gemini Low | Confirmation email, row Standard |
| 04 | Fallback, Premium (Groq) | Urgent CRM automation this week, budget $4,000, range $3k-$5k | Gemini fails, Groq High | Fast-track client email, internal alert, Slack alert, row Premium |
| 05 | Fallback, Standard Medium (Groq) | Interest in lead routing next quarter, range $1k-$3k | Gemini fails, Groq Medium | Confirmation email, row Standard |
| 06 | Fallback, Standard Low (Groq) | General question about the business, budget Unknown | Gemini fails, Groq Low | Confirmation email, row Standard |
| 07 | Duplicate | Same email and same message as test 04 | Duplicate | Existing row set to Duplicate, no emails |
| 08 | Update | Same email as test 04, new message, budget $5k+ | Update, Groq | Update confirmation email, Slack update, new row with status Update |
| 09 | Failure recovery | Invalid search formula, then fixed and replayed | Retry, then replay | Run held as incomplete, replay succeeds |

## How to force each path

**Fallback (tests 04 to 06):** before sending these requests, make the Gemini module fail. Use an invalid model name or disconnect the Gemini connection. Restore it afterwards.

**Recovery (test 09):** change the search formula in module 5 to an invalid field name. Send the request, let the retries finish, restore the formula, then replay the incomplete execution from Make.

## Pass criteria

A test passes when:

1. The route shown in Make's execution history matches the expected route.
2. Every expected output is present in Gmail, Slack and Airtable.

## Not yet covered

- A fault on a downstream write (Gmail, Slack or Airtable create), to test modules 4, 9 to 11, 16 to 18 and the handlers 21 to 27.
- The Airtable table after a replay, to confirm there are no duplicate rows.
