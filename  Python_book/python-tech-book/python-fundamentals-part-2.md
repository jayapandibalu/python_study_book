---
description: >-
  In Python, Loop, Decision, and Function are three fundamental programming The
  goal is to understand what each type stores, what operations it supports, how
  it behaves, and how to use it in real progra
---

# python fundamentals part-2

## **1. Loop — Repetition**

**Definition:** A loop repeatedly executes a block of code while a condition or iteration rule allows it.

Python has two main loops:

#### `for` **loop**&#x20;

Used to iterate over a sequence or iterable.

```python
for number in range(1, 6):
    print(number)
```

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

Output: **(output only string)**

```
1
2
3
4
5
```

#### `while` **loop**

Repeats while a condition is `True`.

```python
number = 1

while number <= 5:
    print(number)
    number += 1
```

#### **Execution flow (dry run)**

| Iteration | number | Condition | Output |
| --------- | ------ | --------- | ------ |
| 1         | 1      | True      | 1      |
| 2         | 2      | True      | 2      |
| 3         | 3      | True      | 3      |
| 4         | 4      | True      | 4      |
| 5         | 5      | True      | 5      |
| 6         | 6      | False     | Stops  |

Output: **(output only number)**

```
1
2
3
4
5
```

**Loop control statements**

| Statement  | Purpose                     |
| ---------- | --------------------------- |
| `break`    | Stops the loop              |
| `continue` | Skips to the next iteration |
| `pass`     | Does nothing; placeholder   |

## **2. Decision — Selection**

**Definition:** Decision-making checks conditions and selects which block of code should execute.

`if`

```python
age = 20

if age >= 18:
    print("Adult")
```

`if-else`

```python
age = 16

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

`if-elif-else`

```python
mark = 75

if mark >= 90:
    print("Grade A")
elif mark >= 70:
    print("Grade B")
else:
    print("Grade C")
```

**Conditional expression (ternary) ⇒ true + false**

```python
age = 20
result = "Adult" if age >= 18 else "Minor"
```



### **3.Comprehension**

**Comprehension** – Creates a new collection from an iterable using a compact expression, optionally with conditions.

There are four main types:

| Type                     | Syntax example            |
| ------------------------ | ------------------------- |
| List comprehension       | `[x for x in data]`       |
| Set comprehension        | `{x for x in data}`       |
| Dictionary comprehension | `{x: x**2 for x in data}` |
| Generator comprehension  | `(x for x in data)`       |

```python
numbers = [1, 2, 3, 4, 5]

squares = [x**2 for x in numbers]
evens = [x for x in numbers if x % 2 == 0]

print(squares)
print(evens)
```

### **4. Attributes**

**Attributes** – Named values or functions associated with an object, accessed using dot notation.

Two common categories:

| Type              | Meaning                                       |
| ----------------- | --------------------------------------------- |
| Data attributes   | Store information about an object.            |
| Method attributes | Provide operations associated with an object. |

```python
text = "python"

print(text.upper())  # Method
print(text.__class__)  # Attribute
```

Useful built-in functions:

* `getattr()` – Gets an attribute.
* `setattr()` – Sets an attribute.
* `hasattr()` – Checks whether an attribute exists.
* `delattr()` – Deletes an attribute.
* `dir()` – Lists available attributes.

### **5. Parameters and Arguments**

**Parameter** – A variable defined in a function to receive input.

**Argument** – An actual value passed to a function when calling it.

```python
def add(a, b):  # Parameters
    return a + b

print(add(10, 20))  # Arguments
```

#### **Types of parameters**

| Type                                | Example             |
| ----------------------------------- | ------------------- |
| Positional or positional-or-keyword | `def add(a, b)`     |
| Default                             | `def add(a, b=10)`  |
| Keyword-only                        | `def add(*, a)`     |
| Positional-only                     | `def add(a, /)`     |
| Variable positional                 | `def add(*args)`    |
| Variable keyword                    | `def add(**kwargs)` |

## **6. Function — Reusable task**

**Definition:** A function is a reusable block of code designed to perform a specific task. It can accept inputs and return an output.

#### **Basic function**

```python
def greet():
    print("Hello")

greet()
```

**Function with parameters**

```python
def greet(name):
    print("Hello", name)

greet("Python")
```

**Function with return**

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

**Function components**

| Component     | Purpose                            |
| ------------- | ---------------------------------- |
| `def`         | Defines a function                 |
| Function name | Identifies the function            |
| Parameters    | Receive input values               |
| Arguments     | Values passed during a call        |
| Function body | Contains the task logic            |
| `return`      | Sends a result back                |
| Function call | Executes the function              |
| `lambda`      | Creates a small anonymous function |

### `args` **— Multiple positional arguments**

* `*` collects extra positional arguments.
* Stores them in a **tuple**.
* You don't need to know how many arguments will be passed.

```python
def add(*args):
    print(args)
    print(type(args))

add(10, 20, 30, 40)
```

Output:

```
(10, 20, 30, 40)
<class 'tuple'>
```



### `**kwargs` **— Multiple keyword arguments**

* `**` collects extra keyword arguments.
* Stores them in a **dictionary**.
* Each argument has a key and value.

```python
def details(**kwargs):
    print(kwargs)
    print(type(kwargs))

details(name="John", age=25, city="Chennai")
```

Output:

```
{'name': 'John', 'age': 25, 'city': 'Chennai'}
<class 'dict'>
```
