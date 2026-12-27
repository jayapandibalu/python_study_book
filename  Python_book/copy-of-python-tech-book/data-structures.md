# Data structures



<figure><img src=".gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>



```python

# ==========================================
# STUDENT MANAGEMENT SYSTEM
# Data Structures + Control Flow
# ==========================================

students = []

while True:

    print("\n========== STUDENT MANAGEMENT SYSTEM ==========")
    print("1. Add Student")
    print("2. View All Students")
    print("3. Search Student")
    print("4. Check Student Performance")
    print("5. Calculate Class Average")
    print("6. View Passed Students")
    print("7. Exit")

    choice = input("\nEnter your choice: ").strip()

    # ==========================================
    # 1. ADD STUDENT
    # ==========================================

    if choice == "1":

        name = input("Enter student name: ").strip().title()

        if name == "":
            print("Student name cannot be empty.")
            continue

        marks_input = input("Enter student marks: ").strip()

        if not marks_input.isdigit():
            print("Marks must be a whole number.")
            continue

        marks = int(marks_input)

        if marks < 0 or marks > 100:
            print("Marks must be between 0 and 100.")

        else:

            student = {
                "name": name,
                "marks": marks
            }

            students.append(student)

            print("Student added successfully!")

    # ==========================================
    # 2. VIEW ALL STUDENTS
    # ==========================================

    elif choice == "2":

        if len(students) == 0:
            print("No student records available.")

        else:

            print("\n----- STUDENT RECORDS -----")

            for index, student in enumerate(students, start=1):

                print("\nStudent:", index)
                print("Name:", student["name"])
                print("Marks:", student["marks"])

    # ==========================================
    # 3. SEARCH STUDENT
    # ==========================================

    elif choice == "3":

        search_name = input("Enter student name: ").strip().casefold()

        found = False

        for student in students:

            if student["name"].casefold() == search_name:

                print("\nStudent Found!")
                print("Name:", student["name"])
                print("Marks:", student["marks"])

                found = True
                break

        if not found:
            print("Student not found.")

    # ==========================================
    # 4. CHECK STUDENT PERFORMANCE
    # ==========================================

    elif choice == "4":

        if len(students) == 0:
            print("No student records available.")

        else:

            for student in students:

                marks = student["marks"]

                if marks >= 90:
                    grade = "Excellent"

                elif marks >= 75:
                    grade = "Very Good"

                elif marks >= 50:
                    grade = "Pass"

                else:
                    grade = "Fail"

                # Ternary operator
                status = "PASS" if marks >= 50 else "FAIL"

                print("\nName:", student["name"])
                print("Marks:", marks)
                print("Grade:", grade)
                print("Status:", status)

    # ==========================================
    # 5. CALCULATE CLASS AVERAGE
    # ==========================================

    elif choice == "5":

        if len(students) == 0:
            print("No student records available.")

        else:

            total = 0

            for student in students:
                total += student["marks"]

            average = total / len(students)

            print("Total Students:", len(students))
            print("Total Marks:", total)
            print("Class Average:", round(average, 2))

    # ==========================================
    # 6. VIEW PASSED STUDENTS
    # ==========================================

    elif choice == "6":

        # List comprehension
        passed_students = [
            student for student in students
            if student["marks"] >= 50
        ]

        if len(passed_students) == 0:
            print("No passed students found.")

        else:

            print("\n----- PASSED STUDENTS -----")

            for student in passed_students:

                print(
                    student["name"],
                    "-",
                    student["marks"]
                )

        # Another list comprehension
        passed_names = [
            student["name"]
            for student in passed_students
        ]

        print("Passed Student Names:", passed_names)

    # ==========================================
    # 7. EXIT
    # ==========================================

    elif choice == "7":

        print("Application closing...")
        break

    # ==========================================
    # INVALID MENU CHOICE
    # ==========================================

    else:

        print("Invalid choice. Try again.")
        continue


print("\nApplication closed successfully.")
# ==========================================# STUDENT MANAGEMENT SYSTEM# Data Structures + Control Flow# ==========================================students = []while True:    print("\n========== STUDENT MANAGEMENT SYSTEM ==========")    print("1. Add Student")    print("2. View All Students")    print("3. Search Student")    print("4. Check Student Performance")    print("5. Calculate Class Average")    print("6. View Passed Students")    print("7. Exit")    choice = input("\nEnter your choice: ").strip()    # ==========================================    # 1. ADD STUDENT    # ==========================================    if choice == "1":        name = input("Enter student name: ").strip().title()        if name == "":            print("Student name cannot be empty.")            continue        marks_input = input("Enter student marks: ").strip()        if not marks_input.isdigit():            print("Marks must be a whole number.")            continue        marks = int(marks_input)        if marks < 0 or marks > 100:            print("Marks must be between 0 and 100.")        else:            student = {                "name": name,                "marks": marks            }            students.append(student)            print("Student added successfully!")    # ==========================================    # 2. VIEW ALL STUDENTS    # ==========================================    elif choice == "2":        if len(students) == 0:            print("No student records available.")        else:            print("\n----- STUDENT RECORDS -----")            for index, student in enumerate(students, start=1):                print("\nStudent:", index)                print("Name:", student["name"])                print("Marks:", student["marks"])    # ==========================================    # 3. SEARCH STUDENT    # ==========================================    elif choice == "3":        search_name = input("Enter student name: ").strip().casefold()        found = False        for student in students:            if student["name"].casefold() == search_name:                print("\nStudent Found!")                print("Name:", student["name"])                print("Marks:", student["marks"])                found = True                break        if not found:            print("Student not found.")    # ==========================================    # 4. CHECK STUDENT PERFORMANCE    # ==========================================    elif choice == "4":        if len(students) == 0:            print("No student records available.")        else:            for student in students:                marks = student["marks"]                if marks >= 90:                    grade = "Excellent"                elif marks >= 75:                    grade = "Very Good"                elif marks >= 50:                    grade = "Pass"                else:                    grade = "Fail"                # Ternary operator                status = "PASS" if marks >= 50 else "FAIL"                print("\nName:", student["name"])                print("Marks:", marks)                print("Grade:", grade)                print("Status:", status)    # ==========================================    # 5. CALCULATE CLASS AVERAGE    # ==========================================    elif choice == "5":        if len(students) == 0:            print("No student records available.")        else:            total = 0            for student in students:                total += student["marks"]            average = total / len(students)            print("Total Students:", len(students))            print("Total Marks:", total)            print("Class Average:", round(average, 2))    # ==========================================    # 6. VIEW PASSED STUDENTS    # ==========================================    elif choice == "6":        # List comprehension        passed_students = [            student for student in students            if student["marks"] >= 50        ]        if len(passed_students) == 0:            print("No passed students found.")        else:            print("\n----- PASSED STUDENTS -----")            for student in passed_students:                print(                    student["name"],                    "-",                    student["marks"]                )        # Another list comprehension        passed_names = [            student["name"]            for student in passed_students        ]        print("Passed Student Names:", passed_names)    # ==========================================    # 7. EXIT    # ==========================================    elif choice == "7":        print("Application closing...")        break    # ==========================================    # INVALID MENU CHOICE    # ==========================================    else:        print("Invalid choice. Try again.")        continueprint("\nApplication closed successfully.")
# ==========================================# STUDENT MANAGEMENT SYSTEM# Data Structures + Control Flow# ==========================================students = []while True:    print("\n========== STUDENT MANAGEMENT SYSTEM ==========")    print("1. Add Student")    print("2. View All Students")    print("3. Search Student")    print("4. Check Student Performance")    print("5. Calculate Class Average")    print("6. View Passed Students")    print("7. Exit")    choice = input("\nEnter your choice: ").strip()    # ==========================================    # 1. ADD STUDENT    # ==========================================    if choice == "1":        name = input("Enter student name: ").strip().title()        if name == "":            print("Student name cannot be empty.")            continue        marks_input = input("Enter student marks: ").strip()        if not marks_input.isdigit():            print("Marks must be a whole number.")            continue        marks = int(marks_input)        if marks < 0 or marks > 100:            print("Marks must be between 0 and 100.")        else:            student = {                "name": name,                "marks": marks            }            students.append(student)            print("Student added successfully!")    # ==========================================    # 2. VIEW ALL STUDENTS    # ==========================================    elif choice == "2":        if len(students) == 0:            print("No student records available.")        else:            print("\n----- STUDENT RECORDS -----")            for index, student in enumerate(students, start=1):                print("\nStudent:", index)                print("Name:", student["name"])                print("Marks:", student["marks"])    # ==========================================    # 3. SEARCH STUDENT    # ==========================================    elif choice == "3":        search_name = input("Enter student name: ").strip().casefold()        found = False        for student in students:            if student["name"].casefold() == search_name:                print("\nStudent Found!")                print("Name:", student["name"])                print("Marks:", student["marks"])                found = True                break        if not found:            print("Student not found.")    # ==========================================    # 4. CHECK STUDENT PERFORMANCE    # ==========================================    elif choice == "4":        if len(students) == 0:            print("No student records available.")        else:            for student in students:                marks = student["marks"]                if marks >= 90:                    grade = "Excellent"                elif marks >= 75:                    grade = "Very Good"                elif marks >= 50:                    grade = "Pass"                else:                    grade = "Fail"                # Ternary operator                status = "PASS" if marks >= 50 else "FAIL"                print("\nName:", student["name"])                print("Marks:", marks)                print("Grade:", grade)                print("Status:", status)    # ==========================================    # 5. CALCULATE CLASS AVERAGE    # ==========================================    elif choice == "5":        if len(students) == 0:            print("No student records available.")        else:            total = 0            for student in students:                total += student["marks"]            average = total / len(students)            print("Total Students:", len(students))            print("Total Marks:", total)            print("Class Average:", round(average, 2))    # ==========================================    # 6. VIEW PASSED STUDENTS    # ==========================================    elif choice == "6":        # List comprehension        passed_students = [            student for student in students            if student["marks"] >= 50        ]        if len(passed_students) == 0:            print("No passed students found.")        else:            print("\n----- PASSED STUDENTS -----")            for student in passed_students:                print(                    student["name"],                    "-",                    student["marks"]                )        # Another list comprehension        passed_names = [            student["name"]            for student in passed_students        ]        print("Passed Student Names:", passed_names)    # ==========================================    # 7. EXIT    # ==========================================    elif choice == "7":        print("Application closing...")        break    # ==========================================    # INVALID MENU CHOICE    # ==========================================    else:        print("Invalid choice. Try again.")        continueprint("\nApplication closed successfully.")
```



