---
description: >-
  A Python module is a file containing Python code that you can reuse in another
  Python program. Modules help developers organize code, avoid repetition, and
  build maintainable applications.
---

# Modules

### **1. LEARN — Understand modules**

#### **1.1 What is a module?**

A module is a `.py` file containing reusable Python code, such as:

* Variables
* Functions
* Classes
* Statements

Example project:

```
calculator/
│
├── main.py
└── operations.py
```

**operations.py**

```
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

**main.py**

```
import operations

result = operations.add(10, 5)

print(result)
```

Output:

```
15
```

Here:

* `operations.py` is the module.
* `main.py` imports and uses that module.
* `operations.add()` calls the function inside it.

#### **1.2 Types of Python modules**

| Type                     | Meaning                           | Examples                             |
| ------------------------ | --------------------------------- | ------------------------------------ |
| Built-in modules         | Included with Python              | `math`, `random`, `os`, `sys`        |
| Standard library modules | Provided with Python installation | `json`, `csv`, `datetime`, `pathlib` |
| Third-party modules      | Installed separately              | `requests`, `numpy`, `pandas`        |
| User-defined modules     | Created by developers             | `operations.py`, `database.py`       |

#### **1.3 Import techniques**

**Method 1 — Import entire module**

```
import math

print(math.sqrt(25))
```

**Method 2 — Import specific function**

```
from math import sqrt

print(sqrt(25))
```

**Method 3 — Import with alias**

```
import math as m

print(m.sqrt(36))
```

**Method 4 — Import multiple functions**

```
from math import sqrt, factorial

print(sqrt(49))
print(factorial(5))
```

**Method 5 — Import everything**

```
from math import *

print(sqrt(64))
```

Avoid `import *` in larger projects because it can create naming conflicts and make code harder to understand.

#### **1.4 Useful standard modules**

| Module     | Purpose                        | Example                   |
| ---------- | ------------------------------ | ------------------------- |
| `math`     | Mathematical operations        | `math.sqrt(25)`           |
| `random`   | Random values                  | `random.randint(1, 10)`   |
| `datetime` | Date and time                  | `datetime.datetime.now()` |
| `os`       | Operating-system operations    | `os.getcwd()`             |
| `sys`      | Python interpreter information | `sys.version`             |
| `json`     | JSON data handling             | `json.load(file)`         |
| `csv`      | CSV file handling              | `csv.reader(file)`        |
| `pathlib`  | File paths                     | `Path("data.txt")`        |

#### **1.5 Module execution and** `__name__`

Python provides a special variable called `__name__`.

```
print(__name__)
```

When you run this file directly, the output is:

```
__main__
```

When Python imports that file as a module, its `__name__` is normally the module's name.

This is why developers use:

```
def main():
    print("Application started")

if __name__ == "__main__":
    main()
```

It allows a file to work both as an executable program and as an importable module.

### **2. PREDICT — Predict the output**

Do not run the code yet. Predict the output first.

**Exercise 1**

```
import math

print(math.sqrt(81))
print(math.factorial(4))
```

**Exercise 2**

```
import random

print(random.randint(1, 1))
```

**Exercise 3**

```
from math import pi

print(pi)
```

**Exercise 4**

`operations.py`

```
def multiply(a, b):
    return a * b
```

`main.py`

```
import operations

print(operations.multiply(6, 7))
```

**Exercise 5**

```
print(__name__)
```

### **3. RUN — Execute the code**

Create this folder:

```
python_modules/
│
├── main.py
├── operations.py
└── student.py
```

**operations.py**

```
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Cannot divide by zero"
    return a / b
```

**student.py**

```
student_name = "Arun"
student_marks = 85

def display_student():
    print("Name:", student_name)
    print("Marks:", student_marks)
```

**main.py**

```
import operations
import student

print("Calculator")
print(operations.add(10, 20))
print(operations.multiply(5, 4))
print(operations.divide(10, 2))

print("\nStudent Details")
student.display_student()
```

Run from the terminal:

```
python main.py
```

Expected output:

```
Calculator
30
20
5.0

Student Details
Name: Arun
Marks: 85
```

### **4. INVESTIGATE — Understand the execution**

Answer these questions:

1. Why do we create separate `.py` files?
2. What happens when `import operations` executes?
3. Why do we write `operations.add()` instead of just `add()`?
4. What is the difference between `import math` and `from math import sqrt`?
5. What happens if the imported module does not exist?
6. What is the purpose of `__name__`?
7. Can one module import another module?
8. What happens if two modules contain functions with the same name?

#### **Module import flow**

**main.py**

import operations

**operations.py**

Python loads the module and makes its names available

**main.py**

operations.add(10, 20)

**Result: 30**

### **5. MODIFY — Change the program**

Complete these modifications:

1. Add a `subtract()` function to `operations.py`.
2. Add a `power()` function using `**`.
3. Create a `percentage()` function.
4. Import only `add` and `multiply` instead of importing the entire module.
5. Rename the imported module using an alias.
6. Create a `teacher.py` module.
7. Import both `student.py` and `teacher.py` into `main.py`.
8. Add a main guard using `if __name__ == "__main__":`.

### **6. CORRECT — Debugging practice**

Find the errors before looking at the explanations.

**Bug 1 — Incorrect module name**

```
import operation

print(operations.add(5, 5))
```

**Bug 2 — Incorrect import**

```
from math import sqrt

print(math.sqrt(100))
```

**Bug 3 — Missing file**

```
import calculator

print(calculator.add(5, 10))
```

Assume there is no `calculator.py` file or installed module named `calculator`.

**Bug 4 — Name conflict**

```
import math

math = 100

print(math.sqrt(25))
```

**Bug 5 — Missing function**

`operations.py`

```
def add(a, b):
    return a + b
```

`main.py`

```
import operations

print(operations.multiply(5, 5))
```

### **7. MAKE — Build a modular calculator**

Practical project

Create a calculator application using separate modules.

#### **Project structure**

```
calculator/
│
├── main.py
│
├── basic.py
│
├── scientific.py
│
├── conversion.py
│
└── history.py
```

| Module          | Responsibilities                                |
| --------------- | ----------------------------------------------- |
| `main.py`       | Application menu and control                    |
| `basic.py`      | Addition, subtraction, multiplication, division |
| `scientific.py` | Power, square root, factorial                   |
| `conversion.py` | Temperature, length, weight                     |
| `history.py`    | Save and display calculation history            |

Example `basic.py`:

```
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

Example `main.py`:

```
import basic
import scientific

def main():
    print("1. Addition")
    print("2. Subtraction")
    print("3. Square root")

    choice = input("Choose operation: ")

    if choice == "1":
        print(basic.add(10, 5))

    elif choice == "2":
        print(basic.subtract(10, 5))

    elif choice == "3":
        print(scientific.square_root(25))

if __name__ == "__main__":
    main()
```

You will create the other modules yourself.
