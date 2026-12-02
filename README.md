# Awp
Awp

  
<!-- =====================================================
PRACTICAL 1: CREATE RESUME USING HTML AND CSS
===================================================== -->

<!DOCTYPE html>
<!-- Browser ko batata hai ki hum HTML5 use kar rahe hain -->
<html lang="en">
<head>
    <!-- Characters aur symbols ko properly display karta hai -->
    <meta charset="UTF-8">

    <!-- Page ka title browser tab mein show hota hai -->
    <title>My Resume</title>

    <!-- CSS resume ka design set karta hai -->
    <style>
        body {
            font-family: Arial;
            background-color: lightgray;
        }

        /* Resume ko center mein white box banaya */
        .resume {
            width: 600px;
            margin: auto;
            background: white;
            padding: 20px;
        }

        /* Main heading ka design */
        h1 {
            color: blue;
            text-align: center;
        }

        h2 {
            color: darkblue;
            border-bottom: 1px solid gray;
        }
    </style>
</head>

<body>
    <!-- Resume ka main container -->
    <div class="resume">

        <h1>Akshra Singh</h1>

        <!-- Contact details -->
        <p>Email: your-email@example.com</p>
        <p>Phone: Your Phone Number</p>

        <!-- Career objective -->
        <h2>Career Objective</h2>
        <p>To become a Software Engineer.</p>

        <!-- Education details -->
        <h2>Education</h2>
        <p>B.Tech Computer Science Engineering - PCU Pune</p>

        <!-- Technical skills -->
        <h2>Skills</h2>
        <p>C++, HTML, CSS, JavaScript, React, Node.js, SQL</p>

        <!-- Project details -->
        <h2>Projects</h2>
        <p>CampusCart - Student Marketplace Web Application</p>

        <!-- Achievements -->
        <h2>Achievements</h2>
        <p>Technical Head - PCU R&D Club</p>

    </div>
</body>
</html>


<!-- =====================================================
PRACTICAL 2: LOGIN PAGE USING HTML, CSS AND BOOTSTRAP
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <!-- Website ko mobile responsive banata hai -->
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Login Page</title>

    <!-- Bootstrap CSS library connect ki -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <!-- Container content ko center mein rakhta hai -->
    <div class="container mt-5">

        <!-- Card login form ko box mein display karta hai -->
        <div class="card p-4 mx-auto" style="max-width:400px">

            <h2 class="text-center">Login</h2>

            <form>

                <!-- Email enter karne ka input -->
                <input type="email" class="form-control mb-3"
                placeholder="Enter Email" required>

                <!-- Password enter karne ka input -->
                <input type="password" class="form-control mb-3"
                placeholder="Enter Password" required>

                <!-- Remember Me checkbox -->
                <input type="checkbox" id="remember">
                <label for="remember">Remember Me</label>

                <br><br>

                <!-- Login form submit button -->
                <button type="submit" class="btn btn-primary w-100">
                    Login
                </button>

                <!-- Forgot password link -->
                <a href="#">Forgot Password?</a>

            </form>
        </div>
    </div>

</body>
</html>


<!-- =====================================================
PRACTICAL 3: FEEDBACK FORM USING HTML, CSS AND BOOTSTRAP
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <!-- Responsive website ke liye viewport -->
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Feedback Form</title>

    <!-- Bootstrap CSS connect ki -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <div class="container mt-5">

        <!-- Feedback form ka card -->
        <div class="card p-4">

            <h2>Feedback Form</h2>

            <form>

                <!-- User ka naam -->
                <input type="text" class="form-control mb-3"
                placeholder="Enter Name" required>

                <!-- User ka email -->
                <input type="email" class="form-control mb-3"
                placeholder="Enter Email" required>

                <!-- Rating select karne ka dropdown -->
                <select class="form-select mb-3">
                    <option>Select Rating</option>
                    <option>Excellent</option>
                    <option>Good</option>
                    <option>Average</option>
                    <option>Poor</option>
                </select>

                <!-- Feedback aur comments likhne ka area -->
                <textarea class="form-control mb-3"
                placeholder="Enter Feedback"></textarea>

                <!-- Form submit button -->
                <button type="submit" class="btn btn-success">
                    Submit
                </button>

            </form>
        </div>
    </div>

