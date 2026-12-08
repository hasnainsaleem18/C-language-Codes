# C Language Codes

Programs written while learning C programming fundamentals: from "Hello programming" to pointers, file handling and small menu-driven projects. Most folders include a `ReadMe.md` with the original problem statements.

## Run a program

```bash
gcc "functions/celsiusToFahrenheit.c" -o program && ./program
```

Add `-lm` on Linux for programs that use `math.h`. Quote paths, since many folder and file names contain spaces. Programs that read or write files must be run from inside their own folder.

## Contents

| Folder | Topic |
| --- | --- |
| [Source Codes](Source%20Codes) | Language basics, one concept per file |
| [conditional_structures](conditional_structures) | `if` / `else` |
| [switch_case_&_for_loop](switch_case_%26_for_loop) | `switch`, `for`, recursion |
| [while & do while loops](while%20%26%20do%20while%20loops) | `while`, `do while` |
| [nested loops](nested%20loops) | Nested loops and patterns |
| [functions](functions) | Functions |
| [one dimensional array](one%20dimensional%20array) | 1-D arrays |
| [two dimensional array](two%20dimensional%20array) | 2-D arrays and array problems |
| [strings](strings) | Strings |
| [pointers & file handling](pointers%20%26%20file%20handling) | Pointers and file I/O |
| [Beginner Projects](Beginner%20Projects) | Small standalone projects |
| [Practice Questions](Practice%20Questions) | Short exercises |

### Beginner Projects

| File | What it does |
| --- | --- |
| `CalculateOvers.c` | Converts cricket balls to overs |
| `CardGameSimulation.c` | Guess-the-sum betting game against the computer |
| `FlightSeatReservationSystem.c` | Seat map with first, business and economy rows |
| `GPACalculator.c` | GPA from letter grades and credit hours |
| `Ice creamPriceCalculator.c` | Ice cream order against a budget (PKR) |
| `Loan Payment Calculator.c` | Loan payment calculator (unfinished) |
| `MatrixMultiplication.c` | Multiplies two matrices |
| `matrices.c` | Matrix multiplication with file input and output |
| `MaximumStockProfitFinder.c` | Best buy-then-sell profit in a price list |
| `RestaurantMenu.c` | Café ordering menu with tax and service charge |
| `UnionOfSets.c` | Union of two sets |
| `lexicographicalOrder.c` | Sorts string lists and writes the result to a file |
| `party.c` | Pizza, drinks and bill split for a party |
| `ring_count_challenge.c` | Awards a medal based on letters read from a file |

### Source Codes

| Concept | Files |
| --- | --- |
| Basics and I/O | `hello`, `formatted_input`, `formatted_output`, `char_var`, `constants`, `sizes`, `binary_exp` |
| Type conversion | `type_casting`, `explicit_casting` |
| Loops | `for_loop`, `for_loop2`, `for_break`, `nested_forloop`, `while_loop`, `dowhile_loop` |
| Functions and scope | `function_demo`, `addDigits`, `global_var`, `static`, `predefined`, `random` |
| Arrays, strings, pointers | `array`, `array_2`, `two_dim`, `string_1`, `pointers` |
| File handling | `file_handling1` to `file_handling10`: open, read, write, append, copy, count characters, lines and words |

### Conditionals

Largest of two or three numbers, even or odd, largest odd number, leap year, exam eligibility by attendance, cookie shipment boxes and containers, earthquake magnitude descriptor, quadratic equation, seminar fee.

### Switch and for loops

Vowel or consonant, factors, factorial (loop and recursion), nCr, primes in a range, counting primes, multiplication table, digit-based encryption, random walk (unfinished).

### While and do-while

Digit count, LCM, HCF, Armstrong number, perfect number, beverage survey tally.

### Nested loops

Star, number and letter patterns, the series Σ xᵏ/k!, perfect numbers, cricket match result, largest palindrome product, triangular numbers with many divisors.

### Functions

Third angle of a triangle, time to seconds, reverse a three-digit number, restaurant tax and tip, international fax cost, Celsius to Fahrenheit, triangle type.

### Arrays and strings

- **1-D:** min, max, average and even/odd counts; filling a 60-element array; counting occurrences.
- **2-D:** largest element, transpose, diagonal sum, second minimum, smallest missing positive integer, dice simulation.
- **Strings:** palindrome check, menu of string operations, encryption exercise.

### Pointers and file handling

Maximum of two numbers and multiplication tables through pointers; writing student details to a file and reading them back; processing a list of names from `names.txt`.

### Practice Questions

Repeated addition (`p1`), two-sum (`p2`), population growth of two towns (`p3`), distance per hour (`p5`).

## Notes

This is a learning archive, kept as written.

- Four files do not compile: `Beginner Projects/Loan Payment Calculator.c`, `Source Codes/string_1.c`, `switch_case_&_for_loop/RandomWalk.c`, and `two dimensional array/dice_simulation.c` (C++ code in a `.c` file).
- Some solutions are incomplete or have bugs on edge cases.
