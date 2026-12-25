---
description: >-
  Objective: Understand how functions work, why developers use them, how to
  design reusable code, and how to build applications using functions.
---

# Function () part-1

## A function is a reusable block of code designed to perform a particular task.



```
def greet():
    print("Hello, Python!")

greet()
```



### **1. LEARN — Understand function concepts**

#### **1.1 Function fundamentals**

| Concept       | Meaning                     |
| ------------- | --------------------------- |
| `def`         | Defines a function          |
| Function name | Identifies the function     |
| Parameters    | Variables receiving input   |
| Arguments     | Values passed during a call |
| Function body | Statements executed         |
| `return`      | Sends a result back         |
| Function call | Executes the function       |



#### **1.2 Types of functions**

**A. No parameters, no return value**

```
def welcome():
    print("Welcome!")

welcome()
```

**B. Parameters, no return value**

```
def greet(name):
    print("Hello", name)

greet("Arun")
```

**C. No parameters, with return value**

```
def get_marks():
    return 85

marks = get_marks()
print(marks)
```

**D. Parameters, with return value**

```
def calculate_total(a, b):
    return a + b

result = calculate_total(10, 20)
print(result)
```

#### **1.3 Parameters and arguments**

```
def student(name, marks):  # Parameters
    print(name, marks)

student("Arun", 85)        # Arguments
```

#### **1.4 Different argument types**

| Type                | Example                   |
| ------------------- | ------------------------- |
| Positional          | `add(10, 20)`             |
| Keyword             | `add(a=10, b=20)`         |
| Default             | `def greet(name="Guest")` |
| Variable positional | `def total(*numbers)`     |
| Variable keyword    | `def student(**details)`  |

Examples:

```
# Default argument
def greet(name="Guest"):
    print("Hello", name)

greet()
greet("Arun")


# Variable positional arguments
def total(*numbers):
    print(sum(numbers))

total(10, 20, 30)


# Variable keyword arguments
def student(**details):
    print(details)

student(name="Arun", marks=85)
```

#### **1.5 Return versus print**

This is an important distinction.

```
def add(a, b):
    print(a + b)

result = add(10, 20)
print(result)
```

Output:

```
30
None
```

Why? `print()` displays a value, but it does not return that value. A function without an explicit return value returns `None`.

Correct approach when the result must be reused:

```
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

#### **1.6 Scope of variables**

**Local variable**

```
def calculate():
    result = 100
    print(result)

calculate()
```

`result` belongs to the function's local scope.

**Global variable**

```
message = "Hello"

def display():
    print(message)

display()
```

The function can read the global variable.

#### **1.7 Advanced function concepts**

Study these after mastering the basics:

* Function composition
* Recursion
* Lambda functions
* Higher-order functions
* Closures
* Decorators
* Generators
* Type hints
* Docstrings

## **2. PREDICT — Predict program behaviour**

Do not execute these snippets yet. Predict their outputs.

**Exercise 1 — Function call**

```
def display():
    print("Python")

display()
display()
```

Questions:

1. How many times does the function execute?
2. How many output lines appear?

**Exercise 2 — Parameters**

```
def multiply(a, b):
    print(a * b)

multiply(5, 4)
multiply(3, 6)
```

Predict both outputs.

**Exercise 3 — Return**

```
def calculate(a, b):
    return a + b

result = calculate(10, 20)

print(result * 2)
```

**Exercise 4 — Default arguments**

```
def greet(name="Guest"):
    print("Hello", name)

greet()
greet("Arun")
```

**Exercise 5 — Local scope**

```
x = 10

def test():
    x = 50
    print(x)

test()
print(x)
```

**Exercise 6 — Function calling another function**

```
def square(number):
    return number * number

def calculate():
    result = square(5)
    print(result + 10)

calculate()
```

## **3. RUN — Execute and verify**

Create a file named:

`function_practice.py`

Run each example independently.

| Test | Operation                      | Expected result                   |
| ---- | ------------------------------ | --------------------------------- |
| R1   | Call a function twice          | Two executions                    |
| R2   | Pass two numbers               | Correct multiplication            |
| R3   | Return a calculation           | Result can be reused              |
| R4   | Omit a default argument        | Default value is used             |
| R5   | Create local variable          | Global variable remains unchanged |
| R6   | Call one function from another | Combined calculation              |

**Execution rule:** Predict first, execute second, compare third.

## **4. INVESTIGATE — Analyse function behaviour**

Consider this code:

```
def calculate_total(mark1, mark2, mark3):

    total = mark1 + mark2 + mark3

    return total


result = calculate_total(80, 90, 70)

