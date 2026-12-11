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
