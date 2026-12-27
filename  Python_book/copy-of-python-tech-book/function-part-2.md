---
description: >-
  These two levels take you beyond basic Python programming and introduce
  techniques used in real-world software development.
---

# Function () part-2

We will separate them into two learning levels:

Level 3

**Advanced Techniques**

* Comprehensions
* Lambda functions
* `map()`
* `filter()`
* `reduce()`
* Recursion

Level 5

**Advanced Python**

* Iterators
* Generators
* Closures
* Decorators
* Memory management

## **Advanced Techniques**

### **1. LEARN — Understand the concepts**

#### **3.1 Comprehensions**

Comprehensions create collections using concise expressions.

There are four main forms:

| Type                     | Creates    |
| ------------------------ | ---------- |
| List comprehension       | List       |
| Dictionary comprehension | Dictionary |
| Set comprehension        | Set        |
| Generator expression     | Generator  |

**A. List comprehension**

Normal loop:

```
numbers = [1, 2, 3, 4, 5]

squares = []

for number in numbers:
    squares.append(number ** 2)

print(squares)
```

Comprehension:

```
squares = [number ** 2 for number in numbers]

print(squares)
```

Output:

```
[1, 4, 9, 16, 25]
```

**B. Dictionary comprehension**

```
numbers = [1, 2, 3, 4]

squares = {
    number: number ** 2
    for number in numbers
}

print(squares)
```

Output:

```
{1: 1, 2: 4, 3: 9, 4: 16}
```

**C. Set comprehension**

```
numbers = [1, 2, 2, 3, 3, 4]

unique = {number for number in numbers}

print(unique)
```

Output:

```
{1, 2, 3, 4}
```

**D. Generator expression**

```
squares = (number ** 2 for number in range(1, 6))

for value in squares:
    print(value)
```

Unlike a list comprehension, a generator expression produces values as they are requested.

#### **3.2 Lambda functions**

A lambda is a small anonymous function.

Normal function:

```
def square(number):
    return number ** 2
```

Lambda equivalent:

```
square = lambda number: number ** 2

print(square(5))
```

Output:

```
25
```

Multiple arguments:

```
add = lambda a, b: a + b

print(add(10, 20))
```

Practical example – sorting:

```
students = [
    {"name": "Arun", "marks": 85},
    {"name": "Ravi", "marks": 45},
    {"name": "Kumar", "marks": 95}
]

students.sort(key=lambda student: student["marks"])

print(students)
```

This sorts students by marks in ascending order.

#### **3.3** `map()`

`map()` applies a function to every element of an iterable.

Syntax:

```
map(function, iterable)
```

Example:

```
numbers = [1, 2, 3, 4, 5]

squares = map(lambda x: x ** 2, numbers)

print(list(squares))
```

Output:

```
[1, 4, 9, 16, 25]
```

#### **3.4** `filter()`

`filter()` selects elements that satisfy a condition.

Syntax:

```
filter(function, iterable)
```

Example:

```
numbers = [10, 15, 20, 25, 30]

even_numbers = filter(
    lambda x: x % 2 == 0,
    numbers
)

print(list(even_numbers))
```

Output:

```
[10, 20, 30]
```

#### **3.5** `reduce()`

`reduce()` combines elements into a single result.

It belongs to the `functools` module.

```
from functools import reduce

numbers = [10, 20, 30, 40]

total = reduce(
    lambda a, b: a + b,
    numbers
)

print(total)
```

Output:

```
100
```

Execution:

| Step | `a` | `b` | Result |
| ---- | --- | --- | ------ |
| 1    | 10  | 20  | 30     |
| 2    | 30  | 30  | 60     |
| 3    | 60  | 40  | 100    |

#### **3.6 Recursion**

Recursion occurs when a function calls itself.

Example – factorial:

```
def factorial(number):

    if number == 0:
        return 1

    return number * factorial(number - 1)


print(factorial(5))
```

Output:

```
120
```

Execution:

\\\[ 5! = 5 \times 4 \times 3 \times 2 \times 1 = 120 \\]

Important concepts:

* Base case: Stops recursion.
* Recursive case: Calls the function again.
* Call stack: Keeps track of active function calls.

### **2. PREDICT — Logical reasoning**

Predict the output without running the code.

**P1 – List comprehension**

