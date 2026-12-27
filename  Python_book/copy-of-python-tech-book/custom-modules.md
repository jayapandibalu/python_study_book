---
description: >-
  Custom modules are Python files that you create yourself to organize and reuse
  your own code.  For example, while developing your calculator application,
  instead of writing every operation inside main
---

# Custom Modules

### **1. LEARN — Understand custom modules**

#### **What is a custom module?**

A custom module is a `.py` file created by a developer that contains reusable variables, functions, classes or other Python statements.

Example:

```
MyProject/
│
├── main.py
└── calculator.py
```

**calculator.py**

```
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

**main.py**

```
import calculator

print(calculator.add(10, 5))
print(calculator.subtract(10, 5))
```

Output:

```
15
5
```

Here:

* `calculator.py` = custom module.
* `main.py` = main application.
* `import calculator` = imports your module.
* `calculator.add()` = accesses its function.

#### **1.1 Four ways to import a custom module**

**Method 1 — Import the complete module**

```
import calculator

print(calculator.add(10, 5))
```

**Method 2 — Import a specific function**

```
from calculator import add

print(add(10, 5))
```

**Method 3 — Import with an alias**

```
import calculator as calc

print(calc.add(10, 5))
```

**Method 4 — Import multiple functions**

```
from calculator import add, subtract

print(add(10, 5))
print(subtract(10, 5))
```

###
