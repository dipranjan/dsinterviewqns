---
description: Core data structures, algorithmic patterns, and complexity tradeoffs for Data Science coding interviews.
---

# Data Structures & Algorithms

Even if your day job revolves around notebooks, SQL pipelines, and training models, coding rounds remain the standard gatekeeper in Data Science and Machine Learning interviews. Hiring teams want to know you can write clean, bug-free Python under a timer, reason about memory and runtime bottlenecks, and collaborate fluently with software and data engineers.

This guide serves as a crisp revision handbook covering the core data structures, traversal patterns, and algorithmic tradeoffs you are expected to wield comfortably in coding interviews.

---

## 1. Approaching Coding Interviews

Before typing a single line of code, follow a calm, predictable game plan. Interviewers care just as much about *how* you navigate ambiguity as whether your final function passes every test case:

1. **Paraphrase and clarify first:** Repeat the problem in your own words and nail down constraints. Are inputs sorted? Can numbers be negative or duplicated? What should happen on an empty list or `None`?
2. **Walk through a small example by hand:** Trace a 3- to 5-element input out loud so both you and the interviewer agree on the expected output before designing the algorithm.
3. **Pitch a brute-force baseline, then optimize:** State the obvious solution first, identify its bottleneck (e.g., nested loops doing repeated work), and explain which data structure or invariant removes that bottleneck.
4. **Narrate clean Python:** Write readable, PEP 8-friendly code with descriptive names rather than cryptic single-letter soup or hand-wavy pseudocode.
5. **Dry-run and verify edge cases:** Trace your finished code line by line on both the normal example and nasty edge cases (empty inputs, size-1 inputs, duplicates, negative values), then state the final time and space complexity.

---

## 2. Time & Space Complexity Quick Reference

Asymptotic analysis (Big $$O$$) describes how an algorithm's runtime or memory footprint grows as input size $$N$$ scales toward infinity—usually focusing on the **worst-case** upper bound.

| Big $$O$$ Class | Name | Intuition / Typical Example |
| :--- | :--- | :--- |
| $$O(1)$$ | Constant | Indexing into a Python `list` or looking up a key in a `dict` |
| $$O(\log N)$$ | Logarithmic | Binary search cutting the search space in half each step |
| $$O(N)$$ | Linear | Single pass over an array, linked list, or hash table |
| $$O(N \log N)$$ | Log-linear | Comparison sorting (`sorted()`, Mergesort, average Quicksort) |
| $$O(N^2)$$ | Quadratic | Nested loops checking every pair in an array |
| $$O(2^N)$$ | Exponential | Generating all subsets of an $$N$$-element set |
| $$O(N!)$$ | Factorial | Generating all permutations of $$N$$ distinct items |

### Example: Binary Search (Closest Match)

Because binary search discards half of the remaining candidates on every comparison, it runs in $$O(\log N)$$ time and $$O(1)$$ auxiliary space:

```python
def binary_search_closest(arr: list[int], target: int) -> int:
    """Return the index of target in sorted arr, or the closest value's index."""
    lo, hi = 0, len(arr) - 1
    best = 0

    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if abs(arr[mid] - target) < abs(arr[best] - target):
            best = mid

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1

    return best


assert binary_search_closest([1, 3, 7, 10, 14], 8) == 2
```

### Data Structure Complexity Cheat Sheet