```
numbers = [2, 4, 6]

result = [x * 3 for x in numbers]

print(result)
```

**P2 – Dictionary comprehension**

```
numbers = [1, 2, 3]

result = {x: x + 10 for x in numbers}

print(result)
```

**P3 – Lambda**

```
calculate = lambda a, b: a * b + 5

print(calculate(4, 3))
```

**P4 – Map**

```
numbers = [1, 2, 3]

result = map(lambda x: x + 5, numbers)

print(list(result))
```

**P5 – Filter**

```
numbers = [5, 10, 15, 20]

result = filter(lambda x: x > 10, numbers)

print(list(result))
```

**P6 – Reduce**

```
from functools import reduce

numbers = [2, 3, 4]

result = reduce(lambda a, b: a * b, numbers)

print(result)
```

**P7 – Recursion**

```
def count(number):

    if number == 0:
        return

    print(number)

    count(number - 1)


count(3)
```

Predict the execution order.

### **3. RUN — Practical execution**

Create `advanced_techniques.py`.

Execute these operations:

| Test | Operation                          | Expected result          |
| ---- | ---------------------------------- | ------------------------ |
| R1   | Square numbers using comprehension | `[1, 4, 9, 16, 25]`      |
| R2   | Create dictionary from numbers     | Key-value pairs          |
| R3   | Sort students using lambda         | Marks in ascending order |
| R4   | Transform numbers with map         | New transformed values   |
| R5   | Filter even numbers                | Even values only         |
| R6   | Calculate total with reduce        | Single total             |
| R7   | Factorial with recursion           | Correct factorial        |

**Execution rule:** Compare your prediction against the actual result.

### **4. INVESTIGATE — Analyse the techniques**

Consider:

```
numbers = [10, 20, 30, 40, 50]

result = list(
    map(
        lambda x: x * 2,
        filter(lambda x: x >= 30, numbers)
    )
)

print(result)
```

Trace the operations:

1. Original collection.
2. `filter()` condition.
3. Elements selected.
4. `map()` transformation.
5. Final list.

Expected result:

```
[60, 80, 100]
```

Investigate these differences:

| Technique     | Main responsibility                        |
| ------------- | ------------------------------------------ |
| Comprehension | Construct a collection                     |
| Lambda        | Define a short function                    |
| Map           | Transform elements                         |
| Filter        | Select elements                            |
| Reduce        | Combine elements                           |
| Recursion     | Solve problems through repeated self-calls |

### **5. MODIFY — Adapt existing code**

| Challenge | Modification                                      |
| --------- | ------------------------------------------------- |
| M1        | Change square comprehension to cube comprehension |
| M2        | Create dictionary comprehension for student marks |
| M3        | Sort students in descending order using lambda    |
| M4        | Use `map()` to add 5 marks to each score          |
| M5        | Use `filter()` to select marks above 75           |
| M6        | Use `reduce()` to calculate the highest value     |
| M7        | Change factorial recursion into sum recursion     |
| M8        | Combine filter and map into one expression        |

Example challenge:

```
marks = [35, 55, 70, 85, 95]
```

Requirement: Select marks of 50 or above and then add 5 to each selected mark.

### **6. CORRECT — Debugging**

Find the bugs.

**C1 – Incorrect comprehension**

```
numbers = [1, 2, 3]

result = [x * 2 for x in numbers if x > 5]

print(result)
```

Requirement: Select numbers greater than 1 and double them.

**C2 – Incorrect lambda**

```
square = lambda x, x ** 2
```

**C3 – Incorrect map**

```
numbers = [1, 2, 3]

result = map(numbers, lambda x: x * 2)
```

**C4 – Incorrect reduce**

```
from functools import reduce

numbers = [1, 2, 3]

result = reduce(lambda x: x + y, numbers)
```

**C5 – Missing recursion base case**

```
def factorial(number):
    return number * factorial(number - 1)
```

Find the problems before viewing the correction.

**Debugging answer key**

Reveal corrections

### **7. MAKE — Independent project**

**Project: Student Performance Analyzer**

Requirements:

* Store student records using a list of dictionaries.
* Use comprehension to extract names.
* Use lambda to sort by marks.
* Use `map()` to transform marks.
* Use `filter()` to select passed students.
* Use `reduce()` to calculate total marks.
* Use recursion to calculate factorial of a student's ID number (a practice exercise, not an actual grading requirement).

