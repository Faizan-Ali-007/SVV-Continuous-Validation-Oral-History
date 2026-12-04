# Task 2: Automated Validation Checks

Each check runs automatically in the CI pipeline on every code submission. "Actual result" and "Pass/Fail" below are from a sample run based on the problems described in the scenario (not from a real pipeline).

| Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|-------------------|----------------------------|-----------------|---------------|-----------|
| Functional correctness | CHK-01 (C1): Integration test tries to publish 5 interviews with consent "Not granted" or "Missing". | All 5 attempts are rejected with HTTP 403 and the interviews stay unpublished. | 2 of 5 attempts were published. | Fail |
| Functional correctness | CHK-02 (C1): Integration test publishes 1 interview with consent "Granted". | The interview is published and appears in the public list. | The interview was published and appeared in the public list. | Pass |
| Functional correctness | CHK-03 (C2): Test submits 5 records, each missing one mandatory field (title, interviewee name, interview date, recording file, consent status). | All 5 are rejected with HTTP 400 and an error naming the missing field. | 3 of 5 were rejected. Records missing the interview date and the consent status were saved. | Fail |
| Security | CHK-04 (C3): Test runs 20 anonymous search queries on a data set with 50 private and 50 public interviews. | 0 private interviews appear in any result. | Private interviews appeared in the results of 4 queries (3 different private interviews). | Fail |
| Security | CHK-05 (C4): Test calls 6 admin endpoints (create, edit, delete, publish, unpublish, change permission) without logging in. | All 6 return HTTP 401 or 403 and no data changes. | All 6 returned HTTP 401 and no data changed. | Pass |
| Performance | CHK-06 (C5): Load test fills the archive with 10,000 interviews and runs 100 keyword searches. | 95th percentile response time is 2.0 seconds or less. | 95th percentile response time was 6.8 seconds. | Fail |
| Reliability | CHK-07 (C6): Full regression suite (all existing unit and integration tests) runs on the new commit. | 0 failed tests. | 142 tests run: 138 passed, 4 failed (2 in the publish module, 2 in the search module). | Fail |
| Reliability | CHK-08 (C7): Test sends 200 consecutive publish and search requests. | 0 responses with HTTP 5xx. | 0 responses with HTTP 5xx. | Pass |
| Maintainability | CHK-09 (C8): Coverage tool measures line coverage of the unit tests. | Coverage is 80% or more. | Coverage was 74%. | Fail |
| Maintainability | CHK-10 (C9): Static analysis (linter) scans the source code. | 0 critical issues. | 0 critical issues (7 minor warnings). | Pass |
| Usability (where applicable) | CHK-11 (C10): Automated accessibility scan of the public search page. | 0 critical violations. | 0 critical violations. | Pass |

## Result summary (sample run)
| Measure | Value |
|---------|-------|
| Checks run | 11 |
| Passed | 5 (CHK-02, CHK-05, CHK-08, CHK-10, CHK-11) |
| Failed | 6 (CHK-01, CHK-03, CHK-04, CHK-06, CHK-07, CHK-09) |

## Criteria status
A criterion is satisfied only when all its checks pass.

| Criterion | Checks | Status |
|-----------|--------|--------|
| C1 | CHK-01, CHK-02 | Not satisfied |
| C2 | CHK-03 | Not satisfied |
| C3 | CHK-04 | Not satisfied |
| C4 | CHK-05 | Satisfied |
| C5 | CHK-06 | Not satisfied |
| C6 | CHK-07 | Not satisfied |
| C7 | CHK-08 | Satisfied |
| C8 | CHK-09 | Not satisfied |
| C9 | CHK-10 | Satisfied |
| C10 | CHK-11 | Satisfied |

## Pipeline rule
If any check fails, the pipeline status is Failed and the change is not merged until the failure is fixed and the pipeline passes again.
