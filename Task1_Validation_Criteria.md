# Task 1: Define Software Quality Validation Criteria

## Introduction
Software quality validation criteria are measurable conditions used to check whether the Digital Oral History Archive meets its expected quality requirements.

The following criteria are selected for the system.

| Quality Attribute | Validation Criterion | Expected Result |
|---|---|---|
| Functional Correctness | Check whether an interview can be published without the interviewee's permission. | The system must not publish an interview without permission. |
| Functional Correctness | Check whether the system accepts incomplete interview information. | The system must reject incomplete interview information. |
| Security | Check whether private interviews appear in public search results. | Private interviews must not appear in public search results. |
| Security | Check whether unauthorized users can change publication permissions. | Only authorized administrators can change publication permissions. |
| Reliability | Perform 100 upload and search operations. | All operations should complete without unexpected errors. |
| Performance | Search 10,000 interview records. | Search results should appear within 2 seconds. |
| Maintainability | Run automated code quality and static analysis checks. | No critical code quality issues should be reported. |
| Usability | Submit an incomplete interview form. | The system should display clear and understandable error messages. |

## Conclusion
These criteria help evaluate the functional correctness, reliability, performance, security, maintainability, and usability of the Digital Oral History Archive.