| Concept            | Application code                           | Purpose                       |
| ------------------ | ------------------------------------------ | ----------------------------- |
| List               | `students = []`                            | Store multiple students       |
| Dictionary         | `{"name": name, "marks": marks}`           | Store student details         |
| String             | `name.strip().title()`                     | Clean and format names        |
| String             | `.casefold()`                              | Case-insensitive search       |
| `if`               | `if marks < 0 or marks > 100`              | Validate marks                |
| `elif`             | `elif choice == "2"`                       | Select menu operations        |
| `else`             | `else: print(...)`                         | Handle alternative conditions |
| Ternary            | `"PASS" if marks >= 50 else "FAIL"`        | Short conditional assignment  |
| `for`              | `for student in students`                  | Process each student          |
| `while`            | `while True`                               | Repeat the application        |
| `break`            | `break`                                    | Exit search or application    |
| `continue`         | `continue`                                 | Skip the current iteration    |
| List comprehension | `[student for student in students if ...]` | Filter passed students        |

### **3. Understand the data structure**

**Main data structure**

`students` is a list containing dictionaries.

**students**

&#x20;                     **Index 0 — Student 1**

* name: Arun
* marks: 85

&#x20;                       **Index 1 — Student 2**

* name: Ravi
* marks: 45

&#x20;                         **Index 2 — Student 3**

