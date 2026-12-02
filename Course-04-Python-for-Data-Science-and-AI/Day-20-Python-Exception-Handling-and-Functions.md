# Day 20 – Python Exception Handling and Functions

**Date:** 02 December 2026  
**Course:** Python for Data Science & AI: Hands-on Development  
**Platform:** IBM Data Analyst Professional Certificate – Coursera

## Topics Covered

### 1. Understanding Exceptions

- Learned what exceptions are and why they occur during program execution.
- Understood the difference between errors and exceptions.
- Learned how Python raises exceptions when unexpected situations occur.
- Understood how exceptions can be handled to prevent programs from terminating unexpectedly.

### 2. Common Python Exceptions

Studied common Python exceptions with examples:

- `ZeroDivisionError` – Occurs when dividing a number by zero.
- `ValueError` – Occurs when an inappropriate value is used.
- `FileNotFoundError` – Occurs when a requested file does not exist.
- `IndexError` – Occurs when accessing an invalid list index.
- `KeyError` – Occurs when accessing a dictionary key that does not exist.
- `TypeError` – Occurs when an operation is applied to an incompatible data type.
- `AttributeError` – Occurs when accessing an unavailable attribute or method.
- `ImportError` – Occurs when an import cannot be completed.

### 3. Exception Handling Using Try and Except

- Learned how to use `try` and `except` blocks.
- Practised handling exceptions gracefully.
- Understood how to display custom error messages.
- Learned how program execution continues after an exception is handled.

Example:

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Error: Cannot divide by zero")

print("Outside try and except block")
```

### 4. Introduction to Python Functions

- Learned what functions are and why they are important.
- Understood the importance of modularity and code reusability.
- Learned how functions receive inputs, perform tasks and return outputs.
- Studied the benefits of functions, including readability, debugging and maintenance.

### 5. Built-in and User-defined Functions

Practised commonly used built-in functions:

- `len()` – Returns the length of a sequence.
- `sum()` – Calculates the sum of elements.
- `max()` – Returns the maximum value.
- `min()` – Returns the minimum value.

Learned how to define functions using `def`, pass parameters and use the `return` statement.

### 6. Function Parameters, Docstrings and Return Statements

- Learned how to pass parameters and arguments to functions.
- Practised creating functions with multiple parameters.
- Understood docstrings and how they document functions.
- Learned how `return` sends a result back to the calling code.
- Understood the purpose of the `pass` statement as a placeholder.

### 7. Global and Local Variable Scope

- Learned about global variables and local variables.
- Understood where variables can be accessed and used.
- Practised accessing global and local variables inside functions.
- Learned why local variables cannot normally be accessed outside their function.

### 8. Using Functions with Loops and Data Structures

- Practised using functions together with loops.
- Learned how functions improve code organization and reusability.
- Created functions to add and remove elements from a list.
- Practised using list methods such as `append()` and `remove()`.

## Practical Learning

- Practised Python exception handling using `try` and `except`.
- Created user-defined functions using `def`.
- Worked with function parameters and return values.
- Practised built-in Python functions.
- Explored global and local variable scope.
- Used functions with loops and lists.

## Key Takeaways

- Understand how Python exceptions occur and how to handle them.
- Identify common Python exceptions.
- Use `try` and `except` for exception handling.
- Create reusable functions using `def`.
- Understand parameters, arguments, docstrings and return statements.
- Differentiate between global and local scope.
- Use functions to organize and modify data structures.

**Status:** Completed

Continuing my IBM Data Analyst learning journey by strengthening my Python programming fundamentals through practical examples and exercises.