</body>
</html>


<!-- =====================================================
PRACTICAL 4: AJAX USING XMLHTTPREQUEST
FETCHING REMOTE DATA
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
    <title>AJAX Example</title>
</head>

<body>

    <h2>AJAX Data Fetching</h2>

    <!-- Button click karne par getData function chalega -->
    <button onclick="getData()">Fetch Data</button>

    <!-- Server se aaya data yahan display hoga -->
    <p id="result"></p>

    <script>

        function getData() {

            // XMLHttpRequest server se data lene ke liye object hai
            let xhr = new XMLHttpRequest();

            // GET request ka URL set kiya
            xhr.open(
                "GET",
                "https://jsonplaceholder.typicode.com/posts/1",
                true
            );

            // Server ka response aane par ye function execute hoga
            xhr.onload = function() {

                // Status 200 ka matlab request successful hai
                if (xhr.status == 200) {

                    // JSON response ko JavaScript object mein convert kiya
                    let data = JSON.parse(xhr.responseText);

                    // Server se aaya title webpage par display kiya
                    document.getElementById("result").innerHTML =
                    data.title;

                } else {

                    // Request fail hone par error message
                    document.getElementById("result").innerHTML =
                    "Error Loading Data";
                }
            };

            // Request server ko send ki
            xhr.send();
        }

    </script>

</body>
</html>


<!-- =====================================================
PRACTICAL 5: FORM VALIDATION USING JAVASCRIPT
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
    <title>Form Validation</title>
</head>

<body>

    <h2>Registration Form</h2>

    <!-- Submit hone par validate function call hoga -->
    <form onsubmit="return validateForm()">

        <!-- Name input -->
        <input type="text" id="name" placeholder="Enter Name">
        <br><br>

        <!-- Email input -->
        <input type="text" id="email" placeholder="Enter Email">
        <br><br>

        <!-- Password input -->
        <input type="password" id="password" placeholder="Enter Password">
        <br><br>

        <button type="submit">Submit</button>

    </form>

    <!-- Validation message display karne ke liye -->
    <p id="result"></p>

    <script>

        function validateForm() {

            // Input fields ki values read ki
            let name = document.getElementById("name").value;
            let email = document.getElementById("email").value;
            let password = document.getElementById("password").value;

            // Check kiya koi field empty toh nahi
            if (name == "" || email == "" || password == "") {
                alert("All fields are required");
                return false;
            }

            // Email mein @ aur . hona chahiye
            if (!email.includes("@") || !email.includes(".")) {
                alert("Enter valid email");
                return false;
            }

            // Password minimum 6 characters ka hona chahiye
            if (password.length < 6) {
                alert("Password must be at least 6 characters");
                return false;
            }

            // Saari conditions sahi hone par success message
            document.getElementById("result").innerHTML =
            "Form Submitted Successfully";

            // Demo mein page reload hone se rokta hai
            return false;
        }

    </script>

</body>
</html>


<!-- =====================================================
PRACTICAL 6: AREA OF TRIANGLE USING JAVASCRIPT
AND GITHUB VERSION CONTROL COMMANDS
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
    <title>Area of Triangle</title>
</head>

<body>

    <h2>Calculate Area of Triangle</h2>

    <!-- Triangle ki base input -->
    <input type="number" id="base" placeholder="Enter Base">

    <!-- Triangle ki height input -->
    <input type="number" id="height" placeholder="Enter Height">

    <!-- Button click hone par function chalega -->
    <button onclick="calculateArea()">Calculate Area</button>

    <!-- Result display hoga -->
    <h3 id="result"></h3>

    <script>

        function calculateArea() {

            // Base aur height ki values number mein convert ki
            let b = Number(document.getElementById("base").value);
            let h = Number(document.getElementById("height").value);

            // Triangle ka formula: 1/2 * base * height
            let area = 0.5 * b * h;

            // Calculated area display kiya
            document.getElementById("result").innerHTML =
            "Area of Triangle = " + area;
        }

    </script>

</body>
</html>


<!-- GITHUB ACCOUNT AND REPOSITORY BANANE KE STEPS:

1. github.com open karo.
2. Sign Up par click karke account create karo.
3. Login karne ke baad New Repository par click karo.
4. Repository ka naam enter karo.
5. Public ya Private select karo.
6. Create Repository par click karo.

