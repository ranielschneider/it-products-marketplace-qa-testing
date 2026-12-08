# Test Cases — IT Products Marketplace

## Execution Notes

These test cases formalize the workflows and observations documented in this repository. They are **test specifications, not proof of execution**. Set the execution status and attach evidence only after running each case.

### Status legend

- **Not Run** — execution has not been documented.
- **Pass** — actual result matches the expected result.
- **Fail** — actual result differs from the expected result; link the relevant bug report.
- **Blocked** — execution could not be completed; explain why.

## Test Case Summary

| ID | Scenario | Type | Related finding |
|---|---|---|---|
| TC-001 | Create a product with valid information | Positive / functional | BUG-001 |
| TC-002 | Verify feedback after product creation | Functional / UI feedback | BUG-001 |
| TC-003 | Validate quantity field with alphanumeric input | Negative / validation | BUG-002 |
| TC-004 | Verify component persistence and success feedback | Functional / persistence | BUG-003 |
| TC-005 | Attempt to add more than one component | Functional | BUG-005 |
| TC-006 | Submit product form with only a value | Negative / mandatory fields | BUG-006 |
| TC-007 | Access product creation directly after logout | Authorization | BUG-004 |
| TC-008 | Use browser Back after logout | Session / navigation | BUG-007 |
| TC-009 | Review product listing pagination | Usability / exploratory | MEL-001 |

---

## TC-001 — Create a product with valid information

**Priority:** Medium  
**Type:** Positive / functional  
**Preconditions:** Product creation form is accessible.

**Test data**
- Product name: `Caneta`
- Value: `43`
- Colours: `Preta` and `Azul`

**Steps**
1. Open the product creation form.
2. Enter the product name.
3. Enter the value.
4. Select both colours.
5. Submit the form.
6. Open or refresh the product listing.

**Expected result**
The product is created once, its submitted information is retained, and the listing displays the product.

**Execution status:** Not Run  
**Actual result / evidence:** To be recorded during execution.  
**Related bug:** BUG-001

## TC-002 — Verify feedback after product creation

**Priority:** Medium  
**Type:** Functional / UI feedback  
**Preconditions:** Product creation form is accessible.

**Steps**
1. Create a product using valid information.
2. Observe the confirmation or error message.
3. Check whether the product appears in the listing.
4. Do not repeat submission unless the result is clear; if investigating duplicate creation, record each action separately.

**Expected result**
The message accurately reflects the outcome. A successful creation produces a success message and one corresponding product entry.

**Execution status:** Not Run  
**Actual result / evidence:** To be recorded during execution.  
**Related bug:** BUG-001

## TC-003 — Validate quantity field with alphanumeric input

**Priority:** Medium  
**Type:** Negative / input validation  
**Preconditions:** Component form is accessible.

**Test data:** Quantity value `1 npofinvpf`.

**Steps**
1. Open the component form.
2. Enter the alphanumeric value in the quantity field.
3. Submit the form.
4. Observe validation and resulting data.

**Expected result**
The application rejects the invalid quantity and explains the validation error. Invalid quantity data is not accepted or saved.

**Execution status:** Not Run  
**Actual result / evidence:** To be recorded during execution.  
**Related bug:** BUG-002

## TC-004 — Verify component persistence and success feedback

**Priority:** High  
**Type:** Functional / persistence / UI feedback  
**Preconditions:** Component form is accessible.

**Steps**
1. Enter an invalid alphanumeric quantity.
2. Submit the form.
3. Observe the displayed message.
4. Inspect the component list.
5. Refresh the page and inspect the list again, if safe to do so.

**Expected result**
The application must not display a success confirmation when the component was rejected or not persisted. The list should reflect the actual saved state.

**Execution status:** Not Run  
**Actual result / evidence:** To be recorded during execution.  
**Related bug:** BUG-003

## TC-005 — Attempt to add more than one component

**Priority:** High  
**Type:** Functional  
**Preconditions:** Product form supports adding components.

**Steps**
1. Open the product form.
2. Enter the information needed to add more than one component.
3. Submit the form.
4. Inspect the resulting product/component data.
5. Compare the saved state with the confirmation message.

**Expected result**
All valid submitted components are saved, or the application displays a clear error if the operation fails. The success message must reflect the persisted result.

**Execution status:** Not Run  
**Actual result / evidence:** Record the exact component combination and observed result during execution.  
**Related bug:** BUG-005

## TC-006 — Submit product form with only a value

**Priority:** High  
**Type:** Negative / mandatory-field validation  
**Preconditions:** Product creation form is accessible.

**Test data:** Value `23`; leave product name and colours blank.

**Steps**
1. Open the product creation form.
2. Leave the product name empty.
3. Leave the colours empty.
4. Enter `23` as the value.
5. Submit the form.
6. Inspect the product listing.
7. If a partial entry appears, attempt to open it and record the result.

**Expected result**
If name and colours are mandatory, submission is blocked and the missing fields are identified. No incomplete product record is created.

**Execution status:** Not Run  
**Actual result / evidence:** To be recorded during execution.  
**Related bug:** BUG-006

## TC-007 — Access product creation directly after logout

**Priority:** High  
**Type:** Authorization / negative  
**Preconditions:** Authenticated test account; product creation page URL is known.

**Steps**
1. Sign in.
2. Open the product creation page.
3. Log out.
4. Open a new tab or use the address bar to navigate directly to the product creation URL.
5. Observe the response.
6. If the page appears, attempt a controlled protected action using non-sensitive test data, if authorized.

**Expected result**
The unauthenticated user is redirected or denied access. The server rejects protected operations after logout.

**Execution status:** Not Run  
**Actual result / evidence:** Record the page response and, where possible, the protected action's server response.  
**Related bug:** BUG-004

## TC-008 — Use browser Back after logout

**Priority:** High  
**Type:** Session handling / browser navigation  
**Preconditions:** Authenticated test account; an internal page is accessible.

**Steps**
1. Sign in.
2. Navigate to an internal product-management page.
3. Log out.
4. Confirm the login page is displayed.
5. Press the browser Back button.
6. If an internal page is rendered, refresh it.
7. Attempt a protected operation only if authorized and safe.

**Expected result**
Protected information and actions remain unavailable after logout. Browser history or cached content must not restore server-side authorization.

**Execution status:** Not Run  
**Actual result / evidence:** Record whether content is cached and whether refresh/action requests are denied.  
**Related bug:** BUG-007

## TC-009 — Review product listing pagination

**Priority:** Low  
**Type:** Usability / exploratory  
**Preconditions:** Product listing is accessible.

**Steps**
1. Open the product listing.
2. Review the available navigation controls.
3. If sufficient test data is available, inspect how users reach entries beyond the initially displayed content.
4. Record the number of listed products and any available navigation mechanism.

**Expected result**
This is an exploratory observation, not a pass/fail requirement. Assess whether pagination or another progressive-loading mechanism would improve navigation for the expected catalogue size.

**Execution status:** Not Run  
**Actual result / evidence:** Record observed listing behaviour and test-data volume.  
**Related improvement:** MEL-001

---

## Additional Execution Record

For each run, record:

- Execution date
- Tester
- Browser and version
- Operating system
- Application environment/build, if known
- Actual result
- Status (Pass / Fail / Blocked)
- Evidence filename or link
- Linked bug ID, if applicable

Do not mark a case as Pass or Fail without executing it and recording the observed result.
