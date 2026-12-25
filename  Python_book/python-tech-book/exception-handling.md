---
description: >-
  These six keywords help you detect errors, handle failures, control execution
  and validate program conditions.
---

# exception-handling

1. `try`
2. `except`
3. `else`
4. `finally`
5. `raise`
6. `assert`

<figure><img src=".gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>



### **1.** `try` **– Test risky code**

**Purpose:** Place code that might generate an exception inside a `try` block.

```
try:
    number = 10
    result = number / 0
    print(result)
```

Here, division by zero generates an exception.

**Remember:** `try` cannot be used alone. It needs at least an `except` or `finally` block.

### **2.** `except` **– Handle exceptions**

**Purpose:** Catch and handle errors generated inside `try`.

```
try:
    number = 10
    result = number / 0

except ZeroDivisionError:
    print("Cannot divide by zero")
```

Output:

```
Cannot divide by zero
```

#### **Multiple except blocks**

```
try:
    number = int(input("Enter number: "))
    result = 100 / number

except ValueError:
    print("Invalid input")

except ZeroDivisionError:
    print("Cannot divide by zero")

except Exception as e:
    print("Unexpected error:", e)
```

**Important:** Place specific exceptions before general exceptions.

### **3.** `else` **– Execute when no exception occurs**

**Purpose:** Run code only when the `try` block executes successfully.

```
try:
    a = 10
    b = 2
    result = a / b

except ZeroDivisionError:
    print("Division error")

else:
    print("Result:", result)
```

Output:

```
Result: 5.0
```

The `else` block does not execute if an exception occurs in `try`.

### **4.** `finally` **– Always execute cleanup**

**Purpose:** Execute cleanup code whether an exception occurs or not.

```
try:
    number = 10
    result = number / 0

except ZeroDivisionError:
    print("Division error")

finally:
    print("Program execution completed")
```

Output:

```
Division error
Program execution completed
```

Common applications:

* Closing files.
* Closing database connections.
* Releasing resources.
* Cleaning up temporary operations.

### **5.** `raise` **– Manually generate exceptions**

**Purpose:** Raise an exception when a specific condition is not satisfied.

```
age = 15

if age < 18:
    raise ValueError("Age must be 18 or above")

print("Access granted")
```

Output:

```
ValueError: Age must be 18 or above
```

#### **Re-raising an exception**

You can use `raise` without an argument inside an exception handler to raise the currently handled exception again.

```
try:
    number = int("hello")

except ValueError:
    print("Error detected")
    raise
```

### **6.** `assert` **– Verify assumptions**

**Purpose:** Check whether a condition is true.

Syntax:

```
assert condition, "Error message"
```

Example:

```
age = 15

assert age >= 18, "Age must be 18 or above"

print("Eligible")
```

Output:

```
AssertionError: Age must be 18 or above
```

If the condition is true, execution continues.

```
age = 25

assert age >= 18, "Not eligible"

print("Eligible")
```

Output:

```
Eligible
```

**Important:** `assert` is mainly for debugging and development checks. Do not use it for essential user-input validation because Python can disable assertions with optimization (`-O`).

### **7. Difference between all six keywords**

| Keyword   | Main responsibility           | Execution                                |
| --------- | ----------------------------- | ---------------------------------------- |
| `try`     | Test risky code               | First                                    |
| `except`  | Handle exceptions             | When matching error occurs               |
| `else`    | Execute successful operations | When no exception occurs                 |
| `finally` | Cleanup operations            | Normally always                          |
| `raise`   | Generate an exception         | Whenever executed                        |
| `assert`  | Verify a condition            | Whenever executed, unless optimized away |