GIT COMMANDS:

git init
// Current folder mein Git repository initialize karta hai.

git add .
// Saari files staging area mein add karta hai.

git commit -m "First commit"
// Changes ka snapshot save karta hai.

git branch -M main
// Branch ka naam main set karta hai.

git remote add origin https://github.com/USERNAME/REPOSITORY.git
// Local project ko GitHub repository se connect karta hai.

git push -u origin main
// Local code ko GitHub par upload karta hai.

===================================================== -->


<!-- =====================================================
PRACTICAL 7: ADDITION OF TWO NUMBERS USING JAVASCRIPT
AND DOCKER CONTAINER ENVIRONMENT
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>
    <title>Addition Program</title>
</head>

<body>

    <h2>Addition of Two Numbers</h2>

    <!-- First number input -->
    <input type="number" id="num1" placeholder="First Number">

    <!-- Second number input -->
    <input type="number" id="num2" placeholder="Second Number">

    <!-- Addition function call -->
    <button onclick="addNumbers()">Add</button>

    <!-- Result display -->
    <h3 id="result"></h3>

    <script>

        function addNumbers() {

            // Dono input values ko number mein convert kiya
            let a = Number(document.getElementById("num1").value);
            let b = Number(document.getElementById("num2").value);

            // Dono numbers add kiye
            let sum = a + b;

            // Sum webpage par show kiya
            document.getElementById("result").innerHTML =
            "Addition = " + sum;
        }

    </script>

</body>
</html>


<!-- DOCKERFILE:

# Nginx ki lightweight image use ki
FROM nginx:alpine

# HTML file ko server ke folder mein copy kiya
COPY index.html /usr/share/nginx/html/index.html

# Container ka port 80 expose kiya
EXPOSE 80


DOCKER COMMANDS:

docker build -t addition-app .
// Docker image create karta hai.

docker run -d -p 8080:80 addition-app
// Container start karta hai aur port 8080 map karta hai.

docker ps
// Running containers show karta hai.

docker stop CONTAINER_ID
// Container stop karta hai.

===================================================== -->


<!-- =====================================================
PRACTICAL 8: MOVING TRAIN USING EVENT HANDLING
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>Moving Train</title>

    <style>

        /* Train ki initial position set ki */
        #train {
            position: relative;
            left: 0px;
            font-size: 35px;
        }

    </style>

</head>

<body>

    <h2>Moving Train</h2>

    <!-- Train ko represent karne wala element -->
    <div id="train">🚂 TRAIN</div>

    <!-- Start aur Stop buttons -->
    <button onclick="startTrain()">Start</button>
    <button onclick="stopTrain()">Stop</button>

    <script>

        // Train ki current position
        let position = 0;

        // Timer store karne ke liye variable
        let timer = null;

        function startTrain() {

            // Agar train already move kar rahi hai toh duplicate timer na chale
            if (timer !== null) return;

            // Har 100 milliseconds mein train move hogi
            timer = setInterval(function() {

                // Position 10 pixels increase ki
                position = position + 10;

                // Train ki left position update ki
                document.getElementById("train").style.left =
                position + "px";

                // 500 pixels ke baad train wapas start par
                if (position > 500) {
                    position = 0;
                }

            }, 100);
        }

        function stopTrain() {

            // setInterval ko stop kiya
            clearInterval(timer);

            // Timer variable reset kiya
            timer = null;
        }

    </script>

</body>
</html>


<!-- =====================================================
PRACTICAL 9: ANGULARJS TWO-WAY DATA BINDING
USING ng-model AND ng-bind
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>AngularJS Data Binding</title>

    <!-- AngularJS library connect ki -->
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>

</head>

<!-- ng-app AngularJS application start karta hai -->
<body ng-app="">

    <h2>Two Way Data Binding</h2>

    <!-- ng-model input ko name variable se connect karta hai -->
    <input type="text" ng-model="name" placeholder="Enter Your Name">

    <!-- ng-bind variable ki value display karta hai -->
    <h3>Hello <span ng-bind="name"></span></h3>

</body>
</html>


