# MCA IAT -- Data Structures (DS)

## Questions with Exam-Ready Answers

> **Note:** The answers are written in simple English for exam
> preparation. C programs use standard C syntax.

------------------------------------------------------------------------

## 1. Define Data Structure. Explain the classification of Data Structure.

**Definition:** A data structure is a way of organizing and storing data
in a computer so that it can be accessed, modified, and processed
efficiently.

### Classification of Data Structures

**1. Primitive Data Structures**

These are the basic data types provided by a programming language.

Examples: `int`, `char`, `float`, `double`, and pointers.

**2. Non-Primitive Data Structures**

These are formed using primitive data types. They are commonly
classified into:

-   **Linear data structures:** Elements are arranged sequentially.
    -   Array
    -   Linked list
    -   Stack
    -   Queue
-   **Non-linear data structures:** Elements are arranged hierarchically
    or as networks.
    -   Tree
    -   Graph

**Another classification based on memory allocation:**

-   **Static:** Size is generally fixed before execution, such as a
    normal array.
-   **Dynamic:** Size can grow or shrink during program execution, such
    as a linked list.

------------------------------------------------------------------------

## 2. What operations can be performed on a data structure? Explain.

The common operations performed on data structures are:

1.  **Traversal:** Visiting each element of a data structure exactly
    once to process or display it.
2.  **Insertion:** Adding a new element at a specified position.
3.  **Deletion:** Removing an existing element.
4.  **Searching:** Finding the location of a particular element.
5.  **Sorting:** Arranging elements in ascending or descending order.
6.  **Merging:** Combining two similar data structures into one.
7.  **Updating:** Changing the value of an existing element.

------------------------------------------------------------------------

## 3. What is searching? What are the different searching techniques?

**Searching** is the process of finding a particular element, called the
*key*, in a collection of data.

### Main searching techniques

1.  **Linear Search:** Checks elements one by one until the key is found
    or the collection ends. It works on both sorted and unsorted data.
2.  **Binary Search:** Compares the key with the middle element and
    repeatedly reduces the search range by half. The data must be
    sorted.

------------------------------------------------------------------------

## 4. Write the algorithm for Linear Search.

**Algorithm: Linear Search**

**Input:** Array `A` with `N` elements and a search key `KEY`.

**Output:** Position of the key if found; otherwise, `-1`.

``` text
LINEAR_SEARCH(A, N, KEY)

1. FOR i = 0 TO N - 1
2.     IF A[i] == KEY
3.         RETURN i
4.     END IF
5. END FOR
6. RETURN -1
```

**Explanation:** The algorithm checks every element from the beginning.
If an element matches the key, its index is returned. If no element
matches, it returns `-1`.

**Time complexity:** - Best case: `O(1)` - Average case: `O(n)` - Worst
case: `O(n)`

------------------------------------------------------------------------

## 5. Write the algorithm for Binary Search. Trace it and search for key 20.

Given array:

`14, 20, 45, 56, 69, 77, 90`

Key = `20`

### Algorithm: Binary Search

``` text
BINARY_SEARCH(A, N, KEY)

1. low = 0
2. high = N - 1
3. WHILE low <= high
4.     mid = (low + high) / 2
5.     IF A[mid] == KEY
6.         RETURN mid
7.     ELSE IF KEY < A[mid]
8.         high = mid - 1
9.     ELSE
10.        low = mid + 1
11.    END IF
12. END WHILE
13. RETURN -1
```

### Trace

The array is already sorted, so binary search can be applied.

  Step     Low   High   Mid   A\[Mid\] Action
  ------ ----- ------ ----- ---------- ---------------------------------
  1          0      6     3         56 20 is smaller; search left half
  2          0      2     1         20 Key found

**Result:** Key `20` is found at index `1`, which is position `2` when
counting positions from 1.

**Time complexity:** - Best case: `O(1)` - Average and worst case:
`O(log n)`

------------------------------------------------------------------------

## 6. Write a C program to search for a key element using Linear Search.

``` c
#include <stdio.h>

int main() {
    int a[100], n, key, i, found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter array elements:\n");
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    printf("Enter key to search: ");
    scanf("%d", &key);

    for (i = 0; i < n; i++) {
        if (a[i] == key) {
            printf("Element found at position %d\n", i + 1);
            found = 1;
            break;
        }
    }

    if (found == 0) {
        printf("Element not found\n");
    }

    return 0;
}
```

**Explanation:** The program compares the key with each array element.
If a match is found, it displays the position and stops searching.

------------------------------------------------------------------------

## 7. Write a C program to search for a key element using Binary Search.

