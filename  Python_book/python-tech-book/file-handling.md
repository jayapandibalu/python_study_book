---
description: >-
  File handling allows Python programs to create, read, write, append, update
  and delete files.  It is essential for applications that need to save
  information permanently, even after the program closes
---

# File Handling

**Learning objectives**

* Understand files and file paths.
* Read and write text files.
* Work with CSV and JSON files.
* Understand file modes.
* Handle file errors.
* Build a file-based application.

## **1. LEARN — Understand file handling**

### **1.1 What is file handling?**

File handling is the process of interacting with files stored on a computer.

<figure><img src=".gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

Example:

Imagine a Student Management System.

Without file handling:

```
student_name = "Arun"
student_marks = 85
```

When the program terminates, these variables no longer retain their values.

With file handling, you can save the information:

```
students.txt
```

```
Arun,85
Ravi,90
Kumar,75
```

The information remains available for future program executions.

### **1.2 File types**

| File type | Purpose             | Python support         |
| --------- | ------------------- | ---------------------- |
| TXT       | Plain text          | Built-in               |
| CSV       | Tabular data        | `csv` module           |
| JSON      | Structured data     | `json` module          |
| PDF       | Documents           | External libraries     |
| XML       | Structured markup   | `xml` module           |
| Binary    | Images, audio, etc. | Binary file operations |

Start with TXT, then CSV and JSON.

### **1.3 File opening modes**

Python uses the `open()` function.

Syntax:

```
file = open("filename.txt", "mode")
```

| Mode   | Meaning          | Behaviour                           |
| ------ | ---------------- | ----------------------------------- |
| `"r"`  | Read             | Reads existing file                 |
| `"w"`  | Write            | Creates or overwrites file          |
| `"a"`  | Append           | Adds content at the end             |
| `"x"`  | Exclusive create | Creates only if file does not exist |
| `"r+"` | Read and write   | Existing file required              |
| `"w+"` | Write and read   | Overwrites or creates               |
| `"a+"` | Append and read  | Creates or appends                  |

Binary modes include `"rb"`, `"wb"` and `"ab"`.

**Important:** `"w"` deletes existing file content before writing.

### **1.4 Creating and writing a file**

```
file = open("students.txt", "w")

file.write("Arun,85\n")
file.write("Ravi,90\n")

file.close()
```

Output file:

```
Arun,85
Ravi,90
```

Important methods:

| Method         | Purpose                        |
| -------------- | ------------------------------ |
| `open()`       | Opens a file                   |
| `write()`      | Writes a string                |
| `writelines()` | Writes multiple strings        |
| `read()`       | Reads entire remaining content |
| `readline()`   | Reads one line                 |
| `readlines()`  | Reads lines into a list        |
| `close()`      | Closes the file                |
| `seek()`       | Changes file position          |
| `tell()`       | Returns current file position  |

### **1.5 Reading a file**

```
file = open("students.txt", "r")

content = file.read()

print(content)

file.close()
```

Alternative:

```
file = open("students.txt", "r")

for line in file:
    print(line.strip())

file.close()
```

### **1.6 Append data**

```
file = open("students.txt", "a")

file.write("Kumar,75\n")

file.close()
```

This adds a new record without deleting previous records.

### **1.7 The** `with` **statement**

This is the recommended approach for normal file operations.

It automatically closes the file when the block finishes, including when an exception occurs.

```
with open("students.txt", "w") as file:
    file.write("Arun,85\n")
```

Reading:

```
with open("students.txt", "r") as file:
    content = file.read()

print(content)
```

### **1.8 File paths**

A file path identifies the location of a file.

| Path type        | Example                       |
| ---------------- | ----------------------------- |
| Relative         | `students.txt`                |
| Relative folder  | `data/students.txt`           |
| Absolute Windows | `C:/Python/data/students.txt` |

For path handling, Python provides `pathlib`.

```
from pathlib import Path

file_path = Path("data") / "students.txt"

print(file_path)
```

Check existence:

```
if file_path.exists():
    print("File exists")
else:
    print("File does not exist")
```

Create directories:

```
file_path.parent.mkdir(parents=True, exist_ok=True)
```

### **1.9 CSV file handling**

CSV means Comma-Separated Values.

Example file:

```
name,marks
Arun,85
Ravi,90
Kumar,75
```

