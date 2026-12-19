# Ex.No:06 JavaScript Calculator
## Date: 14.12.2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background-color: lightblue;
        }

        .calculator {
            width: 300px;
            margin: 100px auto;
            padding: 20px;
            background: white;
            border-radius: 15px;
        }

        input {
            width: 90%;
            height: 40px;
            font-size: 22px;
            margin-bottom: 15px;
            text-align: right;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 4px;
            font-size: 20px;
            cursor: pointer;
            border-radius: 8px;
        }

        button:hover {
            background-color: lightblue;
        }
    </style>
</head>

<body>

<div class="calculator">

    <h2>Simple Calculator</h2>

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="deleteLast()">DEL</button>
    <button onclick="append('/')">/</button>
    <button onclick="append('*')">*</button>

    <br>

    <button onclick="append('7')">7</button>
    <button onclick="append('8')">8</button>
    <button onclick="append('9')">9</button>
    <button onclick="append('-')">-</button>

    <br>

    <button onclick="append('4')">4</button>
    <button onclick="append('5')">5</button>
    <button onclick="append('6')">6</button>
    <button onclick="append('+')">+</button>

    <br>

    <button onclick="append('1')">1</button>
    <button onclick="append('2')">2</button>
    <button onclick="append('3')">3</button>
    <button onclick="calculate()">=</button>

    <br>

    <button onclick="append('0')">0</button>
    <button onclick="append('.')">.</button>

</div>

<script>

    function append(value) {
        document.getElementById("display").value += value;
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }

    function deleteLast() {
        let display = document.getElementById("display");
        display.value = display.value.slice(0, -1);
    }

    function calculate() {
        let display = document.getElementById("display");

        try {
            if (!/^[0-9+\-*/.() ]+$/.test(display.value)) {
                throw new Error("Invalid");
            }

            display.value = Function(
                '"use strict"; return (' + display.value + ')'
            )();

        } catch {
            display.value = "Error";
        }
    }

</script>

</body>
</html>

```

## OUTPUT
<img width="548" height="482" alt="image" src="https://github.com/user-attachments/assets/4da48e08-3fd0-4987-b7c7-885cf3a11755" />

<img width="477" height="486" alt="image" src="https://github.com/user-attachments/assets/ba9a6f26-8a18-41ad-898d-58ecba84f20f" />

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
