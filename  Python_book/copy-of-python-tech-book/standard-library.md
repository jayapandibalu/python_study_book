---
description: >-
  The Python Standard Library is a collection of built-in modules and packages
  provided with Python.
---

# Standard Library

It allows developers to perform common tasks without installing external libraries.

Examples:

* File and directory management.
* Mathematical calculations.
* Date and time operations.
* Random number generation.
* JSON data processing.
* Networking.
* Database operations.
* Operating system interaction.
* Security and hashing.

### **1. Important standard library modules**

#### **A. Mathematics and numerical operations**

| Module       | Purpose                    | Important functions                          |
| ------------ | -------------------------- | -------------------------------------------- |
| `math`       | Mathematical operations    | `sqrt()`, `ceil()`, `floor()`, `factorial()` |
| `statistics` | Statistical calculations   | `mean()`, `median()`, `mode()`               |
| `random`     | Random values              | `randint()`, `choice()`, `shuffle()`         |
| `decimal`    | Precise decimal arithmetic | `Decimal()`                                  |
| `fractions`  | Fraction calculations      | `Fraction()`                                 |
| `cmath`      | Complex mathematics        | `sqrt()`, `phase()`                          |

Example:

```
import math

print(math.sqrt(25))
print(math.factorial(5))
print(math.pi)
```

Output:

```
5.0
120
3.141592653589793
```

#### **B. Date and time**

| Module     | Purpose                  |
| ---------- | ------------------------ |
| `datetime` | Date and time operations |
| `time`     | Time-related operations  |
| `calendar` | Calendar operations      |
| `zoneinfo` | Time zone handling       |

```
import datetime

today = datetime.date.today()
print(today)

now = datetime.datetime.now()
print(now)
```

#### **C. File and directory management**

| Module      | Purpose                       |
| ----------- | ----------------------------- |
| `os`        | Operating system interaction  |
| `pathlib`   | File and directory paths      |
| `shutil`    | File and directory operations |
| `glob`      | File pattern matching         |
| `tempfile`  | Temporary files               |
| `fileinput` | Read multiple input files     |

```
from pathlib import Path

file = Path("data.txt")

print(file.exists())
print(file.name)
print(file.suffix)
```

#### **D. Data processing**

| Module                  | Purpose                     |
| ----------------------- | --------------------------- |
| `json`                  | JSON data conversion        |
| `csv`                   | CSV file processing         |
| `pickle`                | Python object serialization |
| `sqlite3`               | SQLite database             |
| `configparser`          | Configuration files         |
| `xml.etree.ElementTree` | XML processing              |

Example:

```
import json

student = {
    "name": "Arun",
    "marks": 90
}

data = json.dumps(student)

print(data)
```

Output:

```
{"name": "Arun", "marks": 90}
```

#### **E. Operating system and system operations**

| Module       | Purpose                        |
| ------------ | ------------------------------ |
| `sys`        | Python interpreter information |
| `platform`   | Operating system information   |
| `subprocess` | Execute external programs      |
| `argparse`   | Command-line arguments         |
| `logging`    | Application logging            |
| `getpass`    | Secure password input          |

```
import sys
import platform

print(sys.version)
print(platform.system())
print(platform.machine())
```

#### **F. Networking and internet**

| Module   | Purpose                   |
| -------- | ------------------------- |
| `socket` | Network communication     |
| `http`   | HTTP protocols            |
| `urllib` | URL handling              |
| `ftplib` | FTP communication         |
| `ssl`    | Secure socket connections |
| `email`  | Email message handling    |

Example:

```
import socket

print(socket.gethostname())
```

#### **G. Security and encryption**

| Module    | Purpose                      |
| --------- | ---------------------------- |
| `hashlib` | Cryptographic hashing        |
| `secrets` | Secure random values         |
| `hmac`    | Message authentication       |
| `ssl`     | Secure network communication |
| `uuid`    | Unique identifiers           |

