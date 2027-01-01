# Test Results

Results from the live runs of the scenario. Each row links to the test summary in `docs/`.

| No. | Test | Route that ran | Outcome | Result | Summary |
|---|---|---|---|---|---|
| 01 | Facebook priority lead | New lead, priority | Record created, priority email, internal alert and Slack alert sent | Passed | [Summary](../docs/FacebookPriority/social_lead_intake_summary_facebook_priority.pdf) |
| 02 | Instagram priority lead | New lead, priority | Record created with source Instagram, priority email, internal alert and Slack alert sent | Passed | [Summary](../docs/InstagramPriority/social_lead_intake_summary_instagram_priority.pdf) |
| 03 | Facebook standard lead | New lead, standard | Record created, confirmation email sent, no alerts | Passed | [Summary](../docs/FacebookStandard/social_lead_intake_summary_facebook_standard.pdf) |
| 04 | Instagram standard lead | New lead, standard | Record created with source Instagram, confirmation email sent | Passed | [Summary](../docs/InstagramStandard/social_lead_intake_summary_instagram_standard.pdf) |
| 05 | Incomplete submission | Incomplete submission | No record created, action-needed email and resubmission alert sent | Passed | [Summary](../docs/MissingFields/social_lead_intake_summary_missing_fields.pdf) |
| 06 | Duplicate submission | Duplicate | Existing record set to Returning, returning-lead alert sent, no emails | Passed | [Summary](../docs/Duplicate/social_lead_intake_summary_duplicate.pdf) |
| 07 | Duplicate with different formatting | Duplicate | Existing record matched after normalisation, no new record | Passed | [Summary](../docs/DuplicateNormalised/social_lead_intake_summary_duplicate_normalised.pdf) |
| 08 | Invalid email | Invalid email | Submission blocked, blocked-submission alert sent, no record | Passed | [Summary](../docs/InvalidEmail/social_lead_intake_summary_invalid_email.pdf) |
| 09 | Recovery from an Airtable error | Saved run, replayed | Run saved after retries, replay created one record | Passed | [Summary](../docs/Recovery/social_lead_intake_summary_recovery.pdf) |

## Notes

- Test 09 is run after the other eight tests, with a deliberate fault introduced for that test only.
- Test 06 and test 07 leave the lead in the same single record. Only the status changes.
