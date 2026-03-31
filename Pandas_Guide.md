> **Note**: This guide is compiled from various internet resources and online learning materials including official documentation, tutorials, and educational platforms.

# Pandas Documentation & Learning Guide

A comprehensive guide to mastering Pandas - the essential library for data manipulation and analysis in Python.

## Table of Contents
- [What is Pandas?](#what-is-pandas)
- [Module Overview](#module-overview)
- [Core Concepts](#core-concepts)
- [Learning Path](#learning-path)
- [Key Topics by Module](#key-topics-by-module)
- [Common Operations](#common-operations)
- [Best Practices](#best-practices)
- [Real-World Examples](#real-world-examples)
- [Resources](#resources)

## What is Pandas?

Pandas (Python Data Analysis Library) is the go-to tool for:
- **Data Manipulation**: Load, transform, and reshape data
- **Data Cleaning**: Handle missing values, duplicates, and inconsistencies
- **Data Analysis**: Statistical analysis and summarization
- **Data Visualization Integration**: Works seamlessly with Matplotlib
- **Multi-Format Support**: Read from CSV, JSON, Excel, SQL, and more

### Why Pandas?
- **DataFrame Structure**: Spreadsheet-like interface for tabular data
- **Easy Data Import**: Read from multiple file formats
- **Powerful Filtering**: Select and filter data with ease
- **Built-in Statistics**: Quick statistical analysis functions
- **Integration**: Works with NumPy, Matplotlib, Scikit-learn, and others

## Module Overview

| Notebook | File | Topics |
|----------|------|--------|
| Series | `01_Series.ipynb` | 1D labeled data, creation, operations |
| DataFrame | `02_DataFrame.ipynb` | 2D labeled data, creation, manipulation |
| Importing | `03_Importing.ipynb` | Loading data from CSV, JSON, Excel |
| Filtering | `04_Filtering.ipynb` | Selecting, filtering, querying data |
| Aggregation | `05_Aggregation.ipynb` | Grouping, aggregation, pivot tables |
| Data Cleaning | `06_Data_Cleaning.ipynb` | Handling missing values, duplicates |

## Core Concepts

### 1. Series
A one-dimensional labeled array with an index.

**Characteristics**:
- Similar to a column in a spreadsheet
- Has both values and associated index labels
- Can hold any data type (int, float, string, object)
- Alignment by index labels

**Example**:
```python
import pandas as pd

# From list
s = pd.Series([10, 20, 30, 40])

# With custom index
s = pd.Series([10, 20, 30, 40], index=['a', 'b', 'c', 'd'])

# From dictionary
s = pd.Series({'a': 10, 'b': 20, 'c': 30})

# Access values
s['a']       # 10
s[0]         # 10
s.iloc[0]    # Positional access
```

### 2. DataFrame
A two-dimensional labeled data structure (like a table).

**Characteristics**:
- Similar to a spreadsheet with rows and columns
- Each column is a Series
- Has both row index and column names
- Can support multiple data types

**Example**:
```python
# From dictionary of lists
df = pd.DataFrame({
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35],
    'City': ['NYC', 'LA', 'Chicago']
})

# From list of dictionaries
df = pd.DataFrame([
    {'Name': 'Alice', 'Age': 25},
    {'Name': 'Bob', 'Age': 30}
])

# Access data
df['Name']           # Column
df.loc[0]            # Row by index
df.iloc[0]           # Row by position
df.loc[0, 'Name']    # Specific cell
```

### 3. Index
Labels for rows and columns in Series and DataFrames.

**Types**:
- **RangeIndex**: Default integer index (0, 1, 2, ...)
- **Index**: Named index from list or array
- **MultiIndex**: Multi-level hierarchical index
- **DatetimeIndex**: Time-based index

**Example**:
```python
# Set custom index
df.index = ['row1', 'row2', 'row3']

# Set column index from values
df.set_index('Name')

# Reset index
df.reset_index()

# Multi-level index
df.set_index(['City', 'Name'])
```

### 4. Data Types (dtypes)
Specifies the type of data in each column.

**Common dtypes**:
- `int64`: Integer numbers
- `float64`: Floating-point numbers
- `object`: Strings and mixed types
- `bool`: Boolean values
- `datetime64`: Date and time
- `category`: Categorical data

**Example**:
```python
# Check data types
df.dtypes

# Convert data types
df['Age'] = df['Age'].astype(int)
df['Date'] = pd.to_datetime(df['Date'])
df['City'] = df['City'].astype('category')
```

### 5. Missing Data (NaN)
Handling missing or null values.

**Identification**:
```python
df.isnull()      # Check for NaN
df.notnull()     # Check for not NaN
df.isna()        # Same as isnull()
df.notna()       # Same as notnull()
```

**Handling**:
```python
df.dropna()                          # Remove rows with NaN
df.dropna(subset=['Age'])            # Remove where Age is NaN
df.fillna(0)                         # Replace NaN with 0
df.fillna(method='ffill')            # Forward fill
df['Age'].fillna(df['Age'].mean())   # Fill with mean
```

## Learning Path

### Beginner (Week 1)
1. **Series**: Understand 1D labeled data
   - Creating Series from different sources
   - Accessing Series elements
   - Basic Series operations

2. **DataFrame**: Work with 2D data
   - Creating DataFrames
   - Accessing rows and columns
   - Basic DataFrame properties

### Intermediate (Week 2)
3. **Importing Data**: Load data from files
   - Read CSV files
   - Read JSON files
   - Handle different separators and encodings

4. **Filtering & Selection**: Extract specific data
   - Boolean indexing
   - Conditional filtering
   - Query syntax

### Advanced (Week 2-3)
5. **Aggregation**: Summarize and group data
   - GroupBy operations
   - Aggregation functions
   - Pivot tables

6. **Data Cleaning**: Prepare data for analysis
   - Handle missing values
   - Remove duplicates
   - Data type conversions
   - Outlier detection

## Key Topics by Module

### Module 1: Series
- **Series Creation**
  ```python
  pd.Series(data, index=index, name=name)
  ```

- **Series Attributes**
  ```python
  s.index, s.values, s.dtype, s.size, s.name
  ```

- **Series Operations**
  ```python
  s + 1, s * 2, s / s.mean()
  ```

- **Series Methods**
  ```python
  s.sum(), s.mean(), s.std(), s.describe()
  ```

### Module 2: DataFrame
- **DataFrame Creation**
  ```python
  pd.DataFrame(data, index=index, columns=columns)
  ```

- **DataFrame Access**
  ```python
  df['column']           # Column as Series
  df[['col1', 'col2']]   # Multiple columns as DataFrame
  df.loc[index, 'col']   # Label-based
  df.iloc[row, col]      # Position-based
  ```

- **DataFrame Manipulation**
  ```python
  df.head(), df.tail()   # First/last rows
  df.info()              # Info about DataFrame
  df.describe()          # Statistical summary
  df.shape               # Dimensions
  ```

- **Adding & Removing**
  ```python
  df['New_Col'] = values              # Add column
  df.drop('Col', axis=1)              # Remove column
  df.drop(0, axis=0)                  # Remove row
  ```

### Module 3: Importing Data
- **Reading CSV**
  ```python
  df = pd.read_csv('file.csv')
  df = pd.read_csv('file.csv', sep=';')
  df = pd.read_csv('file.csv', encoding='utf-8')
  ```

- **Reading JSON**
  ```python
  df = pd.read_json('file.json')
  df = pd.read_json('file.json', orient='records')
  ```

- **Reading Excel**
  ```python
  df = pd.read_excel('file.xlsx')
  df = pd.read_excel('file.xlsx', sheet_name='Sheet1')
  ```

- **Reading SQL**
  ```python
  df = pd.read_sql('SELECT * FROM table', connection)
  ```

### Module 4: Filtering & Selection
- **Boolean Indexing**
  ```python
  df[df['Age'] > 25]
  df[df['City'] == 'NYC']
  df[(df['Age'] > 25) & (df['City'] == 'NYC')]
  ```

- **Query Method**
  ```python
  df.query('Age > 25 and City == "NYC"')
  ```

- **isin() Method**
  ```python
  df[df['City'].isin(['NYC', 'LA'])]
  ```

- **String Methods**
  ```python
  df[df['Name'].str.contains('Alice')]
  df[df['Email'].str.endswith('@gmail.com')]
  ```

- **Slicing**
  ```python
  df[1:5]                # Rows by position
  df.loc['b':'d']        # Rows by label
  df.loc['b', 'Age']     # Specific cell
  ```

### Module 5: Aggregation
- **GroupBy Basic**
  ```python
  grouped = df.groupby('City')
  grouped['Age'].mean()     # Mean age by city
  grouped.size()            # Count by city
  ```

- **Multiple Aggregations**
  ```python
  df.groupby('City')['Age'].agg(['mean', 'min', 'max'])
  df.groupby('City').agg({'Age': 'mean', 'Salary': 'sum'})
  ```

- **Pivot Tables**
  ```python
  pd.pivot_table(df, values='Salary', index='City', aggfunc='mean')
  ```

- **Crosstab**
  ```python
  pd.crosstab(df['City'], df['Gender'])
  ```

### Module 6: Data Cleaning
- **Handling Missing Values**
  ```python
  df.isnull().sum()                # Count missing per column
  df.dropna()                      # Remove rows with NaN
  df.fillna(0)                     # Fill with value
  df.fillna(method='ffill')        # Forward fill
  ```

- **Removing Duplicates**
  ```python
  df.duplicated()                  # Identify duplicates
  df.drop_duplicates()             # Remove duplicates
  df.drop_duplicates(subset=['Name'])  # Based on column
  ```

- **Data Type Conversion**
  ```python
  df['Age'] = df['Age'].astype(int)
  df['Date'] = pd.to_datetime(df['Date'])
  ```

- **String Cleaning**
  ```python
  df['Name'] = df['Name'].str.strip()           # Remove whitespace
  df['City'] = df['City'].str.lower()           # Convert to lowercase
  df['Name'] = df['Name'].str.replace(',', '')  # Replace characters
  ```

## Common Operations

| Operation | Code | Result |
|-----------|------|--------|
| Create Series | `pd.Series([1, 2, 3])` | Series with 3 values |
| Create DataFrame | `pd.DataFrame({'A': [1, 2]})` | DataFrame with 1 column |
| Read CSV | `pd.read_csv('file.csv')` | Load CSV data |
| Display first rows | `df.head()` | First 5 rows |
| Column info | `df.info()` | Data types and nulls |
| Statistics | `df.describe()` | Summary statistics |
| Filter rows | `df[df['Age'] > 25]` | Conditional selection |
| Group by | `df.groupby('City').mean()` | Aggregation by group |
| Handle nulls | `df.fillna(0)` | Replace missing data |
| Remove duplicates | `df.drop_duplicates()` | Unique rows only |

## Best Practices

### 1. Check Data Before Processing
```python
# Good - Explore first
print(df.head())
print(df.info())
print(df.describe())
print(df.isnull().sum())

# Then process
# ...
```

### 2. Handle Missing Data Explicitly
```python
# Good - Explicit handling
df_clean = df.dropna(subset=['critical_column'])
df_clean['optional_column'] = df_clean['optional_column'].fillna(0)

# Avoid - Silently missing data
# df = df  # Unhandled NaNs remain
```

### 3. Use Appropriate Data Types
```python
# Good - Correct types
df['Date'] = pd.to_datetime(df['Date'])
df['Category'] = df['Category'].astype('category')

# Avoid - Wrong types
# df['Date'] remains as object type
```

### 4. Create Copies When Needed
```python
# Good - Explicit copy to avoid warnings
df_copy = df.copy()
df_copy['NewCol'] = values

# Avoid - Working on view
df['NewCol'] = values  # May cause SettingWithCopyWarning
```

### 5. Use Query for Complex Filtering
```python
# Good - Readable
result = df.query('Age > 25 and City == "NYC"')

# Harder to read
result = df[(df['Age'] > 25) & (df['City'] == 'NYC')]
```

## Real-World Examples

### Example 1: Employee Data Analysis
```python
import pandas as pd

# Load data
employees = pd.read_csv('employees.csv')

# Check dataset
print(employees.head())
print(employees.info())

# Filter high earners
high_earners = employees[employees['Salary'] > 100000]

# Group by department
by_dept = employees.groupby('Department')['Salary'].agg(['mean', 'count'])

# Find missing values
print(employees.isnull().sum())

# Fill missing ages with mean
employees['Age'] = employees['Age'].fillna(employees['Age'].mean())
```

### Example 2: Sales Data Aggregation
```python
# Load sales data
sales = pd.read_csv('sales.csv')

# Convert date column
sales['Date'] = pd.to_datetime(sales['Date'])

# Total sales by product
product_sales = sales.groupby('Product')['Amount'].sum()

# Average order value by month
sales['Month'] = sales['Date'].dt.to_period('M')
monthly_avg = sales.groupby('Month')['Amount'].mean()

# Top customers
top_customers = sales.groupby('Customer')['Amount'].sum().sort_values(ascending=False).head(10)

# Remove duplicate orders
sales_clean = sales.drop_duplicates(subset=['OrderID'])
```

### Example 3: Data Cleaning Pipeline
```python
# Load raw data
df = pd.read_csv('raw_data.csv')

# 1. Remove duplicates
df = df.drop_duplicates()

# 2. Remove rows with critical missing values
df = df.dropna(subset=['UserID', 'Amount'])

# 3. Fill optional missing values
df['Notes'] = df['Notes'].fillna('N/A')

# 4. Fix data types
df['Amount'] = df['Amount'].astype(float)
df['Date'] = pd.to_datetime(df['Date'])

# 5. Clean strings
df['Name'] = df['Name'].str.strip().str.title()

# 6. Remove outliers (example: Amount > 3 std)
mean = df['Amount'].mean()
std = df['Amount'].std()
df = df[(df['Amount'] - mean).abs() <= 3 * std]

# Export cleaned data
df.to_csv('cleaned_data.csv', index=False)
```

## Common Mistakes to Avoid

### 1. SettingWithCopyWarning
```python
# Wrong - triggers warning
df[df['Age'] > 25]['Salary'] = 0

# Correct
df.loc[df['Age'] > 25, 'Salary'] = 0
```

### 2. Not Handling Data Types
```python
# Wrong - performs string comparison
df[df['Age'] > '25']   # Not numeric comparison

# Correct
df['Age'] = df['Age'].astype(int)
df[df['Age'] > 25]
```

### 3. Ignoring Missing Data
```python
# Wrong - includes NaN in calculations
mean_age = df['Age'].mean()  # NaN excluded automatically, but inconsistent

# Better - explicit handling
mean_age = df['Age'].dropna().mean()
```

### 4. Using iloc and loc Interchangeably
```python
# iloc - position based (wrong for label index)
df.iloc['row1']  # Error!

# loc - label based (correct)
df.loc['row1']   # Works

# iloc with position
df.iloc[0]       # Works
```

## Useful Functions Quick Reference

### Inspection
- `df.head()`, `df.tail()`, `df.info()`, `df.describe()`, `df.dtypes`

### Selection
- `df[['col1', 'col2']]`, `df.loc[]`, `df.iloc[]`, `df.query()`

### Filtering
- `df[df['col'] > value]`, `df[df['col'].isin([values])]`, `df[df['col'].str.contains()]`

### Data Cleaning
- `df.dropna()`, `df.fillna()`, `df.drop_duplicates()`, `df.astype()`

### Transformation
- `df.groupby()`, `df.pivot_table()`, `df.crosstab()`, `df.melt()`, `df.merge()`

### Export
- `df.to_csv()`, `df.to_json()`, `df.to_excel()`, `df.to_sql()`

## Resources

### Official Documentation
- [Pandas Official Docs](https://pandas.pydata.org/)
- [Pandas API Reference](https://pandas.pydata.org/docs/reference/)

### Online Learning
- [Real Python Pandas Tutorial](https://realpython.com/learning-paths/pandas-data-science/)
- [DataCamp Pandas Basics](https://www.datacamp.com/)
- [Pandas Cheat Sheet](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf)

### Books
- "Python for Data Analysis" by Wes McKinney (Pandas creator)
- "Pandas Cookbook" by Theodore Petrou

## Troubleshooting

### Import Error
```python
# Ensure Pandas is installed
# pip install pandas
import pandas as pd
```

### Column Not Found Error
```python
# Check available columns
print(df.columns)

# Use correct column name
df['CorrectColumnName']
```

### Memory Issues with Large Files
```python
# Read in chunks
chunks = pd.read_csv('large_file.csv', chunksize=10000)
for chunk in chunks:
    # Process chunk
    pass
```

### Date Parsing Issues
```python
# Specify date format explicitly
df['Date'] = pd.to_datetime(df['Date'], format='%d-%m-%Y')
```

---

**Next Steps**: Start with Series, progress through each module sequentially, and build projects with real datasets!

For detailed exercises and solutions, refer to each module notebook in the `Pandas/` folder.
