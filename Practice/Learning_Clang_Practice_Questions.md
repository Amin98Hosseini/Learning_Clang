# Learning C — 62 New Programming Exercises

These exercises are based on the concepts and applications demonstrated in the 40 numbered lessons of [Amin98Hosseini/Learning_Clang](https://github.com/Amin98Hosseini/Learning_Clang). They are new exercises, not copies of the original lesson programs.

## General rules

- Use **C11** or later. Compile with warnings enabled (for example, `gcc -std=c11 -Wall -Wextra`). Link the math library with `-lm` on systems that require it.
- Implement the requested behavior; do not hard-code the expected results.
- Unless a question requires an exact text format, labels and whitespace may differ. The numerical values, classifications, ordering, and string contents must match.
- Print floating-point results to **2 decimal places** unless another precision is specified. A numerical tolerance of `0.01` is acceptable for floating-point comparisons.
- For string-position questions, positions are **1-based** unless explicitly stated otherwise.
- Validate input lengths and array bounds. When using `<ctype.h>`, pass values converted safely to `unsigned char` (except `EOF`). Avoid undefined behavior, such as modifying a variable more than once without sequencing it in one expression.
- Questions **1–60** are focused exercises. Questions **61–62** are comprehensive projects that combine the curriculum.

---

## Part A — Input, output, decisions, and loops

### 1. Console welcome card — Easy
**Related lessons:** 1–3

Write a program that prints a three-line welcome card. Use `printf` and escape sequences rather than embedding literal line breaks or tabs in the format strings. The visible output must be:

```text
C Language Lab
    "Practice Makes Progress"
Status: READY
```

Indent the second line with one tab, print the quotation marks around the slogan, and emit one alert character with `\a` before the card.

### 2. Four-operation integer calculator — Easy
**Related lessons:** 3–5

Read two integers, `17` and `5`. Display their sum, difference (`first - second`), product, floating-point quotient, and integer remainder. Make sure division is not performed as integer division.

### 3. Number classifier — Easy
**Related lessons:** 3, 5

Read and classify each of these integers: `18`, `-7`, `0`, and `25`. For every value, report whether it is even or odd and whether it is positive, negative, or zero. Handle zero explicitly.

### 4. Pre-increment and post-increment trace — Easy
**Related lessons:** 6

Start with `int x = 5;` and execute these statements in this order:

```c
int a = ++x;
int b = x++;
int c = x;
```

Print `a`, `b`, `c`, and the final value of `x`. Do not combine the increments into a single expression.

### 5. Sentinel-controlled sum and mean — Easy
**Related lessons:** 7

Read integers until the sentinel `-1` is entered. The data sequence is `8, -3, 10, 5, -1`. The sentinel must not be included in the statistics. Display the count, sum, and arithmetic mean of the accepted values.

### 6. Arithmetic progression with `while` — Easy
**Related lessons:** 7–8

Use a `while` loop to generate an arithmetic progression with first term `15`, common difference `-3`, and `6` terms. Display every term and the final sum.

### 7. Arithmetic progression with `for` — Easy
**Related lessons:** 9

Rewrite the progression task using a `for` loop. Use first term `-2`, common difference `4`, and `7` terms. Display the terms in order and their sum.

### 8. Arithmetic and power series — Medium
**Related lessons:** 10

Read or define `a = 1`, `d = 2`, `n = 4`, and exponent `p = 3`. For each term `t(i) = a + i*d`, calculate both the arithmetic-series running sum and the running sum of `t(i)^p`. Display the terms and both final totals. Use `pow()` from `<math.h>`.

### 9. Letter-grade statistics — Medium
**Related lessons:** 11

Read characters until end-of-file. Use a `switch` statement to count grades `A`, `B`, `C`, `D`, and `F`, accepting upper- and lowercase forms. Ignore spaces and newlines. Test with:

```text
aBccDfaA
```

Report each grade's count, percentage of valid grades, and cumulative percentage in the order A, B, C, D, F. Any other non-whitespace character must be reported as invalid and excluded from the denominator.

### 10. Menu-based calculator with `switch` — Medium
**Related lessons:** 3–5, 11

Read an operator and two numbers. Use `switch` to support `+`, `-`, `*`, and `/`. Test these requests:

- `+ 12 5`
- `- 12 5`
- `* 12 5`
- `/ 12 5`
- `/ 12 0`
- `% 12 5`

Use floating-point division. Report division by zero and unsupported operators without crashing.

---

## Part B — Functions, recursion, arrays, and statistics

### 11. Correct prime-number checker — Easy
**Related lessons:** 12

Write `int IsPrime(int n)`. A prime number is an integer greater than or equal to 2 with exactly two positive divisors. Test `2`, `17`, `21`, and `1`. Use a divisor limit based on the square root rather than checking every integer up to `n`.

### 12. Iterative and recursive Fibonacci — Medium
**Related lessons:** 13

Implement Fibonacci in two ways: an iterative function and a recursive function. Generate `F(0)` through `F(10)` with both functions. The two result sequences must be identical.

### 13. Quadratic-equation solver — Medium
**Related lessons:** 14

Implement a solver for `a*x*x + b*x + c = 0`. It must correctly handle two distinct real roots, one repeated real root, two imaginary roots, a linear equation, and an equation with no solution. Test these coefficient sets:

| Case | `a` | `b` | `c` |
|---|---:|---:|---:|
| A | 1 | -5 | 6 |
| B | 1 | 2 | 1 |
| C | 1 | 0 | 4 |
| D | 0 | 2 | -8 |
| E | 0 | 0 | 5 |

### 14. Fibonacci sequence stored in an array — Easy
**Related lessons:** 15

Create an integer array containing the first 12 Fibonacci values, beginning with `F(0) = 0` and `F(1) = 1`. Print the index and value of every element.

### 15. Statistical analysis and histogram — Medium
**Related lessons:** 16

Analyze this array of ten integer observations:

```text
2, 4, 4, 6, 8, 2, 9, 4, 6, 8
```

Calculate the count, sum, mean, and **sample** standard deviation (denominator `N - 1`). Also build a frequency table for values `0` through `9` and print a text histogram using one `*` per observation.

### 16. Character-array capacity versus string length — Easy
**Related lessons:** 17

Declare `char name[12]`, safely read the string `Amin`, and report both the array capacity (using `sizeof`) and the string length (using `strlen` or a manual scan to ` '\0'`). Do not hard-code either result; derive both values at runtime and display them.

### 17. Array arguments and pass-by-value — Medium
**Related lessons:** 18

Create an array `{2, 4, 6, 8}` and a scalar `x = 7`. Write functions to calculate the array mean, double every array element, and double a scalar parameter passed by value. Display the mean before modification, the modified array, and `x` after the scalar function returns.

### 18. Bubble sort with helper functions — Medium
**Related lessons:** 19

Implement bubble sort using separate `PrintArray`, `Swap`, and `BubbleSort` functions. Sort this array in ascending order:

```text
9, 1, 5, 3, 1, 8
```

Use an early-exit flag so the algorithm stops when a complete pass makes no swaps.

### 19. Variable-length array — Medium
**Related lessons:** 20

Read `N = 6`, declare an array with `N` elements, and read:

```text
3, -1, 7, 0, 4, 2
```

Use `sizeof(array) / sizeof(array[0])` to determine the element count. Display the count and the sum. Do not assume the size of an `int` is identical on every platform.

### 20. Two-pass divisor collection — Medium
**Related lessons:** 21

Implement `GetDivisors(int n, int divisors[])`. When the second argument is `NULL`, the function must return the number of divisors without writing to an array. When an array is supplied, fill it in ascending order. Test `n = 36`; display the divisor count and all positive divisors.

---

## Part C — Pointers and function pointers

### 21. Swap values through pointers — Easy
**Related lessons:** 22

Write `Swap(int *a, int *b)` and call it with `a = 14` and `b = -3`. Display both variables before and after the call. The original variables must be changed.

### 22. Compare value, return-value, and pointer parameter passing — Medium
**Related lessons:** 18, 22

Start with `x = 6` and perform these operations in order:

1. Call a function that doubles its integer parameter but returns nothing.
2. Call a function that triples its integer parameter and returns the result; assign that result to `x`.
3. Call a function receiving `&x` and adding `4` through the pointer.

Display `x` after each operation.

### 23. Pointer-based bubble sort — Medium
**Related lessons:** 22–23

Implement the bubble sort and swap helpers using pointer parameters and dereferencing. Sort:

```text
5, -1, 8, 5, 0
```

The final array must be in ascending order. Do not create a second array for the sorted result.

### 24. Sorting with a comparator function pointer — Hard
**Related lessons:** 19, 23–24

Write a generic bubble sort that receives a comparator function pointer. Sort this array by the following rule: first group numbers by `number % 3` in ascending remainder order, then sort numbers with equal remainders in ascending numeric order.

```text
8, 3, 7, 6, 2, 4, 9, 1
```

The sorting function itself must not contain the remainder-specific rule; that rule belongs in the comparator. Implement at least three comparators (ascending, descending, and this remainder-based order), store them in an array of function pointers, and run the sort with the remainder comparator.

---

## Part D — Characters, strings, parsing, and errors

### 25. Character classification — Easy
**Related lessons:** 25

Read the line `A7! z` character by character. Use functions from `<ctype.h>` to count letters, digits, punctuation characters, and whitespace characters. Also count uppercase and lowercase letters separately and print the ASCII code of each non-newline character. Do not count the terminating newline as part of the input data.

### 26. Parse floating-point values with `strtof` — Medium
**Related lessons:** 26

Parse all three values from this string using repeated calls to `strtof` and its `endptr` argument:

```text
12.5 -3.25 8
```

Display the three values, their sum, and their mean. Do not use `sscanf` for the conversion. Also parse the first value once with `strtod` and confirm that its numeric value matches the `strtof` result.

### 27. Read and reverse a line recursively — Medium
**Related lessons:** 27

Read the line `C language` with `fgets`. Report its length without the newline. Implement a recursive function that prints the characters in reverse order. Do not modify the original string while reversing it.

### 28. Build a string with `getchar` — Medium
**Related lessons:** 28

Read the line `FPGA Lab` one character at a time using `getchar`, store it in a bounded character array, append the null terminator yourself, and print the completed string and its length. Ensure the array cannot overflow.

### 29. Format floating-point values with `printf` and `sprintf` — Easy
**Related lessons:** 29

Format `x = 10.5624` and `y = -4.8746` as a single record with two digits after the decimal point. Print the record directly with `printf`, then create the same record in a character buffer with `sprintf` and print the buffer. Both records must contain identical text.

### 30. Extract fields with `sscanf` — Medium
**Related lessons:** 30

Parse this string with `sscanf`:

```text
(id=204, temp=-12.75, ok=1)
```

Extract the integer ID, floating-point temperature, and integer status. Check the number of successful conversions before using the extracted values.

### 31. Display an error message with `strerror` — Easy
**Related lessons:** 31

Call `strerror(22)` and display the returned message along with the numeric error code. Also test a negative input code as the program's exit condition. Do not hard-code the human-readable message: its exact wording can differ between C runtime libraries and operating systems.

### 32. Copy and concatenate strings safely — Medium
**Related lessons:** 17, 32

Starting with the source string `Sensor`, demonstrate:

- a complete copy into a destination buffer;
- a copy of only the first three characters, followed by explicit null termination;
- concatenation of the suffix `-01` to the complete copy.

Display all resulting strings. Ensure every destination array is large enough.

### 33. Lexicographical string comparison — Easy
**Related lessons:** 33

Use `strcmp` to compare these pairs and report only whether the first string is less than, equal to, or greater than the second:

- `alpha` and `alphabet`
- `alphabet` and `beta`
- `beta` and `alpha`

Do not assume `strcmp` returns exactly `-1`, `0`, or `1`; use only the sign of its result.

### 34. Find characters and substrings — Medium
**Related lessons:** 34

For the string `banana`, use `strchr` repeatedly to find every occurrence of the character `a` and report their 1-based positions and total count. Then use `strstr` to find the first occurrence of `nan` and to search for `apple`.

### 35. Tokenize and convert a numeric record — Medium
**Related lessons:** 26, 35

Split this mutable string using `strtok`, with comma, semicolon, and whitespace characters as delimiters:

```text
12.5, -3.0; 8.25 4
```

Display every token, convert each token to a floating-point value, and calculate the number of tokens and their sum. Reject any token that is not a valid complete number.

### 36. Read a prefix with a scanset — Medium
**Related lessons:** 36

Use a bounded `scanf` scanset to read characters from `thunder` until the first lowercase vowel (`a`, `e`, `i`, `o`, or `u`) is encountered. Display the captured prefix. Make the destination buffer safe from overflow.

### 37. Parse and validate a calendar date — Medium
**Related lessons:** 14, 37

Read dates in `YYYY-MM-DD` format. Use `scanf` or `sscanf` with a format that consumes the separators, then validate the month, day, and leap-year rules. Test:

- `2024-02-29`
- `2023-02-29`

The first date is valid; the second is not.

---

## Part E — Structures, enumerations, and complex numbers

### 38. Structure passing by value and by pointer — Medium
**Related lessons:** 22, 38

Define a `Student` structure containing an integer ID, first name, last name, and GPA. Initialize one student with ID `101`. Call one function that receives the structure by value and adds `1000` to its local ID. Then call another function that receives a pointer and adds `500` to the original ID. Display the ID inside each function and in `main` after each call.

### 39. Student roster statistics — Medium
**Related lessons:** 15–18, 38

Define a `Student` structure and store these three records in an array:

| Name | GPA |
|---|---:|
| Alice | 17.50 |
| Bob | 19.00 |
| Cara | 18.25 |

Write functions to calculate the average GPA and identify the student with the highest GPA. Return or expose the selected student without copying the whole roster.

### 40. Persian month enumeration — Easy
**Related lessons:** 40

Define an enumeration for the 12 Persian calendar months, beginning with `FAR = 1`, and a parallel array of month names. Read month numbers `7`, `12`, and `13`. Display the corresponding month name for valid values and reject an out-of-range value. Use the enum value as the array index.

### 41. Complex-number operations with a structure — Medium
**Related lessons:** 39

Define `Complex { float real; float imag; }` and implement addition, subtraction, multiplication, division, conjugate, and modulus. Test:

```text
z1 = 3 + 4i
z2 = 1 - 2i
```

Display `z1 + z2`, `z1 - z2`, `z1 * z2`, `z1 / z2`, the conjugate of `z1`, and the modulus of `z1`. Handle division by a zero complex number safely.

### 42. Perfect-number test using divisors — Medium
**Related lessons:** 12, 21

Use a divisor-collection function to find the **proper** positive divisors of a number (all positive divisors except the number itself). A number is perfect when the sum of its proper divisors equals the number. Test `28` and `12`; display each proper-divisor list, sum, and classification.

---

## Part F — Integrated and more challenging exercises

### 43. Combined integer analyzer — Medium
**Related lessons:** 5, 7, 12, 16, 18

Read the six integers:

```text
-4, 0, 3, 8, -7, 11
```

Using functions and one pass through the data, report the sum, mean, number of even and odd values, number of positive and negative values, and number of zeros. Zero is even but is neither positive nor negative.

### 44. Store an arithmetic and power series in arrays — Medium
**Related lessons:** 8–10, 15, 18

Generate the five terms of an arithmetic progression with `a = 2` and `d = 2`. Store them in an array. Calculate the ordinary sum and the sum of their cubes (`p = 3`) using `pow`. Display the array and both totals.

### 45. Sensor-data statistics and frequency table — Medium
**Related lessons:** 16, 18–20

Analyze these eight sensor readings:

```text
10, 12, 12, 15, 18, 18, 18, 25
```

Report count, sum, mean, minimum, maximum, range, median, sample standard deviation, and the frequency of each distinct reading. Use functions that accept the array and its length.

### 46. Grade analyzer with invalid input handling — Medium
**Related lessons:** 11, 25

Read the grade sequence:

```text
A b C D f x A
```

Count valid grades case-insensitively, count invalid non-whitespace characters separately, and calculate each grade's percentage and cumulative percentage. Invalid characters must not be included in the valid-grade denominator.

### 47. Robust numeric-token parser — Hard
**Related lessons:** 26, 31, 35

Parse this record:

```text
1.5,2.0,bad,4
```

Use tokenization and `strtof` with `endptr`. Accept only tokens that contain a complete valid floating-point number. Display the valid-value count, invalid-token count, sum, and mean of valid values. Do not let the invalid token corrupt the rest of the record.

### 48. Full string analyzer — Medium
**Related lessons:** 25, 27–28, 34

Read the line:

```text
C Lab 2026!
```

Calculate its length and counts of uppercase letters, lowercase letters, digits, whitespace characters, and punctuation. Also print the reversed line using a recursive function. Do not include the newline in the counts or reversed text.

### 49. Locate fields in an email-like string — Medium
**Related lessons:** 32–34

For `user@example.com`, use `strchr` to locate the first `@` and `strstr` to locate the first `.com`. Report the 1-based starting position of each match. Also copy the domain portion (`example.com`) into a separate buffer without modifying the original string.

### 50. Build a formatted report in a buffer — Medium
**Related lessons:** 29, 32

Create a report from temperature `23.456` and status `OK` using a formatted-output function. The final text must be:

```text
TEMP=23.46 C; STATUS=OK
```

Store it in a character array before printing it. Report the string length excluding the null terminator.

### 51. Select sort order using a function pointer — Hard
**Related lessons:** 19, 23–24

Create ascending and descending comparator functions. Pass the selected comparator to one generic bubble-sort function. Sort the following array once in ascending order and once in descending order (restore the original input before the second sort):

```text
-3, 7, 0, 7, -1
```

### 52. Find minimum and maximum through pointer outputs — Medium
**Related lessons:** 18, 22–23

Write a function that receives an integer array, its length, and two output pointers. For the array `{14, -2, 9, 0, 21}`, write the minimum and maximum values through those pointers and also report their zero-based indices.

### 53. Apply an operation through a function pointer — Hard
**Related lessons:** 12–13, 18, 24

Write a function that receives an integer array and a pointer to a transformation function. Run it on `{2, 3, 4}` twice: first with a squaring function and then with a cubing function. For each run, display the transformed array and its sum. Use a fresh copy of the original values for each run.

### 54. Parse a Persian date and map its month enum — Medium
**Related lessons:** 37, 40

Parse the date `1405-09-07` into year, month, and day fields. Validate the numeric ranges for the month and day using the month enumeration and month-name array. Display the date fields and the month name. This task requires mapping the supplied month number; it does not require converting between calendar systems.

### 55. Complex-number array processing — Hard
**Related lessons:** 18, 22–23, 39

Store these complex numbers in an array:

```text
3 + 4i
1 - 2i
-2 + 0i
```

Using functions that accept array pointers, calculate the sum of all three values, the modulus of the first value, the conjugate of the second value, and the product of the first two values.

### 56. Parse a sensor telemetry record into a structure — Hard
**Related lessons:** 26, 30, 32, 35, 38

Parse this semicolon-separated record into a `Measurement` structure:

```text
ID=7;T=23.5;V=3.30;ALARM=0
```

The structure must contain the integer ID, floating-point temperature, floating-point voltage, and alarm state. Use string tokenization and appropriate numeric conversion or formatted parsing. Display the parsed fields; show the temperature and voltage to two decimal places and display alarm state as `OFF` or `ON`.

### 57. Parse and validate a text command — Hard
**Related lessons:** 25–26, 30, 35–36

Read and parse this command:

```text
SET,THRESHOLD,25.5
```

Extract the command name, parameter name, and numeric value. Accept only the command `SET`, the parameter `THRESHOLD`, and a value in the inclusive range `0` to `100`. Display the parsed fields and whether the command is accepted.

### 58. VLA-based statistics and histogram — Hard
**Related lessons:** 15–16, 18, 20–21

Read `N = 6`, create a variable-length array, and store:

```text
3, 1, 4, 1, 5, 9
```

Use the actual array length to calculate count, sum, mean, minimum, maximum, and frequencies for each observed integer. Display a histogram with one `*` per occurrence.

### 59. Calculator with parsed commands and operation callbacks — Hard
**Related lessons:** 3–5, 11, 24, 30

Read each command as a line and parse it with `sscanf`. The line contains an operator and two numbers. Dispatch supported operations through a table of function pointers. Test:

```text
+ 12 5
- 12 5
* 12 5
/ 12 5
/ 12 0
```

Display each result to two decimal places. Division by zero must produce an error result rather than infinity or a crash.

### 60. Student measurement summary — Hard
**Related lessons:** 15–18, 25–26, 29, 32–33, 38, 40

Read this comma-separated record:

```text
Amin,23.5,18,20,17.5
```

Store the name and four measurements in a structure. Use safe string handling and numeric conversion. Calculate the count, sum, mean, minimum, and maximum; sort a copy of the measurements in ascending order; count how many measurements are at least `18.0`; and set an enum status to `PASS` when the mean is at least `18.0`, otherwise `FAIL`. Display the name, its length, the sorted values, statistics, pass count, and status.

---

## Part G — Comprehensive projects

### 61. Comprehensive project: Portable sensor test-bench console — Very hard
**Related lessons:** All lessons 1–40

Build a menu-driven C11 console application that acts as a small portable test bench for sensor and numeric data. The application must be divided into functions and modules; do not put the entire program in `main`.

Your implementation must demonstrate **every major topic in lessons 1–40**, including the following:

1. **Console and control flow:** program structure, formatted output, escape sequences, `scanf`, `getchar`, `fgets`, `if`/`else`, `switch`, `while`, `for`, sentinel termination, `break`, pre/post increment, and arithmetic operators.
2. **Numeric modules:** arithmetic progression and power series, grade counting with `switch`, prime checking, iterative and recursive Fibonacci, and all quadratic-equation cases (two real roots, repeated root, complex roots, linear equation, and no solution).
3. **Arrays and algorithms:** array initialization, `sizeof`-based element counts, a VLA, array arguments, `const` parameters, mean and sample standard deviation, a text histogram, two-pass divisor collection using a `NULL` output array, bubble sort, pointer-based swapping, and function-pointer comparators.
4. **Pointer behavior:** demonstrate a function that changes only a local copy, a function that returns a changed value, and a function that changes the caller's value through a pointer. Do not print memory addresses as expected values because addresses vary by run.
5. **Text and parsing:** classify characters with `<ctype.h>` and report ASCII codes; read text with `fgets` and `getchar`; reverse a string recursively; format a report into a buffer; parse numeric data with both `strtof` and `strtod`, and a record with `sscanf`; display an error string with `strerror`; and demonstrate safe use of `strcpy`, `strncpy`, `strcat`, `strcmp`, `strchr`, `strstr`, `strtok`, a bounded scanset, and date parsing with consumed separators.
6. **Structured data:** represent a sensor measurement with a `struct`, pass it both by value and by pointer, define an enum for status or month values, and implement complex-number operations using a structure.

Provide a **self-test mode** that runs the following fixed test cases in a predictable order and prints a compact report. The normal menu may also accept user input.

**Self-test data and required checkpoints**

- Arithmetic progression: `a = 2`, `d = 3`, `n = 4`; power exponent `p = 2`.
- Increment test: start `x = 5` and run the three statements in Question 4.
- Prime test values: `2`, `15`, `17`, `1`.
- Fibonacci index: `10`.
- Quadratic-equation test cases: `(a,b,c) = (1,-5,6)`, `(1,2,1)`, `(1,0,4)`, `(0,2,-8)`, and `(0,0,5)` (covering two real roots, a repeated root, imaginary roots, a linear equation, and no solution).
- Measurement array: `3, 1, 4, 1, 5, 9`.
- Sensor record: `ID=7;TEMP=23.5;V=3.30;STATE=OK`.
- Text line for analysis and reversal: `C Lab 2026!`; also report the ASCII code of each character other than the input newline.
- `strtof`/`strtod` input: `12.5 -3.25 8`.
- `sscanf` input: `(id=204, temp=-12.75, ok=1)`.
- String-copy test: source `Sensor`, partial copy length `3`, suffix `-01`.
- String-comparison test pairs: `alpha` / `alphabet`, `alphabet` / `beta`, and `beta` / `alpha`.
- String-search test: `banana`, character `a`, substrings `nan` and `apple`.
- Formatted report test: use `sprintf` to create `ID=7;TEMP=23.50;V=3.30;STATE=OK`.
- Tokenization test: `12.5, -3.0; 8.25 4`.
- `getchar` test line: `FPGA Lab`.
- Scanset test input: `thunder` with lowercase vowels as delimiters.
- Gregorian date test: `2024-02-29`.
- Persian date test: `1405-09-07`.
- Complex values: `z1 = 3 + 4i`, `z2 = 1 - 2i`; test addition, subtraction, multiplication, division, conjugate, and modulus.
- Pointer-parameter test: start with ID `7`; the by-value function adds `1000` to its local copy, then the pointer function adds `1` to the original.
- Error-message test: error code `22` (the message text is runtime-dependent).
- Grade input: `A b C D f A`.
- Divisor test: `36`.

The self-test must demonstrate all the required techniques even if some results are printed in separate report sections. Use suitable labels so the output can be compared with the answer key.

### 62. Comprehensive project: Student, results, and calendar management system — Very hard
**Related lessons:** All lessons 1–40

Build a menu-driven student management application. It must store students in an array of structures, calculate academic statistics, support calendar fields, and include a reusable numeric/text utility module. The project must cover **all major topic families from lessons 1–40**: formatted input/output and escape sequences; operators, decisions, loops, `switch`, and sentinel input; functions and recursion; prime, Fibonacci, series, and quadratic calculations; arrays, VLAs, `sizeof`, statistics, histograms, and sorting; pointer-based modification and function pointers; character classification and every string/parsing family (`fgets`, `getchar`, `strtof`, `strtod`, `sprintf`, `sscanf`, `strerror`, copy, concatenation, comparison, searching, tokenization, scansets, and date parsing); structures, complex-number operations, and enumerations.

At minimum, provide these modules:

1. **Student records:** store ID, first name, GPA, and a Persian calendar month. Include functions that receive a student by value and by pointer, and make their different effects visible. For the parameter-passing demonstration, make a temporary copy of the first record (ID `101`): the by-value function adds `1000` to its local copy, and the pointer function adds `500` to the temporary copy. Keep the stored roster unchanged.
2. **Academic analysis:** calculate GPA average, highest and lowest GPA, pass/fail counts, grade-letter counts and percentages, and a GPA histogram with bins `[16,17)`, `[17,18)`, `[18,19)`, and `[19,20]`. Use functions that accept arrays and their lengths. Sort records by GPA using a function-pointer comparator; for equal GPAs, sort by student ID.
3. **Calendar and text import:** parse date fields from a line, validate the month/day ranges, map the month enum to its name, and import records from text. Demonstrate safe string copying/concatenation, `strcmp`, `strchr`, `strstr`, `strtok`, `strtof`, `sscanf`, a bounded scanset, and recursive string reversal.
4. **Numeric utility panel:** provide arithmetic progression and power-series calculations, prime testing, iterative and recursive Fibonacci, a quadratic-equation solver, divisor collection, and complex-number operations implemented with a `Complex` structure.
5. **Robust console behavior:** use a menu with `switch`, loops, input validation, a sentinel to finish a batch, formatted reports created in a buffer, and `strerror` for a requested error code. Use pointers for output parameters and sorting/swapping.

**Fixed test data**

Student records (CSV fields are `id,name,gpa,year-month-day`):

```text
101,Ali,18.0,1405-07-15
102,Sara,19.5,1405-09-07
103,Reza,16.5,1405-12-01
104,Mina,18.0,1405-01-20
```

Additional test inputs:

- Grade stream: `A b C D f A`
- Arithmetic progression: `a = 1`, `d = 2`, `n = 5`, exponent `p = 2`
- Prime test: `29`
- Fibonacci index: `8`
- Quadratic equation: `x*x - 5*x + 6 = 0`
- Complex values: `z1 = 3 + 4i`, `z2 = 1 - 2i`
- Divisor test: `28`
- Text record: `Student=Sara;GPA=19.5;Month=Azar`
- Date parser must also reject `2023-02-29` as an invalid Gregorian date.
- Error-message test: error code `22` (the message text is runtime-dependent).

Your program must print a final summary containing the student count, average GPA, highest-GPA student, pass/fail counts for a pass threshold of `17.0`, records sorted by GPA (ascending, then ID), grade-letter statistics, and the Persian month names for the records. It must also print the numeric and text utility checkpoints from the additional test inputs.

---

## Suggested build command

For a single source file, a typical GCC command is:

```bash
gcc -std=c11 -Wall -Wextra -pedantic main.c -o app -lm
```

`-lm` is needed on many Unix-like systems when using functions such as `sqrt` or `pow`. Some exercises involving variable-length arrays require a compiler mode that supports C11 VLAs as an optional feature; GCC supports them in its usual C11 mode.
