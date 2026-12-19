# 🔍 MCA – Artificial Intelligence
## Module 2: Problem Solving by Search (9 Hours)

> **Syllabus:** Searching: **Uninformed** Search Strategies – Breadth-First Search, Depth-First Search; **Informed** Search Strategies – Greedy Best-First, A\* Search, Hill-Climbing Search, Adversarial Search; **Heuristic search techniques:** Generate-and-Test, Hill Climbing – Simple Hill Climbing, Best-First Search – OR Graphs.
>
> **How to use:** Learn the concept → trace the worked example by hand → run the Python code → attempt the exam answers in Section 12 from memory.
> **All Python programs in this file were executed and the outputs shown are real.** (Python 3.8+, only the standard library.)
>
> **References:** *Artificial Intelligence* – Rich, Knight & Nair (Ch. 3: Heuristic Search Techniques) • *AIMA* – Russell & Norvig (Ch. 3, 5).

---

## 📑 Table of Contents

1. [Search Fundamentals](#1-search-fundamentals)
2. [Uninformed Search – BFS & DFS](#2-uninformed-search-strategies)
3. [Informed Search – Heuristics](#3-informed-search--heuristic-functions)
4. [Greedy Best-First Search](#4-greedy-best-first-search)
5. [A\* Search](#5-a-search)
6. [Generate-and-Test](#6-generate-and-test)
7. [Hill Climbing (Simple, Steepest-Ascent)](#7-hill-climbing)
8. [Best-First Search – OR Graphs](#8-best-first-search--or-graphs)
9. [Adversarial Search – Minimax & Alpha-Beta](#9-adversarial-search)
10. [Master Comparison Tables](#10-master-comparison-tables)
11. [Algorithm Selection Guide (production view)](#11-which-algorithm-to-use-production-view)
12. [Exam Quick Answers (2 / 5 / 10 Marks)](#12-exam-quick-answers)
13. [Probable Questions](#13-probable-questions-with-hints)
14. [One-Page Cheat Sheet](#14-one-page-cheat-sheet)
15. [Common Mistakes & Mnemonics](#15-common-mistakes--mnemonics)
16. [9-Hour Study Plan](#16-9-hour-study-plan)

---

# 1. Search Fundamentals

## 1.1 Why Search?
Most AI problems (puzzles, route planning, games, scheduling) have **no direct formula** for the answer. The agent must **explore a space of possible states** until it finds a goal. Search is the AI technique that does this systematically.

## 1.2 Formal Definition of a Search Problem

| Component | Meaning | 8-puzzle example |
|---|---|---|
| **State space** | All possible configurations | All 9!/2 = 181,440 reachable arrangements |
| **Initial state** | Where the agent starts | Scrambled board |
| **Actions / operators** | Moves available in a state | Slide blank Up / Down / Left / Right |
| **Transition model** | Result of an action | New board after the slide |
| **Goal test** | Is this state a goal? | Board = 1 2 3 / 4 5 6 / 7 8 _ |
| **Path cost** | Cost of a sequence of actions | 1 per move |
| **Solution** | Path from initial state to a goal state | Sequence of moves |

## 1.3 Key Terminology

| Term | Meaning |
|---|---|
| **Node** | A state + bookkeeping (parent, action, path cost g) |
| **Frontier / OPEN list** | Nodes generated but **not yet expanded** |
| **Explored / CLOSED list** | Nodes already expanded |
| **Expanding a node** | Applying all operators to generate its successors |
| **Branching factor (b)** | Maximum number of successors of a node |
| **Depth (d)** | Depth of the **shallowest goal** |
| **Maximum depth (m)** | Longest path in the state space |
| **Path cost g(n)** | Cost from the start node to node n |
| **Heuristic h(n)** | **Estimated** cost from n to the goal |

## 1.4 Four Criteria to Evaluate a Search Strategy

| Criterion | Question |
|---|---|
| **Completeness** | Is it guaranteed to find a solution if one exists? |
| **Optimality** | Does it find the **least-cost** solution? |
| **Time complexity** | How many nodes are generated/expanded? |
| **Space complexity** | How many nodes must be kept in memory? |

## 1.5 Tree Search vs Graph Search

| | Tree Search | Graph Search |
|---|---|---|
| Repeated states | May **re-expand** the same state many times (can loop forever) | Keeps an **explored set**, so each state is expanded at most once |
| Memory | Less | More |
| Use when | State space is a true tree | State space has cycles / many paths to same state (almost always) |

## 1.6 Classification of Search Strategies

```
                     SEARCH STRATEGIES
         ┌──────────────────┴───────────────────┐
   UNINFORMED (Blind)                    INFORMED (Heuristic)
   no domain knowledge                   uses h(n) estimate
   ├─ Breadth-First (BFS)                ├─ Greedy Best-First
   ├─ Depth-First (DFS)                  ├─ A*
   ├─ Depth-Limited                      ├─ Hill Climbing
   ├─ Iterative Deepening                └─ (Adversarial: Minimax, Alpha-Beta)
   ├─ Uniform-Cost
   └─ Bidirectional
```

---

# 2. Uninformed Search Strategies

> **Uninformed (blind) search** uses **only the problem definition** – it knows how to generate successors and test for the goal, but has **no idea which node is closer to the goal**.

## 2.1 Breadth-First Search (BFS)

**Idea:** Expand the **shallowest** unexpanded node first – explore level by level.
**Data structure:** **Queue (FIFO)**.

```
Algorithm BFS(start, goal)
1. Create an empty queue OPEN; put the initial state in it.
2. Create an empty set CLOSED.
3. Until a goal is found or OPEN is empty:
   a. Remove the FIRST node n from OPEN.
   b. If n is a goal → return the path to n (SUCCESS).
   c. Add n to CLOSED.
   d. Generate all successors of n; for each successor not in OPEN or CLOSED,
      add it at the END of OPEN (remember its parent).
4. If OPEN becomes empty → FAILURE.
```

### Worked Example

```
            A            Level 0
          /   \
         B     C         Level 1
        / \     \
       D   E     F       Level 2
           |
           G (GOAL)      Level 3
```

| Step | OPEN (queue, front → back) | Node expanded | CLOSED |
|:--:|---|:--:|---|
| 1 | [A] | A | A |
| 2 | [B, C] | B | A, B |
| 3 | [C, D, E] | C | A, B, C |
| 4 | [D, E, F] | D | A, B, C, D |
| 5 | [E, F] | E | …, E |
| 6 | [F, G] | F | …, F |
| 7 | [G] | **G = goal ✅** | |

**BFS order:** A → B → C → D → E → F → G  **Path found:** A → B → E → G (shallowest).

### Properties of BFS

| Property | Value |
|---|---|
| Complete? | ✅ **Yes** (if b is finite) |
| Optimal? | ✅ **Yes**, when all step costs are equal (finds the **shallowest** goal) |
| Time | **O(b^d)** (≈ 1 + b + b² + … + b^d nodes) |
| Space | **O(b^d)** – keeps entire frontier ⇒ **the big problem** |

> 📌 With b = 10 and d = 6, BFS generates over **1.1 million nodes** – and must store most of them. **Memory, not time, usually kills BFS.**

**Advantages:** guaranteed solution; shortest path (unit costs); no infinite loops.
**Disadvantages:** huge memory; slow for deep goals; explores irrelevant branches equally.

---

## 2.2 Depth-First Search (DFS)

**Idea:** Expand the **deepest** unexpanded node first; when stuck, **backtrack**.
**Data structure:** **Stack (LIFO)** or recursion.

```
Algorithm DFS(start, goal)
1. Create an empty stack OPEN; push the initial state.
2. Create an empty set CLOSED.
3. Until a goal is found or OPEN is empty:
   a. Pop the TOP node n from OPEN.
   b. If n is a goal → return the path (SUCCESS).
   c. Add n to CLOSED.
   d. Generate successors of n; push each unexplored successor on TOP of OPEN
      (push right-to-left to explore the leftmost child first).
4. If OPEN is empty → FAILURE.
```

**Recursive form (Rich):**
```
DFS(state):
   if state is goal → return SUCCESS
   for each successor s of state:
        if DFS(s) == SUCCESS → return SUCCESS
   return FAILURE                    ← backtrack
```

### Worked Example (same tree)

| Step | OPEN (stack, top on left) | Node expanded | Note |
|:--:|---|:--:|---|
| 1 | [A] | A | |
| 2 | [B, C] | B | go deep on the left |
| 3 | [D, E, C] | D | D is a leaf → **backtrack** |
| 4 | [E, C] | E | |
| 5 | [G, C] | **G = goal ✅** | |

**DFS order:** A → B → D → E → G  (never needed to look at C or F.)

### Properties of DFS

| Property | Value |
|---|---|
| Complete? | ❌ **No** in infinite-depth or cyclic spaces (✅ in finite graph search with explored set) |
| Optimal? | ❌ **No** – may return a deep, costly solution first |
| Time | **O(b^m)** – can be much worse than O(b^d) |
| Space | **O(b·m)** – only the current path + siblings ⇒ **its big advantage** |

**Advantages:** very small memory; may find a solution quickly if many solutions are deep.
**Disadvantages:** can get lost in an infinite branch; not optimal; may explore a huge wrong subtree.

---

## 2.3 BFS vs DFS

| Basis | **BFS** | **DFS** |
|---|---|---|
| Data structure | Queue (FIFO) | Stack (LIFO) / recursion |
| Expands | Shallowest node first | Deepest node first |
| Complete | Yes | No (infinite/cyclic) |
| Optimal | Yes (unit cost) | No |
| Time | O(b^d) | O(b^m) |
| Space | **O(b^d)** (large) | **O(bm)** (small) |
| Best when | Goal is shallow; shortest path required | Memory is limited; solutions are deep & plentiful |
| Backtracking | Not needed | Required |
| Analogy | Ripples spreading in water | Exploring a maze by following one corridor |

## 2.4 Other Uninformed Strategies (bonus – frequently asked as "name others")

| Strategy | Idea | Complete | Optimal | Time | Space |
|---|---|:--:|:--:|:--:|:--:|
| **Depth-Limited Search (DLS)** | DFS with a depth cut-off **l** | No (if l < d) | No | O(b^l) | O(bl) |
| **Iterative Deepening DFS (IDDFS)** | Run DLS with l = 0, 1, 2, … | ✅ | ✅ (unit cost) | O(b^d) | **O(bd)** |
| **Uniform-Cost Search (UCS)** | Expand the node with **lowest g(n)** (priority queue) | ✅ | ✅ (any positive costs) | O(b^(1+⌊C\*/ε⌋)) | same |
| **Bidirectional Search** | Search forward from start and backward from goal | ✅ | ✅ (unit cost) | O(b^(d/2)) | O(b^(d/2)) |

> 💡 **IDDFS = BFS's completeness/optimality + DFS's memory.** It is the preferred uninformed method when the search space is large and the depth of the solution is unknown. (Repeating shallow levels costs little because most nodes are at the deepest level.)

## 2.5 🐍 Python – BFS, DFS and IDDFS (tested)

```python
from collections import deque

graph = {
    "A": ["B", "C"],
    "B": ["D", "E"],
    "C": ["F"],
    "D": [],
    "E": ["G"],
    "F": [],
    "G": [],
}

def bfs(graph, start, goal):
    frontier = deque([[start]])          # queue of PATHS (FIFO)
    explored = set()
    order = []
    while frontier:
        path = frontier.popleft()
        node = path[-1]
        if node in explored:
            continue
        explored.add(node)
        order.append(node)
        if node == goal:
            return path, order
        for child in graph[node]:
            if child not in explored:
                frontier.append(path + [child])
    return None, order

def dfs(graph, start, goal):
    frontier = [[start]]                 # stack of PATHS (LIFO)
    explored = set()
    order = []
    while frontier:
        path = frontier.pop()
        node = path[-1]
        if node in explored:
            continue
        explored.add(node)
        order.append(node)
        if node == goal:
            return path, order
        for child in reversed(graph[node]):   # reversed => left child explored first
            if child not in explored:
                frontier.append(path + [child])
    return None, order

def dls(graph, node, goal, limit, path=None):
    """Depth-limited search (recursive)."""
    path = (path or []) + [node]
    if node == goal:
        return path
    if limit == 0:
        return "cutoff"
    cutoff = False
    for child in graph[node]:
        r = dls(graph, child, goal, limit - 1, path)
        if r == "cutoff":
            cutoff = True
        elif r is not None:
            return r
    return "cutoff" if cutoff else None

def iddfs(graph, start, goal, max_depth=10):
    for depth in range(max_depth + 1):
        r = dls(graph, start, goal, depth)
        if r != "cutoff":
            return r, depth
    return None, max_depth

print("BFS:", *bfs(graph, "A", "G"))
print("DFS:", *dfs(graph, "A", "G"))
print("IDDFS:", *iddfs(graph, "A", "G"))
```

**Output**
```
BFS: ['A', 'B', 'E', 'G'] ['A', 'B', 'C', 'D', 'E', 'F', 'G']
DFS: ['A', 'B', 'E', 'G'] ['A', 'B', 'D', 'E', 'G']
IDDFS: ['A', 'B', 'E', 'G'] 3
```
*(Each line: path found, then expansion order. BFS expanded 7 nodes, DFS only 5; IDDFS found the goal at depth limit 3.)*

---

# 3. Informed Search – Heuristic Functions

## 3.1 What is a Heuristic?
> **A heuristic is a technique/rule of thumb that improves the efficiency of the search process, possibly by sacrificing completeness or optimality.**

**Heuristic function h(n):** estimated cost of the **cheapest path from node n to a goal**. `h(goal) = 0`.

## 3.2 Evaluation Function

| Algorithm | Evaluation function f(n) | Meaning |
|---|---|---|
| Uniform-cost | f(n) = g(n) | Cost so far |
| **Greedy best-first** | **f(n) = h(n)** | Looks only at estimated cost to goal |
| **A\*** | **f(n) = g(n) + h(n)** | Cost so far + estimated cost to go = estimated total cost through n |

## 3.3 Heuristic Examples

| Problem | Heuristic h(n) |
|---|---|
| Route finding | **Straight-line (Euclidean) distance** to destination |
| 8-puzzle | **h₁ = number of misplaced tiles**; **h₂ = sum of Manhattan distances** of tiles from goal positions |
| Travelling Salesman | Nearest-neighbour distance; minimum-spanning-tree cost of unvisited cities |
| Chess / games | Evaluation function (material, position) |

### 8-Puzzle heuristics – worked example

```
 Start state          Goal state
 8 1 3                1 2 3
 4 _ 2                4 5 6
 7 6 5                7 8 _
```

| Tile | Current (r,c) | Goal (r,c) | Manhattan distance |
|:--:|:--:|:--:|:--:|
| 8 | (0,0) | (2,1) | 2 + 1 = **3** |
| 1 | (0,1) | (0,0) | **1** |
| 3 | (0,2) | (0,2) | 0 |
| 4 | (1,0) | (1,0) | 0 |
| 2 | (1,2) | (0,1) | 1 + 1 = **2** |
| 7 | (2,0) | (2,0) | 0 |
| 6 | (2,1) | (1,2) | 1 + 1 = **2** |
| 5 | (2,2) | (1,1) | 1 + 1 = **2** |

- **h₁ (misplaced tiles)** = tiles 8, 1, 2, 6, 5 → **5**
- **h₂ (Manhattan)** = 3 + 1 + 2 + 2 + 2 = **10**
- The true optimal solution needs **14** moves, so `h₁ (5) ≤ h₂ (10) ≤ h\* (14)` – **both are admissible; h₂ is better (more informed).**

## 3.4 Desirable Properties of Heuristics

| Property | Definition | Why it matters |
|---|---|---|
| **Admissible** | **Never overestimates** the true cost: `h(n) ≤ h*(n)` for all n | Guarantees A\* (tree search) finds an **optimal** solution |
| **Consistent (monotone)** | `h(n) ≤ c(n, a, n') + h(n')` (triangle inequality) | Guarantees A\* (graph search) is optimal; f never decreases along a path |
| **Dominance** | If h₂(n) ≥ h₁(n) for all n (both admissible), **h₂ dominates h₁** | h₂ expands fewer nodes |

> **Consistency ⇒ Admissibility** (not the reverse).
> **How to create heuristics:** *relax* the problem (remove constraints) – the exact cost of the relaxed problem is an admissible heuristic. Manhattan distance = cost if tiles could move onto occupied squares.

---

# 4. Greedy Best-First Search

**Idea:** Always expand the node that **looks closest to the goal**: `f(n) = h(n)`.
**Data structure:** **Priority queue** ordered by h.

```
Algorithm GREEDY_BEST_FIRST(start, goal)
1. OPEN = priority queue containing start (priority = h(start)); CLOSED = {}
2. While OPEN not empty:
   a. n = node in OPEN with the LOWEST h(n)
   b. If n is the goal → return path
   c. Move n to CLOSED
   d. For each successor s of n not in CLOSED: add s to OPEN with priority h(s)
3. Return FAILURE
```

## 4.1 Properties

| Property | Value |
|---|---|
| Complete? | ❌ No (tree search can loop, e.g., Iasi → Neamt → Iasi …); ✅ in finite graph search with explored set |
| Optimal? | ❌ **No** – ignores cost already spent |
| Time | O(b^m) worst case; **a good h drastically reduces it** |
| Space | O(b^m) – keeps all nodes in memory |

**Advantages:** fast; simple; often finds a (not necessarily best) solution quickly.
**Disadvantages:** not optimal; can be misled by a poor heuristic; can get stuck in dead-ends.

---

# 5. A\* Search

**Idea:** Combine the **cost so far (g)** and **estimated cost to go (h)**:

> **f(n) = g(n) + h(n)**   → estimated cost of the cheapest solution **through n**

A\* expands the node with the **lowest f(n)**. It is the most widely used informed search algorithm.

## 5.1 Algorithm

```
Algorithm A*(start, goal)
1. OPEN = {start};  g(start) = 0;  f(start) = h(start);  CLOSED = {}
2. While OPEN is not empty:
   a. n = node in OPEN with the LOWEST f(n)
   b. If n is the goal → return path (reconstruct via parent pointers)
   c. Move n from OPEN to CLOSED
   d. For each successor s of n:
        g_new = g(n) + cost(n, s)
        i.   If s is in neither OPEN nor CLOSED:
                 g(s) = g_new; f(s) = g_new + h(s); parent(s) = n; add s to OPEN
        ii.  Else if g_new < g(s):                (found a BETTER path to s)
                 g(s) = g_new; f(s) = g_new + h(s); parent(s) = n
                 if s is in CLOSED → move it back to OPEN
3. Return FAILURE
```

## 5.2 Worked Example – Arad to Bucharest (classic Romania map)

**Road distances used (km):**

| Road | km | Road | km |
|---|:--:|---|:--:|
| Arad – Zerind | 75 | Rimnicu Vilcea – Craiova | 146 |
| Arad – Sibiu | 140 | Pitesti – Craiova | 138 |
| Arad – Timisoara | 118 | **Pitesti – Bucharest** | **101** |
| Zerind – Oradea | 71 | **Fagaras – Bucharest** | **211** |
| Oradea – Sibiu | 151 | Timisoara – Lugoj | 111 |
| Sibiu – Fagaras | 99 | Lugoj – Mehadia | 70 |
| Sibiu – Rimnicu Vilcea | 80 | Mehadia – Dobreta | 75 |
| Rimnicu Vilcea – Pitesti | 97 | Dobreta – Craiova | 120 |

**Straight-line distance to Bucharest (h):**

| City | h | City | h |
|---|:--:|---|:--:|
| Arad | 366 | Mehadia | 241 |
| Bucharest | 0 | Oradea | 380 |
| Craiova | 160 | Pitesti | 100 |
| Dobreta | 242 | Rimnicu Vilcea | 193 |
| Fagaras | 176 | Sibiu | 253 |
| Lugoj | 244 | Timisoara | 329 |
| Zerind | 374 | | |

### Greedy Best-First trace (f = h)

| Expand | g | h | Successors added (h) |
|---|:--:|:--:|---|
| Arad | 0 | 366 | Sibiu 253, Timisoara 329, Zerind 374 |
| **Sibiu** (lowest h) | 140 | 253 | Fagaras 176, Rimnicu 193, Oradea 380 |
| **Fagaras** | 239 | 176 | Bucharest 0 |
| **Bucharest** ✅ | 450 | 0 | – |

**Greedy path:** Arad → Sibiu → Fagaras → Bucharest, **cost = 450** (not optimal).

### A\* trace (f = g + h)

| Expand | g | h | **f = g + h** | Comment |
|---|:--:|:--:|:--:|---|
| Arad | 0 | 366 | **366** | |
| Sibiu | 140 | 253 | **393** | lowest f among Sibiu 393, Timisoara 447, Zerind 449 |
| Rimnicu Vilcea | 220 | 193 | **413** | |
| Fagaras | 239 | 176 | **415** | |
| Pitesti | 317 | 100 | **417** | |
| **Bucharest** ✅ | 418 | 0 | **418** | via Pitesti (101) |

A\* first reached Bucharest via Fagaras with f = 450 but **kept it on OPEN**; the Pitesti route (f = 418) had a lower f, so it was expanded first.
**A\* path:** Arad → Sibiu → Rimnicu Vilcea → Pitesti → Bucharest, **cost = 418 ✅ (optimal)**.

### 🐍 Python – Greedy vs A\* (tested)

```python
import heapq

h = {"Arad":366,"Bucharest":0,"Craiova":160,"Dobreta":242,"Fagaras":176,"Lugoj":244,
     "Mehadia":241,"Oradea":380,"Pitesti":100,"Rimnicu":193,"Sibiu":253,"Timisoara":329,"Zerind":374}

roads = {}
def road(a, b, d):
    roads.setdefault(a, {})[b] = d
    roads.setdefault(b, {})[a] = d

road("Arad","Zerind",75); road("Arad","Sibiu",140); road("Arad","Timisoara",118)
road("Zerind","Oradea",71); road("Oradea","Sibiu",151)
road("Sibiu","Fagaras",99); road("Sibiu","Rimnicu",80)
road("Rimnicu","Pitesti",97); road("Rimnicu","Craiova",146)
road("Pitesti","Craiova",138); road("Pitesti","Bucharest",101)
road("Fagaras","Bucharest",211)
road("Timisoara","Lugoj",111); road("Lugoj","Mehadia",70)
road("Mehadia","Dobreta",75); road("Dobreta","Craiova",120)

def best_first(start, goal, mode):
    """mode = 'greedy' -> f=h ;  mode = 'astar' -> f=g+h"""
    f = (lambda g, n: h[n]) if mode == "greedy" else (lambda g, n: g + h[n])
    open_list = [(f(0, start), 0, start, [start])]       # (f, g, node, path)
    best_g = {start: 0}
    closed = set()
    print(f"--- {mode.upper()} ---")
    while open_list:
        fv, g, node, path = heapq.heappop(open_list)
        if node in closed:
            continue
        print(f"expand {node:<10} g={g:<4} h={h[node]:<4} f={fv}")
        if node == goal:
            print("PATH:", " -> ".join(path), "| cost =", g)
            return path, g
        closed.add(node)
        for nbr, d in roads[node].items():
            g2 = g + d
            if nbr not in closed and (nbr not in best_g or g2 < best_g[nbr]):
                best_g[nbr] = g2
                heapq.heappush(open_list, (f(g2, nbr), g2, nbr, path + [nbr]))
    return None, float("inf")

best_first("Arad", "Bucharest", "greedy")
best_first("Arad", "Bucharest", "astar")
```

**Output**
```
--- GREEDY ---
expand Arad       g=0    h=366  f=366
expand Sibiu      g=140  h=253  f=253
expand Fagaras    g=239  h=176  f=176
expand Bucharest  g=450  h=0    f=0
PATH: Arad -> Sibiu -> Fagaras -> Bucharest | cost = 450
--- ASTAR ---
expand Arad       g=0    h=366  f=366
expand Sibiu      g=140  h=253  f=393
expand Rimnicu    g=220  h=193  f=413
expand Fagaras    g=239  h=176  f=415
expand Pitesti    g=317  h=100  f=417
expand Bucharest  g=418  h=0    f=418
PATH: Arad -> Sibiu -> Rimnicu -> Pitesti -> Bucharest | cost = 418
```

## 5.3 Why is A\* Optimal? (Proof sketch – asked in exams)

Assume `h` is **admissible** and A\* returns a suboptimal goal **G₂** with cost `g(G₂) > C*` (C\* = optimal cost).
1. Some node **n** on the optimal path must still be on OPEN (it was not yet expanded).
2. `f(n) = g(n) + h(n) ≤ C*` – because `h` never overestimates.
3. `f(G₂) = g(G₂) + 0 = g(G₂) > C*`.
4. So `f(n) < f(G₂)` ⇒ A\* would have expanded **n before G₂**. Contradiction ⇒ A\* cannot return a suboptimal goal. ∎

## 5.4 Properties of A\*

| Property | Value |
|---|---|
| Complete? | ✅ Yes (finite b, positive step costs) |
| Optimal? | ✅ Yes, with an **admissible** (tree) / **consistent** (graph) heuristic |
| Time | Exponential in the worst case; much better with a good heuristic (depends on **heuristic error**) |
| Space | **O(b^d)** – keeps all generated nodes ⇒ **main limitation** |
| Optimally efficient? | ✅ No other optimal algorithm using the same h expands fewer nodes (apart from ties) |

**Special cases:** `h = 0` → **Uniform-cost search** (Dijkstra) • `g = 0` → **Greedy best-first**.
**Memory-friendly variants:** **IDA\*** (iterative-deepening A\*), **SMA\***, **RBFS**.

## 5.5 Effect of Heuristic Quality – 8-Puzzle Experiment (tested)

```python
import heapq

GOAL = (1, 2, 3, 4, 5, 6, 7, 8, 0)          # 0 = blank

def misplaced(s):
    return sum(1 for i in range(9) if s[i] != 0 and s[i] != GOAL[i])

def manhattan(s):
    total = 0
    for i, tile in enumerate(s):
        if tile:
            gi = GOAL.index(tile)
            total += abs(i // 3 - gi // 3) + abs(i % 3 - gi % 3)
    return total

def neighbors(s):
    i = s.index(0)
    r, c = divmod(i, 3)
    for dr, dc, name in ((-1, 0, "Up"), (1, 0, "Down"), (0, -1, "Left"), (0, 1, "Right")):
        nr, nc = r + dr, c + dc
        if 0 <= nr < 3 and 0 <= nc < 3:
            j = nr * 3 + nc
            t = list(s)
            t[i], t[j] = t[j], t[i]
            yield name, tuple(t)

def solvable(s):                              # parity test using inversions
    seq = [x for x in s if x]
    inv = sum(1 for i in range(8) for j in range(i + 1, 8) if seq[i] > seq[j])
    return inv % 2 == 0

def astar(start, hfn):
    open_list = [(hfn(start), 0, start)]
    g_cost = {start: 0}
    parent = {start: (None, None)}
    closed = set()
    expanded = 0
    while open_list:
        f, g, s = heapq.heappop(open_list)
        if s in closed:
            continue
        closed.add(s)
        expanded += 1
        if s == GOAL:
            moves = []
            while parent[s][0] is not None:
                s, mv = parent[s][0], parent[s][1]
                moves.append(mv)
            return list(reversed(moves)), expanded
        for mv, n in neighbors(s):
            g2 = g + 1
            if n not in g_cost or g2 < g_cost[n]:
                g_cost[n] = g2
                parent[n] = (s, mv)
                heapq.heappush(open_list, (g2 + hfn(n), g2, n))
    return None, expanded

start = (8, 1, 3, 4, 0, 2, 7, 6, 5)
print("solvable:", solvable(start))
for name, hf in (("h=0 (uniform cost / BFS-like)", lambda s: 0),
                 ("h1 = misplaced tiles", misplaced),
                 ("h2 = Manhattan distance", manhattan)):
    sol, exp = astar(start, hf)
    print(f"{name:<32} solution length = {len(sol):<3} nodes expanded = {exp}")
print("Moves:", sol)
```

**Output**
```
solvable: True
h=0 (uniform cost / BFS-like)    solution length = 14  nodes expanded = 4158
h1 = misplaced tiles             solution length = 14  nodes expanded = 302
h2 = Manhattan distance          solution length = 14  nodes expanded = 77
Moves: ['Right', 'Down', 'Left', 'Left', 'Up', 'Up', 'Right', 'Down', 'Left', 'Down', 'Right', 'Up', 'Right', 'Down']
```

| Heuristic | Nodes expanded | Lesson |
|---|:--:|---|
| h = 0 (no knowledge) | 4,158 | Blind search |
| h₁ misplaced tiles | 302 | ~14× fewer |
| h₂ Manhattan | **77** | ~54× fewer – **dominates h₁** |

All three return the **same optimal 14-move solution** – a better admissible heuristic only reduces the **work**, not the answer quality. *(Counts are for this start state.)*

## 5.6 Greedy vs A\*

| Aspect | Greedy Best-First | A\* |
|---|---|---|
| f(n) | h(n) | g(n) + h(n) |
| Uses past cost? | ❌ | ✅ |
| Optimal | ❌ | ✅ (admissible/consistent h) |
| Complete | ❌ (tree) | ✅ |
| Speed | Usually faster | Slower, but optimal |
| Memory | O(b^m) | O(b^d) |
| Romania result | cost **450** | cost **418** |

---

# 6. Generate-and-Test

## 6.1 Definition
The **simplest heuristic search technique**: generate a candidate solution, test whether it is a solution, repeat until one passes.

```
Algorithm GENERATE_AND_TEST
1. Generate a possible solution
   (a point in the problem space, or a path from the start state).
2. Test: is it actually a solution?
   (compare the chosen point / end of path with the set of acceptable goal states).
3. If a solution is found → QUIT. Otherwise → go to step 1.
```

```
     ┌───────────┐  candidate   ┌────────┐   yes   ┌──────────┐
     │ GENERATOR │ ───────────▶ │  TEST  │ ──────▶ │ SOLUTION │
     └───────────┘              └───┬────┘         └──────────┘
           ▲                        │ no
           └────────────────────────┘
```

## 6.2 Key Points
- If the generator is **systematic** (exhaustive, no repeats), the algorithm will **eventually find a solution if one exists** – but this may take an extremely long time.
- Done systematically it is equivalent to **depth-first search with backtracking** (complete paths are generated and tested).
- Called the **"British Museum algorithm"** – wandering through the museum until you find the exhibit by chance.
- If the generator is **random**, there is no guarantee of finding a solution or of not repeating candidates.
- It is **exhaustive** and **does not use feedback** from the test to guide generation.

## 6.3 Improving Generate-and-Test
- Make the generator **smart** – generate only *plausible* candidates (e.g., **DENDRAL** used a **plan–generate–test** approach: a planning step prunes the space before the generator and a test confirm candidate molecular structures).
- **Test early** during generation to prune partial candidates (this becomes *constraint satisfaction / backtracking*).
- Add **feedback** from the test to the generator ⇒ **Hill Climbing** (Section 7).

## 6.4 Advantages & Disadvantages

| ✅ Advantages | ❌ Disadvantages |
|---|---|
| Very simple to implement | **Inefficient** for large spaces (combinatorial explosion) |
| Works for any problem where you can *test* a solution | No use of heuristic knowledge or feedback |
| Complete if systematic and space is finite | Random version may never terminate |
| Good as a baseline / for small spaces | Test cost is paid for **every** candidate |

## 6.5 🐍 Python – Generate-and-Test on SEND + MORE = MONEY (tested)

Each letter is a different digit; find the assignment that makes the sum true.

```python
from itertools import permutations

def solve_send_more():
    letters = "SENDMORY"
    tested = 0
    for perm in permutations(range(10), len(letters)):        # GENERATE
        tested += 1
        a = dict(zip(letters, perm))
        if a["S"] == 0 or a["M"] == 0:
            continue
        send  = int("".join(str(a[c]) for c in "SEND"))
        more  = int("".join(str(a[c]) for c in "MORE"))
        money = int("".join(str(a[c]) for c in "MONEY"))
        if send + more == money:                               # TEST
            return a, send, more, money, tested
    return None

a, s, m, mo, n = solve_send_more()
print(f"{s} + {m} = {mo}   (candidates tested: {n:,})")
print("assignment:", a)
```

**Output**
```
9567 + 1085 = 10652   (candidates tested: 1,748,230)
assignment: {'S': 9, 'E': 5, 'N': 6, 'D': 7, 'M': 1, 'O': 0, 'R': 8, 'Y': 2}
```
> The search space is **10P8 = 1,814,400** assignments, and **1.7 million were tested** before success – a clear picture of why *blind* generate-and-test does not scale. A constraint-propagation solver solves this puzzle almost instantly.

---

# 7. Hill Climbing

## 7.1 Concept
Hill climbing is **generate-and-test + a heuristic evaluation as feedback**. The test function does not only say *yes/no* – it says **how good** each state is, and the generator moves in the direction of **improvement**. It is a **local search** that always moves to a better neighbour and **never goes back**.

> **Analogy:** climbing Everest in thick fog with amnesia – you only feel the ground around your feet and always step uphill.

```
 value
   │              ★ Global maximum
   │       ▲     ╱ ╲
   │      ╱ ╲   ╱   ╲
   │  ▲  ╱   ╲_╱     ╲        ▲ Local maxima
   │ ╱ ╲╱  plateau                
   └────────────────────────── state space
```

## 7.2 Simple Hill Climbing (Rich)

**Rule:** Move to the **first neighbour** found that is better than the current state.

```
Algorithm SIMPLE_HILL_CLIMBING
1. Evaluate the initial state. If it is a goal → return and QUIT.
   Otherwise make it the CURRENT state.
2. Loop until a solution is found or there are no new operators left to apply
   to the current state:
   a. Select an operator that has not yet been applied to CURRENT
      and apply it to produce a NEW state.
   b. Evaluate NEW state:
        i.   If it is a goal → return it and QUIT.
        ii.  If it is BETTER than CURRENT → make NEW the CURRENT state.
        iii. If it is NOT better → continue the loop (try the next operator).
```

## 7.3 Steepest-Ascent Hill Climbing

**Rule:** Examine **all** neighbours and move to the **best** one; stop if none is better than the current state.

```
Algorithm STEEPEST_ASCENT_HILL_CLIMBING
1. Evaluate the initial state. If goal → QUIT. Else CURRENT = initial.
2. Loop until a solution is found or a complete iteration produces no change:
   a. Let SUCC = a state such that any possible successor of CURRENT
      will be better than SUCC.            (a "worst" placeholder)
   b. For each operator applied to CURRENT:
        i.  Apply it to get NEW; evaluate NEW. If goal → return and QUIT.
        ii. If NEW is better than SUCC → SUCC = NEW.
   c. If SUCC is better than CURRENT → CURRENT = SUCC.
```

## 7.4 Variants

| Variant | Move selection |
|---|---|
| **Simple** | First better neighbour found |
| **Steepest-ascent** | Best of all neighbours |
| **Stochastic** | Random choice among better neighbours (probability ∝ improvement) |
| **First-choice** | Generate neighbours randomly until a better one appears (good with huge branching) |
| **Random-restart** | Repeat hill climbing from random start states; keep the best result |

## 7.5 Problems with Hill Climbing

| Problem | Description | Remedy |
|---|---|---|
| **Local maximum** (foothill) | A state better than all neighbours but **not the global best** – algorithm halts | **Backtrack** to an earlier node and try another direction; **random restart** |
| **Plateau** | A flat area where all neighbours have the **same value** – no direction to move | Make a **big jump** (random move far away); allow limited **sideways moves** |
| **Ridge** | A narrow sloping region – the top can be reached only by moving in a direction **no single operator** gives | Apply **two or more operators before testing** (move in several directions at once) |

> **Also:** hill climbing keeps **no memory**, so it cannot recover from a bad choice. Its success depends heavily on the **quality of the heuristic/objective function**.
> **Beyond hill climbing:** **Simulated annealing** accepts a *worse* move with probability `e^(ΔE/T)` that shrinks as the "temperature" T falls – it can escape local maxima.

## 7.6 🐍 Python – Hill Climbing Behaviour (tested)

### (a) 1-D landscape: local maximum, plateau, restarts

```python
import random

land = [2, 4, 6, 5, 3, 3, 3, 7, 9, 8, 4, 1, 5, 11, 14, 12, 6]   # index = state, value = objective

def neighbors(x):
    return [n for n in (x - 1, x + 1) if 0 <= n < len(land)]

def steepest_ascent(x):
    path = [x]
    while True:
        best = max(neighbors(x), key=lambda n: land[n])
        if land[best] <= land[x]:           # no better neighbour -> stop
            return x, path
        x = best
        path.append(x)

def simple_hill(x):
    path = [x]
    while True:
        moved = False
        for n in neighbors(x):              # take the FIRST better neighbour
            if land[n] > land[x]:
                x = n; path.append(x); moved = True
                break
        if not moved:
            return x, path

print("Landscape:", land)
for start in (0, 5, 11):
    x, p = steepest_ascent(start)
    print(f"start={start:<2} -> stops at index {x} (value {land[x]}), path={p}")
x, p = simple_hill(0)
print("simple hill climbing from 0 ->", x, land[x])

random.seed(1)
best = max((steepest_ascent(random.randrange(len(land)))[0] for _ in range(10)),
           key=lambda i: land[i])
print("random-restart (10 tries) best -> index", best, "value", land[best])
```

**Output**
```
Landscape: [2, 4, 6, 5, 3, 3, 3, 7, 9, 8, 4, 1, 5, 11, 14, 12, 6]
start=0  -> stops at index 2 (value 6), path=[0, 1, 2]
start=5  -> stops at index 5 (value 3), path=[5]
start=11 -> stops at index 14 (value 14), path=[11, 12, 13, 14]
simple hill climbing from 0 -> 2 6
random-restart (10 tries) best -> index 14 value 14
```

| Start | Result | Explanation |
|:--:|---|---|
| 0 | Stops at index 2 (value **6**) | **Local maximum** – global best is 14 |
| 5 | Stops at index 5 (value **3**) | **Plateau** – indices 4, 5, 6 are all 3, so no neighbour is better |
| 11 | Reaches index 14 (value **14**) | Lucky start on the right slope → **global maximum** |
| 10 random starts | Finds 14 | **Random restart** fixes the problem |

### (b) 8-Queens – steepest-ascent with random restart

```python
import random

def conflicts(state):                       # number of attacking pairs
    n, c = len(state), 0
    for i in range(n):
        for j in range(i + 1, n):
            if state[i] == state[j] or abs(state[i] - state[j]) == j - i:
                c += 1
    return c

def hc_queens(n=8):
    state = [random.randrange(n) for _ in range(n)]   # one queen per column
    steps = 0
    while True:
        cur = conflicts(state)
        if cur == 0:
            return True, steps, state
        best, best_val = None, cur
        for col in range(n):
            for row in range(n):
                if row != state[col]:
                    old = state[col]; state[col] = row
                    v = conflicts(state)
                    state[col] = old
                    if v < best_val:
                        best_val, best = v, (col, row)
        if best is None:
            return False, steps, state      # stuck: local minimum / plateau
        state[best[0]] = best[1]
        steps += 1

random.seed(42)
runs = 1000
ok = sum(hc_queens()[0] for _ in range(runs))
print(f"8-queens, plain steepest-ascent: solved {ok}/{runs} runs ({ok/runs:.0%})")

def with_restarts():
    tries = 0
    while True:
        tries += 1
        solved, steps, st = hc_queens()
        if solved:
            return tries, st
tries, sol = with_restarts()
print("random-restart: solved after", tries, "restart(s):", sol, "conflicts =", conflicts(sol))
```

**Output** *(random – your numbers will differ slightly)*
```
8-queens, plain steepest-ascent: solved 156/1000 runs (16%)
random-restart: solved after 1 restart(s): [7, 1, 3, 0, 6, 4, 2, 5] conflicts = 0
```
> Plain hill climbing solves only **~14–16%** of random 8-queens starts (it gets stuck at local minima), yet it succeeds in just a few steps when it works. **Random restarts make it eventually succeed almost always** – a standard production trick for optimisation.

## 7.7 Hill Climbing vs Best-First vs Generate-and-Test

| Aspect | Generate-and-Test | Hill Climbing | Best-First (OR graph) |
|---|---|---|---|
| Uses feedback from evaluation? | ❌ | ✅ (local) | ✅ (global) |
| Remembers other nodes? | No | **No** (only current) | **Yes** (OPEN list) |
| Backtracking | Systematic version: yes | ❌ None | ✅ Can return to any earlier node |
| Memory | Low | **O(1)** | High |
| Gets stuck at local max? | – | ✅ **Yes** | ❌ No (will switch to a better branch) |
| Complete? | If exhaustive | ❌ | ✅ (finite space) |

---

# 8. Best-First Search – OR Graphs

## 8.1 Motivation
- **DFS** follows one path and may waste time on a bad branch.
- **BFS** explores all paths equally and is slow.
- **Best-first search** combines both: **follow the most promising path, but keep the other nodes on OPEN** so you can switch if the current path stops looking good.

## 8.2 OR Graphs

> An **OR graph** is a search graph in which **each node represents a state and each arc is an alternative way to proceed – only ONE branch has to succeed**. Reaching **any** goal node by **any** path solves the problem.

| | **OR graph** | **AND-OR graph** |
|---|---|---|
| Branches | **Alternatives** – any one suffices | Some branches are **AND** – **all** must be solved |
| Used for | State-space search (route finding, puzzles) | **Problem reduction** (decomposable problems, e.g., symbolic integration) |
| Solution | A **path** from start to a goal | A **sub-graph (tree)** |
| This module | ✅ Best-first, A\* | (not in this syllabus) |

```
       OR graph                          AND-OR graph
          A                                  A
        / | \    any ONE path             ┌───┴───┐
       B  C  D   to the goal              B     (C AND D)   ← both C and D needed
```

## 8.3 Data Structures

| Structure | Contents |
|---|---|
| **OPEN** | Nodes generated and evaluated (heuristic applied) but **not yet expanded** – a **priority queue** ordered by the heuristic value |
| **CLOSED** | Nodes **already expanded** – kept to check for repeated states (needed because the search space is a *graph*, not a tree) |
| **Parent links** | Each node remembers its best parent so the solution path can be rebuilt |

## 8.4 Best-First Search Algorithm (Rich)

```
Algorithm BEST_FIRST_SEARCH
1. Start with OPEN containing just the initial state.
2. Until a goal is found or there are no nodes left on OPEN:
   a. Pick the BEST node on OPEN (lowest heuristic value).
   b. Generate its successors.
   c. For each successor:
        i.  If it has NOT been generated before:
                evaluate it, add it to OPEN, and record its parent.
        ii. If it HAS been generated before:
                change the parent if this new path is BETTER than the previous one;
                in that case, update the cost of getting to this node and to any
                successors it may already have.
```

## 8.5 Worked Example (lower h = more promising)

Search tree with heuristic values in brackets; goal = **J**.

```
Step 1:        A

Step 2:        A                      OPEN = {B(3), C(5), D(1)}  → best = D
             / | \
         B(3) C(5) D(1)

Step 3:  expand D →  E(4), F(6)       OPEN = {B(3), E(4), C(5), F(6)} → best = B

Step 4:  expand B →  G(6), H(5)       OPEN = {E(4), C(5), H(5), F(6), G(6)} → best = E

Step 5:  expand E →  I(2), J(1)       OPEN = {J(1), I(2), C(5), H(5), F(6), G(6)} → best = J = GOAL ✅
```

| Step | OPEN (sorted by h) | Node chosen | CLOSED |
|:--:|---|:--:|---|
| 1 | A | A | A |
| 2 | D(1), B(3), C(5) | **D** | A, D |
| 3 | B(3), E(4), C(5), F(6) | **B** | A, D, B |
| 4 | E(4), C(5), H(5), F(6), G(6) | **E** | A, D, B, E |
| 5 | J(1), I(2), C(5), H(5), F(6), G(6) | **J → GOAL** ✅ | |

**Solution path:** A → D → E → J.
Notice at Step 3 the algorithm **switched** from D's subtree to B (3 < 4) – something hill climbing can never do.

### 🐍 Python – Best-first trace (tested)

```python
import heapq

children = {"A": [("B",3),("C",5),("D",1)], "D": [("E",4),("F",6)],
            "B": [("G",6),("H",5)],         "E": [("I",2),("J",1)]}
open_list = [(0, "A")]
closed, goal, step = [], "J", 1
while open_list:
    h, n = heapq.heappop(open_list)
    print(f"Step {step}: OPEN before pick = {sorted(open_list+[(h,n)])} -> pick {n}(h={h})")
    if n == goal:
        print("GOAL reached:", n); break
    closed.append(n)
    for c, hv in children.get(n, []):
        heapq.heappush(open_list, (hv, c))
    print("        CLOSED =", closed)
    step += 1
```

**Output**
```
Step 1: OPEN before pick = [(0, 'A')] -> pick A(h=0)
        CLOSED = ['A']
Step 2: OPEN before pick = [(1, 'D'), (3, 'B'), (5, 'C')] -> pick D(h=1)
        CLOSED = ['A', 'D']
Step 3: OPEN before pick = [(3, 'B'), (4, 'E'), (5, 'C'), (6, 'F')] -> pick B(h=3)
        CLOSED = ['A', 'D', 'B']
Step 4: OPEN before pick = [(4, 'E'), (5, 'C'), (5, 'H'), (6, 'F'), (6, 'G')] -> pick E(h=4)
        CLOSED = ['A', 'D', 'B', 'E']
Step 5: OPEN before pick = [(1, 'J'), (2, 'I'), (5, 'C'), (5, 'H'), (6, 'F'), (6, 'G')] -> pick J(h=1)
GOAL reached: J
```

## 8.6 Best-First Search Family

| Algorithm | Evaluation function |
|---|---|
| Greedy best-first | f(n) = h(n) |
| **A\*** | f(n) = g(n) + h(n) – best-first search on an OR graph with **cost-so-far included** |

> In Rich's A\* the evaluation is **f′ = g + h′**, where **g** = actual cost from start (and can be *revised* if a cheaper path is found – the "change the parent" step above) and **h′** = estimated cost to the goal.

---

# 9. Adversarial Search

## 9.1 Games as Search Problems
In **adversarial** (competitive) environments, another agent works **against** you. The best move depends on what the opponent will do, so a **plan** is replaced by a **strategy**.

**Class of games studied:** **two-player, zero-sum, deterministic, perfect-information, turn-taking** (tic-tac-toe, chess, checkers, Go). *Zero-sum:* one player's gain equals the other's loss.

### Formal definition

| Element | Meaning |
|---|---|
| **S₀** | Initial state (e.g., empty board) |
| **PLAYER(s)** | Whose turn: **MAX** or **MIN** |
| **ACTIONS(s)** | Legal moves |
| **RESULT(s, a)** | State after move *a* |
| **TERMINAL-TEST(s)** | Is the game over? |
| **UTILITY(s)** | Numeric payoff at terminal states (e.g., +1 win, 0 draw, −1 loss) |

**MAX** tries to **maximise** utility; **MIN** (the opponent) tries to **minimise** it.

## 9.2 Minimax Algorithm

**Idea:** Assume **both players play optimally**. The value of a node is:
- terminal → its **utility**
- MAX node → **maximum** of its children's values
- MIN node → **minimum** of its children's values

```
function MINIMAX(state, isMax):
    if TERMINAL(state): return UTILITY(state)
    if isMax:
        return max( MINIMAX(RESULT(state,a), false) for each action a )
    else:
        return min( MINIMAX(RESULT(state,a), true)  for each action a )
```

### Worked Example (textbook tree)

```
                     MAX  (root)  = 3
              ┌────────┼────────┐
            MIN₁      MIN₂      MIN₃
           =  3       =  2      =  2
          / | \      / | \     /  |  \
         3  12  8    2  4  6  14   5   2     ← leaf utilities
```

| MIN node | Leaves | MIN picks | 
|---|---|:--:|
| MIN₁ | 3, 12, 8 | **3** |
| MIN₂ | 2, 4, 6 | **2** |
| MIN₃ | 14, 5, 2 | **2** |

**MAX picks max(3, 2, 2) = 3** → root move leads to MIN₁. Minimax evaluates **all 9 leaves**.

### Properties

| Property | Value |
|---|---|
| Complete? | ✅ Yes (finite game tree) |
| Optimal? | ✅ Against an **optimal opponent** |
| Time | **O(b^m)** |
| Space | **O(b·m)** (DFS-style; O(m) if generating moves one at a time) |

> ⚠️ Chess has b ≈ 35, m ≈ 80 ⇒ about 35⁸⁰ nodes – **impossible to search fully**. Hence: **alpha-beta pruning + evaluation functions + depth cut-off**.

## 9.3 Alpha-Beta Pruning

**Idea:** Compute the **same minimax value** but **skip branches that cannot influence the final decision**.

| Symbol | Meaning |
|---|---|
| **α (alpha)** | Value of the **best (highest) choice found so far for MAX** along the path – a **lower bound** |
| **β (beta)** | Value of the **best (lowest) choice found so far for MIN** along the path – an **upper bound** |

**Pruning rule:** **if α ≥ β → stop exploring the remaining children of that node.**

```
function ALPHABETA(state, isMax, alpha, beta):
    if TERMINAL(state): return UTILITY(state)
    if isMax:
        v = -∞
        for each child:
            v = max(v, ALPHABETA(child, false, alpha, beta))
            alpha = max(alpha, v)
            if alpha ≥ beta: break          # β cut-off
        return v
    else:
        v = +∞
        for each child:
            v = min(v, ALPHABETA(child, true, alpha, beta))
            beta = min(beta, v)
            if alpha ≥ beta: break          # α cut-off
        return v
# Initial call: ALPHABETA(root, true, -∞, +∞)
```

### Trace on the same tree

| Step | Action | α | β | Result |
|:--:|---|:--:|:--:|---|
| 1 | Root MAX starts: α = −∞, β = +∞ | −∞ | +∞ | |
| 2 | Visit MIN₁ leaves **3, 12, 8** | −∞ | +∞ → 3 | MIN₁ = **3** → root α = **3** |
| 3 | MIN₂ first leaf **2** → MIN₂ ≤ 2 | 3 | 2 | **2 ≤ α(3)** → **PRUNE leaves 4 and 6** ✂️ |
| 4 | MIN₃ leaves **14, 5, 2** | 3 | 14 → 5 → 2 | After seeing 2 (≤ 3) MIN₃ is cut off – but 2 was the last leaf, so nothing more is saved |
| 5 | Root = max(3, 2, 2) | | | **3** (same answer as minimax) |

**Result:** value = **3**, **7 leaves evaluated instead of 9**, with 2 cut-offs.

### 🐍 Python – Minimax and Alpha-Beta on the tree (tested)

```python
import math

tree = [[3, 12, 8], [2, 4, 6], [14, 5, 2]]          # MAX root -> 3 MIN nodes -> leaves

def minimax(node, is_max, stats):
    if isinstance(node, int):
        stats["leaves"] += 1
        return node
    values = [minimax(child, not is_max, stats) for child in node]
    return max(values) if is_max else min(values)

def alphabeta(node, is_max, alpha, beta, stats):
    if isinstance(node, int):
        stats["leaves"] += 1
        return node
    if is_max:
        v = -math.inf
        for child in node:
            v = max(v, alphabeta(child, False, alpha, beta, stats))
            alpha = max(alpha, v)
            if alpha >= beta:
                stats["pruned"] += 1            # beta cut-off
                break
        return v
    v = math.inf
    for child in node:
        v = min(v, alphabeta(child, True, alpha, beta, stats))
        beta = min(beta, v)
        if alpha >= beta:
            stats["pruned"] += 1                # alpha cut-off
            break
    return v

s1 = {"leaves": 0}
print("Minimax   value =", minimax(tree, True, s1), "| leaves evaluated =", s1["leaves"])
s2 = {"leaves": 0, "pruned": 0}
print("Alpha-beta value =", alphabeta(tree, True, -math.inf, math.inf, s2),
      "| leaves evaluated =", s2["leaves"], "| cut-offs =", s2["pruned"])
```

**Output**
```
Minimax   value = 3 | leaves evaluated = 9
Alpha-beta value = 3 | leaves evaluated = 7 | cut-offs = 2
```

### Effectiveness

| Case | Complexity |
|---|---|
| Worst (bad move ordering) | O(b^m) – no pruning |
| **Best (perfect ordering)** | **O(b^(m/2))** – searches **twice as deep** in the same time |
| Random ordering | ≈ O(b^(3m/4)) |

**Move ordering matters:** try the likely-best moves first (captures first in chess, killer moves, iterative deepening results).

## 9.4 Evaluation Functions & Cut-off
Full search to terminal states is impossible in big games, so **stop at a depth limit** and use a **heuristic evaluation function Eval(s)** that estimates utility.

**Weighted linear form:** `Eval(s) = w₁·f₁(s) + w₂·f₂(s) + … + wₙ·fₙ(s)`

| Game | Features / weights |
|---|---|
| **Chess** | Material: pawn = 1, knight = 3, bishop = 3, rook = 5, queen = 9; plus king safety, pawn structure, mobility, centre control |
| **Tic-tac-toe** | `Eval = (number of lines still open for X) − (number of lines still open for O)`; +∞ / −∞ for a win/loss |

**Problems & fixes**

| Issue | Fix |
|---|---|
| **Horizon effect** – a damaging move is pushed just beyond the search depth | **Quiescence search** – keep searching "noisy" positions (captures) until they settle |
| Time limits | **Iterative deepening** – search depth 1, 2, 3… until time runs out and use the last complete result |
| Repeated positions | **Transposition tables** (hashing) |
| Games with chance (backgammon) | **Expectiminimax** – add chance nodes with expected values |
| Huge branching (Go) | **Monte-Carlo Tree Search** (+ neural networks, as in AlphaGo) |

> 🏆 **Deep Blue (1997)** used alpha-beta search with a hand-tuned evaluation function and special hardware (about 200 million positions/second).

## 9.5 🐍 Python – Tic-Tac-Toe: Minimax vs Alpha-Beta (tested)

```python
import math

LINES = [(0,1,2),(3,4,5),(6,7,8),(0,3,6),(1,4,7),(2,5,8),(0,4,8),(2,4,6)]

def winner(b):
    for x, y, z in LINES:
        if b[x] != " " and b[x] == b[y] == b[z]:
            return b[x]
    return None

count = 0
def minimax(b, player):
    """+1 if X wins, -1 if O wins, 0 draw.  X = MAX, O = MIN."""
    global count
    count += 1
    w = winner(b)
    if w: return 1 if w == "X" else -1
    if " " not in b: return 0
    vals = []
    for i in range(9):
        if b[i] == " ":
            b[i] = player
            vals.append(minimax(b, "O" if player == "X" else "X"))
            b[i] = " "
    return max(vals) if player == "X" else min(vals)

def alphabeta(b, player, alpha, beta):
    global count
    count += 1
    w = winner(b)
    if w: return 1 if w == "X" else -1
    if " " not in b: return 0
    if player == "X":
        v = -math.inf
        for i in range(9):
            if b[i] == " ":
                b[i] = "X"
                v = max(v, alphabeta(b, "O", alpha, beta))
                b[i] = " "
                alpha = max(alpha, v)
                if alpha >= beta: break
        return v
    v = math.inf
    for i in range(9):
        if b[i] == " ":
            b[i] = "O"
            v = min(v, alphabeta(b, "X", alpha, beta))
            b[i] = " "
            beta = min(beta, v)
            if alpha >= beta: break
    return v

board = [" "] * 9
count = 0; r1 = minimax(board, "X");  n1 = count
count = 0; r2 = alphabeta(board, "X", -math.inf, math.inf); n2 = count
print(f"Empty board value: minimax={r1}, alpha-beta={r2}  (0 = draw with perfect play)")
print(f"Positions searched: minimax = {n1:,} | alpha-beta = {n2:,}")
```

**Output**
```
Empty board value: minimax=0, alpha-beta=0  (0 = draw with perfect play)
Positions searched: minimax = 549,946 | alpha-beta = 18,297
```
> Same answer (**tic-tac-toe is a draw with perfect play**), but alpha-beta searched about **30× fewer positions** (549,946 → 18,297).

---

# 10. Master Comparison Tables

## 10.1 All Strategies

| Algorithm | Type | f(n) / ordering | Complete | Optimal | Time | Space |
|---|---|---|:--:|:--:|:--:|:--:|
| **BFS** | Uninformed | Queue (FIFO) | ✅ | ✅ (unit cost) | O(b^d) | O(b^d) |
| **DFS** | Uninformed | Stack (LIFO) | ❌ | ❌ | O(b^m) | O(bm) |
| **IDDFS** | Uninformed | Repeated DLS | ✅ | ✅ (unit cost) | O(b^d) | O(bd) |
| **Uniform-cost** | Uninformed | g(n) | ✅ | ✅ | O(b^(1+⌊C\*/ε⌋)) | same |
| **Greedy best-first** | Informed | h(n) | ❌ (tree) | ❌ | O(b^m) | O(b^m) |
| **A\*** | Informed | g(n) + h(n) | ✅ | ✅ (admissible h) | exp. (good h helps) | O(b^d) |
| **Hill climbing** | Local | Better neighbour | ❌ | ❌ | O(path length) | **O(1)** |
| **Best-first (OR graph)** | Informed | h(n) via OPEN list | ✅ (finite) | ❌ | O(b^m) | O(b^m) |
| **Minimax** | Adversarial | max/min of children | ✅ | ✅ (vs. optimal opp.) | O(b^m) | O(bm) |
| **Alpha-beta** | Adversarial | minimax + pruning | ✅ | ✅ | O(b^(m/2)) best | O(bm) |

## 10.2 Uninformed vs Informed

| Basis | Uninformed (Blind) | Informed (Heuristic) |
|---|---|---|
| Knowledge used | Only problem definition | Problem-specific heuristic h(n) |
| Efficiency | Low – explores many irrelevant nodes | High – directed towards the goal |
| Time & space | Usually exponential, large | Usually far less (with a good h) |
| Optimality | Possible (BFS, UCS) | Possible (A\* with admissible h) |
| Examples | BFS, DFS, UCS, IDDFS | Greedy, A\*, Hill climbing |
| Implementation | Simple | Needs a good heuristic design |

## 10.3 Hill Climbing – Simple vs Steepest-Ascent

| Basis | Simple | Steepest-ascent |
|---|---|---|
| Moves to | **First** better neighbour | **Best** neighbour |
| Neighbours examined | Until first improvement | **All** every iteration |
| Cost per step | Low | Higher |
| Quality of path | May take more steps | Fewer, steeper steps |
| Stuck at | Local max / plateau / ridge | Local max / plateau / ridge |

---

# 11. Which Algorithm to Use? (Production View)

| Real-world need | Suitable technique |
|---|---|
| **Shortest route in a road network** (GPS) | **A\*** with straight-line/landmark heuristics (variants of A\* and Dijkstra are used in map software) |
| **Game AI pathfinding** (NPC movement on grid) | **A\*** with Manhattan / octile distance |
| **Solving puzzles, planners, robotics** | A\* / IDA\* with domain heuristics |
| **Memory-constrained, depth unknown** | **IDDFS** |
| **Web crawlers** | BFS (level by level; politeness queue) |
| **Dependency resolution, maze exploration, topological sort** | DFS |
| **Scheduling, timetabling, circuit layout, parameter tuning** | **Hill climbing + random restarts / simulated annealing** (local search – huge spaces, only the final state matters) |
| **Two-player board games** | **Alpha-beta** with evaluation function + iterative deepening; **MCTS** for very large branching (Go) |
| **Small combinatorial puzzles / brute-force verification** | Generate-and-test (with pruning → backtracking) |

---

# 12. Exam Quick Answers

## 12.1 Two-Mark Answers

| Question | Answer |
|---|---|
| What is a heuristic? | A rule of thumb/technique that improves search efficiency, possibly sacrificing completeness or optimality. |
| Define uninformed search | Search that has **no information beyond the problem definition**; cannot tell which node is closer to the goal (BFS, DFS). |
| Data structure used by BFS and DFS | BFS → **queue (FIFO)**; DFS → **stack (LIFO)**. |
| Time and space of BFS | O(b^d) both. |
| Why is DFS not complete? | It can descend an **infinite or cyclic branch** forever. |
| Define f(n) in A\* | f(n) = g(n) + h(n) – estimated cost of the cheapest solution through n. |
| What is an admissible heuristic? | One that **never overestimates** the true cost to the goal. |
| Define greedy best-first search | Expands the node with the lowest h(n); f(n) = h(n). |
| Define hill climbing | A local search that repeatedly moves to a better neighbouring state and stops when none exists. |
| Name three problems of hill climbing | **Local maxima, plateau, ridge.** |
| What is an OR graph? | A graph where each node's branches are **alternatives**; solving **any one** suffices. |
| Purpose of OPEN and CLOSED lists | OPEN = generated, not expanded; CLOSED = already expanded (to avoid repeats). |
| What is generate-and-test? | Generate a candidate solution, test whether it is a solution, repeat until found. |
| What is alpha-beta pruning? | A technique that prunes branches that cannot affect the minimax decision (when α ≥ β). |
| What are MAX and MIN? | MAX tries to maximise the utility (our player); MIN tries to minimise it (the opponent). |
| Manhattan distance heuristic? | Sum of horizontal + vertical distances of each tile from its goal position. |

## 12.2 Five-Mark Answer Outlines

**(a) BFS vs DFS** → definition of each, data structure, properties table (Section 2.3), one example tree with traversal order.

**(b) A\* algorithm with example** → f = g + h, algorithm steps, Romania trace (Arad → Sibiu → R. Vilcea → Pitesti → Bucharest = 418), admissibility.

**(c) Problems of hill climbing** → local maximum, plateau, ridge – each with a remedy (Section 7.5) + diagram.

**(d) Generate-and-test** → algorithm, systematic vs random, British-Museum, pros/cons, improvement ideas (DENDRAL).

**(e) Best-first search on OR graphs** → OPEN/CLOSED, algorithm, small trace table.

**(f) Minimax** → game formulation, algorithm, tree example with values.

**(g) Alpha-beta pruning** → α, β meaning, pruning rule, trace on the 3-MIN tree, best-case O(b^(m/2)).

## 12.3 Ten-Mark Answer Skeletons

1. **Explain uninformed search strategies (BFS, DFS) with algorithms, examples, and complexity** → algorithms + trace on the 7-node tree + properties + comparison table + IDDFS mention.
2. **Explain A\* search. Prove it is optimal. Compare with Greedy best-first** → algorithm, Romania example (both traces), admissible/consistent, proof (Section 5.3), table 5.6.
3. **Explain hill climbing: simple, steepest-ascent; discuss its drawbacks and remedies** → both algorithms, diagram of landscape, three problems + solutions, comparison with best-first.
4. **Explain best-first search with OR graphs and the algorithm; trace an example** → OR vs AND-OR, OPEN/CLOSED, Rich's algorithm, trace table (Section 8.5), relation to A\*.
5. **Explain adversarial search with minimax and alpha-beta pruning** → game formulation, minimax algorithm + example, alpha-beta with trace, evaluation function, effectiveness.
6. **Describe heuristic search techniques: generate-and-test and hill climbing** → both algorithms, comparison table 7.7, examples.

---

# 13. Probable Questions (with Hints)

| # | Question | Hint |
|:--:|---|---|
| 1 | Differentiate uninformed and informed search. | Table 10.2 |
| 2 | Explain BFS with algorithm and an example. | Sec 2.1 trace |
| 3 | Explain DFS. Why is it not optimal? | Sec 2.2; deep wrong goal returned first |
| 4 | Compare BFS and DFS. | Table 2.3 |
| 5 | What is a heuristic function? Give heuristics for the 8-puzzle. | Sec 3; h₁ = 5, h₂ = 10 worked example |
| 6 | Explain Greedy best-first search. Is it optimal? | Sec 4; Romania 450 vs 418 |
| 7 | Explain A\* with an example. | Sec 5.2 table |
| 8 | Prove that A\* is optimal with an admissible heuristic. | Sec 5.3 |
| 9 | Difference between admissible and consistent heuristics. | Table 3.4 |
| 10 | Explain generate-and-test. Give an example. | Sec 6; SEND+MORE |
| 11 | Explain simple hill climbing. | Sec 7.2 algorithm |
| 12 | Difference between simple and steepest-ascent hill climbing. | Table 10.3 |
| 13 | Local maxima, plateau and ridge – explain and give remedies. | Table 7.5 |
| 14 | Explain best-first search and OR graphs. | Sec 8 |
| 15 | Difference between OR graph and AND-OR graph. | Table 8.2 |
| 16 | Explain minimax with an example. | Sec 9.2 |
| 17 | Explain alpha-beta pruning with an example tree. | Sec 9.3 trace |
| 18 | What is an evaluation function? Design one for tic-tac-toe/chess. | Sec 9.4 |
| 19 | Compare hill climbing and best-first search. | Table 7.7 |
| 20 | Explain IDDFS and why it is useful. | Table 2.4 |

---

# 14. One-Page Cheat Sheet

```
SEARCH CRITERIA : Completeness • Optimality • Time • Space      (b = branching, d = goal depth, m = max depth)

UNINFORMED
  BFS   : queue  | complete ✔ | optimal ✔ (unit cost) | time O(b^d) | space O(b^d)  ← memory problem
  DFS   : stack  | complete ✘ | optimal ✘             | time O(b^m) | space O(bm)   ← tiny memory
  IDDFS : BFS completeness + DFS memory → O(b^d) time, O(bd) space
  UCS   : expand lowest g(n)  (Dijkstra)

INFORMED
  h(n)  = estimated cost n → goal ;  g(n) = cost start → n
  Greedy: f = h        → fast, NOT optimal, NOT complete (tree)
  A*    : f = g + h    → complete, OPTIMAL if h admissible (never overestimates)
          consistent (h(n) ≤ c + h(n')) ⇒ admissible ;  h2 ≥ h1 ⇒ h2 dominates
  8-puzzle: h1 = misplaced tiles ; h2 = Manhattan distance (better)

GENERATE & TEST : generate → test → repeat | exhaustive | = DFS w/ backtracking | "British Museum"
HILL CLIMBING   : move to better neighbour, no memory, no backtracking
   simple = first better | steepest = best neighbour
   Problems: LOCAL MAX (backtrack/restart) • PLATEAU (big jump) • RIDGE (apply ≥2 rules)
BEST-FIRST (OR graph): OPEN (priority queue) + CLOSED ; pick best on OPEN ; update parent if better path

ADVERSARIAL     : MAX vs MIN, zero-sum, perfect information
   Minimax    : MAX → max of children ; MIN → min of children ; O(b^m)
   Alpha-beta : α = MAX's best so far (lower bound) ; β = MIN's best so far (upper bound)
                PRUNE when α ≥ β ; best case O(b^(m/2)) ; same answer as minimax
   Cut-off + Eval(s) = Σ wi·fi(s) ; fixes: quiescence, iterative deepening
```

---

# 15. Common Mistakes & Mnemonics

## 15.1 Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| "BFS uses a stack" | **BFS = queue; DFS = stack** |
| Saying DFS is complete | Only in **finite** spaces with repeat-checking |
| Saying greedy best-first is optimal | **Not optimal** (Romania: 450 vs 418) |
| Using f = h for A\* | **f = g + h** |
| Saying an admissible heuristic can overestimate | **Never overestimates** (h ≤ h\*) |
| Claiming hill climbing can backtrack | It **keeps no memory** – cannot backtrack |
| Confusing OR graph with AND-OR graph | OR = **any one** branch; AND = **all** branches needed |
| Marking nodes as goal when generated (in A\*) | Goal test when **selected for expansion** (to guarantee optimality) |
| Pruning when α > β only | Prune when **α ≥ β** |
| Forgetting alpha-beta gives the **same value** as minimax | It only saves work – never changes the result |
| Stating minimax time as O(b·m) | Time **O(b^m)**; space O(bm) |

## 15.2 Mnemonics

- **Search properties:** **C-O-T-S** → **C**omplete, **O**ptimal, **T**ime, **S**pace.
- **BFS = Queue, DFS = Stack:** *"BFS lines up for a movie (Queue); DFS stacks plates (Stack)."*
- **A\*:** *"A-star = Add the Aggregate: g + h."*
- **Hill-climbing problems:** **L-P-R** → **L**ocal maximum, **P**lateau, **R**idge.
- **Alpha-beta:** *"Alpha = MAX's floor, Beta = MIN's ceiling. When the floor reaches the ceiling – CUT."*
- **Admissible:** *"Optimistic, never pessimistic."*

---

# 16. 9-Hour Study Plan

| Hour | Topic | Activity |
|:--:|---|---|
| 1 | Search fundamentals + BFS | Formulate the 8-puzzle; trace BFS on the 7-node tree |
| 2 | DFS, IDDFS, comparison | Trace DFS; write BFS vs DFS table from memory; run the code |
| 3 | Heuristics, greedy best-first | Compute h₁, h₂ for the 8-puzzle example by hand |
| 4 | A\* algorithm + Romania example | Reproduce the A\* trace table; learn the optimality proof |
| 5 | Generate-and-test + hill climbing | Write the algorithms; draw the landscape with local max/plateau/ridge |
| 6 | Best-first on OR graphs | Redo the 5-step OPEN/CLOSED trace; OR vs AND-OR |
| 7 | Minimax | Evaluate 3 different small game trees by hand |
| 8 | Alpha-beta + evaluation functions | Trace α, β on the sample tree; write the chess/tic-tac-toe Eval |
| 9 | Revision | Cheat sheet from memory; solve questions in Section 13 |

---




## 📚 References

1. Elaine Rich, Kevin Knight, Shivashankar B. Nair – *Artificial Intelligence*, 3rd Ed., McGraw-Hill (Chapter 3 – Heuristic Search Techniques)
2. Stuart Russell & Peter Norvig – *Artificial Intelligence: A Modern Approach*, Chapters 3 (Solving Problems by Searching), 5 (Adversarial Search)
3. Hart, Nilsson, Raphael – *A Formal Basis for the Heuristic Determination of Minimum Cost Paths* (1968) – original A\* paper

---

> ⭐ **Exam tip:** For every search algorithm, give **(1) idea, (2) algorithm/data structure, (3) a traced example, (4) the four properties (C-O-T-S), (5) one advantage and one limitation.** That structure covers almost any question in this module.
