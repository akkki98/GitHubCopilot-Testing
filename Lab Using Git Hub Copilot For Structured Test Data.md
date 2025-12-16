# Lab: Using GitHub Copilot for Structured Test Data

## Lab Overview

In this lab, you will learn how to use **GitHub Copilot** to generate, structure, and optimize test data efficiently. You will explore how Copilot can create realistic datasets, valid and invalid data, boundary values, large volumes of data, and structured formats such as JSON and CSV. You will also learn how AI can expand and optimize existing test suites using intelligent test data generation.

---

## Learning Objectives

By the end of this lab, you will be able to:

* Generate realistic user data (names, emails, addresses)
* Create valid and invalid datasets for testing
* Generate boundary value, negative, and edge case data
* Produce large volumes of test data quickly
* Create structured test data in JSON and CSV formats
* Use AI to expand and optimize existing test suites

---

## Prerequisites

* GitHub Copilot enabled (Copilot Chat + inline suggestions)
* Visual Studio Code (recommended)
* Basic understanding of:

  * Software testing concepts
  * Test data management
  * JSON and CSV formats

---

## Sample Application Context

### Application Name: **ShopEase – E-commerce Application**

For this lab, we will focus on the following modules:

* User Registration
* Login & Authentication
* Order Placement

Key data fields:

* Username
* Email
* Password
* Address
* Phone Number
* Order Quantity

---

## Lab Setup

1. Open Visual Studio Code
2. Create a folder: `copilot-test-data-lab`
3. Create the following files:

   ```
   test-data.md
   users.json
   orders.csv
   ```

---

## Section 1: Generating Realistic Test Data

### Objective

Generate realistic usernames, emails, and addresses using Copilot.

### Copilot Prompt Example

```text
Generate 10 realistic user profiles with username, email, phone number, and address
```

### Example Output

```text
Username: akshay.patil
Email: akshay.patil@gmail.com
Address: 21 MG Road, Pune, Maharashtra, India
```

---

## Section 2: Creating Valid and Invalid Test Data Sets

### Valid Data Prompt

```text
Generate valid registration data for ShopEase user signup
```

### Invalid Data Prompt

```text
Generate invalid test data covering email format errors, weak passwords, and missing fields
```

### Example Output

* Invalid email: [user@.com](mailto:user@.com)
* Weak password: 12345
* Missing phone number

---

## Section 3: Boundary Value and Edge Case Data Generation

### Objective

Use Copilot to generate boundary and edge case test data.

### Copilot Prompt Example

```text
Generate boundary value test data for password length (min 8, max 16 characters)
```

### Example Output

* 7 characters (invalid)
* 8 characters (valid)
* 16 characters (valid)
* 17 characters (invalid)

---

## Section 4: Test Data for Exploratory Testing

### Objective

Generate unexpected or unusual data to support exploratory testing.

### Copilot Prompt Example

```text
Suggest exploratory test data for user registration
```

### Example Output

* Extremely long usernames
* Unicode characters in names
* Emojis in address field
* SQL injection strings

---

## Section 5: Creating Large Volumes of Test Data Quickly

### Objective

Rapidly generate bulk test data.

### Copilot Prompt Example

```text
Generate 100 user records with realistic data in tabular format
```

### Tip

Use follow-up prompts like:

```text
Increase this dataset to 1000 users
```

---

## Section 6: AI-Based Structured Test Data (JSON & CSV)

### JSON Data Generation

**Copilot Prompt:**

```text
Generate sample user test data in JSON format with 5 records
```

### Example Output (users.json)

```json
[
  {
    "username": "john_doe",
    "email": "john.doe@example.com",
    "password": "Password@123",
    "address": "12 Park Street, Mumbai"
  }
]
```

### CSV Data Generation

**Copilot Prompt:**

```text
Generate order test data in CSV format with orderId, productId, quantity, and price
```

---

## Section 7: AI for Boundary, Negative, and Edge Case Expansion

### Objective

Automatically expand datasets to cover more scenarios.

### Copilot Prompt Example

```text
Expand this dataset to include boundary, negative, and edge cases
```

### Example Output

* Quantity = 0
* Quantity = -1
* Quantity = maximum allowed

---

## Section 8: AI to Expand or Optimize Existing Test Suites

### Objective

Use Copilot to enhance existing test suites using improved test data.

### Copilot Prompt Example

```text
Analyze the existing test data and suggest additional datasets to improve coverage
```

### Example Output

* Add international addresses
* Add special character emails
* Add high-volume order scenarios

---

## Best Practices for AI-Generated Test Data

* Always validate AI-generated data against business rules
* Avoid using real personal data
* Clearly label synthetic test data
* Combine AI-generated data with tester domain knowledge

---

## Lab Completion Checklist

* Generated realistic user data
* Created valid and invalid datasets
* Generated boundary and edge case data
* Created structured JSON and CSV data
* Expanded existing test suites using AI

---

## Conclusion

GitHub Copilot significantly accelerates test data creation by generating realistic, structured, and diverse datasets. When used responsibly, it improves test coverage, efficiency, and overall software quality.

---

**End of Lab**