### **8. VERIFY — Testing**

| Test | Scenario                                       | Expected behaviour                 |
| ---- | ---------------------------------------------- | ---------------------------------- |
| V1   | Empty list comprehension                       | Empty collection                   |
| V2   | Duplicate values in set comprehension          | Unique values                      |
| V3   | Map over empty iterable                        | Empty iterator                     |
| V4   | Filter all elements out                        | Empty iterator                     |
| V5   | Reduce an empty iterable without initial value | `TypeError`                        |
| V6   | Recursion with base case                       | Terminates                         |
| V7   | Recursion without base case                    | Eventually raises `RecursionError` |

## **Level 5 – Advanced Python**

Now we move from programming techniques into Python's execution and internal behaviour.

### **1. LEARN — Understand advanced Python**

#### **5.1 Iterators**

An iterator is an object that produces values one at a time.

Python uses two important methods:

* `iter()` – obtains an iterator.
* `next()` – retrieves the next value.

```
numbers = [10, 20, 30]

iterator = iter(numbers)

print(next(iterator))
print(next(iterator))
print(next(iterator))
```

Output:

```
10
20
30
```

Calling `next()` again raises `StopIteration`.

**Custom iterator**

```
class Count:

    def __init__(self, limit):
        self.limit = limit
        self.current = 1

    def __iter__(self):
        return self

    def __next__(self):

        if self.current > self.limit:
            raise StopIteration

        value = self.current
        self.current += 1

        return value


counter = Count(3)

for number in counter:
    print(number)
```

#### **5.2 Generators**

Generators produce values one at a time using `yield`.

```
def generate_numbers():

    yield 10
    yield 20
    yield 30


for number in generate_numbers():
    print(number)
```

Output:

```
10
20
30
```

**Difference between return and yield**

| `return`                  | `yield`                       |
| ------------------------- | ----------------------------- |
| Returns a result          | Produces a generator value    |
| Ends the function         | Pauses function execution     |
| Ordinary function call    | Generator function call       |
| Does not resume that call | Resumes on the next iteration |

Generator example:

```
def count_numbers():

    for number in range(1, 6):
        yield number


numbers = count_numbers()

print(next(numbers))
print(next(numbers))
```

Output:

```
1
2
```

#### **5.3 Closures**

A closure is an inner function that remembers variables from its enclosing function, even after the outer function has returned.

```
def outer():

    message = "Hello Python"

    def inner():
        print(message)

    return inner


result = outer()

result()
```

Output:

```
Hello Python
```

The inner function retains access to `message`.

**Practical example – Counter**

```
def create_counter():

    count = 0

    def increment():
        nonlocal count
        count += 1
        return count

    return increment


counter = create_counter()

print(counter())
print(counter())
print(counter())
```

Output:

```
1
2
3
```

#### **5.4 Decorators**

A decorator adds behaviour to an existing function without changing its original implementation.

```
def my_decorator(function):

    def wrapper():
        print("Before function")

        function()

        print("After function")

    return wrapper


@my_decorator
def greet():
    print("Hello Python")


greet()
```

Output:

```
Before function
Hello Python
After function
```

Execution flow:

**Function call**\
`greet()`

**Decorator wrapper**\
`wrapper()`

**Execute original function**\
`greet()`

**Complete wrapper**\
Execute remaining code

Common applications:

* Logging
* Timing
* Authentication
* Permission checks
* Caching

#### **5.5 Memory management**

Python manages memory automatically, but developers still need to understand how objects and references work.

Important concepts:

| Concept            | Meaning                                       |
| ------------------ | --------------------------------------------- |
| Object             | Value stored in memory                        |
| Reference          | Access to an object                           |
| Mutable            | Object can be modified                        |
| Immutable          | Object cannot be modified in place            |
| Garbage collection | Reclaims unreachable cyclic objects           |
| Reference counting | Tracks references to objects in CPython       |
| Shallow copy       | Copies outer container, shares nested objects |
| Deep copy          | Recursively copies nested objects             |

**Example – Mutable objects**

```
numbers = [10, 20, 30]

numbers.append(40)

print(numbers)
```

**Example – Reference behaviour**

```
a = [10, 20]

b = a

b.append(30)

print(a)
print(b)
```

Output:

```
[10, 20, 30]
[10, 20, 30]
```

Both names refer to the same list object.

**Example – Shallow versus deep copy**

```
import copy

original = [[10, 20], [30, 40]]

shallow = copy.copy(original)
deep = copy.deepcopy(original)

original[0].append(99)

print("Original:", original)
print("Shallow:", shallow)
print("Deep:", deep)
```

The shallow copy shares its nested lists, while the deep copy has independent nested lists.

### **2. PREDICT — Advanced Python reasoning**

Try these without execution.

**P1 – Iterator**

```
numbers = [10, 20, 30]

it = iter(numbers)

print(next(it))
print(next(it))
```

**P2 – Generator**

```
def values():
    yield 5
    yield 10
    yield 15

result = values()

print(next(result))
print(next(result))
```

**P3 – Closure**

```
def outer():
    x = 10

    def inner():
        return x + 5

    return inner

function = outer()

print(function())
```

**P4 – Decorator**

```
def decorator(func):

    def wrapper():
        print("Start")
        func()
        print("End")

    return wrapper


@decorator
def run():
    print("Running")


run()
```

**P5 – Memory references**

```
a = [1, 2, 3]
b = a

b[0] = 100

print(a)
```

Predict the result.

### **3. RUN — Practical execution**

Create `advanced_python.py`.

| Test | Operation                          |
| ---- | ---------------------------------- |
| R1   | Create an iterator                 |
| R2   | Retrieve values with `next()`      |
| R3   | Build a custom iterator            |
| R4   | Generate values with `yield`       |
| R5   | Create a closure counter           |
| R6   | Apply a decorator                  |
| R7   | Experiment with mutable references |
| R8   | Compare shallow and deep copies    |

### **4. INVESTIGATE — Internal behaviour**

Study these questions:

1. What is the difference between an iterable and an iterator?
2. What happens when a generator reaches the end?
3. Why can a closure access a variable after its outer function finishes?
4. Why does a decorator return a wrapper function?
5. Why do two variables sometimes refer to the same object?
6. What does garbage collection do?
7. Why can a shallow copy still share nested objects?

### **5. MODIFY — Adapt existing code**

| Challenge | Required modification                                  |
| --------- | ------------------------------------------------------ |
| M1        | Build a custom countdown iterator                      |
| M2        | Create a generator for even numbers                    |
| M3        | Create a closure that tracks expenses                  |
| M4        | Build a decorator that measures execution time         |
| M5        | Create a logging decorator                             |
| M6        | Compare shallow and deep copies of nested dictionaries |
| M7        | Use `nonlocal` to update an enclosing variable         |

### **6. CORRECT — Debugging**

**C1 – Iterator**

```
numbers = [10, 20, 30]

print(next(numbers))
```

**C2 – Generator**

```
def generate():
    return 10
    yield 20
```

What does this generator produce?

**C3 – Closure**

```
def outer():
    count = 0

    def inner():
        count += 1
        return count

    return inner
```

**C4 – Decorator**

```
def decorator(func):
    def wrapper():
        print("Start")
        func()
    return wrapper

@decorator
def greet():
    print("Hello")

greet()
```

Requirement: Print `End` after the original function.

**C5 – Shallow copy**

```
import copy

original = [[1, 2], [3, 4]]

new = copy.copy(original)

new[0].append(5)

print(original)
```

Investigate why the original changes.

### **7. MAKE — Independent project**

**Project: Python Data Processing Engine**

Requirements:

* Read a collection of student records.
* Use an iterator to process records.
* Use a generator to produce records one at a time.
* Use a closure to track processed-record count.
* Use a decorator to log function execution.
* Use memory-efficient processing for large collections.
* Use copy techniques to protect source data.

### **8. VERIFY — Testing**

| Test | Scenario                   | Expected result               |
| ---- | -------------------------- | ----------------------------- |
| V1   | Exhaust iterator           | `StopIteration`               |
| V2   | Exhaust generator          | Generator stops               |
| V3   | Update closure counter     | State persists                |
| V4   | Execute decorated function | Wrapper behaviour runs        |
| V5   | Modify shared reference    | Original object changes       |
| V6   | Modify shallow nested copy | Nested original changes       |
| V7   | Modify deep copy           | Original remains unchanged    |
| V8   | Process large generator    | Values produced incrementally |
