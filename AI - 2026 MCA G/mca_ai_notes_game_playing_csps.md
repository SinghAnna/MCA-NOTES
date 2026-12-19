# Artificial Intelligence: Game Playing & Constraint Satisfaction Problems (CSPs)
**Target Audience:** MCA (Master of Computer Applications)  
**Focus:** In-depth Theory, Algorithmic Complexity, & Production-Oriented Implementation

---

# Part 1: Game Playing & Adversarial Search

## 1.1 Introduction to Adversarial Search
In single-agent search (like A* or BFS), the environment is static, and the agent only needs to find a path to a goal state. In **multi-agent competitive environments** (games), agents have conflicting goals. This gives rise to **adversarial search**.

### Characteristics of Classic AI Games (Deterministic, Zero-Sum)
*   **Deterministic:** No chance elements (e.g., no dice rolls). The outcome of an action is fully predictable.
*   **Turn-Taking:** Agents move alternately.
*   **Two-Player:** Usually modeled as MAX (our agent) and MIN (the opponent).
*   **Zero-Sum:** One player's gain is the other player's loss. The sum of utilities at any terminal state is constant (often $0$, e.g., $+1$ for win, $-1$ for loss, $0$ for draw).
*   **Perfect Information:** All players have complete knowledge of the current state of the game (e.g., Chess, Go, Tic-Tac-Toe). *Contrast with imperfect information games like Poker.*

---

## 1.2 Formal Definition of a Game
A game can be formally defined as a search problem with the following components:

1.  **$S_0$ (Initial State):** Specifies how the game is set up at the start.
2.  **$\text{PLAYER}(s)$:** Defines which player has the move in state $s$.
3.  **$\text{ACTIONS}(s)$:** Returns the set of legal moves in state $s$.
4.  **$\text{RESULT}(s, a)$:** The transition model, which defines the state resulting from taking action $a$ in state $s$.
5.  **$\text{TERMINAL-TEST}(s)$:** Returns `true` when the game is over (terminal state), `false` otherwise.
6.  **$\text{UTILITY}(s, p)$:** A utility function (objective function/payoff function) that defines the final numeric value for a game that ends in terminal state $s$ for a player $p$.

---