print(result)
```

Investigate each part:

| Code                  | Investigation                         |
| --------------------- | ------------------------------------- |
| `def`                 | Where does function definition begin? |
| `mark1, mark2, mark3` | What are these variables?             |
| `80, 90, 70`          | What values are passed?               |
| `total`               | Where is this variable created?       |
| `return total`        | What happens to the result?           |
| `result = ...`        | Where is the returned value stored?   |

#### **Function execution flow**

**Function definition**

`def calculate_total(a, b, c):`

**Function call**

`calculate_total(80, 90, 70)`

**Parameter assignment**

`a = 80, b = 90, c = 70`

**Calculation**

`total = 240`

**Return result**

`240`

#### **Investigation questions**

1. Does defining a function automatically execute it?
2. What happens when a function has no `return` statement?
3. Can one function call another function?
4. Can two functions use local variables with the same name?
5. Why is returning a value useful when building large applications?

## **5. MODIFY — Modify existing functions**

Change existing code without rewriting the entire program.

| Challenge | Required modification                         |
| --------- | --------------------------------------------- |
| M1        | Modify addition into subtraction              |
| M2        | Add a default argument to a greeting function |
| M3        | Change a function to accept three numbers     |
| M4        | Return the average instead of printing it     |
| M5        | Add a function that calculates pass/fail      |
| M6        | Create a function that calls another function |
| M7        | Use `*args` to calculate any number of values |
| M8        | Add input validation before calculation       |

Example modification:

Original:

```
def add(a, b):
    return a + b
```

Your task: Modify it to support subtraction, multiplication and division using a separate operation argument.

Expected function usage:

```
calculate(10, 5, "add")
calculate(10, 5, "subtract")
calculate(10, 5, "multiply")
calculate(10, 5, "divide")
```

## **6. CORRECT — Debugging functions**

Find the bugs before looking at the corrections.

**C1 — Missing function call**

```
def greet():
    print("Hello")

print("Program started")
```

Why isn't `Hello` displayed?

**C2 — Missing return**

```
def add(a, b):
    result = a + b

answer = add(10, 20)
print(answer)
```

**C3 — Wrong argument count**

```
def multiply(a, b):
    return a * b

print(multiply(5))
```

**C4 — Incorrect variable scope**

```
def calculate():
    total = 100

print(total)
```

**C5 — Incorrect return placement**

```
def calculate(numbers):

    for number in numbers:
        return number * 2

print(calculate([1, 2, 3]))
```

Requirement: Return a new list containing all numbers multiplied by two.

**Correction reference**

Reveal only after attempting the debugging tasks.

Reveal corrections

## **7. MAKE — Build an application using functions**

Independent development

### **Project: Student Management System – Function-based architecture**

**Requirement:** Separate each application operation into its own function.

| Function            | Responsibility           |
| ------------------- | ------------------------ |
| `add_student()`     | Add student              |
| `view_students()`   | Display records          |
| `search_student()`  | Search by name           |
| `calculate_grade()` | Determine grade          |
| `class_average()`   | Calculate average        |
| `delete_student()`  | Delete student           |
| `highest_marks()`   | Find top student         |
| `main()`            | Control application menu |

#### **Starter architecture**

```
students = []


def add_student():
    # Add student details
    pass


def view_students():
    # Display student records
    pass


def search_student():
    # Search student
    pass


def calculate_grade(marks):
    # Return grade
    pass


def class_average():
    # Calculate average
    pass


def delete_student():
    # Delete student
    pass


def highest_marks():
    # Find highest marks
    pass


def main():

    while True:

        print("\n1. Add Student")
        print("2. View Students")
        print("3. Search Student")
        print("4. Class Average")
        print("5. Delete Student")
        print("6. Highest Marks")
        print("7. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            add_student()

        elif choice == "2":
            view_students()

        elif choice == "3":
            search_student()

        elif choice == "4":
            class_average()

        elif choice == "5":
            delete_student()

        elif choice == "6":
            highest_marks()

        elif choice == "7":
            break

        else:
            print("Invalid choice")


if __name__ == "__main__":
    main()
```

The `pass` statements are placeholders. Replace each one with the actual implementation.

**Architecture concept:** `main()` controls the application, while individual functions handle specific responsibilities. This makes the application easier to understand, modify and test.

## **8. VERIFY — Test function correctness**

Test the completed application.

| Test | Scenario                                | Expected result             |
| ---- | --------------------------------------- | --------------------------- |
| V1   | Call add function                       | Record added                |
| V2   | Add invalid marks                       | Rejected                    |
| V3   | Search existing student                 | Found                       |
| V4   | Search missing student                  | Not found                   |
| V5   | Calculate average                       | Correct result              |
| V6   | Delete student                          | Record removed              |
| V7   | Find highest marks                      | Correct student             |
| V8   | Call function without required argument | Error handled appropriately |
| V9   | Empty student list                      | No division by zero         |
| V10  | Run application                         | Menu repeats until exit     |
