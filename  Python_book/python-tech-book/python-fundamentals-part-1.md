---
description: >-
  Learn Python's execution model, syntax, built-in functions, core collections,
  strings, and object copying.The goal is to understand what each type stores,
  what operations it supports, how it behaves
---

# Python fundamentals part-1

### <mark style="color:$info;">Interpreter :</mark>

-> Imagine write Instruction in a language  that a computer cannot directly understand

<div align="center" data-with-frame="true"><figure><img src=".gitbook/assets/image.png" alt=""><figcaption></figcaption></figure></div>

### <mark style="color:$info;">compiler :  cpython complier the source into bytecode</mark>

-> C and C++ commonly compile into native machine code

-> Cpython normally compliers python source into python bytecode

-> python bytecode is not the source as native CPU machine code

(compiler inside)

-> parse Tree Generation

-> AST Generation

-> bytecode Generation

-> bytecode optimization

### <mark style="color:$info;">bytecode :  Lower-Level set of instructions generation from python source code</mark>

Exe \[] :

X=10

print (X)

### ~~bytecode operation :~~

1\).Load the value 10

2\).Store it in X

3\).Load the print function

4\).Load X

5\).call the function

its depends upon python version ()

### <mark style="color:$info;">python virtual machine</mark>&#x20;

1\). Evaluation Stack

2\).Execution frame

3\).Instruction pointer

4\).Interpreter Loop

5\).memory management

> memory allocation (3 - Level of memory in cpython)
>
> Level 1 : object-Specific allocator
>
> Level 2: python memory allocator
>
> Level 3: system memory allocator

> python code block :
>
> \#function code block
>
> \#If code block
>
> \#Loop code block

### #comments - -> text written in source code explain

### Literal :                       (built-in type)

* Integer Literal ---->                     int ()
* String Literal ---->                       str ()
* Boolean Literal --->                    bool ()
* Decimal number --->                  float ()
* No  value --->                              None ()
* collection --->                              List (), set ()
* Fixed collection --->                   tuple ()
* Pair collection --->                      dict ()

Expression : code the produces a value

operator:

Arithmetic -> + ,- ,\* ,/ ,// ,% ,\*\*

comparsion -> ==,!=,>,<,>=,<=

assign -> -=,+=,\*=,**=,/=,//=,%=,**\*\*=

Bitwise -> &,|,^,\~

Logic -> and , or, not

left shift -> <<

right shift -> >>

membership -> in,not in

Identity -> is , is not

call -> ()

index -> \[]

{% columns %}
{% column %}
**Identifiers and naming rules**
{% endcolumn %}

{% column %}
Recommended style
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
1. &#x20;contain number, but start first
2. &#x20;\_ case is allow (\_private)
3. space and special character are not allowed&#x20;
4. keyword not allowed
{% endcolumn %}

{% column %}
variable  → snake\_case&#x20;

function → snake\_case

class → pascal case&#x20;

constant → upper\_snake\_case

module → lowercase

print / internal → \_
{% endcolumn %}
{% endcolumns %}

Error :

&#x20;         Syntax error : your wrote python incorrectly

&#x20;         Runtime error : encounted while running issue

&#x20;         logical error : your program followed your intruction, but were wrong

error type:

1. syntax error
2. identation error
3. name error
4. zerodivision error
5. type error
6. value error
7. index error
8. key error
9. attribute error
10. filenot found error
11. import error
12. module not found error
13. logical error

Build-in  function

1. input()          #Receives input from the user
2. print()          #output display
3. reversed()    #backward flip
4. sorted()       #order of sequence
5. max()           #maximum found of numeric
6. min()            #minimum found of numeric
7. sum()          #total number
8. abs()           #Returns the absolute (positive) value of a number
9. round()       #Rounds a number to the nearest integer or specified decimal places
10. pow()         #Raises a number to the power of another number.
11. divmod()    #Returns the quotient and remainder of a division.
12. open()        #Opens a file for reading, writing, or other operations.
13. slice()         #Creates a slice object for selecting a portion of a sequence.
14. type()         #Returns the data type of an object.
15. isinstance() #Checks whether an object belongs to a specified type or class.
16. len ()             #lenght of character
17. any ()            #choose of values
18. all ()               #select them of all values
19. zip()               # pairs elements from two or more iterables
20. iter()               #An iterator lets you step through elements one at a time using&#x20;
21. next()             #function instead of loading or processing everything at once
22. anext()           #**retrieves the next item from an asynchronous iterator**
23. **enumerate()  #**&#x52;eturns both the index and value of each item in an iterable.
24. `map()` – Applies a specified function to every element in an iterable and returns an iterator.
25. `filter()` – Selects elements from an iterable that satisfy a specified condition.
26. `lambda` – Creates a small anonymous function using a single expression.



