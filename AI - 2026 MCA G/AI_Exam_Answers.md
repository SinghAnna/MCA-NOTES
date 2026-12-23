# Artificial Intelligence (8CSAI6131): Exam Answers

**I Semester MCA**

Har question mein pehle **💡 Samjho** (Hinglish mein, samajhne ke liye) hai, phir **✍️ Exam Answer** (English mein, paper mein likhne ke liye).

---

## Q1. Define AI. Explain the goals and Knowledge System of AI. (5 Marks)

### 💡 Samjho
AI matlab machine ko aisa banana ki wo **dekhe, soche, seekhe aur decision le**. Knowledge System ek "digital expert" hai, jaise doctor ke paas knowledge hoti hai aur wo dimaag lagakar bimari batata hai.

### ✍️ Exam Answer
**Definition:** Artificial Intelligence is the branch of computer science that builds intelligent agents which can perceive their environment, reason, learn from experience and take actions to achieve goals.

**Goals of AI**
1. **Scientific goal:** To understand human intelligence (reasoning, learning, perception, language) by modelling it computationally.
2. **Engineering goal:** To build systems that solve real-world problems, e.g. medical diagnosis, fraud detection, translation.
3. **Operational goals:** To create expert systems, automated learning and human-like problem solving.

**Knowledge System (Knowledge-Based System)**
It uses stored facts and rules to draw conclusions.

```
 Expert --> Knowledge Acquisition --> Knowledge Base
                                            |
                                            v
 User <--> User Interface + Explanation <--> Inference Engine
```

| Component | Work | Aasaan bhasha mein |
|---|---|---|
| Knowledge Base | Stores facts and IF–THEN rules | Dimaag ki memory |
| Inference Engine | Applies rules (forward / backward chaining) | Sochne wala part |
| Knowledge Acquisition | Collects and updates knowledge | Padhai karna |
| Explanation Facility and UI | Explains how and why | "Maine ye kyun bola" |

**Example:** IF fever AND cough THEN possible flu.

---

## Q2. Describe the categories of Production System. (5 Marks)

### 💡 Samjho
Production system = **"Agar ye condition hai, to ye action karo"** wale rules.
- **Monotonic:** ek rule lagane se doosra rule band **nahi** hota.
- **Non-monotonic:** ek rule lagane se doosra rule band **ho sakta** hai.
- **Partially commutative:** allowed order badlo, result **same**.
- **Commutative:** Monotonic **+** Partially commutative.

### ✍️ Exam Answer
**Definition:** A Production System consists of (i) a set of rules of the form *Condition → Action*, (ii) a working memory holding the current state, and (iii) a control strategy that selects which rule to apply.

| Category | Meaning | Example |
|---|---|---|
| Monotonic | Applying a rule never prevents the later application of another applicable rule | Theorem proving |
| Non-monotonic | Applying a rule may block or invalidate other rules | Robot navigation |
| Partially commutative | If a rule sequence turns state X into Y, any allowable permutation also turns X into Y | 8-Puzzle, Blocks World |
| Commutative | Both monotonic and partially commutative | Theorem proving |

---

## Q3. Explain the steps in building an AI system. (5 Marks)

### 💡 Samjho
Yaad rakhne ki trick: **D-A-K-A-I-T**
**D**efine → **A**nalyse → **K**nowledge → **A**lgorithm → **I**mplement → **T**est

### ✍️ Exam Answer
1. **Problem definition:** Specify initial state, goal state, constraints and success measures.
2. **Problem analysis:** Check whether the environment is deterministic or stochastic, static or dynamic, fully or partially observable.
3. **Knowledge representation:** Use state-space graphs, semantic networks, frames or predicate logic.
4. **Algorithm selection:** Choose BFS, DFS, A*, Best-First or machine learning.
5. **Implementation and training:** Code the system and give it knowledge or training data.
6. **Testing and refinement:** Test accuracy, time and space, improve, deploy and monitor.

---

## Q4. Expand DFS. Write its algorithm with an example. (5 Marks)

### 💡 Samjho
DFS = **pehle gehraai mein jao**. Ek raasta end tak pakdo, kuch na mile to wapas aao (backtrack). **Stack** use hota hai: jo last mein gaya, wo pehle niklega.

### ✍️ Exam Answer
**DFS = Depth-First Search.** It is an uninformed search that explores as deep as possible along a branch before backtracking. It uses a **Stack (LIFO)** or recursion.

