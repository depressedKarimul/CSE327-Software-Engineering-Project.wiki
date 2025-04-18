# Unit Testing with PHPUnit

---

## 🧪 Overview

This guide outlines how to write and execute unit tests using PHPUnit for the SkillPro platform. Unit testing ensures the correctness and stability of individual components throughout the application, enabling safer development and easier maintenance.

Currently, unit testing is actively applied to the following core functionalities:

### 🔐 User Authentication
- Registration  
- Login  
- Forgot Password  
- Profile Update  

### 🎓 Course Management
- Course Upload  
- Quiz Upload  

PHPUnit is built on the xUnit architecture and provides a full suite of testing capabilities, including:

- Automated test discovery  
- Setup and teardown routines for clean test environments  
- Flexible assertion methods to validate behavior  
- Support for test suites and modular organization  

🔗 **Official Documentation:** [https://phpunit.de/](https://phpunit.de/)

---
## 🛠️ Tools & Setup

Here’s the development environment and toolset used for running unit tests in the SkillPro project:

- 🖥️ **Environment:** Local server with [XAMPP (Apache + MySQL + PHP)](https://www.apachefriends.org/index.html)
- 💻 **Editor:** [Visual Studio Code (with PHP extensions)](https://code.visualstudio.com/)
- 🔤 **Language:** PHP
- 🧪 **Testing Framework:** PHPUnit
- 🔢 **PHPUnit Version:** 11.5.17

---
## 📦 Installation

To install dependencies and manage packages, we use [Composer](https://getcomposer.org/download/).


###  🛠 Install PHPUnit via Composer:

```bash
composer require --dev phpunit/phpunit
```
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
![Project Directory Structure](https://i.postimg.cc/6p4b0f8P/Screenshot-2025-04-18-174233.png)

---



### 🚀 Run the test file:

```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/yourtestfile.php 
```

### ✅ Output:

![Run PHPUnit Test Example](https://i.postimg.cc/HWSS1h5K/Screenshot-2025-04-18-174755.png)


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


