> **Note**: This guide is compiled from various internet resources and online learning materials including official documentation, tutorials, and educational platforms.

# NumPy Documentation & Learning Guide

A comprehensive guide to mastering NumPy - the fundamental package for numerical computing in Python.

## Table of Contents
- [What is NumPy?](#what-is-numpy)
- [Module Overview](#module-overview)
- [Core Concepts](#core-concepts)
- [Learning Path](#learning-path)
- [Key Topics by Phase](#key-topics-by-phase)
- [Common Operations](#common-operations)
- [Best Practices](#best-practices)
- [Resources](#resources)

## What is NumPy?

NumPy (Numerical Python) is a fundamental library for:
- **Array Computing**: Efficient operations on multi-dimensional arrays
- **Mathematical Functions**: Numerical operations and computations
- **Linear Algebra**: Matrix operations and linear algebra
- **Random Number Generation**: Statistical sampling and randomness
- **Integration with Other Libraries**: Foundation for SciPy, Pandas, Matplotlib, etc.

### Why NumPy?
- **Performance**: 10-100x faster than pure Python for numerical operations
- **Convenience**: Concise syntax for complex mathematical operations
- **Memory Efficient**: Elements stored contiguously in memory
- **Vectorization**: Element-wise operations without explicit loops

## Module Overview

| Notebook | File | Topics |
|----------|------|--------|
| Phase 1 | `01_phase.ipynb` | NumPy basics, array creation, data types |
| Phase 2 | `02_phase.ipynb` | Array indexing, slicing, reshaping |
| Phase 3 | `03_phase.ipynb` | Mathematical functions, operations |
| Phase 4 | `04_phase.ipynb` | Advanced indexing, broadcasting, file I/O |

## Core Concepts

### 1. NumPy Arrays (ndarray)
The fundamental data structure in NumPy.

**Characteristics**:
- Homogeneous collection (all elements same type)
- Fixed size (determined at creation)
- Multi-dimensional (1D, 2D, 3D, etc.)
- Memory efficient

**Example**:
```python
import numpy as np

# 1D array
arr1d = np.array([1, 2, 3, 4, 5])

# 2D array
arr2d = np.array([[1, 2, 3], [4, 5, 6]])

# 3D array
arr3d = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
```

### 2. Data Types (dtype)
Specifies the type of elements in the array.

**Common dtypes**:
- `int32`, `int64`: Integer types
- `float32`, `float64`: Floating-point types
- `bool`: Boolean values
- `complex64`, `complex128`: Complex numbers
- `object`: Python objects
- `string_`: Unicode strings

**Example**:
```python
arr_int = np.array([1, 2, 3], dtype=np.int32)
arr_float = np.array([1, 2, 3], dtype=np.float64)
arr_bool = np.array([True, False, True], dtype=bool)
```

### 3. Array Creation
Multiple ways to create arrays.

**Methods**:
```python
# From lists
arr = np.array([1, 2, 3])

# Special arrays
zeros = np.zeros((3, 4))          # Zeros array
ones = np.ones((3, 4))            # Ones array
eye = np.eye(3)                   # Identity matrix
arange = np.arange(0, 10, 2)      # Range of values
linspace = np.linspace(0, 1, 5)   # Linear spaced values
random = np.random.rand(3, 4)     # Random values
```

### 4. Indexing and Slicing
Accessing array elements.

**Indexing**:
```python
arr = np.array([10, 20, 30, 40, 50])
arr[0]        # 10
arr[-1]       # 50
arr[1:4]      # [20, 30, 40]
arr[::2]      # [10, 30, 50]
```

**2D Indexing**:
```python
arr2d = np.array([[1, 2, 3], [4, 5, 6]])
arr2d[0, 1]   # 2
arr2d[0, :]   # [1, 2, 3]
arr2d[:, 1]   # [2, 5]
```

### 5. Broadcasting
Automatically expanding arrays for operations.

**Rule**: Arrays are compatible if:
- They have the same number of dimensions, OR
- One has fewer dimensions than the other

**Example**:
```python
a = np.array([1, 2, 3])        # shape (3,)
b = np.array([[1], [2], [3]])  # shape (3, 1)
c = a + b                       # shape (3, 3) - broadcasted
```

### 6. Vectorization
Performing operations without explicit loops.

**Traditional Loop**:
```python
result = []
for i in range(1000000):
    result.append(i * 2)
```

**NumPy Vectorization**:
```python
arr = np.arange(1000000)
result = arr * 2  # Much faster!
```

## Learning Path

### Beginner (Week 1)
1. **Phase 1**: NumPy basics and array creation
   - Create arrays from lists
   - Understand data types
   - Basic array properties
   - Reshaping arrays

2. **Phase 2**: Indexing and slicing
   - 1D indexing
   - Multi-dimensional indexing
   - Boolean indexing
   - Fancy indexing

### Intermediate (Week 2)
3. **Phase 3**: Mathematical operations
   - Element-wise operations
   - Mathematical functions (sin, cos, sqrt, etc.)
   - Statistical functions
   - Linear algebra operations

4. **Phase 4**: Advanced techniques
   - Broadcasting rules
   - Advanced indexing
   - File I/O (saving/loading arrays)
   - Performance optimization

### Advanced (Week 3+)
- Custom functions with vectorization
- Integration with Pandas and Matplotlib
- Real-world data processing
- Performance profiling and optimization

## Key Topics by Phase

### Phase 1: Fundamentals
- **Array Creation Methods**
  ```python
  np.array(), np.zeros(), np.ones(), np.arange(), np.linspace()
  ```

- **Array Attributes**
  ```python
  arr.shape, arr.size, arr.dtype, arr.ndim
  ```

- **Data Types**
  - Choose appropriate dtype for memory efficiency
  - Use `astype()` to convert types

- **Array Reshaping**
  ```python
  arr.reshape(), arr.flatten(), arr.ravel()
  ```

### Phase 2: Indexing and Selection
- **Basic Indexing**
  ```python
  arr[0], arr[-1], arr[1:5]
  ```

- **Multi-dimensional Indexing**
  ```python
  arr[row, col], arr[row, :], arr[:, col]
  ```

- **Boolean Indexing**
  ```python
  arr[arr > 5], arr[arr == 0]
  ```

- **Fancy Indexing**
  ```python
  arr[[0, 2, 4]], arr[np.array([1, 3, 5])]
  ```

### Phase 3: Mathematical Operations
- **Element-wise Operations**
  ```python
  arr + 1, arr * 2, arr / 2, arr ** 2
  ```

- **Mathematical Functions**
  ```python
  np.sin(), np.cos(), np.sqrt(), np.exp(), np.log()
  ```

- **Aggregation Functions**
  ```python
  arr.sum(), arr.mean(), arr.std(), arr.max(), arr.min()
  ```

- **Linear Algebra**
  ```python
  np.dot(), np.cross(), np.linalg.inv(), np.linalg.det()
  ```

### Phase 4: Advanced Topics
- **Broadcasting**
  - Automatically expand dimensions for operations
  - Rules and limitations

- **File I/O**
  ```python
  np.save(), np.load(), np.savez()
  ```

- **Performance Optimization**
  - Use vectorization instead of loops
  - Memory layout optimization
  - Use appropriate data types

## Common Operations

| Operation | Code | Result |
|-----------|------|--------|
| Create array | `np.array([1, 2, 3])` | [1, 2, 3] |
| Array shape | `arr.shape` | Dimensions tuple |
| Transpose | `arr.T` | Transposed array |
| Sort | `np.sort(arr)` | Sorted array |
| Reshape | `arr.reshape(3, 2)` | New shape |
| Sum | `np.sum(arr)` | Sum of elements |
| Mean | `np.mean(arr)` | Average value |
| Standard deviation | `np.std(arr)` | Standard deviation |
| Random array | `np.random.rand(3, 4)` | Random values |
| Unique elements | `np.unique(arr)` | Unique values |

## Best Practices

### 1. Choose Appropriate Data Types
```python
# Good
arr = np.array([1, 2, 3], dtype=np.int32)

# Avoid
arr = np.array([1, 2, 3], dtype=object)
```

### 2. Use Vectorization
```python
# Good - vectorized
result = arr * 2 + 1

# Avoid - loop
result = np.array([x * 2 + 1 for x in arr])
```

### 3. Understand Broadcasting
```python
# Broadcasting works
a = np.array([1, 2, 3])        # (3,)
b = np.array([[1], [2], [3]])  # (3, 1)
c = a + b                        # (3, 3) - OK

# Not broadcasting
a = np.array([1, 2, 3])        # (3,)
b = np.array([1, 2])           # (2,) - Error!
# c = a + b  # ValueError
```

### 4. Use View Operations When Possible
```python
# View (efficient)
arr2 = arr[0:5]

# Copy (memory overhead)
arr2 = arr[0:5].copy()
```

### 5. Document Your Code
```python
# Good
arr = np.array([1, 2, 3, 4, 5])
filtered = arr[arr > 2]  # Keep only elements > 2

# Better
arr = np.array([1, 2, 3, 4, 5])
threshold = 2
filtered = arr[arr > threshold]  # Keep elements above threshold
```

## Common Mistakes to Avoid

### 1. Modifying Views Instead of Copies
```python
# Modifies original
arr2 = arr[0:5]
arr2[0] = 999  # arr[0] is now 999

# Safe - use copy
arr2 = arr[0:5].copy()
arr2[0] = 999  # arr[0] unchanged
```

### 2. Incorrect Broadcasting
```python
# Wrong - shapes not compatible
a = np.array([1, 2, 3])
b = np.array([1, 2, 3, 4])
# c = a + b  # ValueError

# Correct
a = np.array([1, 2, 3]).reshape(3, 1)
b = np.array([1, 2])
# c = a + b  # OK
```

### 3. Type Confusion
```python
# Careful with integer division
a = np.array([5, 10, 15], dtype=np.int32)
b = a / 2  # Results in float64

# Explicit casting needed
b = a / 2.0  # float64
b = a // 2   # int32
```

## Practice Exercises

### Exercise 1: Array Creation
```python
# Create a 5x5 array with values from 1 to 25
arr = np.arange(1, 26).reshape(5, 5)
```

### Exercise 2: Filtering
```python
# Create array and get elements > 10
arr = np.array([5, 15, 8, 20, 12, 3])
result = arr[arr > 10]
```

### Exercise 3: Mathematical Operations
```python
# Calculate sum, mean, std of array
arr = np.random.rand(100)
print(f"Sum: {np.sum(arr)}")
print(f"Mean: {np.mean(arr)}")
print(f"Std: {np.std(arr)}")
```

### Exercise 4: Broadcasting
```python
# Add row vector to each row of matrix
matrix = np.ones((3, 4))
row_vec = np.array([1, 2, 3, 4])
result = matrix + row_vec
```

## Resources

### Official Documentation
- [NumPy Official Docs](https://numpy.org/doc/)
- [NumPy API Reference](https://numpy.org/doc/stable/reference/)

### Online Learning
- [Real Python NumPy Tutorial](https://realpython.com/numpy-tutorial/)
- [DataCamp NumPy Basics](https://www.datacamp.com/)
- [NumPy Cheat Sheet](https://assets.datacamp.com/blog_assets/Numpy_Python_Cheat_Sheet.pdf)

### Useful Functions Summary

**Array Creation**
- `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()`, `np.linspace()`

**Array Manipulation**
- `reshape()`, `flatten()`, `transpose()`, `concatenate()`, `stack()`

**Mathematical**
- `np.sum()`, `np.mean()`, `np.std()`, `np.sin()`, `np.cos()`, `np.sqrt()`

**Linear Algebra**
- `np.dot()`, `np.linalg.inv()`, `np.linalg.det()`, `np.linalg.solve()`

**Random**
- `np.random.rand()`, `np.random.randn()`, `np.random.randint()`

**File I/O**
- `np.save()`, `np.load()`, `np.savez()`

## Troubleshooting

### Import Error
```python
# Ensure NumPy is installed
# pip install numpy
import numpy as np
```

### Shape Mismatch Error
```python
# Check array shapes
arr1.shape  # (5,)
arr2.shape  # (3,)
# Incompatible - adjust as needed
```

### Memory Issues
```python
# Use appropriate data types
arr = np.zeros(1000000, dtype=np.float32)  # More efficient than float64
```

---

**Next Steps**: Start with Phase 1, progress through each phase sequentially, and practice with real-world datasets!

For detailed exercises and solutions, refer to each phase notebook in the `Numpy/` folder.
