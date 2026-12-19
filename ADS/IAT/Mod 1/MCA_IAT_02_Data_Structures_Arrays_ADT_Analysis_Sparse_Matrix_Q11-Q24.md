# MCA IAT -- Data Structures

## Module I: Arrays, ADT, Algorithm Analysis, Bubble Sort and Sparse Matrices (Q1--Q14)

> **Exam-ready study notes:** Definitions, explanations, algorithms, C
> programs, worked examples, complexity analysis and important exam
> points.

------------------------------------------------------------------------

## Contents

1.  [Q1. Algorithm for Bubble Sort](#q1-algorithm-for-bubble-sort)
2.  [Q2. C Program to Implement Bubble
    Sort](#q2-c-program-to-implement-bubble-sort)
3.  [Q3. Abstract Data Type (ADT)](#q3-abstract-data-type-adt)
4.  [Q4. Algorithm to Traverse an
    Array](#q4-algorithm-to-traverse-an-array)
5.  [Q5. Algorithm to Insert an Element at a Specific
    Position](#q5-algorithm-to-insert-an-element-at-a-specific-position)
6.  [Q6. Algorithm to Delete an Element from a Given
    Position](#q6-algorithm-to-delete-an-element-from-a-given-position)
7.  [Q7. Algorithm Analysis and Its
    Steps](#q7-algorithm-analysis-and-its-steps)
8.  [Q8. Two Major Measures of Algorithm
    Efficiency](#q8-two-major-measures-of-algorithm-efficiency)
9.  [Q9. Time-Space Tradeoff](#q9-time-space-tradeoff)
10. [Q10. Declaration and Initialization of Multidimensional
    Arrays](#q10-declaration-and-initialization-of-multidimensional-arrays)
11. [Q11. C Program to Read and Print a 3D
    Array](#q11-c-program-to-read-and-print-a-3d-array)
12. [Q12. Sparse Matrix and Its
    Advantages](#q12-sparse-matrix-and-its-advantages)
13. [Q13. Memory Representation of a Sparse
    Matrix](#q13-memory-representation-of-a-sparse-matrix)
14. [Q14. C Program: 2D Sparse Matrix to Triplet
    Representation](#q14-c-program-2d-sparse-matrix-to-triplet-representation)
15. [Quick Revision Tables](#quick-revision-tables)
16. [Important Exam Practice](#important-exam-practice)

------------------------------------------------------------------------

# Q1. Algorithm for Bubble Sort

## Definition

**Bubble Sort** is a simple comparison-based sorting algorithm. It
repeatedly compares adjacent elements and swaps them when they are in
the wrong order.

For ascending order, two adjacent elements are swapped when the left
element is greater than the right element. After each complete pass, the
largest element in the unsorted portion reaches its correct position at
the end.

## Example

Initial array:

``` text
8, 3, 5, 2
```

Pass 1:

``` text
8, 3, 5, 2
3, 8, 5, 2   (swap 8 and 3)
3, 5, 8, 2   (swap 8 and 5)
3, 5, 2, 8   (swap 8 and 2)
```

After Pass 1, the largest value `8` is in its correct position.

Pass 2:

``` text
3, 5, 2, 8
3, 2, 5, 8   (swap 5 and 2)
```

Pass 3:

``` text
3, 2, 5, 8
2, 3, 5, 8   (swap 3 and 2)
```

Sorted array:

``` text
2, 3, 5, 8
```

## Algorithm / Pseudocode

``` text
Algorithm BubbleSort(A, N)

1. For i = 0 to N - 2:
2.     For j = 0 to N - 2 - i:
3.         If A[j] > A[j + 1]:
4.             temp = A[j]
5.             A[j] = A[j + 1]
6.             A[j + 1] = temp
7. Stop.
```

### Optimized Bubble Sort

An optimized version uses a `swapped` flag. If a complete pass performs
no swaps, the array is already sorted and the algorithm stops early.

``` text
Algorithm OptimizedBubbleSort(A, N)

1. For i = 0 to N - 2:
2.     Set swapped = false
3.     For j = 0 to N - 2 - i:
4.         If A[j] > A[j + 1]:
5.             Swap A[j] and A[j + 1]
6.             Set swapped = true
7.     If swapped == false:
8.         Break
9. Stop.
```

## Complexity Analysis

  ------------------------------------------------------------------------
  Case                               Time complexity Reason
  --------------------- ---------------------------- ---------------------
  Best (optimized)                              O(n) Already sorted; one
                                                     pass detects no swaps

  Average                                      O(n²) Several passes and
                                                     comparisons are
                                                     needed

  Worst                                        O(n²) Reverse-sorted input
                                                     causes many
                                                     comparisons and swaps
  ------------------------------------------------------------------------

-   **Auxiliary space:** O(1)
-   **Stable:** Yes, if equal elements are not swapped.
-   **In-place:** Yes.
-   **Adaptive:** The optimized version is adaptive.

------------------------------------------------------------------------

# Q2. C Program to Implement Bubble Sort

## C Program (Optimized, Ascending Order)

``` c
#include <stdio.h>

int main(void) {
    int a[100], n, i, j, temp;
    int swapped;

    printf("Enter number of elements: ");
    if (scanf("%d", &n) != 1 || n <= 0 || n > 100) {
        printf("Invalid array size.\\n");
        return 1;
    }

    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++) {
        if (scanf("%d", &a[i]) != 1) {
            printf("Invalid input.\\n");
            return 1;
        }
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

## Sample Input

``` text
Enter number of elements: 5
Enter 5 elements: 64 25 12 22 11
```

## Sample Output

``` text
Sorted array: 11 12 22 25 64
```

## Explanation of Important Statements

  -----------------------------------------------------------------------
  Statement                           Explanation
  ----------------------------------- -----------------------------------
  `int a[100]`                        Creates an array with capacity for
                                      100 integers

  `n`                                 Stores the number of elements
                                      entered by the user

  `swapped = 0`                       Assumes no swap has occurred in the
                                      current pass

  `j < n - 1 - i`                     Avoids comparing the already sorted
                                      suffix

  `a[j] > a[j + 1]`                   Checks whether adjacent elements
                                      are in the wrong order

  `temp`                              Temporarily stores a value during
                                      swapping

  `swapped = 1`                       Records that at least one swap
                                      occurred

  `break`                             Stops early if the array is already
                                      sorted
  -----------------------------------------------------------------------

## Complexity

-   Best time: O(n), with the `swapped` optimization.
-   Average time: O(n²).
-   Worst time: O(n²).
-   Auxiliary space: O(1).

**Exam point:** For descending order, change the comparison from
`a[j] > a[j + 1]` to `a[j] < a[j + 1]`.

------------------------------------------------------------------------

# Q3. Abstract Data Type (ADT)

## Definition

An **Abstract Data Type (ADT)** is a logical model of a data type that
specifies the data it stores and the operations that can be performed on
it, without specifying how those operations are implemented.

In simple words, an ADT describes **what operations are available**, not
**how they are internally implemented**.

## Main characteristics

1.  **Abstraction:** Hides implementation details from the user.
2.  **Encapsulation:** Groups data and the operations that work on it
    into one logical unit.
3.  **Implementation independence:** The same ADT can have different
    implementations.
4.  **Well-defined operations:** Specifies the valid operations and
    their behavior.

## Example: Stack ADT

A stack follows the **LIFO (Last In, First Out)** principle.

Common operations:

  Operation            Meaning
  -------------------- --------------------------------------------
  `push(x)`            Insert element `x` at the top
  `pop()`              Remove and return the top element
  `peek()` / `top()`   Return the top element without removing it
  `isEmpty()`          Check whether the stack is empty
  `size()`             Return the number of elements

### Stack example

``` text
Push(10)
Push(20)
Push(30)

Top
 |
30  <- removed first
20
10
```

Calling `pop()` returns `30`.

## ADT versus Data Structure

  -----------------------------------------------------------------------
  Abstract Data Type                  Data Structure
  ----------------------------------- -----------------------------------
  Logical specification               Concrete implementation

  Describes what operations do        Describes how data is stored and
                                      operations are performed

  Independent of implementation       Depends on implementation choices

  Example: Stack ADT                  Example: Stack implemented using an
                                      array or linked list
  -----------------------------------------------------------------------

**Important:** A stack is an ADT. It can be implemented using an array
or a linked list. Both implementations provide stack behavior, but their
internal storage differs.

Other examples of ADTs include Queue, List, Set, Map and Priority Queue.

## Advantages of ADT

-   Hides unnecessary implementation details.
-   Makes programs easier to maintain.
-   Allows implementation to change without changing the logical
    interface.
-   Encourages modular and reusable software design.

------------------------------------------------------------------------

# Q4. Algorithm to Traverse an Array

## Definition

**Array traversal** is the process of visiting each element of an array,
usually exactly once, to read, display or process its value.

For an array of `N` elements, valid indices are `0` through `N - 1` in
C.

## Example

``` text
Array: 10, 20, 30, 40, 50
```

Traversal visits:

``` text
A[0] → A[1] → A[2] → A[3] → A[4]
 10      20      30      40      50
```

## Algorithm

``` text
Algorithm TraverseArray(A, N)

1. Set i = 0.
2. Repeat while i < N:
      a. Print A[i].
      b. Set i = i + 1.
3. Stop.
```

## C Program

``` c
#include <stdio.h>

int main(void) {
    int a[100], n, i;

    printf("Enter number of elements: ");
    if (scanf("%d", &n) != 1 || n <= 0 || n > 100) {
        printf("Invalid size.\\n");
        return 1;
    }

    printf("Enter %d elements: ", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    printf("Array elements: ");
    for (i = 0; i < n; i++) {
        printf("%d ", a[i]);
    }

    printf("\\n");
    return 0;
}
```

## Complexity Analysis

-   **Time:** O(n), because every element is visited once.
-   **Auxiliary space:** O(1), because traversal uses only a constant
    amount of extra memory.

------------------------------------------------------------------------

# Q5. Algorithm to Insert an Element at a Specific Position in an Array

## Definition

**Insertion** is the operation of adding a new element at a specified
location in an array.

When inserting into the middle of an array, elements from the insertion
position onward must be shifted one position to the right to create
space.

## Important conditions

For an array with current size `N` and capacity `CAPACITY`:

-   The array must not be full: `N < CAPACITY`.
-   If using 1-based positions, valid insertion positions are from `1`
    to `N + 1`.
-   In C, the corresponding array index is `position - 1`.

## Example

Initial array:

``` text
10, 20, 30, 40
```

Insert `25` at position `3`.

Shift elements right:

``` text
Before: 10, 20, 30, 40
After:  10, 20, 25, 30, 40
```

## Algorithm (1-based position)

``` text
Algorithm Insert(A, N, CAPACITY, ITEM, POS)

1. If N == CAPACITY:
      Print "Overflow: Array is full".
      Stop.
2. If POS < 1 or POS > N + 1:
      Print "Invalid position".
      Stop.
3. Set i = N - 1.
4. Repeat while i >= POS - 1:
      a. Set A[i + 1] = A[i].
      b. Set i = i - 1.
5. Set A[POS - 1] = ITEM.
6. Set N = N + 1.
7. Print the updated array.
8. Stop.
```

## Dry Run

Initial array: `[10, 20, 30, 40]`\
Current size: `N = 4`\
Item: `25`\
Position: `3`

The insertion index is `POS - 1 = 2`.

  Step      Operation                    Array
  --------- ---------------------------- --------------------
  Initial   ---                          10, 20, 30, 40
  1         Shift 40 from index 3 to 4   10, 20, 30, 40, 40
  2         Shift 30 from index 2 to 3   10, 20, 30, 30, 40
  3         Place 25 at index 2          10, 20, 25, 30, 40

New size: `5`.

## C Function

``` c
int insertAtPosition(int a[], int *n, int capacity,
                     int item, int position) {
    int i;

    if (*n >= capacity) {
        return 0;  // Array full
    }

    if (position < 1 || position > *n + 1) {
        return 0;  // Invalid position
    }

    for (i = *n - 1; i >= position - 1; i--) {
        a[i + 1] = a[i];
    }

    a[position - 1] = item;
    (*n)++;

    return 1;  // Successful insertion
}
```

## Complexity Analysis

  Case                                                  Time complexity
  ------------------------------------ --------------------------------
  Insertion at the end                   O(1), if capacity is available
  Insertion at the beginning                                       O(n)
  Insertion at an arbitrary position                    O(n) worst case

-   Auxiliary space: O(1).

**Exam point:** Insertion requires shifting elements to the right.
Always shift from right to left (starting at the last occupied element),
otherwise existing values may be overwritten.

------------------------------------------------------------------------

# Q6. Algorithm to Delete an Element from a Given Position in an Array

## Definition

**Deletion** is the operation of removing an element from a specified
position in an array.

After deleting an element, all elements to its right are shifted one
position to the left to fill the empty location.

## Important conditions

For an array with current size `N`:

-   The array must not be empty: `N > 0`.
-   Using 1-based positions, valid deletion positions are `1` through
    `N`.
-   In C, the corresponding index is `position - 1`.

## Example

Initial array:

``` text
10, 20, 30, 40, 50
```

Delete the element at position `3`.

Deleted element: `30`

Result:

``` text
10, 20, 40, 50
```

## Algorithm (1-based position)

``` text
Algorithm Delete(A, N, POS)

1. If N == 0:
      Print "Underflow: Array is empty".
      Stop.
2. If POS < 1 or POS > N:
      Print "Invalid position".
      Stop.
3. Set ITEM = A[POS - 1].
4. Set i = POS - 1.
5. Repeat while i < N - 1:
      a. Set A[i] = A[i + 1].
      b. Set i = i + 1.
6. Set N = N - 1.
7. Print ITEM as the deleted element.
8. Print the updated array.
9. Stop.
```

## Dry Run

Initial array: `[10, 20, 30, 40, 50]`\
Current size: `N = 5`\
Position: `3`

The deletion index is `POS - 1 = 2`.

  Step      Operation            Array (logical contents)
  --------- -------------------- --------------------------
  Initial   ---                  10, 20, 30, 40, 50
  1         Move 40 to index 2   10, 20, 40, 40, 50
  2         Move 50 to index 3   10, 20, 40, 50, 50
  3         Reduce size to 4     10, 20, 40, 50

The old final slot is ignored because the logical size is now 4.

## C Function

``` c
int deleteAtPosition(int a[], int *n, int position,
                     int *deletedItem) {
    int i;

    if (*n == 0) {
        return 0;  // Empty array
    }

    if (position < 1 || position > *n) {
        return 0;  // Invalid position
    }

    *deletedItem = a[position - 1];

    for (i = position - 1; i < *n - 1; i++) {
        a[i] = a[i + 1];
    }

    (*n)--;

    return 1;  // Successful deletion
}
```

## Complexity Analysis

  Case                                    Time complexity
  ------------------------------------- -----------------
  Deletion from the end                              O(1)
  Deletion from the beginning                        O(n)
  Deletion from an arbitrary position     O(n) worst case

-   Auxiliary space: O(1).

**Exam point:** Deletion shifts elements to the left. The logical array
size must be reduced after deletion.

------------------------------------------------------------------------

# Q7. What Is Algorithm Analysis? Explain Steps Involved in Algorithm Analysis

## Definition

**Algorithm analysis** is the process of evaluating an algorithm to
estimate the resources it requires, mainly execution time and memory
space, as a function of input size.

It helps compare algorithms and select an efficient solution before or
during implementation.

## Objectives of algorithm analysis

1.  Estimate the running time of an algorithm.
2.  Estimate the memory required.
3.  Compare alternative algorithms.
4.  Identify performance bottlenecks.
5.  Understand how performance changes as input size increases.

## Steps involved in algorithm analysis

### Step 1: Understand the problem

Clearly identify what needs to be solved.

Example: Find a given key in an array.

### Step 2: Identify the input size

Determine the input parameter that affects performance.

For an array, input size is commonly represented by `n`, the number of
elements.

### Step 3: Identify the basic operation

Choose the operation that is executed repeatedly and has a major effect
on running time.

For Linear Search, the basic operation is the comparison:

``` c
if (a[i] == key)
```

### Step 4: Count the number of operations

Express how many times the basic operation executes in terms of `n`.

For Linear Search:

-   Best case: 1 comparison.
-   Worst case: n comparisons.

### Step 5: Determine time complexity

Express the growth of the running time using asymptotic notation.

For Linear Search:

-   Best case: O(1).
-   Worst case: O(n).

### Step 6: Determine space complexity

Calculate the memory used by the algorithm, including auxiliary memory
and, where relevant, input storage.

An iterative Linear Search uses O(1) auxiliary space.

### Step 7: Consider different cases

Analyze:

-   **Best case:** Minimum work for an input of size `n`.
-   **Average case:** Expected work over a defined input distribution.
-   **Worst case:** Maximum work for an input of size `n`.

### Step 8: Compare and select an algorithm

Compare time, memory, constraints and implementation requirements to
select a suitable algorithm.

## Example: Linear Search

For an array of `n` elements:

  -----------------------------------------------------------------------
  Case                              Comparisons                Complexity
  ------------------- ------------------------- -------------------------
  Best                                        1                      O(1)

  Worst                                       n                      O(n)

  Average (successful               (n + 1) / 2                      O(n)
  search, key equally                           
  likely at each                                
  position)                                     
  -----------------------------------------------------------------------

**Conclusion:** Algorithm analysis provides a systematic way to estimate
efficiency and compare solutions independently of a particular computer
or programming language.

------------------------------------------------------------------------

# Q8. Explain the Two Major Measures of Efficiency of Algorithms

The two major measures of algorithm efficiency are:

1.  **Time Complexity**
2.  **Space Complexity**

## 1. Time Complexity

Time complexity measures how the number of basic operations performed by
an algorithm grows with input size.

It does not usually measure exact seconds. Instead, it describes the
growth rate of computational work.

### Example: Linear Search

``` c
for (i = 0; i < n; i++) {
    if (a[i] == key) {
        break;
    }
}
```

-   If the key is at the first position, one comparison is needed: O(1).
-   If the key is at the last position or absent, up to `n` comparisons
    are needed: O(n).

### Common time complexities

  Complexity   Name           Example
  ------------ -------------- ---------------------------------------------
  O(1)         Constant       Access an array element by index
  O(log n)     Logarithmic    Binary Search
  O(n)         Linear         Linear Search
  O(n log n)   Linearithmic   Merge Sort
  O(n²)        Quadratic      Basic Bubble Sort
  O(2ⁿ)        Exponential    Some recursive subset-generation algorithms

## 2. Space Complexity

Space complexity measures how memory requirements grow with input size.

It may include:

-   **Input space:** Memory required to store the input.
-   **Auxiliary space:** Extra memory used by the algorithm apart from
    the input.

In many algorithm comparisons, auxiliary space is reported separately to
make the extra memory requirement clear.

### Example: Iterative Linear Search

``` c
int i;
for (i = 0; i < n; i++) {
    if (a[i] == key) {
        return i;
    }
}
```

The algorithm uses only a few variables (`i` and `key`), regardless of
the input size.

-   Auxiliary space: O(1).
-   If the input array is also counted, total storage includes O(n) for
    the array.

## Comparison

  -----------------------------------------------------------------------
  Time Complexity                     Space Complexity
  ----------------------------------- -----------------------------------
  Measures growth in computational    Measures growth in memory usage
  work                                

  Focuses on execution steps          Focuses on storage requirements

  Example: O(n) Linear Search         Example: O(1) auxiliary space for
                                      iterative Linear Search
  -----------------------------------------------------------------------

## Conclusion

An efficient algorithm should use an acceptable amount of both time and
memory. The best choice depends on the problem constraints and available
resources.

------------------------------------------------------------------------

# Q9. What Is the Time-Space Tradeoff? Give Any Two Examples

## Definition

The **time-space tradeoff** is a principle in algorithm design in which
an algorithm uses additional memory to reduce execution time, or uses
less memory at the cost of additional computation.

In simple words:

> Sometimes we can make a program faster by using more memory, or save
> memory by doing more calculations.

## Example 1: Hash Table versus Linear Search

Suppose we need to search for keys repeatedly.

### Linear Search

-   Searches elements one by one.
-   Does not require a separate hash table.
-   Search time: O(n) worst case.

### Hash Table

-   Stores key-value entries in a hash table.
-   Requires additional memory.
-   Expected search time: O(1), assuming a suitable hash function and
    controlled collisions.

  Linear Search            Hash Table
  ------------------------ -----------------------------------------
  Little extra storage     Extra memory for table and entries
  O(n) worst-case search   O(1) expected search
  Simple                   Requires hashing and collision handling

**Tradeoff:** More memory is used to obtain faster expected lookups.

## Example 2: Memoization versus Recalculation

Consider a recursive program that repeatedly calculates the same
function values, such as Fibonacci numbers.

### Without memoization

-   Recalculates previously computed values.
-   Uses less storage for cached results.
-   Can take exponential time for the naive recursive Fibonacci
    algorithm.

### With memoization

-   Stores previously calculated results in an array or map.
-   Reuses stored results instead of recalculating them.
-   Fibonacci can be computed in O(n) time with O(n) additional storage.

  Without memoization           With memoization
  ----------------------------- ------------------------
  Recomputes values             Stores computed values
  More repeated work            Avoids repeated work
  Naive Fibonacci: O(2ⁿ) time   Fibonacci: O(n) time
  Less cache storage            O(n) cache storage

**Tradeoff:** Additional memory is used to save computation time.

## Conclusion

The time-space tradeoff helps designers balance speed and memory usage.
The correct balance depends on system resources and application
requirements.

------------------------------------------------------------------------

# Q10. How Is a Multidimensional Array Declared and Initialized? Give Examples

## Definition

A **multidimensional array** is an array whose elements are themselves
arranged in multiple dimensions. It is commonly used to represent
tables, matrices and higher-dimensional data.

In C, a two-dimensional array can represent rows and columns, while a
three-dimensional array can represent layers, rows and columns.

## 1. Two-dimensional array

A 2D array is commonly represented as a table containing rows and
columns.

### Declaration syntax

``` c
data_type array_name[rows][columns];
```

Example:

``` c
int matrix[2][3];
```

This declares an integer array with 2 rows and 3 columns, for a total of
6 elements.

### Initialization

``` c
int matrix[2][3] = {
    {10, 20, 30},
    {40, 50, 60}
};
```

It can also be initialized using a flat list:

``` c
int matrix[2][3] = {10, 20, 30, 40, 50, 60};
```

### Accessing elements

``` c
printf("%d", matrix[0][1]);  // Prints 20
```

C uses zero-based indexing, so valid row indices are `0` and `1`, and
valid column indices are `0`, `1` and `2`.

### Representation

``` text
             Columns
             0    1    2
          +----+----+----+
Row 0     | 10 | 20 | 30 |
          +----+----+----+
Row 1     | 40 | 50 | 60 |
          +----+----+----+
```

## 2. Three-dimensional array

A 3D array can be visualized as multiple 2D tables or layers.

### Declaration syntax

``` c
data_type array_name[depth][rows][columns];
```

Example:

``` c
int a[2][2][3];
```

This declares:

-   2 layers.
-   2 rows in each layer.
-   3 columns in each row.
-   Total elements = 2 × 2 × 3 = 12.

### Initialization

``` c
int a[2][2][3] = {
    {
        {1, 2, 3},
        {4, 5, 6}
    },
    {
        {7, 8, 9},
        {10, 11, 12}
    }
};
```

### Accessing an element

``` c
printf("%d", a[1][0][2]);  // Prints 9
```

## 3. General rules

-   Array indices in C start from 0.
-   All elements in an ordinary C array have the same data type.
-   Array dimensions are specified in the declaration.
-   C stores multidimensional arrays in row-major order: the rightmost
    subscript changes fastest.
-   The total number of elements is the product of all dimensions.

For example:

``` c
int x[2][3][4];
```

Total elements = `2 × 3 × 4 = 24`.

------------------------------------------------------------------------

# Q11. C Program to Read and Print Elements in a 3-Dimensional Array

## Program

``` c
#include <stdio.h>

int main(void) {
    int a[2][2][3];
    int i, j, k;

    // Read elements
    printf("Enter 12 elements for a 2 x 2 x 3 array:\\n");

    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            for (k = 0; k < 3; k++) {
                printf("Enter a[%d][%d][%d]: ", i, j, k);
                if (scanf("%d", &a[i][j][k]) != 1) {
                    printf("Invalid input.\\n");
                    return 1;
                }
            }
        }
    }

    // Print elements
    printf("\\nThe 3D array is:\\n");

    for (i = 0; i < 2; i++) {
        printf("Layer %d:\\n", i);

        for (j = 0; j < 2; j++) {
            for (k = 0; k < 3; k++) {
                printf("%d ", a[i][j][k]);
            }
            printf("\\n");
        }

        printf("\\n");
    }

    return 0;
}
```

## Sample Input

``` text
1 2 3
4 5 6
7 8 9
10 11 12
```

The program reads the values one by one in layer-row-column order.

## Sample Output

``` text
The 3D array is:
Layer 0:
1 2 3
4 5 6

Layer 1:
7 8 9
10 11 12
```

## Explanation of the three loops

  Loop variable   Represents      Range
  --------------- --------------- --------
  `i`             Layer / depth   0 to 1
  `j`             Row             0 to 1
  `k`             Column          0 to 2

The innermost loop changes the column first. After all columns are
processed, the row changes. After all rows in a layer are processed, the
layer changes.

## Complexity

For an array with dimensions `D × R × C`:

-   Time to read all elements: O(D × R × C).
-   Time to print all elements: O(D × R × C).
-   Array storage: O(D × R × C) integers.
-   Auxiliary space apart from the array: O(1).

------------------------------------------------------------------------

# Q12. Define Sparse Matrix. What Are Its Advantages?

## Definition

A **sparse matrix** is a matrix in which most of the elements are zero
and only a relatively small number of elements are non-zero.

There is no single universal percentage that defines a matrix as sparse;
it depends on the application and storage method.

## Example

Consider the following 4 × 5 matrix:

``` text
0  0  0  0  9
0  8  0  0  0
0  0  0  6  0
5  0  0  0  0
```

Total elements = 4 × 5 = 20.

Non-zero elements = 4.

Zero elements = 16.

Since most elements are zero, this is a sparse matrix.

## Advantages of sparse matrix representation

1.  **Memory saving:** Stores only non-zero values and their positions
    rather than every zero.
2.  **Efficient processing:** Operations can skip zero values in
    suitable sparse algorithms.
3.  **Reduced storage:** Useful for matrices with a large number of rows
    and columns but few non-zero entries.
4.  **Suitable for large applications:** Used in graph algorithms,
    scientific computing and machine learning.
5.  **Efficient matrix operations:** Specialized algorithms can operate
    only on stored non-zero values.

## Applications

-   Graph adjacency matrices for sparse graphs.
-   Scientific and engineering simulations.
-   Recommendation systems.
-   Information retrieval.
-   Machine learning and numerical computing.

------------------------------------------------------------------------

# Q13. How Is a Sparse Matrix Represented in Memory? Give One Example

A sparse matrix can be represented in several ways. A common
introductory representation is the **three-column (triplet)
representation**, also called coordinate-list representation.

Instead of storing every matrix element, it stores only non-zero
elements along with their row and column indices.

## 1. Triplet representation

Each non-zero element is represented using three values:

1.  Row index.
2.  Column index.
3.  Non-zero value.

The first row of the triplet table commonly stores metadata:

-   Number of rows in the original matrix.
-   Number of columns in the original matrix.
-   Number of non-zero elements.

## 2. Example

Original matrix (4 × 5):

``` text
0  0  0  0  9
0  8  0  0  0
0  0  0  6  0
5  0  0  0  0
```

There are 4 non-zero elements.

### Triplet representation (0-based indices)

    Row index   Column index   Value
  ----------- -------------- -------
            4              5       4
            0              4       9
            1              1       8
            2              3       6
            3              0       5

The first row `(4, 5, 4)` means:

-   Original matrix has 4 rows.
-   Original matrix has 5 columns.
-   It has 4 non-zero values.

The remaining rows store the non-zero entries.

## 3. Memory comparison

For an `m × n` matrix with `t` non-zero values:

-   Ordinary representation stores `m × n` values.
-   Triplet representation stores approximately `3 × (t + 1)` values,
    including the metadata row.

Triplet representation can save memory when the matrix contains
sufficiently few non-zero values.

## 4. Other representations

-   **Compressed Sparse Row (CSR):** Stores non-zero values, their
    column indices and row-pointer information.
-   **Compressed Sparse Column (CSC):** Stores non-zero values, their
    row indices and column-pointer information.
-   **Linked representation:** Stores non-zero elements in linked nodes
    containing row, column and value information.

**Exam point:** For introductory array-based questions, the three-column
triplet representation is commonly expected unless another
representation is specified.

------------------------------------------------------------------------

# Q14. C Program: Convert a 2D Sparse Matrix into Row-Column-Value Array Representation

## Problem

Write a C program to read a 2D matrix of size `m × n` and represent it
using a triplet array containing:

-   Row index.
-   Column index.
-   Value.

Only non-zero elements are stored.

## Example

Input matrix:

``` text
0 0 0 0 9
0 8 0 0 0
0 0 0 6 0
5 0 0 0 0
```

Expected triplet representation:

``` text
Row  Col  Value
 4    5     4     <- metadata: rows, columns, non-zero count
 0    4     9
 1    1     8
 2    3     6
 3    0     5
```

## C Program

``` c
#include <stdio.h>

#define MAX 100

int main(void) {
    int matrix[MAX][MAX];
    int triplet[MAX * MAX + 1][3];

    int m, n;
    int i, j;
    int nonZero = 0;
    int k = 1;

    printf("Enter number of rows and columns: ");
    if (scanf("%d %d", &m, &n) != 2 ||
        m <= 0 || n <= 0 || m > MAX || n > MAX) {
        printf("Invalid matrix dimensions.\\n");
        return 1;
    }

    printf("Enter matrix elements:\\n");

    // Read the original matrix
    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
            if (scanf("%d", &matrix[i][j]) != 1) {
                printf("Invalid input.\\n");
                return 1;
            }

            if (matrix[i][j] != 0) {
                nonZero++;
            }
        }
    }

    // Store matrix metadata in the first triplet row
    triplet[0][0] = m;
    triplet[0][1] = n;
    triplet[0][2] = nonZero;

    // Store only non-zero elements
    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
            if (matrix[i][j] != 0) {
                triplet[k][0] = i;
                triplet[k][1] = j;
                triplet[k][2] = matrix[i][j];
                k++;
            }
        }
    }

    // Display triplet representation
    printf("\\nTriplet Representation:\\n");
    printf("Row\\tColumn\\tValue\\n");

    for (i = 0; i <= nonZero; i++) {
        printf("%d\\t%d\\t%d\\n",
               triplet[i][0],
               triplet[i][1],
               triplet[i][2]);
    }

    return 0;
}
```

## Sample Input

``` text
Enter number of rows and columns: 4 5
Enter matrix elements:
0 0 0 0 9
0 8 0 0 0
0 0 0 6 0
5 0 0 0 0
```

## Sample Output

``` text
Triplet Representation:
Row     Column  Value
4       5       4
0       4       9
1       1       8
2       3       6
3       0       5
```

## Explanation of the program

### 1. Original matrix

``` c
int matrix[MAX][MAX];
```

Stores the complete matrix entered by the user.

### 2. Triplet array

``` c
int triplet[MAX * MAX + 1][3];
```

Each triplet row stores three values: row index, column index and value.
One extra row is reserved for metadata.

### 3. Counting non-zero elements

``` c
if (matrix[i][j] != 0) {
    nonZero++;
}
```

Counts how many elements are non-zero.

### 4. Storing metadata

``` c
triplet[0][0] = m;
triplet[0][1] = n;
triplet[0][2] = nonZero;
```

Stores the original dimensions and the number of non-zero elements in
the first row.

### 5. Storing non-zero values

``` c
if (matrix[i][j] != 0) {
    triplet[k][0] = i;
    triplet[k][1] = j;
    triplet[k][2] = matrix[i][j];
    k++;
}
```

For every non-zero element, the program stores its row index, column
index and value.

### 6. Printing the triplet array

``` c
for (i = 0; i <= nonZero; i++)
```

Prints the metadata row and all non-zero entries.

## Complexity Analysis

Let the matrix have `m` rows and `n` columns, and let `t` be the number
of non-zero elements.

-   Reading and counting non-zero values: O(m × n).
-   Converting to triplet form: O(m × n).
-   Printing triplet representation: O(t).
-   Total time: O(m × n).
-   Triplet storage: O(t + 1) rows, with 3 columns.
-   The shown program also stores the original matrix, which uses O(m
    × n) memory.

**Important:** This implementation uses fixed-size arrays for
simplicity. The declared maximum dimensions are 100 × 100.

------------------------------------------------------------------------

# Quick Revision Tables

## Array operations

  ------------------------------------------------------------------------
  Operation             Meaning                    Typical time complexity
  --------------------- --------------------- ----------------------------
  Access by index       Read or write a known                         O(1)
                        index                 

  Traversal             Visit every element                           O(n)

  Search (unsorted      Find a value                                  O(n)
  array)                                      

  Insertion at end      Add at the next free          O(1), if capacity is
                        index                                    available

  Insertion at          Shift elements right                          O(n)
  beginning                                   

  Deletion at end       Reduce logical size                           O(1)

  Deletion at beginning Shift elements left                           O(n)
  ------------------------------------------------------------------------

## Bubble Sort

  Property                Result
  ----------------------- --------
  Best time (optimized)   O(n)
  Average time            O(n²)
  Worst time              O(n²)
  Auxiliary space         O(1)
  Stable                  Yes
  In-place                Yes

## Algorithm efficiency

  Measure            What it measures
  ------------------ ----------------------------------------------------
  Time complexity    Growth in number of operations
  Space complexity   Growth in memory requirement
  Best case          Minimum work for input size n
  Average case       Expected work under a specified input distribution
  Worst case         Maximum work for input size n

## Array indexing reminder

For C arrays:

-   First element index = `0`.
-   Last element index = `N - 1`.
-   1-based position `p` corresponds to C index `p - 1`.
-   Valid insertion positions for an array of size `N` are `1` through
    `N + 1`.
-   Valid deletion positions for an array of size `N` are `1` through
    `N`.

------------------------------------------------------------------------

# Important Exam Practice

## Short-answer questions (2 marks)

1.  Define Bubble Sort.
2.  What is an Abstract Data Type?
3.  What is array traversal?
4.  Define insertion and deletion in an array.
5.  What is algorithm analysis?
6.  Define time complexity.
7.  Define space complexity.
8.  What is a time-space tradeoff?
9.  Define a multidimensional array.
10. What is a sparse matrix?
11. What is triplet representation?
12. What is the difference between an array index and position?

## Medium-answer questions (5 marks)

1.  Write the Bubble Sort algorithm and explain its working.
2.  Explain ADT with a suitable example.
3.  Write an algorithm to traverse an array.
4.  Write algorithms to insert and delete an element at a specified
    position.
5.  Explain the steps involved in algorithm analysis.
6.  Explain time and space complexity with examples.
7.  Explain the time-space tradeoff with two examples.
8.  Explain the declaration and initialization of 2D and 3D arrays.
9.  Explain sparse matrix representation using triplets.

## Long-answer / programming questions (10 marks)

1.  Write a C program to implement Bubble Sort and analyze its
    complexity.
2.  Write algorithms for array insertion and deletion with dry runs.
3.  Write a C program to read and print a 3D array.
4.  Explain sparse matrices and their advantages.
5.  Convert a given sparse matrix into triplet representation.
6.  Write a C program to convert an `m × n` matrix into triplet
    representation.

------------------------------------------------------------------------

# Final Revision Checklist

-   [ ] Explain Bubble Sort and write its algorithm.
-   [ ] Write and dry-run the Bubble Sort C program.
-   [ ] Explain ADT using Stack or Queue.
-   [ ] Write an array traversal algorithm.
-   [ ] Write array insertion algorithm and understand right shifting.
-   [ ] Write array deletion algorithm and understand left shifting.
-   [ ] Explain algorithm analysis step by step.
-   [ ] Differentiate time complexity and space complexity.
-   [ ] Explain the time-space tradeoff with two examples.
-   [ ] Declare and initialize 2D and 3D arrays in C.
-   [ ] Write a C program to read and print a 3D array.
-   [ ] Define sparse matrix and state its advantages.
-   [ ] Convert a sparse matrix into triplet representation by hand.
-   [ ] Write the C program for triplet representation.
-   [ ] Clearly distinguish zero-based index from one-based position.

------------------------------------------------------------------------

## Study Strategy

1.  Read the definition and understand the concept.
2.  Draw the example or table by hand.
3.  Write the algorithm without looking at the notes.
4.  Dry-run the algorithm with a small input.
5.  Write and compile the C program yourself.
6.  Explain the time and space complexity in your own words.
7.  Attempt the 2-mark, 5-mark and 10-mark questions.

> **Syllabus note:** These notes cover the 14 questions supplied. Check
> your university's official MCA syllabus and prescribed conventions
> before treating them as the complete Module I syllabus.
