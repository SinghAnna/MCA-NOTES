# 💻 8CSGC6601 – Advanced Data Structures using C and Lab
### Code-Only Practice Guide (Module I & Module II)

> **Scope:** Only the **algorithm + C program** questions from the question bank, with traces, sample I/O, and complexity.
> **Theory questions** (Q1–3, 8, 9, 13, 17–19, 22, 25, 27–33) are intentionally skipped. Ask if you want those too.
> **Compile & run:**
> ```bash
> gcc program.c -o program -Wall
> ./program          # Linux / macOS
> program.exe        # Windows
> ```

---

## 📑 Index

| Module | Q.No | Topic |
|:--:|:--:|---|
| I | 4 | Algorithm – Linear Search |
| I | 5 | Algorithm – Binary Search + Trace (key = 20) |
| I | 6 | C Program – Linear Search |
| I | 7 | C Program – Binary Search |
| I | 10 | Bubble Sort Trace (10,56,33,78,21,45,15,100) |
| I | 11 | Algorithm – Bubble Sort |
| I | 12 | C Program – Bubble Sort |
| I | 14 | Algorithm + Code – Array Traversal |
| I | 15 | Algorithm + Code – Array Insertion |
| I | 16 | Algorithm + Code – Array Deletion |
| I | 20 | Multi-dimensional Array Declaration & Initialisation |
| I | 21 | C Program – 3-D Array Read & Print |
| I | 24 | C Program – Sparse Matrix (Triplet Representation) |
| II | 26 | Memory Management Functions in C |
| II | 34 | Algorithm + Code – Count Nodes |
| II | 35 | Algorithm + Code – Traverse |
| II | 36 | Algorithm + Code – Insert (Begin / End / After Node) |
| II | 37 | Algorithm + Code – Delete (Begin / End / Key) |
| II | 38 | Algorithm + Code – Search |
| II | – | Complete Menu-Driven Singly Linked List Program |
| II | – | Bonus: Reverse, Doubly & Circular Linked List |

---

# MODULE I

---

## Q4. Algorithm for Linear Search

**Idea:** Compare the key with each element one by one from the first to the last until a match is found or the array ends.

```
Algorithm LINEAR_SEARCH(A, N, KEY)
Input : Array A with N elements, KEY to search
Output: Position of KEY, or "not found"

Step 1: Start
Step 2: Set I = 0, FOUND = 0
Step 3: Repeat Steps 4 and 5 while I < N
Step 4:     If A[I] == KEY then
                Print "Found at position I+1"
                Set FOUND = 1
                Go to Step 7
            End If
Step 5:     I = I + 1
Step 6: End Loop
Step 7: If FOUND == 0 then Print "KEY not found"
Step 8: Stop
```

| Case | Time |
|---|---|
| Best | O(1) – key at first position |
| Average / Worst | O(n) |
| Space | O(1) |

---

## Q5. Algorithm for Binary Search + Trace

**Precondition:** The array **must be sorted**.
**Idea:** Compare KEY with the middle element; discard half of the array each step.

```
Algorithm BINARY_SEARCH(A, N, KEY)
Input : Sorted array A[0..N-1], KEY to search
Output: Index of KEY, or "not found"

Step 1: Start
Step 2: Set LOW = 0, HIGH = N - 1, FOUND = 0
Step 3: Repeat Steps 4 to 7 while LOW <= HIGH
Step 4:     MID = (LOW + HIGH) / 2          (integer division)
Step 5:     If A[MID] == KEY then
                Print "Found at position MID+1"
                FOUND = 1
                Go to Step 8
Step 6:     Else if KEY < A[MID] then HIGH = MID - 1
Step 7:     Else LOW = MID + 1
Step 8: If FOUND == 0 then Print "KEY not found"
Step 9: Stop
```

### 🔍 Trace: Search **KEY = 20** in `14, 20, 45, 56, 69, 77, 90`

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Value | 14 | 20 | 45 | 56 | 69 | 77 | 90 |

| Iteration | LOW | HIGH | MID = (LOW+HIGH)/2 | A[MID] | Comparison | Action |
|:--:|:--:|:--:|:--:|:--:|---|---|
| 1 | 0 | 6 | 3 | 56 | 20 < 56 | HIGH = MID − 1 = 2 |
| 2 | 0 | 2 | 1 | 20 | 20 == 20 | **Found** ✅ |

**Result:** Key **20** found at **index 1** (position **2**) in just **2 comparisons**.

| Case | Time |
|---|---|
| Best | O(1) |
| Average / Worst | O(log n) |
| Space | O(1) iterative, O(log n) recursive |

---

## Q6. C Program – Linear Search

```c
#include <stdio.h>

int main() {
    int a[100], n, key, i, found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n <= 0 || n > 100) {
        printf("Invalid size! (1 to 100)\n");
        return 1;
    }

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter the key element to search: ");
    scanf("%d", &key);

    for (i = 0; i < n; i++) {
        if (a[i] == key) {
            printf("Element %d found at position %d (index %d)\n", key, i + 1, i);
            found = 1;
            break;
        }
    }

    if (!found)
        printf("Element %d not found in the array\n", key);

    return 0;
}
```

**Sample Output**
```
Enter number of elements: 5
Enter 5 elements:
12 45 7 89 23
Enter the key element to search: 89
Element 89 found at position 4 (index 3)
```

### ➕ Variation A – Using a function

```c
#include <stdio.h>

int linearSearch(int a[], int n, int key) {
    for (int i = 0; i < n; i++)
        if (a[i] == key)
            return i;          // index of key
    return -1;                 // not found
}

int main() {
    int a[] = {12, 45, 7, 89, 23};
    int n = sizeof(a) / sizeof(a[0]);
    int key = 7;

    int idx = linearSearch(a, n, key);
    if (idx != -1)
        printf("Found at index %d\n", idx);
    else
        printf("Not found\n");
    return 0;
}
```

### ➕ Variation B – Find ALL occurrences

```c
#include <stdio.h>

int main() {
    int a[] = {5, 3, 5, 8, 5, 2};
    int n = sizeof(a) / sizeof(a[0]), key = 5, count = 0;

    for (int i = 0; i < n; i++) {
        if (a[i] == key) {
            printf("Found at index %d\n", i);
            count++;
        }
    }
    printf("Total occurrences: %d\n", count);
    return 0;
}
```

### ➕ Variation C – Recursive

