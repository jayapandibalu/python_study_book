---
description: >-
  Advanced Data Structures Overview Data structures organize data so that a
  program can store, access, search, insert, delete and process information
  efficiently.
---

# Advanced Data Structure

**Advanced data structure classification**

{% columns %}
{% column %}
**(Linear)**

Arrays

Linked Lists

Stacks

Queues


{% endcolumn %}

{% column %}
**(Non-linear)**

Trees

Graphs
{% endcolumn %}
{% endcolumns %}



**Linked Lists :**&#x20;

A linked list stores elements in separate nodes. Each node contains data and a reference to another node.

<figure><img src=".gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>



**Python implementation :**&#x20;

```python
class Node:

    def __init__(self, data):
        self.data = data
        self.next = None


first = Node(10)
second = Node(20)
third = Node(30)

first.next = second
second.next = third

current = first

while current is not None:
    print(current.data)
    current = current.next
```

**Important** linked lists **concepts**

* Singly Linked List.
* Doubly Linked List
* Circular Linked List
* Doubly Circular Linked List.



**Stacks**

A stack follows **LIFO — Last In, First Out**.

The last element added is the first element removed.



<figure><img src=".gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>



**Python implementation**

```python
stack = []

stack.append(10)
stack.append(20)
stack.append(30)

print(stack)

removed = stack.pop()

print("Removed:", removed)
print("Stack:", stack)
```



**Important operations**

| Operation  | Purpose            | Complexity     |
| ---------- | ------------------ | -------------- |
| `push`     | Add element        | O(1) amortized |
| `pop`      | Remove top element | O(1)           |
| `peek`     | Read top element   | O(1)           |
| `is_empty` | Check empty stack  | O(1)           |

**Real-world applications:**

* Undo and redo
* Browser history navigation
* Function call stack
* Expression evaluation
* Parentheses matching



### **Queues**

A queue follows **FIFO — First In, First Out**.

The first element added is the first element removed.



<figure><img src=".gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>



```python
from collections import deque

queue = deque()

queue.append(10)
queue.append(20)
queue.append(30)

print(queue)

removed = queue.popleft()

print("Removed:", removed)
print("Queue:", queue)
```



For larger or performance-critical programs, `deque` (double-ended queue) from Python's built-in `collections` module is preferred. It is implemented as a doubly-linked list, guaranteeing fast O(1) time complexity for every push and pop.



from queue import LifoQueue

stack = LifoQueue()\
stack.put("A")\
stack.put("B")

print(stack.get()) # Output: 'B'



If multiple threads are adding and removing items from the stack at the same time, use `LifoQueue` from the `queue` module to prevent data corruption. It uses `.put()` to push and `.get()` to pop.&#x20;



**Important operations**

| Operation  | Purpose           | Complexity |
| ---------- | ----------------- | ---------- |
| `enqueue`  | Add at rear       | O(1)       |
| `dequeue`  | Remove from front | O(1)       |
| `peek`     | Read front        | O(1)       |
| `is_empty` | Check empty queue | O(1)       |

**Real-world applications:**

* Printer job management
* Customer service systems
* Task scheduling
* Network packet processing

### **Trees**

A tree organizes data hierarchically using nodes and connections.

<figure><img src=".gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>



Important terminology:

| Term   | Meaning                                     |
| ------ | ------------------------------------------- |
| Root   | Top node                                    |
| Parent | Node with children                          |
| Child  | Node connected below a parent               |
| Leaf   | Node without children                       |
| Edge   | Connection between nodes                    |
| Height | Longest downward path from a node to a leaf |



**Python implementation — Binary Tree**

```python
class Node:

    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None


root = Node("A")

root.left = Node("B")
root.right = Node("C")

root.left.left = Node("D")
root.left.right = Node("E")

print(root.data)
print(root.left.data)
print(root.right.data)
```



**Important tree concepts**

* Binary tree
* Binary Search Tree (BST)
* AVL tree
* Heap
* Tree traversal: preorder, inorder, postorder, level order

**Real-world applications:** File systems, database indexes, hierarchical menus and search systems.

### **Graphs**

A graph represents relationships between objects using vertices (nodes) and edges (connections).

<figure><img src=".gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

**Python implementation — Adjacency List**

```python
graph = {
    "A": ["B", "C"],
    "B": ["A", "D"],
    "C": ["A", "D"],
    "D": ["B", "C", "E"],
    "E": ["D"]
}

for node, neighbors in graph.items():
    print(node, "->", neighbors)
```



```
E -> ['D']
```



**Important graph concepts**

* Directed graph
* Undirected graph
* Weighted graph
* Unweighted graph
* Cyclic and acyclic graphs
* Breadth-First Search (BFS)
* Depth-First Search (DFS)
* Shortest-path algorithms
