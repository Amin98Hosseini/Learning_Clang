# Learning C — Answer Key (Expected Results Only)

This file follows the exact numbering of `Learning_Clang_Practice_Questions.md`. It contains expected values and outputs, **not implementations or step-by-step solutions**.

For floating-point values, the displayed precision may differ slightly according to the requested format and C runtime. A tolerance of `0.01` is acceptable. The exact text returned by `strerror` is platform-dependent.

---

## Part A — Input, output, decisions, and loops

### 1. Console welcome card

```text
C Language Lab
    "Practice Makes Progress"
Status: READY
```

### 2. Four-operation integer calculator

- Sum: `22`
- Difference: `12`
- Product: `85`
- Floating-point quotient: `3.40`
- Remainder: `2`

### 3. Number classifier

| Input | Parity | Sign |
|---:|---|---|
| 18 | Even | Positive |
| -7 | Odd | Negative |
| 0 | Even | Zero |
| 25 | Odd | Positive |

### 4. Pre-increment and post-increment trace

- `a = 6`
- `b = 6`
- `c = 7`
- Final `x = 7`

### 5. Sentinel-controlled sum and mean

- Accepted values: `8, -3, 10, 5`
- Count: `4`
- Sum: `20`
- Mean: `5.00`

### 6. Arithmetic progression with `while`

- Terms: `15, 12, 9, 6, 3, 0`
- Sum: `45`

### 7. Arithmetic progression with `for`

- Terms: `-2, 2, 6, 10, 14, 18, 22`
- Sum: `70`

### 8. Arithmetic and power series

- Terms: `1, 3, 5, 7`
- Arithmetic-series sum: `16`
- Sum of cubes: `496`

### 9. Letter-grade statistics

- Valid total: `8`

| Grade | Count | Percentage | Cumulative percentage |
|---|---:|---:|---:|
| A | 3 | 37.50% | 37.50% |
| B | 1 | 12.50% | 50.00% |
| C | 2 | 25.00% | 75.00% |
| D | 1 | 12.50% | 87.50% |
| F | 1 | 12.50% | 100.00% |

Invalid characters: `0`.

### 10. Menu-based calculator with `switch`

| Request | Expected result |
|---|---|
| `+ 12 5` | `17.00` |
| `- 12 5` | `7.00` |
| `* 12 5` | `60.00` |
| `/ 12 5` | `2.40` |
| `/ 12 0` | Division-by-zero error |
| `% 12 5` | Unsupported-operator error |

---

## Part B — Functions, recursion, arrays, and statistics

### 11. Correct prime-number checker

| Input | Result |
|---:|---|
| 2 | Prime |
| 17 | Prime |
| 21 | Not prime |
| 1 | Not prime |

### 12. Iterative and recursive Fibonacci

Both implementations must produce:

```text
F(0..10): 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55
```

`F(10) = 55`.

### 13. Quadratic-equation solver

| Case | Classification | Expected roots/result |
|---|---|---|
| A | Two distinct real roots | `3`, `2` |
| B | Repeated real root | `-1`, `-1` |
| C | Two imaginary roots | `+2i`, `-2i` |
| D | Linear equation | `4` |
| E | No solution | No solution |

### 14. Fibonacci sequence stored in an array

```text
Index:  0  1  2  3  4  5  6   7   8   9   10  11
Value:  0  1  1  2  3  5  8  13  21  34   55  89
```

### 15. Statistical analysis and histogram

- Count: `10`
- Sum: `53`
- Mean: `5.30`
- Sample standard deviation: `2.50` (approximately `2.4967`)

| Value | Frequency |
|---:|---:|
| 0 | 0 |
| 1 | 0 |
| 2 | 2 |
| 3 | 0 |
| 4 | 3 |
| 5 | 0 |
| 6 | 2 |
| 7 | 0 |
| 8 | 2 |
| 9 | 1 |