```c
#include <stdio.h>

int linearSearchRec(int a[], int i, int n, int key) {
    if (i == n) return -1;
    if (a[i] == key) return i;
    return linearSearchRec(a, i + 1, n, key);
}

int main() {
    int a[] = {10, 20, 30, 40};
    int r = linearSearchRec(a, 0, 4, 30);
    printf(r == -1 ? "Not found\n" : "Found at index %d\n", r);
    return 0;
}
```

---

## Q7. C Program – Binary Search

```c
#include <stdio.h>

int main() {
    int a[100], n, key, i;
    int low, high, mid, found = 0;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements in SORTED (ascending) order:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter the key element to search: ");
    scanf("%d", &key);

    low = 0;
    high = n - 1;

    while (low <= high) {
        mid = low + (high - low) / 2;     // avoids integer overflow

        if (a[mid] == key) {
            printf("Element %d found at position %d (index %d)\n", key, mid + 1, mid);
            found = 1;
            break;
        } else if (key < a[mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    if (!found)
        printf("Element %d not found\n", key);

    return 0;
}
```

**Sample Output** (matches the Q5 trace)
```
Enter number of elements: 7
Enter 7 elements in SORTED (ascending) order:
14 20 45 56 69 77 90
Enter the key element to search: 20
Element 20 found at position 2 (index 1)
```

### ➕ Variation A – Recursive Binary Search

```c
#include <stdio.h>

int binarySearch(int a[], int low, int high, int key) {
    if (low > high)
        return -1;

    int mid = low + (high - low) / 2;

    if (a[mid] == key)
        return mid;
    else if (key < a[mid])
        return binarySearch(a, low, mid - 1, key);
    else
        return binarySearch(a, mid + 1, high, key);
}

int main() {
    int a[] = {14, 20, 45, 56, 69, 77, 90};
    int n = sizeof(a) / sizeof(a[0]);
    int key = 77;

    int r = binarySearch(a, 0, n - 1, key);
    if (r == -1) printf("Not found\n");
    else         printf("Found at index %d\n", r);
    return 0;
}
```

### ➕ Variation B – Binary search that prints every step (great for lab viva)

```c
#include <stdio.h>

int main() {
    int a[] = {14, 20, 45, 56, 69, 77, 90};
    int n = 7, key = 20, low = 0, high = n - 1, mid, step = 1;

    printf("Step | LOW | HIGH | MID | A[MID]\n");
    while (low <= high) {
        mid = (low + high) / 2;
        printf("%4d | %3d | %4d | %3d | %d\n", step++, low, high, mid, a[mid]);

        if (a[mid] == key) {
            printf("Key %d found at index %d\n", key, mid);
            return 0;
        } else if (key < a[mid])
            high = mid - 1;
        else
            low = mid + 1;
    }
    printf("Key %d not found\n", key);
    return 0;
}
```

Output:
```
Step | LOW | HIGH | MID | A[MID]
   1 |   0 |    6 |   3 | 56
   2 |   0 |    2 |   1 | 20
Key 20 found at index 1
```

---

## Q10. Bubble Sort Trace

**Array:** `10, 56, 33, 78, 21, 45, 15, 100` (n = 8, ascending order)

**Pass 1** (largest "bubbles" to the end)

| Comparison | Action | Array after |
|---|---|---|
| 10 vs 56 | no swap | 10 56 33 78 21 45 15 100 |
| 56 vs 33 | **swap** | 10 33 56 78 21 45 15 100 |
| 56 vs 78 | no swap | 10 33 56 78 21 45 15 100 |
| 78 vs 21 | **swap** | 10 33 56 21 78 45 15 100 |
| 78 vs 45 | **swap** | 10 33 56 21 45 78 15 100 |
| 78 vs 15 | **swap** | 10 33 56 21 45 15 78 100 |
| 78 vs 100 | no swap | 10 33 56 21 45 15 78 100 |

**Pass 2**

| Comparison | Action | Array after |
|---|---|---|
| 10 vs 33 | no swap | 10 33 56 21 45 15 78 100 |
| 33 vs 56 | no swap | 10 33 56 21 45 15 78 100 |
| 56 vs 21 | **swap** | 10 33 21 56 45 15 78 100 |
| 56 vs 45 | **swap** | 10 33 21 45 56 15 78 100 |
| 56 vs 15 | **swap** | 10 33 21 45 15 56 78 100 |
| 56 vs 78 | no swap | 10 33 21 45 15 56 78 100 |

**Pass 3**

| Comparison | Action | Array after |
|---|---|---|
| 10 vs 33 | no swap | 10 33 21 45 15 56 78 100 |
| 33 vs 21 | **swap** | 10 21 33 45 15 56 78 100 |
| 33 vs 45 | no swap | 10 21 33 45 15 56 78 100 |
| 45 vs 15 | **swap** | 10 21 33 15 45 56 78 100 |
| 45 vs 56 | no swap | 10 21 33 15 45 56 78 100 |

**Pass 4**

| Comparison | Action | Array after |
|---|---|---|
| 10 vs 21 | no swap | 10 21 33 15 45 56 78 100 |
| 21 vs 33 | no swap | 10 21 33 15 45 56 78 100 |
| 33 vs 15 | **swap** | 10 21 15 33 45 56 78 100 |
| 33 vs 45 | no swap | 10 21 15 33 45 56 78 100 |

**Pass 5**

| Comparison | Action | Array after |
|---|---|---|
| 10 vs 21 | no swap | 10 21 15 33 45 56 78 100 |
| 21 vs 15 | **swap** | 10 15 21 33 45 56 78 100 |
| 21 vs 33 | no swap | 10 15 21 33 45 56 78 100 |

**Pass 6** – no swaps at all → array is sorted, stop early (optimised bubble sort).

### Summary of array after each pass

| Pass | Array |
|:--:|---|
| Initial | 10 56 33 78 21 45 15 100 |
| 1 | 10 33 56 21 45 15 78 100 |
| 2 | 10 33 21 45 15 56 78 100 |
| 3 | 10 21 33 15 45 56 78 100 |
| 4 | 10 21 15 33 45 56 78 100 |
| 5 | 10 15 21 33 45 56 78 100 |
| 6 (no swap) | ✅ **10 15 21 33 45 56 78 100** |

---

## Q11. Algorithm for Bubble Sort

