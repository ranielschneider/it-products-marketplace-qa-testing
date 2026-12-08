# API Test Cases — IT Products Marketplace

## Important

These are test specifications, not evidence of execution. The API contract and endpoint paths are not currently available in this repository. Replace the endpoint placeholders and confirm expected status codes and schemas from Swagger/OpenAPI before running the cases.

### Status legend
- **Not Run** — not executed/documented yet.
- **Pass** — actual response matches the API contract and expected outcome.
- **Fail** — actual response differs; create/link a defect report.
- **Blocked** — cannot execute because a dependency or contract detail is missing.

## Test Case Summary

| ID | Scenario | Category | Status |
|---|---|---|---|
| API-TC-001 | Retrieve product collection | Positive | Not Run |
| API-TC-002 | Retrieve an existing product by ID | Positive | Not Run |
| API-TC-003 | Create a product with valid data | Positive / creation | Not Run |
| API-TC-004 | Create a product with missing required fields | Negative / validation | Not Run |
| API-TC-005 | Create a product with invalid field types | Negative / validation | Not Run |
| API-TC-006 | Submit malformed JSON | Negative / protocol | Not Run |
| API-TC-007 | Attempt to create a duplicate product | Conflict | Not Run |
| API-TC-008 | Verify persistence after creation | Data integrity | Not Run |
| API-TC-009 | Access a protected endpoint without credentials | Authorization | Not Run |
| API-TC-010 | Request a non-existent product ID | Negative / not found | Not Run |

---

## API-TC-001 — Retrieve product collection

**Preconditions:** Product collection endpoint and expected response schema are confirmed in the API contract.

**Request:** `GET {{baseUrl}}{{productsEndpoint}}`

**Steps**
1. Send the GET request.
2. Verify the response status against the documented contract.
3. Verify the response content type.
4. Validate the response structure and product item fields.

**Expected result**
The API returns the documented success status and a response matching the collection schema.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-002 — Retrieve an existing product by ID

**Preconditions:** A valid product ID exists in the test environment.

**Request:** `GET {{baseUrl}}{{productsEndpoint}}/{{productId}}`

**Steps**
1. Set `productId` to an existing test resource.
2. Send the GET request.
3. Validate status, content type, identifier, and relevant resource fields.

**Expected result**
The API returns the documented success status and the requested product.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-003 — Create a product with valid data

**Preconditions:** Product creation endpoint, schema, and required fields are confirmed.

**Request:** `POST {{baseUrl}}{{productsEndpoint}}`

**Steps**
1. Prepare a valid JSON body according to the API schema.
2. Set `Content-Type: application/json`.
3. Send the POST request.
4. Validate the documented creation status and response body.
5. Capture the created resource ID, if returned.

**Expected result**
The API creates the product and returns the status and response structure defined by the contract.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-004 — Create a product with missing required fields

**Preconditions:** Required fields are identified in the API contract.

**Steps**
1. Prepare a JSON body with one required field omitted.
2. Send the POST request.
3. Validate the response status and error structure.

**Expected result**
The API rejects the invalid request with the documented client-error status and a meaningful validation response. No incomplete resource is persisted.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-005 — Create a product with invalid field types

**Preconditions:** Field types are defined in the API schema.

**Steps**
1. Prepare a request where a field has an invalid type (for example, a string where the schema requires a number).
2. Send the POST request.
3. Validate the status and error response.
4. Verify that invalid data was not persisted.

**Expected result**
The API rejects the invalid type according to the contract and does not create an invalid resource.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-006 — Submit malformed JSON

**Preconditions:** Product creation endpoint is confirmed.

**Steps**
1. Prepare an intentionally malformed JSON body.
2. Send the request with `Content-Type: application/json`.
3. Observe the response.

**Expected result**
The API rejects malformed JSON with the documented client-error response and does not create a resource.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-007 — Attempt to create a duplicate product

**Preconditions:** Duplicate criteria and uniqueness rules are confirmed. A resource matching those criteria already exists.

**Steps**
1. Submit a valid creation request for the existing duplicate test data.
2. Validate the response status and error body.
3. Retrieve the collection or resource to verify whether an unintended duplicate was created.

**Expected result**
The API follows the documented duplicate policy. If duplicates are prohibited, it returns the documented conflict/validation response and does not create a second resource.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-008 — Verify persistence after creation

**Preconditions:** API-TC-003 has created a resource and its ID is available.

**Steps**
1. Send a valid create request.
2. Capture the returned resource ID.
3. Send a GET request for that ID.
4. Compare the retrieved values with the submitted values.

**Expected result**
The created resource can be retrieved and its persisted fields match the accepted request, according to the API contract.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-009 — Access a protected endpoint without credentials

**Preconditions:** The endpoint is documented as protected.

**Steps**
1. Remove authentication credentials from the request.
2. Send the request to the protected endpoint.
3. Validate the response status and body.

**Expected result**
The API denies unauthenticated access using the status and error format defined by the contract. No protected data or state change is exposed.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

## API-TC-010 — Request a non-existent product ID

**Preconditions:** Product detail endpoint is confirmed; the chosen ID does not exist.

**Steps**
1. Set `productId` to a non-existent identifier.
2. Send the GET request.
3. Validate status and error response.

**Expected result**
The API returns the documented not-found response and does not return another resource's data.

**Status:** Not Run  
**Actual result / evidence:** To be recorded.

---

## Execution Record Template

| Field | Value |
|---|---|
| Test case ID | |
| Execution date | |
| Tester | |
| Environment | |
| Postman version | |
| Request method and path | |
| Status code | |
| Actual result | |
| Status (Pass/Fail/Blocked) | |
| Evidence | |
| Related defect | |

## Notes

- Expected status codes must be taken from the actual API contract, not guessed.
- Use unique test data for creation scenarios.
- Clean up test data only through authorized test-environment procedures.
- Sanitize evidence before publishing it.
