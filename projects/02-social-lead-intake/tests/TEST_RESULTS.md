# Test Results

Results from the live runs of the scenario. Each row links to the summary and screenshots for that test in `docs/`.

| No. | Test | Route that ran | Outputs confirmed | Result | Evidence |
|---|---|---|---|---|---|
| 01 | Facebook priority lead | New lead, priority | Record created, priority email, internal alert and Slack alert sent | Passed | [docs/FacebookPriority](../docs/FacebookPriority/) |
| 02 | Instagram priority lead | New lead, priority | Record created with source Instagram, priority email, internal alert and Slack alert sent | Passed | [docs/InstagramPriority](../docs/InstagramPriority/) |
| 03 | Facebook standard lead | New lead, standard | Record created, confirmation email sent, no alerts | Passed | [docs/FacebookStandard](../docs/FacebookStandard/) |
| 04 | Instagram standard lead | New lead, standard | Record created with source Instagram, confirmation email sent | Passed | [docs/InstagramStandard](../docs/InstagramStandard/) |
| 05 | Incomplete submission | Incomplete submission | No record created, action-needed email and resubmission alert sent | Passed | [docs/MissingFields](../docs/MissingFields/) |
| 06 | Duplicate submission | Duplicate | Existing record set to Returning, returning-lead alert sent, no emails | Passed | [docs/Duplicate](../docs/Duplicate/) |
| 07 | Duplicate with different formatting | Duplicate | Existing record matched after normalisation, no new record | Passed | [docs/DuplicateNormalised](../docs/DuplicateNormalised/) |
| 08 | Invalid email | Invalid email | Submission blocked, blocked-submission alert sent, no record | Passed | [docs/InvalidEmail](../docs/InvalidEmail/) |
| 09 | Recovery from an Airtable error | Saved run, replayed | Run saved after retries, replay created one record | Passed | [docs/Recovery](../docs/Recovery/) |

## Notes

- Test 09 is run after the other eight tests, with a deliberate fault introduced for that test only.
- Test 06 and test 07 leave the lead in the same single record. Only the status changes.
