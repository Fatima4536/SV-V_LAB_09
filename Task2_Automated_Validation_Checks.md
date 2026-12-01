# Task 2: Develop Automated Validation Checks

## Introduction
Automated validation checks are tests that execute automatically to verify whether the software satisfies the quality criteria defined in Task 1.

The following automated checks are designed for the Digital Oral History Archive.

| Quality Attribute | Automated Validation Check | Expected Result | Actual Result | Pass/Fail |
|---|---|---|---|---|
| Functional Correctness | Execute an automated test to publish an interview without permission. | The system must reject the publication request. | Not Run | Not Run |
| Functional Correctness | Submit an incomplete interview form using an automated test. | The system must reject incomplete information. | Not Run | Not Run |
| Security | Search for a private interview through public search. | The private interview must not appear in the results. | Not Run | Not Run |
| Security | Attempt to change publication permissions using an unauthorized account. | The system must deny unauthorized access. | Not Run | Not Run |
| Reliability | Execute 100 upload and search operations automatically. | All operations should complete without unexpected errors. | Not Run | Not Run |
| Performance | Run a search test on 10,000 interview records. | Search results should appear within 2 seconds. | Not Run | Not Run |
| Maintainability | Execute automated linting and static code analysis. | No critical code quality issues should be reported. | Not Run | Not Run |
| Usability | Submit an incomplete interview form and check its validation message. | The system should display a clear error message. | Not Run | Not Run |

## Conclusion
Automated validation checks help developers identify software defects and verify system quality whenever new code changes are submitted.

**Note:** Actual results are marked as "Not Run" because the application and CI pipeline have not been executed yet. Pass/Fail results will be updated after running the tests.