### 16. Character-array capacity versus string length

- Array capacity: `12` bytes
- String length: `4` characters

### 17. Array arguments and pass-by-value

- Mean before modification: `5.00`
- Array after doubling: `4, 8, 12, 16`
- Scalar `x` after the by-value function: `7`

### 18. Bubble sort with helper functions

```text
1, 1, 3, 5, 8, 9
```

### 19. Variable-length array

- Element count: `6`
- Sum: `15`

### 20. Two-pass divisor collection

- Divisor count: `9`
- Divisors: `1, 2, 3, 4, 6, 9, 12, 18, 36`

---

## Part C — Pointers and function pointers

### 21. Swap values through pointers

- Before: `a = 14`, `b = -3`
- After: `a = -3`, `b = 14`

### 22. Compare value, return-value, and pointer parameter passing

- After the by-value function: `x = 6`
- After assigning the triple returned by the second function: `x = 18`
- After the pointer function adds 4: `x = 22`

### 23. Pointer-based bubble sort

```text
-1, 0, 5, 5, 8
```

### 24. Sorting with a comparator function pointer

```text
3, 6, 9, 1, 4, 7, 2, 8
```

---

## Part D — Characters, strings, parsing, and errors

### 25. Character classification

ASCII codes: `A = 65`, `7 = 55`, `! = 33`, space `= 32`, `z = 122`.

For `A7! z`:

- Letters: `2`
- Digits: `1`
- Punctuation: `1`
- Whitespace: `1`
- Uppercase letters: `1`
- Lowercase letters: `1`

### 26. Parse floating-point values with `strtof`

- `strtod` cross-check for the first value: `12.50`
- Parsed values: `12.50`, `-3.25`, `8.00`
- Sum: `17.25`
- Mean: `5.75`

### 27. Read and reverse a line recursively

- Input length excluding newline: `10`
- Reversed text: `egaugnal C`

### 28. Build a string with `getchar`

- Stored string: `FPGA Lab`
- Length: `8`

### 29. Format floating-point values with `printf` and `sprintf`

Both methods must produce:

```text
(x = 10.56, y = -4.87)
```

### 30. Extract fields with `sscanf`

- ID: `204`
- Temperature: `-12.75`
- Status: `1`
- Successful conversions: `3`

### 31. Display an error message with `strerror`

- Error code: `22`
- Returned message: non-empty and equal to the local C runtime's `strerror(22)` result.
- Negative code: terminates the input loop.

On many POSIX systems, the message for code 22 is `Invalid argument`; do not require that exact wording on every platform.

### 32. Copy and concatenate strings safely

- Complete copy: `Sensor`
- First three characters: `Sen`
- Concatenated result: `Sensor-01`

### 33. Lexicographical string comparison

- `alpha` is **less than** `alphabet`.
- `alphabet` is **less than** `beta`.
- `beta` is **greater than** `alpha`.

### 34. Find characters and substrings

- Character `a` positions in `banana`: `2, 4, 6`
- Number of occurrences: `3`
- First `nan` position: `3`
- `apple`: not found

### 35. Tokenize and convert a numeric record

- Tokens, in order: `12.5`, `-3.0`, `8.25`, `4`
- Token count: `4`
- Sum: `21.75`

### 36. Read a prefix with a scanset

```text
th
```

### 37. Parse and validate a calendar date

- `2024-02-29`: valid
- `2023-02-29`: invalid

---

## Part E — Structures, enumerations, and complex numbers

### 38. Structure passing by value and by pointer

- Initial ID: `101`
- ID inside the by-value function after adding 1000: `1101`
- ID in `main` after the by-value call: `101`
- ID inside the pointer function after adding 500: `601`
- ID in `main` after the pointer call: `601`

### 39. Student roster statistics

- Average GPA: `18.25`
- Highest-GPA student: `Bob`
- Highest GPA: `19.00`

### 40. Persian month enumeration

