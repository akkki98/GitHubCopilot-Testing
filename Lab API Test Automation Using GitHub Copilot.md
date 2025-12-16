# Lab: API Test Automation Using GitHub Copilot

## Lab Overview

This lab demonstrates how **GitHub Copilot** can be used to accelerate **API test automation** end to end. Participants will design API test cases, generate automation code, create test data, and expand coverage using Copilot prompts.

The lab uses a **realistic e-commerce REST API** and focuses on **hands-on usage of Copilot** (inline suggestions + Copilot Chat).

---

## Learning Objectives

By the end of this lab, you will be able to:

* Design API test cases from API specifications
* Use GitHub Copilot to generate API automation code
* Automate positive, negative, and boundary API tests
* Validate API responses, headers, and error codes
* Use Copilot to expand and optimize API test coverage

---

## Prerequisites

* GitHub account with **GitHub Copilot enabled**
* Visual Studio Code
* Node.js (LTS)
* Basic knowledge of REST APIs, HTTP methods, and JSON

---

## Sample Application Context

### Application Name: **ShopEase – E-commerce API**

### Base URL (Sample / Mock)

```
https://api.shopease.com
```

### APIs in Scope

| Feature      | Method | Endpoint       |
| ------------ | ------ | -------------- |
| Login        | POST   | /auth/login    |
| Register     | POST   | /auth/register |
| Get Products | GET    | /products      |
| Create Order | POST   | /orders        |

---

## Lab Setup

### Step 1: Create Project

```bash
mkdir api-test-copilot-lab
cd api-test-copilot-lab
npm init -y
```

### Step 2: Install Dependencies

```bash
npm install axios mocha chai --save-dev
```

### Step 3: Project Structure

```
api-test-copilot-lab/
├── tests/
│   ├── login.test.js
│   └── products.test.js
├── test-data/
│   └── users.json
└── package.json
```

### Step 4: Update Test Script

```json
"scripts": {
  "test": "mocha tests --timeout 10000"
}
```

---

## Section 1: Designing API Test Cases Using Copilot

### Copilot Prompt (Chat or Inline)

```text
Create API test cases for the login endpoint covering positive, negative, and boundary scenarios
```

### Example Test Scenarios

* Login with valid credentials
* Login with invalid password
* Login with missing email
* Login with empty request body
* Login with SQL injection input

---

## Section 2: Automating a Positive API Test (Copilot-Generated)

### Copilot Prompt

```text
Write a mocha test using axios to test successful login API
```

### Example Output: `tests/login.test.js`

```javascript
const axios = require('axios');
const { expect } = require('chai');

const BASE_URL = 'https://api.shopease.com';

describe('Login API - Positive Test', () => {
  it('should login successfully with valid credentials', async () => {
    const response = await axios.post(`${BASE_URL}/auth/login`, {
      email: 'user@test.com',
      password: 'Password@123'
    });

    expect(response.status).to.equal(200);
    expect(response.data).to.have.property('token');
  });
});
```

---

## Section 3: Automating Negative API Tests Using Copilot

### Copilot Prompt

```text
Generate negative API tests for login endpoint
```

### Example Code

```javascript
it('should return 401 for invalid password', async () => {
  try {
    await axios.post(`${BASE_URL}/auth/login`, {
      email: 'user@test.com',
      password: 'wrongpass'
    });
  } catch (error) {
    expect(error.response.status).to.equal(401);
  }
});
```

---

## Section 4: Boundary and Edge Case Testing with Copilot

### Copilot Prompt

```text
Generate boundary value test data for login API fields
```

### Example Boundary Scenarios

* Password length = 7 (invalid)
* Password length = 8 (valid)
* Password length = 17 (invalid)
* Very long email address

---

## Section 5: Validating API Responses

### Validations to Automate

* Status codes
* Response body fields
* Headers (Content-Type)

### Copilot Prompt

```text
Add response header and body validation to this API test
```

### Example Assertion

```javascript
expect(response.headers['content-type']).to.include('application/json');
```

---

## Section 6: Test Data Management Using Copilot

### Copilot Prompt

```text
Generate API test data in JSON including valid and invalid users
```

### Example: `test-data/users.json`

```json
{
  "validUser": {
    "email": "user@test.com",
    "password": "Password@123"
  },
  "invalidUser": {
    "email": "user@test.com",
    "password": "wrongpass"
  }
}
```

---

## Section 7: GET API Automation Example

### Copilot Prompt

```text
Write a mocha test to validate GET products API
```

### Example: `tests/products.test.js`

```javascript
const axios = require('axios');
const { expect } = require('chai');

const BASE_URL = 'https://api.shopease.com';

describe('Products API', () => {
  it('should return list of products', async () => {
    const response = await axios.get(`${BASE_URL}/products`);
    expect(response.status).to.equal(200);
    expect(response.data).to.be.an('array');
  });
});
```

---

## Section 8: Expanding API Test Coverage Using AI

### Copilot Prompt

```text
Analyze existing API tests and suggest additional scenarios to improve coverage
```

### Example AI Suggestions

* Rate limiting validation
* Token expiration tests
* Concurrent requests
* Large payload handling

---

## Section 9: Running the Tests

```bash
npm test
```

---

## Best Practices When Using GitHub Copilot

* Review all AI-generated code
* Never commit secrets or real credentials
* Externalize test data
* Use Copilot as an accelerator, not a replacement

---

## Lab Completion Checklist

* Designed API test cases using Copilot
* Automated POST and GET APIs
* Validated positive, negative, and boundary cases
* Expanded test coverage using AI suggestions

---

## Conclusion

GitHub Copilot significantly speeds up API test automation by helping testers design, write, and scale tests efficiently. When combined with solid API testing fundamentals, it enables faster feedback and higher-quality APIs.

---

**End of Lab**