| Data Structure | Avg Access | Avg Search | Avg Insert | Avg Delete | Worst Search / Insert | Space |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Array / Python `list`** | $$O(1)$$ | $$O(N)$$ | $$O(N)$$ *(end: $$O(1)$$ amort.)* | $$O(N)$$ | $$O(N)$$ / $$O(N)$$ | $$O(N)$$ |
| **Stack** | $$O(N)$$ | $$O(N)$$ | $$O(1)$$ | $$O(1)$$ | $$O(N)$$ / $$O(1)$$ | $$O(N)$$ |
| **Queue (`deque`)** | $$O(N)$$ | $$O(N)$$ | $$O(1)$$ | $$O(1)$$ | $$O(N)$$ / $$O(1)$$ | $$O(N)$$ |
| **Linked List** | $$O(N)$$ | $$O(N)$$ | $$O(1)$$ *(at known node)* | $$O(1)$$ *(at known node)* | $$O(N)$$ / $$O(1)$$ | $$O(N)$$ |
| **Hash Map (`dict`)** | N/A | $$O(1)$$ | $$O(1)$$ | $$O(1)$$ | $$O(N)$$ / $$O(N)$$ | $$O(N)$$ |
| **Binary Search Tree** | $$O(\log N)$$ | $$O(\log N)$$ | $$O(\log N)$$ | $$O(\log N)$$ | $$O(N)$$ / $$O(N)$$ *(skewed)* | $$O(N)$$ |
| **Binary Heap (`heapq`)** | Min/Max: $$O(1)$$ | $$O(N)$$ | $$O(\log N)$$ | $$O(\log N)$$ *(pop root)* | $$O(N)$$ / $$O(\log N)$$ | $$O(N)$$ |

---

## 3. Linked Lists

Unlike arrays, which sit in contiguous memory blocks, a **linked list** stores elements in separate node objects wired together by pointers:

* **Singly Linked List:** Each node holds a value and a `next` pointer (`head -> ... -> None`). Fast $$O(1)$$ insertion/deletion once you have a pointer to the predecessor, but $$O(N)$$ access by position.
* **Doubly Linked List:** Each node also carries a `prev` pointer (`None <- ... <-> ... -> None`). Uses slightly more memory per node, but lets you unlink a known node in $$O(1)$$ without walking from the head (essential for structures like LRU Caches).

### Two Interview Superpowers: Dummy Heads & Two Pointers

