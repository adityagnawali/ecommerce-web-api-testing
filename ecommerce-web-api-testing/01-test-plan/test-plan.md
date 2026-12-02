## Test Plan - E-commerce Web Application

## 1. Introduction

This document defines the testing approach, scope, resources, and activities required to validate the functionality of a demo e-commerce web application.

The purpose of this testing effort is to identify defects, verify application behavior, and ensure the application meets expected functional requirements.

---

# 2. Test Objectives

The objectives of this testing project are:

- Verify core e-commerce functionality
- Validate user registration and login processes
- Ensure product browsing works correctly
- Verify cart and checkout functionality
- Identify and document application defects
- Validate REST APIs using Postman
- Perform regression testing after fixes

---

# 3. Application Modules Under Test

## 3.1 User Registration

Testing includes:

- New user registration
- Valid input handling
- Invalid input validation
- Required field validation


## 3.2 Authentication

Testing includes:

- User login
- Valid credentials
- Invalid credentials
- Logout functionality


## 3.3 Product Module

Testing includes:

- Product listing
- Product search
- Product details


## 3.4 Shopping Cart

Testing includes:

- Adding products
- Removing products
- Updating quantities
- Cart calculations


## 3.5 Checkout

Testing includes:

- Checkout process
- Customer information
- Order submission

---

# 4. Testing Types

## Functional Testing

Verifies whether application features work according to requirements.


## Positive Testing

Checks application behavior with valid inputs.

Example:

- Valid email
- Correct password


## Negative Testing

Checks application behavior with invalid inputs.

Example:

- Invalid email format
- Incorrect password


## Regression Testing

Ensures existing features continue working after changes.


## API Testing

Validates REST API endpoints using Postman.

---

# 5. Testing Tools

| Tool | Purpose |
|---|---|
| Jira | Defect management |
| Postman | API testing |
| GitHub | Documentation management |
| Excel | Test case tracking |

---

# 6. Test Environment

## Browser

- Google Chrome

## Platform

- Web application

## API Tool

- Postman

---

# 7. Entry Criteria

Testing will begin when:

- Application is available
- Required features are accessible
- Test environment is ready
- Requirements are understood

---

# 8. Exit Criteria

Testing will be completed when:

- Planned test cases are executed
- Critical defects are resolved
- Regression testing is completed
- Test results are documented

---

# 9. Risks

Possible risks:

- Application downtime
- Unclear requirements
- Environment issues
- Defects affecting testing progress

---

# 10. Deliverables

QA deliverables include:

- Test Plan
- Test Cases
- Bug Reports
- API Testing Documentation
- Test Evidence