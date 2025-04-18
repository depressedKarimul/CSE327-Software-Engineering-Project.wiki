# Coding Standard

## 1. Naming Convention

### General Naming

**Example:**  
In our project, we use descriptive names for files and variables.

- **File:** `login.php`, `student-dashboard/student.php`
- **Variable:** `$email`, `$studentId`

### Packages & Modules

**Example:**  
The project organizes code in clear directories, such as `google-verification` and `student-dashboard`.

### Classes

**Example:**  
Our project doesn't use many classes, but a possible class example could be:

```php
class UserModel {
    public $userId;
    public $userName;
}
```

### Variables
**Example:**
```php
// Variables in snake_case
$exam_roll = "12345";
$student_id = 6789;
```
### Methods
**Example:**

```php
// Method in snake_case
function send_otp($phoneNumber) {
    // logic to send OTP
}

```
### Functions
**Example:**

```php
// Function names in camelCase
function sendOtp($phoneNumber) {
    // Function logic to send OTP
}

}
```


## 2. Code Layout

### Indentation
**Example:**
Your project uses 4 spaces per indentation level. Here's an example from student.php:


```php
if ($status == 'active') {
    echo "Active student";
}

}
```
### Maximum Line Length and Line Break
**Example:** 
Avoid long lines exceeding 79 characters:
```php
public function testAddReturnsCorrectSum() {
   $query = "SELECT * FROM users WHERE email = :email AND status = :status";

```
### Blank Lines
**Example:** 
We've used blank lines for separating functions and methods:

```php
function sendOtp($phoneNumber) {
    // logic to send OTP
}

function verifyOtp($otp) {
    // logic to verify OTP
}
}
```


## 3. Consistency
**Example:** 
Our project maintains consistent variable and function naming conventions, such as using snake_case for variables and camelCase for function names:

```php

$userName = "John Doe";  // Variable

function verifyOtp($otp) {  // Function
    // logic
}
```

## 4. Comments and Documentation
### Function Documentation
**Example:** 
In our google-verification/verify_otp.php file:

```php

/**
 * Verifies the OTP sent to the user.
 *
 * @param string $otp OTP entered by the user.
 * @return bool Returns true if OTP is valid, false otherwise.
 */
function verifyOtp($otp) {
    return $otp == '123456';
}
```

### Inline Comments
**Example:** 
Inline comments can be found in places like student.php:



```php
// Checking if student is active
if ($studentStatus == 'active') {
    echo "Welcome, Active Student!";
}

```
## 5. Formatting and Indentation
### Consistent Formatting
**Example:** 
Our project uses consistent formatting, including spaces around operators:

```php
$message = "Welcome, " . $userName;

```

## 6. Error Handling
**Example:** 
In the google-verification files, it would be beneficial to handle errors using try-catch blocks:
```php

try {
    $pdo = new PDO($dsn, $username, $password);
} catch (PDOException $e) {
    echo 'Connection failed: ' . $e->getMessage();
}

```

## 7. Security Practices
### SQL Injection Protection
**Example:**

Instead of direct SQL queries, use prepared statements:
```php


$stmt = $pdo->prepare("SELECT * FROM users WHERE email = :email");
$stmt->bindParam(':email', $email, PDO::PARAM_STR);
$stmt->execute();

```

### XSS Protection
**Example:** 
We can prevent XSS by escaping user input before rendering it in HTML:
```php

echo htmlspecialchars($userInput, ENT_QUOTES, 'UTF-8');

```


### Password Handling
**Example:** 
For secure password storage:
```php

$hashedPassword = password_hash($password, PASSWORD_DEFAULT);

```


## 8. Database Interaction Standards
**Example:** 
The project uses PDO (PHP Data Objects) for database interaction and prepared statements:
```php


$stmt = $pdo->prepare("INSERT INTO users (email, password) VALUES (:email, :password)");
$stmt->bindParam(':email', $email);
$stmt->bindParam(':password', $hashedPassword);
$stmt->execute();

```

## 9. Code Modularity and Separation of Concerns
**Example:** 
Our project could separate logic into functions or methods to improve modularity. For instance:

```php
// Separate function to handle OTP sending
function sendOtp($phoneNumber) {
    // OTP sending logic
}

// Call the function
sendOtp($phoneNumber);

```
