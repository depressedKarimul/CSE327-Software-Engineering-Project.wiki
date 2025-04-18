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

## ✅ Best Practices for PHPUnit

Writing good unit tests means more than just checking if something works — it’s about making your codebase easier to trust, change, and scale. Follow these principles to write effective and maintainable tests.

---

### 1. 🔤 Follow Consistent Naming Conventions

- Test classes should mirror the class they’re testing and end with `Test`.
  - Example: `UserServiceTest` tests `UserService`
- Method names should clearly describe the behavior being tested.
  - Example: `testLoginFailsWithWrongPassword()`

---

### 2. 📦 Keep Tests Small and Focused

- Test **one behavior per method**
- Avoid mixing unrelated assertions

```php
public function testAddReturnsCorrectSum() {
    $calc = new Calculator();
    $this->assertEquals(5, $calc->add(2, 3));
}
```
###  3. 🧹 Use setUp() and tearDown() Wisely
Use setUp() for shared initialization to reduce repetition.

```php
protected function setUp(): void {
    $this->userService = new UserService();
}

```

### 4. 🔄 Mock External Dependencies
Mock services like mailers, databases, or APIs using PHPUnit’s built-in tools.

```php
$mailer = $this->createMock(Mailer::class);

```
5. 🧪 Test Both Success and Failure Scenarios
Write tests for:

- Valid input ("happy path")

- Invalid input

- Exceptions and edge cases

6. 📁 Organize Test Files Logically
- Mirror your source code folder structure inside tests/

```php
src/
  User/
    AuthService.php
tests/
  User/
    AuthServiceTest.php


```

7. 🔐 Avoid Testing Private Methods Directly
- Test private logic indirectly via public interfaces

8. 📈 Use Code Coverage to Improve Quality
- Generate coverage reports:

```bash
./vendor/bin/phpunit --coverage-html coverage/

```


- Focus on meaningful coverage (critical logic), not just 100%

9. 📋 Use Data Providers for Repeated Inputs
- Test a function against multiple datasets cleanly

```php
/**
 * @dataProvider additionProvider
 */
public function testAdd($a, $b, $expected) {
    $this->assertEquals($expected, $a + $b);
}

public function additionProvider() {
    return [
        [1, 2, 3],
        [5, 5, 10],
        [-1, 1, 0]
    ];
}


```

10. 🚫 Avoid Test Order Dependency
- Each test must run independently.

- One failing test shouldn't affect others.


