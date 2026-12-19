# MCA IAT -- Data Structures

## Module I: Fundamentals, Searching and Sorting (Q1--Q10)

> **Purpose:** Exam-ready notes for MCA students. These notes combine
> conceptual explanations, algorithms, dry runs, C programs, complexity
> analysis and likely exam points.

------------------------------------------------------------------------

## Contents

1.  [Q1. Data Structure: Definition and
    Classification](#q1-data-structure-definition-and-classification)
2.  [Q2. Operations on Data
    Structures](#q2-operations-on-data-structures)
3.  [Q3. Searching: Meaning and
    Techniques](#q3-searching-meaning-and-techniques)
4.  [Q4. Linear Search Algorithm](#q4-linear-search-algorithm)
5.  [Q5. Binary Search Algorithm and
    Trace](#q5-binary-search-algorithm-and-trace)
6.  [Q6. C Program: Linear Search](#q6-c-program-linear-search)
7.  [Q7. C Program: Binary Search](#q7-c-program-binary-search)
8.  [Q8. Linear Search vs Binary
    Search](#q8-linear-search-vs-binary-search)
9.  [Q9. Sorting: Definition and
    Techniques](#q9-sorting-definition-and-techniques)
10. [Q10. Bubble Sort with Complete
    Trace](#q10-bubble-sort-with-complete-trace)
11. [Quick Complexity Reference](#quick-complexity-reference)
12. [Important Exam Questions](#important-exam-questions)

------------------------------------------------------------------------

# Q1. Data Structure: Definition and Classification

## 1.1 Definition

A **data structure** is a systematic way of organizing, storing and
managing data in computer memory so that data can be accessed,
processed, inserted, deleted and updated efficiently.

A data structure determines how data items are related and what
operations can be performed on them.

**Example:** An array stores elements in contiguous memory locations and
allows direct access using an index.

> A useful way to remember the relationship is: **Data Structures +
> Algorithms = Efficient Programs.**

## 1.2 Why are data structures required?

Data structures are used to:

-   Organize large amounts of data.
-   Make searching and sorting more efficient.
-   Reduce unnecessary memory usage.
-   Make insertion, deletion and updating easier.
-   Represent relationships between data items.
-   Design efficient software applications.

**Real-world examples**

  Application         Data structure commonly used   Purpose
  ------------------- ------------------------------ --------------------------------------------
  Student marks       Array                          Store marks in indexed positions
  Browser history     Stack                          Move backward through visited pages
  Printer jobs        Queue                          Process jobs in arrival order
  File system         Tree                           Represent folders and files hierarchically
  Social network      Graph                          Represent users and their connections
  Dictionary lookup   Hash table                     Find values using keys

## 1.3 Classification of data structures

Data structures are broadly classified into **primitive** and
**non-primitive** structures.

``` text
                         DATA STRUCTURES
                         /             \
                  Primitive          Non-Primitive
                                      /          \
                                   Linear      Non-Linear
                                  /      \       /     \
                              Array   Linked   Tree   Graph
                                      List
                                      Stack
                                      Queue
```

### A. Primitive data structures

Primitive data structures are the basic data types directly supported by
a programming language.

Examples:

-   `int` -- stores integers.
-   `char` -- stores a character.
-   `float` -- stores single-precision decimal values.
-   `double` -- stores double-precision decimal values.
-   `pointer` -- stores a memory address in languages such as C.

### B. Non-primitive data structures

Non-primitive data structures are built using primitive data types and
can store collections of values or represent relationships.

They are divided into two main categories.

#### i. Linear data structures

In a linear data structure, elements are arranged in a sequence. Except
for the first and last elements, each element generally has a
predecessor and a successor.

Examples:

-   **Array:** Elements are stored in contiguous memory locations.
-   **Linked list:** Elements are stored in nodes connected using links.
-   **Stack:** Follows LIFO (Last In, First Out).
-   **Queue:** Follows FIFO (First In, First Out).

#### ii. Non-linear data structures

In a non-linear data structure, elements are not arranged in one simple
sequential order. One element may be connected to multiple other
elements.

Examples:

-   **Tree:** Represents hierarchical relationships, such as an
    organization chart.
-   **Graph:** Represents network relationships, such as roads or social
    connections.

### C. Static and dynamic data structures

This classification describes how the size or storage of a structure is
managed.

  -----------------------------------------------------------------------
  Static data structure               Dynamic data structure
  ----------------------------------- -----------------------------------
  Size is generally fixed when the    Size can grow or shrink during
  structure is created.               program execution.

  May use a fixed-size memory block.  Memory can be allocated or released
                                      at runtime.

  Example: fixed-size array in C.     Example: linked list.
  -----------------------------------------------------------------------

**Important clarification:** Stack and queue are abstract data types
(ADTs), not inherently static or dynamic. They can be implemented using
either arrays or linked lists. Similarly, dynamic arrays can resize at
runtime.

## 1.4 Advantages of data structures

1.  Efficient data organization.
2.  Faster data retrieval when the appropriate structure is selected.
3.  Better memory management.
4.  Easier implementation of complex applications.
5.  Reusability of common operations and algorithms.

## 1.5 Conclusion for an exam answer

A data structure is an essential concept in computer science because it
determines how data is stored and manipulated. Selecting a suitable data
structure improves program efficiency in terms of execution time and
memory usage.

------------------------------------------------------------------------

# Q2. Operations on Data Structures

A data structure supports different operations to store, access and
modify data.

## 2.1 Fundamental operations

### 1. Traversing

Traversing means visiting each element of a data structure, usually
once, to process or display it.

**Example:** For an array `[10, 20, 30, 40]`, traversal prints all four
elements.

Typical time complexity for an array: **O(n)**.

### 2. Searching

Searching means finding whether a particular element (called the
**key**) exists in a data structure and, if it does, identifying its
location.

Example: Searching for `30` in `[10, 20, 30, 40]`.

Common techniques: Linear Search and Binary Search.

### 3. Insertion

Insertion means adding a new element to a data structure.

Example: Inserting `25` into `[10, 20, 30]` at index 2 gives
`[10, 20, 25, 30]`.

In an array, elements may need to be shifted to make space.

### 4. Deletion

Deletion means removing an existing element.

Example: Deleting `20` from `[10, 20, 30]` gives `[10, 30]`.

In an array, later elements may need to be shifted left.

### 5. Sorting

Sorting means arranging data in a particular order, generally ascending
or descending.

Example: `[45, 12, 78, 3]` becomes `[3, 12, 45, 78]` in ascending order.

### 6. Merging

Merging means combining two data collections into one. In the common
merge operation used by Merge Sort, two already sorted arrays are
combined into one sorted array.

Example:

-   A = `[10, 30, 50]`
-   B = `[20, 40, 60]`
-   Result = `[10, 20, 30, 40, 50, 60]`

### 7. Updating

Updating means changing the value of an existing element.

Example: Updating the element at index 1 in `[10, 20, 30]` to `25` gives
`[10, 25, 30]`.

## 2.2 Operations specific to common data structures

  -----------------------------------------------------------------------
  Data structure          Operation               Meaning
  ----------------------- ----------------------- -----------------------
  Stack                   `push()`                Insert an element at
                                                  the top

  Stack                   `pop()`                 Remove the top element

  Stack                   `peek()` / `top()`      Read the top element
                                                  without removing it

  Queue                   `enqueue()`             Insert an element at
                                                  the rear

  Queue                   `dequeue()`             Remove an element from
                                                  the front

  Queue                   `front()`               Read the front element

  Tree                    Inorder                 Visit left subtree,
                                                  root, right subtree

  Tree                    Preorder                Visit root, left
                                                  subtree, right subtree

  Tree                    Postorder               Visit left subtree,
                                                  right subtree, root
  -----------------------------------------------------------------------

## 2.3 Overflow and underflow

-   **Overflow:** An insertion is attempted when a fixed-capacity
    structure is full.
-   **Underflow:** A deletion or removal is attempted when the structure
    is empty.

These terms are commonly used when discussing array-based stacks and
queues.

## 2.4 Exam summary

The fundamental operations of a data structure are traversing,
searching, insertion, deletion, sorting, merging and updating. The time
required for each operation depends on the selected data structure and
its implementation.

------------------------------------------------------------------------

# Q3. Searching: Meaning and Techniques

## 3.1 Definition

**Searching** is the process of locating a required element, called the
**key**, in a collection of data.

-   **Successful search:** The key is found.
-   **Unsuccessful search:** The key is not found.

Example: In `[14, 20, 45, 56, 69]`, searching for `45` is successful,
while searching for `90` is unsuccessful.

## 3.2 Searching techniques

### 1. Linear Search

Linear Search checks elements one by one from the beginning until the
key is found or the collection ends.

-   Does not require sorted data.
-   Simple to implement.
-   Suitable for small or unsorted collections.
-   Worst-case time complexity: **O(n)**.

### 2. Binary Search

Binary Search repeatedly divides a **sorted** search range into two
halves.

-   Requires sorted data.
-   Compares the key with the middle element.
-   Discards the half that cannot contain the key.
-   Worst-case time complexity: **O(log n)**.

### 3. Jump Search

Jump Search works on sorted data. It jumps ahead by a fixed block size,
commonly around `√n`, until it reaches a block that may contain the key.
It then performs a linear search within that block.

-   Requires sorted data.
-   Worst-case time complexity: **O(√n)**.

### 4. Interpolation Search

Interpolation Search estimates the likely position of a key based on its
value relative to the first and last values.

For sorted, uniformly distributed data, its average time complexity can
be **O(log log n)**. Its worst-case time complexity is **O(n)**.

### 5. Hashing

Hashing uses a hash function to convert a key into an index or bucket
location in a hash table.

-   Average search time: **O(1)** under suitable assumptions.
-   Worst-case search time: **O(n)**, for example when many keys
    collide.
-   Does not require the keys to be sorted.

## 3.3 Comparison of searching techniques

  ------------------------------------------------------------------------
  Technique              Sorted data       Average time    Worst-case time
                           required?          (typical) 
  --------------- ------------------ ------------------ ------------------
  Linear Search                   No               O(n)               O(n)

  Binary Search                  Yes           O(log n)           O(log n)

  Jump Search                    Yes              O(√n)              O(√n)

  Interpolation                  Yes   O(log log n) for               O(n)
  Search                                      uniformly 
                                       distributed data 

  Hashing                         No        O(1), under               O(n)
                                               suitable 
                                            assumptions 
  ------------------------------------------------------------------------

**Note:** Searching performance also depends on the data structure.
Binary Search is especially suitable for arrays because arrays support
constant-time indexed access. A standard linked list does not provide
efficient random access.

------------------------------------------------------------------------

# Q4. Linear Search Algorithm

## 4.1 Definition

Linear Search is a searching technique that compares the required key
with each element sequentially until the key is found or all elements
have been checked.

It is also called **Sequential Search**.

## 4.2 Working

Suppose:

``` text
Array = [14, 20, 45, 56, 69, 77, 90]
KEY = 77
```

The algorithm checks:

1.  Compare `77` with `14` -- not equal.
2.  Compare `77` with `20` -- not equal.
3.  Compare `77` with `45` -- not equal.
4.  Compare `77` with `56` -- not equal.
5.  Compare `77` with `69` -- not equal.
6.  Compare `77` with `77` -- key found.

The key is found at index `5`, which is position `6` when counting from
1.

## 4.3 Algorithm / pseudocode

``` text
Algorithm LinearSearch(A, N, KEY)

1. Set i = 0.
2. Repeat while i < N:
      a. If A[i] == KEY:
             Print "Element found at position", i + 1
             Stop.
      b. Set i = i + 1.
3. Print "Element not found".
4. Stop.
```

## 4.4 Dry run

Array: `[14, 20, 45, 56, 69, 77, 90]`\
Key: `77`

    Iteration   Index `i`   `A[i]` Comparison   Result
  ----------- ----------- -------- ------------ --------------
            1           0       14 14 == 77?    No
            2           1       20 20 == 77?    No
            3           2       45 45 == 77?    No
            4           3       56 56 == 77?    No
            5           4       69 69 == 77?    No
            6           5       77 77 == 77?    Yes -- found

**Output:** Element found at position 6.

## 4.5 Complexity analysis

  Case      Situation                                        Time complexity
  --------- ---------------------------------------------- -----------------
  Best      Key is the first element                                    O(1)
  Average   Key is typically somewhere in the collection                O(n)
  Worst     Key is last or absent                                       O(n)

-   **Auxiliary space:** O(1).
-   Linear Search does not require sorted input.

## 4.6 Advantages

-   Very simple to understand and implement.
-   Works on sorted and unsorted data.
-   Does not require extra memory.
-   Suitable for small collections.

## 4.7 Disadvantages

-   Slow for large collections.
-   May require checking every element.
-   Less efficient than Binary Search on a sorted array.

------------------------------------------------------------------------

# Q5. Binary Search Algorithm and Trace

## 5.1 Definition

Binary Search is an efficient searching technique that repeatedly
divides a sorted search range into two halves.

At each iteration, it compares the key with the middle element:

1.  If the middle element equals the key, the search is successful.
2.  If the key is smaller, search the left half.
3.  If the key is larger, search the right half.

This is an example of the **divide-and-conquer** technique.

> **Important:** Binary Search requires the data to be sorted.

## 5.2 Variables used

-   `low`: Index of the first element in the current search range.
-   `high`: Index of the last element in the current search range.
-   `mid`: Index of the middle element.
-   `key`: Element to be searched.

The middle index is calculated safely as:

``` c
mid = low + (high - low) / 2;
```

This avoids the potential integer overflow of `(low + high) / 2` for
very large indices.

## 5.3 Algorithm / pseudocode

``` text
Algorithm BinarySearch(A, N, KEY)

1. Set low = 0 and high = N - 1.
2. Repeat while low <= high:
      a. Calculate mid = low + (high - low) / 2.
      b. If A[mid] == KEY:
             Print "Element found at position", mid + 1.
             Stop.
      c. If KEY < A[mid]:
             Set high = mid - 1.
         Else:
             Set low = mid + 1.
3. Print "Element not found".
4. Stop.
```

## 5.4 Trace: Search for KEY = 20

Sorted array:

``` text
Index:  0   1   2   3   4   5   6
Array: 14  20  45  56  69  77  90
```

Initial values: `low = 0`, `high = 6`.

    Iteration   low   high   mid   A\[mid\] Decision
  ----------- ----- ------ ----- ---------- -------------------------
            1     0      6     3         56 20 \< 56, so `high = 2`
            2     0      2     1         20 Key found

**Result:** Key `20` is found at index `1`, or position `2`, after 2
comparisons.

## 5.5 What happens when the key is absent?

Suppose the key is `25`.

-   First middle value is `56`; search the left half.
-   Next middle value is `20`; search the right part of the remaining
    range.
-   The search range becomes empty (`low > high`).
-   The algorithm reports that the key is not found.

## 5.6 Complexity analysis

  Case        Time complexity
  --------- -----------------
  Best                   O(1)
  Average            O(log n)
  Worst              O(log n)

-   **Iterative auxiliary space:** O(1).
-   **Recursive auxiliary space:** O(log n), due to the recursion call
    stack.

## 5.7 Advantages

-   Very efficient for large sorted arrays.
-   Eliminates half of the remaining search range in every iteration.
-   Iterative implementation uses constant auxiliary space.

## 5.8 Disadvantages

-   Data must be sorted before searching.
-   Maintaining sorted order can make insertion and deletion costly in
    arrays.
-   Not efficient on a standard linked list because accessing the middle
    element is not constant time.

------------------------------------------------------------------------

# Q6. C Program: Linear Search

## 6.1 Program

``` c
#include <stdio.h>

int main() {
    int a[100], n, key, i;
    int found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Invalid array size. Enter a size from 1 to 100.\\n");
        return 1;
    }

    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    printf("Enter key to search: ");
    scanf("%d", &key);

    for (i = 0; i < n; i++) {
        if (a[i] == key) {
            printf("Key %d found at position %d (index %d).\\n",
                   key, i + 1, i);
            found = 1;
            break;
        }
    }

    if (found == 0) {
        printf("Key %d not found.\\n", key);
    }

    return 0;
}
```

## 6.2 Explanation of important statements

  Statement            Explanation
  -------------------- --------------------------------------------------------
  `int a[100]`         Declares an integer array with capacity 100
  `scanf("%d", &n)`    Reads the number of elements
  `a[i]`               Accesses the element at index `i`
  `found = 0`          Initially assumes the key has not been found
  `if (a[i] == key)`   Compares the current element with the key
  `found = 1`          Records that the key has been found
  `break`              Terminates the loop after finding the first occurrence
  `i + 1`              Converts zero-based index into one-based position

## 6.3 Sample input

``` text
Enter number of elements: 7
Enter 7 elements: 14 20 45 56 69 77 90
Enter key to search: 77
```

## 6.4 Sample output

``` text
Key 77 found at position 6 (index 5).
```

## 6.5 Complexity

-   Time: Best O(1), average O(n), worst O(n).
-   Auxiliary space: O(1), excluding the input array.

------------------------------------------------------------------------

# Q7. C Program: Binary Search

## 7.1 Program

``` c
#include <stdio.h>

int main() {
    int a[100], n, key;
    int low, high, mid;
    int i, found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Invalid array size. Enter a size from 1 to 100.\\n");
        return 1;
    }

    printf("Enter %d elements in ascending order: ", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    printf("Enter key to search: ");
    scanf("%d", &key);

    low = 0;
    high = n - 1;

    while (low <= high) {
        mid = low + (high - low) / 2;

        if (a[mid] == key) {
            printf("Key %d found at position %d (index %d).\\n",
                   key, mid + 1, mid);
            found = 1;
            break;
        }
        else if (key < a[mid]) {
            high = mid - 1;
        }
        else {
            low = mid + 1;
        }
    }

    if (found == 0) {
        printf("Key %d not found.\\n", key);
    }

    return 0;
}
```

## 7.2 Explanation of important variables

  Variable   Meaning
  ---------- --------------------------------------------
  `low`      Starting index of the current search range
  `high`     Ending index of the current search range
  `mid`      Middle index of the current search range
  `key`      Value to be searched
  `found`    Indicates whether the key was found

## 7.3 Understanding the conditions

``` c
while (low <= high)
```

Continue searching while at least one element remains in the current
range.

``` c
mid = low + (high - low) / 2;
```

Calculate the middle index.

``` c
if (a[mid] == key)
```

If the middle element is the key, the search is successful.

``` c
else if (key < a[mid])
    high = mid - 1;
```

If the key is smaller, discard the middle element and the right half.

``` c
else
    low = mid + 1;
```

If the key is larger, discard the middle element and the left half.

## 7.4 Sample input

``` text
Enter number of elements: 7
Enter 7 elements in ascending order: 14 20 45 56 69 77 90
Enter key to search: 20
```

## 7.5 Sample output

``` text
Key 20 found at position 2 (index 1).
```

## 7.6 Important exam point

The input must be sorted in ascending order for this implementation. If
the input is not sorted, the program may produce an incorrect result.

## 7.7 Complexity

-   Time: Best O(1), average O(log n), worst O(log n).
-   Auxiliary space: O(1).

------------------------------------------------------------------------

# Q8. Linear Search vs Binary Search

Both Linear Search and Binary Search are used to find an element in a
collection, but their working methods and requirements are different.

  -----------------------------------------------------------------------
  Parameter               Linear Search           Binary Search
  ----------------------- ----------------------- -----------------------
  Working                 Checks elements         Repeatedly divides the
                          sequentially            search range into
                                                  halves

  Data requirement        Sorted or unsorted      Must be sorted

  Technique               Sequential search       Divide and conquer

  Best-case time          O(1)                    O(1)

  Average-case time       O(n)                    O(log n)

  Worst-case time         O(n)                    O(log n)

  Iterative auxiliary     O(1)                    O(1)
  space                                           

  Implementation          Very simple             Requires careful range
                                                  management

  Suitable for            Small or unsorted       Large sorted arrays
                          collections             

  Middle-element access   Not required            Efficient random access
                                                  is important
  -----------------------------------------------------------------------

## 8.1 Example: Why Binary Search is faster

For an array of 1,000 sorted elements:

-   Linear Search may need up to 1,000 comparisons.
-   Binary Search needs at most about 10 comparisons because it
    approximately halves the search range each time.

For example:

``` text
1000 → 500 → 250 → 125 → 62 → 31 → 15 → 7 → 3 → 1
```

The number of steps grows logarithmically rather than linearly.

## 8.2 When should each be used?

**Use Linear Search when:**

-   The collection is small.
-   The data is unsorted.
-   Sorting the data first would cost more than searching it.

**Use Binary Search when:**

-   The data is already sorted.
-   The collection is large.
-   The structure supports efficient random access, such as an array.

## 8.3 Conclusion

Linear Search is simple and works on unsorted data, whereas Binary
Search is much faster for large sorted arrays. The appropriate method
depends on data size, ordering and the underlying data structure.

------------------------------------------------------------------------

# Q9. Sorting: Definition and Techniques

## 9.1 Definition

**Sorting** is the process of arranging data elements in a particular
order, generally ascending or descending.

Example:

``` text
Unsorted: 45, 12, 78, 3, 21
Ascending: 3, 12, 21, 45, 78
Descending: 78, 45, 21, 12, 3
```

## 9.2 Why is sorting required?

-   Makes searching easier and faster.
-   Helps organize records.
-   Makes duplicate detection easier.
-   Supports ranking and reporting.
-   Helps process data in a required order.

## 9.3 Classification of sorting

### A. Internal sorting

Internal sorting is performed when the complete data set fits in main
memory (RAM) during sorting.

Examples:

-   Bubble Sort
-   Selection Sort
-   Insertion Sort
-   Quick Sort
-   Heap Sort

### B. External sorting

External sorting is used when the data set is too large to fit into main
memory. Secondary storage, such as a disk, is used during the sorting
process.

**Example:** External Merge Sort is commonly used for sorting very large
files.

## 9.4 Important properties of sorting algorithms

### 1. Stability

A sorting algorithm is **stable** if equal-key elements retain their
original relative order after sorting.

Example:

``` text
Before: (A, 5), (B, 3), (C, 5)
After:  (B, 3), (A, 5), (C, 5)
```

The two records with key `5` remain in the original order: A before C.

### 2. In-place sorting

An algorithm is commonly called in-place if it uses only a small,
constant amount of auxiliary memory, apart from the input data.

### 3. Adaptiveness

An adaptive sorting algorithm takes advantage of existing order in the
input and may perform faster on partially sorted data.

Example: Insertion Sort is adaptive.

## 9.5 Common sorting techniques

  --------------------------------------------------------------------------------------
  Algorithm        Best time Average time   Worst time          Stable?          Typical
                                                                         auxiliary space
  ------------- ------------ ------------ ------------ ---------------- ----------------
  Bubble Sort           O(n)        O(n²)        O(n²)              Yes             O(1)
  (optimized)                                                           

  Selection            O(n²)        O(n²)        O(n²)     No, standard             O(1)
  Sort                                                          version 

  Insertion             O(n)        O(n²)        O(n²)              Yes             O(1)
  Sort                                                                  

  Merge Sort      O(n log n)   O(n log n)   O(n log n)    Yes, standard  O(n) for arrays
                                                         implementation 

  Quick Sort      O(n log n)   O(n log n)        O(n²)     No, standard O(log n) average
                                                                version  recursion stack

  Heap Sort       O(n log n)   O(n log n)   O(n log n)               No   O(1) iterative

  Radix Sort     O(d(n + b))  O(d(n + b))  O(d(n + b)) Yes, with stable       Depends on
                                                          digit sorting   implementation
  --------------------------------------------------------------------------------------

Here, `d` is the number of digit positions and `b` is the base or radix.
Radix Sort's complexity depends on the representation and range of the
keys.

## 9.6 Short explanation of major sorting algorithms

### 1. Bubble Sort

Compares adjacent elements and swaps them if they are in the wrong
order. After each complete pass, the largest unsorted element reaches
its correct position at the end.

### 2. Selection Sort

Finds the smallest element from the unsorted portion and places it at
the beginning of that portion.

### 3. Insertion Sort

Builds a sorted portion one element at a time by inserting each new
element into its correct position.

### 4. Merge Sort

Uses divide and conquer. It divides the array into smaller parts, sorts
them recursively and merges the sorted parts.

### 5. Quick Sort

Selects a pivot, partitions the array around that pivot and recursively
sorts the partitions.

### 6. Heap Sort

Builds a heap and repeatedly extracts the maximum element (for ascending
order using a max heap) to place it at the end.

### 7. Radix Sort

Sorts keys digit by digit or position by position, generally using a
stable sorting method at each position.

## 9.7 Important exam observations

-   Bubble Sort, Insertion Sort and Merge Sort are stable in their
    standard forms.
-   Standard Selection Sort, Quick Sort and Heap Sort are generally
    unstable.
-   Merge Sort has predictable O(n log n) time but requires additional
    memory for arrays.
-   Quick Sort has O(n log n) average time but O(n²) worst-case time.
-   Insertion Sort is useful for small or nearly sorted arrays.

------------------------------------------------------------------------

# Q10. Bubble Sort with Complete Trace

## 10.1 Definition

Bubble Sort is a simple comparison-based sorting algorithm. It
repeatedly compares adjacent elements and swaps them if they are in the
wrong order.

For ascending order, if:

``` text
A[j] > A[j + 1]
```

the two elements are swapped.

After every complete pass, the largest element in the unsorted portion
moves to its correct position at the end. This is why the algorithm is
called Bubble Sort.

## 10.2 Given array

``` text
10, 56, 33, 78, 21, 45, 15, 100
```

We need to sort the array in ascending order.

## 10.3 Algorithm / pseudocode

``` text
Algorithm BubbleSort(A, N)

1. For i = 0 to N - 2:
      a. Set swapped = false.
      b. For j = 0 to N - 2 - i:
             If A[j] > A[j + 1]:
                  Swap A[j] and A[j + 1].
                  Set swapped = true.
      c. If swapped == false:
             Stop.
2. Stop.
```

The `swapped` flag is an optimization. If no swaps occur in a pass, the
array is already sorted and the algorithm can stop early.

## 10.4 Complete pass-by-pass trace

**Initial array:**

``` text
10, 56, 33, 78, 21, 45, 15, 100
```

### Pass 1

-   Compare 10 and 56: no swap.
-   Compare 56 and 33: swap.
-   Compare 56 and 78: no swap.
-   Compare 78 and 21: swap.
-   Compare 78 and 45: swap.
-   Compare 78 and 15: swap.
-   Compare 78 and 100: no swap.

Array after Pass 1:

``` text
10, 33, 56, 21, 45, 15, 78, 100
```

### Pass 2

Array after Pass 2:

``` text
10, 33, 21, 45, 15, 56, 78, 100
```

### Pass 3

Array after Pass 3:

``` text
10, 21, 33, 15, 45, 56, 78, 100
```

### Pass 4

Array after Pass 4:

``` text
10, 21, 15, 33, 45, 56, 78, 100
```

### Pass 5

Array after Pass 5:

``` text
10, 15, 21, 33, 45, 56, 78, 100
```

### Pass 6

No swaps occur. The array is already sorted, so the optimized algorithm
stops.

## 10.5 Summary table

       Pass   Comparisons   Swaps Array after pass
  --------- ------------- ------- ---------------------------------
    Initial            --      -- 10, 56, 33, 78, 21, 45, 15, 100
          1             7       4 10, 33, 56, 21, 45, 15, 78, 100
          2             6       3 10, 33, 21, 45, 15, 56, 78, 100
          3             5       2 10, 21, 33, 15, 45, 56, 78, 100
          4             4       1 10, 21, 15, 33, 45, 56, 78, 100
          5             3       1 10, 15, 21, 33, 45, 56, 78, 100
          6             2       0 10, 15, 21, 33, 45, 56, 78, 100

**Total comparisons:** 7 + 6 + 5 + 4 + 3 + 2 = 27.\
**Total swaps:** 4 + 3 + 2 + 1 + 1 = 11.

**Final sorted array:**

``` text
10, 15, 21, 33, 45, 56, 78, 100
```

## 10.6 C program: Optimized Bubble Sort

``` c
#include <stdio.h>

int main() {
    int a[100], n, i, j, temp;
    int swapped;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Invalid array size. Enter a size from 1 to 100.\\n");
        return 1;
    }

    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    for (i = 0; i < n - 1; i++) {
        swapped = 0;

        for (j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;

                swapped = 1;
            }
        }

        if (swapped == 0) {
            break;
        }
    }

    printf("Sorted array: ");
    for (i = 0; i < n; i++) {
        printf("%d ", a[i]);
    }

    printf("\\n");
    return 0;
}
```

## 10.7 Explanation of the two loops

**Outer loop:**

``` c
for (i = 0; i < n - 1; i++)
```

Controls the number of passes. At most `n - 1` passes are needed.

**Inner loop:**

``` c
for (j = 0; j < n - 1 - i; j++)
```

Compares adjacent elements in the unsorted portion. The range becomes
shorter after every pass because the largest remaining element is
already at the end.

**Swap condition:**

``` c
if (a[j] > a[j + 1])
```

For ascending order, swap only when the left element is greater than the
right element.

**Early termination:**

``` c
if (swapped == 0)
    break;
```

If a complete pass makes no swaps, the array is sorted.

## 10.8 Complexity analysis

  Case      Explanation                                            Time complexity
  --------- ---------------------------------------------------- -----------------
  Best      Array is already sorted; one pass detects no swaps                O(n)
  Average   Multiple passes and swaps are generally required                 O(n²)
  Worst     Array is in reverse order                                        O(n²)

-   **Auxiliary space:** O(1).
-   **Stable:** Yes, when equal elements are not swapped.
-   **In-place:** Yes.
-   **Adaptive:** Yes, with the `swapped` optimization.

------------------------------------------------------------------------

# Quick Complexity Reference

## Searching

  ---------------------------------------------------------------------------
  Algorithm                 Best        Average          Worst    Extra space
                                                                     (typical
                                                                    iterative
                                                                     version)
  --------------- -------------- -------------- -------------- --------------
  Linear Search             O(1)           O(n)           O(n)           O(1)

  Binary Search             O(1)       O(log n)       O(log n)           O(1)

  Jump Search               O(1)          O(√n)          O(√n)           O(1)

  Interpolation             O(1)   O(log log n)           O(n)           O(1)
  Search                          under uniform                
                                   distribution                

  Hash table       O(1) expected  O(1) expected           O(n)   O(n) storage
  search                                                        for the table
  ---------------------------------------------------------------------------

## Sorting

  -------------------------------------------------------------------------
  Algorithm                Best         Average           Worst Stable?
  ------------- --------------- --------------- --------------- -----------
  Bubble                   O(n)           O(n²)           O(n²) Yes
  (optimized)                                                   

  Selection               O(n²)           O(n²)           O(n²) No,
                                                                standard
                                                                version

  Insertion                O(n)           O(n²)           O(n²) Yes

  Merge              O(n log n)      O(n log n)      O(n log n) Yes

  Quick              O(n log n)      O(n log n)           O(n²) No,
                                                                standard
                                                                version

  Heap               O(n log n)      O(n log n)      O(n log n) No

  Radix             O(d(n + b))     O(d(n + b))     O(d(n + b)) Yes, with
                                                                stable
                                                                digit
                                                                sorting
  -------------------------------------------------------------------------

> **Exam tip:** Do not memorize only the Big-O values. Understand what
> causes the time complexity: number of comparisons, number of passes,
> recursion depth and additional memory.

------------------------------------------------------------------------

# Important Exam Questions

## Short-answer questions (2 marks)

1.  Define data structure.
2.  What is a primitive data structure?
3.  Differentiate linear and non-linear data structures.
4.  Define traversal.
5.  What is searching?
6.  What is the prerequisite for Binary Search?
7.  Define sorting.
8.  What is a stable sorting algorithm?
9.  What is the difference between overflow and underflow?
10. Define internal and external sorting.

## Medium-answer questions (5 marks)

1.  Explain the classification of data structures with a diagram.
2.  Explain the fundamental operations on data structures.
3.  Explain Linear Search with an algorithm and example.
4.  Explain Binary Search with an algorithm and example.
5.  Compare Linear Search and Binary Search.
6.  Explain internal and external sorting.
7.  Explain the properties of sorting algorithms.
8.  Explain Bubble Sort with a suitable example.

## Long-answer / programming questions (10 marks)

1.  Write a C program to implement Linear Search and explain it.
2.  Write a C program to implement Binary Search and explain it.
3.  Explain Binary Search with a complete dry run.
4.  Write the Bubble Sort algorithm and trace it for a given array.
5.  Write a C program for Bubble Sort and analyze its complexity.
6.  Compare common sorting algorithms on the basis of time complexity
    and stability.

------------------------------------------------------------------------

# Final Revision Checklist

Before the examination, make sure you can:

-   [ ] Define data structure and explain its classification.
-   [ ] Draw the classification diagram.
-   [ ] Explain the seven fundamental operations.
-   [ ] Explain Linear, Binary, Jump and Interpolation Search.
-   [ ] Write Linear Search pseudocode without help.
-   [ ] Write Binary Search pseudocode without help.
-   [ ] Dry-run Binary Search using `low`, `high` and `mid`.
-   [ ] Write both searching programs in C.
-   [ ] Explain the difference between index and position.
-   [ ] Define sorting, stability, in-place and adaptive sorting.
-   [ ] Compare major sorting algorithms.
-   [ ] Trace Bubble Sort pass by pass.
-   [ ] Write optimized Bubble Sort in C.
-   [ ] State best, average and worst-case complexity correctly.

------------------------------------------------------------------------

## Study strategy

1.  **Understand:** Read the definition and explanation first.
2.  **Visualize:** Draw the diagram or trace table.
3.  **Practice:** Write the algorithm without looking at the notes.
4.  **Code:** Implement the C program yourself.
5.  **Revise:** Memorize the complexity only after understanding the
    algorithm.
6.  **Test:** Attempt the short-, medium- and long-answer questions.

**Important:** These notes cover the supplied Q1--Q10 topics in depth.
Confirm the official MCA syllabus and your university's prescribed
answer format before treating this as the complete Module I syllabus.
