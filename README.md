# BIC21203 Lab 5a – Server-Side Scripting (PHP)

## Student Information

- **Name:** Muhammad Muqry Haqimy Bin Mohd Azli
- **Matric Number:** CI250118
- **Course:** Bachelor of Computer Science
- **Year of Study:** Year 2
- **Subject:** BIC21203 – Web Development
- **Lab:** Lab 5a – Server-Side Scripting (PHP)

---

## Introduction

This repository contains my solutions for Lab 5a of BIC21203 Web Development. This lab focuses on server-side scripting using PHP combined with HTML to develop dynamic web pages.

The exercises cover PHP variables, associative arrays, foreach loops, and user-defined functions.

## Lab Objectives

- Understand how to use PHP scripting with HTML.
- Create and display variables using PHP.
- Store and display student information using associative arrays.
- Use foreach loops to display data dynamically in HTML tables.
- Create and call PHP functions to perform calculations.
- Understand basic server-side web development using PHP.

---

## Project Structure

```text
C:\xampp\htdocs\lab_5a\
│
├── Q1/
│   └── lab5a_q1.php
│
├── Q2/
│   └── lab5a_q2.php
│
├── Q3/
│   └── lab5a_q3.php
│
└── README.md
```

---

## Question 1 – Display Personal Details Using PHP Variables

### Description

Create a PHP webpage that uses variables to store personal information and displays the details in an HTML table.

### Personal Information

The webpage displays the following information:

- Name
- Matric Number
- Course
- Year of Study
- Address

### PHP Concepts Used

- PHP Variables
- Variable Declaration
- `echo` Statement
- PHP Embedded in HTML
- HTML Tables

### How to Run

1. Copy the `Q1` folder into the XAMPP `htdocs` directory.
2. Start the Apache server using XAMPP Control Panel.
3. Open a web browser.
4. Enter the following URL:

```text
http://localhost/Q1/lab5a_q1.php
```

5. The webpage will display personal details in an HTML table.

### Screenshot

#### Code
![Question 1 Code](screenshots/q1.png)

#### Output
![Question 1 Output](screenshots/q1out.png)

---

## Question 2 – Display Student Information Using Associative Arrays

### Description

Create a PHP associative array named `$students` containing information about three students.

Each student has three properties:

- Name
- Program
- Age

The `foreach` loop is used to retrieve and display each student's information in an HTML table.

### Student Data

| Name | Program | Age |
|---|---|---|
| Alice | BIP | 21 |
| Bob | BIS | 20 |
| Raju | BIT | 22 |

### PHP Concepts Used

- Associative Arrays
- Multidimensional Arrays
- `foreach` Loop
- `echo` Statement
- Dynamic HTML Table Generation

### How to Run

1. Copy the `Q2` folder into the XAMPP `htdocs` directory.
2. Make sure Apache is running.
3. Open a web browser.
4. Enter the following URL:

```text
http://localhost/Q2/lab5a_q2.php
```

5. The webpage will display all three students' information in an HTML table.

### Screenshot

#### Code
![Question 2 Code](screenshots/q2.png)

#### Output
![Question 2 Output](screenshots/q2out.png)

---

## Question 3 – Calculate Rectangle Area Using PHP Function

### Description

Create a PHP function named `calculateArea()` to calculate the area of a rectangle.

The function receives two parameters, width and height, multiplies both values, and returns the calculated area.

### Formula

```text
Area = Width × Height
```

### Example Calculation

- Width = 4
- Height = 2
- Area = 4 × 2 = 8

### PHP Concepts Used

- User-Defined Functions
- Function Parameters
- Return Statement
- Function Calling
- Arithmetic Operations
- PHP Variables

### How to Run

1. Copy the `Q3` folder into the XAMPP `htdocs` directory.
2. Make sure Apache is running.
3. Open a web browser.
4. Enter the following URL:

```text
http://localhost/Q3/lab5a_q3.php
```

5. The webpage will display the calculated area of the rectangle.

### Screenshot

#### Code
![Question 3 Code](screenshots/q3.png)

#### Output
![Question 3 Output](screenshots/q3out.png)

---

## Technologies and Tools Used

- PHP
- HTML5
- XAMPP
- Visual Studio Code
- Google Chrome / Microsoft Edge
- GitHub

---

## Conclusion

Through this lab, I gained practical experience in developing server-side web applications using PHP. I learned how to declare variables and display personal information using HTML tables. I also gained experience in using associative arrays and foreach loops to display student records dynamically. Furthermore, I learned how to create and call PHP functions to perform mathematical calculations. Overall, this lab improved my understanding of PHP programming and server-side scripting.

---

**Course:** BIC21203 – Web Development  
**Lab:** 5a – Server-Side Scripting (PHP)