```
Algorithm BUBBLE_SORT(A, N)
Input : Array A with N elements
Output: A sorted in ascending order

Step 1: Start
Step 2: Repeat Steps 3 to 7 for I = 0 to N-2
Step 3:     Set SWAPPED = 0
Step 4:     Repeat Steps 5 and 6 for J = 0 to N-I-2
Step 5:         If A[J] > A[J+1] then
                    TEMP = A[J]
                    A[J] = A[J+1]
                    A[J+1] = TEMP
                    SWAPPED = 1
                End If
Step 6:     End inner loop
Step 7:     If SWAPPED == 0 then Go to Step 8     (already sorted)
Step 8: Print sorted array A
Step 9: Stop
```

| Case | Time |
|---|---|
| Best (already sorted, with SWAPPED flag) | O(n) |
| Average / Worst | O(n²) |
| Space | O(1) |
| Stable? | Yes |
| In-place? | Yes |

---

## Q12. C Program – Bubble Sort

```c
#include <stdio.h>

int main() {
    int a[100], n, i, j, temp, swapped;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    for (i = 0; i < n - 1; i++) {
        swapped = 0;
        for (j = 0; j < n - i - 1; j++) {
            if (a[j] > a[j + 1]) {
                temp     = a[j];
                a[j]     = a[j + 1];
                a[j + 1] = temp;
                swapped  = 1;
            }
        }
        if (swapped == 0)       // no swaps in this pass => already sorted
            break;
    }

    printf("Sorted array (ascending): ");
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    printf("\n");

    return 0;
}
```

**Sample Output**
```
Enter number of elements: 8
Enter 8 elements:
10 56 33 78 21 45 15 100
Sorted array (ascending): 10 15 21 33 45 56 78 100
```

### ➕ Variation A – Print the array after every pass (shows the Q10 trace)

```c
#include <stdio.h>

void printArray(int a[], int n) {
    for (int i = 0; i < n; i++) printf("%4d", a[i]);
    printf("\n");
}

int main() {
    int a[] = {10, 56, 33, 78, 21, 45, 15, 100};
    int n = sizeof(a) / sizeof(a[0]);

    printf("Initial : "); printArray(a, n);

    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;
        for (int j = 0; j < n - i - 1; j++) {
            if (a[j] > a[j + 1]) {
                int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
                swapped = 1;
            }
        }
        printf("Pass %d  : ", i + 1); printArray(a, n);
        if (!swapped) break;
    }
    return 0;
}
```

### ➕ Variation B – Descending order (change one operator)

```c
if (a[j] < a[j + 1]) {      // '<' instead of '>'
    int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
}
```

### ➕ Variation C – Bubble sort using a function

```c
void bubbleSort(int a[], int n) {
    for (int i = 0; i < n - 1; i++)
        for (int j = 0; j < n - i - 1; j++)
            if (a[j] > a[j + 1]) {
                int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
            }
}
```

---

## Q14. Traverse an Array of N Elements

```
Algorithm TRAVERSE(A, N)
Step 1: Start
Step 2: Set I = 0
Step 3: Repeat Steps 4 and 5 while I < N
Step 4:     Process (print) A[I]
Step 5:     I = I + 1
Step 6: Stop
```
**Time:** O(n)

```c
#include <stdio.h>

int main() {
    int a[100], n, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Array elements are:\n");
    for (i = 0; i < n; i++)
        printf("A[%d] = %d\n", i, a[i]);

    return 0;
}
```

---

## Q15. Insert an Element at a Specific Position in an Array

```
Algorithm INSERT(A, N, POS, ITEM)
Input : Array A with N elements, POS (1-based), ITEM
Step 1: Start
Step 2: If POS < 1 or POS > N+1 then Print "Invalid position"; Stop
Step 3: If N == MAX then Print "Overflow"; Stop
Step 4: Set I = N - 1
Step 5: Repeat while I >= POS - 1
            A[I+1] = A[I]          (shift right)
            I = I - 1
Step 6: A[POS-1] = ITEM
Step 7: N = N + 1
Step 8: Stop
```
**Time:** O(n) (shifting)

```c
#include <stdio.h>
#define MAX 100

int main() {
    int a[MAX], n, i, pos, item;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter element to insert: ");
    scanf("%d", &item);
    printf("Enter position (1 to %d): ", n + 1);
    scanf("%d", &pos);

    if (n >= MAX) {
        printf("Array overflow!\n");
        return 1;
    }
    if (pos < 1 || pos > n + 1) {
        printf("Invalid position!\n");
        return 1;
    }

    for (i = n - 1; i >= pos - 1; i--)
        a[i + 1] = a[i];          // shift elements to the right

    a[pos - 1] = item;
    n++;

    printf("Array after insertion:\n");
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    printf("\n");

    return 0;
}
```

**Sample Output**
```
Enter number of elements: 5
Enter 5 elements:
10 20 30 40 50
Enter element to insert: 25
Enter position (1 to 6): 3
Array after insertion:
10 20 25 30 40 50
```

---

## Q16. Delete an Element from a Given Position in an Array

```
Algorithm DELETE(A, N, POS)
Step 1: Start
Step 2: If N == 0 then Print "Underflow"; Stop
Step 3: If POS < 1 or POS > N then Print "Invalid position"; Stop
Step 4: ITEM = A[POS-1]
Step 5: Set I = POS - 1
Step 6: Repeat while I < N - 1
            A[I] = A[I+1]          (shift left)
            I = I + 1
Step 7: N = N - 1
Step 8: Print ITEM as deleted
Step 9: Stop
```
**Time:** O(n)

```c
#include <stdio.h>

int main() {
    int a[100], n, i, pos, item;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    if (n == 0) {
        printf("Array underflow!\n");
        return 1;
    }

    printf("Enter %d elements:\n", n);
    for (i = 0; i < n; i++)
        scanf("%d", &a[i]);

    printf("Enter position to delete (1 to %d): ", n);
    scanf("%d", &pos);

    if (pos < 1 || pos > n) {
        printf("Invalid position!\n");
        return 1;
    }

    item = a[pos - 1];
    for (i = pos - 1; i < n - 1; i++)
        a[i] = a[i + 1];          // shift elements to the left
    n--;

    printf("Deleted element: %d\n", item);
    printf("Array after deletion:\n");
    for (i = 0; i < n; i++)
        printf("%d ", a[i]);
    printf("\n");

    return 0;
}
```

**Sample Output**
```
Enter number of elements: 5
Enter 5 elements:
10 20 30 40 50
Enter position to delete (1 to 5): 2
Deleted element: 20
Array after deletion:
10 30 40 50
```

### ➕ Combined Menu-Driven Array Operations (Traverse / Insert / Delete)

