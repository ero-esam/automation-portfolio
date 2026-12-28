# Project Template

Copy this layout for every new project. Each folder has one purpose.

```
projects/NN-project-name/
├── README.md          # Problem, design, results, limitations
├── overview/          # Full project documentation and the workflow screenshot
├── scenario/          # The importable workflow file, with secrets removed
├── tests/             # Test cases and their results
├── docs/              # Summary PDF and screenshots document per test
└── evidence/          # Screenshots, the recording link and the timestamps PDF
```

## Folder guide

- **README.md:** the problem, what the workflow does, the design, the results and the known limitations.
- **overview/:** `Project_Documentation.pdf` for the full project write-up, and `Workflow_FullScenario.png` showing the whole scenario.
- **scenario/:** the sanitized export of the workflow, ready to import. Placeholders replace every key, ID and address.
- **tests/:** `TESTS.md` lists the test cases and expected results. `TEST_RESULTS.md` records what happened on each run.
- **docs/:** one summary PDF and one screenshots document for each test.
- **evidence/:** one folder per test holding its screenshots, plus `video-link.md` with the hosted link to the recording and `Video_Timestamps.pdf` beside it.

## Checklist before publishing a project

- [ ] The README explains the problem, the design and the results
- [ ] The workflow file contains no keys, emails or IDs
- [ ] The overview folder holds the project documentation and the workflow screenshot
- [ ] Every test has a result and a summary
- [ ] The video link works and the recording is unedited
- [ ] Every link in the README points to a file that exists