## 1.3 The Minimax Algorithm
The **Minimax algorithm** computes the optimal move for MAX by assuming that MIN will play optimally (i.e., MIN will always try to minimize MAX's utility).

### Mathematical Formulation
The minimax value of a state $s$ is defined recursively as:

$$\text{MINIMAX}(s) = \begin{cases} \text{UTILITY}(s) & \text{if } \text{TERMINAL-TEST}(s) \\ \max_{a \in \text{ACTIONS}(s)} \text{MINIMAX}(\text{RESULT}(s, a)) & \text{if } \text{PLAYER}(s) = \text{MAX} \\ \min_{a \in \text{ACTIONS}(s)} \text{MINIMAX}(\text{RESULT}(s, a)) & \text{if } \text{PLAYER}(s) = \text{MIN} \end{cases}$$

### Pseudocode
```python
def minimax_decision(state):
    return max(actions(state), key=lambda a: min_value(result(state, a)))

def max_value(state):
    if terminal_test(state):
        return utility(state)
    v = float('-inf')
    for a in actions(state):
        v = max(v, min_value(result(state, a)))
    return v

def min_value(state):
    if terminal_test(state):
        return utility(state)
    v = float('inf')
    for a in actions(state):
        v = min(v, max_value(result(state, a)))
    return v
```

### Complexity Analysis
Let $b$ be the branching factor (average legal moves per state) and $m$ be the maximum depth of the game tree.
*   **Completeness:** Yes (if the tree is finite).
*   **Optimality:** Yes (against an optimal opponent).
*   **Time Complexity:** $O(b^m)$ — Performs a complete depth-first exploration of the game tree.
*   **Space Complexity:** $O(b \cdot m)$ if generating all actions at once, or $O(m)$ if generating actions one at a time.

> **Production Reality:** For Chess ($b \approx 35$, $m \approx 100$), $b^m \approx 35^{100} \approx 10^{154}$, making pure Minimax computationally impossible.

---

## 1.4 Optimal Decisions in Multiplayer Games
When a game has $n > 2$ players (e.g., 3-player risk, Free-for-all board games), the single scalar utility value is replaced by a **utility vector** of size $n$:

$$\vec{V}(s) = \langle v_1, v_2, \dots, v_n \rangle$$

where $v_i$ is the utility for player $i$.

*   At any node where it is Player $i$'s turn ($\text{PLAYER}(s) = i$), Player $i$ chooses the action $a$ that **maximizes the $i$-th component** of the utility vector backed up from the children.
*   **Alliances:** Multiplayer games allow for emergent alliances. If Player A and Player B realize that attacking Player C maximizes both of their vector components, they will cooperate implicitly without explicit communication.

---

## 1.5 Alpha-Beta Pruning
**Alpha-Beta pruning** is an optimization technique for Minimax that eliminates branches of the search tree that cannot possibly influence the final decision. It computes the **exact same decision** as Minimax.

### Key Parameters
*   $\alpha$ (Alpha): The value of the **best (highest-value) choice** found so far along the path for **MAX**. Initialized to $-\infty$.
*   $\beta$ (Beta): The value of the **best (lowest-value) choice** found so far along the path for **MIN**. Initialized to $+\infty$.

### Pruning Condition
Whenever $\alpha \ge \beta$, the remaining children of the current node can be **pruned (ignored)**.

### Pseudocode
```python
def alpha_beta_search(state):
    v = max_value(state, float('-inf'), float('inf'))
    # Return the action in actions(state) with value v

def max_value(state, alpha, beta):
    if terminal_test(state):
        return utility(state)
    v = float('-inf')
    for a in actions(state):
        v = max(v, min_value(result(state, a), alpha, beta))
        if v >= beta:
            return v  # Beta cutoff
        alpha = max(alpha, v)
    return v

def min_value(state, alpha, beta):
    if terminal_test(state):
        return utility(state)
    v = float('inf')
    for a in actions(state):
        v = min(v, max_value(result(state, a), alpha, beta))
        if v <= alpha:
            return v  # Alpha cutoff
        beta = min(beta, v)
    return v
```

### Move Ordering & Efficiency
The effectiveness of Alpha-Beta pruning heavily depends on the order in which states are examined:
*   **Worst-Case Ordering:** $O(b^m)$ (no pruning occurs).
*   **Optimal Ordering:** Best moves are examined first. Time complexity reduces to $O(b^{m/2})$.
    *   *Impact:* In the same amount of time, Alpha-Beta can search **twice as deep** as standard Minimax.
*   **Random Ordering:** Approximately $O(b^{3m/4})$.

### Production Optimizations for Alpha-Beta
1.  **Transposition Tables:** Games often reach the same board state via different move sequences (transpositions). Using **Zobrist Hashing** to store evaluated states in a hash table prevents redundant recalculations.
2.  **Killer Move Heuristic:** Moves that caused a cutoff at the same depth in a sibling branch are tried first.
3.  **Iterative Deepening:** Search to depth $1$, then $2$, then $3$, up to a time limit. The move ordering learned from depth $d-1$ dramatically speeds up the pruning at depth $d$.

---

## 1.6 Evaluation Functions & Cutting Off Search
Because we cannot search to terminal states in complex games, we must **cut off the search** early and apply a heuristic **Evaluation Function**, $\text{EVAL}(s)$, which estimates the expected utility of a non-terminal state.

### Designing a Production Evaluation Function
A good $\text{EVAL}(s)$ must satisfy three criteria:
1.  **Ordering:** It must order terminal states in the exact same way as the true $\text{UTILITY}(s)$ function.
2.  **Speed:** It must be computationally cheap (in Chess engines, it runs millions of times per second).
3.  **Correlation:** For non-terminal states, it must strongly correlate with the actual probability of winning.

Typically, $\text{EVAL}(s)$ is structured as a **weighted linear function** of state features $f_i(s)$:

$$\text{EVAL}(s) = w_1 f_1(s) + w_2 f_2(s) + \dots + w_n f_n(s) = \sum_{i=1}^{n} w_i f_i(s)$$

*Example (Chess):*
*   $f_1(s)$ = Material advantage (Pawn=1, Knight/Bishop=3, Rook=5, Queen=9).
*   $f_2(s)$ = King safety / Pawn structure.
*   $f_3(s)$ = Piece mobility / Center control.

### Cutting Off Search: Replacing `TERMINAL-TEST`
We replace `TERMINAL-TEST(s)` with `CUTOFF-TEST(s, depth)`, which returns `true` when `depth >= max_depth` or when the time limit is reached.

### The Horizon Effect & Quiescence Search
Cutting off search at an arbitrary depth creates a dangerous bug called the **Horizon Effect**.
*   *Example:* If the search stops right after MAX captures a pawn, $\text{EVAL}(s)$ thinks MAX is ahead. It doesn't see that on the very next move, MIN recaptures MAX's Queen.
*   **Solution: Quiescence Search:** Only apply $\text{EVAL}(s)$ to **quiescent (quiet) positions**—positions where no major tactical swings (like captures or checks) are pending. If the position is volatile, extend the search locally until the dust settles.

---

# Part 2: Constraint Satisfaction Problems (CSPs)

## 2.1 Defining Constraint Satisfaction Problems
Unlike standard search problems where a state is a "black box" (an indivisible data structure), **CSPs use a factored representation**. A state is defined by a set of **variables**, each with a value from a **domain**, and the goal test is a set of **constraints**.

### Formal Definition
A CSP consists of three components: $\langle X, D, C \rangle$
1.  **$X$ (Variables):** A set of variables $\{X_1, X_2, \dots, X_n\}$.
2.  **$D$ (Domains):** A set of domains $\{D_1, D_2, \dots, D_n\}$, one for each variable. Each domain $D_i$ consists of allowable values $\{v_1, \dots, v_k\}$ for variable $X_i$.
3.  **$C$ (Constraints):** A set of constraints that specify allowable combinations of values. Each constraint $C_j$ consists of a pair $\langle \text{scope}, \text{rel} \rangle$:
    *   **Scope:** Tuple of variables participating in the constraint.
    *   **Rel:** Relation defining the allowed values (e.g., $X_1 \neq X_2$, or $X_1 + X_2 = 10$).

### Types of States & Solutions
*   **Consistent (Legal) Assignment:** An assignment that does not violate any constraints.
*   **Complete Assignment:** Every variable is assigned a value.
*   **Solution:** A *consistent* and *complete* assignment.

### Types of Constraints
1.  **Unary Constraints:** Restrict the value of a single variable (e.g., $\text{SA} \neq \text{Green}$).
2.  **Binary Constraints:** Relate two variables (e.g., $\text{SA} \neq \text{WA}$). Can be represented as a **Constraint Graph**.
3.  **Global (Higher-Order) Constraints:** Involve an arbitrary number of variables (e.g., $\text{Alldiff}(X_1, X_2, \dots, X_n)$ in Sudoku).

---

## 2.2 Example Problem: Map Coloring (Australia)
**Problem Statement:** Color each region of the map of Australia either Red, Green, or Blue in such a way that no neighboring regions have the same color.

### CSP Formulation
*   **Variables ($X$):** $\{WA, NT, Q, NSW, V, SA, T\}$  
    *(Western Australia, Northern Territory, Queensland, New South Wales, Victoria, South Australia, Tasmania)*
*   **Domains ($D$):** For every $X_i \in X$, $D_i = \{\text{Red}, \text{Green}, \text{Blue}\}$
*   **Constraints ($C$):** Adjacent regions must have different colors:
    $$C = \{ SA \neq WA, \; SA \neq NT, \; SA \neq Q, \; SA \neq NSW, \; SA \neq V, \; WA \neq NT, \; NT \neq Q, \; Q \neq NSW, \; NSW \neq V \}$$

### Constraint Graph Representation
*   **Nodes:** Variables ($WA, NT, Q, \dots$).
*   **Edges:** Binary constraints connecting adjacent regions.
*   *Note:* $T$ (Tasmania) is an isolated node with no edges; it can be assigned any color independently.

---

## 2.3 Solving CSPs (Production Techniques)
If solved with naive DFS, a CSP with $n$ variables and domain size $d$ has a branching factor of $n \cdot d$ at the root, yielding $n! \cdot d^n$ leaves. Because variable assignment is **commutative** (assigning $WA=\text{Red}$ then $NT=\text{Green}$ is identical to the reverse), we use **Backtracking Search**.

### 1. Backtracking Search
Chooses values for one variable at a time and backtracks immediately when a variable has no legal values left to assign.

### 2. Variable & Value Ordering Heuristics
*   **MRV (Minimum Remaining Values / Fail-First Heuristic):** Choose the variable with the **fewest legal values** left in its domain. (If a variable has 0 values left, fail immediately).
*   **Degree Heuristic (Tie-Breaker):** Choose the variable involved in the **largest number of constraints** on other unassigned variables. (In Australia, $SA$ has degree 5).
*   **LCV (Least Constraining Value):** Once a variable is chosen, choose the **value** that rules out the fewest choices for neighboring variables.

### 3. Inference / Constraint Propagation
*   **Forward Checking:** Whenever a variable $X$ is assigned, look at every unassigned variable $Y$ connected to $X$ by a constraint, and delete from $Y$'s domain any value inconsistent with $X$.
*   **Arc Consistency (AC-3 Algorithm):** Ensures that for every variable $X_i$ and every value in $D_i$, there is *some* consistent value in $D_j$ for every neighbor $X_j$. It catches failures much earlier than forward checking.

---

## 2.4 Real-World Production Applications of CSPs
In industry, CSP solvers (like **Google OR-Tools**, **Z3**, or **Choco Solver**) are used for:
*   **Scheduling & Timetabling:** Airline crew rostering, university exam timetables, manufacturing job-shop scheduling.
*   **Resource Allocation:** Cloud VM placement across physical servers respecting anti-affinity and hardware constraints.
*   **Circuit Design & Verification:** Hardware layout and formal verification of microchips.