```c
#include <stdio.h>
#define MAX 100

int a[MAX], n = 0;

void display() {
    if (n == 0) { printf("Array is empty\n"); return; }
    printf("Array: ");
    for (int i = 0; i < n; i++) printf("%d ", a[i]);
    printf("\n");
}

void insertAt(int pos, int item) {
    if (n >= MAX)            { printf("Overflow!\n");         return; }
    if (pos < 1 || pos > n+1){ printf("Invalid position!\n"); return; }
    for (int i = n - 1; i >= pos - 1; i--) a[i + 1] = a[i];
    a[pos - 1] = item;
    n++;
}

void deleteAt(int pos) {
    if (n == 0)              { printf("Underflow!\n");        return; }
    if (pos < 1 || pos > n)  { printf("Invalid position!\n"); return; }
    printf("Deleted: %d\n", a[pos - 1]);
    for (int i = pos - 1; i < n - 1; i++) a[i] = a[i + 1];
    n--;
}

int main() {
    int ch, pos, item;
    do {
        printf("\n1.Insert 2.Delete 3.Display 4.Exit\nChoice: ");
        scanf("%d", &ch);
        switch (ch) {
            case 1: printf("Position & item: "); scanf("%d %d", &pos, &item); insertAt(pos, item); break;
            case 2: printf("Position: "); scanf("%d", &pos); deleteAt(pos); break;
            case 3: display(); break;
            case 4: printf("Bye!\n"); break;
            default: printf("Invalid choice\n");
        }
    } while (ch != 4);
    return 0;
}
```

---

## Q20. Multi-Dimensional Arrays – Declaration & Initialisation

**Syntax:** `data_type name[size1][size2]...[sizeN];`

```c
#include <stdio.h>

int main() {
    /* ---------- 2-D ARRAY ---------- */

    // Declaration
    int m1[3][3];

    // Initialisation at declaration (row-wise braces – recommended)
    int m2[2][3] = { {1, 2, 3},
                     {4, 5, 6} };

    // Flat initialisation (filled row-major)
    int m3[2][3] = {1, 2, 3, 4, 5, 6};

    // First dimension may be omitted if fully initialised
    int m4[][3] = { {7, 8, 9}, {10, 11, 12}, {13, 14, 15} };

    // Partial initialisation – remaining elements become 0
    int m5[2][3] = { {1}, {4, 5} };            // {1,0,0},{4,5,0}

    // All zeros
    int m6[3][3] = {0};

    /* ---------- 3-D ARRAY ---------- */

    // 2 blocks, each 2 rows x 3 columns
    int t1[2][2][3] = {
        { {1, 2, 3},  {4, 5, 6}  },
        { {7, 8, 9},  {10, 11, 12} }
    };

    // Declare then assign
    int t2[2][2][2];
    t2[0][0][0] = 1;  t2[0][0][1] = 2;
    t2[0][1][0] = 3;  t2[0][1][1] = 4;
    t2[1][0][0] = 5;  t2[1][0][1] = 6;
    t2[1][1][0] = 7;  t2[1][1][1] = 8;

    /* ---------- Printing the 2-D array m2 ---------- */
    printf("Matrix m2:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++)
            printf("%3d", m2[i][j]);
        printf("\n");
    }

    /* ---------- Accessing elements ---------- */
    printf("m4[1][2] = %d\n", m4[1][2]);          // 12
    printf("t1[1][0][2] = %d\n", t1[1][0][2]);    // 9
    printf("t2[1][1][1] = %d\n", t2[1][1][1]);    // 8

    /* Silence unused warnings for demo */
    (void)m1; (void)m3; (void)m5; (void)m6;
    return 0;
}
```

**Output**
```
Matrix m2:
  1  2  3
  4  5  6
m4[1][2] = 12
t1[1][0][2] = 9
t2[1][1][1] = 8
```

**Memory layout:** C stores arrays in **row-major order**, so `a[i][j]` is at address `base + (i * COLS + j) * sizeof(type)`.

---

## Q21. C Program – Read and Print a 3-Dimensional Array

```c
#include <stdio.h>

#define X 2     // number of blocks (planes)
#define Y 3     // rows per block
#define Z 3     // columns per row

int main() {
    int a[X][Y][Z];
    int i, j, k;

    /* ---- READ ---- */
    printf("Enter %d elements of the 3-D array [%d][%d][%d]:\n", X * Y * Z, X, Y, Z);
    for (i = 0; i < X; i++) {
        for (j = 0; j < Y; j++) {
            for (k = 0; k < Z; k++) {
                printf("a[%d][%d][%d] = ", i, j, k);
                scanf("%d", &a[i][j][k]);
            }
        }
    }

    /* ---- PRINT ---- */
    printf("\nThe 3-D array elements are:\n");
    for (i = 0; i < X; i++) {
        printf("\nBlock %d:\n", i);
        for (j = 0; j < Y; j++) {
            for (k = 0; k < Z; k++)
                printf("%4d", a[i][j][k]);
            printf("\n");
        }
    }

    return 0;
}
```

**Sample Output (input 1 to 18)**
```
Block 0:
   1   2   3
   4   5   6
   7   8   9

Block 1:
  10  11  12
  13  14  15
  16  17  18
```

### ➕ Variation – User-defined size using a Variable Length Array (C99)

```c
#include <stdio.h>

int main() {
    int x, y, z;
    printf("Enter dimensions (x y z): ");
    scanf("%d %d %d", &x, &y, &z);

    int a[x][y][z];

    for (int i = 0; i < x; i++)
        for (int j = 0; j < y; j++)
            for (int k = 0; k < z; k++)
                scanf("%d", &a[i][j][k]);

    for (int i = 0; i < x; i++) {
        printf("Block %d:\n", i);
        for (int j = 0; j < y; j++) {
            for (int k = 0; k < z; k++)
                printf("%4d", a[i][j][k]);
            printf("\n");
        }
    }
    return 0;
}
```

---

## Q24. C Program – 2-D Sparse Matrix → Triplet (Row, Column, Value) Representation

**Triplet format:** an array with **(non-zero count + 1) rows × 3 columns**.
- **Row 0** is the header: `[total rows, total columns, number of non-zero values]`.
- Other rows store: `[row index, column index, value]`.

**Example**

```
Matrix (4 x 5)                   Triplet representation
0  0  3  0  4                    Row  Col  Value
0  0  5  7  0                      4    5     6      <- header
0  0  0  0  0                      0    2     3
0  2  6  0  0                      0    4     4
                                   1    2     5
                                   1    3     7
                                   3    1     2
                                   3    2     6
```