Homogeneous vs Heterogeneous

Homogeneous : Similar data types  \[`[10, 20, 30]`]

Heterogeneous : Mixed data types \[`[10, "Hello", 3.5, True,(10, "Hello", 3.5),{None}]`

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

#### **List properties**

`list = [1,"py",3.14,True,None]`

* **Type:** Sequence
* **Ordered:** Yes
* **Mutable:** Yes
* **Duplicates:** Allowed
* **Homogeneous:** Supported
* **Heterogeneous:** Supported
* **Indexing:** Supported
* **Slicing:** Supported
* **Iterable:** Yes
* **Dynamic size:** Yes

### **Python List Methods**

#### **1. Adding methods**

| Method     | Short definition                         |
| ---------- | ---------------------------------------- |
| `append()` | Adds one element to the end.             |
| `extend()` | Adds multiple elements from an iterable. |
| `insert()` | Inserts an element at a specified index. |

#### **2. Removing methods**

| Method     | Short definition                         |
| ---------- | ---------------------------------------- |
| `remove()` | Removes the first matching element.      |
| `pop()`    | Removes and returns an element by index. |
| `clear()`  | Removes all elements.                    |

#### **3. Searching methods**

| Method    | Short definition                                 |
| --------- | ------------------------------------------------ |
| `index()` | Returns the index of the first matching element. |
| `count()` | Counts occurrences of an element.                |

#### **4. Ordering methods**

| Method      | Short definition            |
| ----------- | --------------------------- |
| `sort()`    | Sorts the list in place.    |
| `reverse()` | Reverses the list in place. |

#### **5. Copying methods**

| Method   | Short definition                    |
| -------- | ----------------------------------- |
| `copy()` | Returns a shallow copy of the list. |

### **Complete example**

```
data = [30, 10, 20, 10]

data.append(40)
data.extend([50, 60])
data.insert(1, 15)

data.remove(10)
data.pop()
data.sort()
data.reverse()

print(data)
print(data.count(10))
print(data.index(20))

new_data = data.copy()
data.clear()

print("Original:", data)
print("Copied:", new_data)
```

#### **Tuple properties**

```
tuple = (1, "py", 3.14, True, None)
```

* **Type:** Sequence
* **Ordered:** Yes
* **Mutable:** No (Immutable)
* **Duplicates:** Allowed
* **Homogeneous:** Supported
* **Heterogeneous:** Supported
* **Indexing:** Supported
* **Slicing:** Supported
* **Iterable:** Yes
* **Dynamic size:** No (Fixed after creation)

### **Python Tuple Methods**

#### **Tuple methods**

| No. | Method    | Short definition                                 |
| --- | --------- | ------------------------------------------------ |
| 1   | `count()` | Counts occurrences of an element.                |
| 2   | `index()` | Returns the index of the first matching element. |

#### **Set properties**

```
set = {1, "py", 3.14, True, None}
```

* **Type:** Set
* **Ordered:** No (unordered collection)
* **Mutable:** Yes
* **Duplicates:** Not allowed
* **Homogeneous:** Supported
* **Heterogeneous:** Supported
* **Indexing:** Not supported
* **Slicing:** Not supported
* **Iterable:** Yes
* **Dynamic size:** Yes

### **Python Set Methods**

#### **1. Adding methods**

| No. | Method     | Short definition                       |
| --- | ---------- | -------------------------------------- |
| 1   | `add()`    | Adds one element to a set.             |
| 2   | `update()` | Adds multiple elements from iterables. |

#### **2. Removing methods**

| No. | Method      | Short definition                                       |
| --- | ----------- | ------------------------------------------------------ |
| 3   | `remove()`  | Removes an element; raises an error if absent.         |
| 4   | `discard()` | Removes an element without raising an error if absent. |
| 5   | `pop()`     | Removes and returns an arbitrary element.              |
| 6   | `clear()`   | Removes all elements.                                  |

#### **3. Mathematical set methods**

| No. | Method                   | Short definition                                              |
| --- | ------------------------ | ------------------------------------------------------------- |
| 7   | `union()`                | Returns all unique elements from sets.                        |
| 8   | `intersection()`         | Returns common elements.                                      |
| 9   | `difference()`           | Returns elements present in the first set but not the others. |
| 10  | `symmetric_difference()` | Returns elements present in either set, but not both.         |

#### **4. Relationship checking methods**

| No. | Method         | Short definition                                 |
| --- | -------------- | ------------------------------------------------ |
| 11  | `issubset()`   | Checks whether a set is a subset of another.     |
| 12  | `issuperset()` | Checks whether a set contains another set.       |
| 13  | `isdisjoint()` | Checks whether two sets have no common elements. |

#### **5. Copying method**

| No. | Method   | Short definition                   |
| --- | -------- | ---------------------------------- |
| 14  | `copy()` | Returns a shallow copy of the set. |

### **Complete example**

```
a = {10, 20, 30}
b = {20, 30, 40}

# Adding
a.add(50)
a.update([60, 70])

# Removing
a.remove(10)
a.discard(100)
a.pop()
# a.clear()

# Mathematical operations
print(a.union(b))
print(a.intersection(b))
print(a.difference(b))
print(a.symmetric_difference(b))

# Relationship checking
print(a.issubset(b))
print(a.issuperset(b))
print(a.isdisjoint(b))

# Copying
new_set = a.copy()

print(new_set)
```

#### **Dictionary properties**

```
dict = {
    "name": "Python",
    "version": 3.15,
    "active": True,
    "value": None
}
```

* **Type:** Mapping
* **Ordered:** Yes (insertion order)
* **Mutable:** Yes
* **Duplicates:** Keys cannot be duplicated; values can.
* **Homogeneous:** Supported
* **Heterogeneous:** Supported
* **Indexing:** No positional indexing; access using keys.
* **Slicing:** Not supported
* **Iterable:** Yes (iterates over keys by default).
* **Dynamic size:** Yes
* **Nested collections:** Supported
* **Keys:** Must be hashable.
* **Values:** Can be any data type.

### **Python Dictionary Methods**

#### **1. Accessing methods**

| No. | Method     | Short definition                      |
| --- | ---------- | ------------------------------------- |
| 1   | `get()`    | Returns the value of a specified key. |
| 2   | `keys()`   | Returns all dictionary keys.          |
| 3   | `values()` | Returns all dictionary values.        |
| 4   | `items()`  | Returns all key-value pairs.          |

#### **2. Adding and updating methods**

| No. | Method         | Short definition                                            |
| --- | -------------- | ----------------------------------------------------------- |
| 5   | `update()`     | Adds or updates key-value pairs.                            |
| 6   | `setdefault()` | Returns a key's value or inserts a default value if absent. |

#### **3. Removing methods**

| No. | Method      | Short definition                                      |
| --- | ----------- | ----------------------------------------------------- |
| 7   | `pop()`     | Removes a specified key and returns its value.        |
| 8   | `popitem()` | Removes and returns the last inserted key-value pair. |
| 9   | `clear()`   | Removes all dictionary items.                         |

#### **4. Copying method**

| No. | Method   | Short definition                          |
| --- | -------- | ----------------------------------------- |
| 10  | `copy()` | Returns a shallow copy of the dictionary. |

### **Complete example**

```
data = {
    "name": "Python",
    "version": 3.15,
    "type": "Programming"
}

# Accessing
print(data.get("name"))
print(data.keys())
print(data.values())
print(data.items())

# Adding and updating
data.update({"year": 1991})
data.setdefault("creator", "Guido")

# Removing
data.pop("year")
data.popitem()

# Copying
new_data = data.copy()

# Display
print(new_data)

# Clear
data.clear()
print(data)
```

### String **Properties**

```
data = "Python"

print(type(data))
print(len(data))
print(data[0])
print(data[1:4])
print("P" in data)
print(data * 2)
print(data + " Programming")
```

| Property                  | String (`str`)                                                          |
| ------------------------- | ----------------------------------------------------------------------- |
| **Type**                  | Sequence                                                                |
| **Ordered**               | Yes                                                                     |
| **Mutable**               | No (Immutable)                                                          |
| **Duplicates**            | Allowed                                                                 |
| **Homogeneous**           | Yes (Unicode characters)                                                |
| **Heterogeneous**         | No                                                                      |
| **Indexing**              | Supported                                                               |
| **Slicing**               | Supported                                                               |
| **Iterable**              | Yes                                                                     |
| **Dynamic size**          | No (new strings can be created, but existing strings cannot be changed) |
| **Nested collections**    | Not applicable as elements                                              |
| **Concatenation**         | Supported (`+`)                                                         |
| **Repetition**            | Supported (`*`)                                                         |
| **Membership testing**    | Supported (`in`, `not in`)                                              |
| **Encoding**              | Supported (`encode()`)                                                  |
| **Unicode support**       | Yes                                                                     |
| **Duplicates characters** | Allowed                                                                 |

#### **1. Case conversion methods**

| No. | Method         | Short definition                                          |
| --- | -------------- | --------------------------------------------------------- |
| 1   | `capitalize()` | Capitalizes the first character.                          |
| 2   | `casefold()`   | Converts a string into lowercase for caseless comparison. |
| 3   | `lower()`      | Converts all characters to lowercase.                     |
| 4   | `upper()`      | Converts all characters to uppercase.                     |
| 5   | `title()`      | Capitalizes the first character of each word.             |
| 6   | `swapcase()`   | Reverses the case of characters.                          |

#### **2. Searching and checking methods**

| No. | Method         | Short definition                                       |
| --- | -------------- | ------------------------------------------------------ |
| 7   | `find()`       | Returns the first matching index or -1.                |
| 8   | `rfind()`      | Searches from right to left.                           |
| 9   | `index()`      | Returns the first matching index or raises an error.   |
| 10  | `rindex()`     | Returns the last matching index or raises an error.    |
| 11  | `count()`      | Counts occurrences of a substring.                     |
| 12  | `startswith()` | Checks whether a string starts with a specified value. |
| 13  | `endswith()`   | Checks whether a string ends with a specified value.   |

#### **3. Validation methods**

| No. | Method           | Short definition                                      |
| --- | ---------------- | ----------------------------------------------------- |
| 14  | `isalnum()`      | Checks whether all characters are alphanumeric.       |
| 15  | `isalpha()`      | Checks whether all characters are alphabetic.         |
| 16  | `isascii()`      | Checks whether all characters are ASCII.              |
| 17  | `isdecimal()`    | Checks whether all characters are decimal digits.     |
| 18  | `isdigit()`      | Checks whether all characters are digits.             |
| 19  | `isidentifier()` | Checks whether a string is a valid Python identifier. |
| 20  | `islower()`      | Checks whether all cased characters are lowercase.    |
| 21  | `isnumeric()`    | Checks whether all characters are numeric.            |
| 22  | `isprintable()`  | Checks whether all characters are printable.          |
| 23  | `isspace()`      | Checks whether all characters are whitespace.         |
| 24  | `istitle()`      | Checks whether a string follows title case.           |
| 25  | `isupper()`      | Checks whether all cased characters are uppercase.    |

#### **4. Modification and formatting methods**

| No. | Method           | Short definition                           |
| --- | ---------------- | ------------------------------------------ |
| 26  | `center()`       | Centers a string within a specified width. |
| 27  | `ljust()`        | Left-aligns a string.                      |
| 28  | `rjust()`        | Right-aligns a string.                     |
| 29  | `zfill()`        | Fills the beginning with zeros.            |
| 30  | `strip()`        | Removes leading and trailing characters.   |
| 31  | `lstrip()`       | Removes leading characters.                |
| 32  | `rstrip()`       | Removes trailing characters.               |
| 33  | `replace()`      | Replaces occurrences of a substring.       |
| 34  | `expandtabs()`   | Replaces tab characters with spaces.       |
| 35  | `removeprefix()` | Removes a specified prefix.                |
| 36  | `removesuffix()` | Removes a specified suffix.                |

#### **5. Splitting and joining methods**

| No. | Method         | Short definition                                             |
| --- | -------------- | ------------------------------------------------------------ |
| 37  | `split()`      | Splits a string into a list.                                 |
| 38  | `rsplit()`     | Splits a string from the right.                              |
| 39  | `splitlines()` | Splits a string at line boundaries.                          |
| 40  | `partition()`  | Splits a string into three parts around the first separator. |
| 41  | `rpartition()` | Splits a string into three parts around the last separator.  |
| 42  | `join()`       | Joins iterable elements into a string.                       |

#### **6. Encoding and formatting methods**

| No. | Method         | Short definition                               |
| --- | -------------- | ---------------------------------------------- |
| 43  | `encode()`     | Converts a string into bytes.                  |
| 44  | `format()`     | Inserts values into string placeholders.       |
| 45  | `format_map()` | Formats a string using a mapping.              |
| 46  | `translate()`  | Replaces characters using a translation table. |
| 47  | `maketrans()`  | Creates a translation table.                   |

```

# =====================================
# PYTHON STRING (str) - COMPLETE GUIDE
# =====================================

# 1. STRING CREATION
data = "Hello Python"
print("String:", data)

# 2. DATA TYPE
print("Type:", type(data))
print("Length:", len(data))

# 3. STRING PROPERTIES
print("Ordered:", True)
print("Mutable:", False)
print("Duplicates:", "Allowed")
print("Homogeneous:", True)
print("Heterogeneous:", False)
print("Iterable:", True)

# 4. INDEXING
print("\n--- INDEXING ---")
print(data[0])
print(data[1])
print(data[-1])
print(data[-2])

# 5. SLICING
print("\n--- SLICING ---")
print(data[0:5])
print(data[6:])
print(data[:5])
print(data[::2])
print(data[::-1])

# 6. STRING OPERATORS
print("\n--- OPERATORS ---")
print("Concatenation:", "Hello" + " Python")
print("Repetition:", "Hi " * 3)
print("Membership:", "Python" in data)
print("Not Membership:", "Java" not in data)
print("Comparison:", "apple" == "apple")

# 7. CASE CONVERSION METHODS
print("\n--- CASE METHODS ---")
print(data.capitalize())
print(data.casefold())
print(data.lower())
print(data.upper())
print(data.title())
print(data.swapcase())

# 8. SEARCHING METHODS
print("\n--- SEARCH METHODS ---")
print(data.find("Python"))
print(data.rfind("o"))
print(data.index("Python"))
print(data.rindex("o"))
print(data.count("o"))
print(data.startswith("Hello"))
print(data.endswith("Python"))

# 9. VALIDATION METHODS
print("\n--- VALIDATION METHODS ---")
print("Python123".isalnum())
print("Python".isalpha())
print("Python".isascii())
print("123".isdecimal())
print("123".isdigit())
print("Python".isidentifier())
print("python".islower())
print("123".isnumeric())
print("Hello".isprintable())
print("   ".isspace())
print("Hello World".istitle())
print("PYTHON".isupper())

# 10. FORMATTING METHODS
print("\n--- FORMATTING METHODS ---")
print("Python".center(15, "-"))
print("Python".ljust(15, "-"))
print("Python".rjust(15, "-"))
print("42".zfill(5))

# 11. REMOVING METHODS
print("\n--- REMOVING METHODS ---")
print("  Python  ".strip())
print("  Python".lstrip())
print("Python  ".rstrip())
print("Python Programming".removeprefix("Python "))
print("Python Programming".removesuffix(" Programming"))

# 12. REPLACEMENT METHODS
print("\n--- REPLACEMENT METHODS ---")
print("Hello Java".replace("Java", "Python"))
print("Hello\tPython".expandtabs(4))

# 13. SPLITTING METHODS
print("\n--- SPLITTING METHODS ---")
print("Python Java C++".split())
print("Python,Java,C++".rsplit(",", 1))
print("Hello\nPython".splitlines())

# 14. PARTITION METHODS
print("\n--- PARTITION METHODS ---")
print("Python-Java-C++".partition("-"))
print("Python-Java-C++".rpartition("-"))

# 15. JOIN METHOD
print("\n--- JOIN ---")
print("-".join(["Python", "Java", "C++"]))

# 16. ENCODING
print("\n--- ENCODING ---")
print("Python".encode("utf-8"))

# 17. FORMATTING
print("\n--- FORMAT ---")
print("My language is {}".format("Python"))
print("My language is {name}".format(name="Python"))

# 18. FORMAT_MAP
print("My language is {name}".format_map({"name": "Python"}))

# 19. TRANSLATION METHODS
print("\n--- TRANSLATION ---")
table = str.maketrans("abc", "123")
print("abcde".translate(table))

# 20. IMMUTABILITY
print("\n--- IMMUTABILITY ---")
original = "Python"
new_string = "J" + original[1:]

print("Original:", original)
print("New String:", new_string)

# =====================================
# END OF STRING COMPLETE GUIDE
# =====================================
```

Mutability and copying


A shallow copy shares inner objects; a deep copy duplicates them. b = a makes no copy.

```
import copy
a = [[1]]
b = copy.copy(a)
c = copy.deepcopy(a)
a[0].append(2)
print(b, c) # → [[1, 2]] [[1]]
```
