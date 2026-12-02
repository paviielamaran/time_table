# Ex04 Time Table
# Date:02/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        table,tr,th,td{
            border: 3px, solid rgb(26, 4, 78);
            border-collapse: auto;
            padding: 5px;
        }
        table{
            margin-left: auto;
            margin-right: auto;
            height: 250px;
            width: 800px;
         
        }

        body {
            background-color: #DDE5D5;
            font-family: Georgia;
        }
        h2 {
            color: #315C45;
            text-align: center;
        }
        table {
            background-color: #FFFDF5;
            border: 3px solid #668B72;
            border-collapse: separate;
            border-spacing: 3px;
            margin: auto;
        }
        th {
            background-color: #527D65;
            color: white;
            padding: 12px;
        }
        td {
            background-color: #F4F0E3;
            color: #293D30;
            padding: 12px;
        }
        tr:nth-child(even) td {
            background-color: #DCE8D8;
        }
        td:first-child {
            background-color: #9DB99A;
            color: #203C2B;
            font-weight: bold;
        }
    </style>
</head>
<body>
  
    <center> 
        <img src="C:\Users\acer\Documents\web\experiments\EXPERIMENT 4\sec-logo-01as.png"  width="800"  height="300"   alt="logo">
    </center>
    <table>
        <caption><h2><b>SLOT TIMETABLE -  PAVITHRA.E  (26018107) </b></h2></caption>
        <tr>
            <th>Day/ Time</th>
            <th>8:00 to 9:30</th>
            <th>9:45 to 11:15</th>
            <th>11:15 to 12:15</th>
            <th>12:15 to 1:00</th>
            <th>1:15 to 2:45</th>
            <th>3:00 to 4:30</th>
        </tr>
        <tr>
            <td><b>Monday</b></td>
            <td>FWAD</td>
            <td>BEEE</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>Free Slot</td>
            <td>CA</td>
        </tr>
        <tr>
            <td><b>Tuesday</b></td>
            <td>FWAD</td>
            <td>CDS</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>SE</td>
            <td>FREE SLOT</td>
        </tr>
        <tr>
            <td><b>Wednesday</b></td>
            <td>SNM</td>
            <td>Free Slot</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>Free Slot</td>
            <td>PYTHON</td>
        </tr>
        <tr>
            <td><b>Thursday</b></td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>EDM</td>
            <td>CA</td>
        </tr>
           <tr>
            <td><b>Friday</b></td>
            <td>EDM</td>
            <td>Free Slot</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>SE</td>
            <td>PYTHON</td>
        </tr>
        <tr>
            <td><b>Saturday</b></td>
            <td>SNM</td>
            <td>Free Slot</td>
            <td>LUNCH</td>
            <td>MENTOR MEET</td>
            <td>FWAD</td>
            <td>PYTHON</td>
        </tr>
    </table>
    <br>


    <table>
        <tr>
            <th>S.No</th>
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
            <td>19AI301</td>
            <td>Python Programming (PP)</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling (EDM)</td>
        </tr>
        <tr>
            <td>4.</td>
            <td>19CS408</td>
            <td>Software Engineering (SE)</td>
        </tr>
        <tr>
            <td>5.</td>
            <td>19CS305</td>
            <td>Computer Architecture (CA)</td>
        </tr>
        <tr>
            <td>6.</td>
            <td>19MA211</td>
            <td>Statistics and Numerical Methods (SNM)</td>
        </tr>
        <tr>
            <td>7.</td>
            <td>19EE305</td>
            <td>Basic Electrical,Electronics and Measurement Engineering (BEEE)</td>
        </tr>
        <tr>
            <td>8.</td>
            <td>19EY708</td>
            <td>Career Development Skills (CDS)</td>
        </tr>
    </table>
    <br>
    <br>

</body>
</html>
```
# OUTPUT

![alt text](<Screenshot 2026-12-02 180330.png>)
# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