```c
#include <stdio.h>

#define MAX 20

int main() {
    int a[MAX][MAX];
    int sp[MAX * MAX + 1][3];       // triplet array
    int m, n, i, j, k;

    printf("Enter number of rows and columns: ");
    scanf("%d %d", &m, &n);

    if (m <= 0 || n <= 0 || m > MAX || n > MAX) {
        printf("Invalid size! (1 to %d)\n", MAX);
        return 1;
    }

    printf("Enter the matrix elements:\n");
    for (i = 0; i < m; i++)
        for (j = 0; j < n; j++)
            scanf("%d", &a[i][j]);

    /* ---- Convert to triplet form ---- */
    k = 1;                           // row 0 reserved for header
    for (i = 0; i < m; i++) {
        for (j = 0; j < n; j++) {
            if (a[i][j] != 0) {
                sp[k][0] = i;
                sp[k][1] = j;
                sp[k][2] = a[i][j];
                k++;
            }
        }
    }

    sp[0][0] = m;                    // total rows
    sp[0][1] = n;                    // total columns
    sp[0][2] = k - 1;                // total non-zero elements

    /* ---- Display ---- */
    printf("\nSparse Matrix (Triplet Representation):\n");
    printf("Row\tCol\tValue\n");
    for (i = 0; i < k; i++)
        printf("%d\t%d\t%d\n", sp[i][0], sp[i][1], sp[i][2]);

    /* ---- Memory comparison ---- */
    printf("\nOriginal storage : %d integers\n", m * n);
    printf("Triplet storage  : %d integers\n", k * 3);

    return 0;
}
```

**Sample Run**
```
Enter number of rows and columns: 4 5
Enter the matrix elements:
0 0 3 0 4
0 0 5 7 0
0 0 0 0 0
0 2 6 0 0

Sparse Matrix (Triplet Representation):
Row	Col	Value
4	5	6
0	2	3
0	4	4
1	2	5
1	3	7
3	1	2
3	2	6

Original storage : 20 integers
Triplet storage  : 21 integers
```

> 💡 Triplet form saves memory only when the matrix is **truly sparse** (number of non-zeros < `m*n/3`). In this tiny example it uses more space; for a 1000×1000 matrix with 500 non-zeros it saves enormous space.

### ➕ Bonus – Transpose of the sparse matrix (simple method)

```c
#include <stdio.h>

int main() {
    // Triplet for the 4x5 example above
    int sp[][3] = {
        {4, 5, 6},
        {0, 2, 3}, {0, 4, 4},
        {1, 2, 5}, {1, 3, 7},
        {3, 1, 2}, {3, 2, 6}
    };
    int nz = sp[0][2];
    int t[nz + 1][3];

    t[0][0] = sp[0][1];     // rows <-> cols
    t[0][1] = sp[0][0];
    t[0][2] = nz;

    int k = 1;
    for (int col = 0; col < sp[0][1]; col++) {          // go column by column
        for (int i = 1; i <= nz; i++) {
            if (sp[i][1] == col) {
                t[k][0] = sp[i][1];
                t[k][1] = sp[i][0];
                t[k][2] = sp[i][2];
                k++;
            }
        }
    }

    printf("Row\tCol\tValue\n");
    for (int i = 0; i <= nz; i++)
        printf("%d\t%d\t%d\n", t[i][0], t[i][1], t[i][2]);
    return 0;
}
```

---

# MODULE II

---

## Q26. Memory Management Functions in C (with Example for Each)

All are declared in `<stdlib.h>` and work on the **heap** (dynamic memory).

| Function | Prototype | Purpose |
|---|---|---|
| `malloc` | `void* malloc(size_t size)` | Allocates `size` bytes, **uninitialised** |
| `calloc` | `void* calloc(size_t n, size_t size)` | Allocates `n` blocks, **initialised to 0** |
| `realloc` | `void* realloc(void *ptr, size_t newsize)` | **Resizes** a previously allocated block |
| `free` | `void free(void *ptr)` | **Releases** memory back to the system |

### malloc

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n, i;
    int *p;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    p = (int *)malloc(n * sizeof(int));
    if (p == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }

    for (i = 0; i < n; i++) {
        printf("Enter element %d: ", i + 1);
        scanf("%d", &p[i]);
    }

    printf("Elements: ");
    for (i = 0; i < n; i++)
        printf("%d ", p[i]);
    printf("\n");

    free(p);
    p = NULL;
    return 0;
}
```

### calloc

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n = 5, i;
    int *p = (int *)calloc(n, sizeof(int));     // all initialised to 0

    if (p == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }

    printf("Values right after calloc: ");
    for (i = 0; i < n; i++)
        printf("%d ", p[i]);                    // 0 0 0 0 0
    printf("\n");

    free(p);
    return 0;
}
```

### realloc

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int i, *p = (int *)malloc(3 * sizeof(int));
    if (p == NULL) return 1;

    for (i = 0; i < 3; i++) p[i] = (i + 1) * 10;      // 10 20 30

    // Expand to 5 elements
    int *temp = (int *)realloc(p, 5 * sizeof(int));
    if (temp == NULL) {
        printf("Reallocation failed\n");
        free(p);
        return 1;
    }
    p = temp;                                         // safe assignment
    p[3] = 40;
    p[4] = 50;

    printf("After realloc: ");
    for (i = 0; i < 5; i++)
        printf("%d ", p[i]);                          // 10 20 30 40 50
    printf("\n");

    free(p);
    return 0;
}
```

### free

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *p = (int *)malloc(sizeof(int));
    if (p == NULL) return 1;

    *p = 99;
    printf("Value = %d\n", *p);

    free(p);        // release memory
    p = NULL;       // avoid dangling pointer

    return 0;
}
```

### Difference: malloc vs calloc

| Feature | malloc | calloc |
|---|---|---|
| Arguments | 1 (total bytes) | 2 (count, size) |
| Initial value | Garbage | Zero |
| Speed | Slightly faster | Slightly slower |

> ⚠️ **Common bugs:** memory leak (forgetting `free`), double free, use-after-free (dangling pointer), not checking for `NULL`.

---

## 🔗 Singly Linked List – Node Structure (used in Q34 – Q38)

```c
struct Node {
    int data;
    struct Node *next;
};
```

