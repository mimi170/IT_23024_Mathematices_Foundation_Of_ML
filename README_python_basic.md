## Definition of Class

A class in Python is a blueprint for creating objects. It contains attributes and methods.

## Creating an Empty Class

```python
class BookClass:
    pass
```
## Python Naming Conventions

### 1. Camel Case
The first word starts with a lowercase letter, and each following word starts with an uppercase letter.

```python
studentName = "Mimi"
bookTitle = "Python"
```

### 2. Pascal Case (Upper Camel Case)
Each word starts with an uppercase letter.

```python
class StudentInfo:
    pass

class BookClass:
    pass
```

### 3. Snake Case
Words are separated by underscores, and all letters are lowercase.

```python
student_name = "Mimi"
book_title = "Python"
```

### 4. Upper Snake Case (Constant Case)
All letters are uppercase, and words are separated by underscores.

```python
MAX_SIZE = 100
PI_VALUE = 3.1416
STUDENT_NAME = "Mimi"
```
## Definition of Instantiation

Instantiation is the process of creating an object (instance) from a class in Python.

## Example: Creating a Class and Objects

```python
# Creating a class
class BookClass:
    pass

# Creating objects (Instantiation)
book1 = BookClass()
book2 = BookClass()

# Displaying objects
print(book1)
print(book2)
```
## 1. Attributes in Python

**Definition:** Attributes are variables defined inside a class that store data or describe the properties of an object.

### Example: Class Attributes

```python
class BookClass:
    title = "Python Programming"
    author = "John"

# Creating an object
book1 = BookClass()

# Accessing attributes
print(book1.title)
print(book1.author)
```

**Output:**
```text
Python Programming
John
```

## 2. Methods in Python

**Definition:** A method is a function defined inside a class that describes the behavior or actions of an object.

### Example: Class Method

```python
class BookClass:
    def display(self):
        print("Welcome to Python Programming")

# Creating an object
book1 = BookClass()

# Calling the method
book1.display()
```
## Constructor (`__init__`) in Python

**Definition:** The `__init__()` method is a special method in Python that is automatically called when an object is created. It is used to initialize the object's attributes.

## Example: Using `__init__()`

```python
# Creating a class
class BookClass:
    def __init__(self, title, author):
        self.title = title
        self.author = author

# Creating objects
book1 = BookClass("Python Programming", "John")
book2 = BookClass("Data Science", "David")

# Accessing attributes
print(book1.title)
print(book1.author)

print(book2.title)
print(book2.author)
```

## Output

```text
Python Programming
John
Data Science
David
```

**Output:**
```text
Welcome to Python Programming
```
## Inheritance in Python

**Definition:** Inheritance is an object-oriented programming concept in which one class (child class) inherits the attributes and methods of another class (parent class). It helps to reuse existing code.

## Example: Inheritance in Python

```python
# Parent class
class Book:
    def display(self):
        print("This is a book.")

# Child class
class PythonBook(Book):
    pass

# Creating an object
book1 = PythonBook()

# Calling inherited method
book1.display()
```

## Output

```text
This is a book.
```
### Python Basics – Quick Recap

**Why Python?**

- Simple, readable syntax
- Large ecosystem of libraries
- Preferred language for ML, DS

### Core Concepts

- **Variables and data types:** `int`, `float`, `str`, `bool`, `list`
- **Conditions and loops:** `if`, `for`, `while`
- **Functions:** Define reusable code blocks with `def`



**1. Function:** A function is a reusable block of code that performs a specific task.

**2. Data Types:** Data types define the type of data a variable can store, such as `int`, `float`, `str`, and `bool`.

**3. List:** A list is an ordered and mutable collection of items in Python. It is created using square brackets `[]`.

### 1. Basic Functions, Data Types & List

**Example 1: Basic Function**

```python
def print_your_name(name):
    print(f"your name is {name}")

print_your_name("Your Name")
```

**Example 2: Function and Data Types**

