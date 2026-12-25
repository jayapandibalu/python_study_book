# Decisions and loops&#x20;

**A. Decision pattern**

IF / ELIF / ELSE

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

**B. Loop pattern**

FOR / WHILE

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>



```python

# ==========================================
# STUDENT MANAGEMENT SYSTEM
# Fundamentals + Control Flow
# ==========================================

# Student records using individual variables

student1_name = ""
student1_marks = -1

student2_name = ""
student2_marks = -1

student3_name = ""
student3_marks = -1

while True:

    print("\n========== STUDENT MANAGEMENT SYSTEM ==========")
    print("1. Add Student")
    print("2. View All Students")
    print("3. Check Student Performance")
    print("4. Multiplication Table")
    print("5. Calculate Class Average")
    print("6. Exit")

    choice = int(input("\nEnter your choice: "))

    # ==========================================
    # OPTION 1 - ADD STUDENT
    # ==========================================

    if choice == 1:

        print("\n1. Student 1")
        print("2. Student 2")
        print("3. Student 3")

        student_choice = int(input("Select student slot: "))

        if student_choice == 1:

            name = input("Enter student name: ")
            marks = int(input("Enter marks: "))

            if marks >= 0 and marks <= 100:
                student1_name = name
                student1_marks = marks
                print("Student 1 added successfully!")

            else:
                print("Invalid marks!")

        elif student_choice == 2:

            name = input("Enter student name: ")
            marks = int(input("Enter marks: "))

            if marks >= 0 and marks <= 100:
                student2_name = name
                student2_marks = marks
                print("Student 2 added successfully!")

            else:
                print("Invalid marks!")

        elif student_choice == 3:

            name = input("Enter student name: ")
            marks = int(input("Enter marks: "))

            if marks >= 0 and marks <= 100:
                student3_name = name
                student3_marks = marks
                print("Student 3 added successfully!")

            else:
                print("Invalid marks!")

        else:
            print("Invalid student slot!")

    # ==========================================
    # OPTION 2 - VIEW ALL STUDENTS
    # ==========================================

    elif choice == 2:

        print("\n----- STUDENT RECORDS -----")

        if student1_marks != -1:
            print("Name:", student1_name)
            print("Marks:", student1_marks)

        if student2_marks != -1:
            print("Name:", student2_name)
            print("Marks:", student2_marks)

        if student3_marks != -1:
            print("Name:", student3_name)
            print("Marks:", student3_marks)

        if (student1_marks == -1 and
            student2_marks == -1 and
            student3_marks == -1):

            print("No student records available.")

    # ==========================================
    # OPTION 3 - CHECK STUDENT PERFORMANCE
    # ==========================================

    elif choice == 3:

        print("\n----- STUDENT PERFORMANCE -----")

        if student1_marks != -1:

            print("\nStudent:", student1_name)

            if student1_marks >= 90:
                print("Excellent")

            elif student1_marks >= 75:
                print("Very Good")

            elif student1_marks >= 50:
                print("Pass")

            else:
                print("Fail")

        if student2_marks != -1:

            print("\nStudent:", student2_name)

            if student2_marks >= 90:
                print("Excellent")

            elif student2_marks >= 75:
                print("Very Good")

            elif student2_marks >= 50:
                print("Pass")

            else:
                print("Fail")

        if student3_marks != -1:

            print("\nStudent:", student3_name)

            if student3_marks >= 90:
                print("Excellent")

            elif student3_marks >= 75:
                print("Very Good")

            elif student3_marks >= 50:
                print("Pass")

            else:
                print("Fail")

        if (student1_marks == -1 and
            student2_marks == -1 and
            student3_marks == -1):

            print("No student records available.")

    # ==========================================
    # OPTION 4 - MULTIPLICATION TABLE
    # ==========================================

    elif choice == 4:

        number = int(input("Enter a number: "))

        if number >= 1:

            for i in range(1, 11):

                print(number, "x", i, "=", number * i)

        else:
            print("Enter a positive number.")

    # ==========================================
    # OPTION 5 - CLASS AVERAGE
    # ==========================================

    elif choice == 5:

        total = 0
        count = 0

        if student1_marks != -1:
            total = total + student1_marks
            count = count + 1

        if student2_marks != -1:
            total = total + student2_marks
            count = count + 1

        if student3_marks != -1:
            total = total + student3_marks
            count = count + 1

        if count > 0:

            average = total / count

            print("Total Students:", count)
            print("Total Marks:", total)
            print("Class Average:", average)

            if average >= 90:
                print("Class Performance: Excellent")

            elif average >= 75:
                print("Class Performance: Very Good")

            elif average >= 50:
                print("Class Performance: Pass")

            else:
                print("Class Performance: Needs Improvement")

        else:
            print("No student records available.")

    # ==========================================
    # OPTION 6 - EXIT
    # ==========================================

    elif choice == 6:

        print("Application closing...")
        break

    # ==========================================
    # INVALID MENU CHOICE
    # ==========================================

    else:

        print("Invalid choice!")
        continue

print("Application closed successfully.")
```