```
 head
  │
  ▼
┌──────┬──────┐   ┌──────┬──────┐   ┌──────┬──────┐
│ 10   │  ●───┼──▶│ 20   │  ●───┼──▶│ 30   │ NULL │
└──────┴──────┘   └──────┴──────┘   └──────┴──────┘
```

Helper used by all functions below:

```c
struct Node* createNode(int value) {
    struct Node *newNode = (struct Node *)malloc(sizeof(struct Node));
    if (newNode == NULL) {
        printf("Memory allocation failed\n");
        exit(1);
    }
    newNode->data = value;
    newNode->next = NULL;
    return newNode;
}
```

---

## Q34. Count the Number of Nodes in a Singly Linked List

```
Algorithm COUNT(HEAD)
Step 1: Start
Step 2: Set COUNT = 0, PTR = HEAD
Step 3: Repeat Steps 4 and 5 while PTR != NULL
Step 4:     COUNT = COUNT + 1
Step 5:     PTR = PTR -> NEXT
Step 6: Print COUNT
Step 7: Stop
```
**Time:** O(n)

```c
int countNodes(struct Node *head) {
    int count = 0;
    struct Node *ptr = head;
    while (ptr != NULL) {
        count++;
        ptr = ptr->next;
    }
    return count;
}
```

---

## Q35. Traverse a Singly Linked List

```
Algorithm TRAVERSE(HEAD)
Step 1: Start
Step 2: If HEAD == NULL then Print "List is empty"; Stop
Step 3: Set PTR = HEAD
Step 4: Repeat Steps 5 and 6 while PTR != NULL
Step 5:     Print PTR -> DATA
Step 6:     PTR = PTR -> NEXT
Step 7: Stop
```
**Time:** O(n)

```c
void traverse(struct Node *head) {
    if (head == NULL) {
        printf("List is empty\n");
        return;
    }
    struct Node *ptr = head;
    printf("List: ");
    while (ptr != NULL) {
        printf("%d -> ", ptr->data);
        ptr = ptr->next;
    }
    printf("NULL\n");
}
```

---

## Q36. Insert a Node

### (a) At the Beginning

```
Algorithm INSERT_BEGIN(HEAD, ITEM)
Step 1: Start
Step 2: Create NEWNODE; if memory not available, Print "Overflow"; Stop
Step 3: NEWNODE -> DATA = ITEM
Step 4: NEWNODE -> NEXT = HEAD
Step 5: HEAD = NEWNODE
Step 6: Stop
```
**Time:** O(1)

```c
struct Node* insertBegin(struct Node *head, int value) {
    struct Node *newNode = createNode(value);
    newNode->next = head;
    head = newNode;
    return head;
}
```

### (b) At the End

```
Algorithm INSERT_END(HEAD, ITEM)
Step 1: Start
Step 2: Create NEWNODE; NEWNODE -> DATA = ITEM; NEWNODE -> NEXT = NULL
Step 3: If HEAD == NULL then HEAD = NEWNODE; Stop
Step 4: Set PTR = HEAD
Step 5: Repeat while PTR -> NEXT != NULL
            PTR = PTR -> NEXT
Step 6: PTR -> NEXT = NEWNODE
Step 7: Stop
```
**Time:** O(n)

```c
struct Node* insertEnd(struct Node *head, int value) {
    struct Node *newNode = createNode(value);

    if (head == NULL)
        return newNode;                 // list was empty

    struct Node *ptr = head;
    while (ptr->next != NULL)
        ptr = ptr->next;

    ptr->next = newNode;
    return head;
}
```

### (c) After a Specific Node (key)

```
Algorithm INSERT_AFTER(HEAD, KEY, ITEM)
Step 1: Start
Step 2: Set PTR = HEAD
Step 3: Repeat while PTR != NULL and PTR -> DATA != KEY
            PTR = PTR -> NEXT
Step 4: If PTR == NULL then Print "Key not found"; Stop
Step 5: Create NEWNODE; NEWNODE -> DATA = ITEM
Step 6: NEWNODE -> NEXT = PTR -> NEXT
Step 7: PTR -> NEXT = NEWNODE
Step 8: Stop
```
**Time:** O(n) to find the node, O(1) to link

```c
struct Node* insertAfter(struct Node *head, int key, int value) {
    struct Node *ptr = head;

    while (ptr != NULL && ptr->data != key)
        ptr = ptr->next;

    if (ptr == NULL) {
        printf("Key %d not found. Insertion failed.\n", key);
        return head;
    }

    struct Node *newNode = createNode(value);
    newNode->next = ptr->next;          // link new node to the rest FIRST
    ptr->next = newNode;                // then link previous node to the new node
    return head;
}
```

> ⚠️ **Order of pointer changes matters:** always set `newNode->next` **before** `ptr->next`, otherwise you lose the rest of the list.

---

## Q37. Delete a Node

### (a) From the Beginning

```
Algorithm DELETE_BEGIN(HEAD)
Step 1: Start
Step 2: If HEAD == NULL then Print "Underflow"; Stop
Step 3: Set TEMP = HEAD
Step 4: HEAD = HEAD -> NEXT
Step 5: Print TEMP -> DATA as deleted
Step 6: Free(TEMP)
Step 7: Stop
```
**Time:** O(1)

```c
struct Node* deleteBegin(struct Node *head) {
    if (head == NULL) {
        printf("List is empty (Underflow)\n");
        return NULL;
    }
    struct Node *temp = head;
    head = head->next;
    printf("Deleted: %d\n", temp->data);
    free(temp);
    return head;
}
```

### (b) From the End

```
Algorithm DELETE_END(HEAD)
Step 1: Start
Step 2: If HEAD == NULL then Print "Underflow"; Stop
Step 3: If HEAD -> NEXT == NULL then          (only one node)
            Free(HEAD); HEAD = NULL; Stop
Step 4: Set PTR = HEAD, PREV = NULL
Step 5: Repeat while PTR -> NEXT != NULL
            PREV = PTR
            PTR = PTR -> NEXT
Step 6: PREV -> NEXT = NULL
Step 7: Free(PTR)
Step 8: Stop
```
**Time:** O(n)

```c
struct Node* deleteEnd(struct Node *head) {
    if (head == NULL) {
        printf("List is empty (Underflow)\n");
        return NULL;
    }

    if (head->next == NULL) {               // single node
        printf("Deleted: %d\n", head->data);
        free(head);
        return NULL;
    }

    struct Node *ptr = head, *prev = NULL;
    while (ptr->next != NULL) {
        prev = ptr;
        ptr = ptr->next;
    }

    prev->next = NULL;
    printf("Deleted: %d\n", ptr->data);
    free(ptr);
    return head;
}
```