Example:

```
import hashlib

password = "hello123"

result = hashlib.sha256(
    password.encode()
).hexdigest()

print(result)
```

Note: Hashing is not password encryption. Real applications should use dedicated password-hashing algorithms such as Argon2 or scrypt.

#### **H. Data structures and algorithms**

| Module        | Purpose                         |
| ------------- | ------------------------------- |
| `collections` | Specialized containers          |
| `heapq`       | Heap and priority queue         |
| `bisect`      | Binary search                   |
| `array`       | Typed arrays                    |
| `queue`       | Queue implementations           |
| `itertools`   | Iterator tools                  |
| `functools`   | Higher-order functions          |
| `operator`    | Standard operators as functions |

Example:

```
from collections import Counter

data = ["Python", "Java", "Python", "C++"]

result = Counter(data)

print(result)
```

Output:

```
Counter({'Python': 2, 'Java': 1, 'C++': 1})
```

#### **I. Testing and debugging**

| Module      | Purpose                     |
| ----------- | --------------------------- |
| `unittest`  | Unit testing                |
| `doctest`   | Test documentation examples |
| `traceback` | Display exception traces    |
| `pdb`       | Python debugger             |
| `timeit`    | Measure execution time      |
| `cProfile`  | Performance profiling       |

Example:

```
import timeit

result = timeit.timeit(
    "sum(range(1000))",
    number=1000
)

print(result)
```

#### **J. Text processing**

| Module        | Purpose                       |
| ------------- | ----------------------------- |
| `re`          | Regular expressions           |
| `string`      | String utilities              |
| `textwrap`    | Format text                   |
| `difflib`     | Compare sequences             |
| `unicodedata` | Unicode character information |

Example:

```
import re

text = "My phone number is 9876543210"

result = re.findall(r"\d+", text)

print(result)
```

Output:

```
['9876543210']
```

### **2. Standard library vs external libraries**

| Feature      | Standard library        | External library              |
| ------------ | ----------------------- | ----------------------------- |
| Installation | Included with Python    | Usually installed separately  |
| Access       | `import math`           | `import numpy`                |
| Maintenance  | Python distribution     | Third-party maintainers       |
| Examples     | `json`, `os`, `sqlite3` | `numpy`, `pandas`, `requests` |

Examples of external libraries:

* NumPy – Numerical computing.
* Pandas – Data analysis.
* Matplotlib – Data visualization.
* Requests – HTTP requests.
* Django – Web development.
* TensorFlow – Machine learning.

### **3. How to explore standard libraries**

Python provides built-in tools to discover modules and their functions.

```
import math

help(math)
```

Other useful commands:

```
import math

print(dir(math))
print(math.__doc__)
print(math.sqrt.__doc__)
```

You can also explore the official documentation:

[Python Standard Library – Official Documentation](https://docs.python.org/3/library/?utm_source=chatgpt.com)

### **4. Recommended learning sequence**

For your Python development path, study these in order:

| Level              | Modules                             | Learning objective    |
| ------------------ | ----------------------------------- | --------------------- |
| 1. Fundamentals    | `math`, `random`, `statistics`      | Calculations          |
| 2. Data handling   | `json`, `csv`, `pickle`             | Data processing       |
| 3. File system     | `os`, `pathlib`, `shutil`           | File management       |
| 4. System          | `sys`, `platform`, `subprocess`     | System operations     |
| 5. OOP support     | `abc`, `dataclasses`, `enum`        | Object architecture   |
| 6. Data structures | `collections`, `heapq`, `itertools` | Advanced structures   |
| 7. Database        | `sqlite3`                           | Database development  |
| 8. Networking      | `socket`, `urllib`, `ssl`           | Network development   |
| 9. Security        | `hashlib`, `secrets`, `hmac`        | Security fundamentals |
| 10. Testing        | `unittest`, `pdb`, `logging`        | Software quality      |