* name: Kumar
* marks: 95



Example:

```
students = [
    {"name": "Arun", "marks": 85},
    {"name": "Ravi", "marks": 45},
    {"name": "Kumar", "marks": 95}
]
```

Access individual values:

```
print(students[0])
print(students[0]["name"])
print(students[0]["marks"])
```

Expected output:

```
{'name': 'Arun', 'marks': 85}
Arun
85
```



**4. Understand the comprehension**

Normal loop:

```
passed_students = []

for student in students:
    if student["marks"] >= 50:
        passed_students.append(student)
```



Equivalent list comprehension:

```
passed_students = [
    student for student in students
    if student["marks"] >= 50
]
```



The comprehension combines three operations:

1. `student` – what to collect.
2. `for student in students` – where to get the records.
3. `if student["marks"] >= 50` – which records to select.



This is the basic structure:

```
new_list = [expression for item in iterable if condition]
```



| Category         | Python concepts                              |
| ---------------- | -------------------------------------------- |
| Data structures  | Lists, dictionaries                          |
| Strings          | `strip()`, `title()`, `casefold()`           |
| Conditions       | `if`, `elif`, `else`, nested conditions      |
| Short conditions | Ternary operator                             |
| Iteration        | `for`, `while`                               |
| Loop control     | `break`, `continue`                          |
| Comprehensions   | List comprehension                           |
| Operations       | Add, view, search, delete, calculate, filter |

