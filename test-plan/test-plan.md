# Test Plan — IT Products Marketplace

## 1. Document Information

| Field | Value |
|---|---|
| Project | IT Products Marketplace — QA Testing |
| Document | Test Plan |
| Version | 1.0 |
| Test type | Manual functional and exploratory testing |
| Author | Raniel Schneider |
| Status | Portfolio documentation; environment details pending |

## 2. Objective

Define the scope, approach, resources, and completion criteria for manual testing of the marketplace workflows documented in this repository. The goal is to assess product creation, component handling, input validation, user feedback, and access restrictions, and to record reproducible findings.

## 3. Scope

### In scope

- Product creation form and submission.
- Product name, value, and colour input.
- Component quantity input and component submission.
- Product and component listing behaviour after submission.
- Success and error messages.
- Access to product-management pages after logout.
- Browser Back navigation after logout.
- Exploratory checks around the above workflows.

### Out of scope / not evidenced in this report

- Payment, checkout, order fulfilment, and external integrations.
- Load, stress, and endurance testing with measured results.
- Formal accessibility conformance evaluation.
- Formal visual regression comparison against approved baselines.
- Security penetration testing or a comprehensive authorization assessment.
- Cross-browser/device compatibility matrix.

Visual regression, performance, and accessibility activities were mentioned as having been performed, but test cases, baselines, measurements, and outcomes were not provided. They are therefore not reported as passed or failed here.

## 4. Test Items

The system under test is a web-based IT products marketplace. The specific application URL, build/version, deployment environment, browser version, operating system, and test account details are not recorded in this project documentation.

## 5. Test Approach

Testing is documented from an end-user perspective using manual functional checks and exploratory testing.

1. Review the relevant page and workflow.
2. Prepare valid and invalid input data.
3. Execute the steps in the related test case.
4. Compare actual behaviour with the expected result.
5. Record reproducible deviations as bug reports.
6. Retest related findings where needed to determine whether they share a root cause.

Test cases in `test-cases/test-cases.md` describe intended checks. They must not be interpreted as evidence that every case has been executed or passed.

## 6. Test Data

| Data | Purpose |
|---|---|
| Product name: `Caneta` | Product creation scenario |
| Value: `43` | Product creation scenario |
| Colours: `Preta`, `Azul` | Product creation scenario |
| Quantity: `1 npofinvpf` | Invalid alphanumeric quantity |
| Value: `23`, with name and colours blank | Missing-field validation scenario |

Use fresh, non-sensitive test data for each run. Avoid real personal information or production data.

## 7. Entry Criteria

- The application is reachable.
- The tester can access the relevant product and component workflows.
- A test account is available for authenticated scenarios.
- Test data can be entered without affecting real users or production records.

If any criterion is not met, record the limitation before execution.

## 8. Exit Criteria

Testing for this portfolio scope may be considered documented when:

- All listed test cases have an execution status and evidence reference.
- Each reproducible defect has a corresponding bug report.
- High-impact access-control observations have been retested at the server-response/action level.
- Related findings have been reviewed for duplicate root causes.
- Unexecuted tests and limitations are explicitly identified.

No overall pass rate or release recommendation is provided until execution results are recorded.

## 9. Defect Management

Defects are documented in `bug-reports/` using the following information where available: ID, summary, area, preconditions, reproduction steps, expected result, actual result, provisional severity, priority assessment, evidence status, and retest notes.

Severity and priority values in the current reports are provisional. Confirm them against product requirements, business impact, and reproducibility.

## 10. Risks and Dependencies

- Application availability or changes may affect reproducibility.
- Missing requirements make some expected results assumptions that require confirmation.
- Browser cache may make a protected page appear available after logout without proving that server-side access is permitted.
- BUG-002 and BUG-003 may be related symptoms of one underlying validation/persistence issue.
- BUG-004 and BUG-007 may share an authentication/session-handling root cause.
- Missing screenshots, network captures, and environment details limit independent verification.

## 11. Deliverables

- This test plan.
- Manual test cases in `test-cases/test-cases.md`.
- Individual defect reports in `bug-reports/`.
- Improvement suggestion in `improvement-suggestions/`.
- Summary report: `QA_Test_Report_IT_Products_Marketplace.docx`.

## 12. Approval

This is a portfolio test plan prepared by the author. No product-owner approval or formal requirements baseline is recorded.