```python
def info_function(name, age, height):
    print("the data type of age is", type(age))
    print("the data type of height is", type(height))
    print("the data type of name is", type(name))
    return f"your name is {name}, age is {age} and height is {height} cm"

function_result = info_function("Your Name", 31, 175.5)
print(function_result)
print(type(function_result))
```

**Example 3: List**

```python
marks = [31, 42, 27]

print("the data type of marks is", type(marks))
print("your marks are", marks)
print("your marks are", marks[0], marks[1], marks[2])
```
### Loop, Condition ও Even Number Printer Function

**Example 1: Loop and Condition**

```python
for i in range(10):
    if (i + 1) % 2 == 0:
        print(i + 1)
```

**Example 2: Even Number Printer Function**

```python
def even_number_printer(n):
    for i in range(n):
        if (i + 1) % 2 == 0:
            print(i + 1)

even_number_printer(50)
```
### Introduction to NumPy in Python Programming

**NumPy (Numerical Python)** is a powerful Python library used for numerical and scientific computing. It provides a special data structure called an **N-dimensional array (ndarray)** to store and process numerical data efficiently.

### How NumPy Is Used

1. **Array Creation:** Creates one-dimensional, two-dimensional, and multidimensional arrays.
2. **Mathematical Operations:** Performs addition, subtraction, multiplication, division, and other mathematical calculations.
3. **Array Manipulation:** Reshapes, joins, splits, sorts, and indexes arrays.
4. **Statistical Operations:** Calculates mean, median, standard deviation, minimum, and maximum values.
5. **Linear Algebra:** Performs matrix multiplication, transpose, inverse, and determinant calculations.
6. **Random Number Generation:** Generates random numbers and random arrays.
7. **Data Analysis:** Helps process and analyze large numerical datasets.
8. **Machine Learning:** Supports numerical calculations used in ML algorithms.

### Why Use NumPy?

- Faster than traditional Python lists for numerical operations.
- Uses memory efficiently.
- Supports multidimensional arrays.
- Provides many built-in mathematical functions.
- Makes complex numerical calculations easier.

### Importing NumPy

```python
import numpy as np
```

Here, `np` is the standard alias used for NumPy.

### Introduction to Pandas

1. Understand what Pandas is and why it's used.
2. Load real-world datasets (like CSV files).
3. Explore, clean, and transform data.
4. Perform aggregations and basic analysis.
5. Apply concepts via a mini hands-on project.

### Problem Before Pandas

NumPy arrays are powerful but lack labels.

Hard to analyze tabular (row-column) data with plain arrays.

Real-world data comes in CSV, Excel, SQL, and JSON formats, not arrays.

### Pandas to the Rescue

- Built on top of NumPy.
- Two core structures:
  - **Series:** 1D labeled array.
  - **DataFrame:** 2D labeled table (rows + columns).
 
### Pandas Series and DataFrame Example

```python
import pandas as pd

# Series example
s = pd.Series([10, 20, 30], index=['a', 'b', 'c'])

# DataFrame example
df = pd.DataFrame({
    'Name': ['Alice', 'Bob'],
    'Age': [25, 30]
})
```
### Why Pandas?

Pandas is the foundation of modern data science in Python.

| **Need** | **Pandas Feature** |
|---|---|
| Handle CSV/Excel/SQL files | `read_csv`, `read_excel`, `read_sql` |
| Filter, clean, and transform | `.loc[]`, `.dropna()`, `.fillna()`, `.map()` |
| Group and summarize data | `.groupby()`, `.agg()` |
| Integrate with visualization | Works well with Matplotlib & Seaborn |

### Pandas Series: An Introduction

**What is a Series?**

A Series is a 1-dimensional labeled array. It can hold any data type: integers, floats, strings, and even Python objects.

Think of it as a single column of a spreadsheet or a dictionary with ordering.

### Pandas DataFrame: An Introduction

A DataFrame is a two-dimensional labeled data structure in Pandas. It's similar to an Excel spreadsheet or an SQL table, with rows and columns, each having labels (index and column names).

