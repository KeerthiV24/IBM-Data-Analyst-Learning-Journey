# Day 25 – Python File Handling

**Date:** 14 December 2026  
**Course:** Python for Data Science, AI & Development  
**Topic:** Writing, Appending and Copying Files

### Topics Covered
- Creating and writing data into files using `open()` and `write()`.
- Writing multiple lines using lists and loops.
- Appending new information using append (`a`) mode.
- Copying contents from one file to another.
- Understanding different file modes in Python.
- Using the `with` statement for automatic file closing.

### Important Python File Modes

| Mode | Purpose |
|---|---|
| `r` | Read a file |
| `w` | Write and overwrite a file |
| `a` | Append data to a file |
| `x` | Create a new file |
| `r+` | Read and write |
| `w+` | Write and read |
| `a+` | Append and read |
| `rb` | Read binary file |
| `wb` | Write binary file |

### Practical Code Examples

**1. Writing to a file**
```python
with open("Example.txt", "w") as file:
    file.write("Hello Python\n")
    file.write("Learning File Handling")
```

**2. Writing multiple lines using a loop**
```python
Lines = ["Line 1", "Line 2", "Line 3"]

with open("Example.txt", "w") as file:
    for line in Lines:
        file.write(line + "\n")
```

**3. Appending data**
```python
with open("Example.txt", "a") as file:
    file.write("New information\n")
```

**4. Copying file contents**
```python
with open("source.txt", "r") as source:
    with open("destination.txt", "w") as destination:
        for line in source:
            destination.write(line)
```

### Key Learnings
- `write()` writes data into a file.
- `\n` creates a new line.
- `w` mode overwrites existing content.
- `a` mode adds new content without erasing existing data.
- `with open()` automatically closes the file.

### Mini Quiz – Practice

1. Which mode is used to append data to an existing file?  
   **Answer:** `a`

2. Which method is used to write data into a file?  
   **Answer:** `write()`

3. Which symbol represents a new line in Python?  
   **Answer:** `\n`

4. Which file mode overwrites existing content?  
   **Answer:** `w`

5. Which mode creates a file only if it does not already exist?  
   **Answer:** `x`

6. What is the advantage of using `with open()`?  
   **Answer:** It automatically closes the file after the block executes.

### Day 25 Outcome
Learned how to create, write, append and copy files in Python, along with understanding different file modes and efficient file handling techniques.
