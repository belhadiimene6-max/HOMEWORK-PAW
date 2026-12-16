here is my file -          Imene Belhadi G01

-          Bessma El hamami G01

-          ISIL

1 -  Create our input fields inside An HTML file 

image<!DOCTYPE html>
 <html lang="en">
 <head>
 <meta charset="UTF-8">
 <title>Login - Attendance System</title>
 </head>
 <body>
 <h2>Login</h2>
 
 <form action="check_login.php" method="POST">
 <p>
 <label for="username">Username:</label>
 <input type="text" id="username" name="username" required>
 </p>
 
 <p>
 <label for="password">Password:</label>
 <input type="password" id="password" name="password" required>
 </p>
 
 <p>
 <button type="submit">Log In</button>
 </p>
 </form>
 </body>
 </html>

2 -in Our php file :

<?php

$dbLocalhost = mysqli_connect("localhost", "root", "")

    or die("Could not connect: " . mysqli_error($dbLocalhost));

mysqli_select_db($dbLocalhost, "attendance")

    or die("Could not find database: " . mysqli_error($dbLocalhost));

if ($_SERVER["REQUEST_METHOD"] !== "POST") {

    die("Invalid request method");

}

$username = isset($_POST["username"]) ? trim($_POST["username"]) : "";

$password = isset($_POST["password"]) ? $_POST["password"] : "";

if ($username === "" || $password === "") {

    die("<p>Invalid username or password</p>

<p><a href=\"login.php\">Back to login</a></p>");

}

$safeUsername = mysqli_real_escape_string($dbLocalhost, $username);

$query = "SELECT id, username, password, role FROM user_account WHERE username = '$safeUsername' LIMIT 1";

$dbRecords = mysqli_query($dbLocalhost, $query)

    or die("Problem reading table: " . mysqli_error($dbLocalhost));

$user = mysqli_fetch_assoc($dbRecords);

if ($user && password_verify($password, $user["password"])) {

    session_start();

    session_regenerate_id(true);

    $_SESSION["user_id"]  = $user["id"];

    $_SESSION["username"] = $user["username"];

    $_SESSION["role"]     = $user["role"];

    $role = strtolower(trim($user["role"]));

 if ($role === "student") {

        header("Location: student.php");

        exit;

    } elseif ($role === "professor") {

        header("Location: professor.php");

        exit;

    } elseif ($role === "administrator" || $role === "admin") {

        header("Location: admin.php");

        exit;

    } else {

        die("<p>Unknown user role.</p>");

    }

} else {

    echo "<p>Invalid username or password.</p>";

    echo "<p><a href=\"login.php\">Try again</a></p>";

}