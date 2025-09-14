# Functional Programming Spreadsheet

This project is the result of completing the **Functional Programming
Spreadsheet** project from
[freeCodeCamp](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures-v8/learn-functional-programming-by-building-a-spreadsheet/step-105).

## 📷 Preview

![Spreadsheet Preview](preview.webp)

## 📖 Project Overview

The project is a spreadsheet built with **HTML, CSS, and JavaScript**
that supports formulas, ranges, and functional programming utilities.
Users can type values or formulas in the cells, and the spreadsheet
dynamically evaluates them.

## 🚀 Features

-   Custom formula parsing and evaluation
-   Support for arithmetic operations (`+`, `-`, `*`, `/`)
-   Built-in spreadsheet functions such as:
    -   `sum()` -- Adds numbers
    -   `average()` -- Calculates average
    -   `median()` -- Finds median value
    -   `even()` -- Filters even numbers
    -   `someeven()` -- Checks if some numbers are even
    -   `everyeven()` -- Checks if all numbers are even
    -   `firsttwo()` -- Gets the first two numbers
    -   `lasttwo()` -- Gets the last two numbers
    -   `has2()` -- Checks if 2 is present
    -   `increment()` -- Increments all numbers by 1
    -   `random(x,y)` -- Generates a random number between x and y
    -   `range(start,end)` -- Creates a range of numbers
    -   `nodupes()` -- Removes duplicates from a list
-   Cell referencing (e.g., `=A1+B2`)
-   Range referencing (e.g., `=sum(A1:A5)`)
-   Real-time formula evaluation

## 🛠️ Tech Stack

-   **HTML5**
-   **CSS3**
-   **JavaScript (Vanilla)**

## 📂 Project Structure

    .
    ├── index.html   # Main HTML file
    ├── styles.css   # Styling for the spreadsheet
    └── script.js    # Spreadsheet logic

## 🎯 How to Use

1.  Open `index.html` in your browser.
2.  Enter numbers or formulas into the cells.
3.  Use functions like `=sum(A1:A3)` or `=average(B1:B5)` to calculate results.

## 📊 Usage Examples

Once the spreadsheet is open in your browser, you can type formulas into any cell (starting with =). Here are some examples:

### Basic Arithmetic

- Type =2+3 → the cell will display 5.

- Type =10/2 → the cell will display 5.

- Type =8*4-6 → the cell will display 26.

### Cell References

- If A1 has 5 and B1 has 3, typing =A1+B1 in C1 will show 8.

- If A2 has 7, typing =A2*2 in B2 will show 14.

### Built-in Functions

- =sum(1,2,3,4) → 10

- =average(2,4,6,8) → 5

- =median(1,3,2,5,4) → 3

- =even(1,2,3,4,5,6) → 2,4,6

- =everyeven(2,4,6,8) → true

- =someeven(1,3,5,6) → true

- =firsttwo(10,20,30,40) → 10,20

- =lasttwo(10,20,30,40) → 30,40

- =has2(1,2,3,4) → true

- =increment(1,2,3) → 2,3,4

- =random(1,10) → random number between 1 and 10

- =range(5,10) → 5,6,7,8,9,10

- =nodupes(1,2,2,3,3,3,4) → 1,2,3,4

## 🏆 Credits

Project completed as part of the **JavaScript Algorithms and Data
Structures** course on freeCodeCamp.