Python implementation:

```
import csv

with open("students.csv", "w", newline="") as file:

    writer = csv.writer(file)

    writer.writerow(["name", "marks"])
    writer.writerow(["Arun", 85])
    writer.writerow(["Ravi", 90])
```

Reading:

```
import csv

with open("students.csv", "r", newline="") as file:

    reader = csv.reader(file)

    for row in reader:
        print(row)
```

For records with named columns, `csv.DictReader` and `csv.DictWriter` are also useful.

### **1.10 JSON file handling**

JSON means JavaScript Object Notation. It is commonly used for structured data exchange and configuration.

Example:

```
import json

student = {
    "name": "Arun",
    "marks": 85,
    "passed": True
}

with open("student.json", "w") as file:
    json.dump(student, file, indent=4)
```

Reading:

```
import json

with open("student.json", "r") as file:
    student = json.load(file)

print(student["name"])
print(student["marks"])
```

Important JSON methods:

| Method         | Purpose                              |
| -------------- | ------------------------------------ |
| `json.dump()`  | Write Python data to a file          |
| `json.load()`  | Read Python data from a file         |
| `json.dumps()` | Convert Python data to a JSON string |
| `json.loads()` | Convert JSON string to Python data   |

### **1.11 Exception handling in files**

Files can produce errors.

Examples:

* File does not exist.
* Permission denied.
* Invalid file path.
* Incorrect data format.
* File already exists in exclusive-create mode.

Use `try-except`.

```
try:
    with open("students.txt", "r") as file:
        print(file.read())

except FileNotFoundError:
    print("File not found!")

except PermissionError:
    print("Permission denied!")

except OSError as error:
    print("File operation failed:", error)
```

## **2. PREDICT — Predict output**

Predict the result before executing.

**P1 – Write mode**

```
with open("test.txt", "w") as file:
    file.write("Hello")

with open("test.txt", "r") as file:
    print(file.read())
```

**P2 – Append mode**

```
with open("test.txt", "a") as file:
    file.write(" Python")

with open("test.txt", "r") as file:
    print(file.read())
```

Assume the file initially contains `Hello`.

**P3 – Read lines**

```
with open("test.txt", "w") as file:
    file.write("A\nB\nC\n")

with open("test.txt", "r") as file:
    for line in file:
        print(line.strip())
```

**P4 – File position**

```
with open("test.txt", "w+") as file:
    file.write("Python")
    print(file.tell())
    file.seek(0)
    print(file.read())
```

**P5 – JSON**

```
import json

data = {"name": "Arun", "marks": 85}

text = json.dumps(data)

print(type(text))
print(text)
```

## **3. RUN — Execute practical operations**

Create a project folder:

```
Python_File_Handling/
│
├── main.py
│
└── data/
    ├── students.txt
    ├── students.csv
    └── students.json
```

Create `main.py` and execute each operation.

| Test | Operation            | Expected result            |
| ---- | -------------------- | -------------------------- |
| R1   | Create TXT file      | File created               |
| R2   | Write text           | Content saved              |
| R3   | Read text            | Content displayed          |
| R4   | Append text          | Existing content preserved |
| R5   | Check file existence | True or False              |
| R6   | Write CSV            | Tabular records saved      |
| R7   | Read CSV             | Rows displayed             |
| R8   | Write JSON           | Structured data saved      |
| R9   | Read JSON            | Python data recovered      |
| R10  | Read missing file    | Exception handled          |

## **4. INVESTIGATE — Analyse file behaviour**

Consider:

```
from pathlib import Path

file_path = Path("students.txt")

with open(file_path, "w") as file:
    file.write("Arun,85\n")

with open(file_path, "a") as file:
    file.write("Ravi,90\n")

with open(file_path, "r") as file:
    content = file.read()

print(content)
```

Investigate:

1. Why is `Path()` used?
2. What happens when `"w"` opens an existing file?
3. Why does `"a"` preserve existing content?
4. What does `\n` do?
5. Why does `with` automatically close the file?
6. What happens if the file is missing in read mode?
7. What is the difference between CSV and JSON?

#### **File execution lifecycle**

**1**

**Identify file path**

Locate the target file.

**2**

**Open file**

Select read, write or append mode.

**3**

**Perform operation**

Read, write or modify content.

**4**

**Close file**

Release the file resource.

**5**

