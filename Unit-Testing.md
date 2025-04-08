# ✅ SkillPro – Unit Testing with PHPUnit

---

## 🧪 Overview

This guide demonstrates how to write and run unit tests using **PHPUnit** for the **SkillPro** platform. Unit testing ensures the reliability and stability of SkillPro’s core modules, including:

- 🔐 User authentication (login, registration, password reset)
- 🎓 Course browsing & purchasing
- 💳 Payment integration
- 🧑‍💼 Admin panel functionality
- 🧵 Community features (forums, Q&A)
- 📜 Certificate generation
- 🛠️ Backend utilities and more

PHPUnit follows the **xUnit testing architecture**, similar to Python’s `unittest`, and supports:

- Setup/teardown routines
- Test suites
- Assertion methods

🔗 **Official site:** [https://phpunit.de](https://phpunit.de)

---

## 📁 Project Directory Structure

```bash
/your-project-root 
├── /src # Main PHP source code files 
├── /tests # PHPUnit test files (create this folder) 
├── /database # Database files
├── /vendor # Composer dependencies 
├── composer.json # Composer config file
```

---

## ⚙️ Installation & Running Tests

### 1. 🛠 Install PHPUnit via Composer:

```bash
composer require --dev phpunit/phpunit
```

### 2. 🚀 Run the test file:
```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/PasswordResetTest.php
```

---

# PHPUnit Concepts

## 📦 Core Concepts

### 🔧 Test Fixture
- Setup/teardown needed before/after tests
- Example: Database mocks, temporary files
- Uses `setUp()` and `tearDown()` methods

### 📝 Test Case
- A class that tests a specific unit of code
- Extends `PHPUnit\Framework\TestCase`
- Example: `PasswordResetTest` class for password reset functionality
- Contains multiple test methods (prefixed with `test`)

### 🗂 Test Suite
- A collection of test cases that run together
- Can be organized by:
  - Feature (e.g., all authentication tests)
  - Type (e.g., all unit tests)
- Configured in `phpunit.xml`

### 🏃 Test Runner
- Command line tool (`phpunit`) that:
  - Discovers tests
  - Executes them
  - Reports results
- Supports various output formats (JUnit, TeamCity, etc.)


