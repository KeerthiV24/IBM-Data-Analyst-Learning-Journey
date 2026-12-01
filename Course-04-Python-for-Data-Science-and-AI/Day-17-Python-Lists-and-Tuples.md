# Day 17 – Python Lists and Tuples

📅 **Date:** 28 November 2026  
📚 **Course:** 04 – Python for Data Science & AI: Hands-on Development  
📖 **Module:** 01 – Introduction to Python

## 🎯 Topics Covered

### 1. Introduction to Lists

- A list is a built-in Python data type.
- It stores an ordered collection of elements.
- Lists are created using square brackets `[]`.
- Elements are separated by commas.

**Example:**

```python
fruits = ["apple", "banana", "orange", "mango"]
print(fruits)
```

### 2. List Indexing and Slicing

- Indexing is used to access individual elements.
- Python indexing starts from `0`.
- Negative indexing allows access from the end of a list.
- Slicing extracts a range of elements.

**Examples:**

```python
my_list = [10, 20, 30, 40, 50]

print(my_list[0])    # 10
print(my_list[-1])   # 50
print(my_list[1:4])  # [20, 30, 40]
print(my_list[:3])   # [10, 20, 30]
print(my_list[2:])   # [30, 40, 50]
```

**Slicing Syntax:**

```python
list_name[start:end:step]
```

### 3. Modifying a List

- List elements can be modified using their index.
- The `del` statement can remove an element at a specified index.

**Example:**

```python
my_list = [10, 20, 30, 40, 50]

my_list[1] = 25
print(my_list)

del my_list[2]
print(my_list)
```

### 4. Important Python List Methods

| Method | Description |
|---|---|
| `append()` | Adds an element to the end of a list |
| `copy()` | Creates a shallow copy of a list |
| `count()` | Counts occurrences of an element |
| `extend()` | Adds multiple elements from an iterable |
| `insert()` | Inserts an element at a specified index |
| `pop()` | Removes and returns an element |
| `remove()` | Removes the first occurrence of a value |
| `reverse()` | Reverses the order of elements |
| `sort()` | Sorts list elements in ascending or descending order |

**Example:**

```python
fruits = ["apple", "banana", "orange"]

fruits.append("mango")
fruits.insert(1, "grape")
fruits.remove("banana")

print(fruits)
```

### 5. Understanding the pop() Method

The `pop()` method removes and returns an element.

```python
my_list = [10, 20, 30, 40, 50]

removed_element = my_list.pop(2)

print(removed_element)  # 30
print(my_list)          # [10, 20, 40, 50]
```

Without an index, `pop()` removes the last element.

### 6. Sorting and Reversing Lists

- `sort()` arranges elements in ascending order by default.
- `sort(reverse=True)` arranges elements in descending order.
- `reverse()` reverses the current order of elements.

```python
numbers = [5, 2, 8, 1, 9]

numbers.sort()
print(numbers)  # [1, 2, 5, 8, 9]

numbers.sort(reverse=True)
print(numbers)  # [9, 8, 5, 2, 1]
```

### 7. Introduction to Tuples

- A tuple is a built-in Python data type.
- It stores an ordered collection of elements.
- Tuples are created using parentheses `()`.
- Elements are separated by commas.

**Example:**

```python
fruits = ("apple", "banana", "orange")
print(fruits)
```

### 8. Important Tuple Methods and Functions

| Method / Function | Description |
|---|---|
| `count()` | Counts occurrences of a specified element |
| `index()` | Returns the index of the first occurrence |
| `sum()` | Calculates the sum of numeric elements |
| `min()` | Returns the smallest element |
| `max()` | Returns the largest element |
| `len()` | Returns the number of elements |

**Examples:**

```python
fruits = ("apple", "banana", "apple", "orange")

print(fruits.count("apple"))  # 2
print(fruits.index("apple"))  # 0
```

```python
numbers = (10, 20, 5, 30)

print(sum(numbers))  # 65
print(min(numbers))  # 5
print(max(numbers))  # 30
print(len(numbers))  # 4
```

## 💡 Key Learning Outcomes

- Understood how to create and work with Python lists.
- Practiced positive and negative indexing.
- Learned list slicing and modifying list elements.
- Explored important list methods such as `append()`, `extend()`, `insert()`, `pop()` and `remove()`.
- Practiced sorting and reversing lists.
- Understood how to create and access tuples.
- Learned useful tuple methods and built-in functions.

## 🚀 Next Steps

- Practice Python list operations and methods.
- Solve list indexing and slicing exercises.
- Practice tuple operations and functions.
- Continue learning Python programming concepts.

## 📌 Progress

**Day 17:** Completed – Python Lists, List Methods, Indexing, Slicing and Tuples.

---

#IBMDataAnalyst #Python #PythonProgramming #DataScience #DataAnalytics #LearningJourney