1. **The Dummy Head Trick:** Whenever a problem might delete or replace the very first node (`head`), create `dummy = ListNode(0, head)` before iterating and return `dummy.next` at the end. It wipes out 90% of `head is None` corner-case bugs.
2. **Slow & Fast Pointers:** Advancing `slow` by 1 step and `fast` by 2 steps lets you find the middle node, detect cycles in $$O(1)$$ space (Floyd's tortoise-and-hare algorithm), or maintain a fixed `k`-node gap without computing list length twice.

```python
class ListNode:
    def __init__(self, val: int = 0, next: "ListNode | None" = None):
        self.val = val
        self.next = next


class DoublyListNode:
    def __init__(
        self,
        val: int = 0,
        prev: "DoublyListNode | None" = None,
        next: "DoublyListNode | None" = None,
    ):
        self.val = val
        self.prev = prev
        self.next = next


def reverse_linked_list(head: ListNode | None) -> ListNode | None:
    """Reverse a singly linked list in-place in O(N) time and O(1) space."""
    prev = None
    curr = head
    while curr:
        nxt = curr.next      # Save the rest of the list before rewiring
        curr.next = prev     # Flip pointer backward
        prev = curr          # Advance prev
        curr = nxt           # Advance curr
    return prev


def has_cycle(head: ListNode | None) -> bool:
    """Detect a cycle in O(N) time and O(1) space via Floyd's two pointers."""
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```

---

## 4. Stacks & Queues

Both structures restrict where items enter and leave so pushes and pops stay $$O(1)$$:

* **Stack (LIFO — Last In, First Out):** Think of a stack of plates. Use a plain Python `list` with `.append()` and `.pop()`. Great for recursion simulation, backtracking, parsing expressions, and matching parentheses.
* **Queue (FIFO — First In, First Out):** Think of a coffee shop line. Always use `collections.deque` with `.append()` and `.popleft()`—never `list.pop(0)`, which shifts every remaining element and silently turns an $$O(N)$$ algorithm into $$O(N^2)$$.

### Classic Pattern 1: Balanced Brackets

```python
def is_balanced_brackets(s: str) -> bool:
    """Return True if all (), {}, and [] brackets are properly nested."""
    pairs = {")": "(", "}": "{", "]": "["}
    stack: list[str] = []

    for ch in s:
        if ch in "({[":
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False

    return not stack


assert is_balanced_brackets("({}((){}))") is True
assert is_balanced_brackets("{}(})") is False
```

### Classic Pattern 2: Monotonic Stack

A **monotonic stack** keeps stored elements (or their indices) strictly increasing or decreasing. Whenever a new element breaks that order, you pop elements off the stack—which immediately tells you their "next greater" or "next smaller" neighbor in $$O(N)$$ total time because every index is pushed once and popped at most once.

```python
def next_greater_elements(nums: list[int]) -> list[int]:
    """For each element, find the first larger element to its right (-1 if none)."""
    result = [-1] * len(nums)
    stack: list[int] = []  # Holds indices with decreasing values

    for idx, val in enumerate(nums):
        while stack and nums[stack[-1]] < val:
            prev_idx = stack.pop()
            result[prev_idx] = val
        stack.append(idx)

    return result


assert next_greater_elements([2, 1, 5, 3, 6]) == [5, 5, 6, 6, -1]
```

---

## 5. Hash Maps & Collisions

A **hash map** (`dict` in Python, `set` when you only store keys) passes each key through a hash function to compute a bucket index in an underlying array, delivering **$$O(1)$$ expected time** for lookups, insertions, and deletions.

* **Collisions:** Two distinct keys can occasionally hash to the same bucket. Hash tables resolve collisions via **separate chaining** (each bucket holds a small linked list/collection) or **open addressing** (probing for the next free slot—what CPython `dict` uses). Under a good hash function and controlled load factor, collisions are rare; under adversarial inputs, all keys could pile into one bucket and degrade operations to $$O(N)$$.
* **The Interview Tradeoff:** You trade $$O(N)$$ extra memory for $$O(1)$$ membership checks—most famously turning $$O(N^2)$$ pair-search loops into single-pass $$O(N)$$ algorithms. (Remember: keys must be *hashable/immutable*, like `int`, `str`, or `tuple`, not `list`.)

```python
def two_sum_exists(nums: list[int], target: int) -> bool:
    """Return True if any two numbers in nums sum to target in O(N) time."""
    seen: set[int] = set()
    for x in nums:
        if (target - x) in seen:
            return True
        seen.add(x)
    return False


assert two_sum_exists([3, 1, 4, 2, 6, 9], 11) is True
```

---

## 6. Binary Trees & Binary Search Trees

A **binary tree** consists of nodes with at most two children (`left` and `right`). Tree problems almost always boil down to choosing the right traversal order:

* **Pre-order (`Root -> Left -> Right`):** Process the node before its children (great for copying or serializing a tree).
* **In-order (`Left -> Root -> Right`):** Produces elements in **sorted order** on a Binary Search Tree.
* **Post-order (`Left -> Right -> Root`):** Gather child results before computing the parent's answer (height, diameter, subtree sums).
* **Level-order (BFS with `deque`):** Visit nodes layer by layer from top to bottom.

### Binary Search Trees (BSTs) & Balanced Height

A **Binary Search Tree** enforces the invariant that every value in a node's `left` subtree is smaller than the node, and every value in its `right` subtree is larger (duplicates follow a consistent convention).

* If the tree stays **height-balanced** (height $$H = O(\log N)$$), search, insertion, and deletion discard half the remaining tree per step and run in **$$O(\log N)$$** time.
* If items arrive already sorted into an unbalanced BST, the tree degenerates into a crooked linked list of height $$O(N)$$, and lookups slow to **$$O(N)$$**. That is why databases rely on self-balancing multi-way **B-trees** (where each node holds many keys and spans millions of rows in just 4 or 5 levels).

```python
from collections import deque


class TreeNode:
    def __init__(
        self,
        val: int = 0,
        left: "TreeNode | None" = None,
        right: "TreeNode | None" = None,
    ):
        self.val = val
        self.left = left
        self.right = right


def preorder(root: TreeNode | None) -> list[int]:
    return [] if root is None else [root.val] + preorder(root.left) + preorder(root.right)


def inorder(root: TreeNode | None) -> list[int]:
    return [] if root is None else inorder(root.left) + [root.val] + inorder(root.right)


def postorder(root: TreeNode | None) -> list[int]:
    return [] if root is None else postorder(root.left) + postorder(root.right) + [root.val]


def level_order(root: TreeNode | None) -> list[int]:
    if root is None:
        return []
    result: list[int] = []
    q = deque([root])
    while q:
        node = q.popleft()
        result.append(node.val)
        if node.left:
            q.append(node.left)
        if node.right:
            q.append(node.right)
    return result


class BST:
    def __init__(self, root_val: int | None = None):
        self.root = TreeNode(root_val) if root_val is not None else None

    def insert(self, val: int) -> None:
        if self.root is None:
            self.root = TreeNode(val)
            return
        curr = self.root
        while True:
            if val < curr.val:
                if curr.left is None:
                    curr.left = TreeNode(val)
                    return
                curr = curr.left
            else:
                if curr.right is None:
                    curr.right = TreeNode(val)
                    return
                curr = curr.right

    def search(self, val: int) -> bool:
        curr = self.root
        while curr is not None:
            if val == curr.val:
                return True
            curr = curr.left if val < curr.val else curr.right
        return False
```

---

## 7. Heaps & Priority Queues

A **binary heap** is a complete binary tree stored compactly inside a Python list that gives you instant access to the extreme element without paying $$O(N \log N)$$ to keep the whole collection sorted:

* **Min-Heap:** Every parent is $$\le$$ its children, so the smallest element sits at index `0`.
* **Max-Heap:** Every parent is $$\ge$$ its children, so the largest element sits at index `0`.
* **Operations:** Peeking at the root is $$O(1)$$; `heappush` and `heappop` restore the heap invariant ("bubble up" / "sift down") in $$O(\log N)$$; `heapq.heapify(arr)` builds a heap in-place in $$O(N)$$ linear time!

### Python's `heapq` Gotcha: Min-Heap Only

Python's built-in `heapq` module **only implements a min-heap**. Whenever you need a **max-heap**, negate numeric keys on the way in (`-x`) and negate them again on the way out (`-heapq.heappop(h)`).

Notice also a classic interview trick: to find the **$$k$$ largest** items in a stream of $$N$$ elements, keep a **min-heap of size $$k$$** (holding the $$k$$ biggest seen so far, with the weakest winner guarding the door at `heap[0]`). That uses only $$O(k)$$ memory and $$O(N \log k)$$ time.

```python
import heapq


def k_largest_with_heap(nums: list[int], k: int) -> list[int]:
    """Return the k largest elements in descending order in O(N log k) time."""
    if k <= 0:
        return []
    min_heap: list[int] = []
    for x in nums:
        if len(min_heap) < k:
            heapq.heappush(min_heap, x)
        elif x > min_heap[0]:
            heapq.heapreplace(min_heap, x)
    return sorted(min_heap, reverse=True)


assert k_largest_with_heap([13, 5, 2, 6, 10, 9, 7], 3) == [13, 10, 9]
```

---

## 8. Graphs: Representations & Traversals

A **graph** models entities (`V` vertices/nodes) and relationships (`E` edges), which may be directed or undirected, weighted or unweighted. In data science and engineering, graphs power social networks, PageRank, and DAG execution schedulers like Airflow and Spark.

### Adjacency Matrix vs. Adjacency List

| Tradeoff | Adjacency Matrix ($$V \times V$$ grid) | Adjacency List (`dict[node, list[neighbor]]`) |
| :--- | :--- | :--- |
| **Space** | $$O(V^2)$$ | $$O(V + E)$$ |
| **Check if edge `(u, v)` exists** | $$O(1)$$ | $$O(\deg(u))$$ (or $$O(1)$$ with `set`s) |
| **Iterate all neighbors of `u`** | $$O(V)$$ | $$O(\deg(u))$$ |
| **Best for** | Dense graphs, small fixed $$V$$ | Large sparse graphs (e.g., social networks) |

### BFS vs. DFS

Both traversals run in **$$O(V + E)$$** time on an adjacency list (never forget the `visited` set, or cycles will trap you in an infinite loop!):

* **Breadth-First Search (BFS — Queue):** Explores neighbors ring by ring. Always reaches a target along the **shortest path** (fewest edges) in an unweighted graph, at the cost of storing the frontier queue in memory.
* **Depth-First Search (DFS — Recursion / Stack):** Plunges down one branch until it hits a dead end before backtracking. Uses less memory on wide graphs and shines for **connected components, cycle detection, and topological sorting**.

```python
from collections import deque


def bfs_order(graph: dict[str, list[str]], start: str) -> list[str]:
    """Traverse graph level-by-level from start in O(V + E) time."""
    visited = {start}
    q = deque([start])
    order: list[str] = []

    while q:
        node = q.popleft()
        order.append(node)
        for nxt in graph.get(node, []):
            if nxt not in visited:
                visited.add(nxt)
                q.append(nxt)
    return order


def dfs_order(graph: dict[str, list[str]], start: str) -> list[str]:
    """Traverse graph depth-first from start in O(V + E) time."""
    visited: set[str] = set()
    order: list[str] = []

    def dfs(node: str) -> None:
        visited.add(node)
        order.append(node)
        for nxt in graph.get(node, []):
            if nxt not in visited:
                dfs(nxt)

    dfs(start)
    return order
```

---

## 9. Recursion, Greedy Algorithms & Dynamic Programming

### Recursion -> Memoization -> Bottom-Up DP

Every recursive function needs two pieces: a **base case** that stops the chain and a **recursive step** that shrinks the problem toward it. Naive recursion can blow up exponentially when the same subproblems get recomputed over and over (like naive Fibonacci: $$O(2^N)$$), and deep call chains risk a stack overflow (`RecursionError` in Python).

**Dynamic Programming (DP)** cures repeated work whenever a problem has:

1. **Optimal substructure:** An optimal solution can be built from optimal solutions to smaller subproblems.
2. **Overlapping subproblems:** The same subproblems show up repeatedly across branches.

You can write DP **top-down** (recursion + cache/memoization) or **bottom-up** (iterative table, often compressible to $$O(1)$$ space):

```python
def fib_memo(n: int, cache: dict[int, int] | None = None) -> int:
    """Top-down DP (memoization): O(N) time, O(N) space."""
    if cache is None:
        cache = {}
    if n <= 1:
        return n
    if n not in cache:
        cache[n] = fib_memo(n - 1, cache) + fib_memo(n - 2, cache)
    return cache[n]


def fib_bottom_up(n: int) -> int:
    """Bottom-up DP with rolling variables: O(N) time, O(1) space."""
    if n <= 1:
        return n
    prev2, prev1 = 0, 1
    for _ in range(2, n + 1):
        prev2, prev1 = prev1, prev2 + prev1
    return prev1


assert fib_memo(10) == 55 and fib_bottom_up(10) == 55
```

### Greedy vs. Dynamic Programming: Fractional vs. 0/1 Knapsack

A **greedy algorithm** grabs whatever looks best *right now* without looking back. That works wonderfully when the problem has the greedy-choice property (like **Fractional Knapsack**, where you can slice items and take fractions, or greedy decision-tree splitting by information gain).

When choices are indivisible, however, short-sighted greed can trap you in a **local optimum**. Consider capacity $$W = 5$$ with three indivisible items:

* Item `A`: value $$3$$, weight $$4$$ (ratio $$0.75$$)
* Item `B`: value $$1.2$$, weight $$2$$ (ratio $$0.60$$)
* Item `C`: value $$2$$, weight $$3$$ (ratio $$0.67$$)

A greedy picker grabs `A` first (highest value-per-weight ratio $$0.75$$), leaves only $$1$$ unit of capacity, and finishes with total value **$$3.0$$**. By contrast, **0/1 Knapsack DP** evaluates the global tradeoff and picks `B + C` (`weight = 5`) for total value **$$3.2$$**:

```python
def fractional_knapsack(
    values: list[float], weights: list[float], capacity: float
) -> float:
    """Greedy optimal for divisible items: O(N log N) time."""
    items = sorted(zip(values, weights), key=lambda vw: vw[0] / vw[1], reverse=True)
    total_val = 0.0
    rem = capacity
    for val, wt in items:
        if rem == 0:
            break
        take = min(wt, rem)
        total_val += val * (take / wt)
        rem -= take
    return total_val


def knapsack_01(values: list[float], weights: list[int], capacity: int) -> float:
    """1D bottom-up DP for indivisible items: O(N * capacity) time, O(capacity) space."""
    dp = [0.0] * (capacity + 1)
    for val, wt in zip(values, weights):
        # Iterate backward so each item is used at most once
        for w in range(capacity, wt - 1, -1):
            dp[w] = max(dp[w], dp[w - wt] + val)
    return dp[capacity]


assert abs(knapsack_01([3, 1.2, 2], [4, 2, 3], 5) - 3.2) < 1e-9
```

---

## 10. Sorting: Mergesort & Quicksort

You will rarely be asked to rewrite Python's `sorted()` (Timsort) just to sort numbers, but modified **Mergesort** and **Quicksort** patterns show up constantly (counting inversions, $$k$$-th largest via Quickselect, merging sorted streams).

* **Mergesort (Divide & Conquer):** Split the array in half recursively until size $$\le 1$$, then zip sorted halves back together. **Guaranteed $$O(N \log N)$$ worst-case time**, **stable**, and uses **$$O(N)$$** auxiliary space for merging.
* **Quicksort (Partition & Conquer):** Pick a pivot, partition smaller values to its left and larger values to its right in-place, and recurse on both sides. **$$O(N \log N)$$ expected time** and **$$O(\log N)$$** average stack space, though a terrible pivot on already-sorted input degrades to **$$O(N^2)$$** (avoided in practice with random pivots).

```python
def mergesort(arr: list[int]) -> list[int]:
    """Sort arr using Mergesort: O(N log N) worst-case time, O(N) auxiliary space."""
    if len(arr) <= 1:
        return arr[:]
    mid = len(arr) // 2
    left = mergesort(arr[:mid])
    right = mergesort(arr[mid:])

    merged: list[int] = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged


def quicksort(arr: list[int]) -> list[int]:
    """Return a sorted copy using in-place Lomuto partitioning Quicksort."""
    a = arr[:]

    def partition(lo: int, hi: int) -> int:
        pivot = a[hi]
        i = lo - 1
        for j in range(lo, hi):
            if a[j] <= pivot:
                i += 1
                a[i], a[j] = a[j], a[i]
        a[i + 1], a[hi] = a[hi], a[i + 1]
        return i + 1

    def sort(lo: int, hi: int) -> None:
        if lo < hi:
            p = partition(lo, hi)
            sort(lo, p - 1)
            sort(p + 1, hi)

    sort(0, len(a) - 1)
    return a


assert mergesort([5, 4, 13, 10, 7, 1]) == [1, 4, 5, 7, 10, 13]
assert quicksort([11, -2, 5, 3, 6, 8, -7, 0, 4]) == [-7, -2, 0, 3, 4, 5, 6, 8, 11]
```

---

## Related Chapters

* [Big O Complexity](../algorithms/big-o.md)
* [Python Basics](basics.md)
* [Python Theoretical Questions](theoretical.md)