### (c) A Specific Key Element

```
Algorithm DELETE_KEY(HEAD, KEY)
Step 1: Start
Step 2: If HEAD == NULL then Print "Underflow"; Stop
Step 3: If HEAD -> DATA == KEY then            (key in first node)
            TEMP = HEAD; HEAD = HEAD -> NEXT; Free(TEMP); Stop
Step 4: Set PTR = HEAD, PREV = NULL
Step 5: Repeat while PTR != NULL and PTR -> DATA != KEY
            PREV = PTR
            PTR = PTR -> NEXT
Step 6: If PTR == NULL then Print "Key not found"; Stop
Step 7: PREV -> NEXT = PTR -> NEXT
Step 8: Free(PTR)
Step 9: Stop
```
**Time:** O(n)

```c
struct Node* deleteKey(struct Node *head, int key) {
    if (head == NULL) {
        printf("List is empty (Underflow)\n");
        return NULL;
    }

    if (head->data == key) {                // key in the first node
        struct Node *temp = head;
        head = head->next;
        printf("Deleted: %d\n", temp->data);
        free(temp);
        return head;
    }

    struct Node *ptr = head, *prev = NULL;
    while (ptr != NULL && ptr->data != key) {
        prev = ptr;
        ptr = ptr->next;
    }

    if (ptr == NULL) {
        printf("Key %d not found\n", key);
        return head;
    }

    prev->next = ptr->next;                 // bypass the node
    printf("Deleted: %d\n", ptr->data);
    free(ptr);
    return head;
}
```

---

## Q38. Search for a Key Element in a Singly Linked List

```
Algorithm SEARCH(HEAD, KEY)
Step 1: Start
Step 2: Set PTR = HEAD, POS = 1
Step 3: Repeat Steps 4 and 5 while PTR != NULL
Step 4:     If PTR -> DATA == KEY then
                Print "Found at position POS"; Stop
Step 5:     PTR = PTR -> NEXT; POS = POS + 1
Step 6: Print "KEY not found"
Step 7: Stop
```
**Time:** O(n)

```c
int search(struct Node *head, int key) {
    struct Node *ptr = head;
    int pos = 1;

    while (ptr != NULL) {
        if (ptr->data == key)
            return pos;         // 1-based position
        ptr = ptr->next;
        pos++;
    }
    return 0;                   // not found
}
```

---

## 🧩 COMPLETE MENU-DRIVEN SINGLY LINKED LIST PROGRAM (Q34 – Q38 together)

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *next;
};

/* ---------- Helper ---------- */
struct Node* createNode(int value) {
    struct Node *newNode = (struct Node *)malloc(sizeof(struct Node));
    if (newNode == NULL) {
        printf("Memory allocation failed\n");
        exit(1);
    }
    newNode->data = value;
    newNode->next = NULL;
    return newNode;
}

/* ---------- Q34: Count ---------- */
int countNodes(struct Node *head) {
    int count = 0;
    while (head != NULL) {
        count++;
        head = head->next;
    }
    return count;
}

/* ---------- Q35: Traverse ---------- */
void traverse(struct Node *head) {
    if (head == NULL) {
        printf("List is empty\n");
        return;
    }
    printf("List: ");
    while (head != NULL) {
        printf("%d -> ", head->data);
        head = head->next;
    }
    printf("NULL\n");
}

/* ---------- Q36: Insertions ---------- */
struct Node* insertBegin(struct Node *head, int value) {
    struct Node *newNode = createNode(value);
    newNode->next = head;
    return newNode;
}

struct Node* insertEnd(struct Node *head, int value) {
    struct Node *newNode = createNode(value);
    if (head == NULL)
        return newNode;
    struct Node *ptr = head;
    while (ptr->next != NULL)
        ptr = ptr->next;
    ptr->next = newNode;
    return head;
}

struct Node* insertAfter(struct Node *head, int key, int value) {
    struct Node *ptr = head;
    while (ptr != NULL && ptr->data != key)
        ptr = ptr->next;

    if (ptr == NULL) {
        printf("Key %d not found. Insertion failed.\n", key);
        return head;
    }
    struct Node *newNode = createNode(value);
    newNode->next = ptr->next;
    ptr->next = newNode;
    return head;
}

/* ---------- Q37: Deletions ---------- */
struct Node* deleteBegin(struct Node *head) {
    if (head == NULL) {
        printf("List is empty (Underflow)\n");
        return NULL;
    }
    struct Node *temp = head;
    head = head->next;
    printf("Deleted: %d\n", temp->data);
    free(temp);
    return head;
}

struct Node* deleteEnd(struct Node *head) {
    if (head == NULL) {
        printf("List is empty (Underflow)\n");
        return NULL;
    }
    if (head->next == NULL) {
        printf("Deleted: %d\n", head->data);
        free(head);
        return NULL;
    }
    struct Node *ptr = head, *prev = NULL;
    while (ptr->next != NULL) {
        prev = ptr;
        ptr = ptr->next;
    }
    prev->next = NULL;
    printf("Deleted: %d\n", ptr->data);
    free(ptr);
    return head;
}

struct Node* deleteKey(struct Node *head, int key) {
    if (head == NULL) {
        printf("List is empty (Underflow)\n");
        return NULL;
    }
    if (head->data == key) {
        struct Node *temp = head;
        head = head->next;
        printf("Deleted: %d\n", temp->data);
        free(temp);
        return head;
    }
    struct Node *ptr = head, *prev = NULL;
    while (ptr != NULL && ptr->data != key) {
        prev = ptr;
        ptr = ptr->next;
    }
    if (ptr == NULL) {
        printf("Key %d not found\n", key);
        return head;
    }
    prev->next = ptr->next;
    printf("Deleted: %d\n", ptr->data);
    free(ptr);
    return head;
}

/* ---------- Q38: Search ---------- */
int search(struct Node *head, int key) {
    int pos = 1;
    while (head != NULL) {
        if (head->data == key)
            return pos;
        head = head->next;
        pos++;
    }
    return 0;
}

/* ---------- Free entire list (avoid memory leak) ---------- */
void freeList(struct Node *head) {
    struct Node *temp;
    while (head != NULL) {
        temp = head;
        head = head->next;
        free(temp);
    }
}