<!-- =====================================================
PRACTICAL 10: ANGULARJS ng-app AND ng-controller
TO DISPLAY WELCOME MESSAGE
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>AngularJS Welcome</title>

    <!-- AngularJS library include ki -->
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>

</head>

<!-- ng-app application ka naam define karta hai -->
<body ng-app="myApp">

    <!-- ng-controller controller ko div se connect karta hai -->
    <div ng-controller="myCtrl">

        <!-- AngularJS expression message display karta hai -->
        <h2>{{message}}</h2>

    </div>

    <script>

        // AngularJS module create kiya
        var app = angular.module("myApp", []);

        // Controller create kiya
        app.controller("myCtrl", function($scope) {

            // $scope variable data ko HTML se connect karta hai
            $scope.message = "Welcome to AngularJS!";

        });

    </script>

</body>
</html>


<!-- =====================================================
PRACTICAL 11: STUDENT INFORMATION AND SUBJECTS
USING TABLE WITH ng-repeat
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>Student Information</title>

    <!-- AngularJS library connect ki -->
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>

</head>

<!-- Application aur controller attach kiye -->
<body ng-app="myApp" ng-controller="myCtrl">

    <h2>Student Information</h2>

    <!-- Student details display karne ke liye table -->
    <table border="1" cellpadding="10">

        <!-- Table headings -->
        <tr>
            <th>Name</th>
            <th>Roll Number</th>
            <th>Subject</th>
        </tr>

        <!-- ng-repeat students array ke har element ki row banata hai -->
        <tr ng-repeat="s in students">

            <!-- Student ka name display -->
            <td>{{s.name}}</td>

            <!-- Student ka roll number display -->
            <td>{{s.roll}}</td>

            <!-- Student ka subject display -->
            <td>{{s.subject}}</td>

        </tr>

    </table>

    <script>

        // AngularJS module create kiya
        var app = angular.module("myApp", []);

        // Controller create kiya
        app.controller("myCtrl", function($scope) {

            // Students ka array banaya
            $scope.students = [

                {name: "Akshra", roll: 1, subject: "HTML"},

                {name: "Vaishnavi", roll: 2, subject: "JavaScript"},

                {name: "Raghav", roll: 3, subject: "AngularJS"}

            ];

        });

    </script>

</body>
</html>


<!-- =====================================================
PRACTICAL 12: ANGULARJS EXPRESSIONS WITH OBJECTS,
ARRAYS AND CALCULATIONS
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>AngularJS Expressions</title>

    <!-- AngularJS library connect ki -->
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>

</head>

<!-- AngularJS application aur controller -->
<body ng-app="myApp" ng-controller="myCtrl">

    <h2>AngularJS Expressions</h2>

    <!-- Object ki name property display -->
    <p>Name: {{student.name}}</p>

    <!-- Object ki age property display -->
    <p>Age: {{student.age}}</p>

    <!-- Array ka first element display -->
    <p>Subject 1: {{subjects[0]}}</p>

    <!-- Array ka second element display -->
    <p>Subject 2: {{subjects[1]}}</p>

    <!-- Addition expression -->
    <p>Addition: {{10 + 20}}</p>

    <!-- Subtraction expression -->
    <p>Subtraction: {{20 - 10}}</p>

    <!-- Multiplication expression -->
    <p>Multiplication: {{10 * 5}}</p>

    <!-- Division expression -->
    <p>Division: {{20 / 5}}</p>

    <script>

        // AngularJS module create kiya
        var app = angular.module("myApp", []);

        // Controller create kiya
        app.controller("myCtrl", function($scope) {

            // Student object define kiya
            $scope.student = {
                name: "Akshra",
                age: 21
            };

            // Subjects ka array define kiya
            $scope.subjects = ["HTML", "JavaScript"];

        });

    </script>

</body>
</html>


<!-- =====================================================
PRACTICAL 13: NODE.JS APPLICATION WHICH
SERVES A STATIC WEBSITE
===================================================== -->

<!-- FILE 1: index.html -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>Node.js Static Website</title>

</head>

<body>

    <h1>Welcome to My Website</h1>

    <p>This website is served using Node.js.</p>

</body>
</html>


<!-- FILE 2: server.js

// HTTP module server create karne ke liye import kiya
const http = require("http");

// File System module files read karne ke liye
const fs = require("fs");