#### **Application menu**

1. Add Student
2. View All Students
3. Search Student
4. Check Student Performance
5. Calculate Class Average
6. View Passed Students
7. Delete Student
8. Find Highest Marks
9. Exit

## **Stage 1 — LEARN**

Understand the concepts

**Objective:** Understand what each concept does, why it is needed and where it belongs in the application.

### **1.1 Data structures**

A data structure stores and organizes information.

**List**

A list stores multiple values.

```
students = []

students.append("Arun")
students.append("Ravi")
students.append("Kumar")

print(students)
```

Output:

```
['Arun', 'Ravi', 'Kumar']
```

Important operations:

| Operation | Example                   | Purpose        |
| --------- | ------------------------- | -------------- |
| Create    | `students = []`           | Create list    |
| Add       | `students.append("Arun")` | Add element    |
| Access    | `students[0]`             | Read element   |
| Remove    | `students.remove("Arun")` | Remove element |
| Length    | `len(students)`           | Count elements |

**Dictionary**

A dictionary stores information as key-value pairs.

```
student = {
    "name": "Arun",
    "marks": 85
}

print(student["name"])
print(student["marks"])
```

Output:

```
Arun
85
```

**Combining list and dictionary**

```
students = [
    {"name": "Arun", "marks": 85},
    {"name": "Ravi", "marks": 45},
    {"name": "Kumar", "marks": 95}
]
```

**Data structure architecture**

**students — List**

**Dictionary 1**

name: Arun

marks: 85

**Dictionary 2**

name: Ravi

marks: 45

**Dictionary 3**

name: Kumar

marks: 95

One list contains multiple student dictionaries. Each dictionary represents one student.

### **1.2 Strings**

Strings represent text.

```
name = "  arun kumar  "

print(name.strip())
print(name.title())
print(name.upper())
print(name.lower())
print(name.casefold())
```

| Method       | Result / purpose                           |
| ------------ | ------------------------------------------ |
| `strip()`    | Removes surrounding whitespace             |
| `title()`    | Capitalizes words                          |
| `upper()`    | Converts to uppercase                      |
| `lower()`    | Converts to lowercase                      |
| `casefold()` | Helps perform case-insensitive comparisons |

Application example:

```
name = input("Enter name: ").strip().title()
```

Searching example:

```
if student["name"].casefold() == search_name.casefold():
    print("Student found")
```

### **1.3 Conditions**

Conditions allow a program to make decisions.

`if`

```
marks = 85

if marks >= 50:
    print("Pass")
```

`if-elif-else`

```
marks = 85

if marks >= 90:
    print("Excellent")

elif marks >= 75:
    print("Very Good")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

The first true condition executes. The remaining branches are skipped.

**Nested condition**

```
if marks >= 0 and marks <= 100:

    if marks >= 50:
        print("Valid marks and passed")

    else:
        print("Valid marks but failed")

else:
    print("Invalid marks")
```

**Ternary operator**

```
status = "PASS" if marks >= 50 else "FAIL"
```

Equivalent longer form:

```
if marks >= 50:
    status = "PASS"
else:
    status = "FAIL"
```

Use a ternary when the decision is short and readable. Use ordinary conditions for more complex logic.

### **1.4 Loops**

`for` **loop**

Used when processing elements in a collection.

```
students = ["Arun", "Ravi", "Kumar"]

