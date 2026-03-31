# Matplotlib Guide

> **Note**: This guide is compiled from various internet resources and online learning materials including official documentation, tutorials, and educational platforms.

A guide to Matplotlib - Python's essential plotting library for data visualization.

## What is Matplotlib?

Matplotlib is Python's fundamental plotting library, providing:
- Publication-quality 2D and 3D plots
- Multiple output formats (PNG, PDF, SVG, etc.)
- Interactive plotting capabilities
- Seamless integration with NumPy and Pandas

### Why Matplotlib?
- Flexible customization of all plot elements
- Extensive plot types (line, scatter, bar, histogram, etc.)
- Large community and comprehensive documentation
- Foundation for advanced visualization libraries

## Notebook Overview

| File | Topics |
|------|--------|
| `basic_of_Matplotlib.ipynb` | Basic plotting, line plots, customization, labels |

## Core Concepts

### 1. Figure and Axes
- **Figure**: The overall plotting canvas
- **Axes**: Individual plot areas within the figure

### 2. Basic Plotting
```python
import matplotlib.pyplot as plt
import numpy as np

x = np.array([1, 2, 3, 4])
y = np.array([1, 4, 2, 3])

plt.plot(x, y)
plt.title("Simple Line Plot")
plt.show()
```

### 3. Plot Types
- Line plots: `plt.plot()`
- Scatter plots: `plt.scatter()`
- Bar charts: `plt.bar()`
- Histograms: `plt.hist()`

### 4. Customization
```python
plt.plot(x, y, color='red', linestyle='--', marker='o')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.title('Custom Plot')
plt.legend(['Data'])
```

## Resources

- [Official Documentation](https://matplotlib.org/stable/contents.html)
- [Tutorials](https://matplotlib.org/stable/tutorials/index.html)
- [Gallery](https://matplotlib.org/stable/gallery/index.html)

2. Create basic plots:
   ```python
   plt.plot(x, y)
   plt.show()
   ```

3. Customize your plots:
   ```python
   plt.title("My Plot")
   plt.xlabel("X-axis")
   plt.ylabel("Y-axis")
   ```

## Resources

- [Official Documentation](https://matplotlib.org/stable/contents.html)
- [Tutorials](https://matplotlib.org/stable/tutorials/index.html)
- [Gallery](https://matplotlib.org/stable/gallery/index.html)
- [Cheat Sheet](https://matplotlib.org/cheatsheets/)
