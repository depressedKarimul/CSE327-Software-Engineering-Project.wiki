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

/your-project-root 
├── /src # Main PHP source code files 
├── /tests # PHPUnit test files (create this folder) 
├── /database # Database files
├── /vendor # Composer dependencies 
├── composer.json # Composer config file


---

## ⚙️ Installation & Running Tests

### 1. 🛠 Install PHPUnit via Composer:

```bash
composer require --dev phpunit/phpunit
---
### 2. 🚀 Run the test file:

```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/PasswordResetTest.php