for student in students:
    print(student)
```

`while` **loop**

Used when repetition depends on a condition.

```
count = 1

while count <= 3:
    print(count)
    count += 1
```

`break` **and** `continue`

```
for number in range(1, 6):

    if number == 3:
        continue

    print(number)
```

Output:

```
1
2
4
5
```

`continue` skips the current iteration. `break` terminates the loop entirely.

### **1.5 Comprehensions**

Comprehensions create a new collection using a compact expression.

Normal loop:

```
passed_students = []

for student in students:

    if student["marks"] >= 50:
        passed_students.append(student)
```

List comprehension:

```
passed_students = [
    student
    for student in students
    if student["marks"] >= 50
]
```

General structure:

```
new_list = [expression for item in iterable if condition]
```

Another example:

```
student_names = [
    student["name"]
    for student in students
]
```

This extracts student names into a new list.

## **Stage 2 — PREDICT**

Logical reasoning

**Objective:** Predict program behaviour without executing the code.

Do not run these examples until you have made your predictions.

### **Exercise 2.1 — Data structures**

```
students = [
    {"name": "Arun", "marks": 85},
    {"name": "Ravi", "marks": 45},
    {"name": "Kumar", "marks": 95}
]

print(students[1]["name"])
print(students[2]["marks"])
print(len(students))
```

Predict:

1. What is the first output?
2. What is the second output?
3. How many records are stored?

### **Exercise 2.2 — Conditions**

```
marks = 75

if marks >= 90:
    print("Excellent")

elif marks >= 75:
    print("Very Good")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

Predict:

1. Which condition becomes true?
2. Which branch executes?
3. Do the remaining branches execute?

### **Exercise 2.3 — Ternary**

```
marks = 40

status = "PASS" if marks >= 50 else "FAIL"

print(status)
```

Predict the output and explain why.

### **Exercise 2.4 — For loop**

```
for number in range(1, 6):
    print(number * 2)
```

Predict all five output lines.

### **Exercise 2.5 — While loop**

```
count = 1

while count <= 4:
    print(count)
    count += 1
```

Predict:

1. How many iterations occur?
2. What is the final value of `count`?
3. Why does the loop stop?

### **Exercise 2.6 — Comprehension**

```
marks = [35, 80, 45, 90, 60]

passed = [mark for mark in marks if mark >= 50]

print(passed)
```

Predict the resulting list.

## **Stage 3 — RUN**

Practical execution

**Objective:** Execute code and compare actual behaviour with your predictions.

Use Python IDLE, VS Code or another Python editor.

### **Execution sequence**

| Test | Input / operation    | Expected behaviour      |
| ---- | -------------------- | ----------------------- |
| 1    | Add Arun, 85         | Record added            |
| 2    | Add Ravi, 45         | Record added            |
| 3    | Add Kumar, 95        | Record added            |
| 4    | View students        | All three displayed     |
| 5    | Search Ravi          | Ravi's record displayed |
| 6    | Check performance    | Three grades displayed  |
| 7    | Calculate average    | Average = 75            |
| 8    | View passed students | Arun and Kumar          |
| 9    | Exit                 | Application closes      |

### **Your execution record**

**Run checklist**

0/9 completedAdd Arun – 85Add Ravi – 45Add Kumar – 95View all studentsSearch for RaviCheck performanceCalculate averageView passed studentsExit applicationReset checklist

### **Important execution observation**

The average for 85, 45 and 95 is:

\\\[ \frac{85+45+95}{3}=75 \\]

Do not just check whether the program runs. Compare its actual output with your predicted output.

## **Stage 4 — INVESTIGATE**

Code analysis

**Objective:** Understand the internal behaviour of the application.

### **4.1 Variable investigation**

Consider:

```
students = []

student = {
    "name": "Arun",
    "marks": 85
}

students.append(student)
```

Investigate:

* What does `students` contain before `append()`?
* What does `student` contain?
* What changes after `append()`?
* Why is `student["marks"]` used instead of `student[1]`?

### **4.2 Control-flow investigation**

Consider:

```
while True:

    choice = input("Enter choice: ")

    if choice == "1":
        print("Add student")

    elif choice == "2":
        print("View students")

    elif choice == "3":
        print("Exit")
        break

    else:
        print("Invalid choice")
        continue
```

Investigate:

1. Why is `while True` used?
2. What causes the loop to terminate?
3. What happens when the user enters `5`?
4. Why does `continue` return to the beginning?
5. What is the difference between `if` and `elif` in this menu?

### **4.3 Loop investigation**

```
for student in students:
    print(student["name"])
```

Trace the variable `student` through each iteration.

| Iteration | `student` value   |
| --------- | ----------------- |
| 1         | First dictionary  |
| 2         | Second dictionary |
| 3         | Third dictionary  |

### **4.4 Comprehension investigation**

```
passed_students = [
    student
    for student in students
    if student["marks"] >= 50
]
```

Break this into:

| Part                        | Meaning                    |
| --------------------------- | -------------------------- |
| `student`                   | Value to place in new list |
| `for student in students`   | Process each record        |
| `if student["marks"] >= 50` | Filter condition           |

**Investigation challenge:** Explain why this comprehension creates a new list instead of deleting failed students from the original list.

## **Stage 5 — MODIFY**

Adapt existing code

**Objective:** Change the application without rewriting everything.

### **Modification 5.1 — Add student deletion**

Add a new menu operation:

```
7. Delete Student
```

Requirements:

1. Ask for the student's name.
2. Search for that student.
3. Remove the matching record.
4. Display a confirmation.
5. Display a not-found message if no matching student exists.

Hint:

```
students.remove(student)
```

Use a `for` loop to search for the record. Be careful when modifying a list while iterating over it.

### **Modification 5.2 — Find highest marks**

Requirements:

1. Check whether student records exist.
2. Find the highest mark.
3. Display the student's name and marks.

Hint:

```
highest = max(students, key=lambda student: student["marks"])
```

This introduces `max()` and a `lambda` expression as an optional extension. You can also solve it with a normal `for` loop.

### **Modification 5.3 — Add grade categories**

Change the grade system:

| Marks  | Grade       |
| ------ | ----------- |
| 95–100 | Outstanding |
| 85–94  | Excellent   |
| 70–84  | Very Good   |
| 50–69  | Pass        |
| 0–49   | Fail        |

Write the new `if-elif-else` block.

### **Modification 5.4 — Extract student names**

Create a new list containing only student names.

Hint:

```
names = [student["name"] for student in students]
```

### **Modification 5.5 — Search case-insensitively**

Ensure these searches match the same student:

```
ARUN
arun
Arun
```

Hint: use `.casefold()`.

## **Stage 6 — CORRECT**

Debugging and correction

**Objective:** Find errors, understand their causes and correct them.

For each exercise:

1. Read the code.
2. Identify the bug.
3. Explain why it occurs.
4. Correct the code.
5. Run it again.

### **Bug 6.1 — Incorrect grade order**

```
marks = 95

if marks >= 50:
    print("Pass")

elif marks >= 90:
    print("Excellent")

else:
    print("Fail")
```

**Problem:** The output does not represent the highest grade.

Find the condition-order problem.

### **Bug 6.2 — Incorrect validation**

```
marks = 120

if marks >= 0 or marks <= 100:
    print("Valid marks")

else:
    print("Invalid marks")
```

**Problem:** Values outside the permitted range can be accepted.

Investigate the logical operator.

### **Bug 6.3 — Infinite loop**

```
count = 1

while count <= 5:
    print(count)
```

**Problem:** The loop never changes its condition variable.

Find the missing statement.

### **Bug 6.4 — Division by zero**

```
students = []

total = 0

average = total / len(students)

print(average)
```

**Problem:** The application crashes when there are no records.

Add a suitable condition.

### **Bug 6.5 — Incorrect loop control**

```
for number in range(1, 6):

    if number == 3:
        break

    print(number)
```

Requirement: Skip 3, but continue printing the remaining numbers.

Find the incorrect loop-control statement.

### **6.1 Debugging correction reference**

Compare these corrections with your own attempts.

**Bug 6.1 — Grade order**

Check higher grades first.

