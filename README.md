# Python_Assignment_3_While-Loop_For-Loop_and_Function
Python assignment demonstrating while loops, for loops, control statements, and user-defined functions through a Number Guessing Game, Multiplication Table Generator, and BMI Calculator using Python in Jupyter Notebook.


## Overview

This repository contains Python Assignment 3, completed using **Jupyter Notebook**, focusing on While Loops, For Loops, Control Statements, and User-Defined Functions.

The assignment consists of three practical programming tasks designed to strengthen fundamental Python programming concepts, logical thinking, and problem-solving skills.

## Assignment Objectives

The assignment covers the following three tasks:

### 1. Number Guessing Game – While Loop & Control Statements

Developed an interactive number guessing game using a `while` loop.

**Implementation:**
- Generated a random integer between 1 and 10 using the `random` module and `randint()`.
- Initialized the maximum number of valid attempts to 3.
- Used conditional statements (`if`, `elif`, and `else`) to evaluate user guesses.
- Implemented `continue` to skip invalid out-of-range guesses without reducing the available attempts.
- Used `break` to terminate the loop when the correct number is guessed.
- Applied `else` with the while loop to display a message when all attempts are exhausted.

**Key Concepts:** `import`, `random.randint()`, `while`, `if-elif-else`, `break`, `continue`, and `while-else`.

### 2. Multiplication Table Generator – For Loop

Developed a program to generate the multiplication table of a user-provided number from 1 to 10.

**Implementation:**
- Collected a number from the user using `input()` and converted it into an integer using `int()`.
- Used a `for` loop with `range(1, 11)` to iterate through numbers 1 to 10.
- Calculated the product during each iteration.
- Displayed the multiplication table in the specified format.

**Calculation Formula:**

`Result = Number × Iteration`

**Key Concepts:** `for` loop, `range()`, `input()`, `int()`, multiplication operator (`*`), and `print()`.

### 3. BMI Calculator – User-Defined Function

Developed a BMI Calculator using a user-defined function named `calculate_bmi(weight, height)`.

**Implementation:**
- Defined a function using the `def` keyword.
- Accepted weight and height as function parameters.
- Collected user inputs using `input()` and converted them into decimal values using `float()`.
- Calculated BMI using the given mathematical formula.
- Used `return` to return the calculated BMI.
- Called the function and displayed the result formatted to two decimal places.

**BMI Formula:**

`BMI = Weight (kg) / Height (m)²`

**Python Calculation:**

`bmi = weight / (height ** 2)`

**Key Concepts:** `def`, function parameters, function calling, `return`, `float()`, division (`/`), exponentiation (`**`), and `format()`.

## Technologies Used

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Python Modules:** random
- **Concepts:** Loops, conditional statements, control flow, functions, user input, and arithmetic operations.

## Execution and Results

All three programs were executed and their outputs were verified in Jupyter Notebook.

| Task | Test Input | Result |
|---|---|---|
| Number Guessing Game | Guesses: 10, 8, 7 | Attempts exhausted; correct number revealed as 1 |
| Multiplication Table | Number: 6 | Table generated from 6 × 1 to 6 × 10 |
| BMI Calculator | Weight: 62 kg, Height: 1.62 m | BMI: 23.62 |

## Learning Outcomes

Through this assignment, I gained practical experience in:

- Implementing while and for loops to automate repetitive tasks.
- Applying conditional statements to control program execution.
- Understanding the differences between `break`, `continue`, and `else` in loops.
- Generating sequences using the `range()` function.
- Creating and calling reusable user-defined functions.
- Working with user inputs, data type conversions, and mathematical operations.
- Developing logical thinking and structured problem-solving skills.

## Repository Structure

```text
Python-Fundamentals-Assignment-03/
│
├── Python_Assignment_3.ipynb
├── Python_Assignment_3_Professional_Documentation
└── README.md
```

## Conclusion

This assignment provided hands-on practice in fundamental Python programming concepts through three practical applications. It helped strengthen my understanding of loops, control statements, functions, and mathematical operations while developing structured and logical approaches to solving programming problems.
