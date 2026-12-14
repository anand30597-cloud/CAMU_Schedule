# Ex08 CAMU Schedule using Bootstrap
## Date:14/12/2026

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
time.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Slot Time Table</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        .slot-time {
            background-color: #fff3cd;
            font-weight: 600;
        }

        .slot-free {
            background-color: #e9ecef;
            color: #495057;
        }

        .slot-lunch {
            background-color: #ffe5b4;
            font-weight: 700;
            letter-spacing: 2px;
        }

        .slot-class {
            background-color: #cff4fc;
            font-weight: 500;
        }
    </style>
</head>
<body class="bg-light py-4">

    <div class="container text-center">
        <img src="/static/logo.png" alt="College Logo" class="img-fluid mb-3" style="max-height: 100px; width: auto;">

        <h2 class="fw-bold mb-1">SAVEETHA ENGINEERING COLLEGE</h2>
        <h4 class="text-secondary mb-1">SLOT TIME TABLE</h4>
        <h5 class="fw-semibold mb-4">ANAND C (26018110)</h5>

        <div class="table-responsive shadow-sm rounded mb-5">
            <table class="table table-bordered align-middle text-center mb-0">
                <thead class="table-warning">
                    <tr>
                        <th scope="col">Day/Time</th>
                        <th scope="col">Monday</th>
                        <th scope="col">Tuesday</th>
                        <th scope="col">Wednesday</th>
                        <th scope="col">Thursday</th>
                        <th scope="col">Friday</th>
                        <th scope="col">Saturday</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th scope="row" class="slot-time">8-9:30</th>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">CYBER LAW</td>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">SOFTWARE ENG.</td>
                        <td class="slot-class">PYTHON</td>
                    </tr>

                    <tr>
                        <th scope="row" class="slot-time">9:45-11:15</th>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">SOFTWARE ENG.</td>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">PYTHON</td>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">CAREER SKILLS</td>
                    </tr>

                    <tr>
                        <th scope="row" class="slot-time">11:15-1:15</th>
                        <td class="slot-lunch" colspan="6">LUNCH</td>
                    </tr>

                    <tr>
                        <th scope="row" class="slot-time">1:15-2:45</th>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">CYBER LAW</td>
                        <td class="slot-class">MENTOR MEET</td>
                        <td class="slot-class">FWAD</td>
                        <td class="slot-free">FREE SLOT</td>
                        <td class="slot-class">FWAD</td>
                    </tr>

                    <tr>
                        <th scope="row" class="slot-time">3-4:30</th>
                        <td class="slot-class">FWAD</td>
                        <td class="slot-class">PYTHON</td>
                        <td class="slot-class">MECHANICS</td>
                        <td class="slot-class">MECHANICS</td>
                        <td class="slot-class">DESIGN &amp; MODEL</td>
                        <td class="slot-class">DESIGN &amp; MODEL</td>
                    </tr>
                </tbody>
            </table>
        </div>

        <h4 class="fw-bold mb-3">SUBJECT DETAILS</h4>

        <div class="table-responsive shadow-sm rounded mx-auto" style="max-width: 850px;">
            <table class="table table-bordered table-hover align-middle text-center bg-white mb-0">
                <thead class="table-warning">
                    <tr>
                        <th scope="col">S.No</th>
                        <th scope="col">Subject Code</th>
                        <th scope="col">Subject Name</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>1</td>
                        <td>19AI302</td>
                        <td>Engineering Design and Modelling</td>
                    </tr>
                    <tr>
                        <td>2</td>
                        <td>19EY708</td>
                        <td>Career Development Skills</td>
                    </tr>
                    <tr>
                        <td>3</td>
                        <td>19AI303</td>
                        <td>Engineering Mechanics and Product Development</td>
                    </tr>
                    <tr>
                        <td>4</td>
                        <td>19CS418</td>
                        <td>Cyber Law and Compliance</td>
                    </tr>
                    <tr>
                        <td>5</td>
                        <td>19AI414</td>
                        <td>Fundamentals of Web Application Development</td>
                    </tr>
                    <tr>
                        <td>6</td>
                        <td>19AI301</td>
                        <td>Python Programming</td>
                    </tr>
                    <tr>
                        <td>7</td>
                        <td>19CS408</td>
                        <td>Software Engineering</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```


## OUTPUT:

![alt text](<Screenshot (60)-1.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