```
DFS(Graph, Start, Goal)
1. STACK = empty, VISITED = empty
2. Push Start onto STACK
3. While STACK is not empty:
     Current = Pop(STACK)
     If Current == Goal: return "Found"
     If Current not in VISITED:
          Add Current to VISITED
          Push unvisited neighbours (right to left)
4. Return "Not Found"
```

**Example (Goal = E)**

```
            A
          /   \
         B     C
        / \   / \
       D   E F   G
```

| Step | Popped | Stack after (top on right) |
|---|---|---|
| 1 | A | C, B |
| 2 | B | C, E, D |
| 3 | D | C, E |
| 4 | E | **Goal found** |

**Traversal order:** A → B → D → E

**Time:** O(b^m)  **Space:** O(b × m)
(b = branching factor, m = maximum depth)

---

## Q5. Expand BFS. Write its algorithm with an example and compare with DFS. (5 Marks)

### 💡 Samjho
BFS = **level by level**. Pehle saare padosi, phir unke padosi. **Queue** use hoti hai: ticket line jaisa, jo pehle aaya wo pehle jayega.

### ✍️ Exam Answer
**BFS = Breadth-First Search.** It visits all nodes at one depth before moving to the next. It uses a **Queue (FIFO)**.

```
BFS(Graph, Start, Goal)
1. QUEUE = empty, VISITED = empty
2. Enqueue Start and mark it visited
3. While QUEUE is not empty:
     Current = Dequeue(QUEUE)
     If Current == Goal: return "Found"
     For each neighbour N of Current not visited:
          Mark N visited and Enqueue N
4. Return "Not Found"
```

**Example (same tree, Goal = E)**

| Step | Dequeued | Queue after |
|---|---|---|
| 1 | A | B, C |
| 2 | B | C, D, E |
| 3 | C | D, E, F, G |
| 4 | D | E, F, G |
| 5 | E | **Goal found** |

**Traversal order:** A → B → C → D → E

**Time and Space:** O(b^d), where d = depth of the shallowest goal

**DFS vs BFS**

| Point | DFS | BFS |
|---|---|---|
| Data structure | Stack | Queue |
| Strategy | Depth first | Level by level |
| Complete? | No (in infinite-depth graphs) | Yes (finite branching factor) |
| Optimal? | No | Yes, if all step costs are equal |
| Memory | Low | High |

---

## Q6. Explain A* Search with evaluation function, steps and example. (5 Marks)

### 💡 Samjho
A* = **smart search**. Ye do cheezein jodta hai:
- **g(n)** = ab tak kitna chale (actual cost)
- **h(n)** = aage kitna bacha hai (andaaza)

Jiska **f = g + h** sabse kam, use pehle expand karo. Jaise Google Maps.

### ✍️ Exam Answer
A* is an informed best-first search that finds the lowest-cost path.

**f(n) = g(n) + h(n)**

**Admissibility:** h(n) must never overestimate the true remaining cost, i.e. **h(n) ≤ h\*(n)**. Then A* is optimal. (The version below, which never reopens CLOSED nodes, needs a *consistent* heuristic to guarantee this in every graph.)

```
A_Star(Graph, Start, Goal)
1. OPEN = {Start}, CLOSED = empty
2. While OPEN is not empty:
     Current = node in OPEN with lowest f
     If Current == Goal: return path
     Move Current to CLOSED
     For each neighbour N not in CLOSED:
          new_g = g(Current) + cost(Current, N)
          If N not in OPEN or new_g < g(N):
               parent(N) = Current
               g(N) = new_g
               f(N) = g(N) + h(N)
               Add N to OPEN
3. Return "No path"
```

**Example**

Edges: S→A(1), S→B(4), A→C(2), A→G(7), B→G(2), C→G(3)
Heuristics: h(S)=6, h(A)=4, h(B)=2, h(C)=2, h(G)=0

| Step | Expanded | Calculation | OPEN after |
|---|---|---|---|
| 1 | S | A = 1+4 = 5, B = 4+2 = 6 | A(5), B(6) |
| 2 | A | C = 3+2 = 5, G = 8+0 = 8 | C(5), B(6), G(8) |
| 3 | C | G = 6+0 = 6 (better than 8) | B(6), G(6) |
| 4 | G | Goal reached | |

