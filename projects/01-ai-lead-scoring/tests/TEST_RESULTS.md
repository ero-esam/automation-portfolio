# Test Results

Results from the live runs of the scenario. Each row links to the summary and screenshots for that test in `docs/`.

| No. | Test | Route that ran | AI result | Outputs confirmed | Result | Evidence |
|---|---|---|---|---|---|---|
| 01 | New lead, Premium | New Lead, Gemini success | High | Fast-track client email, internal alert, Slack alert, row Premium | Passed | [docs/GeminiPremium](../docs/GeminiPremium/) |
| 02 | New lead, Standard Medium | New Lead, Gemini success | Medium | Confirmation email, row Standard | Passed | [docs/GeminiStandardMedium](../docs/GeminiStandardMedium/) |
| 03 | New lead, Standard Low | New Lead, Gemini success | Low | Confirmation email, row Standard | Passed | [docs/GeminiStandardLow](../docs/GeminiStandardLow/) |
| 04 | Fallback, Premium | New Lead, Gemini failed (RateLimitError), Groq fallback | High | Fast-track client email, internal alert, Slack alert, row Premium | Passed | [docs/GroqPremium](../docs/GroqPremium/) |
| 05 | Fallback, Standard Medium | New Lead, Gemini failed (ConnectionError 503), Groq fallback | Medium | Confirmation email, row Standard | Passed | [docs/GroqStandardMedium](../docs/GroqStandardMedium/) |
| 06 | Fallback, Standard Low | New Lead, Gemini failed (RateLimitError), Groq fallback | Low | Confirmation email, row Standard | Passed | [docs/GroqStandardLow](../docs/GroqStandardLow/) |
| 07 | Duplicate | Duplicate route | None | Existing row set to Duplicate, no emails | Passed | [docs/Duplicate](../docs/Duplicate/) |
| 08 | Update | Update route, Groq | Medium | Update confirmation email, Slack update, new row with status Update | Passed | [docs/Update](../docs/Update/) |
| 09 | Failure recovery | Retry handler on module 5, then replay | Not applicable | Run held as incomplete, replay succeeded (8 credits) | Passed for the search-step fault | [docs/Recovery](../docs/Recovery/) |

## Notes

- Tests 01 to 06 ran through the live scenario with the routes and AI results shown above. Each summary lists the modules that ran.
- Test 09 checks the recovery path only. A fault on a downstream write has not been tested yet.
- Test 07 repeated the message from test 04. Test 08 used the same email with a new message.