### **PRIMM-8 development structure**

| Stage          | Developer activity                   | Expected outcome       |
| -------------- | ------------------------------------ | ---------------------- |
| 1. Learn       | Understand the code snippet          | Concept knowledge      |
| 2. Predict     | Predict execution and output         | Logical thinking       |
| 3. Run         | Execute the snippet                  | Practical verification |
| 4. Investigate | Analyse code structure and behaviour | Code understanding     |
| 5. Modify      | Change existing code                 | Adaptability           |
| 6. Correct     | Identify and fix bugs                | Debugging skills       |
| 7. Make        | Build independently                  | Development skills     |
| 8. Verify      | Test different scenarios             | Quality assurance      |

### **Your learning sequence**

| Level   | Development capability   |
| ------- | ------------------------ |
| Level 1 | Understand Python syntax |
| Level 2 | Analyse program logic    |
| Level 3 | Predict execution        |
| Level 4 | Debug logical errors     |
| Level 5 | Modify existing software |
| Level 6 | Build independently      |
| Level 7 | Test and verify software |

## **1. LEARN – Understand the code**

**Objective:** Understand the purpose, syntax, logic and role of each code section.

#### **Snippet 1 – Variable initialization**

```python
student1_name = ""
student1_marks = -1

student2_name = ""
student2_marks = -1

student3_name = ""
student3_marks = -1
```

**Developer analysis**

| Element       | Analysis                             |
| ------------- | ------------------------------------ |
| Input         | No user input                        |
| Variables     | Six variables                        |
| Initial value | Empty name and -1 marks              |
| Purpose       | Store three student records          |
| Logic         | -1 represents an unused student slot |

**Questions and answers**

1.  Why initialize variables before the loop?

    To make them available throughout the application.
2.  Why use `-1` instead of `0`?

    Because zero is a valid student mark, whereas -1 indicates an unused slot.
3.  What happens if these variables are initialized inside `while`?

    They reset every iteration, causing previously entered records to be lost.



**Snippet 2 – while loop and menu**

```python
while True:

    print("1. Add Student")
    print("2. View All Students")
    print("3. Check Student Performance")
    print("4. Multiplication Table")
    print("5. Calculate Class Average")
    print("6. Exit")

    choice = int(input("Enter your choice: "))
```

**Developer analysis**

* `while True` starts a continuous application loop.
* `print()` displays the menu.
* `input()` receives user input.
* `int()` converts the input into an integer.
* `choice` stores the selected menu option.

**Questions and answers**

| Question                              | Answer                                                               |
| ------------------------------------- | -------------------------------------------------------------------- |
| Why use `while True`?                 | To keep the menu running.                                            |
| What does `input()` return?           | A string.                                                            |
| Why use `int()`?                      | To convert numeric input into an integer.                            |
| How does the loop terminate?          | Through `break`.                                                     |
| What happens if the user enters text? | A `ValueError` occurs because exception handling is not implemented. |

**Snippet 3 – if, elif and else**

```python
if choice == 1:
    print("Add Student")

elif choice == 2:
    print("View Students")

elif choice == 3:
    print("Check Performance")

else:
    print("Invalid choice")
```

**Developer analysis**

| Component | Responsibility                |
| --------- | ----------------------------- |
| `if`      | Checks the first operation    |
| `elif`    | Checks alternative operations |
| `else`    | Handles unmatched choices     |

**Questions and answers**

