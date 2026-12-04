# Task 3: Continuous Validation Evidence

The CI pipeline must generate and keep this evidence on every execution, whether it passes or fails.

## Required evidence
| Evidence required | Information to be recorded |
|-------------------|----------------------------|
| Validation test results | Number of tests passed and failed (total run, passed, failed, skipped) for the validation checks and for the regression suite. |
| Quality check outcomes | Quality criteria satisfied or not satisfied (C1 to C10), each with the checks that decided it. |
| Failed validation conditions | Details of unsuccessful validation checks: check ID, criterion, expected result, actual result, and the log or error message. |
| Software version | Git commit identifier (commit hash), branch name and author of the change. |
| Pipeline execution status | Successful or failed, plus the stage where it stopped, if any. |
| Validation report | Overall validation summary: counts, criteria status, failed conditions and the final decision (merge allowed or blocked). |

## Additional evidence recommended
| Evidence | Information to be recorded |
|----------|----------------------------|
| Pipeline run identifier | Run number, start time, end time and duration. |
| Performance measurements | Search response times (median and 95th percentile) and the number of interviews used in the test. |
| Coverage report | Line coverage percentage and the coverage report file. |
| Static analysis report | Number of critical, major and minor issues. |
| Stored artifacts | Location of the saved report files and logs, and how long they are kept. |

## Sample evidence record (from the sample run in Task 2)
| Field | Value |
|-------|-------|
| Pipeline run | #57 (example) |
| Software version | Commit a3f9c21 (example), branch feature/publish-fix |
| Validation checks run | 11 |
| Validation checks passed | 5 |
| Validation checks failed | 6 |
| Regression suite | 142 run, 138 passed, 4 failed |
| Criteria satisfied | C4, C7, C9, C10 (4 of 10) |
| Criteria not satisfied | C1, C2, C3, C5, C6, C8 (6 of 10) |
| Pipeline execution status | Failed |

### Failed validation conditions (sample)
| Check | Criterion | Expected | Actual |
|-------|-----------|----------|--------|
| CHK-01 | C1 | 5 of 5 publish attempts without consent rejected | 2 published |
| CHK-03 | C2 | 5 of 5 incomplete records rejected | 2 saved (missing interview date, missing consent status) |
| CHK-04 | C3 | 0 private interviews in public results | Private interviews in the results of 4 queries |
| CHK-06 | C5 | 95th percentile of 2.0 seconds or less | 6.8 seconds |
| CHK-07 | C6 | 0 failed tests | 4 failed tests (2 publish, 2 search) |
| CHK-09 | C8 | Coverage 80% or more | 74% |

### Validation report summary (sample)
The change is **blocked from merging**. 6 of 10 quality criteria are not satisfied. The most serious failures are the ones that affect privacy and consent: interviews can be published without permission (CHK-01) and private interviews appear in public search (CHK-04). Search performance is also too slow (6.8 s against a 2.0 s target) and test coverage is below the 80% target. The developer must fix these failures and run the pipeline again.
