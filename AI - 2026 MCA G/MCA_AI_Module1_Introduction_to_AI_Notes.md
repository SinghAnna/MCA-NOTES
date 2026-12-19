# 🤖 MCA – Artificial Intelligence
## Module 1: Introduction to AI (9 Hours)

> **Syllabus:** Introduction to AI: Definition, History of AI, AI Problems – Task Domains of AI; The Underlying Assumption – Physical Symbol System Hypothesis; AI Technique – Knowledge Properties, Knowledge Representation Problems; Problem Spaces: Steps in Building a System; Production Systems; Control Strategies – Requirements of a Good Control Strategy; Problem Characteristics; Production System Characteristics – Categories of Production Systems.
>
> **How to use these notes:** Read a section → attempt the *"Write in exam"* box without looking → check the *Exam Quick Answers* in Section 11. Runnable Python examples (tested) are included so you can see the concepts working.
>
> **Core reference:** *Artificial Intelligence* – Elaine Rich, Kevin Knight, Shivashankar Nair (this module follows Chapters 1 & 2 and part of Chapter 4). Supplement: *Artificial Intelligence: A Modern Approach* – Russell & Norvig.

---

## 📑 Table of Contents

1. [Introduction to AI – Definition](#1-introduction-to-ai--definition)
2. [History of AI](#2-history-of-ai)
3. [AI Problems – Task Domains of AI](#3-ai-problems--task-domains-of-ai)
4. [Underlying Assumption – Physical Symbol System Hypothesis](#4-the-underlying-assumption--physical-symbol-system-hypothesis)
5. [AI Technique – Knowledge Properties & KR Problems](#5-ai-technique)
6. [Problem Spaces & Steps in Building a System](#6-problem-spaces--steps-in-building-a-system)
7. [Production Systems](#7-production-systems)
8. [Control Strategies](#8-control-strategies)
9. [Problem Characteristics](#9-problem-characteristics)
10. [Production System Characteristics & Categories](#10-production-system-characteristics--categories)
11. [Exam Quick Answers (2 / 5 / 10 Marks)](#11-exam-quick-answers)
12. [Probable Questions](#12-probable-questions-with-hints)
13. [One-Page Cheat Sheet](#13-one-page-cheat-sheet)
14. [Common Mistakes & Mnemonics](#14-common-mistakes--mnemonics)
15. [9-Hour Study Plan](#15-9-hour-study-plan)

---

# 1. Introduction to AI – Definition

## 1.1 What is Intelligence?
The ability to **learn, reason, understand language, perceive, plan, and adapt** to new situations in order to achieve goals.

## 1.2 Definitions of AI

| Source | Definition |
|---|---|
| **John McCarthy** (coined the term, 1956) | "The science and engineering of making intelligent machines." |
| **Elaine Rich** | "The study of how to make computers do things at which, at the moment, people are better." |
| **Marvin Minsky** | The science of making machines do things that would require intelligence if done by men. |
| **Russell & Norvig** | The study of **agents that receive percepts from the environment and perform actions**. |

> 📝 **Rich's definition is the one used in this syllabus** – note that it is *time-dependent*: tasks that computers already do well (e.g., arithmetic) stop being called "AI".

## 1.3 Four Approaches to AI (Russell & Norvig)

|  | **Human-centred** | **Rational (ideal)** |
|---|---|---|
| **Thought / Reasoning** | **Thinking Humanly** – Cognitive modelling | **Thinking Rationally** – "Laws of thought", logic |
| **Behaviour** | **Acting Humanly** – Turing Test | **Acting Rationally** – Rational agent (most widely accepted today) |

### The Turing Test (1950)
- Proposed by **Alan Turing** in *"Computing Machinery and Intelligence"* (the **Imitation Game**).
- A human interrogator communicates via text with a human and a machine. If the interrogator **cannot reliably tell which is the machine**, the machine passes.
- **Capabilities needed:** Natural Language Processing • Knowledge Representation • Automated Reasoning • Machine Learning.
- **Total Turing Test** adds **Computer Vision** and **Robotics**.

```
 Interrogator ──text──▶ [ Human ]
      │
      └────────text──▶ [ Machine ]      Can the interrogator tell which is which?
```

**Criticism:** Searle's **Chinese Room Argument** (1980) – a system can manipulate symbols and give correct answers *without understanding* them.

## 1.4 Goals of AI
1. Create expert systems that exhibit intelligent behaviour, learn, demonstrate, explain and advise.
2. Implement **human intelligence in machines**.
3. Automate tasks that need perception, reasoning, learning and decision making.

## 1.5 Types of AI (by capability)

| Type | Description | Status |
|---|---|---|
| **Narrow / Weak AI (ANI)** | Does one task well (spam filter, chess, face unlock, chatbots) | ✅ Exists everywhere |
| **General / Strong AI (AGI)** | Human-level performance across any intellectual task | 🔬 Research goal, not achieved |
| **Super AI (ASI)** | Surpasses humans in all respects | 💭 Hypothetical |

## 1.6 Real-World Applications (production view)

| Domain | Application |
|---|---|
| Healthcare | Medical-image diagnosis, drug discovery, patient triage |
| Finance | Fraud detection, credit scoring, algorithmic trading |
| Transport | Self-driving, route optimisation (maps), traffic prediction |
| E-commerce | Recommendation engines, dynamic pricing, chatbots |
| Manufacturing | Predictive maintenance, quality inspection, robotics |
| Language | Translation, voice assistants, summarisation, code assistants |
| Security | Intrusion detection, biometric authentication |

---

# 2. History of AI

## 2.1 Timeline

| Year | Event |
|:--:|---|
| **1943** | McCulloch & Pitts propose the first **mathematical model of an artificial neuron** |
| **1950** | Alan Turing publishes *Computing Machinery and Intelligence* → **Turing Test** |
| **1952** | Arthur Samuel's **checkers program** that learns from experience |
| **1956** | **Dartmouth Conference** – John McCarthy coins **"Artificial Intelligence"** → *birth of AI as a field*. **Logic Theorist** (Newell, Simon, Shaw) |
| **1957** | **General Problem Solver (GPS)** – means–ends analysis; Rosenblatt's **Perceptron** (1957–58) |
| **1958** | McCarthy invents **LISP** |
| **1965–66** | **ELIZA** (Weizenbaum) – first chatbot; **DENDRAL** expert system |
| **1969** | Minsky & Papert's *Perceptrons* shows limits of single-layer networks → neural-net research slows |
| **1972** | **PROLOG** language; **MYCIN** (medical expert system, early 1970s) |
| **1974–80** | ⚠️ **First AI Winter** – over-promised results, funding cuts (Lighthill Report, 1973) |
| **1980s** | **Expert-systems boom** (XCON/R1 at DEC); Japan's Fifth Generation project (1982) |
| **1986** | **Backpropagation** popularised (Rumelhart, Hinton, Williams) |
| **1987–93** | ⚠️ **Second AI Winter** – expert systems were costly and brittle; LISP machine market collapse |
| **1997** | IBM **Deep Blue** defeats chess champion Garry Kasparov |
| **2011** | IBM **Watson** wins *Jeopardy!* |
| **2012** | **AlexNet** wins ImageNet → **deep learning revolution** |
| **2016** | DeepMind's **AlphaGo** defeats Lee Sedol (Go) |
| **2017** | **Transformer** architecture ("Attention Is All You Need") |
| **2020–now** | **Large Language Models & Generative AI** (GPT-3 in 2020, ChatGPT in Nov 2022, multimodal and agentic AI) |

## 2.2 Eras at a Glance

```
1943─1956   1956─1974        1974─1980   1980─1987     1987─1993   1993─2011     2011─now
Foundations  Golden Years    AI WINTER 1  Expert Sys.   AI WINTER 2  ML & Stats    Deep Learning
 (neurons,   (search,        (funding     (knowledge-   (brittle,    (data-driven, & Generative AI
  Turing)     logic, GPS,     cut)         based AI)     costly)      SVMs, Deep
              LISP, ELIZA)                                            Blue 1997)
```

## 2.3 Why did AI Winters happen?
- Over-hyped promises vs. actual capability
- **Combinatorial explosion** – toy problems did not scale to real ones
- Limited computing power and data
- Knowledge-engineering bottleneck (hand-coding rules was slow and brittle)

## 2.4 Symbolic AI vs Modern (Data-driven) AI

| Aspect | Symbolic / Classical AI (this module) | Statistical / Deep Learning AI |
|---|---|---|
| Knowledge | Hand-coded rules, logic, symbols | Learned from data |
| Reasoning | Search + inference | Pattern recognition |
| Explainability | High | Often low (black box) |
| Data need | Low | Very high |
| Examples | Expert systems, planners, theorem provers | Image recognition, LLMs |

> 💡 **Production reality:** modern systems are often **hybrids** – e.g., rule engines for compliance + ML models for prediction. That is why classical search and production systems are still relevant.

---

# 3. AI Problems – Task Domains of AI

Rich classifies AI tasks into **three groups**:

```
                         TASK DOMAINS OF AI
        ┌──────────────────────┬──────────────────────┬──────────────────────┐
        │  MUNDANE TASKS       │   FORMAL TASKS       │   EXPERT TASKS       │
        │  (everyday, easy     │   (well-defined,     │   (specialised       │
        │   for humans)        │    rule-based)       │    knowledge)        │
        └──────────────────────┴──────────────────────┴──────────────────────┘
```

| Category | Sub-areas | Examples |
|---|---|---|
| **1. Mundane (Ordinary) Tasks** | **Perception** – vision, speech | Face recognition, voice assistants |
| | **Natural language** – understanding, generation, translation | Chatbots, Google Translate |
| | **Commonsense reasoning** | "If you drop a glass, it breaks" |
| | **Robot control** | Navigation, grasping objects |
| **2. Formal Tasks** | **Games** | Chess, checkers, Go |
| | **Mathematics** | Geometry, logic, integral calculus, **theorem proving** |
| **3. Expert Tasks** | **Engineering** | Design, fault finding, manufacturing planning |
| | **Scientific analysis** | Chemical structure analysis |
| | **Medical diagnosis** | MYCIN-type systems |
| | **Financial analysis** | Credit risk, stock analysis |

## 3.1 Key Insight – Moravec's Paradox

> **Tasks that are easy for humans (perception, commonsense, walking) are hard for AI, while tasks that are hard for humans (chess, calculus) turned out relatively easy for computers.**

**Why?**
- *Mundane tasks* need **huge amounts of commonsense knowledge**, handling of ambiguity and noisy sensory data.
- *Formal tasks* have a **clear, small set of rules** and a precisely defined goal → good fit for search.
- *Expert tasks* need **deep but narrow** knowledge, which can be captured as rules.

**Historical order of progress:** Formal tasks first (early AI) → Expert tasks (1980s) → Mundane tasks (deep learning era, 2010s onwards).

---

# 4. The Underlying Assumption – Physical Symbol System Hypothesis

## 4.1 Statement
Proposed by **Allen Newell and Herbert Simon (1976)** in their Turing Award lecture *"Computer Science as Empirical Inquiry: Symbols and Search"*:

> **"A physical symbol system has the necessary and sufficient means for general intelligent action."**

## 4.2 Components of a Physical Symbol System (PSS)

| Component | Meaning | Example |
|---|---|---|
| **Symbols** | Physical patterns that denote things | `A`, `Marcus`, `ON(B,C)` |
| **Expressions (Symbol structures)** | Collections of symbols related in some way | `Man(Marcus)`, `(+ 2 3)` |
| **Processes** | Operations that **create, modify, copy and destroy** expressions | Inference rules, search procedures, assignments |

> "**Physical**" – symbols are real patterns in the physical world (voltages in a computer, neural activity in the brain), not abstract ideas only.

```
   PHYSICAL SYMBOL SYSTEM
   ┌──────────────────────────────────────────────────┐
   │  Symbols ──▶ Expressions ◀── Processes           │
   │  (tokens)    (structures)    (create/modify/     │
   │                               copy/destroy)      │
   └──────────────┬───────────────────────────────────┘
                  │ interacts with
              ┌───▼────┐
              │ WORLD  │  (perception → symbols; symbols → action)
              └────────┘
```

## 4.3 What "Necessary and Sufficient" Means

| Claim | Meaning | Consequence |
|---|---|---|
| **Sufficient** | Any PSS (e.g., a properly programmed computer) *can* exhibit intelligence | **Strong AI is possible** – machines can be intelligent |
| **Necessary** | Anything intelligent (including humans) *must be* a PSS | Human thinking is symbol manipulation → basis of **cognitive science** |

## 4.4 Why it is "the underlying assumption" of AI (Rich)
- It is a **hypothesis, not a theorem** – it can only be **confirmed or refuted by experiment** (building programs).
- Almost all classical AI research (logic, rules, semantic networks, search) is built on this assumption.
- Rich notes the evidence so far comes from AI programs, psychological experiments on humans, and neuroscience.

## 4.5 Companion: Heuristic Search Hypothesis
> *"The solutions to problems are represented as symbol structures. A physical symbol system exercises its intelligence in problem solving by **search** – that is, by generating and progressively modifying symbol structures until it produces a solution structure."*

## 4.6 Criticisms

| Critic / Idea | Objection |
|---|---|
| **John Searle – Chinese Room (1980)** | Symbol manipulation ≠ understanding (syntax is not semantics) |
| **Symbol Grounding Problem (Harnad, 1990)** | How do symbols get *meaning* tied to the real world? |
| **Connectionism / Neural networks** | Intelligence can emerge from sub-symbolic, distributed processing without explicit symbols |
| **Rodney Brooks (1991)** – *"Intelligence without representation"* | Intelligent behaviour can arise from embodied interaction with the world, not internal symbols |
| **Hubert Dreyfus** | Human expertise is largely intuitive, not rule-following |

> ✍️ **Write in exam:** Statement → three components (symbols, expressions, processes) → necessary & sufficient meaning → why it underlies AI → one or two criticisms.

---

# 5. AI Technique

## 5.1 The Core Idea
> **Intelligence requires knowledge. But knowledge has some unattractive properties – so we need techniques that cope with them.**

### 5.1.1 Properties of Knowledge (Rich)

| # | Property | Why it is a problem |
|:--:|---|---|
| 1 | **It is voluminous** | Huge amounts must be stored and managed |
| 2 | **It is hard to characterise accurately** | Exceptions, vagueness ("birds fly" – but penguins?) |
| 3 | **It is constantly changing** | Must be updated; yesterday's facts become wrong |
| 4 | **It differs from data** – it is **organised in a way that corresponds to the way it will be used** | Raw data alone is not usable; structure + access method matter |

### 5.1.2 Definition: AI Technique
> **An AI technique is a method that exploits knowledge that should be represented in such a way that:**

| # | Requirement of the representation |
|:--:|---|
| 1 | The knowledge **captures generalisations** – situations with common properties are grouped together instead of storing each separately |
| 2 | It can be **understood by the people who must provide it** (even if data comes from sensors, people must supply the knowledge) |
| 3 | It can be **easily modified** to correct errors and reflect changes in the world |
| 4 | It can be used in **many situations even if it is not totally accurate or complete** |
| 5 | It can be used to **help overcome its own sheer bulk** by **narrowing the range of possibilities** that must be considered |

### 5.1.3 Three Important AI Techniques (Rich)
1. **Search** – systematic exploration of alternatives when no direct method exists
2. **Use of Knowledge** – exploit the structure of the problem to cut down search
3. **Abstraction** – separate important features from unimportant details so that the latter do not overwhelm the process

## 5.2 Example: Tic-Tac-Toe – Three Programs (Rich)
Demonstrates why *knowledge + generalisation* beats brute force.

| | **Program 1 – Table look-up** | **Program 2 – Smarter representation** | **Program 3 – Look-ahead search** |
|---|---|---|---|
| **Board** | 9-element vector (0 = blank, 1 = X, 2 = O) | 9-element vector (2 = blank, 3 = X, 5 = O) | Same, plus **Magic square** idea |
| **Method** | Treat the vector as a **base-3 number** → index into a **move table of 3⁹ = 19,683** entries | Functions `Make2`, `Go`, `Posswin` use **product of a line**: 18 = (3×3×2) ⇒ X can win; 50 = (5×5×2) ⇒ O can win | Generate possible moves, evaluate boards, **look ahead** (minimax-style) |
| **Space** | ❌ Very large | ✅ Small | ✅ Small |
| **Time** | ✅ Very fast | ✅ Fast | ❌ Slower |
| **Knowledge to build** | Must hand-fill the whole table (error-prone) | Needs strategy knowledge | Little domain knowledge |
| **Flexible?** | ❌ No generalisation | ❌ Strategy fixed | ✅ **Can be extended to other games** |
| **Verdict** | Not an AI technique | Better, but rigid | **Uses search → AI technique** |

**Lesson:** moving from Program 1 → 3 shows increasing **generality, extensibility and use of search**.

## 5.3 Criteria for Success & Level of Model (Rich)
- **Level of the model:** Do we want to *model human performance* (cognitive science) or just **perform the task by any means** (engineering)?
- **Criteria for success:** How will we know we succeeded? → **Turing Test** or task-specific benchmarks.

## 5.4 Knowledge Representation (KR) Problems

### 5.4.1 The Questions any KR scheme must answer (Rich)

| # | Question | Explanation / Example |
|:--:|---|---|
| 1 | **Are any attributes of objects so basic that they occur in almost every problem domain?** | Yes – **`instance`** (object ∈ class) and **`isa`** (class ⊂ class) → enable **inheritance** |
| 2 | **Are there any important relationships among attributes?** | Inverse (`team` ↔ `team-members`), existence in an `isa` hierarchy, techniques for reasoning about values, single-valued attributes |
| 3 | **At what level should knowledge be represented?** (**Granularity**) | Low-level primitives (e.g., *"John spotted Sue"* → `spotted(John, Sue)` or `see(John,Sue)`?) – too low-level wastes effort, too high-level loses detail |
| 4 | **How should sets of objects be represented?** | Some properties belong to the **set** (e.g., "Number of members"), others to **each member** |
| 5 | **Given a large amount of knowledge, how can we select the right structure when needed?** | Matching, indexing, **frames/scripts** – retrieving relevant knowledge efficiently |

### 5.4.2 Inheritance example (`instance` and `isa`)

```
Person ◀──isa── Adult-Male ◀──isa── Baseball-Player ◀──instance── Pee-Wee-Reese
 handed: Right           height: 6-1
                          bats: (equal to handed)
```
`Pee-Wee-Reese` **inherits** `height = 6-1` from `Baseball-Player` and `handed = Right` from `Person`.

### 5.4.3 Properties of a Good KR System (4 adequacies)

| Property | Meaning |
|---|---|
| **Representational Adequacy** | Can represent *all kinds* of knowledge needed in the domain |
| **Inferential Adequacy** | Can manipulate structures to derive **new knowledge** |
| **Inferential Efficiency** | Can **direct the inference** mechanism into the most productive directions (e.g., with heuristics) |
| **Acquisitional Efficiency** | Can **acquire new knowledge easily** (ideally automatically) |

> ✍️ **Write in exam:** 4 properties of knowledge → definition of AI technique (5 points) → tic-tac-toe comparison table → the five KR questions.

---

# 6. Problem Spaces & Steps in Building a System

## 6.1 Defining a Problem as a State Space Search

A **problem space** consists of:

| Element | Meaning |
|---|---|
| **State** | A representation of the situation at one moment |
| **State space** | The set of **all possible states** reachable from the initial state |
| **Initial state(s)** | Where the search starts |
| **Operators / Rules** | Actions that move from one state to another |
| **Goal state(s)** | The desired situation (or a **goal test**) |
| **Path cost** | Numerical cost of a sequence of operators (optional) |
| **Solution** | A **path** from an initial state to a goal state |

## 6.2 Steps in Building a Program to Solve a Problem (Rich)

| Step | Task | Explanation |
|:--:|---|---|
| **1** | **Define the problem precisely** | Specify **initial situations** and **final (goal) situations** that are acceptable solutions |
| **2** | **Analyse the problem** | Identify the **features** that strongly influence the choice of technique (see Section 9 – Problem Characteristics) |
| **3** | **Isolate and represent the task knowledge** | Capture the knowledge necessary to solve it (rules, facts, constraints) |
| **4** | **Choose the best problem-solving technique(s)** and apply to the particular problem | Select search strategy / heuristics / representation |

```
 Problem ─▶ [1 Define: initial & goal states] ─▶ [2 Analyse features]
         ─▶ [3 Represent knowledge]           ─▶ [4 Select technique] ─▶ Solution
```

## 6.3 Example 1 – Chess as State-Space Search

- **Initial state:** standard starting board (8×8 array of pieces).
- **Goal states:** any position where the opponent has **no legal move and is in check** (checkmate).
- **Rules:** *legal moves*, written **as generally as possible** rather than listing every board:

```
IF  White pawn at Square(file e, rank 2)
AND Square(file e, rank 3) is empty
AND Square(file e, rank 4) is empty
THEN move pawn from Square(e,2) to Square(e,4)
```
- Writing a rule for each of the ≈ **10¹²⁰** possible game paths is impossible → **use general rules with pattern matching**.

## 6.4 Example 2 – Water Jug Problem

**Problem:** You have a **4-litre jug (X)** and a **3-litre jug (Y)**, no measuring marks, and a pump. How do you get **exactly 2 litres in the 4-litre jug**?

- **State:** `(x, y)` where `x ∈ {0..4}`, `y ∈ {0..3}`
- **Initial state:** `(0, 0)` **Goal:** `(2, n)` for any `n`

### Production Rules

| # | Rule | Condition → Action | Description |
|:--:|---|---|---|
| 1 | `(x, y) if x < 4 → (4, y)` | X not full | Fill X from pump |
| 2 | `(x, y) if y < 3 → (x, 3)` | Y not full | Fill Y from pump |
| 3 | `(x, y) if x > 0 → (0, y)` | X not empty | Empty X on ground |
| 4 | `(x, y) if y > 0 → (x, 0)` | Y not empty | Empty Y on ground |
| 5 | `(x, y) if x + y ≥ 4 and y > 0 → (4, y − (4 − x))` | | Pour Y → X until X full |
| 6 | `(x, y) if x + y ≥ 3 and x > 0 → (x − (3 − y), 3)` | | Pour X → Y until Y full |
| 7 | `(x, y) if x + y ≤ 4 and y > 0 → (x + y, 0)` | | Pour **all** of Y into X |
| 8 | `(x, y) if x + y ≤ 3 and x > 0 → (0, x + y)` | | Pour **all** of X into Y |

### Solution Path 1 (classic)

| Step | Rule applied | State `(x, y)` |
|:--:|:--:|:--:|
| 0 | Initial | (0, 0) |
| 1 | Rule 2 (fill Y) | (0, 3) |
| 2 | Rule 7 (pour Y → X all) | (3, 0) |
| 3 | Rule 2 (fill Y) | (3, 3) |
| 4 | Rule 5 (pour Y → X till full) | (4, 2) |
| 5 | Rule 3 (empty X) | (0, 2) |
| 6 | Rule 7 (pour Y → X all) | **(2, 0)** ✅ |

### State-space tree (partial)

```
                         (0,0)
                    ┌──────┴──────┐
                 (4,0)           (0,3)
              ┌────┴────┐      ┌───┴────┐
          (4,3)       (1,3)  (4,3)     (3,0)
                        │                 │
                      (1,0)            (3,3)
                        │                 │
                      (0,1)            (4,2) ──▶ (0,2) ──▶ (2,0) ✅
                        │
                      (4,1) ──▶ (2,3) ✅
```

### 🐍 Python – Solve it with BFS (tested)

```python
from collections import deque

def successors(state, cx, cy):
    """Production rules for the water jug problem: (rule name, new state)."""
    x, y = state
    yield "Fill X (4L)", (cx, y)
    yield "Fill Y (3L)", (x, cy)
    yield "Empty X", (0, y)
    yield "Empty Y", (x, 0)
    t = min(x, cy - y)
    yield "Pour X -> Y", (x - t, y + t)
    t = min(y, cx - x)
    yield "Pour Y -> X", (x + t, y - t)

def bfs(cx=4, cy=3, goal_x=2):
    start = (0, 0)
    frontier = deque([(start, [("Start", start)])])
    visited = {start}                       # graph search: avoid repeated states
    expanded = 0
    while frontier:
        state, path = frontier.popleft()    # FIFO queue => Breadth-First
        expanded += 1
        if state[0] == goal_x:              # goal test
            return path, expanded
        for rule, nxt in successors(state, cx, cy):
            if nxt not in visited:
                visited.add(nxt)
                frontier.append((nxt, path + [(rule, nxt)]))
    return None, expanded

if __name__ == "__main__":
    path, expanded = bfs()
    for step, (rule, state) in enumerate(path):
        print(f"{step}. {rule:<14} -> {state}")
    print("Steps:", len(path) - 1, "| States expanded:", expanded)
```

**Output**
```
0. Start          -> (0, 0)
1. Fill X (4L)    -> (4, 0)
2. Pour X -> Y    -> (1, 3)
3. Empty Y        -> (1, 0)
4. Pour X -> Y    -> (0, 1)
5. Fill X (4L)    -> (4, 1)
6. Pour X -> Y    -> (2, 3)
Steps: 6 | States expanded: 13
```
> BFS guarantees a **shortest** solution (6 steps). Both paths above are valid; the textbook path ends at (2, 0).

## 6.5 Other Classic Problem Spaces

| Problem | State | Operators | Goal |
|---|---|---|---|
| **8-Puzzle** | 3×3 board arrangement | Slide blank up / down / left / right | Tiles in order 1..8 |
| **Missionaries & Cannibals** | (M left, C left, boat side) | Move 1 or 2 people across | All on right bank; cannibals never outnumber missionaries |
| **Travelling Salesman** | Partial tour | Add next city | Visit all cities, return, minimum cost |
| **Route finding** | Current city | Drive to adjacent city | Destination city |

---

# 7. Production Systems

## 7.1 Definition
A **production system** is a model of computation made of a set of **IF–THEN rules (productions)**, a **database of facts (working memory)**, and a **control strategy** that decides which rule to apply next. It is the standard way to describe and solve search problems and is the basis of **expert systems**.

> "A production system consists of: (1) a set of rules, (2) one or more knowledge bases/databases, (3) a control strategy, (4) a rule applier." – Rich

## 7.2 Components

| Component | Role |
|---|---|
| **1. Set of production rules** (Rule base / Long-term memory) | `LEFT SIDE (pattern / condition) → RIGHT SIDE (action)`; LHS decides **applicability**, RHS describes the **operation** |
| **2. Global database** (Working memory / Short-term memory) | Current facts/state of the problem; some part is permanent, some temporary (relevant only to the current problem) |
| **3. Control strategy** (Inference engine / Interpreter) | Specifies **order** in which rules are matched and **how conflicts are resolved** |
| **4. Rule applier** | Executes the chosen rule's RHS (updates the database) |

## 7.3 The Recognise–Act Cycle

```mermaid
flowchart LR
    WM["Working Memory (facts / current state)"] --> M["1. MATCH rules whose LHS is satisfied"]
    RB["Rule Base (IF-THEN rules)"] --> M
    M --> CS["Conflict Set (all applicable rules)"]
    CS --> CR["2. CONFLICT RESOLUTION (control strategy picks ONE rule)"]
    CR --> ACT["3. ACT: apply RHS, update memory"]
    ACT --> WM
    ACT --> STOP{"Goal reached or no rule applies?"}
    STOP -- Yes --> END["HALT"]
```

**Pseudo-algorithm**
```
Algorithm PRODUCTION_SYSTEM
1. DATA  = initial global database
2. Until DATA satisfies the termination (goal) condition:
   a. Match: find all rules whose LHS is satisfied by DATA   (conflict set)
   b. If none → stop (failure)
   c. Conflict resolution: choose ONE rule from the set
   d. Apply the chosen rule's RHS → update DATA
```

## 7.4 Conflict Resolution Strategies

| Strategy | Choose the rule that… |
|---|---|
| **Rule order / first match** | appears first in the list |
| **Specificity** | has the **most specific** (most conditions) LHS |
| **Recency** | matches the **most recently added** facts |
| **Priority / salience** | has the highest assigned priority |
| **Refraction** | has not already fired on the same facts (avoids infinite loops) |
| **Random** | picked randomly (not systematic!) |

## 7.5 Advantages & Disadvantages

| ✅ Advantages | ❌ Disadvantages |
|---|---|
| **Separation of knowledge and control** – change rules without rewriting the engine | **Inefficient** for large rule sets (matching every cycle) |
| **Modularity** – each rule is independent | Rule **interactions** are hard to predict/debug |
| **Uniformity** – same IF–THEN format | No learning ability by default |
| **Natural** expression of expert knowledge | Knowledge-acquisition bottleneck |
| Easy to **explain** reasoning (show fired rules) | Conflicts and loops need careful design |

## 7.6 🐍 Python – A Mini Production System Engine (tested)

Forward-chaining engine with **match → conflict resolution → act**, rule-order priority and **refraction**. (Toy example – car won't start.)

```python
class Rule:
    def __init__(self, name, conditions, add, remove=()):
        self.name = name
        self.conditions = frozenset(conditions)   # LEFT side (pattern)
        self.add = frozenset(add)                 # RIGHT side (action)
        self.remove = frozenset(remove)

def run(rules, facts, max_cycles=100):
    facts = set(facts)
    fired = set()                                  # refraction: fire each rule once
    for cycle in range(1, max_cycles + 1):
        # 1. MATCH
        conflict_set = [r for r in rules
                        if r.conditions <= facts and r.name not in fired]
        if not conflict_set:                       # no rule applicable -> halt
            print(f"Cycle {cycle}: no applicable rule. HALT.")
            break
        # 2. CONFLICT RESOLUTION (first-match / rule-order priority)
        rule = conflict_set[0]
        # 3. ACT
        facts = (facts - rule.remove) | rule.add
        fired.add(rule.name)
        print(f"Cycle {cycle}: conflict set={[r.name for r in conflict_set]} "
              f"-> fire {rule.name}")
    return facts

rules = [
    Rule("R1", {"engine_cranks", "no_start"}, {"suspect_fuel_or_spark"}),
    Rule("R2", {"suspect_fuel_or_spark", "fuel_gauge_empty"}, {"diagnosis_out_of_fuel"}),
    Rule("R3", {"suspect_fuel_or_spark"}, {"check_spark_plugs"}),
]
final = run(rules, {"engine_cranks", "no_start", "fuel_gauge_empty"})
print("Final facts:", sorted(final))
```

**Output**
```
Cycle 1: conflict set=['R1'] -> fire R1
Cycle 2: conflict set=['R2', 'R3'] -> fire R2
Cycle 3: conflict set=['R3'] -> fire R3
Cycle 4: no applicable rule. HALT.
Final facts: ['check_spark_plugs', 'diagnosis_out_of_fuel', 'engine_cranks', 'fuel_gauge_empty', 'no_start', 'suspect_fuel_or_spark']
```
Note **Cycle 2**: two rules were applicable (conflict set) and the strategy picked `R2` by rule order.

## 7.7 Where Production Systems Are Used Today (production view)
- **Business rule engines** (e.g., Drools) – loan approval, insurance pricing, compliance checks
- **Expert-system shells** (CLIPS, Jess)
- **Cognitive architectures** (SOAR, ACT-R)
- **Game AI / NPC behaviour**, **fraud-detection rules**, **alert/monitoring rules**
- Efficiency in real engines comes from the **Rete algorithm** (caches partial matches instead of re-matching all rules every cycle).

---

# 8. Control Strategies

## 8.1 What is a Control Strategy?
The part of a production system that decides **which applicable rule to apply next** (the order of rule application). It determines **how the search proceeds**.

## 8.2 Requirements of a Good Control Strategy

| # | Requirement | Explanation | Example |
|:--:|---|---|---|
| **1** | **It must cause motion** | Every cycle must change the state and move toward the goal. A strategy that keeps applying a rule that returns to the same state will never reach the solution | Water jug: always choosing "Fill X" (rule 1) **never moves** after X is full ❌ |
| **2** | **It must be systematic** | Explore the space in an **orderly way** so that **no state is repeated unnecessarily** and **all possibilities are eventually covered**. Random choice may *move*, but may revisit states many times (uses more steps than needed and may not terminate) | Random rule selection in water jug may loop; **BFS / DFS** with a visited list is systematic ✅ |

> 📝 Together: *A good strategy should **make progress** and **cover the space without repetition** (completeness, no cycles).* Extra desirable properties: **efficiency** (use heuristics), **optimality**, and **low memory use**.

## 8.3 Two Classic Systematic Strategies

### 8.3.1 Breadth-First Search (BFS)
Expand all nodes at one depth level before going deeper. Uses a **queue (FIFO)**.

```
Algorithm BFS
1. Create NODE-LIST (queue) and put the initial state in it.
2. Until a goal state is found or NODE-LIST is empty:
   a. Remove the first element E from NODE-LIST. If empty → quit.
   b. For each way each rule can match the state in E:
        i.  Apply the rule to generate a new state.
        ii. If the new state is a goal → quit and return it.
        iii.Otherwise add the new state to the END of NODE-LIST.
```

### 8.3.2 Depth-First Search (DFS)
Go as deep as possible along one path, then **backtrack**. Uses a **stack (LIFO)** or recursion.

```
Algorithm DFS
1. If the initial state is a goal state → quit and return success.
2. Otherwise do the following until success or failure is signalled:
   a. Generate a successor E of the initial state. If no more successors → signal failure.
   b. Call DFS with E as the initial state.
   c. If success is returned → signal success. Otherwise continue the loop.
```

### 8.3.3 BFS vs DFS

| Parameter | **BFS** | **DFS** |
|---|---|---|
| Data structure | Queue (FIFO) | Stack (LIFO) / recursion |
| Finds shortest path? | ✅ **Yes** (unit step costs) | ❌ Not guaranteed |
| Memory | ❌ Large – O(b^d) | ✅ Small – O(b·m) |
| Complete? | ✅ Yes (finite b) | ❌ Can loop in infinite/cyclic spaces without visited list |
| Good when | Solution is shallow; shortest path needed | Many solutions deep in tree; memory limited |
| Weakness | Memory explosion | May wander down a long wrong path |

*(b = branching factor, d = depth of shallowest goal, m = maximum depth)*

## 8.4 Travelling Salesman Problem – Why Control Strategy Matters

> A salesman must visit each of **N cities once** and return home with **minimum total distance**.

| Approach | Idea | Cost |
|---|---|---|
| **Exhaustive (British Museum) search** | Generate **all (N−1)!** tours, pick shortest | N = 10 → **362,880** tours; N = 25 → astronomically large |
| **Branch and Bound** | Stop extending a path as soon as its cost exceeds the best complete tour found so far | Still exponential worst-case, much better in practice |
| **Nearest-neighbour heuristic** | At each step go to the **closest unvisited city** | **O(N²)**, fast, but **not guaranteed optimal** |

**Combinatorial explosion** → we need **heuristics**.

> **Heuristic:** a technique that improves the efficiency of a search process, **possibly by sacrificing claims of completeness/optimality**. It is a "rule of thumb" that guides the control strategy.

## 8.5 Issues in the Design of Search Programs (Rich)

| Issue | Choice |
|---|---|
| **Direction of search** | **Forward** (from initial state to goal) vs **Backward** (from goal to initial state) |
| **Rule selection** | How to match rules to states efficiently (indexing, hashing) |
| **Graph vs tree** | **Tree** – may re-expand same state; **Graph** – keep visited list to avoid repeating work |
| **Heuristic function** | An estimate of how close a state is to the goal |

| Forward reasoning is better when… | Backward reasoning is better when… |
|---|---|
| Many possible goal states but one start state | Many start states but one clear goal |
| Branching factor is lower going forward | Branching factor is lower going backward |
| Example: chess opening → mid-game | Example: theorem proving, diagnosis |

---

# 9. Problem Characteristics

To choose the **best technique** (Step 2 in Section 6.2), analyse the problem along these **seven dimensions** (Rich):

| # | Question | If YES | If NO |
|:--:|---|---|---|
| 1 | **Is the problem decomposable?** | Divide-and-conquer into independent sub-problems | Must be solved as a whole (or with interaction handling) |
| 2 | **Can solution steps be ignored or undone?** | Ignorable / Recoverable → simple control | **Irrecoverable** → need planning, careful decisions |
| 3 | **Is the universe predictable?** | **Certain outcome** → plan offline | **Uncertain outcome** → must revise plan; use probabilities |
| 4 | **Is a good solution absolute or relative?** | *Any-path* problem → find any solution | *Best-path* problem → must compare all/optimal |
| 5 | **Is the solution a state or a path?** | Answer is a **state** (final interpretation) | Answer is a **path** (sequence of operators) |
| 6 | **What is the role of knowledge?** | Knowledge only to **constrain search** (chess) | Knowledge needed even to **recognise a solution** (newspaper scanning) |
| 7 | **Does the task require interaction with a person?** | **Conversational** – interact to get more info | **Solitary** – input → output, no interaction |

## 9.1 Is the Problem Decomposable?

**Decomposable example – Symbolic integration:**
∫ (x² + 3x + sin²x · cos²x) dx  splits into **three independent sub-integrals**:
∫x² dx + ∫3x dx + ∫sin²x cos²x dx → solve separately and combine.

**Non-decomposable example – Blocks World** with goal `ON(B,C) ∧ ON(A,B)`:
Solving the two sub-goals independently **interferes** (stacking one can undo the other) → they **cannot be solved in isolation**; needs planning with interaction handling.

```
 Decomposable:                      Not decomposable:
      Problem                              Problem
     /   |   \                               │  (sub-goals interact)
   P1   P2   P3  (independent)         solve as a whole
```

## 9.2 Can Solution Steps Be Ignored or Undone? → 3 Problem Classes

| Class | Meaning | Example | Control structure needed |
|---|---|---|---|
| **Ignorable** | Steps that proved useless can simply be **ignored** | **Theorem proving** – a lemma that did not help can just be left | **Simple control**, never needs to backtrack |
| **Recoverable** | Mistakes can be **undone** | **8-puzzle** – slide the tile back | **Backtracking** (a stack to remember moves) |
| **Irrecoverable** | Steps **cannot be undone** | **Chess, card games, life decisions** | **Planning / careful look-ahead** – decide *before* moving; much more effort per step |

## 9.3 Is the Universe Predictable?

| | **Certain outcome** | **Uncertain outcome** |
|---|---|---|
| Example | 8-puzzle, water jug | **Bridge / poker** (hidden cards), controlling a robot arm (slippage) |
| Approach | **Plan** the full sequence offline; plan is guaranteed to work | Plan can only **maximise probability** of success; **revise the plan** as feedback arrives |
| Difficulty | Easier | Much harder |

## 9.4 Absolute or Relative Solution?

| | **Any-path problem** | **Best-path problem** |
|---|---|---|
| Goal | Find **any** solution | Find the **optimal** solution |
| Example | "Was Marcus alive in 2024?" (any derivation of a truth value suffices) | **Travelling Salesman** – shortest route |
| Effort | Often stops at first solution | Must explore all/many paths (or use admissible heuristics) |

## 9.5 Solution = State or Path?

| | **Solution is a state** | **Solution is a path** |
|---|---|---|
| Example | **Natural-language interpretation** – the final understood meaning (e.g., deciding what "*The bank president ate a dish of pasta salad with the fork*" means); the route to it doesn't matter | **Water jug** – the *sequence of fills/pours* is the answer; knowing the final state is not enough |

## 9.6 Role of Knowledge

| | **Little knowledge needed** | **A lot of knowledge needed** |
|---|---|---|
| Example | **Chess** – only the rules are needed; knowledge mainly **constrains search** | **Scanning newspapers** to decide the political leanings of the writers – needs vast background knowledge even to *recognise* a good answer |

## 9.7 Interaction with a Person

| **Solitary** | **Conversational** |
|---|---|
| Computer gets the problem, **returns the answer, no intermediate communication**, no need to explain reasoning | Computer **dialogues** with the user to obtain extra information or provide explanation (e.g., medical advisor, chatbots) |

## 9.8 Worked Example – Characterise the 8-Puzzle

| Characteristic | 8-Puzzle |
|---|---|
| Decomposable? | **No** (moving one tile affects others) |
| Steps undoable? | **Recoverable** (slide tile back) |
| Predictable? | **Yes** – certain outcome |
| Solution type | Usually **path** (sequence of moves); *best-path* if fewest moves required |
| Role of knowledge | Small – rules plus a heuristic (e.g., Manhattan distance) |
| Interaction | **Solitary** |
→ **Suitable technique:** state-space search with backtracking (BFS / A\*).

---

# 10. Production System Characteristics & Categories

## 10.1 Classification Based on Rule Effects

| Type | Definition |
|---|---|
| **Monotonic production system** | The application of a rule **never prevents** the later application of another rule that could have been applied **at the time the first rule was selected**. (Facts only get *added*; nothing already true becomes false.) |
| **Non-monotonic production system** | One in which the above is **not true** – applying a rule can **disable** other rules (facts can be deleted/changed). |
| **Partially commutative production system** | If a **set of rules transforms state x into state y**, then **any permutation of those rules** that is allowable (i.e., each rule's preconditions are satisfied when applied) **also transforms x into y**. |
| **Commutative production system** | A system that is **both monotonic and partially commutative**. |

> **Ignorable problems → monotonic, partially commutative systems.**
> **Recoverable problems → non-monotonic, partially commutative.**
> **Irrecoverable problems → non-partially-commutative (order matters).**

## 10.2 Four Categories of Production Systems (Rich)

|  | **Monotonic** | **Non-monotonic** |
|---|---|---|
| **Partially commutative** | **Theorem proving** | **Robot navigation** (e.g., 8-puzzle-type moves, recoverable) |
| **Not partially commutative** | **Chemical synthesis** | **Bridge / card games / chess** |

### Explanations

| Category | Why | Practical meaning |
|---|---|---|
| **Monotonic + Partially commutative** (Theorem proving) | Adding a proven fact never invalidates others; order of applying rules doesn't matter | **Easiest.** No backtracking needed; never need to **undo**; no need to record the order, never need to check if a rule application is "safe". **Commutative** ⇒ efficient implementations |
| **Non-monotonic + Partially commutative** (Robot navigation, 8-puzzle) | Moves can be undone, rules may disable each other, but any allowable order of a rule set reaches the same state | Good for **recoverable** problems; need to **backtrack** |
| **Monotonic + Not partially commutative** (Chemical synthesis) | Adding chemicals never removes the ability to add others (can't "un-add"), but **order of addition matters** (adding A before B ≠ B before A) | Must **keep the order** of rule application right; but facts are never retracted |
| **Non-monotonic + Not partially commutative** (Bridge, chess) | Moves change the state and **order matters**; steps cannot be undone | **Hardest.** Irrecoverable → needs **planning/look-ahead**; careful decision at each step |

## 10.3 Relationship with Problem Types

| Problem type | Suitable production system | Control |
|---|---|---|
| **Ignorable** | Monotonic, partially commutative (commutative) | Simple – no backtracking |
| **Recoverable** | Non-monotonic, partially commutative | **Backtracking** |
| **Irrecoverable** | Non-monotonic, not partially commutative | **Planning** (decide before acting) |

## 10.4 Quick Test: Is it Monotonic / Partially Commutative?

```
Monotonic?             → Does any rule DELETE or CHANGE an existing fact?
                          NO deletions → Monotonic     YES → Non-monotonic

Partially commutative? → Does the ORDER of applying the same set of rules change
                          the final state?
                          NO → Partially commutative   YES → Not partially commutative
```

> 💡 **Why it matters:** the category tells the programmer **how much bookkeeping the control strategy needs** – the more commutative the system, the simpler and faster it is to implement.

---

# 11. Exam Quick Answers

## 11.1 Two-Mark Answers

| Question | Answer |
|---|---|
| Define AI | The study of how to make computers do things at which, at the moment, people are better (Rich). / The science and engineering of making intelligent machines (McCarthy). |
| Who coined "AI" & when? | **John McCarthy, 1956**, Dartmouth Conference |
| State the PSS Hypothesis | A physical symbol system has the necessary and sufficient means for general intelligent action (Newell & Simon, 1976). |
| What is an AI technique? | A method that exploits knowledge represented so it captures generalisations, is understandable, easily modified, usable even if inexact, and helps narrow search. |
| Properties of knowledge? | Voluminous; hard to characterise accurately; constantly changing; differs from data by being organised according to its use. |
| What is a state space? | The set of all states reachable from the initial state by applying operators. |
| What is a production system? | A set of rules + a database + a control strategy + a rule applier. |
| Two requirements of a good control strategy? | It must **cause motion**; it must be **systematic**. |
| What is a heuristic? | A technique that improves search efficiency, possibly sacrificing completeness/optimality. |
| Define monotonic production system | Applying a rule never prevents later application of a rule that was applicable earlier. |
| Define commutative production system | One that is both monotonic and partially commutative. |
| Example of an irrecoverable problem | Chess |

## 11.2 Five-Mark Answer Outlines

**(a) Task domains of AI**
Three categories → Mundane (perception, NLP, commonsense, robotics) • Formal (games, maths, theorem proving) • Expert (engineering, scientific analysis, medical diagnosis, finance) → add **Moravec's paradox** line.

**(b) Steps in building a system**
Define problem (initial & goal states) → Analyse problem (features) → Isolate and represent task knowledge → Choose and apply best technique. Add the **water-jug** example.

**(c) Requirements of a good control strategy**
Cause motion + systematic → explain each with example (random rule selection vs BFS/DFS) → mention completeness and efficiency.

**(d) Production system characteristics**
Define monotonic, non-monotonic, partially commutative, commutative → 2×2 table with examples (theorem proving, robot navigation, chemical synthesis, bridge).

**(e) PSS Hypothesis**
Statement → three components → necessary & sufficient → criticisms (Chinese Room).

## 11.3 Ten-Mark Answer Skeletons

**1. Explain the history of AI** → Timeline table (1943 → now) + two AI winters + shift from symbolic to data-driven AI.

**2. Define the water jug problem as a state-space search; give production rules and a solution** → State representation, initial/goal, 8 rules table, solution table, state-space tree.

**3. Discuss the seven problem characteristics with examples** → Table of seven questions; each with an example (integration, theorem proving/8-puzzle/chess, bridge, Marcus/TSP, NL interpretation/water jug, chess/newspapers, solitary/conversational).

**4. Explain production systems and categories** → Definition, 4 components, recognise-act cycle, conflict resolution, characteristics, 2×2 category table, relation with problem types.

**5. Explain AI technique with tic-tac-toe** → Knowledge properties, definition & 5 requirements, three programs comparison.

---

# 12. Probable Questions (with hints)

| # | Question | Hint / Key points |
|:--:|---|---|
| 1 | Define AI. Explain the four approaches to AI. | Section 1.3 table + Turing test |
| 2 | Explain the history of AI with milestones. | Section 2.1 table; mention AI winters |
| 3 | Explain task domains of AI with examples. | Mundane / Formal / Expert + Moravec |
| 4 | Explain the Physical Symbol System Hypothesis. | Section 4 – statement, components, N&S, criticism |
| 5 | What are the properties of knowledge? What is an AI technique? | Section 5.1 |
| 6 | Describe the Knowledge Representation problems. | Five questions (Sec 5.4.1) + inheritance example |
| 7 | Explain the steps in building a system to solve a problem. | 4 steps; chess / water jug |
| 8 | Formulate the water jug / 8-puzzle / missionaries-cannibals problem. | State, initial, goal, rules, path |
| 9 | What is a production system? Explain its components & characteristics. | Section 7 + 10 |
| 10 | Requirements of a good control strategy with examples. | Cause motion + systematic |
| 11 | Compare BFS and DFS. | Table 8.3.3 |
| 12 | Explain TSP and why heuristics are needed. | Section 8.4 |
| 13 | Discuss problem characteristics. | Seven questions (Section 9) |
| 14 | Monotonic vs non-monotonic; commutative systems; give examples. | Section 10 table |
| 15 | Relationship between problem types and production systems. | Section 10.3 |
| 16 | Compare the three tic-tac-toe programs. | Section 5.2 |
| 17 | Difference between forward and backward reasoning. | Section 8.5 |

---

# 13. One-Page Cheat Sheet

```
AI DEFINITION   : Rich → "make computers do what people do better, for now"
4 APPROACHES    : Think Human | Act Human (Turing) | Think Rational | Act Rational (agent)
TASK DOMAINS    : MUNDANE (perception, NLP, commonsense, robotics)
                  FORMAL  (games, maths, theorem proving)
                  EXPERT  (engineering, science, medical, finance)
PSSH            : Newell & Simon 1976 → PSS = NECESSARY + SUFFICIENT for general intelligent action
                  Symbols → Expressions → Processes
KNOWLEDGE       : Voluminous • Hard to characterise • Changes constantly • Organised by use
AI TECHNIQUE    : Captures generalisations • Understandable • Modifiable • Usable if inexact • Narrows search
                  Search + Knowledge + Abstraction
KR QUESTIONS    : Basic attributes (instance/isa) • Attribute relationships • Granularity
                  Sets of objects • Access to relevant knowledge
BUILD SYSTEM    : 1 Define  2 Analyse  3 Represent knowledge  4 Choose technique
STATE SPACE     : states + operators + initial + goal + (cost)
PRODUCTION SYS  : Rules + Database + Control strategy + Rule applier
                  CYCLE: Match → Conflict resolution → Act
CONTROL STRATEGY: 1 Causes motion   2 Is systematic   (BFS = queue, DFS = stack)
PROBLEM CHARS   : Decomposable? • Ignore/undo? • Predictable? • Absolute/relative?
(7)               • State/path? • Role of knowledge? • Interaction?
PROBLEM CLASSES : Ignorable (theorem proving) | Recoverable (8-puzzle) | Irrecoverable (chess)
PS CATEGORIES   :                Monotonic          Non-monotonic
  Partially comm.              Theorem proving     Robot navigation
  Not part. comm.              Chemical synthesis  Bridge / Chess
  Commutative = Monotonic + Partially commutative
```

---

# 14. Common Mistakes & Mnemonics

## 14.1 Common Mistakes

| ❌ Mistake | ✅ Correct |
|---|---|
| Writing PSSH as only "sufficient" | It is **necessary AND sufficient** |
| Confusing *mundane* with *easy for computers* | Mundane = easy for **humans**, hard for AI |
| Saying BFS uses a stack | **BFS → queue; DFS → stack** |
| Mixing monotonic and commutative | **Commutative = monotonic AND partially commutative** |
| Listing "control strategy" requirements as speed & memory | The two core requirements are **cause motion** and **be systematic** |
| Writing only definitions without examples | Every property/category needs an **example** (marks!) |
| Treating chess as recoverable | Chess is **irrecoverable** |
| Forgetting to define state & goal in a formulation question | Always list **initial state, goal state, operators, cost** |
| Saying AI was invented in 1950 | **1956** (Dartmouth); 1950 is the **Turing Test** |

## 14.2 Mnemonics

- **Task domains:** **M-F-E** → *"Many Friends Excel"* → **M**undane, **F**ormal, **E**xpert
- **Build a system:** **D-A-R-C** → **D**efine, **A**nalyse, **R**epresent knowledge, **C**hoose technique
- **PSS parts:** **S-E-P** → **S**ymbols, **E**xpressions, **P**rocesses
- **Production system:** **R-D-C-A** → **R**ules, **D**atabase, **C**ontrol, **A**pplier
- **Problem classes (ascending difficulty):** **I-R-I** → **I**gnorable → **R**ecoverable → **I**rrecoverable
- **Control strategy:** **M-S** → **M**otion + **S**ystematic

---

# 15. 9-Hour Study Plan

| Hour | Topic | Activity |
|:--:|---|---|
| 1 | Definition, approaches, Turing test, AI types | Read Sec 1; write the 4-approaches table from memory |
| 2 | History & task domains | Memorise timeline milestones; Moravec's paradox |
| 3 | PSS Hypothesis | Write the 5-mark answer without notes |
| 4 | AI technique, knowledge properties, KR problems | Tic-tac-toe table; five KR questions |
| 5 | Problem spaces, steps, water jug | Solve the water jug by hand; run the Python BFS |
| 6 | Production systems | Draw the recognise–act cycle; run the mini engine |
| 7 | Control strategies, BFS/DFS, TSP | Trace BFS vs DFS on a small tree |
| 8 | Problem characteristics | Characterise 8-puzzle, chess, TSP, theorem proving |
| 9 | Production system categories + revision | 2×2 table from memory; attempt Section 12 questions |

---

## 📚 References

1. Elaine Rich, Kevin Knight, Shivashankar B. Nair – *Artificial Intelligence*, 3rd Ed., McGraw-Hill
2. Stuart Russell & Peter Norvig – *Artificial Intelligence: A Modern Approach*
3. Allen Newell & Herbert Simon – *Computer Science as Empirical Inquiry: Symbols and Search* (1976)
4. Alan Turing – *Computing Machinery and Intelligence* (1950)

---

> ⭐ **Tip for the exam:** examiners reward **definition + diagram/table + example**. For every concept in this module, make sure you can give all three in under two minutes.
