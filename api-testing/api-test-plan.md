# API Test Plan — IT Products Marketplace

## 1. Purpose

Define a repeatable approach for validating the marketplace API, focusing on HTTP behaviour, request validation, response structure, data persistence, and consistency between API operations and the user interface.

This document is a portfolio test specification. The exact API contract, endpoint paths, authentication mechanism, and expected status codes have not been supplied in this repository. They must be confirmed from the API documentation (for example, Swagger/OpenAPI) before execution.

## 2. Scope

### In scope
- HTTP methods and endpoint behaviour.
- Status-code validation against the documented contract.
- Request headers and content types.
- JSON request and response structure.
- Required-field and invalid-data validation.
- Duplicate/conflict handling.
- Resource creation and retrieval.
- Data persistence after successful operations.
- Error response consistency.
- Authentication and authorization, where the API requires them.

### Out of scope until requirements are available
- Load, stress, endurance, and capacity testing.
- Security penetration testing.
- Contract compatibility across multiple API versions.
- Third-party integrations and production data.

## 3. Preconditions and Dependencies

- Obtain the API base URL for an authorized test environment.
- Obtain current Swagger/OpenAPI documentation or an equivalent API contract.
- Confirm authentication requirements and obtain a dedicated test account/token if needed.
- Confirm resource schemas, required fields, validation rules, and business constraints.
- Use isolated test data; do not use production credentials or personal data.

## 4. Test Approach

Use Postman to execute positive, negative, boundary, and state-transition scenarios. For each request:

1. Verify the HTTP method and URL against the API contract.
2. Verify required headers and authentication.
3. Send valid or deliberately invalid test data.
4. Assert the exact expected status code from the contract.
5. Validate response headers and JSON schema/fields.
6. Verify data persistence with a subsequent retrieval request when applicable.
7. Record request, response, execution date, environment, and evidence.
8. Link failures to a defect report.

Do not assume that a status code is correct solely because it was returned. Compare it with the API contract and the expected business outcome.

## 5. Scenario Categories

| Category | Examples |
|---|---|
| Positive | Create a valid resource; retrieve an existing resource |
| Negative | Missing required field; invalid data type; malformed JSON |
| Boundary | Minimum/maximum values; empty strings; length limits |
| Conflict | Duplicate resource or conflicting state |
| Persistence | Verify a created/updated resource with a subsequent GET |
| Authorization | Missing, invalid, or insufficient credentials |
| Error handling | Error status and response body are consistent and informative |

## 6. Entry Criteria

- Test environment and base URL are available.
- API contract is available and reviewed.
- Test data and authentication are prepared.
- Relevant endpoints and expected responses are identified.

## 7. Exit Criteria

- Planned cases have execution statuses and evidence.
- Failed cases have reproducible request/response details.
- Defects are logged with expected and actual results.
- Blocked and unexecuted scenarios are identified.
- No pass rate is published without completed execution records.

## 8. Evidence to Retain

For each executed case, retain:
- Test case ID and execution date.
- Environment (without secrets).
- HTTP method and endpoint path (do not publish private hostnames if restricted).
- Sanitized request headers and body.
- Status code, response headers, and response body.
- Postman test results.
- Related defect ID.

Never commit access tokens, passwords, cookies, API keys, private hostnames, or real personal data.

## 9. Known Limitations

This repository currently does not contain the API specification or confirmed endpoint definitions. Therefore, the Postman collection is an importable starter template with configurable variables and must be completed against the actual API contract before it can be executed. The documented HTTP statuses observed in earlier practice are not sufficient to define the expected contract for this project.

## 10. Deliverables

- This API test plan.
- API test cases in `api-testing/api-test-cases.md`.
- Postman starter collection in `postman/marketplace-api-starter.postman_collection.json`.
- Execution evidence and defect reports, to be added after contract-based execution.
