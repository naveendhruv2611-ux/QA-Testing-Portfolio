# TEST PLAN – SAUCEDEMO WEB APPLICATION

**Project:** SauceDemo – E-commerce Web Application  
**Application URL:** https://www.saucedemo.com/  
**Document Type:** Software Test Plan  
**Testing Approach:** Manual Testing  
**Browser:** Microsoft Edge  
**Operating System:** Windows  
**Testing Level:** Functional and UI Testing

---

## 1. Project Overview

SauceDemo is a sample e-commerce web application that allows users to authenticate, browse products, manage shopping cart items and complete a checkout process.

This project aims to validate the application's core functionalities, identify defects and evaluate the overall user experience through structured manual testing.

## 2. Testing Objectives

- Verify that users can log in with valid credentials.
- Validate login behavior for invalid and missing credentials.
- Verify product listing and sorting functionality.
- Validate adding and removing products from the shopping cart.
- Verify cart item details and price calculations.
- Validate the complete checkout workflow.
- Identify UI inconsistencies and functional defects.
- Verify application behavior across relevant test scenarios.

## 3. Scope of Testing

### 3.1 In-Scope

| Module | Testing Coverage |
|---|---|
| Login | Valid login, invalid login, empty fields, error messages |
| Products | Product display, product details, sorting |
| Shopping Cart | Add items, remove items, item count, cart details |
| Checkout | Customer information, validation, order summary |
| Order Completion | Order confirmation and completion message |
| UI | Buttons, navigation, labels, layout and usability |

### 3.2 Out of Scope

- Performance and load testing
- Security penetration testing
- Backend database testing
- Payment gateway integration testing
- Mobile application testing

## 4. Testing Strategy

The project will follow a structured manual testing approach.

**Functional Testing:** Verify that each application feature works according to its expected behavior.

**Positive Testing:** Validate application behavior using valid inputs and expected user workflows.

**Negative Testing:** Verify application behavior with invalid, missing or unexpected inputs.

**UI Testing:** Check visual elements, labels, buttons, alignment and navigation.

**Regression Testing:** Re-test previously tested functionalities after defects are fixed or changes are introduced.

**End-to-End Testing:** Validate the complete user journey from login to order completion.

## 5. Test Environment

| Parameter | Configuration |
|---|---|
| Application | SauceDemo |
| URL | https://www.saucedemo.com/ |
| Operating System | Windows 11 |
| Browser | Microsoft Edge 159.0.4408.78|
| Testing Type | Manual Testing |
| Testing Level | Functional and UI |
| Test Execution | Manual |
| Defect Tracking | GitHub Issues |


## 6. Test Data

The following test data categories will be considered:

- Valid login credentials provided by the demo application.
- Invalid username and password combinations.
- Empty username and password fields.
- Valid and invalid checkout information.
- Different product selections and cart combinations.

Only authorized demo application credentials will be used.

## 7. Entry Criteria

Testing can begin when:

- The application is accessible.
- The test environment is configured.
- Test scenarios and test cases are prepared.
- Valid demo test credentials are available.
- The browser is functioning correctly.

## 8. Exit Criteria

Testing can be considered complete when:

- All planned test cases have been executed.
- Actual results are documented.
- Failed test cases are reported as defects where appropriate.
- Critical and high-severity defects are reviewed.
- Test execution results are documented.
- A final test summary is prepared.

Any unexecuted or blocked test cases must be documented with reasons.

## 9. Defect Severity and Priority

**Severity Classification**

| Severity | Description |
|---|---|
| Critical | Application functionality is severely broken |
| High | Major feature is not working |
| Medium | Feature works incorrectly but has a workaround |
| Low | Minor UI or cosmetic issue |

**Priority Classification**

| Priority | Description |
|---|---|
| P1 | Immediate attention required |
| P2 | Fix in the next development cycle |
| P3 | Fix when resources are available |
| P4 | Minor improvement |

Severity represents the impact of a defect. Priority represents how urgently it should be fixed.

## 10. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Application downtime | Reattempt testing and document the interruption |
| Browser compatibility issues | Record browser version and reproduce the issue |
| Incorrect test data | Validate test data before execution |
| Defects affecting multiple modules | Perform impact analysis and regression testing |
| Incomplete test coverage | Review test cases against the scope before execution |

## 11. Test Deliverables

The following documents will be maintained in this repository:

1. Test Plan
2. Test Scenarios and Test Cases (Excel)
3. Bug Reports (Word/PDF and GitHub Issues)
4. Test Execution Report
5. Test Summary Report
6. Automation Scripts (future enhancement)

## 12. Testing Workflow

1. Understand application requirements.
2. Identify test scenarios.
3. Prepare detailed test cases.
4. Execute test cases manually.
5. Record actual results and execution status.
6. Identify and report defects.
7. Retest fixed defects.
8. Perform regression testing.
9. Prepare the final test summary.

## 13. Acceptance Criteria

The project will be considered successfully tested when the planned test coverage has been completed, execution results are documented, and identified defects are reported with reproducible steps and supporting evidence.

---

**End of Test Plan**
