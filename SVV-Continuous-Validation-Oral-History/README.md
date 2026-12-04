# SVV-Continuous-Validation-Oral-History

Lab: Continuous Validation Evidence in CI Pipelines
Case: Digital Oral History Archive

| | |
|---|---|
| Student | Faizan Ali |
| Roll No. | SP/24/BSSE/053 |
| Course | Software Verification & Validation (SV&V) |
| Teacher | Saleha Yousaf |
| Role | Software Quality Validation Engineer |

## About the system
The Digital Oral History Archive stores interview recordings of retired professionals, historians and community members. Administrators manage publication permissions, and approved interviews are made available to the public.

## Problems reported by the organization
| # | Problem | Covered by criteria |
|---|---------|---------------------|
| P1 | Interviews can be published without the interviewee's permission. | C1 |
| P2 | Private interviews may appear in public search results. | C3, C4 |
| P3 | The system sometimes accepts incomplete interview information. | C2 |
| P4 | Searching a large number of interviews takes too much time. | C5 |
| P5 | Some code changes introduce unexpected software failures. | C6, C7, C8, C9 |

## Files in this repository
| File | Content |
|------|---------|
| README.md | Overview of the lab and the repository |
| Task1_Validation_Criteria.md | Measurable software quality criteria (10 criteria) |
| Task2_Automated_Validation_Checks.md | Automated checks, expected and actual results, Pass/Fail |
| Task3_Continuous_Validation_Evidence.md | Evidence to be generated and kept at every pipeline run |

## How the pieces fit together
1. Task 1 defines what "good quality" means in measurable terms (C1 to C10).
2. Task 2 turns each criterion into an automated check (CHK-01 to CHK-11) that runs in the CI pipeline whenever developers submit a change.
3. Task 3 defines the evidence the pipeline must record and keep for every run, so that the result can be audited later.

## Note on the results
The "Actual result" and "Pass/Fail" values in Task 2 and the sample record in Task 3 are a sample run built from the problems described in the scenario. They are not output from a real pipeline. When the checks are implemented, the pipeline fills these values automatically.
