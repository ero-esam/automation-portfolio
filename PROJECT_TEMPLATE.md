# Project Template

Copy this layout for every new project. Each folder has one purpose.

```
projects/NN-project-name/
├── README.md          # Problem, design, results, limitations
├── scenario/          # The importable workflow file, with secrets removed
├── tests/             # Test cases and their results
├── docs/              # Summary PDF and screenshots document per test
└── evidence/          # Screenshots and the link to the raw recording
```

## Folder guide

- **README.md:** the problem, what the workflow does, the design, the results and the known limitations.
- **scenario/:** the sanitized export of the workflow, ready to import. Placeholders replace every key, ID and address.
- **tests/:** `TESTS.md` lists the test cases and expected results. `TEST_RESULTS.md` records what happened on each run.
- **docs/:** one summary PDF and one screenshots document for each test.
- **evidence/:** the screenshots in `evidence/screenshots/`, and `video-link.md` with the hosted link to the recording.

## Checklist before publishing a project

- [ ] The README explains the problem, the design and the results
- [ ] The workflow file contains no keys, emails or IDs
- [ ] Every test has a result and a summary
- [ ] The video link works and the recording is unedited
- [ ] Every link in the README points to a file that exists
