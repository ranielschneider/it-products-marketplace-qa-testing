# IT Products Marketplace — QA Testing

## Project Overview

This repository documents a manual QA assessment of a web-based IT products marketplace. The goal was to evaluate key user flows, identify defects, and communicate findings in a structured way.

## Scope

The assessment focused on:

- Product creation and form validation
- Quantity and input-field validation
- Product listing and detail-page behaviour
- User authentication and access control
- UI feedback and error messages

Visual regression, performance, and accessibility checks were also carried out; however, detailed test evidence and measurable results for those activities are not included in this repository yet.

## Key Findings

- 7 bug reports covering form validation, inconsistent success/error feedback, product creation, and access-control behaviour.
- 1 improvement suggestion related to product-list pagination.

Severity levels are provisional and should be confirmed through further reproduction and impact analysis. Authentication-related findings and potentially related validation defects require additional retesting.

## Repository Structure

```text
.
├── README.md
├── QA_Test_Report_IT_Products_Marketplace.docx
├── test-plan/
│   └── test-plan.md
├── test-cases/
│   └── test-cases.md
├── api-testing/
│   ├── api-test-plan.md
│   └── api-test-cases.md
├── postman/
│   └── marketplace-api-starter.postman_collection.json
├── bug-reports/
│   ├── BUG-001.md
│   ├── BUG-002.md
│   ├── BUG-003.md
│   ├── BUG-004.md
│   ├── BUG-005.md
│   ├── BUG-006.md
│   └── BUG-007.md
└── improvement-suggestions/
    └── MEL-001.md
```

## Test Documentation

- [Test Plan](test-plan/test-plan.md)
- [Test Cases](test-cases/test-cases.md)

The test cases are specifications and remain marked **Not Run** until execution results and evidence are recorded.

## API Testing

- [API Test Plan](api-testing/api-test-plan.md)
- [API Test Cases](api-testing/api-test-cases.md)
- [Postman Starter Collection](postman/marketplace-api-starter.postman_collection.json)

The Postman collection is a configurable starter template. Confirm the API contract and replace endpoint placeholders before execution; expected status codes are not assumed.

## Bug Report Format

Each defect report includes:

- ID and title
- Area and preconditions
- Steps to reproduce
- Expected result
- Actual result
- Provisional severity and priority
- Evidence status and retest notes

## Testing Approach

Testing was performed from an end-user perspective, combining exploratory testing with focused checks of forms, workflows, validation rules, and access restrictions.

Findings are documented as observed behaviour. No claim is made that the application was developed by the author or that it represents a production environment.

## Notes and Limitations

- Environment and browser details should be added only when verified.
- Severity assessments are preliminary.
- Related findings should be retested to determine whether they share the same root cause.
- Visual, performance, and accessibility results need supporting evidence before being reported as passed or failed.
- Screenshots and request/response evidence have not yet been added.

## Author

Raniel Schneider