- `7` → `Mehr`
- `12` → `Esfand`
- `13` → invalid month number

### 41. Complex-number operations with a structure

For `z1 = 3 + 4i` and `z2 = 1 - 2i`:

- `z1 + z2 = 4 + 2i`
- `z1 - z2 = 2 + 6i`
- `z1 * z2 = 11 - 2i`
- `z1 / z2 = -1 + 2i`
- `conjugate(z1) = 3 - 4i`
- `modulus(z1) = 5`

### 42. Perfect-number test using divisors

For `28`:

- Proper divisors: `1, 2, 4, 7, 14`
- Sum: `28`
- Classification: perfect

For `12`:

- Proper divisors: `1, 2, 3, 4, 6`
- Sum: `16`
- Classification: not perfect

---

## Part F — Integrated and more challenging exercises

### 43. Combined integer analyzer

- Count: `6`
- Sum: `11`
- Mean: `1.83` (approximately `1.8333`)
- Even: `3`
- Odd: `3`
- Positive: `3`
- Negative: `2`
- Zero: `1`

### 44. Store an arithmetic and power series in arrays

- Terms: `2, 4, 6, 8, 10`
- Arithmetic sum: `30`
- Sum of cubes: `1800`

### 45. Sensor-data statistics and frequency table

- Count: `8`
- Sum: `128`
- Mean: `16.00`
- Minimum: `10`
- Maximum: `25`
- Range: `15`
- Median: `16.50`
- Sample standard deviation: `4.81` (approximately `4.8107`)

| Reading | Frequency |
|---:|---:|
| 10 | 1 |
| 12 | 2 |
| 15 | 1 |
| 18 | 3 |
| 25 | 1 |

### 46. Grade analyzer with invalid input handling

- Valid grade count: `6`
- Invalid character count: `1`

| Grade | Count | Percentage | Cumulative percentage |
|---|---:|---:|---:|
| A | 2 | 33.33% | 33.33% |
| B | 1 | 16.67% | 50.00% |
| C | 1 | 16.67% | 66.67% |
| D | 1 | 16.67% | 83.33% |
| F | 1 | 16.67% | 100.00% |

### 47. Robust numeric-token parser

- Valid values: `1.5`, `2.0`, `4.0`
- Valid-value count: `3`
- Invalid-token count: `1`
- Sum of valid values: `7.50`
- Mean of valid values: `2.50`

### 48. Full string analyzer

- Length: `11`
- Uppercase letters: `2`
- Lowercase letters: `2`
- Digits: `4`
- Whitespace characters: `2`
- Punctuation characters: `1`
- Reversed text: `!6202 baL C`

### 49. Locate fields in an email-like string

- `@` position: `5`
- `.com` position: `13`
- Extracted domain: `example.com`

### 50. Build a formatted report in a buffer

- Report: `TEMP=23.46 C; STATUS=OK`
- Length excluding null terminator: `23`

### 51. Select sort order using a function pointer

- Ascending: `-3, -1, 0, 7, 7`
- Descending: `7, 7, 0, -1, -3`

### 52. Find minimum and maximum through pointer outputs

- Minimum: `-2`, zero-based index: `1`
- Maximum: `21`, zero-based index: `4`

### 53. Apply an operation through a function pointer

Square operation:

- Array: `4, 9, 16`
- Sum: `29`

Cube operation:

- Array: `8, 27, 64`
- Sum: `99`

### 54. Parse a Persian date and map its month enum

- Year: `1405`
- Month number: `9`
- Day: `7`
- Month name: `Azar`

### 55. Complex-number array processing

- Sum of all values: `2 + 2i`
- Modulus of first value: `5`
- Conjugate of second value: `1 + 2i`
- Product of first two values: `11 - 2i`

### 56. Parse a sensor telemetry record into a structure

- ID: `7`
- Temperature: `23.50`
- Voltage: `3.30`
- Alarm state: `OFF`