**Verify data**

Check the saved content.

## **5. MODIFY — Modify existing code**

| Challenge | Modification                              |
| --------- | ----------------------------------------- |
| M1        | Change write mode to append mode          |
| M2        | Read only the first line                  |
| M3        | Count the number of lines                 |
| M4        | Search for a particular student name      |
| M5        | Update a student's marks                  |
| M6        | Convert TXT student records into CSV      |
| M7        | Convert CSV records into JSON             |
| M8        | Create the data folder automatically      |
| M9        | Handle missing files                      |
| M10       | Add a backup file before updating records |

Example challenge:

```
with open("students.txt", "r") as file:
    content = file.read()

print(content)
```

Requirement: Modify this program to count how many student records exist.

## **6. CORRECT — Debugging challenges**

Find and correct the errors.

**C1 – Wrong file mode**

```
with open("students.txt", "r") as file:
    file.write("Arun,85")
```

**C2 – Missing file handling**

```
with open("unknown.txt", "r") as file:
    print(file.read())
```

**C3 – Missing newline**

```
with open("students.txt", "w") as file:
    file.write("Arun,85")
    file.write("Ravi,90")
```

Requirement: Each student should appear on a separate line.

**C4 – JSON conversion mistake**

```
import json

data = {"name": "Arun"}

with open("student.json", "w") as file:
    file.write(data)
```

**C5 – CSV reading mistake**

```
import csv

with open("students.csv", "r") as file:
    reader = csv.reader(file)

    print(reader[0])
```

Requirement: Display the first CSV row.

**Correction reference**

Reveal corrections

## **7. MAKE — Independent development project**

Practical application

### **Project: File-Based Student Management System**

Build an application that stores student records permanently using JSON.

**Application requirements**

| Function          | Responsibility          |
| ----------------- | ----------------------- |
| Add student       | Save student details    |
| View students     | Read all records        |
| Search student    | Find a student          |
| Update student    | Modify marks            |
| Delete student    | Remove a record         |
| Calculate average | Calculate class average |
| Highest marks     | Find top performer      |
| Backup records    | Save a backup copy      |

#### **Suggested project architecture**

```
Student_Management/
│
├── main.py
├── student_operations.py
├── file_operations.py
│
└── data/
    ├── students.json
    └── students_backup.json
```

#### **Starter code**

```
import json
from pathlib import Path

DATA_FILE = Path("data/students.json")


def load_students():

    if not DATA_FILE.exists():
        return []

    try:
        with DATA_FILE.open("r", encoding="utf-8") as file:
            return json.load(file)

    except json.JSONDecodeError:
        print("Invalid JSON data")
        return []


def save_students(students):

    DATA_FILE.parent.mkdir(parents=True, exist_ok=True)

    with DATA_FILE.open("w", encoding="utf-8") as file:
        json.dump(students, file, indent=4)


def add_student(students):

    name = input("Enter student name: ")
    marks = int(input("Enter marks: "))

    if 0 <= marks <= 100:

        student = {
            "name": name,
            "marks": marks
        }

        students.append(student)
        save_students(students)

        print("Student saved successfully")

    else:
        print("Invalid marks")


def view_students(students):

    for student in students:
        print(student["name"], student["marks"])


def main():

    students = load_students()

    while True:

        print("\n1. Add Student")
        print("2. View Students")
        print("3. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            add_student(students)

        elif choice == "2":
            view_students(students)

        elif choice == "3":
            break

        else:
            print("Invalid choice")


if __name__ == "__main__":
    main()
```

This is a starter implementation. It handles basic JSON loading and saving, but invalid numeric input, duplicate names, backup recovery and corrupted-file recovery still need improvement.

## **8. VERIFY — Test application quality**

| Test | Scenario                 | Expected result           |
| ---- | ------------------------ | ------------------------- |
| V1   | First application launch | Empty records             |
| V2   | Add student              | Saved to JSON             |
| V3   | Restart application      | Previous record available |
| V4   | Add multiple students    | All records preserved     |
| V5   | Invalid marks            | Rejected                  |
| V6   | Search missing student   | Not found                 |
| V7   | Delete student           | Record removed            |
| V8   | Missing JSON file        | Empty record collection   |
| V9   | Corrupted JSON file      | Error reported            |
| V10  | Backup creation          | Backup file exists        |