1.  Why not use separate `if` statements?

    Because `if-elif-else` creates one mutually exclusive decision chain.
2.  What if choice is 2?

    The second branch executes.
3.  What if choice is 8?

    The `else` branch executes.
4.  Can multiple `elif` statements be used?

    Yes, there can be multiple alternative conditions.



**Snippet 4 – Nested conditions**

```python
if marks >= 0 and marks <= 100:

    student1_name = name
    student1_marks = marks

    print("Student added successfully!")

else:
    print("Invalid marks!")
```

**Developer analysis**

* Input: Student marks.
* Condition: Marks must be within 0–100.
* Operator: `and`.
* True branch: Save the student details.
* False branch: Reject the marks.



**Questions and answers**

| Question              | Answer                        |
| --------------------- | ----------------------------- |
| What does `and` mean? | Both conditions must be true. |
| Is 100 valid?         | Yes.                          |
| Is 0 valid?           | Yes.                          |
| Is -5 valid?          | No.                           |
| Is 105 valid?         | No.                           |



**Snippet 5 – for loop**

```python
for i in range(1, 11):

    print(number, "x", i, "=", number * i)
```

**Developer analysis**

* Loop: `for`.
* Starting value: 1.
* Ending boundary: 11 (excluded).
* Iterations: 10.
* Calculation: `number * i`.

**Questions and answers**

1.  Why use `for` here?

    Because the number of repetitions is known.
2.  How many times does it execute?

    Ten times.
3.  What does `i` represent?

    The current multiplication-table multiplier.
4.  What if `range(1, 21)` is used?

    It generates 20 multiplication results.



## **2. PREDICT – Critical thinking**

**Objective:** Predict execution without running the program.

#### **Challenge 1 – Student marks**

```python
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

**Challenge 2 – Student registration**

```python
student1_marks = -1

if student1_marks != -1:
    print("Student exists")

else:
    print("No student records")
```



**Challenge 3 – Loop execution**

```python
for i in range(1, 6):

    if i == 3:
        continue

    print(i)
```

**Answer:**

```
1
2
4
5
```

**Challenge 4 – Exit operation**

```python
while True:

    choice = 6

    if choice == 6:
        print("Closing")
        break

    print("Running")
```



## **3. RUN – Practical execution**

**Objective:** Execute the actual application and observe the behaviour.

Use these test inputs in your Python terminal.

| Test | Input sequence      | Expected behaviour        |
| ---- | ------------------- | ------------------------- |
| 1    | `1 → 1 → Arun → 95` | Student 1 added           |
| 2    | `1 → 2 → Ravi → 70` | Student 2 added           |
| 3    | `2`                 | Display both students     |
| 4    | `3`                 | Display both performances |
| 5    | `4 → 5`             | Generate table of 5       |
| 6    | `5`                 | Calculate class average   |
| 7    | `8`                 | Invalid menu choice       |
| 8    | `6`                 | Exit                      |

**Expected class average:**

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>



## **4. INVESTIGATE – Developer-style analysis**

**Objective:** Understand how the complete application is structured and how execution travels between its components.

#### **A. Application architecture**

| Component          | Responsibility          | Related code                |
| ------------------ | ----------------------- | --------------------------- |
| Initialization     | Prepare student storage | Variables                   |
| Main controller    | Keep application active | `while`                     |
| Menu controller    | Select operation        | `if-elif-else`              |
| Registration       | Store student details   | Nested conditions           |
| Record display     | Show saved records      | Independent `if` statements |
| Evaluation         | Classify performance    | Nested `if-elif-else`       |
| Table generator    | Generate calculations   | `for`                       |
| Average calculator | Calculate class average | Arithmetic                  |
| Exit controller    | Stop application        | `break`                     |



**B. Execution flow**

<figure><img src=".gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>



#### **C. Important developer questions and answers**

**Q1. Why are student variables outside the while loop?**

Because student information must remain available between menu iterations.

**Q2. Why are there three independent** `if` **statements in View All Students instead of** `if-elif-else`**?**

Because multiple student records can exist simultaneously. We need to display every registered student, not just the first matching student.

**Q3. Why does the multiplication table use** `for` **instead of** `while`**?**

The required number of iterations is known in advance.

**Q4. Why does the main application use** `while` **instead of** `for`**?**

The number of menu interactions is unknown. The user decides when to exit.

**Q5. What is the purpose of** `count` **in the average calculation?**

It tracks how many student records are valid, so the average excludes unused slots.

**Q6. What is the difference between** `break` **and** `continue` **in this application?**

* `break`: Exits the application loop.
* `continue`: Returns to the next menu iteration.

**Q7. What is one architectural limitation?**

The application supports only three students because each record has separately declared variables.



## **5. MODIFY – Change existing code**

**Objective:** Develop adaptability by changing existing requirements.

| ID | Modification                       | Expected change                        |
| -- | ---------------------------------- | -------------------------------------- |
| M1 | Increase capacity to five students | Add two more student slots             |
| M2 | Change grading boundaries          | Modify conditions                      |
| M3 | Generate tables up to 20           | Change `range()`                       |
| M4 | Add a student search option        | Compare entered name with stored names |
| M5 | Add a confirmation before exit     | Add nested conditions                  |
| M6 | Add a minimum attendance check     | Combine conditions using `and`         |

## **1. MODIFY – Change existing code**

**Objective:** Improve existing program behaviour by changing requirements.

#### **M1 – Increase student capacity from 3 to 5**

**Existing code:**

```python
student1_name = ""
student1_marks = -1