### 57. Parse and validate a text command

- Command: `SET`
- Parameter: `THRESHOLD`
- Value: `25.50`
- Acceptance: `ACCEPTED`

### 58. VLA-based statistics and histogram

- Count: `6`
- Sum: `23`
- Mean: `3.83` (approximately `3.8333`)
- Minimum: `1`
- Maximum: `9`

| Value | Frequency |
|---:|---:|
| 1 | 2 |
| 3 | 1 |
| 4 | 1 |
| 5 | 1 |
| 9 | 1 |

### 59. Calculator with parsed commands and operation callbacks

| Input | Expected result |
|---|---|
| `+ 12 5` | `17.00` |
| `- 12 5` | `7.00` |
| `* 12 5` | `60.00` |
| `/ 12 5` | `2.40` |
| `/ 12 0` | Division-by-zero error |

### 60. Student measurement summary

- Name: `Amin`
- Name length: `4`
- Measurement count: `4`
- Sum: `79.00`
- Mean: `19.75`
- Minimum: `17.50`
- Maximum: `23.50`
- Ascending order: `17.50, 18.00, 20.00, 23.50`
- Measurements at least `18.00`: `3`
- Enum status: `PASS`

---

## Part G — Comprehensive projects

### 61. Portable sensor test-bench console

The self-test should report at least these checkpoints:

**Arithmetic progression and power series**

- Increment test: `a = 6`, `b = 6`, `c = 7`, final `x = 7`
- Terms: `2, 5, 8, 11`
- Sum: `26`
- Sum of squares: `214`

**Prime and Fibonacci utilities**

| Input | Prime result |
|---:|---|
| 2 | Prime |
| 15 | Not prime |
| 17 | Prime |
| 1 | Not prime |

- `F(10) = 55`

**Quadratic solver**

- `(1, -5, 6)`: roots `3` and `2`
- `(1, 2, 1)`: repeated root `-1`
- `(1, 0, 4)`: roots `+2i` and `-2i`
- `(0, 2, -8)`: linear root `4`
- `(0, 0, 5)`: no solution

**Measurement array**

- Count: `6`
- Sum: `23`
- Mean: `3.83`
- Sample standard deviation: `2.99` (approximately `2.9944`)
- Minimum: `1`
- Maximum: `9`
- Ascending: `1, 1, 3, 4, 5, 9`
- Descending: `9, 5, 4, 3, 1, 1`
- Sorted by remainder modulo 3, then numeric value: `3, 9, 1, 1, 4, 5`
- Histogram frequencies: `1 → 2`, `3 → 1`, `4 → 1`, `5 → 1`, `9 → 1`

**Sensor structure**

- ID: `7`
- Temperature: `23.50`
- Voltage: `3.30`
- State: `OK`
- If the by-value demonstration adds 1000 to a local copy of ID 7, the local ID is `1007` and the original remains `7`.
- If the pointer demonstration then adds 1 to the original ID, the original becomes `8`.

**Text processing**

For `C Lab 2026!`:

- ASCII codes: `C=67`, space `=32`, `L=76`, `a=97`, `b=98`, space `=32`, `2=50`, `0=48`, `2=50`, `6=54`, `!=33`
- Length: `11`
- Uppercase: `2`
- Lowercase: `2`
- Digits: `4`
- Whitespace: `2`
- Punctuation: `1`
- Reverse: `!6202 baL C`

Other text checkpoints:

