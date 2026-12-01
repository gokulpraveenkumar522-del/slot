# Ex04 Time Table
## Date: 01-12-2026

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

```
<!DOCTYPE html>
<html>
<head>
    <title>My Time Table</title>
</head>
<body bgcolor="lightyellow">
   <center>
        <img src="./logo.png" alt="College Logo" width="400" height="100">

        <h1>SAVEETHA ENGINEERING COLLEGE</h1>
        <h2>SLOT TIME TABLE - GOKUL S P 26019369</h2>
    </center>

<h2 align="center">MY TIME TABLE</h2>

<table border="2" align="center" cellpadding="10" style="border-color: blue;">

<tr bgcolor="green">
    <th bgcolor="green">Day / Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
</tr>

<tr bgcolor="grey">
    <th bgcolor="green">8-9:30</th>
    <td>PYT</td>
    <td>PYT</td>
    <td>FCC</td>
    <td>Free Slot</td>
    <td>EDM</td>
    <td>Free Slot</td>
</tr>

<tr bgcolor="grey">
    <th bgcolor="green">9:45-11:15</th>
    <td>FCC</td>
    <td>C&M</td>
    <td>Free Slot</td>
    <td>Free Slot</td>
    <td>Free Slot</td>
    <td>FWAD</td>
</tr>

<tr bgcolor="orange">
    <th bgcolor="green">12-1</th>
    <td colspan="6" align="center">LUNCH</td>
</tr>

<tr bgcolor="grey">
    <th bgcolor="green">1:15-3</th>
    <td>Free Slot</td>
    <td>C&M</td>
    <td>PYT</td>
    <td>EDM</td>
    <td>FWAD</td>
    <td>FWAD</td>
</tr>

<tr bgcolor="grey">
    <th bgcolor="green">3-4:30</th>
    <td>CA</td>
    <td>Free Slot</td>
    <td>CA</td>
    <td>Free Slot</td>
    <td>Free Slot</td>
    <td>Free Slot</td>
</tr>

</table>


<br>

<table border="1" cellpadding="8" align="center">

<tr>
    <th>S.No</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
</tr>

<tr>
    <td>1</td>
    <td>19AI414</td>
    <td>Fundamentals of Web Application Development(FWAD)</td>
</tr>

<tr>
    <td>2</td>
    <td>19CS547</td>
    <td>Fundamentals of CryptoCurrency(FCC)</td>
</tr>

<tr>
    <td>3</td>
    <td>19MA201</td>
    <td>Calculus And Matrix  Algebra(C&M)</td>
</tr>

<tr>
    <td>4</td>
    <td>19AI301</td>
    <td>PYTHON(PYT)</td>
</tr>

<tr>
    <td>5</td>
    <td>19CS305</td>
    <td>Computer  Architecture(CA)</td>
</tr>

<tr>
    <td>6</td>
    <td>19EY701</td>
    <td>Engineering Design and Modelling(EDM)</td>
</tr>

</table>


</body>
</html>

```


## OUTPUT



![alt text](<Screenshot (17).png>)

![alt text](<gokul/myapp/static/Screenshot (18).png>)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
