# Ex02 Time Table
## Date: 22.10.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <center>
    <title>Semester Timetable</title>
    <img src="saveetha.jpg" style="height: 2%; width: 50%;">
    </center>

    <style>
        body {
            background: white;
        }

        table {
            width: 95%;
            margin: 10px auto;
            border-collapse: collapse;
            background: #fffdf2;
        }

        th, td {
            border: 1px solid #000;
            padding: 15px 8px;
            text-align: center;
        }

        th {
            background: #f5d98b;
        }

        td:first-child {
            background: #f9e9b9;
            font-weight: bold;
        }

        .free-slot {
            background: #fffdf2;
        }

        .mentor {
            background: #fce6a6;
        }

        .python {
            background: #d8f0dc;
        }

        .web {
            background: #e6dcfa;
        }

        .engineering {
            background: #f9dcd3;
        }

        .architecture {
            background: #dceafa;
        }

        .mechanics {
            background: #d9eeee;
        }

        .electrical {
            background: #fce2ed;
        }

    </style>
</head>

<body>

    <center>
        <h1>Semester Timetable</h1>
    </center>

    <table>
        <tr>
            <th>Day / Time</th>
            <th>8:00 - 9:30</th>
            <th>9:45 - 11:15</th>
            <th>11:30 - 12:15</th>
            <th>12:15 - 1:00</th>
            <th>1:15 - 2:45</th>
            <th>3:00 - 4:30</th>
        </tr>

        <tr>
            <td>Monday</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="python">Python Programming</td>
            <td class="python">Python Programming</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="free-slot">FREE SLOT</td>
        </tr>

        <tr>
            <td>Tuesday</td>
            <td class="engineering">Engineering Design and Modelling</td>
            <td class="engineering">Engineering Design and Modelling</td>
            <td class="engineering">Engineering Design and Modelling</td>
            <td class="mentor">Mentor Meet</td>
            <td class="web">Fundamentals of Web Application Development</td>
            <td class="python">Python Programming</td>
        </tr>

        <tr>
            <td>Wednesday</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="web">Fundamentals of Web Application Development</td>
        </tr>

        <tr>
            <td>Thursday</td>
            <td class="python">Python Programming</td>
            <td class="python">Python Programming</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="mentor">Mentor Meet</td>
            <td class="web">Fundamentals of Web Application Development</td>
            <td class="electrical">Basic Electrical, Electronics and Measurement Engineering</td>
        </tr>

        <tr>
            <td>Friday</td>
            <td class="architecture">Computer Architecture</td>
            <td class="architecture">Computer Architecture</td>
            <td class="mentor">Mentor Meet</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="free-slot">FREE SLOT</td>
        </tr>

        <tr>
            <td>Saturday</td>
            <td class="mechanics">Engineering Mechanics and Product Development</td>
            <td class="mechanics">Engineering Mechanics and Product Development</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="free-slot">FREE SLOT</td>
            <td class="architecture">Computer Architecture</td>
            <td class="free-slot">FREE SLOT</td>
        </tr>

    </table>

</body>
</html>


## OUTPUT

<img width="1912" height="783" alt="image" src="https://github.com/user-attachments/assets/69055c75-8fb9-4228-8c9d-49b034b1b2e4" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
