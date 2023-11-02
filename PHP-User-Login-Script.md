# PHP User Login Script

This PHP script is designed to handle user login and is meant to be used as part of your GitHub project for user authentication. Below is an explanation of the script's purpose and functionality.

## Script Overview

This PHP script connects to a MySQL database and performs user login validation. It checks the user's provided email and password against a database of registered users. The script provides feedback to the user regarding the success or failure of the login attempt.

## Script Details

```php
<?php
// Database connection parameters
$host = "localhost";
$user = "root";
$pass = "";
$dbname = "sr_edu";

// Connect to MySQL
$mysqli = new mysqli($host, $user, $pass, $dbname);

// Check the connection
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

$email = $_POST['email'];
$password = $_POST['password'];

// Database connection here
$con = new mysqli("localhost", "root", "", "test");

if ($con->connect_error) {
    die("Failed to connect: " . $con->connect_error);
} else {
    $stmt = $con->prepare("SELECT * FROM registration WHERE email = ? AND password = ?");
    $stmt->bind_param("ss", $email, $password);
    $stmt->execute();
    $stmt_result = $stmt->get_result();

    if ($stmt_result->num_rows > 0) {
        echo "<h2>Login successful</h2>";
        // Add code to redirect to the user's profile or dashboard here
    } else {
        echo "<h2>Invalid Email or Password</h2>";
    }

    $stmt->close();
    $con->close();
}
?>
 ```

## Usage

To use this PHP script for user login, follow these steps:

1. **Customize the Database Connection Parameters**: Modify the database connection parameters (`$host`, `$user`, `$pass`, and `$dbname`) in the script to match your specific database configuration.

2. **Create an HTML Login Form**: Ensure that you have an HTML login form within your project. This form should collect user input for email and password. Make sure the form submits user data to this PHP script by setting the `action` attribute of the form tag to point to this script. For example:
    ```html
    <form action="login.php" method="post">
    ```

3. **Perform User Authentication**: This script connects to the database and validates the user's email and password against the "registration" table. Update the table name and column names in the SQL query as needed to match your database structure.

4. **Handle Login Outcomes**: Depending on the login outcome, the script will display a message to the user. If the login is successful, you can add code to redirect the user to their profile or dashboard. If the login fails, an "Invalid Email or Password" message is displayed.

5. **Enhance Security**: Ensure that you implement proper security measures to protect against security vulnerabilities. It's crucial to sanitize and validate user input as needed to prevent issues like SQL injection. Additionally, consider implementing password hashing for improved security. Storing plaintext passwords is not recommended for security reasons.

You can paste this content into your GitHub repository's README or a dedicated wiki page for clear and organized documentation.

