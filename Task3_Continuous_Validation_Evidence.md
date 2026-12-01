# Task 3: Generate Continuous Validation Evidence

## Introduction
Continuous validation evidence is the information recorded and preserved whenever the CI pipeline executes. It helps developers monitor software quality and identify failures.

The following evidence should be generated during every pipeline execution.

| Evidence Required | Information to Be Recorded |
|---|---|
| Validation Test Results | Total number of automated tests passed and failed during pipeline execution. |
| Quality Check Outcomes | Record which quality criteria were satisfied or not satisfied. |
| Failed Validation Conditions | Details of unsuccessful validation checks, error messages, and reasons for failure. |
| Software Version | Git commit identifier (Commit ID) of the tested software version. |
| Pipeline Execution Status | Record whether the CI pipeline execution was successful or failed. |
| Validation Report | Overall validation summary containing test results and quality check outcomes. |

## Conclusion
Continuous validation evidence provides a record of software quality during every CI pipeline execution. It helps developers track failures, identify problems, and improve the overall quality of the software.