// Path module correct file path banane ke liye
const path = require("path");

// HTTP server create kiya
const server = http.createServer((req, res) => {

    // index.html file read ki
    fs.readFile(path.join(__dirname, "index.html"), (err, data) => {

        // Agar file read nahi hui toh error show hoga
        if (err) {
            res.writeHead(500);
            res.end("Server Error");
            return;
        }

        // Status 200 successful response show karta hai
        // Content-Type browser ko batata hai ki response HTML hai
        res.writeHead(200, {"Content-Type": "text/html"});

        // HTML file ka data browser ko send kiya
        res.end(data);

    });

});

// Server ko port 3000 par start kiya
server.listen(3000, () => {

    console.log("Server running at http://localhost:3000");

});

RUN COMMAND:

node server.js

// Browser mein http://localhost:3000 open karo

===================================================== -->


<!-- =====================================================
PRACTICAL 14: FACTORIAL USING JAVASCRIPT
AND AWS DEPLOYMENT
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <title>Factorial Calculator</title>

</head>

<body>

    <h2>Factorial Calculator</h2>

    <!-- Number input lene ke liye -->
    <input type="number" id="num" placeholder="Enter Number">

    <!-- Button click hone par factorial function chalega -->
    <button onclick="findFactorial()">Calculate</button>

    <!-- Result display -->
    <h3 id="result"></h3>

    <script>

        function findFactorial() {

            // Input value ko number mein convert kiya
            let n = Number(document.getElementById("num").value);

            // Negative aur decimal numbers allow nahi hain
            if (!Number.isInteger(n) || n < 0 || n > 170) {

                document.getElementById("result").innerHTML =
                "Enter an integer between 0 and 170";

                return;
            }

            // Factorial ki initial value 1 hoti hai
            let fact = 1;

            // 1 se n tak numbers multiply karte hain
            for (let i = 1; i <= n; i++) {

                fact = fact * i;

            }

            // Final factorial display kiya
            document.getElementById("result").innerHTML =
            "Factorial = " + fact;

        }

    </script>

</body>
</html>


<!-- AWS ELASTIC BEANSTALK DEPLOYMENT STEPS:

1. AWS account mein login karo.
2. AWS Management Console open karo.
3. Elastic Beanstalk service search karo.
4. Create Application par click karo.
5. Application ka naam enter karo.
6. Environment platform select karo.
7. Application code upload karo.
8. Create Environment par click karo.
9. AWS application deploy karega.
10. Generated URL open karke website check karo.

AWS VPC BASIC STEPS:

1. AWS Console mein VPC service open karo.
2. Create VPC select karo.
3. VPC ka name aur IPv4 CIDR enter karo.
4. Create VPC par click karo.
5. Subnet create karo.
6. Internet Gateway create karke VPC se attach karo.
7. Route Table mein internet route configure karo.

===================================================== -->


<!-- =====================================================
PRACTICAL 15: RESPONSIVE CONTACT FORM USING
HTML, CSS AND BOOTSTRAP
===================================================== -->

<!DOCTYPE html>
<html lang="en">
<head>

    <meta charset="UTF-8">

    <!-- Website ko mobile responsive banata hai -->
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Contact Form</title>

    <!-- Bootstrap CSS library connect ki -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

</head>

<body class="bg-light">

    <!-- Container responsive layout aur spacing deta hai -->
    <div class="container mt-5">

        <!-- Card contact form ko box mein show karta hai -->
        <div class="card p-4 mx-auto" style="max-width:500px">

            <h2 class="text-center">Contact Us</h2>

            <form>

                <!-- Name input field -->
                <input type="text" class="form-control mb-3"
                placeholder="Enter Name" required>

                <!-- Email input field -->
                <input type="email" class="form-control mb-3"
                placeholder="Enter Email" required>

                <!-- Subject input field -->
                <input type="text" class="form-control mb-3"
                placeholder="Enter Subject" required>

                <!-- Message likhne ke liye textarea -->
                <textarea class="form-control mb-3"
                rows="4" placeholder="Enter Message" required></textarea>

                <!-- Submit button -->
                <button type="submit" class="btn btn-primary w-100">
                    Send Message
                </button>

            </form>

        </div>
    </div>

</body>
</html>
