EX-04 Slot Time Table using CSS and HTML

AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

PROGRAM
~~~~

<!DOCTYPE html>
<html>
<head>
    <title>College Time Table</title>

    <style>
        body {
            font-family: "Times New Roman";
        }

        .heading {
            text-align: center;
            color: darkblue;
        }

        h3, h4 {
            text-align: center;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: center;
        }

        .timetable th {
            background-color: yellow;
            border: 2px solid green;
            padding: 8px;
        }

        .timetable td {
            background-color: cyan;
            border: 2px solid green;
            padding: 8px;
        }

        .time {
            background-color: yellow !important;
            font-weight: bold;
        }

        .lunch {
            letter-spacing: 5px;
            font-weight: bold;
        }

        .subjects th, .subjects td {
            border: 1px solid gray;
            padding: 5px;
        }

        .subjects th {
            background-color: white;
        }

        .subjects td {
            text-align: left;
        }
    </style>
</head>

<body>

    <div class="heading">
        <h1>SAVEETHA ENGINEERING COLLEGE</h1>
        <h4>Approved by AICTE | Affiliated to Anna University</h4>
        <h4>TNEA CODE: 1216</h4>
    </div>

    <h3>SLOT TIME TABLE - ETHAYA E (26018330)</h3>

    <table class="timetable">

        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>

        <tr>
            <td class="time">8-10</td>
            <td colspan="3">FREE SLOT</td>
            <td>PHY</td>
            <td>CHE</td>
        </tr>

        <tr>
            <td class="time">10-12</td>
            <td>GER</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td>FWAD</td>
            <td>PHY</td>
        </tr>

        <tr>
            <td class="time">12-1</td>
            <td colspan="5" class="lunch">LUNCH</td>
        </tr>

        <tr>
            <td class="time">1-3</td>
            <td colspan="2">FREE SLOT</td>
            <td>MAT</td>
            <td>MAT</td>
            <td>SS</td>
        </tr>

        <tr>
            <td class="time">3-5</td>
            <td colspan="2">FREE SLOT</td>
            <td>GER</td>
            <td>CHE</td>
            <td>FWAD</td>
        </tr>

    </table>

    <br><br>

    <table class="subjects">

        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>19EN612</td>
            <td>German Basic (GER)</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>19PH206</td>
            <td>Physics for Information Technology (PHY)</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>19CY205</td>
            <td>Principles of Chemistry in Engineering (CHE)</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra (MAT)</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>19EY701</td>
            <td>Soft Skills (SS)</td>
        </tr>

    </table>

</body>
</html>


~~~~

OUTPUT
<img width="1355" height="1160" alt="image" src="https://github.com/user-attachments/assets/21185b9d-78a5-407c-9e43-cf37f9ff2496" />

RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.


