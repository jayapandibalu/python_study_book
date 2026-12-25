---
description: >-
  OOP stands for Object-Oriented Programming. It is a programming approach that
  organizes code using classes and objects.  Instead of writing an entire
  program as separate functions, OOP groups related
---

# Object-Oriented Programming (OOP)



### **1. Four main pillars of OOP**

01 **Encapsulation**

Wrapping data and methods together and controlling access to data.02

**02 Inheritance**

Reusing properties and methods from existing classes.03

**03 Polymorphism**

One interface or method name can produce different behaviours.04

**04 Abstraction**

Hiding implementation details and exposing essential functionality.



### **OOP fundamental concepts**

| Concept      | Purpose                                 |
| ------------ | --------------------------------------- |
| Class        | Blueprint for creating objects          |
| Object       | Instance of a class                     |
| Attribute    | Variable belonging to a class or object |
| Method       | Function defined inside a class         |
| Constructor  | Initializes a newly created object      |
| `self`       | Refers to the current instance          |
| `__init__()` | Constructor initialization method       |



Example:

```
class Vehicle:
    category = "Transport"  # Class attribute

    def __init__(self, brand):
        self.brand = brand  # Instance attribute

    def show(self):
        print(self.brand)

car = Vehicle("BMW")
car.show()
```

Output:

```
BMW
```

### **3. Inheritance and its five types**

Inheritance allows a child class to reuse methods and attributes from a parent class.

Your Python file contains all five common inheritance patterns.

constructor.py

**1. Single inheritance**

