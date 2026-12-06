# Day 22 – Python File Handling, Pandas and NumPy

**Date:** 04 December 2026  
**Course:** Course 04 – Python for Data Science & AI: Hands-on Development

## Topics Covered

### 1. Reading Files in Python                         

- Learned how to open files using Python's `open()` function.
- Understood file paths and file modes.
- Practised reading file contents using `read()`.
- Explored file properties such as `name` and `mode`.
- Learned how to close files using `close()`.
- Used the `with open()` statement to manage files automatically.
- Practised reading files line by line using loops.

**Example:**
```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)
```

### 2. Writing Files in Python

- Learned how to open files in write mode.
- Practised writing content using the `write()` method.
- Explored writing files using the `with open()` statement.

**Example:**
```python
with open("example.txt", "w") as file:
    file.write("This is my first file.")
```

### 3. Loading Data Using Pandas

- Learned how to import the Pandas library.
- Practised loading CSV files using `pd.read_csv()`.
- Explored loading Excel files using `pd.read_excel()`.
- Worked with Pandas DataFrames.
- Practised viewing data using `head()`.

**Example:**
```python
import pandas as pd

df = pd.read_csv("file.csv")
print(df.head())
```

### 4. Working with and Saving Data Using Pandas

- Explored DataFrame rows and columns.
- Practised accessing columns.
- Extracted unique values using `unique()`.
- Applied filtering conditions using comparison operators.
- Created a filtered DataFrame.
- Learned to save DataFrame data as a CSV file using `to_csv()`.

**Example:**
```python
unique_years = df["released"].unique()

filtered_df = df[df["released"] > 1979]

filtered_df.to_csv("new_songs.csv", index=False)
```

### 5. Introduction to NumPy One-Dimensional Arrays

- Learned the basics of one-dimensional arrays.
- Imported NumPy using `import numpy as np`.
- Practised creating arrays using `np.array()`.
- Explored array data types using `dtype`.
- Learned array properties such as:
  - `size`
  - `ndim`
  - `shape`
  - `dtype`

**Example:**
```python
import numpy as np

a = np.array([0, 1, 2, 3, 4])

print(a)
print(a.ndim)
print(a.shape)
print(a.size)
print(a.dtype)
```

### 6. NumPy Indexing and Slicing

- Practised accessing array elements using indexing.
- Learned how to modify array elements.
- Explored extracting selected elements using slicing.

**Example:**
```python
a = np.array([100, 1, 2, 3, 4])

print(a[0])
print(a[1:4])
```

### 7. Basic NumPy Array Operations

- Learned vector addition and subtraction.
- Practised performing arithmetic operations on NumPy arrays.
- Explored element-wise array operations.

**Example:**
```python
u = np.array([1, 0])
v = np.array([0, 1])

addition = u + v
subtraction = u - v

print(addition)
print(subtraction)
```

## Key Learning Outcomes

- Understand Python file reading and writing.
- Work with files using `open()` and `with open()`.
- Load CSV and Excel data using Pandas.
- Filter, explore and save DataFrame data.
- Create and understand NumPy one-dimensional arrays.
- Perform array indexing, slicing and basic arithmetic operations.

## Day 22 Status

**Completed:** Python File Handling, Pandas Data Loading and Saving, NumPy One-Dimensional Arrays and Basic Array Operations.

**Course 04 Status:** In Progress.