```
marks = 95

if marks >= 90:
    print("Excellent")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

**Why?** With `if-elif`, Python executes only the first matching branch. If the broad `marks >= 50` condition comes first, a mark of 95 is classified as Pass.

**Bug 6.2 — Validation**

```
marks = 120

if marks >= 0 and marks <= 100:
    print("Valid marks")

else:
    print("Invalid marks")
```

**Why?** Both boundaries must be satisfied. `or` would accept a value if either side were true.

**Bug 6.3 — Infinite loop**

```
count = 1

while count <= 5:
    print(count)
    count += 1
```

**Why?** The loop variable must change so that the condition eventually becomes false.

**Bug 6.4 — Division by zero**

```
students = []

if len(students) > 0:

    total = 0

    for student in students:
        total += student["marks"]

    average = total / len(students)
    print(average)

else:
    print("No student records available.")
```

**Why?** A collection with zero elements cannot be used as the divisor.

**Bug 6.5 — Loop control**

```
for number in range(1, 6):

    if number == 3:
        continue

    print(number)
```

**Why?** `break` ends the entire loop. `continue` skips only the current iteration.

## **Stage 7 — MAKE**

Independent development

**Objective:** Build the Student Management System using your own understanding.

Do not copy the original application line by line. Use the requirements and build one feature at a time.

### **7.1 Development plan**

1.  **Create the data structure**

    Initialize an empty `students` list. Each student should be a dictionary containing `name` and `marks`.
2.  **Create the application menu**

    Use `while True` and `if-elif-else` to control menu selection.
3.  **Develop Add Student**

    Get the name and marks, validate the input and append a dictionary to the list.
4.  **Develop View Students**

    Use a `for` loop and `enumerate()` to display all records.
5.  **Develop Search Student**

    Use a `for` loop, string comparison and `break`.
6.  **Develop Performance**

    Use `if-elif-else` for grades and a ternary operator for pass/fail.
7.  **Develop Class Average**

    Use a loop to calculate the total and count, then calculate the average.
8.  **Develop Passed Students**

    Use list comprehension to filter the records.
9.  **Develop Delete Student and Highest Marks**

    Search and remove a record; find the maximum marks.
10. **Complete and test the application**

    Check all menu operations and correct any defects.

### **7.2 Reference implementation**

This is the completed version to compare with your independent implementation.

```

# ==========================================
# STUDENT MANAGEMENT SYSTEM
# COMPLETE REFERENCE IMPLEMENTATION
# ==========================================

students = []

while True:

    print("\n========== STUDENT MANAGEMENT SYSTEM ==========")
    print("1. Add Student")
    print("2. View All Students")
    print("3. Search Student")
    print("4. Check Performance")
    print("5. Calculate Class Average")
    print("6. View Passed Students")
    print("7. Delete Student")
    print("8. Find Highest Marks")
    print("9. Exit")

    choice = input("\nEnter choice: ").strip()

    # 1. ADD STUDENT
    if choice == "1":

        name = input("Enter name: ").strip().title()

        if not name:
            print("Name cannot be empty.")
            continue

        marks_input = input("Enter marks: ").strip()

        if not marks_input.isdigit():
            print("Enter whole-number marks.")
            continue

        marks = int(marks_input)

        if not 0 <= marks <= 100:
            print("Marks must be between 0 and 100.")
            continue

        students.append({
            "name": name,
            "marks": marks
        })

        print("Student added successfully.")

    # 2. VIEW ALL STUDENTS
    elif choice == "2":

        if not students:
            print("No student records available.")

        else:
            for index, student in enumerate(students, start=1):
                print(
                    index,
                    student["name"],
                    student["marks"]
                )

    # 3. SEARCH STUDENT
    elif choice == "3":

        search_name = input("Enter name: ").strip().casefold()
        found = False

        for student in students:

            if student["name"].casefold() == search_name:
                print("Name:", student["name"])
                print("Marks:", student["marks"])
                found = True
                break

        if not found:
            print("Student not found.")

    # 4. CHECK PERFORMANCE
    elif choice == "4":

        if not students:
            print("No student records available.")

        else:

            for student in students:

                marks = student["marks"]

                if marks >= 90:
                    grade = "Excellent"

                elif marks >= 75:
                    grade = "Very Good"

                elif marks >= 50:
                    grade = "Pass"

                else:
                    grade = "Fail"

                status = "PASS" if marks >= 50 else "FAIL"

                print(
                    student["name"],
                    marks,
                    grade,
                    status
                )

    # 5. CLASS AVERAGE
    elif choice == "5":

        if not students:
            print("No student records available.")

        else:

            total = 0

            for student in students:
                total += student["marks"]

            average = total / len(students)

            print("Student count:", len(students))
            print("Total marks:", total)
            print("Average:", round(average, 2))

    # 6. PASSED STUDENTS
    elif choice == "6":

        passed_students = [
            student for student in students
            if student["marks"] >= 50
        ]

        if not passed_students:
            print("No passed students found.")

        else:

            for student in passed_students:
                print(student["name"], student["marks"])

    # 7. DELETE STUDENT
    elif choice == "7":

        delete_name = input("Enter name to delete: ").strip().casefold()
        deleted = False

        for student in students:

            if student["name"].casefold() == delete_name:

                students.remove(student)
                deleted = True
                print("Student deleted successfully.")
                break

        if not deleted:
            print("Student not found.")

    # 8. FIND HIGHEST MARKS
    elif choice == "8":

        if not students:
            print("No student records available.")

        else:

            highest_student = students[0]

            for student in students:

                if student["marks"] > highest_student["marks"]:
                    highest_student = student

            print("Highest scorer:", highest_student["name"])
            print("Highest marks:", highest_student["marks"])

    # 9. EXIT
    elif choice == "9":

        print("Application closing...")
        break

    else:

        print("Invalid menu choice.")
        continue


