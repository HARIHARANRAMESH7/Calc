# Ex.06 Design of a Standard Calculator
## Date:5.12.26

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
<html>
    <head>
        <title>Calculator</title>
        <link rel="stylesheet"  href="styles.css">
        <script src="Cascript.js"> </script>
    </head>
    <body>
        <div class="container">
        <input type="text" disabled id="display">
        <br><br>
        <div class="parent">
        <div class="child">
         <button onclick="Append('1')">1</button>
        </div> 

        <div class="child">
         <button onclick="Append('2')">2</button>
        </div>
        <div class="child">
         <button onclick="Append('3')">3</button>
        </div>
        <div class="child">
         <button onclick="Append('+')">+</button>
        </div>
        </div>
        <br><br>
        <div class="parent">
        <div class="child">
         <button onclick="Append('4')">4</button>
        </div>
        <div class="child">
         <button onclick="Append('5')">5</button>
        </div>
        <div class="child">
         <button onclick="Append('6')">6</button>
        </div>
         <div class="child">
         <button onclick="Append('-')">-</button>
        </div>
        </div>
        <br><br>
        <div class="parent">
        <div class="child">
         <button onclick="Append('7')">7</button>
        </div>
        <div class="child">
         <button onclick="Append('8')">8</button>
        </div>
        <div class="child">
         <button onclick="Append('9')">9</button>
        </div>
         <div class="child">
         <button onclick="Append('*')">*</button>
        </div>
        </div>
        <br><br>
        <div class="parent">
        <div class="child">
         <button onclick="Append('0')">0</button>
        </div>
        <div class="child">
        </div>
         <button onclick="AllClear()">AC</button>
        <div class="child">
         <button onclick="Result()">=</button>
        </div>
         <div class="child">
         <button onclick="Append('/')">/</button>
        </div>
        </div>
    </body>
     <h1>R.Hariharan</h1>
     <h2>26007554</h2>
</html>

function Append(x)
{
    document.getElementById('display').value+=x;
}
function Result()
{
    var expr=document.getElementById('display').value;
    document.getElementById('display').value=eval(expr)
}
function AllClear()
{
    document.getElementById('display').value="0";
}

 .container
 {
    border: 5px solid rgb(255, 0, 0);
    width: 14%;
    padding: 10px;
    background: purple;
    border-radius: 10px;
 }
 button
 {
     border-radius: 50%;
     border: 2px solid gold;

 }
 .parent
 {
    display: flex;
    justify-content: space-evenly;
 }  

 ```

## OUTPUT:
![alt text](<Screenshot (59).png>)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