**Answer:** S → A → C → G, **Cost = 6**

> **Note:** S → B → G ka cost bhi 4 + 2 = 6 hai. Yaani **do optimal paths** hain. Paper mein ye line likhna: *"S → B → G is another optimal path with the same cost 6."*

---

## Q7. Define Game Tree and find the optimal move using Min-Max. (5 Marks)

### 💡 Samjho
Do players hain. **MAX** sabse bada number chunta hai, **MIN** sabse chhota. Calculation hamesha **neeche se upar** hoti hai.

### ✍️ Exam Answer
**Game Tree:** A tree showing all possible moves of a two-player, turn-based, zero-sum game. Nodes are game states, edges are moves and leaf nodes hold utility values.

```
                        A (MAX)
                 /                  \
            B (MIN)                C (MIN)
           /       \              /       \
       D (MAX)   E (MAX)      F (MAX)   G (MAX)
       /   \      /   \        /   \      /   \
      H     I    J     K      L     M    N     O
     -1     4    2     6     -3    -5    0     7
```

| Level | Calculation |
|---|---|
| MAX | D = max(-1, 4) = **4** |
| MAX | E = max(2, 6) = **6** |
| MAX | F = max(-3, -5) = **-3** |
| MAX | G = max(0, 7) = **7** |
| MIN | B = min(4, 6) = **4** |
| MIN | C = min(-3, 7) = **-3** |
| MAX | A = max(4, -3) = **4** |

**Answer:** Optimal value = **4**. MAX should move to **B**. Optimal path: **A → B → D → I**

---

## Q8. Case Study: Autonomous Drone Navigation (5 Marks)

### 💡 Samjho
Drone ko hospital se patient tak dawai le jaani hai: **sabse chhota aur safe** raasta chahiye. Distances alag-alag hain aur patient ki location pata hai, isliye **A\*** best hai.

### ✍️ Exam Answer
**1. Algorithm selected:** Option C, **A\* Search**

**2. Reasons**
- Handles different edge costs (distance, wind, altitude).
- Straight-line distance to the patient is an admissible heuristic.
- No-fly zones and buildings are treated as blocked nodes.
- **DFS** is unsuitable: it ignores cost and may waste battery.
- **BFS** is unsuitable: it minimises the number of hops, not distance, and uses more memory.

**3. Application**

H = Hospital, P = Patient, X = No-Fly Zone

```
        2         3         4
   H ------- A ------- C ------- P
   | \       |                   |
   |  \      | 2                 | 2
   |   X     |                   |
   |  3      |         2         |
   +-------- B ----------------- D
          (blocked: X)
```

Edges: H→A(2), H→B(3), H→X(blocked), A→C(3), A→B(2), B→D(2), C→P(4), D→P(2)
Heuristics: h(H)=6, h(A)=5, h(B)=3.5, h(C)=3.5, h(D)=2, h(P)=0

| Step | Expanded | f = g + h | OPEN after |
|---|---|---|---|
| 1 | H | A = 2+5 = 7, B = 3+3.5 = 6.5, X skipped | B(6.5), A(7) |
| 2 | B | D = 5+2 = 7 | A(7), D(7) |
| 3 | D | P = 7+0 = 7 | A(7), P(7) |
| 4 | P | Goal reached | |

**Answer:** H → B → D → P, **Total = 7 km** (ties at f = 7 broken in favour of D, then P)

**4. Evaluation**
- **Optimal:** finds the 7 km path. The route H → A → C → P would be 9 km.
- **Comparison:** BFS, visiting A before B, would return the 9 km route because both routes have 3 hops.
- **Efficient:** nodes A and C are never expanded.
- **Limitation:** standard A* assumes a static map. For moving obstacles, use **D\* Lite** or re-planning.

---

## ⚡ Last-Minute Revision

| Topic | Ek line mein yaad rakho |
|---|---|
| AI | Perceive, Reason, Learn, Act |
| Production System | Rules + Working Memory + Control Strategy |
| Building AI | D-A-K-A-I-T |
| DFS | Stack, gehraai, kam memory |
| BFS | Queue, level-wise, zyada memory |
| A* | f = g + h |
| Min-Max | MAX bada, MIN chhota, neeche se upar |
| Drone case | A*, H → B → D → P, 7 km |

**Exam tip:** Har answer mein **definition + diagram/table + example + final answer** likho. Best of luck! 👍
