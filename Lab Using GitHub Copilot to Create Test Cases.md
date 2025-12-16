# Lab: Using GitHub Copilot to Create Test Cases

## Lab Overview

In this lab, you will learn how to use **GitHub Copilot** to efficiently create test cases from requirements, user stories, and acceptance criteria. You will also explore how Copilot can help generate different types of test cases—functional, negative, smoke, regression—and provide ideas for exploratory testing.

---

## Learning Objectives

By the end of this lab, you will be able to:

* Convert requirements and user stories into structured test cases using GitHub Copilot
* Generate functional, negative, smoke, and regression test cases with AI assistance
* Use Copilot to brainstorm exploratory testing ideas
* Transform acceptance criteria into complete test scenarios

---

## Prerequisites

* GitHub account with **GitHub Copilot** enabled
* Visual Studio Code (recommended) or any Copilot-supported IDE
* Basic understanding of:

  * Software testing concepts
  * User stories and acceptance criteria
  * Agile/Scrum methodology

---

## Lab Environment Setup

1. Open **Visual Studio Code**
2. Sign in to GitHub
3. Enable GitHub Copilot and Copilot Chat
4. Create a new folder named `copilot-testcases-lab`
5. Inside the folder, create a Markdown file:

   ```
   test-cases.md
   ```

---

## Sample Application for This Lab

### Application Name: **ShopEase – E-commerce Web Application**

ShopEase is a sample e-commerce web application that allows users to browse products, add items to a cart, and place orders. For this lab, we will focus on the **User Authentication (Login) module** of the application.

### Application Scope (Login Module)

* Login page with Email and Password fields
* Login button
* Error message area
* Redirect to user dashboard on successful login

---

## Sample Requirement / User Story

### User Story

As a registered ShopEase user,
I want to log in using my email and password,
So that I can access my dashboard and manage my orders.

### Acceptance Criteria

1. User can log in with a valid registered email and password
2. An error message is displayed for invalid email or password
3. Login button remains disabled when email or password is empty
4. User is redirected to the dashboard upon successful login
5. Account is locked after 5 consecutive failed login attempts

---

## Section 1: Creating Test Cases from Requirements / User Stories

### Example Input

**User Story:**
As a registered user, I want to log in using my email and password so that I can access my dashboard.

**Acceptance Criteria:**

1. User can log in with valid email and password
2. Error message is shown for invalid credentials
3. Login button is disabled when fields are empty
4. User is redirected to dashboard after successful login

### Copilot Prompt Example

```text
Create detailed manual test cases from the above user story including test steps and expected results
```

### Example Output (AI-Generated)

| Test Case ID | Test Case Title              | Preconditions      | Steps                                                                            | Expected Result                               |
| ------------ | ---------------------------- | ------------------ | -------------------------------------------------------------------------------- | --------------------------------------------- |
| TC_LOGIN_01  | Login with valid credentials | User is registered | 1. Open login page 2. Enter valid email 3. Enter valid password 4. Click Login   | User is logged in and redirected to dashboard |
| TC_LOGIN_02  | Login with invalid password  | User is registered | 1. Open login page 2. Enter valid email 3. Enter invalid password 4. Click Login | Error message is displayed                    |

---

## Section 2: Generating Functional, Negative, Smoke, and Regression Test Cases

### Functional Test Case Example

**Copilot Prompt:**

```text
Generate functional test cases for login functionality
```

**Example Output:**

* Verify user can log in with valid credentials
* Verify dashboard loads after successful login

### Negative Test Case Example

**Copilot Prompt:**

```text
Generate negative test cases for login feature
```

**Example Output:**

* Login with invalid email format
* Login with empty password field
* Login with SQL injection string

### Smoke Test Case Example

**Copilot Prompt:**

```text
Generate smoke test cases for login module
```

**Example Output:**

* Verify login page loads successfully
* Verify valid user can log in

### Regression Test Case Example

**Copilot Prompt:**

```text
Generate regression test cases after login UI change
```

**Example Output:**

* Verify login works on all supported browsers
* Verify remember-me functionality still works

---

## Section 3: Generating Exploratory Testing Ideas

### Copilot Prompt Example

```text
Suggest exploratory testing ideas for login functionality
```

### Example Output

* Attempt login while network is disconnected
* Refresh browser during authentication
* Use browser autofill for credentials
* Perform multiple rapid login attempts
* Verify behavior after session timeout

---

## Section 4: Converting Acceptance Criteria into Full Test Scenarios

### Example Acceptance Criterion

> Error message is shown for invalid credentials

### Copilot Prompt Example

```text
Convert this acceptance criteria into detailed test scenarios with steps and expected results
```

### Example Output

**Test Scenario 1:** Invalid Email

* Steps:

  1. Enter invalid email
  2. Enter valid password
  3. Click Login
* Expected Result: Appropriate error message is displayed

**Test Scenario 2:** Invalid Password

* Steps:

  1. Enter valid email
  2. Enter invalid password
  3. Click Login
* Expected Result: Authentication error message is shown

---

## Section 5: Best Practices When Using Copilot for Test Case Creation

* Always review AI-generated test cases
* Validate against business rules and requirements
* Avoid blindly accepting suggestions
* Combine AI-generated tests with tester domain knowledge
* Use consistent test case templates

---

## Lab Completion Checklist

* Created test cases from user stories
* Generated functional, negative, smoke, and regression tests
* Identified exploratory testing ideas
* Converted acceptance criteria into full test scenarios

---

## Conclusion

GitHub Copilot can significantly accelerate test case creation by transforming requirements and acceptance criteria into structured, comprehensive test scenarios. When combined with tester expertise, it improves coverage, consistency, and productivity.

---

**End of Lab**
