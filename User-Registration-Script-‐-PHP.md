# PHP User Registration Script for GitHub

This PHP script is designed to handle user registration and is meant to be used as part of your GitHub project for managing user data. Below is an explanation of the script's purpose and functionality.

## Script Overview

This PHP script connects to a MySQL database and inserts user registration data into the database. It processes the data received from an HTML registration form and performs the following tasks:

1. Establishes a connection to a MySQL database.
2. Retrieves user registration data from the HTML form (name, email, password, date of birth, contact, and profile image).
3. Inserts the user data into the database table.
4. Provides feedback to the user, indicating whether the registration was successful or if an error occurred.

## Script Details

```php
<?php
// Database connection parameters
$host = "localhost";
$user = "root";
$pass = "";
$dbname = "sr_edu";

// Connect to MySQL
$mysqli = new mysqli($host, $user, pass, $dbname);

// Check the connection
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// Retrieve user data from the form (make sure to validate/sanitize data)
$name = $_POST['name'];
$email = $_POST['email'];
$password = $_POST['password'];
$dob = $_POST['dob'];
$contact = $_POST['contact'];
$profileImage = $_POST['profile_image'];

// Insert user data into the database
$sql = "INSERT INTO user1 (name, email, password, dob, contact, profile_image) VALUES (?, ?, ?, ?, ?, ?)";
$stmt = $mysqli->prepare($sql);
$stmt->bind_param("ssssss", $name, $email, $password, $dob, $contact, $profileImage);

if ($stmt->execute()) {
    echo "User registration successful!";
} else {
    echo "Error: " . $stmt->error;
}

$stmt->close();
$mysqli->close();
?>

## Usage

To use this PHP script, follow these steps:

1. **Customize the Database Connection Parameters**: Modify the following database connection parameters in the script to match your specific database configuration:
    - `$host`: Set it to your database server hostname or IP address.
    - `$user`: Provide the username for connecting to the database.
    - `$pass`: Specify the corresponding password for the database user.
    - `$dbname`: Set the name of the database you intend to use for user registration.

2. **Create an HTML Registration Form**: Ensure that you have an HTML registration form within your project. Make sure this form submits user data to this PHP script by setting the `action` attribute of the form tag to point to this script. For example:
    ```html
    <form action="register.php" method="post">
    ```

3. **Validate and Sanitize User Input**: Implement input validation and data sanitization in your PHP script to prevent security vulnerabilities, such as SQL injection. Ensure that the user data is properly validated and sanitized before inserting it into the database. You can use PHP functions like `filter_var()` and prepared statements to enhance security.

4. **Create a Database Table**: Set up a database table to store user data. In this example, the table is named "user1." The table should have appropriate columns that correspond to the user data fields you're collecting, such as name, email, password, etc.

5. **Replace Form Field Names**: Update the `$_POST` array keys with the actual form field names used in your HTML registration form. Ensure that the keys match the `name` attributes of the form input fields.

6. **Upload the PHP Script**: Upload this PHP script to your web server or hosting environment where your project is hosted. Ensure that the PHP environment is properly configured on your server.

7. **Run the Registration**: After completing the above steps, your PHP script will handle user registration. It will insert user data into the specified database table. If the registration is successful, the script will display a "User registration successful!" message to the user. In case of any errors, an error message will be shown.

Ensure you have proper security measures in place, such as input validation, to protect against security vulnerabilities, and consider implementing password hashing for improved security.