**Important:** Binary search requires the array to be sorted in
ascending or descending order. This program uses ascending order.

``` c
#include <stdio.h>

int main() {
    int a[100], n, key;
    int low, high, mid, i, found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter elements in ascending order:\n");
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
            printf("Element found at position %d\n", mid + 1);
            found = 1;
            break;
        } else if (key < a[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    if (found == 0) {
        printf("Element not found\n");
    }

    return 0;
}
```

------------------------------------------------------------------------

## 8. Differentiate Linear Search and Binary Search.

  -----------------------------------------------------------------------
  Linear Search                       Binary Search
  ----------------------------------- -----------------------------------
  Checks elements one by one.         Checks the middle element and
                                      halves the search range.

  Works on sorted and unsorted data.  Requires sorted data.

  Worst-case time complexity is       Worst-case time complexity is
  `O(n)`.                             `O(log n)`.

  Suitable for small or unsorted      Suitable for larger sorted
  collections.                        collections.

  Simple to implement.                Comparatively more complex.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 9. Define Sorting. List the different sorting techniques.

**Definition:** Sorting is the process of arranging data elements in a
particular order, usually ascending or descending.

### Common sorting techniques

1.  Bubble Sort
2.  Selection Sort
3.  Insertion Sort
4.  Merge Sort
5.  Quick Sort
6.  Heap Sort
7.  Radix Sort

------------------------------------------------------------------------

## 10. Sort the array using Bubble Sort.

Given array:

`10, 56, 33, 78, 21, 45, 15, 100`

**Bubble Sort:** It repeatedly compares adjacent elements and swaps them
if they are in the wrong order.

### Pass-wise result (ascending order)

  Pass      Array after the pass
  --------- ---------------------------------
  Initial   10, 56, 33, 78, 21, 45, 15, 100
  1         10, 33, 56, 21, 45, 15, 78, 100
  2         10, 33, 21, 45, 15, 56, 78, 100
  3         10, 21, 33, 15, 45, 56, 78, 100
  4         10, 21, 15, 33, 45, 56, 78, 100
  5         10, 15, 21, 33, 45, 56, 78, 100

**Final sorted array:**

`10, 15, 21, 33, 45, 56, 78, 100`

------------------------------------------------------------------------

## 11. Write the algorithm for Bubble Sort.

``` text
BUBBLE_SORT(A, N)

1. FOR i = 0 TO N - 2
2.     FOR j = 0 TO N - 2 - i
3.         IF A[j] > A[j + 1]
4.             TEMP = A[j]
5.             A[j] = A[j + 1]
6.             A[j + 1] = TEMP
7.         END IF
8.     END FOR
9. END FOR
```

**Explanation:** Adjacent elements are compared and swapped when they
are in the wrong order. After each pass, the largest unsorted element
moves to its correct position at the end.

**Time complexity:** - Basic version: Best, average, and worst cases are
`O(n²)`. - Optimized version with a swap flag: Best case is `O(n)`;
average and worst cases are `O(n²)`.

------------------------------------------------------------------------

## 12. Write a C program to implement Bubble Sort.

``` c
#include <stdio.h>

int main() {
    int a[100], n, i, j, temp;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter array elements:\n");
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                temp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = temp;
            }
        }
    }

    printf("Sorted array:\n");
    for (i = 0; i < n; i++) {
        printf("%d ", a[i]);
    }

    return 0;
}
```

------------------------------------------------------------------------

## 13. What is Abstract Data Type (ADT)?

An **Abstract Data Type (ADT)** is a logical description of a data type
that defines the data and the operations that can be performed on it,
without specifying how those operations are implemented.

**Examples:** - **Stack ADT:** `push()`, `pop()`, `peek()` - **Queue
ADT:** `enqueue()`, `dequeue()`, `front()` - **List ADT:** `insert()`,
`delete()`, `search()`

**Key point:** ADT describes *what operations are performed*, while the
implementation describes *how they are performed*.

------------------------------------------------------------------------

## 14. Write an algorithm to traverse an array of N elements.

**Algorithm: Array Traversal**

``` text
TRAVERSE(A, N)

1. FOR i = 0 TO N - 1
2.     PRINT A[i]
3. END FOR
```

**Explanation:** The algorithm visits and displays each element of the
array one by one.

**Time complexity:** `O(n)`.

------------------------------------------------------------------------

## 15. Write an algorithm to insert an element at a specific position in an array.

Assume the array has enough capacity and positions are counted from `1`.

**Algorithm: INSERT(A, N, POS, ITEM)**