student2_name = ""
student2_marks = -1

student3_name = ""
student3_marks = -1
```

#### **Modified code:**

```python
student1_name = ""
student1_marks = -1

student2_name = ""
student2_marks = -1

student3_name = ""
student3_marks = -1

student4_name = ""
student4_marks = -1

student5_name = ""
student5_marks = -1
```

Developer analysis:

* What changed? Two additional student slots.
* Why? To increase storage capacity.
* What else must change? Add Student, View Students, Performance and Average sections.

#### **M2 – Modify grading conditions**

**Existing code:**

```python
if marks >= 90:
    print("Excellent")

elif marks >= 75:
    print("Very Good")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

**Modified requirement:**

| Marks  | Grade       |
| ------ | ----------- |
| 95–100 | Outstanding |
| 85–94  | Excellent   |
| 70–84  | Very Good   |
| 50–69  | Pass        |
| 0–49   | Fail        |

## **Modified code:**

```python
if marks >= 95:
    print("Outstanding")

elif marks >= 85:
    print("Excellent")

elif marks >= 70:
    print("Very Good")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

#### **M3 – Modify multiplication table**

**Existing code:**

```python
for i in range(1, 11):
    print(number, "x", i, "=", number * i)
```

##### **Modified code:**

```python
for i in range(1, 21):
    print(number, "x", i, "=", number * i)
```

Change: 10 iterations to 20 iterations.

#### **M4 – Add student search operation**

**New menu option:**

```python
print("7. Search Student")
```

#### **Implementation:**

```python
elif choice == 7:

    search_name = input("Enter student name: ")

    if search_name == student1_name and student1_marks != -1:
        print("Student found:", student1_name)
        print("Marks:", student1_marks)

    elif search_name == student2_name and student2_marks != -1:
        print("Student found:", student2_name)
        print("Marks:", student2_marks)

    elif search_name == student3_name and student3_marks != -1:
        print("Student found:", student3_name)
        print("Marks:", student3_marks)

    else:
        print("Student not found.")
```

Developer analysis:

* Input: Search name.
* Decision: Compare against registered names.
* `and`: Ensure the matching slot is registered.
* `elif`: Check the next student.
* `else`: Handle an unsuccessful search.

This version searches three existing slots. Extend it if you increase capacity.

#### **M5 – Add exit confirmation**

**Modified code:**

```python
elif choice == 6:

    confirmation = input("Do you want to exit? (yes/no): ")

    if confirmation == "yes":
        print("Application closing...")
        break

    elif confirmation == "no":
        print("Returning to menu.")

    else:
        print("Invalid confirmation.")
```

##### **Developer analysis: The nested conditions determine whether the application should terminate or return to the menu.**

## **2. CORRECT – Debugging and correction**

**Objective:** Find errors like  Identify logical, structural and execution errors. understand why they occur and correct the implementation.

For every bug, follow:

1. Identify the error.
2. Analyse why it happens.
3. Predict the incorrect behaviour.
4. Correct the code.
5. Verify the corrected output.

### **C1 – Incorrect condition order**

Logical bug

#### **Bug 1 – Incorrect grading sequence**

```python
marks = 95

