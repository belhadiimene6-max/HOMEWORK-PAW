//implemented by Hadjer Benalkama

Use Case: 

We can use AJAX to display the number of students who are present and absent during a session.

When the professor clicks the "Show Attendance Statistics"button, the browser sends an AJAX request to the server.

The server calculates the number of present and absent students and sends the results back to the browser.

The statistics are displayed on the page without reloading it.

Benefits for the user:
- The professor can see attendance statistics quickly.
- The page does not need to be reloaded.
- The information can be updated whenever the professor clicks the button.

// jQuery Code

// HTML


<button id="showStats">Show Attendance Statistics</button>

<p id="result"></p>


// jQuery (AJAX)


$(document).ready(function() {

    $("#showStats").click(function() {

        $.ajax({
            url: "attendance.php",
            type: "GET",
            dataType: "json",

            success: function(data) {

                $("#result").html(
                    "Present Students: " + data.present +
                    "<br>Absent Students: " + data.absent
                );

            },

            error: function() {
                $("#result").html("Error loading attendance statistics.");
            }
        });

    });

});
```

// PHP (Server Side)

<?php

$conn = mysqli_connect("localhost", "root", "", "university");

$sql = "SELECT
        SUM(present = 1) AS present,
        SUM(present = 0) AS absent
        FROM attendance";

$result = mysqli_query($conn, $sql);

$data = mysqli_fetch_assoc($result);

echo json_encode($data);

mysqli_close($conn);

?>
