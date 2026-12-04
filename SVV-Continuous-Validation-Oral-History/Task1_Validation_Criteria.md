# Task 1: Software Quality Validation Criteria

Digital Oral History Archive. Each criterion is measurable: it has a number or a clear yes/no outcome that an automated test can decide.

| Quality attribute | Validation criterion | Expected result |
|-------------------|----------------------|-----------------|
| Functional correctness | C1: An interview can be published only when its consent status is "Granted". Check by trying to publish interviews with consent Granted, Not granted and Missing. | Every publish attempt without granted consent is rejected (0 of N succeed). An interview with granted consent is published and appears in the public list. |
| Functional correctness | C2: Every interview record must contain all mandatory fields (title, interviewee name, interview date, recording file, consent status) before it is saved. | 100% of records with a missing mandatory field are rejected with an error that names the missing field. A complete record is saved. |
| Security | C3: Interviews marked Private must never appear in public search results or public pages. | 0 private interviews appear in the results of any anonymous search query. |
| Security | C4: Admin functions (create, edit, delete, publish, unpublish, change permission) must be refused to users who are not logged in as administrators. | 100% of admin requests from anonymous users return HTTP 401 or 403, and no data changes. |
| Performance | C5: Keyword search over 10,000 stored interviews must return results quickly. | 95th percentile response time is 2.0 seconds or less over 100 test queries. |
| Reliability | C6: A code change must not break existing behaviour (regression). | 100% of the existing automated tests pass (0 failures) on every commit. |
| Reliability | C7: The system must stay stable when publish and search are used repeatedly. | 200 consecutive publish and search requests produce 0 server errors (HTTP 5xx). |
| Maintainability | C8: Automated unit tests must cover enough of the code. | Line coverage is 80% or more. |
| Maintainability | C9: The code must pass static analysis (linting). | 0 critical issues are reported. |
| Usability (where applicable) | C10: The public search page must be usable with assistive tools. | 0 critical violations are reported by an automated accessibility scan. |

## Traceability to the reported problems
| Problem | Criteria |
|---------|----------|
| Published without the interviewee's permission | C1 |
| Private interviews in public search results | C3, C4 |
| Incomplete interview information accepted | C2 |
| Search takes too much time | C5 |
| Code changes cause unexpected failures | C6, C7, C8, C9 |
