# Test Cases

Nine test cases cover every route of the workflow: the priority and standard branches for both platforms, the incomplete-submission path, the duplicate paths, the invalid-email guard, and recovery from an Airtable error.

Each test is sent from the Hoppscotch collection in `tests/hoppscotch/`. Run the tests in order. Test 07 repeats the lead from test 06 with different formatting, and test 09 is run last, after the fault is introduced.

| No. | Test | Input | Expected route | Expected outcome |
|---|---|---|---|---|
| 01 | Facebook priority lead | Consultation request from Facebook | New lead, priority | One record (Status Contacted), priority email, internal alert, Slack alert |
| 02 | Instagram priority lead | Lowercase consultation request from Instagram | New lead, priority | One record (source Instagram, Status Contacted), priority email, internal alert, Slack alert |
| 03 | Facebook standard lead | Pricing enquiry from Facebook | New lead, standard | One record (Status Auto-Replied), confirmation email, no internal or Slack alert |
| 04 | Instagram standard lead | Product demo request, source in uppercase | New lead, standard | One record (source Instagram, Status Auto-Replied), confirmation email |
| 05 | Incomplete submission | Empty request message | Incomplete submission | No record created, action-needed email to the lead, resubmission alert to the team |
| 06 | Duplicate submission | Repeat of test 01 | Duplicate | Same single record (Status Returning), returning-lead alert, no emails |
| 07 | Duplicate with different formatting | Repeat of test 01 with uppercase email and surrounding spaces | Duplicate | Same single record (Status Returning), returning-lead alert, no emails |
| 08 | Invalid email | Email address that is not valid | Invalid email | No Airtable action, blocked-submission alert to the team |
| 09 | Recovery from an Airtable error | Standard lead, run after a deliberate Airtable fault | Error, retries, saved run, replay | Run saved for replay, then one record created after the fault is corrected |

## Pass criteria

A test passes when:

1. The route in the Make execution history matches the expected route.
2. Every expected output is present in Airtable, Gmail and Slack.
3. No output appears that is not expected for that route.

## Running test 09

Test 09 requires a deliberate fault in the Airtable create step, so it is run separately:

1. Run tests 01 to 08 with all connections correct.
2. Change the table in the Airtable create module to an invalid value, and save.
3. Send test 09 from Hoppscotch. The retries run, and the run is saved in Incomplete Executions.
4. Restore the correct table, save, open the saved run and replay it.
5. Confirm that one record exists for the lead.
