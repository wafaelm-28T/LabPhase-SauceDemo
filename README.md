# ISTQB CTFL v4.0 – SauceDemo Test Design

## Project overview
This repository contains the test design deliverables for the SauceDemo web application, prepared as part of an ISTQB CTFL v4.0 final project.

Application under test: https://www.saucedemo.com/

## Phase objective
Design test cases that verify the selected functional requirements and publish a bidirectional traceability matrix.

## Scope
- Authentication: login, invalid credentials, mandatory fields, logout and protected-page access.
- Products: catalogue display, sorting and product details.
- Cart: add/remove products, cart contents and badge count.
- Checkout: mandatory customer information, order overview, amount calculation and confirmation.

## Repository structure
```text
ISTQB-CTFL-v4-SauceDemo/
├── README.md
├── Requirements/
│   └── SauceDemo_Test_Design.xlsx
├── Test-Cases/
│   └── (Test cases are included in the workbook above)
├── Traceability-Matrix/
│   └── (Forward and backward matrices are included in the workbook above)
└── Reports/
    └── Test-Design-Report.pdf
```

## Test environment
- Device: iPhone 13
- Operating system: iOS 26.6.2
- Browser: Firefox for iOS
- Test type: Manual test design / intended manual execution
- Application version: Web application; version not specified

## Deliverables
The Excel workbook contains:
1. `Requirements` – derived requirements baseline.
2. `Test Cases` – 28 detailed test cases with the requested fields.
3. `Forward Traceability` – requirement-to-test mapping.
4. `Backward Traceability` – test-to-requirement mapping.

The PDF report summarizes the test design and includes the test case catalogue and traceability overview.

## Important assumptions and limitations
- Requirement statements are **derived requirements** based on the project scope. They are not represented as an official SauceDemo specification.
- Expected results are written at a behavioral level. Exact UI messages and route behavior must be confirmed during execution.
- Test design does not mean test execution. Except for TC-001, which the project owner reported as successful on 2026-12-23, the test cases are not marked as executed.
- The `locked_out_user` test account and its credentials must be confirmed against the application's published test credentials before execution.
- No defects are claimed or documented in this phase.

## Traceability status
The initial matrix links all 20 listed requirements to at least one test case and all 28 test cases to at least one requirement. This is structural traceability, not proof of complete functional coverage.

## How to use
1. Review the requirements and confirm them against the application's actual behavior.
2. Review each test case's preconditions, test data, steps and expected results.
3. Update the design if exploration reveals different behavior.
4. Publish the repository and share its GitHub URL with the instructor.

## Authoring note
The test setup currently records the project's stated reference device and browser. Record actual execution date, tester, actual result, status and evidence separately when tests are executed.

## Phase 2 – Test Execution & Bug Reporting

A total of 28 test cases were executed against SauceDemo.

| Result | Number of test cases |
|---|---:|
| PASS | 26 |
| FAIL | 2 |
| **Total** | **28** |

**Pass rate:** 92.86%

### Defects identified

| Bug ID | Title | Severity | Priority | Related test case |
|---|---|---|---|---|
| BUG-001 | Checkout completion redirects to Login page | Major | High | TC-028 |
| BUG-002 | Incorrect validation message when all checkout fields are empty | Minor | Medium | TC-021 |

### Phase 2 deliverables

- [Test Execution Results](Test-Execution/Test-Execution-Results.xlsx)
- [Bug Reports](Bug-Reports/Bug-Reports.xlsx)
- [Phase 2 Test Execution Report](Reports/Phase-2-Test-Execution-Report.md)
