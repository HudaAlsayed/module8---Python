# Discovery Piscine – Module 8: Python Functions

## Overview

Module 8 focuses on Python functions and variable scope.

The exercises introduce function definition, function calls, parameters, return values, command-line arguments, loops, conditions, default parameters, type checking, and local and global variables.

## Learning Objectives

- Define and call Python functions.
- Understand function parameters and arguments.
- Use `return` to return values from functions.
- Work with command-line arguments using `sys.argv`.
- Use loops and conditional statements.
- Understand default parameters.
- Check data types using `isinstance()`.
- Understand local and global variable scope.

## Project Structure

```text
module8/
├── ex00/
│   └── hello_all.py
├── ex01/
│   └── upcase_it.py
├── ex02/
│   └── downcase_all.py
├── ex03/
│   └── greetings_for_all.py
├── ex04/
│   └── functions_everywhere.py
└── ex05/
    └── scope_that.py
```

## Exercises

### Exercise 00 – hello_all.py

**Objective:** Define and call a function.

- Create a function named `hello()`.
- Display `Hello, everyone!`.
- Call the function.

**Main concepts:** Function definition, function calls, and `print()`.

**Expected output:**

```text
Hello, everyone!
```

### Exercise 01 – upcase_it.py

**Objective:** Create a function that converts a string to uppercase.

- Define `upcase_it()`.
- Accept a string parameter.
- Use `.upper()` to convert the string.
- Return the result.

**Main concepts:** Parameters, return values, and string methods.

**Expected output:**

```text
HELLO
```

### Exercise 02 – downcase_all.py

**Objective:** Convert all command-line arguments to lowercase.

- Import the `sys` module.
- Define `downcase_it()`.
- Process each command-line argument.
- Display `none` if no arguments are provided.

**Main concepts:** `sys.argv`, `.lower()`, `for` loops, slicing, and `len()`.

**Example:**

```bash
./downcase_all.py "HELLO WORLD" "PYTHON"
```

**Expected output:**

```text
hello world
python
```

### Exercise 03 – greetings_for_all.py

**Objective:** Create a greeting function with a default parameter and type checking.

- Define `greetings()`.
- Use `noble stranger` as the default name.
- Check whether the argument is a string using `isinstance()`.
- Display an error if the argument is not a string.

**Main concepts:** Default parameters, data types, `isinstance()`, and conditional statements.

**Expected output:**

```text
Hello, Alexandra.
Hello, Wil.
Hello, noble stranger.
Error! It was not a name.
```

### Exercise 04 – functions_everywhere.py

**Objective:** Create functions to shrink or enlarge strings to eight characters.

- `shrink()` displays the first eight characters.
- `enlarge()` adds `Z` until the string reaches eight characters.
- Strings longer than eight characters are shortened.
- Strings shorter than eight characters are enlarged.
- Strings already eight characters long remain unchanged.
- Display `none` if no arguments are provided.

**Main concepts:** Functions, `while` loops, `if` / `elif` / `else`, string slicing, and `len()`.

**Example:**

```bash
./functions_everywhere.py "lol" "physically" "backpack"
```

**Expected output:**

```text
lolZZZZZ
physical
backpack
```

### Exercise 05 – scope_that.py

**Objective:** Understand variable scope in Python.

- Define an `add_one()` function.
- Pass a variable as a parameter.
- Add one to the local parameter.
- Display the original variable before and after calling the function.
- Observe the result.

**Main concepts:** Local variables, global variables, function parameters, and variable scope.

**Expected output:**

```text
5
5
```

The original global variable remains unchanged because the function reassigns its local parameter.

## How to Run the Exercises

Navigate to the module directory:

```bash
cd ~/discovery_piscine/module8
```

Make the scripts executable:

```bash
chmod +x ex00/hello_all.py
chmod +x ex01/upcase_it.py
chmod +x ex02/downcase_all.py
chmod +x ex03/greetings_for_all.py
chmod +x ex04/functions_everywhere.py
chmod +x ex05/scope_that.py
```

Run each exercise:

```bash
cd ex00 && ./hello_all.py
cd ../ex01 && ./upcase_it.py
cd ../ex02 && ./downcase_all.py
cd ../ex03 && ./greetings_for_all.py
cd ../ex04 && ./functions_everywhere.py
cd ../ex05 && ./scope_that.py
```

## Technologies Used

- Python 3
- VS Code
- Linux / Unix terminal
- Git and GitHub

## Key Takeaways

By completing Module 8, I practised:

1. Creating reusable functions.
2. Passing arguments to functions.
3. Returning values using `return`.
4. Processing command-line arguments.
5. Using loops and conditional statements.
6. Working with strings and their built-in methods.
7. Understanding local and global variable scope.

## Learning Resources

- [Python Functions – W3Schools](https://www.w3schools.com/python/python_functions.asp)
- [Python Scope – W3Schools](https://www.w3schools.com/python/python_scope.asp)
- [Python Conditions – W3Schools](https://www.w3schools.com/python/python_conditions.asp)
- [Python Loops – W3Schools](https://www.w3schools.com/python/python_for_loops.asp)
- [Python Strings – W3Schools](https://www.w3schools.com/python/python_strings.asp)

---

**Project:** 42 Discovery Piscine  
**Module:** 8  
**Language:** Python 3  
**Status:** Completed