- `strtof` / `strtod` values: `12.50`, `-3.25`, `8.00`; sum `17.25`; mean `5.75`
- `sscanf` record fields: ID `204`, temperature `-12.75`, status `1`
- String copy: `Sensor`; first three characters: `Sen`; concatenated: `Sensor-01`
- `strcmp` comparisons: `alpha < alphabet`; `alphabet < beta`; `beta > alpha`
- Search in `banana`: `a` at positions `2, 4, 6`; `nan` at position `3`; `apple` not found
- `sprintf` report: `ID=7;TEMP=23.50;V=3.30;STATE=OK`
- Tokenization values: `12.5`, `-3.0`, `8.25`, `4`; count `4`; sum `21.75`
- `getchar` test string: `FPGA Lab`; length `8`
- Scanset prefix from `thunder`: `th`
- Parsed Persian date: `1405 / 09 / 07`, month `Azar`
- Parsed Gregorian date `2024-02-29`: valid

**Complex-number utilities**

For `z1 = 3 + 4i`, `z2 = 1 - 2i`:

- Sum: `4 + 2i`
- Difference: `2 + 6i`
- Product: `11 - 2i`
- Quotient: `-1 + 2i`
- Conjugate of `z1`: `3 - 4i`
- Modulus of `z1`: `5`

**Other checks**

- Grade stream `A b C D f A`: counts `A=2, B=1, C=1, D=1, F=1`; valid total `6`.
- Positive divisors of `36`: `1, 2, 3, 4, 6, 9, 12, 18, 36`; count `9`.
- By-value ID demonstration: local copy `1007`; original ID remains `7`. After the pointer function, original ID is `8`.
- `strerror(22)`: non-empty text matching the local C runtime.

### 62. Student, results, and calendar management system

**Student summary**

- By-value ID test on the temporary copy: local ID `1101`; stored roster ID remains `101`.
- Pointer ID test on the temporary copy after that: temporary ID becomes `601`; stored roster ID remains `101`.
- Student count: `4`
- Total GPA: `72.00`
- Average GPA: `18.00`
- Highest-GPA student: `Sara`, GPA `19.50`
- Pass threshold: `17.00`
- Passed: `3`
- Failed: `1`

**Records sorted by GPA ascending, then ID ascending**

| Order | ID | Name | GPA |
|---:|---:|---|---:|
| 1 | 103 | Reza | 16.50 |
| 2 | 101 | Ali | 18.00 |
| 3 | 104 | Mina | 18.00 |
| 4 | 102 | Sara | 19.50 |

**Month mapping**

| Student | Month number | Month name |
|---|---:|---|
| Ali | 7 | Mehr |
| Sara | 9 | Azar |
| Reza | 12 | Esfand |
| Mina | 1 | Farvardin |

**GPA histogram**

| GPA bin | Count |
|---|---:|
| `[16,17)` | 1 |
| `[17,18)` | 0 |
| `[18,19)` | 2 |
| `[19,20]` | 1 |

**Letter-grade stream**

- Valid total: `6`
- Counts: `A=2, B=1, C=1, D=1, F=1`
- Percentages: `A=33.33%`, `B=16.67%`, `C=16.67%`, `D=16.67%`, `F=16.67%`
- Cumulative percentages: `33.33%`, `50.00%`, `66.67%`, `83.33%`, `100.00%`

**Numeric utility panel**

- Arithmetic progression terms: `1, 3, 5, 7, 9`
- Arithmetic sum: `25`
- Sum of squares: `165`
- `29`: prime
- `F(8) = 21`
- Roots of `x*x - 5*x + 6 = 0`: `3` and `2`
- Proper divisors of `28`: `1, 2, 4, 7, 14`; sum `28`; perfect number

**Complex-number utility panel**

For `z1 = 3 + 4i` and `z2 = 1 - 2i`:

- Sum: `4 + 2i`
- Difference: `2 + 6i`
- Product: `11 - 2i`
- Quotient: `-1 + 2i`
- Conjugate of `z1`: `3 - 4i`
- Modulus of `z1`: `5`

**Text-import checkpoint**

For `Student=Sara;GPA=19.5;Month=Azar`:

- Student: `Sara`
- GPA: `19.50`
- Month: `Azar`

**Date validation**

- `2023-02-29`: invalid Gregorian date

