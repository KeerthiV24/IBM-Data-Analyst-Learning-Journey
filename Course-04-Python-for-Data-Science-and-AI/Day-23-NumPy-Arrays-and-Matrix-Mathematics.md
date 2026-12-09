# Day 23 – NumPy Arrays and Matrix Mathematics

**Course:** Course 04 – Python for Data Science & AI: Hands-on Development

## Topics Covered

### 1. Introduction to NumPy

- Learned about NumPy (Numerical Python).
- Understood the importance of NumPy in numerical and scientific computing.
- Explored efficient array structures and multi-dimensional arrays.
- Learned how NumPy supports element-wise operations and mathematical calculations.
- Understood NumPy integration with Pandas, SciPy and Matplotlib.
- Explored the performance advantages of NumPy over traditional Python lists.

### 2. Creating NumPy Arrays

- Practised importing NumPy using `import numpy as np`.
- Learned to create one-dimensional arrays.
- Practised creating two-dimensional arrays (matrices) using `np.array()`.

**Example:**

```python
import numpy as np

# Creating a 1D array
arr_1d = np.array([1, 2, 3, 4, 5])

# Creating a 2D array
arr_2d = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
```

### 3. NumPy Array Attributes

Learned important NumPy array attributes:

- `ndim` – Returns the number of dimensions.
- `shape` – Returns the dimensions of an array.
- `size` – Returns the total number of elements.
- `dtype` – Returns the data type of array elements.

**Example:**

```python
print(arr_2d.ndim)
print(arr_2d.shape)
print(arr_2d.size)
print(arr_2d.dtype)
```

### 4. Array Indexing and Slicing

- Practised accessing elements in one-dimensional arrays.
- Learned to access specific elements in two-dimensional arrays.
- Explored row and column selection.
- Practised extracting elements using slicing.

**Example:**

```python
print(arr_1d[2])
print(arr_2d[1, 2])
print(arr_2d[1, :])
print(arr_2d[:, 1])
```

### 5. Vector Mathematics – 1D Arrays

- Understood that one-dimensional arrays are called vectors.
- Learned about row vectors and column vectors.
- Practised vector addition and subtraction.
- Explored element-wise multiplication.
- Learned scalar addition, subtraction and multiplication.
- Understood that vector operations are performed on corresponding elements.

**Example:**

```python
vector1 = np.array([1, 2, 3])
vector2 = np.array([4, 5, 6])

print(vector1 + vector2)
print(vector1 - vector2)
print(vector1 * vector2)

# Scalar multiplication
print(vector1 * 2)
```

### 6. Matrix Mathematics – 2D Arrays

- Learned that two-dimensional arrays are called matrices.
- Explored mathematical operations on matrices.
- Understood matrix multiplication using the dot product.
- Learned the dimension compatibility rule for matrix multiplication.
- Explored how matrix multiplication changes the shape of the resulting matrix.

**Matrix multiplication example:**

```python
matrix1 = np.array([[1, 2], [3, 4]])
matrix2 = np.array([[5, 6], [7, 8]])

result = np.dot(matrix1, matrix2)

print(result)
```

**Output:**

```text
[[19 22]
 [43 50]]
```

**Matrix multiplication rule:**

For an (m × n) matrix multiplied by an (n × p) matrix, the resulting matrix has dimensions (m × p).

### 7. Additional NumPy Operations

Explored useful NumPy functions and operations:

- `np.sqrt()` – Calculates square roots.
- `np.sum()` – Calculates the sum of array elements.
- `np.mean()` – Calculates the average.
- `np.max()` – Finds the maximum value.
- `np.min()` – Finds the minimum value.
- `reshape()` – Changes the shape of an array.
- `.T` – Transposes a multi-dimensional array.
- `np.dot()` – Performs dot product or matrix multiplication.

**Example:**

```python
arr = np.array([1, 2, 3, 4, 5, 6])

print(np.sum(arr))
print(np.mean(arr))
print(np.max(arr))
print(np.min(arr))
print(np.sqrt(arr))

# Reshaping
reshaped_arr = arr.reshape(2, 3)

# Transposing
transposed_arr = reshaped_arr.T
```

## Key Learning Outcomes

- Understand NumPy fundamentals and its applications in Data Science.
- Create and work with one-dimensional and two-dimensional arrays.
- Understand array attributes, indexing and slicing.
- Perform vector addition, subtraction and multiplication.
- Understand scalar arithmetic and element-wise operations.
- Learn matrix multiplication and dot product.
- Apply mathematical functions to NumPy arrays.
- Perform array reshaping and transposition.

## Day 23 Status

**Completed:** NumPy Fundamentals, 1D and 2D Arrays, Vector Mathematics, Matrix Operations and Mathematical Functions.

**Course 04 Status:** In Progress.
