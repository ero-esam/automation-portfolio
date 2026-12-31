# Test Cases

| ID | Case Folder | Input Condition | Expected Outcome |
| --- | --- | --- | --- |
| TC-01 | `HappyPath` | Valid new record payload | Record stored, downstream action succeeds, run marked `Success` |
| TC-02 | `Duplicate` | Identical payload sent a second time | Existing record matched, duplicate write prevented |
| TC-03 | `Recovery` | Malformed payload or upstream 422/500 | Error logged, incomplete execution inspected, replay succeeds |