[Understanding Python Classes, Objects, \_\_init\_\_, self, Inheritance, Polymorphism, Encapsulation, and Interfaces | by ETL, ELT, Data and AI/ML | Medium](https://images.openai.com/static-rsc-4/nzjIWbtlenS3-R2fn74K12wHcclYz6TXQWlJUWiJxCo2K5re13HQ6ffUjYqtklGvR2IEirY6AXcqei7ASOdfGHR1Ovd5FxwIbQSH86wp6-qdGLVTufQaJjLrOIoqXK5MtwaKyv_kyGJ9TUbUl_M7qUM2KOuSVpNW6YFRGZyMWh8?purpose=inline)[medium.com](https://medium.com/%40Shamimw/understanding-python-classes-objects-init-self-inheritance-polymorphism-encapsulation-f916ed99388e?utm_source=chatgpt.com)

One parent → One child.

```
class Employee:
    def work(self):
        print("Working")

class Developer(Employee):
    def code(self):
        print("Coding")

emp = Developer()
emp.work()
emp.code()
```

**2. Multiple inheritance**

[Multiple Inheritance](https://images.openai.com/static-rsc-4/HNho8KAhch-s1omVoI1Mf0yGZaXpH5LZvThyADzdvgbgG-1qxpYpYdBg2FNnPLcTSv0Agw4Jb2F_qPv5eyT5BqehWtC5Lyb2vVOj4cBftYfEL-VHeiPR3ePUwB3AeliQ-zXHSqRYDgEpZ0lFzMpEAF9nXav44HrSG4Si_t8mu0c?purpose=inline)[ibmmainframer.com](https://www.ibmmainframer.com/python-tutorial/multiple-inheritance/?utm_source=chatgpt.com)

Two or more parents → One child.

```
class Father:
    def father_skill(self):
        print("Driving")

class Mother:
    def mother_skill(self):
        print("Cooking")

class Child(Father, Mother):
    pass

obj = Child()
obj.father_skill()
obj.mother_skill()
```

**3. Multilevel inheritance**

[free coding: Multilevel Inheritance](https://images.openai.com/static-rsc-4/ceVgX7V_BqgFTvBBG-BFle58NBTu_jHojPXqZ4NeLd3TpzNIFPJCr14MmbQK3e46qbNVPbscJ4SNBhDmQw9PTaJAaHTeM1g_Ho5H2SPebP0GSpiLIVKXemG8RRrZKRf4KjUkw2gMPrRPkzU-UXerNGzJum9fSFF3hWMKAqPFWNM?purpose=inline)[freecodingatoz.blogspot.com](https://freecodingatoz.blogspot.com/2019/03/multilevel-inheritance.html?utm_source=chatgpt.com)

Grandparent → Parent → Child.

```
class Grandfather:
    def show1(self):
        print("Grandfather")

class Father(Grandfather):
    def show2(self):
        print("Father")

class Child(Father):
    def show3(self):
        print("Child")

obj = Child()
obj.show1()
obj.show2()
obj.show3()
```

**4. Hierarchical inheritance**

[Inheritance In Python - Single, Multiple, Multi-level Inheritance And More](https://images.openai.com/static-rsc-4/pSq7-xnl6kbYFTaCtMZ4sQ0dt4QX2nD2eTtIWJJv7PvgjANhwC6OJ4urZX2FyxExq9XZlXQ23YfOjzFXzdmXn83De6_uyPB_wL7cMvAp0pz4bVpM7eM5Ad3ERpEo7PnVceVOyihR5E0JgFXP5uv-boRhppgt1YtnQvFwEH22_nw?purpose=inline)[geekpython.in](https://geekpython.in/class-inheritance-in-python?utm_source=chatgpt.com)

One parent → Multiple children.

```
class Vehicle:
    def start(self):
        print("Vehicle started")

class Car(Vehicle):
    pass

class Bike(Vehicle):
    pass

Car().start()
Bike().start()
```

**5. Hybrid inheritance**

[Diamond Problem in OOP with C#. The Diamond Problem is an ambiguity… | by Uğur Demir | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/c1m3HJBb0ETSTA_QEwWCkijgZGXLJGsU7H75_rVSBL0uSEW-17LxDMzAj8Zp0djiQho2pMJEzjmY5K7ZUmxrYoK5nO0Fx0M3TKedRMpqxHc5VFtF__zoaURz23KSoLpF1lWejSuv1pQzAWfk6FMWLFkKkr2x1sYkY2EYdeJAe1s?purpose=inline)[medium.com](https://medium.com/%40ddemirugur/diamond-problem-in-oop-with-c-7dc68f9a391f?utm_source=chatgpt.com)

Combination of two or more inheritance types.

### **4. Encapsulation**

Encapsulation groups data and methods inside a class and controls access to data.

Three common naming conventions:

| Type                 | Example  | Meaning                            |
| -------------------- | -------- | ---------------------------------- |
| Public               | `name`   | Publicly accessible                |
| Protected convention | `_name`  | Intended for internal/subclass use |
| Private convention   | `__name` | Name-mangled by Python             |

Example:

```
class Bank:
    def __init__(self, balance):
        self.__balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount

    def show_balance(self):
        print(self.__balance)

account = Bank(5000)
account.deposit(2000)
account.show_balance()
```

Output:

```
7000
```

#### **Getter, Setter and Deleter**

Python properties allow controlled access to attributes.

| Decorator        | Operation |
| ---------------- | --------- |
| `@property`      | Getter    |
| `@marks.setter`  | Setter    |
| `@marks.deleter` | Deleter   |

Your file includes a marks-validation example using all three.

constructor.py

### **5. Polymorphism**

One method name can produce different behaviours depending on the object.

#### **A. Method overriding**

Child class replaces the inherited method implementation.

```
class Animal:
    def sound(self):
        print("Animal sound")

class Dog(Animal):
    def sound(self):
        print("Dog barks")

class Cat(Animal):
    def sound(self):
        print("Cat meows")

Dog().sound()
Cat().sound()
```

#### **B. Method overloading**

Using the same method name with different numbers of arguments.

Python doesn't support traditional compile-time method overloading directly. Default arguments or `*args` can achieve similar behaviour.

```
class Calculator:
    def add(self, a, b=0, c=0):
        return a + b + c

obj = Calculator()

print(obj.add(10))
print(obj.add(10, 20))
print(obj.add(10, 20, 30))
```

Output:

```
10
30
60
```

#### **C. Duck typing**

Python focuses on what an object can do rather than its class name.

```
class Dog:
    def sound(self):
        print("Barks")

class Cat:
    def sound(self):
        print("Meows")

def animal_sound(animal):
    animal.sound()

animal_sound(Dog())
animal_sound(Cat())
```

### **6.** `super()` **— Access parent methods**

`super()` allows a child class to access methods from the next class in the method resolution order (MRO).

```
class Father:
    def show(self):
        print("Father")

class Child(Father):
    def show(self):
        print("Child")
        super().show()

obj = Child()
obj.show()
```

Output:

```
Child
Father
```

### **7. Abstraction**

Abstraction hides implementation details and exposes essential functionality.

Python provides the `abc` module for abstract base classes.

```
from abc import ABC, abstractmethod

class Payment(ABC):

    @abstractmethod
    def pay(self, amount):
        pass

class UPI(Payment):
    def pay(self, amount):
        print("UPI payment:", amount)

class Card(Payment):
    def pay(self, amount):
        print("Card payment:", amount)

UPI().pay(1000)
Card().pay(2000)
```

You cannot normally instantiate `Payment` while it has an unimplemented abstract method.

### **8. Complete OOP learning roadmap**

Study in this order:

| Level                     | Topics                                                                 |
| ------------------------- | ---------------------------------------------------------------------- |
| 1. Fundamentals           | Class, object, attributes, methods, `self`                             |
| 2. Initialization         | `__init__()`, constructors, class attributes, instance attributes      |
| 3. Encapsulation          | Public, protected, private, properties                                 |
| 4. Inheritance            | Single, multiple, multilevel, hierarchical, hybrid                     |
| 5. Inheritance techniques | `super()`, MRO, overriding                                             |
| 6. Polymorphism           | Overriding, overloading alternatives, duck typing                      |
| 7. Abstraction            | ABC, abstract methods                                                  |
| 8. Advanced OOP           | Composition, aggregation, magic methods, class methods, static methods |

### **9. Practical OOP projects**

1. Student Management System
2. Bank Account Management System
3. Employee Management System
4. Vehicle Management System
5. Library Management System
6. E-commerce Shopping System
7. Game Character System
