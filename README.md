# IT Products Marketplace — QA Testing

## Project Overview

This repository documents a manual QA assessment of a web-based IT products marketplace. The goal was to evaluate key user flows, identify defects, and communicate findings in a structured way.

## Scope

The assessment focused on:

- Product creation and form validation
- Quantity and input-field validation
- Product listing and detail-page behavior
- User authentication and access control
- UI feedback and error messages

Visual regression, performance, and accessibility checks were also carried out; however, detailed test evidence and measurable results for those activities are not included in this repository yet.

## Key Findings

The assessment documented:

- 7 bug reports covering form validation, inconsistent success/error feedback, product creation, and access-control behavior.
- 1 improvement suggestion related to product-list pagination.

Severity levels are provisional and should be confirmed through further reproduction and impact analysis. Authentication-related findings and potentially related validation defects require additional retesting.

## Repository Structure

```text
.
├── README.md
├── test-plan/
├── test-cases/
├── bug-reports/
├── improvement-suggestions/
└── reports/
```

## Bug Report Format

Each defect should include:

- ID and title
- Environment (when known)
- Preconditions
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority
- Evidence (where available)

## Testing Approach

Testing was performed from an end-user perspective, combining exploratory testing with focused checks of forms, workflows, validation rules, and access restrictions.

Findings are documented as observed behavior. No claim is made that the application was developed by the author or that it represents a production environment.

## Notes and Limitations

- Environment and browser details should be added only when verified.
- Severity assessments are preliminary.
- Related findings should be retested to determine whether they share the same root cause.
- Visual, performance, and accessibility results need supporting evidence before being reported as passed or failed.

## Author

Raniel Schneider
