# Phase 2 – Test Execution & Bug Reporting

## 1. Objective

Execute the 28 designed test cases against the SauceDemo application, record the results, and document any defects identified.

## 2. Execution Summary

| Result | Number of test cases |
|---|---:|
| PASS | 26 |
| FAIL | 2 |
| **Total** | **28** |

**Pass rate:** 92.86%

## 3. Defects Identified

| Bug ID | Title | Severity | Priority | Related test case |
|---|---|---|---|---|
| BUG-001 | Checkout completion redirects to Login page | Major | High | TC-028 |
| BUG-002 | Incorrect validation message when all checkout fields are empty | Minor | Medium | TC-021 |

### BUG-001 – Checkout completion redirects to Login page

- **Module:** Checkout
- **Expected result:** The order should be completed and the confirmation page should display `Thank you for your order!`.
- **Actual result:** The application redirects to Login and displays: `Epic sadface: You can only access '/checkout-complete.html' when you are logged in.`
- **Reproducibility:** 2/2 attempts.
- **Environment:** MacBook Air, Firefox. Operating system version not specified.

### BUG-002 – Incorrect validation message when all checkout fields are empty

- **Module:** Checkout
- **Expected result:** Validation feedback should indicate that all mandatory fields are required.
- **Actual result:** All three fields are outlined in red, but only `Error: First Name is required` is displayed.
- **Environment:** Not recorded.

## 4. Test Environment

The tester reported using a MacBook Air with Firefox for the TC-028 reproduction. The operating system version was not specified. The environment for the other test cases was not separately confirmed.

## 5. Deliverables

- `Test-Execution-Results.xlsx` – execution results for all 28 test cases and summary.
- `Bug-Reports.xlsx` – detailed records for BUG-001 and BUG-002.
- `Phase-2-Test-Execution-Report.md` – phase summary and defect overview.

## 6. Conclusion

The execution of 28 test cases resulted in 26 PASS and 2 FAIL results, giving a pass rate of 92.86%. Two defects were identified and documented for further investigation.

---
*Note: This report reflects the test outcomes and observations provided by the tester.*
