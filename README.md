# Ex08 CAMU Schedule using Bootstrap
## Date:07.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>Slot Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        
        <br>
        <table class="table  table-bordered table-hover bg-success" >
        <caption><b>SLOT TIME TABLE-SURYA NARAYANA K R S (26017252)</b></caption>
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>8:00 TO 9:30</th>
                <th>9.30 TO 9:45</th>
                <th>9:45 TO 11:15</th>
                <th>11:15 TO 11:30</th>
                <th>11:30 TO 12:15</th>
                <th>12:15 TO 1:15</th>
                <th>1:15 TO 2:45</th>
                <th>2:45 TO 3:00</th>
                <th>3:00 TO 4:30</th>
            </tr>
            <tr>
                <th class="bg-primary">Monday</th>
                <th>Free preiod</th>
                <th>Break</th>
                <th><u>FWAD</u></th>
                <th >Break</th>
                <th>Mentor meet</th>
                <th >Lunch</th>
                <th>Free preiod</th>
                <th >Break</th>
                <th><u>DE</u></th>
            </tr>
            <tr>
                <th class="bg-primary">Tuesday</th>
                <th><u>EDM</u></th>
                <th >Break</th>
                <th><u>EDM</u></th>
                <th >Break</th>
                <th>Free</th>
                <th >Lunch</th>
                <th><u>FWAD</u></th>
                <th >Break</th>
                <th>Free preiod</th>
            </tr>
            <tr>
                <th class="bg-primary">Wednesday</th>
                <th><u>FWAD</u></th>
                <th >Break</th>
                <th>Free preiod</th>
                <th >Break</th>
                <th>Mentor meet</th>
                <th >Lunch</th>
                <th>Free preiod</th>
                <th >Break</th>
                <th><u>PP</u></th>
            </tr>
            <tr>
                <th class="bg-primary">Thursday</th>
                <th><u>PS</u></th>
                <th >Break</th>
                <th><u>PP</u></th>
                <th >Break</th>
                <th>Mentor meet</th>
                <th >Lunch</th>
                <th>Free preiod</th>
                <th >Break</th>
                <th><u>DE</u></th>
            </tr>
            <tr>
                <th class="bg-primary">Friday</th>
                <th><u>SNM(Math)</u></th>
                <th >Break</th>
                <th>Free preiod</th>
                <th >Break</th>
                <th>Mentor meet</th>
                <th >Lunch</th>
                <th>Free preiod</th>
                <th >Break</th>
                <th><u>BEEE</u></th>
            </tr>
            <tr>
                <th class="bg-primary">Saturday</th>
                <th><u>PP</u></th>
                <th >Break</th>
                <th><u>SNM(Math)</u></th>
                <th >Break</th>
                <th>Mentor meet</th>
                <th >Lunch</th>
                <th><u>PS</u></th>
                <th >Break</th>
                <th>Free preiod</th>
            </tr>
        </table>
        <br>
        <br>
        <table class="table table-bordered table-hover bg-warning" >
            <tr class="bg-primary">
                <th>S.NO</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <th class="bg-primary">1.</th>
                <th class="danger">19AI414</th>
                <th>Fundamentals of Web Application Development(FWAD)</th>
            </tr>
            <tr>
                <th class="bg-primary">2.</th>
                <th class="danger">19AI301</th>
                <th>Python Programming(PP)</th>
            </tr>
            <tr>
                <th class="bg-primary">3.</th>
                <th class="danger">19AI302</th>
                <th>Engineering Design and Modeling(EDM)</th>
            </tr>
            <tr>
                <th class="bg-primary">4.</th>
                <th class="danger">19EE404</th>
                <th>Digital Electronics(DE)</th>
            </tr>
            <tr>
                <th class="bg-primary">5.</th>
                <th class="danger">19MA211</th>
                <th>Statistics and Numerical Methods(SNM)</th>
            </tr>
            <tr>
                <th class="bg-primary">6.</th>
                <th class="danger">19EE305</th>
                <th>Basic Electrical, Electronics and Measurement Engineering(BEEE)</th>
            </tr>
            <tr>
                <th class="bg-primary">7.</th>
                <th class="danger">19EN105</th>
                <th>Public Speaking(PS)</th>
            </tr>
        </table>
    </body>
</html>


```


## OUTPUT:

![alt text](<Screenshot (86).png>)

![alt text](<Screenshot (87).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