> It is the core data structure of Pandas and the most commonly used object for analyzing structured data.

### DataFrame Structure

A DataFrame is made up of:

- Rows (records)
- Columns (features or attributes)
- An Index (row labels)

### Benefits of Pandas DataFrame

| **Benefit** | **Description** |
|---|---|
| **Labeled Data** | Easy access using column names or row labels. |
| **Flexible Selection** | Slice by row/column labels or positions. |
| **Easy Data Loading** | Read from CSV, Excel, SQL, JSON, etc. |
| **Integrated Cleaning** | Handle missing values and type conversion. |
| **Built-in Aggregation** | `.groupby()`, `.agg()`, `.sum()`, `.mean()` |
| **Transformation Pipelines** | Filtering, sorting, merging, and reshaping. |
| **ML-Ready** | Used as input/output in Scikit-learn, XGBoost, etc. |

### Exploring the Data


df.head()      # First 5 rows
df.tail()      # Last 5 rows
df.info()      # Data types and non-null counts
df.describe()  # Summary statistics

### Accessing Columns

df['species']                  # Single column
df[['sepal_length', 'species']]  # Multiple columns

### Accessing Rows

df.iloc[0]     # Row by index position
df.loc[0]      # Row by label
df.iloc[0:3]   # First 3 rows

### Conditional Filtering

df[df['sepal_length'] > 6]

df[(df['sepal_length'] > 6) & (df['species'] == 'setosa')]

### Column Operations

df['sepal_ratio'] = df['sepal_length'] / df['sepal_width']

# Data Visualization Libraries for ML

### What will you learn from this lecture?

- Understand the importance of visualization in ML
- Learn how to use Matplotlib and Seaborn
- Explore interactive plots with Plotly
- Identify data patterns, correlations, and potential preprocessing steps
- Perform a hands-on EDA (Exploratory Data Analysis) on the Titanic dataset

  ### DATA VISUALIZATION IN THE MACHINE LEARNING WORKFLOW

- **Exploratory Data Analysis (EDA):** Understand the shape, distribution, outliers, and patterns in data before training any model.
- **Feature Engineering:** Discover important features and relationships.
- **Model Interpretation:** Visualize residuals, feature importances, confusion matrices, etc.
- **Presentation:** Communicate insights with stakeholders.

### Matplotlib - Foundation for All Plots

Matplotlib is like the "C language" of visualization – fundamental but powerful. Most modern libraries (like Seaborn and Pandas plotting) are built on it.

**Importing Matplotlib**

import matplotlib.pyplot as plt
### Introduction to Scikit-learn

By the end of this lecture, students will:

1. Understand the ML pipeline using Scikit-learn.
2. Learn KNN & Decision Trees.
3. Perform data preprocessing and evaluation.
4. Implement an end-to-end classification pipeline.

### What is Machine Learning?

> Machine Learning is the field of study that gives computers the ability to learn **without being explicitly programmed**.

### Types of ML

- **1. Supervised Learning:** Predict based on labeled data (e.g., classification, regression).
- **2. Unsupervised Learning:** Discover patterns without labels (e.g., clustering).
- **3. Reinforcement Learning:** Learn via rewards/punishments.

### THE ML WORKFLOW

- **1. Data Collection:** Gather data (CSV, API, sensors, etc.).
- **2. Data Preprocessing:** Handle missing values, scale data.
- **3. Train/Test Split:** Separate training and testing data.
- **4. Model Training:** Use algorithm to learn from training data.
- **5. Model Evaluation:** Measure accuracy, precision, recall.
- **6. Inference:** Make predictions on new data.

  ### What is Scikit-learn?

- Scikit-learn is Python's most-used ML library for traditional models.
- Built on NumPy, SciPy, and Matplotlib.
- Provides consistent API for:
  - Models (`fit`, `predict`)
  - Preprocessing
  - Evaluation
  - Pipelines