``` text
1. IF POS < 1 OR POS > N + 1
2.     PRINT "Invalid position"
3.     STOP
4. END IF

5. FOR i = N - 1 DOWNTO POS - 1
6.     A[i + 1] = A[i]
7. END FOR

8. A[POS - 1] = ITEM
9. N = N + 1
```

**Explanation:** Elements are shifted one position to the right,
starting from the last element. Then the new element is inserted at the
required position.

**Time complexity:** `O(n)` in the worst case.

------------------------------------------------------------------------

## 16. Write an algorithm to delete an element from a given position in an array.

Assume positions are counted from `1`.

**Algorithm: DELETE(A, N, POS)**

``` text
1. IF POS < 1 OR POS > N
2.     PRINT "Invalid position"
3.     STOP
4. END IF

5. FOR i = POS - 1 TO N - 2
6.     A[i] = A[i + 1]
7. END FOR

8. N = N - 1
```

**Explanation:** The elements after the deleted position are shifted one
position to the left. The logical size of the array is reduced by one.

**Time complexity:** `O(n)` in the worst case.

------------------------------------------------------------------------

## 17. What is algorithm analysis? Explain the steps involved in algorithm analysis.

**Definition:** Algorithm analysis is the process of evaluating an
algorithm to determine the amount of time and memory it requires as the
input size increases.

### Steps involved

1.  **Understand the problem:** Identify the input, output, and required
    task.
2.  **Identify the input size:** Determine the size of the input,
    usually represented by `n`.
3.  **Choose the basic operation:** Identify the main operation, such as
    comparison or assignment.
4.  **Count operations:** Determine how many times the basic operation
    is performed.
5.  **Analyze time complexity:** Estimate how execution time grows with
    input size.
6.  **Analyze space complexity:** Estimate the memory required by the
    algorithm.
7.  **Express the result:** Use asymptotic notations such as Big-O,
    Omega, and Theta.

------------------------------------------------------------------------

## 18. Explain the two major measures of efficiency of algorithms.

The two major measures are:

### 1. Time Complexity

Time complexity measures how the running time of an algorithm grows with
the size of the input.

Examples: - `O(1)` -- Constant time - `O(log n)` -- Logarithmic time -
`O(n)` -- Linear time - `O(n²)` -- Quadratic time

### 2. Space Complexity

Space complexity measures the amount of memory required by an algorithm
during execution.

It includes: - Memory used for input data. - Variables and temporary
storage. - Additional memory used by data structures and recursion.

**Example:** Linear search generally uses `O(1)` auxiliary space because
it needs only a fixed number of extra variables.

------------------------------------------------------------------------

## 19. What is the time-space trade-off? Give any two examples.

**Definition:** Time-space trade-off is a technique in which an
algorithm uses more memory to reduce execution time, or uses less memory
at the cost of more execution time.

### Examples

1.  **Lookup table:** Storing precomputed results in an array uses extra
    memory but allows faster access instead of recalculating each
    result.
2.  **Memoization:** Storing the results of previously solved
    subproblems uses extra memory and avoids repeated calculations,
    reducing execution time.

------------------------------------------------------------------------

## 20. How is a multidimensional array declared and initialized? Give examples.

A multidimensional array is an array containing one or more arrays. It
is used to store data in rows, columns, or higher dimensions.

### 1. Two-dimensional array

**Declaration:**

``` c
int a[2][3];
```

This creates 2 rows and 3 columns.

**Initialization:**

``` c
int a[2][3] = {
    {10, 20, 30},
    {40, 50, 60}
};
```

### 2. Three-dimensional array

**Declaration:**

``` c
int b[2][2][3];
```

**Initialization:**

``` c
int b[2][2][3] = {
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

**General syntax:**

``` c
data_type array_name[size1][size2][size3];
```

------------------------------------------------------------------------

## 21. Write a C program to read and print elements in a 3-dimensional array.

``` c
#include <stdio.h>