if marks >= 50:
    print("Pass")

elif marks >= 90:
    print("Excellent")

else:
    print("Fail")
```

**Developer question:** Why does 95 display Pass?

**Expected reasoning:** The first condition is already true, so Python never evaluates the second `elif`.

**Your task:** Rearrange the conditions correctly.

**Correct code:**

```python
marks = 95

if marks >= 90:
    print("Excellent")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

#### **Bug 2 – Incorrect initialization location**

```python
while True:

    student1_name = ""
    student1_marks = -1

    choice = int(input("Choice: "))
```

**Developer question:** Why will student information disappear?

**Expected reasoning:** The variables reset on every loop iteration.

**Your task:** Correct the variable initialization location.

**Correct code:**

```python
marks = 95

if marks >= 90:
    print("Excellent")

elif marks >= 50:
    print("Pass")

else:
    print("Fail")
```

**Bug 3 – Incorrect average calculation**

```python
total = 100
count = 0

average = total / count
```

**Developer question:** What error occurs?

**Expected reasoning:** Division by zero.

**Your task:** Check whether `count` is greater than zero before calculating the average.

**Correct code:**

```python
total = 100
count = 0

if count > 0:

    average = total / count
    print(average)

else:
    print("No student records available.")
```



**Bug 4 – Invalid marks validation**

```python
if marks >= 0 or marks <= 100:
    print("Valid marks")
else:
    print("Invalid marks")
```

**Developer question:** Why is `or` incorrect?

**Expected reasoning:** Almost any integer satisfies at least one of these conditions. Both boundaries must be satisfied.

**Your task:** Replace the incorrect logical operator.

**Correct code:**

```python
marks = 150

if marks >= 0 and marks <= 100:
    print("Valid marks")

else:
    print("Invalid marks")
```

### **C5 – Incorrect loop termination**

Infinite loop bug

**Incorrect code:**

```python
count = 1

while count <= 5:

    print(count)
```

Problem: `count` never changes.

**Correct code:**

```python
count = 1

while count <= 5:

    print(count)

    count = count + 1
```

## **C6 – Incorrect use of break**

Loop-control bug

**Requirement:** Skip the number 3 but continue printing the remaining numbers.

**Incorrect code:**

```python
for i in range(1, 6):

    if i == 3:
        break

    print(i)
```

## **Correct code:**

```python
for i in range(1, 6):

    if i == 3:
        continue

    print(i)
```



## **7. MAKE – Independent development**

**Objective:** Build a new application without copying the existing implementation.

Independent project

### **Project: Employee Management System**

Requirements:

1. Store three employee names and salaries using individual variables.
2. Display a menu using `while`.
3. Add employee details.
4. View all registered employees.
5. Classify salaries using `if-elif-else`.
6. Calculate the average salary.
7. Generate a salary progression using `for`.
8. Provide an exit operation using `break`.
9. Handle invalid menu choices using `else` and `continue`.

**Restrictions:** No collections, no user-defined functions.

**Developer planning questions:**

* What variables do you need?
* What are the menu options?
* Which operations require conditions?
* Which operations require repetition?
* What happens if no employee exists?
* How will you calculate the average?

Write your implementation independently.



## **8. VERIFY – Testing and quality assurance**

**Objective:** Verify that the application works under normal, boundary and invalid conditions.

#### **Test plan**

| Test ID | Scenario           | Input       | Expected result        |
| ------- | ------------------ | ----------- | ---------------------- |
| V1      | Add first student  | Marks 95    | Accepted               |
| V2      | Add second student | Marks 0     | Accepted               |
| V3      | Add third student  | Marks 100   | Accepted               |
| V4      | Negative marks     | -5          | Rejected               |
| V5      | Excessive marks    | 105         | Rejected               |
| V6      | View empty records | No students | No records message     |
| V7      | Calculate average  | 95, 70      | 82.5                   |
| V8      | Invalid menu       | 9           | Invalid choice         |
| V9      | Exit               | 6           | Application terminates |

**Additional issue to verify:** Your current code does not handle non-numeric inputs such as `abc`. That requires exception handling with `try-except`, which can be studied separately.