/* ---------- Main ---------- */
int main() {
    struct Node *head = NULL;
    int choice, value, key, pos;

    do {
        printf("\n========= SINGLY LINKED LIST MENU =========\n");
        printf(" 1. Insert at beginning\n");
        printf(" 2. Insert at end\n");
        printf(" 3. Insert after a specific node\n");
        printf(" 4. Delete from beginning\n");
        printf(" 5. Delete from end\n");
        printf(" 6. Delete a specific key\n");
        printf(" 7. Search a key\n");
        printf(" 8. Count nodes\n");
        printf(" 9. Display (traverse)\n");
        printf(" 0. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter value: ");
                scanf("%d", &value);
                head = insertBegin(head, value);
                break;
            case 2:
                printf("Enter value: ");
                scanf("%d", &value);
                head = insertEnd(head, value);
                break;
            case 3:
                printf("Enter key (after which to insert) and new value: ");
                scanf("%d %d", &key, &value);
                head = insertAfter(head, key, value);
                break;
            case 4:
                head = deleteBegin(head);
                break;
            case 5:
                head = deleteEnd(head);
                break;
            case 6:
                printf("Enter key to delete: ");
                scanf("%d", &key);
                head = deleteKey(head, key);
                break;
            case 7:
                printf("Enter key to search: ");
                scanf("%d", &key);
                pos = search(head, key);
                if (pos)
                    printf("Key %d found at position %d\n", key, pos);
                else
                    printf("Key %d not found\n", key);
                break;
            case 8:
                printf("Number of nodes = %d\n", countNodes(head));
                break;
            case 9:
                traverse(head);
                break;
            case 0:
                printf("Exiting...\n");
                break;
            default:
                printf("Invalid choice! Try again.\n");
        }
    } while (choice != 0);

    freeList(head);
    return 0;
}
```

### 🧪 Sample Session

```
Choice 2 -> 10        List: 10 -> NULL
Choice 2 -> 20        List: 10 -> 20 -> NULL
Choice 1 -> 5         List: 5 -> 10 -> 20 -> NULL
Choice 3 -> key 10, value 15
                      List: 5 -> 10 -> 15 -> 20 -> NULL
Choice 7 -> 15        Key 15 found at position 3
Choice 8              Number of nodes = 4
Choice 6 -> 10        Deleted: 10
                      List: 5 -> 15 -> 20 -> NULL
Choice 5              Deleted: 20
Choice 4              Deleted: 5
                      List: 15 -> NULL
```

---

## 🎁 BONUS (Likely lab extensions)

### Reverse a Singly Linked List

```c
struct Node* reverse(struct Node *head) {
    struct Node *prev = NULL, *curr = head, *next = NULL;
    while (curr != NULL) {
        next = curr->next;      // save next
        curr->next = prev;      // reverse the link
        prev = curr;            // move prev forward
        curr = next;            // move curr forward
    }
    return prev;                // new head
}
```

### Doubly Linked List – Insert at End + Forward/Backward Display

```c
#include <stdio.h>
#include <stdlib.h>

struct DNode {
    int data;
    struct DNode *prev, *next;
};

struct DNode* insertEndD(struct DNode *head, int value) {
    struct DNode *n = (struct DNode *)malloc(sizeof(struct DNode));
    if (n == NULL) exit(1);
    n->data = value;
    n->next = NULL;

    if (head == NULL) {
        n->prev = NULL;
        return n;
    }
    struct DNode *p = head;
    while (p->next != NULL) p = p->next;
    p->next = n;
    n->prev = p;
    return head;
}

void displayForward(struct DNode *head) {
    printf("Forward : ");
    while (head != NULL) {
        printf("%d <-> ", head->data);
        head = head->next;
    }
    printf("NULL\n");
}

void displayBackward(struct DNode *head) {
    if (head == NULL) return;
    while (head->next != NULL) head = head->next;      // go to the last node
    printf("Backward: ");
    while (head != NULL) {
        printf("%d <-> ", head->data);
        head = head->prev;
    }
    printf("NULL\n");
}

int main() {
    struct DNode *head = NULL;
    head = insertEndD(head, 10);
    head = insertEndD(head, 20);
    head = insertEndD(head, 30);
    displayForward(head);
    displayBackward(head);
    return 0;
}
```

### Circular Singly Linked List – Insert at End + Display

```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node *next;
};

struct Node* insertEndC(struct Node *head, int value) {
    struct Node *n = (struct Node *)malloc(sizeof(struct Node));
    if (n == NULL) exit(1);
    n->data = value;

    if (head == NULL) {
        n->next = n;                // points to itself
        return n;
    }
    struct Node *p = head;
    while (p->next != head)
        p = p->next;
    p->next = n;
    n->next = head;                 // close the circle
    return head;
}

void displayC(struct Node *head) {
    if (head == NULL) { printf("List is empty\n"); return; }
    struct Node *p = head;
    do {
        printf("%d -> ", p->data);
        p = p->next;
    } while (p != head);
    printf("(back to head)\n");
}

int main() {
    struct Node *head = NULL;
    head = insertEndC(head, 1);
    head = insertEndC(head, 2);
    head = insertEndC(head, 3);
    displayC(head);                 // 1 -> 2 -> 3 -> (back to head)
    return 0;
}
```

---

## 📊 Complexity Summary

| Operation | Array | Singly Linked List |
|---|:--:|:--:|
| Access by index | O(1) | O(n) |
| Search (unsorted) | O(n) | O(n) |
| Search (sorted, binary) | O(log n) | O(n) |
| Insert at beginning | O(n) | **O(1)** |
| Insert at end | O(1)* | O(n) (O(1) with tail pointer) |
| Insert at position | O(n) | O(n) |
| Delete at beginning | O(n) | **O(1)** |
| Delete at end | O(1) | O(n) |
| Delete by key | O(n) | O(n) |
| Traverse / Count | O(n) | O(n) |

\* if space is available

## ✅ Lab Exam Checklist

- [ ] Always check `malloc` return value for `NULL`
- [ ] Handle **empty list**, **single node**, and **key not found** cases
- [ ] Update `head` when inserting/deleting at the beginning (return it, or pass `struct Node **head`)
- [ ] Link the new node **before** breaking the old link
- [ ] `free()` deleted nodes and the whole list before exit
- [ ] Use `Binary Search` only on a **sorted** array
- [ ] Validate position in array insert (`1..n+1`) and delete (`1..n`)
- [ ] Print clean output with labels: it helps viva marks

---

> ⭐ Compile each program with `gcc -Wall` and test edge cases (empty list, one element, invalid input). Good luck with your lab exam!
