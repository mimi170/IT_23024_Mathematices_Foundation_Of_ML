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