int main() {
    int a[2][2][3];
    int i, j, k;

    printf("Enter 12 elements:\n");

    for (i = 0; i < 2; i++) {
        for (j = 0; j < 2; j++) {
            for (k = 0; k < 3; k++) {
                scanf("%d", &a[i][j][k]);
            }
        }
    }

    printf("Elements of the 3D array:\n");

    for (i = 0; i < 2; i++) {
        printf("Block %d:\n", i + 1);

        for (j = 0; j < 2; j++) {
            for (k = 0; k < 3; k++) {
                printf("%d ", a[i][j][k]);
            }
            printf("\n");
        }
    }

    return 0;
}
```

**Explanation:** Three nested loops are used. The first loop handles
blocks, the second handles rows, and the third handles columns.

------------------------------------------------------------------------

## 22. Define Sparse Matrix. What are its advantages?

**Definition:** A sparse matrix is a matrix in which most of the
elements are zero and only a small number of elements are non-zero.

### Example

``` text
0  0  5
0  0  0
8  0  0
```

This is a 3 × 3 sparse matrix because most of its elements are zero.

### Advantages

1.  Saves memory by storing only non-zero elements.
2.  Reduces unnecessary processing of zero values.
3.  Can improve performance for suitable matrix operations.
4.  Useful in graph representation, scientific computing, and large
    systems with sparse data.

------------------------------------------------------------------------

## 23. How is a sparse matrix represented in memory? Give one example.

A sparse matrix can be represented using **3-tuple (triplet)
representation**. In this method, only non-zero elements are stored
along with their row and column positions.

The first row stores: - Total number of rows. - Total number of
columns. - Total number of non-zero elements.

Each following row stores: - Row index. - Column index. - Non-zero
value.

### Example matrix

``` text
0  0  5
0  0  0
8  0  3
```

### Triplet representation (0-based indexing)

    Row   Column   Value
  ----- -------- -------
      3        3       3
      0        2       5
      2        0       8
      2        2       3

**Explanation:** The first row `(3, 3, 3)` means the original matrix has
3 rows, 3 columns, and 3 non-zero elements. The remaining rows store the
positions and values of those non-zero elements.

------------------------------------------------------------------------

## 24. Write a C program to represent a 2D sparse matrix of size m × n using array representation with row, column, and value.

The following program reads a matrix and stores its non-zero elements in
triplet form.

``` c
#include <stdio.h>

int main() {
    int a[20][20];
    int sparse[401][3];
    int m, n, i, j, k = 1;

    printf("Enter number of rows and columns: ");
    scanf("%d %d", &m, &n);

    if (m <= 0 || n <= 0 || m > 20 || n > 20) {
        printf("Invalid matrix size\n");
        return 0;
    }

    printf("Enter matrix elements:\n");

    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
            scanf("%d", &a[i][j]);
        }
    }

    /* Store matrix dimensions in the first row */
    sparse[0][0] = m;
    sparse[0][1] = n;

    /* Store only non-zero elements */
    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
            if (a[i][j] != 0) {
                sparse[k][0] = i;
                sparse[k][1] = j;
                sparse[k][2] = a[i][j];
                k++;
            }
        }
    }

    sparse[0][2] = k - 1;

    printf("\nSparse matrix in triplet representation:\n");
    printf("Row\tColumn\tValue\n");

    for (i = 0; i < k; i++) {
        if (i == 0) {
            printf("%d\t%d\t%d\n",
                   sparse[i][0], sparse[i][1], sparse[i][2]);
        } else {
            printf("%d\t%d\t%d\n",
                   sparse[i][0], sparse[i][1], sparse[i][2]);
        }
    }

    return 0;
}
```

**Explanation:**

1.  Read the number of rows and columns.
2.  Read all matrix elements.
3.  Store the matrix dimensions in the first row of the triplet array.
4.  Check every element of the original matrix.
5.  If an element is non-zero, store its row index, column index, and
    value.
6.  Display the triplet representation.

**Note:** This program uses 0-based indexing for row and column
positions. The first triplet row stores the matrix dimensions and the
number of non-zero elements.

------------------------------------------------------------------------

# Quick Revision -- Important Complexities

  Algorithm                   Best Case   Average Case   Worst Case
  ------------------------- ----------- -------------- ------------
  Linear Search                    O(1)           O(n)         O(n)
  Binary Search                    O(1)       O(log n)     O(log n)
  Bubble Sort (basic)             O(n²)          O(n²)        O(n²)
  Bubble Sort (optimized)          O(n)          O(n²)        O(n²)

## Last-Minute Exam Checklist

-   [ ] Data structure definition and classification
-   [ ] Basic operations on data structures
-   [ ] Linear and binary search algorithms
-   [ ] Binary search trace for key 20
-   [ ] C programs for searching
-   [ ] Linear search vs binary search
-   [ ] Sorting techniques and Bubble Sort trace
-   [ ] Bubble Sort algorithm and C program
-   [ ] Abstract Data Type (ADT)
-   [ ] Array traversal, insertion, and deletion
-   [ ] Algorithm analysis and efficiency measures
-   [ ] Time-space trade-off
-   [ ] 2D and 3D arrays
-   [ ] Sparse matrix and triplet representation
-   [ ] C program for sparse matrix representation