print("Application closed successfully.")
```

### **7.3 Developer analysis**

| Feature     | Main logic             | Concepts used                        |
| ----------- | ---------------------- | ------------------------------------ |
| Add         | Validate and append    | String, dictionary, list, conditions |
| View        | Iterate over records   | `for`, list, dictionary              |
| Search      | Compare names          | String, `for`, `if`, `break`         |
| Performance | Assign grade           | `if-elif-else`, ternary              |
| Average     | Total divided by count | `for`, arithmetic                    |
| Passed      | Filter records         | Comprehension                        |
| Delete      | Find and remove        | `for`, `if`, `break`, list           |
| Highest     | Compare marks          | `for`, `if`                          |
| Exit        | Stop application       | `while`, `break`                     |

**Important limitation:** This is a learning application. Duplicate names are allowed, and search or deletion acts on the first matching name. A more robust system should give each student a unique ID.

## **Stage 8 — VERIFY**

Testing and quality assurance

**Objective:** Confirm that the application behaves correctly for normal, boundary, invalid and unusual inputs.

### **8.1 Functional test cases**

| Test | Input / scenario   | Expected result          |
| ---- | ------------------ | ------------------------ |
| TC01 | Open application   | Menu appears             |
| TC02 | Add Arun, 85       | Record added             |
| TC03 | Add Ravi, 45       | Record added             |
| TC04 | Add Kumar, 95      | Record added             |
| TC05 | View records       | Three students displayed |
| TC06 | Search Arun        | Arun's record displayed  |
| TC07 | Search Unknown     | Not-found message        |
| TC08 | Delete Ravi        | Ravi removed             |
| TC09 | Find highest marks | Kumar, 95                |
| TC10 | Calculate average  | Correct average          |
| TC11 | Exit               | Application terminates   |

### **8.2 Boundary-value testing**

Test marks at the important boundaries.

| Marks | Expected grade |
| ----- | -------------- |
| -1    | Invalid        |
| 0     | Fail           |
| 49    | Fail           |
| 50    | Pass           |
| 74    | Pass           |
| 75    | Very Good      |
| 89    | Very Good      |
| 90    | Excellent      |
| 100   | Excellent      |
| 101   | Invalid        |

### **8.3 Negative testing**

Test situations that could cause errors.

* Add a student with an empty name.
* Enter letters instead of marks.
* Enter marks greater than 100.
* Search when no students exist.
* Delete a student when the list is empty.
* Calculate average when the list is empty.
* Find highest marks when the list is empty.
* Enter an invalid menu choice.
* Add two students with the same name.
