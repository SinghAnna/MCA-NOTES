# MCA IAT – Data Structures
## Linked Lists, Memory Management in C, and Linked List Operations (Q1–Q14)

> **Exam-ready study notes**  
> Covers definitions, comparisons, advantages/disadvantages, algorithms, edge cases, and time complexity.  
> Algorithms use clear pseudocode; C examples are provided where they add value.

---

## Contents

1. [Array vs Linked List](#1-compare-array-and-linked-list)
2. [Memory Management Functions in C](#2-short-note-on-memory-management-functions-in-c)
3. [Linked List: Definition and Types](#3-define-linked-list-and-explain-its-types)
4. [Advantages of Circular Linked List](#4-advantages-of-circular-linked-list)
5. [Disadvantages of Circular Linked List](#5-disadvantages-of-circular-linked-list)
6. [Singly vs Doubly Linked List](#6-compare-singly-and-doubly-linked-list)
7. [Linear vs Circular Linked List](#7-compare-linear-and-circular-linked-list)
8. [Advantages of Linked List](#8-advantages-of-linked-list)
9. [Disadvantages of Linked List](#9-disadvantages-of-linked-list)
10. [Count Nodes in a Singly Linked List](#10-algorithm-to-count-nodes-in-a-singly-linked-list)
11. [Traverse a Singly Linked List](#11-algorithm-to-traverse-a-singly-linked-list)
12. [Insertion in a Singly Linked List](#12-algorithms-for-insertion-in-a-singly-linked-list)
13. [Deletion in a Singly Linked List](#13-algorithms-for-deletion-in-a-singly-linked-list)
14. [Search in a Singly Linked List](#14-algorithm-to-search-for-a-key-in-a-singly-linked-list)
15. [Quick Revision and Practice Questions](#15-quick-revision)

---

# 1. Compare Array and Linked List

An **array** stores elements in contiguous memory locations. A **linked list** stores elements in separate memory locations, where each node contains data and one or more links (pointers) to other nodes.

| Basis | Array | Linked List |
|---|---|---|
| Memory allocation | Usually contiguous | Nodes can be anywhere in memory |
| Size | Generally fixed after creation in basic arrays | Dynamic; grows or shrinks at runtime |
| Access | Direct/random access using index: `O(1)` | Sequential access: `O(n)` |
| Insertion at beginning | Usually `O(n)` because elements shift | `O(1)` when head pointer is available |
| Deletion at beginning | Usually `O(n)` because elements shift | `O(1)` |
| Insertion/deletion in middle | Requires shifting; typically `O(n)` | `O(n)` to reach position, then `O(1)` pointer changes |
| Memory overhead | No pointer field per element | Extra memory required for pointer(s) in every node |
| Cache performance | Usually better due to locality | Usually poorer due to non-contiguous nodes |
| Searching (unsorted) | `O(n)` | `O(n)` |
| Binary search | Possible on sorted array with `O(log n)` | Not efficient; accessing the middle is not `O(1)` |
| Implementation | Relatively simple | More complex due to pointer handling |
| Memory utilisation | May waste allocated capacity or require resizing | Allocates nodes as needed, but has pointer overhead |

### Important points

- Arrays are suitable when frequent index-based access is required.
- Linked lists are useful when the collection changes frequently through insertion and deletion.
- In a linked list, insertion after a node is `O(1)` **only when a pointer to that node is already available**. Finding that node may take `O(n)`.

### Example

Array:

```text
Index:  0   1   2   3
Value: 10  20  30  40
```

Singly linked list:

```text
HEAD
  |
  v
[10 | next] -> [20 | next] -> [30 | next] -> NULL
```

---

# 2. Short Note on Memory Management Functions in C

C provides dynamic memory management functions in the header file:

```c
#include <stdlib.h>
```

Dynamic memory is allocated at runtime, generally from the **heap**. The four commonly used functions are `malloc()`, `calloc()`, `realloc()`, and `free()`.

## 2.1 `malloc()`

- Stands for **memory allocation**.
- Allocates one block of the requested number of bytes.
- The allocated memory is **uninitialized**; its contents are indeterminate.
- Returns a pointer to the allocated block, or `NULL` if allocation fails.

**Syntax:**

```c
ptr = malloc(number_of_bytes);
```

**Example:**

```c
int *arr = malloc(5 * sizeof(int));

if (arr == NULL) {
    printf("Memory allocation failed\n");
    return 1;
}

/* Use arr here */

free(arr);
arr = NULL;
```

## 2.2 `calloc()`

- Stands for **contiguous allocation**.
- Allocates memory for a specified number of elements.
- The allocated bytes are initialized to all-bits-zero.
- Returns a pointer to the allocated block, or `NULL` if allocation fails.

**Syntax:**

```c
ptr = calloc(number_of_elements, size_of_each_element);
```

**Example:**

```c
int *arr = calloc(5, sizeof(int));

if (arr == NULL) {
    printf("Memory allocation failed\n");
    return 1;
}

/* The allocated int elements are zero-initialized on common C implementations;
   calloc guarantees all allocated bytes are zero. */

free(arr);
arr = NULL;
```

## 2.3 `realloc()`

- Changes the size of a previously dynamically allocated memory block.
- The block may be expanded or moved to a new location.
- Existing contents are preserved up to the smaller of the old and new sizes.
- If it fails for a non-zero requested size, it returns `NULL` and the original block remains allocated.

**Syntax:**

```c
new_ptr = realloc(old_ptr, new_size_in_bytes);
```

**Safe example:**

```c
int *arr = malloc(5 * sizeof(int));

if (arr == NULL) {
    printf("Memory allocation failed\n");
    return 1;
}

int *temp = realloc(arr, 10 * sizeof(int));

if (temp == NULL) {
    /* arr is still valid; do not lose its address */
    free(arr);
    return 1;
}

arr = temp;

/* Use the resized array */

free(arr);
arr = NULL;
```

> **Exam tip:** Do not directly write `arr = realloc(arr, new_size);` when you need to handle failure safely. If `realloc()` fails, direct assignment would lose the original pointer.

## 2.4 `free()`

- Releases dynamically allocated memory.
- The memory becomes available for future allocation.
- It does not automatically set the pointer to `NULL`.

**Syntax:**

```c
free(ptr);
```

**Example:**

```c
int *p = malloc(sizeof(int));

if (p != NULL) {
    *p = 100;
    free(p);
    p = NULL;
}
```

## Difference between `malloc()` and `calloc()`

| `malloc()` | `calloc()` |
|---|---|
| Takes one argument: total number of bytes | Takes two arguments: element count and size of each element |
| Memory is uninitialized | Allocated bytes are initialized to zero |
| `malloc(n * sizeof(int))` | `calloc(n, sizeof(int))` |

### Important precautions

1. Include `<stdlib.h>`.
2. Check allocation results against `NULL`.
3. Use `sizeof(*ptr)` where practical to reduce type-size mistakes.
4. Release dynamically allocated memory with `free()`.
5. Do not access memory after freeing it.
6. Do not free the same allocated block more than once.
7. Do not use `realloc()` on a pointer that was not returned by a compatible allocation function (or has already been freed).

---

# 3. Define Linked List and Explain Its Types

## Definition

A **linked list** is a linear, dynamic data structure made up of nodes. Each node stores data and one or more pointers (links) that connect it to other nodes.

In a singly linked list, a node contains:

1. **Data:** The value stored in the node.
2. **Next pointer:** Address of the next node.

The first node is accessed through a pointer called `HEAD`. The last node of a linear singly linked list points to `NULL`.

### C structure of a singly linked list node

```c
struct Node {
    int data;
    struct Node *next;
};
```

## Types of linked lists

### 1. Singly Linked List (SLL)

Each node contains data and a pointer to the next node. Traversal is possible only in the forward direction.

```text
HEAD
  |
  v
[10 | •] -> [20 | •] -> [30 | NULL]
```

### 2. Doubly Linked List (DLL)

Each node contains data, a pointer to the previous node, and a pointer to the next node. Traversal is possible in both directions.

```text
NULL <- [10] <-> [20] <-> [30] -> NULL
          HEAD
```

### 3. Circular Singly Linked List (CSLL)

Each node contains data and a next pointer. The last node points back to the first node instead of `NULL`.

```text
       +-----------------------------+
       |                             |
       v                             |
HEAD -> [10 | •] -> [20 | •] -> [30 | •]
```

### 4. Circular Doubly Linked List (CDLL)

Each node has previous and next pointers. The last node's next pointer points to the first node, and the first node's previous pointer points to the last node.

```text
       +----------------------------------+
       |                                  |
       v                                  |
     [10] <-> [20] <-> [30]
       ^                    |
       |____________________|
```

---

# 4. Advantages of Circular Linked List

A circular linked list is a linked list in which the last node points back to the first node. Therefore, there is no `NULL` link at the end of a non-empty circular list.

### Advantages

1. **Traversal can start at any node:** Since the list is circular, traversal can continue around the list.
2. **No `NULL` at the end:** The last node links to the first node.
3. **Useful for round-robin scheduling:** Processes or users can be handled repeatedly in a cyclic order.
4. **Efficient repeated cycling:** After reaching the last node, traversal naturally returns to the first node.
5. **Queue implementation:** A circular linked list with a tail pointer can support efficient insertion at the end and deletion at the beginning.
6. **Useful in cyclic applications:** Examples include multiplayer turn systems, circular playlists, and token-passing systems.

### Example

In round-robin CPU scheduling, each process gets a time slice. After the last process, the scheduler returns to the first process.

---

# 5. Disadvantages of Circular Linked List

1. **More complex traversal:** There is no `NULL` at the end to indicate termination.
2. **Risk of infinite loops:** A wrong stopping condition may cause traversal to continue forever.
3. **Careful pointer updates required:** Insertion and deletion need correct handling of links, especially when the list has one node.
4. **Debugging is harder:** A pointer mistake can create an unintended cycle or break the intended cycle.
5. **No direct/random access:** A node must generally be reached by sequential traversal.
6. **Implementation is comparatively complex:** Special cases such as an empty list and a single-node list must be handled.

### Important traversal condition

For a circular singly linked list, traversal commonly uses:

```c
if (head != NULL) {
    struct Node *temp = head;

    do {
        printf("%d ", temp->data);
        temp = temp->next;
    } while (temp != head);
}
```

A `do-while` loop is useful because the first node must be processed before checking whether traversal has returned to `head`.

---

# 6. Compare Singly and Doubly Linked List

| Basis | Singly Linked List | Doubly Linked List |
|---|---|---|
| Node fields | Data and `next` pointer | Data, `prev` pointer, and `next` pointer |
| Traversal | Forward only | Forward and backward |
| Memory | Less memory per node | More memory per node because of an extra pointer |
| Insertion before a known node | Usually requires finding its previous node | Can be done directly if the node pointer is known |
| Deletion of a known node | Usually requires access to its previous node (except head) | Can be performed using `prev` and `next` links |
| Implementation | Simpler | More complex |
| Pointer updates | Fewer | More |
| Reverse traversal | Not directly possible | Directly possible |

### Diagrams

**Singly linked list:**

```text
HEAD -> [10 | next] -> [20 | next] -> [30 | NULL]
```

**Doubly linked list:**

```text
NULL <- [prev | 10 | next] <-> [prev | 20 | next] <-> [prev | 30 | next] -> NULL
```

### Conclusion

A singly linked list is memory-efficient and simpler. A doubly linked list requires extra memory but supports traversal in both directions and makes some insertion and deletion operations easier.

---

# 7. Compare Linear (Singly) and Circular Linked List

| Basis | Linear Singly Linked List | Circular Singly Linked List |
|---|---|---|
| Last node | Its `next` is `NULL` | Its `next` points to the first node |
| Structure | Has a beginning and an end | Forms a cycle |
| Traversal termination | Stops when pointer becomes `NULL` | Stops when pointer returns to the starting node |
| Traversal | Normally begins at the head | Can begin at any node if a starting node is known |
| Risk | Easier to detect the end | Incorrect stopping condition can cause an infinite loop |
| Implementation | Comparatively simple | Comparatively complex |
| Applications | General-purpose lists | Round-robin scheduling and cyclic processing |

### Diagrams

**Linear singly linked list:**

```text
HEAD -> [10] -> [20] -> [30] -> NULL
```

**Circular singly linked list:**

```text
       +-------------------------+
       |                         |
       v                         |
HEAD -> [10] -> [20] -> [30] ----+
```

---

# 8. Advantages of Linked List

1. **Dynamic size:** A linked list can grow or shrink during program execution.
2. **Efficient insertion at the beginning:** A node can be inserted at the beginning in `O(1)` time when the head pointer is available.
3. **Efficient deletion at the beginning:** The first node can be removed in `O(1)` time.
4. **No contiguous memory requirement:** Nodes can be stored at different memory locations.
5. **Flexible memory allocation:** Memory is allocated node by node as required.
6. **Useful for implementing other data structures:** Linked lists can be used to implement stacks, queues, and graph adjacency lists.
7. **Convenient structural changes:** Insertion and deletion can be performed by changing links rather than shifting all subsequent elements.

---

# 9. Disadvantages of Linked List

1. **Extra memory:** Each node requires memory for one or more pointer fields.
2. **No random access:** An element cannot be accessed directly by index.
3. **Sequential searching:** Searching generally takes `O(n)` time.
4. **Pointer complexity:** Incorrect pointer operations can cause memory leaks, invalid memory access, or broken links.
5. **Poor cache locality:** Nodes may be scattered throughout memory, reducing cache efficiency.
6. **Reverse traversal limitation:** A singly linked list cannot be traversed backward directly.
7. **Dynamic allocation overhead:** Creating and freeing nodes requires memory-management operations.

---

# 10. Algorithm to Count the Number of Nodes in a Singly Linked List

### Logic

Start from `HEAD` and visit every node. Increase a counter by one for each visited node. Stop when the pointer becomes `NULL`.

### Algorithm: `COUNT_NODES(HEAD)`

```text
1. START
2. Set COUNT = 0
3. Set TEMP = HEAD
4. WHILE TEMP != NULL, repeat steps 5 and 6
5.     COUNT = COUNT + 1
6.     TEMP = TEMP->NEXT
7. Return COUNT
8. STOP
```

### Example

```text
HEAD -> 10 -> 20 -> 30 -> NULL
```

| Visited node | COUNT |
|---|---:|
| 10 | 1 |
| 20 | 2 |
| 30 | 3 |
| NULL reached | Stop |

**Output:** `3`

### Complexity

- **Time:** `O(n)` because every node is visited once.
- **Auxiliary space:** `O(1)` because only a counter and a temporary pointer are used.

---

# 11. Algorithm to Traverse a Singly Linked List

### Definition

Traversal means visiting each node of a linked list exactly once to read, print, or process its data.

### Algorithm: `TRAVERSE(HEAD)`

```text
1. START
2. If HEAD == NULL, then
       Print "List is empty"
       Return
3. Set TEMP = HEAD
4. WHILE TEMP != NULL, repeat steps 5 and 6
5.     Print TEMP->DATA
6.     TEMP = TEMP->NEXT
7. STOP
```

### Example

Input list:

```text
HEAD -> 5 -> 15 -> 25 -> NULL
```

Output:

```text
5 15 25
```

### Complexity

- **Time:** `O(n)`.
- **Auxiliary space:** `O(1)`.

> **Remember:** In a linear singly linked list, traversal ends when `TEMP == NULL`.

---

# 12. Algorithms for Insertion in a Singly Linked List

Insertion means adding a new node to a linked list. A node contains a data field and a `next` pointer.

### Node structure in C

```c
struct Node {
    int data;
    struct Node *next;
};
```

## 12(a). Insert a Node at the Beginning

### Logic

1. Create a new node.
2. Store the value in the new node.
3. Make the new node point to the current head.
4. Update `HEAD` to the new node.

### Algorithm: `INSERT_BEGIN(HEAD, ITEM)`

```text
1. START
2. Create a new node NEW
3. If NEW == NULL, report "Memory allocation failed" and return
4. Set NEW->DATA = ITEM
5. Set NEW->NEXT = HEAD
6. Set HEAD = NEW
7. Return HEAD
8. STOP
```

### Example

Before:

```text
HEAD -> 20 -> 30 -> NULL
```

Insert `10`:

```text
HEAD -> 10 -> 20 -> 30 -> NULL
```

**Time complexity:** `O(1)`  
**Auxiliary space:** `O(1)` (excluding the newly allocated node).

## 12(b). Insert a Node at the End

### Logic

1. Create a new node and store the value.
2. Set its `next` pointer to `NULL`.
3. If the list is empty, make the new node the head.
4. Otherwise, traverse to the last node.
5. Link the last node to the new node.

### Algorithm: `INSERT_END(HEAD, ITEM)`

```text
1. START
2. Create a new node NEW
3. If NEW == NULL, report "Memory allocation failed" and return
4. Set NEW->DATA = ITEM
5. Set NEW->NEXT = NULL
6. If HEAD == NULL, then
       Set HEAD = NEW
       Return HEAD
7. Set TEMP = HEAD
8. WHILE TEMP->NEXT != NULL
       TEMP = TEMP->NEXT
9. Set TEMP->NEXT = NEW
10. Return HEAD
11. STOP
```

### Example

Before:

```text
HEAD -> 10 -> 20 -> NULL
```

Insert `30`:

```text
HEAD -> 10 -> 20 -> 30 -> NULL
```

**Time complexity:** `O(n)` without a tail pointer; `O(1)` if a tail pointer is maintained.  
**Auxiliary space:** `O(1)` (excluding the new node).

## 12(c). Insert a Node After a Specific Node

Assume the key value identifies the node **after which** the new node should be inserted. If the key is not found, the list remains unchanged.

### Logic

1. Check whether the list is empty.
2. Search for the node containing the key.
3. If it is not found, report that the key does not exist.
4. Create a new node.
5. Make the new node point to the key node's next node.
6. Make the key node point to the new node.

### Algorithm: `INSERT_AFTER_KEY(HEAD, KEY, ITEM)`

```text
1. START
2. If HEAD == NULL, print "List is empty" and return HEAD
3. Set TEMP = HEAD
4. WHILE TEMP != NULL AND TEMP->DATA != KEY
       TEMP = TEMP->NEXT
5. If TEMP == NULL, print "Key not found" and return HEAD
6. Create a new node NEW
7. If NEW == NULL, report "Memory allocation failed" and return HEAD
8. Set NEW->DATA = ITEM
9. Set NEW->NEXT = TEMP->NEXT
10. Set TEMP->NEXT = NEW
11. Return HEAD
12. STOP
```

### Example

Before:

```text
10 -> 20 -> 40 -> NULL
```

Insert `30` after key `20`:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

**Time complexity:** `O(n)` to search for the key; pointer insertion itself is `O(1)`.  
**Auxiliary space:** `O(1)` (excluding the new node).

---

# 13. Algorithms for Deletion in a Singly Linked List

Deletion means removing a node from the linked list and releasing its dynamically allocated memory.

> In C, after unlinking a node, use `free()` to release its memory. Always handle an empty list and a missing key.

## 13(a). Delete a Node from the Beginning

### Logic

1. If the list is empty, deletion is not possible.
2. Store the current head in a temporary pointer.
3. Move `HEAD` to the second node.
4. Free the old first node.

### Algorithm: `DELETE_BEGIN(HEAD)`

```text
1. START
2. If HEAD == NULL, print "List is empty" and return HEAD
3. Set TEMP = HEAD
4. Set HEAD = HEAD->NEXT
5. Free TEMP
6. Return HEAD
7. STOP
```

### Example

Before:

```text
HEAD -> 10 -> 20 -> 30 -> NULL
```

After deleting the first node:

```text
HEAD -> 20 -> 30 -> NULL
```

**Time complexity:** `O(1)`  
**Auxiliary space:** `O(1)`.

## 13(b). Delete a Node from the End

### Logic

1. If the list is empty, report underflow/empty list.
2. If there is only one node, free it and set `HEAD = NULL`.
3. Otherwise, traverse while keeping track of the previous node.
4. Stop at the last node.
5. Set the second-last node's `next` to `NULL`.
6. Free the last node.

### Algorithm: `DELETE_END(HEAD)`

```text
1. START
2. If HEAD == NULL, print "List is empty" and return HEAD
3. If HEAD->NEXT == NULL, then
       Free HEAD
       Set HEAD = NULL
       Return HEAD
4. Set PREV = NULL
5. Set TEMP = HEAD
6. WHILE TEMP->NEXT != NULL
       PREV = TEMP
       TEMP = TEMP->NEXT
7. Set PREV->NEXT = NULL
8. Free TEMP
9. Return HEAD
10. STOP
```

### Example

Before:

```text
HEAD -> 10 -> 20 -> 30 -> NULL
```

After deleting the last node:

```text
HEAD -> 10 -> 20 -> NULL
```

**Time complexity:** `O(n)`  
**Auxiliary space:** `O(1)`.

## 13(c). Delete a Node Containing a Specific Key Element

Assume the first node whose data equals `KEY` must be deleted.

### Logic

1. Check whether the list is empty.
2. If the head contains the key, delete the head node.
3. Otherwise, search for the key while keeping the previous node.
4. If the key is not found, report it.
5. Link the previous node to the node after the target.
6. Free the target node.

### Algorithm: `DELETE_KEY(HEAD, KEY)`

```text
1. START
2. If HEAD == NULL, print "List is empty" and return HEAD
3. If HEAD->DATA == KEY, then
       TEMP = HEAD
       HEAD = HEAD->NEXT
       Free TEMP
       Return HEAD
4. Set PREV = HEAD
5. Set TEMP = HEAD->NEXT
6. WHILE TEMP != NULL AND TEMP->DATA != KEY
       PREV = TEMP
       TEMP = TEMP->NEXT
7. If TEMP == NULL, print "Key not found" and return HEAD
8. Set PREV->NEXT = TEMP->NEXT
9. Free TEMP
10. Return HEAD
11. STOP
```

### Example

Before:

```text
HEAD -> 10 -> 20 -> 30 -> 40 -> NULL
```

Delete key `30`:

```text
HEAD -> 10 -> 20 -> 40 -> NULL
```

**Time complexity:** `O(n)`  
**Auxiliary space:** `O(1)`.

---

# 14. Algorithm to Search for a Key in a Singly Linked List

### Definition

Searching is the process of checking whether a given value (key) exists in a linked list. In a singly linked list, nodes are checked one by one from the head.

### Algorithm: `SEARCH(HEAD, KEY)`

```text
1. START
2. Set TEMP = HEAD
3. Set POSITION = 1
4. WHILE TEMP != NULL
       If TEMP->DATA == KEY, then
           Print "Key found at position", POSITION
           Return POSITION
       TEMP = TEMP->NEXT
       POSITION = POSITION + 1
5. Print "Key not found"
6. Return -1
7. STOP
```

### Example

List:

```text
HEAD -> 10 -> 20 -> 30 -> 40 -> NULL
```

Search key `30`.

| Step | Current node | Comparison |
|---|---:|---|
| 1 | 10 | 10 != 30 |
| 2 | 20 | 20 != 30 |
| 3 | 30 | 30 == 30; found |

**Output:** Key found at position `3` (using 1-based positions).

### Complexity

- **Best case:** `O(1)` when the key is in the first node.
- **Average case:** `O(n)`.
- **Worst case:** `O(n)` when the key is at the end or absent.
- **Auxiliary space:** `O(1)`.

---

# 15. Quick Revision

## 15.1 Important time complexities

Assume a singly linked list with only a head pointer, unless otherwise stated.

| Operation | Time Complexity | Reason |
|---|---:|---|
| Count nodes | `O(n)` | Visit every node |
| Traverse | `O(n)` | Visit every node |
| Search by key | `O(n)` | Sequential search |
| Insert at beginning | `O(1)` | Change head and one link |
| Insert at end | `O(n)` | Find last node |
| Insert after a known node pointer | `O(1)` | Change two links |
| Insert after a key | `O(n)` | Search for key first |
| Delete from beginning | `O(1)` | Move head |
| Delete from end | `O(n)` | Find second-last node |
| Delete by key | `O(n)` | Search for node and predecessor |

## 15.2 Important definitions for short answers

- **Node:** Basic unit of a linked list containing data and link(s).
- **Head:** Pointer to the first node.
- **Tail:** Last node of a linked list.
- **NULL:** A null pointer value used to indicate that a pointer does not point to another node; in a linear singly linked list, the last node's `next` is `NULL`.
- **Traversal:** Visiting nodes one by one.
- **Insertion:** Adding a new node.
- **Deletion:** Removing a node and releasing its allocated memory.
- **Searching:** Finding a node containing a required key.

## 15.3 Common exam mistakes to avoid

1. Do not forget to update `HEAD` when inserting or deleting the first node.
2. In insertion at the end, set `NEW->NEXT = NULL`.
3. In insertion after a node, first set `NEW->NEXT = TEMP->NEXT`, then set `TEMP->NEXT = NEW`.
4. In deletion, save the node address before changing links, then call `free()` on the removed node.
5. In deletion at the end, handle the one-node list separately.
6. Always check whether the list is empty before dereferencing `HEAD`.
7. A singly linked list supports forward traversal only.
8. A circular linked list does not end with a `NULL` next pointer.
9. In C, `malloc()` returns uninitialized memory, while `calloc()` initializes allocated bytes to zero.
10. `free()` releases memory but does not automatically make the pointer `NULL`.

## 15.4 Practice questions

### 2-mark questions
1. Define a linked list.
2. What is a node?
3. What is the role of the head pointer?
4. Name the four common types of linked lists.
5. What is the difference between `malloc()` and `calloc()`?
6. What is the purpose of `free()`?

### 5-mark questions
1. Compare arrays and linked lists.
2. Explain the advantages and disadvantages of a circular linked list.
3. Compare singly and doubly linked lists.
4. Explain dynamic memory allocation functions in C with examples.
5. Write an algorithm to count and traverse nodes in a singly linked list.

### 10-mark questions
1. Explain linked lists and their types with diagrams.
2. Write algorithms for insertion at the beginning, end, and after a specific node in a singly linked list.
3. Write algorithms for deletion from the beginning, end, and by a specific key in a singly linked list.
4. Explain searching in a singly linked list with an algorithm and complexity analysis.

---

## Final Exam Tip

For an algorithm question, write your answer in this order:

1. **Aim/definition** – one or two lines.
2. **Algorithm** – numbered steps with clear conditions.
3. **Example/diagram** – show the list before and after the operation.
4. **Complexity** – mention time and auxiliary space.

For pointer-based operations, draw the links before and after changing them. This makes insertion and deletion much easier to explain and helps avoid pointer-update mistakes.
