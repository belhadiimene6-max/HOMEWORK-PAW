implemented by Mouhoub Hiba A4 Mekhazni Melissa A4
Exercise 5:
file: professor_session.php
<?php
session_start();
if (!isset($_SESSION[‘user_id’]) ||
!isset($_SESSION[‘username’]) ||
!isset($_SESSION[‘role’])) {
header(“Location: login.php “);
exit();
}
if ($_SESSION[‘role’] != ‘prof’) {
if ($_SESSION[‘role’] == ‘student’) {
header(“ Location: student.php “);
}
else if ($_SESSION[‘role’] == ‘admin’) {
header(“Location: admin.php “);
}
exit();
}
echo “Welcome Professor!”;
?>