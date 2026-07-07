# 03. Complexity Analysis

"What's the complexity?" is asked in every Google coding round, usually more than once, and at L5 the answer is expected to be tight, instant, and volunteered before the interviewer asks. This chapter rebuilds that muscle: the handful of analysis tools that cover 95% of interview code, amortized arguments (which later chapters lean on constantly), space analysis done honestly, and the meta-skill rusty candidates forget — reading the problem's *constraints* to infer the intended solution before writing a line. Hand-waving here is one of the ranked candidate-killers from chapter [01](01-interview-process-and-strategy.md); precision here is cheap, rehearsable senior signal.

---

## What "what's the complexity?" is really asking

A full-credit answer has four properties:

1. **A tight bound.** "O(n²)" for a linear algorithm is technically true (big-O is an upper bound) and practically a wrong answer. Interview convention: **we say O, we mean Θ** — the tightest bound you can defend. Nobody will quiz you on Θ-notation formalities; they will absolutely notice a slack bound.
2. **The right variables.** Name every input dimension that matters: n and m for two arrays, V+E for graphs, L for string length, k for "top k," range size R for value ranges. "O(n·L) where n is word count and L is max word length" — not a mushy "O(n)" that silently assumes strings are O(1).
3. **Time AND space**, unprompted. Space is forgotten by half of candidates; volunteering it is free differentiation.
4. **A one-line justification.** "One pass with O(1) dict operations per element → O(n) average time; the dict can hold all n elements → O(n) space." The justification is what proves you analyzed rather than pattern-matched.

Say it in exactly that shape at the end of every solution, every practice session, until it's a reflex.

### Best, worst, average, amortized — which one you're reporting

Four different quantities hide behind "the complexity." Know which one you're quoting, and label anything non-default:

- **Worst case is the default.** An unlabeled "O(n log n)" is read as a worst-case claim. When in doubt, report worst case.
- **Average case** is the convention only where the field uses it — hash tables (O(1) average lookups) and randomized algorithms like quickselect (O(n) expected). Attach the word: "O(n) *average*."
- **Best case is almost never the answer.** "Timsort is O(n) on sorted input" is a nice fact, not a complexity answer.
- **Amortized** means "averaged over a worst-case *sequence* of operations" — no probability involved. `list.append` is O(1) amortized; a single append can still be O(n). Label it, and be ready to give the argument (next-but-one section).

The classic senior slip is mixing these: calling quicksort "O(n log n)" flat (worst case is O(n²) — say "expected O(n log n), O(n²) worst, which is why library sorts use introsort/Timsort") or calling dict lookups O(1) with no qualifier in a round that then probes adversarial inputs.

---

## The analysis toolkit

### Loops: independent, nested, dependent

- **Sequential** blocks add: O(n) + O(n log n) = O(n log n) — the biggest term wins.
- **Nested independent** loops multiply: n iterations × m iterations = O(n·m).
- **Dependent (triangular)** loops need the sum, not a guess:

```python
for i in range(n):
    for j in range(i + 1, n):    # runs n-1, n-2, ..., 1, 0 times
        ...
```

Total iterations = (n−1) + (n−2) + … + 0 = n(n−1)/2 → **O(n²)**. Same class as the full n×n double loop — only the constant differs. All-pairs, "every substring start/end," and bubble-style passes all land here.

### Combining phases: keep the dominant term — when terms are comparable

- Sort then scan: O(n log n) + O(n) = **O(n log n)** — same variable, the bigger term absorbs the smaller.
- **Don't collapse incomparable variables.** Build adjacency O(V + E), then heap-based Dijkstra O(E log V): the honest total is **O(V + E log V)** — neither term dominates in general (a sparse graph vs a dense one flips which matters). Same with O(n log n + m): leave it be unless you *know* the relationship between n and m.
- Dropping a variable because "it's probably small" is a bug in an answer. If k ≤ n always, you may simplify and say why; otherwise keep every letter.

### Halving → O(log n)

Any loop that divides its remaining work by a constant factor each step runs O(log n) times:

```python
while lo < hi:            # search space halves per iteration
    mid = (lo + hi) // 2
    ...
```

Binary search, heap push/pop bubbling (height of the tree), and "keep dividing n by 2" loops. Log base is irrelevant inside O(·) — log₂ and log₁₀ differ by a constant.

### The n-times-log shape

n iterations, each doing O(log n) work:

```python
for x in nums:
    heapq.heappush(h, x)      # O(log n) each → O(n log n) total
```

Sorting, n heap operations, n binary searches, `insort` loops (careful — `insort` is O(n) per insert, see chapter [02](02-python-interview-toolkit.md); the *search* is log, the *shift* is linear).

### Log facts and the harmonic loop

Three log facts you'll actually use:

- **The base is irrelevant:** log₂n and log₁₀n differ by a constant factor, so O(log n) needs no base. (It *does* matter inside exponents: n^log₂3 ≠ n^log₃3.)
- **log(n!) = O(n log n)** — this is why comparison sorting can't beat O(n log n): n! possible orderings need log₂(n!) comparisons to distinguish.
- **Halving until 1 takes log₂n steps; so does doubling from 1 to n.** Heap height, binary search steps, and levels of a balanced tree are all this number.

And one loop shape that fools nearly everyone — the **harmonic pattern**, where the inner stride grows with the outer index:

```python
for i in range(1, n + 1):
    for j in range(i, n + 1, i):    # runs n // i times
        ...
```

Total iterations = n/1 + n/2 + n/3 + … + n/n = n · H(n) = **O(n log n)** — not O(n²). This is the shape of "for every i, touch all multiples of i" (divisor-marking problems, sieve-style preprocessing; the Sieve of Eratosthenes proper is even better, O(n log log n), because only primes run an inner loop). If you see a growing stride, think harmonic series before you blurt quadratic.

### Recursion trees

For recursive code, draw (or imagine) the tree of calls: **total cost = sum of work at every node**, and it usually collapses level by level.

- `T(n) = 2T(n/2) + O(n)`: log n levels, each level's work totals n → **O(n log n)** (merge sort).
- `T(n) = T(n-1) + O(n)`: n levels of decreasing linear work → n(n+1)/2 → **O(n²)** (worst-case quicksort).
- `T(n) = 2T(n-1) + O(1)`: doubling per level, n levels → **O(2ⁿ)** (naive Fibonacci is this shape, tightly O(φⁿ)).

### Master-theorem-lite

For divide-and-conquer of the form **T(n) = a·T(n/b) + O(n^d)** — a subproblems, each 1/b the size, combine cost n^d — compare d with log_b a:

| Case | Result | Example |
|---|---|---|
| d > log_b a (combine dominates) | O(n^d) | T(n) = 2T(n/2) + O(n²) → O(n²) |
| d = log_b a (balanced) | O(n^d · log n) | merge sort: a=2, b=2, d=1 → O(n log n); binary search: a=1, b=2, d=0 → O(log n) |
| d < log_b a (leaves dominate) | O(n^(log_b a)) | T(n) = 2T(n/2) + O(1) → O(n) (tree traversal); Karatsuba: 3T(n/2) + O(n) → O(n^1.585) |

This lite version covers every divide-and-conquer you'll meet in an interview; you don't need the full theorem's regularity conditions.

### Memoized recursion = states × work per state

The single most useful rule in this chapter, and the engine of chapter [14](../part-2-coding/14-dynamic-programming.md):

> **Time = (number of distinct states) × (work per state, ignoring recursive calls). Space = states (cache) + recursion depth.**

Memoization guarantees each state's body runs once; every other call is an O(1) cache hit. Examples:

- `dp(i)` over one index, O(1) body → O(n) time (memoized Fibonacci).
- `dp(i, j)` over two string indices, O(1) body → O(n·m) (LCS, edit distance).
- `dp(i, j)` with a loop over k splits inside → O(n²) states × O(n) = O(n³) (matrix-chain style).
- `dp(mask, i)` bitmask DP → 2ⁿ·n states × O(n) transition = O(2ⁿ·n²).

If you can count the states and read the body, the complexity falls out mechanically — no tree-drawing needed.

---

## Amortized analysis, intuitively

Amortized = **average cost per operation over any worst-case sequence** — not "average case," not probabilistic. Some individual operations are expensive, but expensive ones are rationed. Four instances cover the interview canon:

### Dynamic-array doubling

`list.append` occasionally pays O(n) to reallocate and copy, but capacity doubles each time, so copies triggered while reaching size n total at most n + n/2 + n/4 + … < 2n. Spread over n appends: **O(1) amortized** per append. This geometric-series argument is the template for the others.

### Queue from two stacks

Push onto `inbox`; pop from `outbox`, refilling it by draining `inbox` only when empty. A single pop can cost O(n) — but each element is moved **at most once** from inbox to outbox in its lifetime. Charge that move to the element itself: n elements, ≤ 2 pushes + 2 pops each → **O(1) amortized** per operation.

### The "each element enters and leaves at most once" argument

Learn this one cold — chapters [05](../part-2-coding/05-two-pointers-and-sliding-window.md) and [08](../part-2-coding/08-stacks-and-queues.md) reuse it constantly. Monotonic stack:

```python
stack = []
for x in nums:                        # n iterations
    while stack and stack[-1] < x:    # "scary" nested loop...
        stack.pop()
    stack.append(x)
```

The nested `while` looks O(n²). But **count pops globally, not per iteration**: each element is appended exactly once, and can therefore be popped at most once — total pops across the *entire run* ≤ n. Total work = n pushes + ≤ n pops → **O(n)**. The mental move: stop asking "how long can this inner loop run?" and ask "**how much can this inner loop run in total, across all iterations?**" — then charge each unit of work to the element it retires.

Sliding windows are the same argument in disguise: `left` only ever moves forward, so all inner `left += 1` steps sum to ≤ n across the whole scan → O(n) total, however bursty individual steps look.

When you present such code, say the word: "the while loop is **amortized** — each element is pushed and popped at most once, so the whole scan is O(n)." Naming the argument is the difference between knowing and guessing.

### Union-find

With union by rank/size + path compression, operations cost O(α(n)) amortized — inverse Ackermann, ≤ 4 for any n that fits in the universe. Interview phrasing: "effectively constant — formally amortized α(n)" (details in ch. [13](../part-2-coding/13-graphs.md)).

---

## Space complexity, honestly

- **Auxiliary vs total.** Space complexity conventionally means *auxiliary* space — extra memory beyond the input. Reading a length-n array with two integer pointers is O(1) space, not O(n).
- **The recursion stack counts.** Recursive depth is real memory: balanced-tree DFS is O(log n) space (well, O(h)); a skewed tree or linked-list recursion is O(n); memoized `dp(i, j)` holds O(depth) frames *in addition to* the O(states) cache. Forgetting the stack is the most common space error in interviews.
- **"In-place" means O(1) extra** (a few variables), or loosely "O(log n)-ish" for things like sorting's recursion. Reversing an array with two pointers: in-place. Building a reversed copy: O(n), not in-place — regardless of what you do with the original.
- **Output space is typically excluded — say so.** Convention: required output doesn't count against auxiliary space, because no algorithm can dodge it. State the convention out loud: "O(1) extra space, not counting the output list." That sentence prevents a whole category of pedantic back-and-forth.
- **Hidden copies count.** In Python, `nums[1:]`, `sorted(nums)`, `s[::-1]`, and `list(zip(*grid))` all allocate O(n) or more. `solve(nums[1:])` recursion allocates O(n) per level — O(n²) total memory traffic (see hidden costs below).

The three cases side by side:

```python
def reverse_in_place(nums):          # O(1) auxiliary space — two ints
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        nums[lo], nums[hi] = nums[hi], nums[lo]
        lo, hi = lo + 1, hi - 1

def reversed_copy(nums):             # O(n) auxiliary — the slice is a new list
    return nums[::-1]

def tree_depth(node):                # O(h) auxiliary — the recursion stack;
    if node is None:                 # h = log n balanced, h = n skewed
        return 0
    return 1 + max(tree_depth(node.left), tree_depth(node.right))
```

All three "use the input," but only the auxiliary memory — variables, copies, stack frames — goes in your space answer.

---

## Constraints leak the intended solution

The constraints block is the problem setter telling you the target complexity. With n given, work out roughly how many operations you can afford (~10⁷–10⁸ simple operations in a typical time budget; think ~10⁷/sec for pure-Python loops, conservatively) and match:

| Max n | Intended complexity | Typical patterns |
|---|---|---|
| ≤ ~11 | O(n!) | brute-force permutations, TSP-style search |
| ≤ ~20–25 | O(2ⁿ · n) | subsets/bitmask DP, backtracking, meet-in-the-middle (~40) |
| ≤ ~500 | O(n³) | Floyd–Warshall, interval DP, triple loops |
| ≤ ~10⁴ | O(n²) | quadratic DP (edit distance, LIS naive), all-pairs on small n |
| ≤ ~10⁶ | O(n log n) or O(n) | sort-based, heap, one-pass hash, sliding window, monotonic stack |
| ≥ ~10⁸, or "stream" | O(log n), O(1), o(n) | binary search on the answer, math/formula, digit/bit tricks |

How to use it, concretely:

- **Always ask for constraints** (chapter [01](01-interview-process-and-strategy.md)'s checklist) — if the interviewer says "n up to 10⁵," quadratic is dead on arrival and you just saved ten minutes.
- Reason **backward**: n ≤ 20 with subsets flavor screams bitmask/backtracking; n ≤ 500 whispers "an O(n³) DP is intended, don't hunt for O(n log n)."
- Reason **forward** as a sanity check before coding: "n is 10⁵, my approach is O(n²) = 10¹⁰ — that's minutes of compute; I need a better idea." Saying this aloud is exactly the GCA evidence interviewers write down.

### Worked example: reading a constraints block

Suppose the interviewer (or problem statement) gives you:

> "1 ≤ nums.length ≤ 10⁵, −10⁴ ≤ nums[i] ≤ 10⁴. Count the pairs (i, j), i < j, satisfying the condition…"

The deduction chain, spoken aloud in about twenty seconds:

- "n up to 10⁵ → n² is 10¹⁰, so enumerating all pairs is out. Target is O(n log n) or O(n)."
- "But it's a *pairs* question — so the intended trick is counting pairs **without enumerating them**: sort + two pointers, binary search per element, or a hash map of complements seen so far."
- "Values live in [−10⁴, 10⁴] — only ~2·10⁴ + 1 distinct values. A counting array indexed by value is on the table, and if I use it, my complexity gains a new variable: O(n + R) where R is the value range."
- "Decision: sort-then-two-pointers, O(n log n), O(1) extra — unless the condition needs exact complements, then hash map, O(n) average."

That's the whole skill: constraints in, candidate patterns out, before any code. Every part-2 chapter opens with exactly this move.

**At Google:** interviewers often *withhold* constraints to see whether you ask. The question "how large can n get?" is itself scored behavior.

---

## Pattern complexity quick reference

The standing costs of the patterns this course covers — quote them, then justify in one line:

| Pattern | Time | Space | Chapter |
|---|---|---|---|
| Sort, then scan | O(n log n) | O(n) (Timsort) | [15](../part-2-coding/15-greedy-and-intervals.md) |
| One-pass with hash map | O(n) avg | O(n) | [04](../part-2-coding/04-arrays-strings-hashing.md) |
| Two pointers / sliding window | O(n) | O(1) | [05](../part-2-coding/05-two-pointers-and-sliding-window.md) |
| Monotonic stack | O(n) amortized | O(n) | [08](../part-2-coding/08-stacks-and-queues.md) |
| Binary search | O(log n) | O(1) | [06](../part-2-coding/06-binary-search.md) |
| Binary search on the answer | O(log R × check) | check's space | [06](../part-2-coding/06-binary-search.md) |
| Heap top-k | O(n log k) | O(k) | [10](../part-2-coding/10-heaps-and-priority-queues.md) |
| BFS / DFS | O(V + E) | O(V) | [13](../part-2-coding/13-graphs.md) |
| Dijkstra (lazy-deletion heap) | O(E log E) | O(E) | [13](../part-2-coding/13-graphs.md) |
| Union-find (rank + compression) | O((V+E) · α) ≈ linear | O(V) | [13](../part-2-coding/13-graphs.md) |
| DP | states × transition | states (+ depth if recursive) | [14](../part-2-coding/14-dynamic-programming.md) |
| Backtracking: subsets | O(2ⁿ · n) | O(n) depth | [11](../part-2-coding/11-backtracking.md) |
| Backtracking: permutations | O(n! · n) | O(n) depth | [11](../part-2-coding/11-backtracking.md) |
| Trie insert/lookup | O(L) per word | O(total chars) | [12](../part-2-coding/12-tries.md) |

**Pruning honesty:** pruned backtracking is usually *much* faster in practice, but unless the pruning provably shrinks the state space, the worst case stands. The honest phrasing: "worst case O(2ⁿ·n); pruning cuts the explored tree substantially in practice but doesn't change the bound." Claiming pruning "makes it polynomial" is a red flag.

---

## Python-specific hidden costs

Innocent-looking Python that silently changes your complexity class (full built-ins table in chapter [02](02-python-interview-toolkit.md)):

| Innocent line | Real cost | Fix |
|---|---|---|
| `if x in big_list:` inside a loop | O(n) per check → O(n²) total | `big_set = set(big_list)` once → O(1) avg per check |
| `solve(nums[1:])` in recursion | O(n) copy per level → O(n²) time *and* memory | pass an index: `solve(nums, i + 1)` |
| `s += ch` in a loop | O(n²) worst case (new string each time) | append to a list, `"".join(parts)` at the end |
| `queue.pop(0)` on a list | O(n) per pop → O(n²) BFS | `collections.deque.popleft()` |
| `min(window)` inside a loop | O(k) per call → O(n·k) | running min, heap, or monotonic deque |
| `nums.insert(0, x)` repeatedly | O(n) per insert | append + reverse once, or `appendleft` |

The meta-skill: when you state complexity, mentally price **every built-in call** in the loop body, not just your own lines. "One pass" over n elements with an O(n) operation inside is O(n²) — the loop's shape doesn't decide, the body's cost does.

---

## Talking trade-offs like a senior

Complexity questions at L5 are rarely "compute the bound" — they're "defend a choice." The dimensions you're trading:

- **Time vs space:** memoization buys time with memory; the follow-up "now do it in O(1) space" (rolling DP arrays, ch. [14](../part-2-coding/14-dynamic-programming.md)) is Google's favorite extension.
- **Asymptotics vs constants:** an O(n log n) sort with tiny constants routinely beats an O(n) approach with heavy per-element hashing for realistic n. Being honest about constants — "asymptotically worse, likely faster here, and I can defend either" — reads as experience, not hedging.
- **Optimality vs implementation risk under a 45-minute clock:** a fiddly O(n) monotonic-stack solution you might not debug in time can be a worse *interview* choice than a clean O(n log n) you'll land and test. Say the trade explicitly: "There's an O(n) approach with a monotonic stack; given time, I'll implement the clean O(n log n) first and optimize if we want." That sentence *is* the senior signal — you're managing risk, visibly, like you would in production.
- **Average vs worst case:** hash-based solutions are O(n) *average*; if the interviewer probes adversarial inputs, mention the O(n²) degenerate case and the sort-based O(n log n) alternative with a worst-case guarantee.

Phrases that carry the signal — keep them loaded:

- "I'll trade O(n) memory for O(n) time here — the map holds every prefix sum."
- "Asymptotically the heap wins, but for n ≤ 10⁴ the constant-light sort will likely be faster in CPython — which regime do we care about?"
- "This is the implementation-risk-averse version; the O(n) monotonic-stack variant exists — want me to go there, or extend this one?"
- "Average O(n) with hashing; if we need a deterministic worst case, sorting gives O(n log n) guaranteed."
- "The rolling array cuts space from O(n·m) to O(m); the cost is losing the ability to reconstruct the path — acceptable?"

**At Google:** follow-ups deliberately move the constraint ("what if memory is tight?", "what if it must be deterministic worst-case?") to watch you re-navigate this table. There is no single right answer — there is a right *process*: name the axes, pick, justify.

---

## Two worked analyses

Before the exercises, watch the full method run on two real solutions — this is the spoken version you're aiming to produce.

**Group Anagrams (sort-key version):**

```python
from collections import defaultdict

def group_anagrams(words):            # n words, max word length L
    groups = defaultdict(list)
    for w in words:
        key = "".join(sorted(w))      # canonical form
        groups[key].append(w)
    return list(groups.values())
```

> "n iterations. Each sorts one word — O(L log L) — then hashes a length-L string, which is O(L), and appends, O(1) amortized. Per word: O(L log L), so **time O(n · L log L)**. Space: the dict stores every word plus a key per group, all length ≤ L — **O(n · L)**. If L is large, switching the key to a letter-count tuple (chapter [02](02-python-interview-toolkit.md)) drops time to O(n · L)."

Note what happened: the string operations *inside* the loop set the bound, and L got named as its own variable. That's the whole discipline.

**Subsets via backtracking:**

```python
def subsets(nums):
    res = []
    def bt(i, path):
        if i == len(nums):
            res.append(path[:])       # copy: O(n) at each leaf
            return
        bt(i + 1, path)               # exclude nums[i]
        path.append(nums[i])
        bt(i + 1, path)               # include nums[i]
        path.pop()
    bt(0, [])
    return res
```

> "The recursion tree is binary with depth n → 2ⁿ leaves; internal nodes do O(1) work, each leaf copies up to n elements — **time O(2ⁿ · n)**, dominated by the leaves. Space: recursion depth O(n) plus the shared path O(n) — **O(n) auxiliary, excluding the O(2ⁿ · n) output**, which I'm treating as excluded by convention."

States-times-work, leaf-dominated trees, and the output-space convention — all three tools from this chapter in two breaths. Now you.

## Exercises

State the **time and space** complexity of each snippet (tightest bound, correct variables). Answers follow — no peeking until you've committed to all twelve.

**1.**
```python
def pair_products(nums):
    n, total = len(nums), 0
    for i in range(n):
        for j in range(i + 1, n):
            total += nums[i] * nums[j]
    return total
```

**2.**
```python
def steps(n):
    count, i = 0, 1
    while i < n:
        count += 1
        i *= 2
    return count
```

**3.**
```python
def running_min(nums):
    result = []
    for i in range(len(nums)):
        result.append(min(nums[:i + 1]))
    return result
```

**4.**
```python
def reverse(s):
    out = ""
    for ch in s:
        out = ch + out
    return out
```

**5.**
```python
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

**6.**
```python
from functools import cache

@cache
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

**7.**
```python
import heapq

def kth_largest(nums, k):
    heap = []
    for x in nums:
        heapq.heappush(heap, x)
        if len(heap) > k:
            heapq.heappop(heap)
    return heap[0]
```

**8.**
```python
from collections import deque

def bfs_order(graph, start):        # graph: {node: [neighbors]}
    seen, q, order = {start}, deque([start]), []
    while q:
        node = q.popleft()
        order.append(node)
        for nxt in graph[node]:
            if nxt not in seen:
                seen.add(nxt)
                q.append(nxt)
    return order
```

**9.**
```python
def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i
```

**10.**
```python
def keep_decreasing(nums):
    stack = []
    for x in nums:
        while stack and stack[-1] < x:
            stack.pop()
        stack.append(x)
    return stack
```

**11.**
```python
def total_work(n):
    total, i = 0, n
    while i > 0:
        for _ in range(i):
            total += 1
        i //= 2
    return total
```

**12.**
```python
def sort_words(words):              # n words, max length L
    return sorted(words, key=lambda w: (len(w), w))
```

### Answers

1. **O(n²) time, O(1) space.** Triangular double loop: n(n−1)/2 iterations of O(1) work.
2. **O(log n) time, O(1) space.** `i` doubles until it reaches n — halving/doubling loop.
3. **O(n²) time, O(n) space.** Each iteration slices (O(i) copy) and scans `min` (O(i)); Σi = O(n²). Space: O(n) result plus an O(n) temporary slice. Fix: `list(accumulate(nums, min))` — O(n).
4. **O(n²) time, O(n) space.** Strings are immutable; `ch + out` rebuilds a string of length i at step i → Σi = O(n²). Fix: build a list and `"".join`, or `s[::-1]`.
5. **O(2ⁿ) time (tightly O(φⁿ)), O(n) space.** The call tree roughly doubles per level; space is the maximum recursion depth, n — the stack counts.
6. **O(n) time, O(n) space.** Memoized: n+1 states × O(1) body; space = cache O(n) + recursion depth O(n).
7. **O(n log k) time, O(k) space.** n pushes/pops on a heap capped at k+1 elements. This beats sorting (O(n log n)) when k ≪ n — the point of the pattern.
8. **O(V + E) time, O(V) space.** Each node enqueued once (the `seen` check), each adjacency list scanned once — edges total E (or 2E undirected, same class). Queue + seen hold O(V).
9. **O(n) average time, O(n) space.** One pass, O(1)-average dict ops. Worst case O(n²) under adversarial hashing — say "average" once and move on.
10. **O(n) time (amortized argument), O(n) space.** Each element is pushed exactly once and popped at most once, so total inner-loop work over the whole run is ≤ n despite the nested `while`.
11. **O(n) time, O(1) space.** The trap: work is n + n/2 + n/4 + … < 2n — a geometric series, not n·log n. The halving loop runs log n times, but its *body* shrinks geometrically.
12. **O(n·L·log n) time, O(n) space.** O(n log n) comparisons, but each comparison of `(len, word)` tuples can cost O(L) string comparison; key extraction is O(n) (tuples hold references, not copies). Space: Timsort's O(n) plus the key array. Moral: string length is a variable — name it.

Score yourself honestly: 12/12 including every space answer and the amortized/geometric reasoning in 10 and 11 means you're done with this chapter. Anything less — reread the matching section, then re-derive (don't recall) the answer.

---

## Pitfalls & gotchas

- **Calling hash operations O(1) flat.** They're O(1) *average*, O(n) adversarial worst case. Say "average" once, unprompted; don't relitigate it every line.
- **Forgetting recursion stack space.** "O(1) space" for a recursive DFS is wrong — it's O(h), up to O(n) skewed. This is the most common space-complexity error at every level.
- **Mixing variables.** Two arrays are O(n·m), not O(n²); strings have length L; graphs are V and E, and E is *not* O(V) in general. Sloppy variables read as sloppy thinking.
- **Calling sorting O(n).** Under time pressure people blurt it. Sorting is O(n log n) comparison-based, and Timsort's O(n) best case on sorted input is not the answer to "what's the complexity."
- **Missing hidden Python costs:** slices copy, `in` on a list scans, `pop(0)` shifts, `+=` on strings rebuilds. The loop body sets the complexity, not the loop count.
- **Reporting best case or "typical" case as the bound.** Default to worst case (or amortized, *labeled* as amortized); mention average only for hashing/quickselect-style structures where it's the convention.
- **Quoting a memorized bound that doesn't match your code.** If your "binary search" re-slices the array each call, it's O(n) per level, not O(log n) total. Analyze what you wrote, not the textbook version of it.
- **Claiming pruning changes the asymptotic class** of backtracking without an argument. It changes practice, not the worst case.
- **Fumbling log bases or dropping k.** O(n log k) ≠ O(n log n) — the whole point of top-k with a heap is that k is small. Keep k in the bound.

## Interview tips

- **Volunteer the full sentence every time:** "Time O(…), space O(…), because …" — before the interviewer asks. At L5 this is table stakes, and it takes ten seconds.
- **Ask for constraints in the first five minutes**, translate them to a target complexity out loud, and let that prune your approach space. It's the highest-leverage question in the interview.
- **Analyze before you code, re-confirm after.** The pre-code estimate gets buy-in; the post-code confirmation catches the slice or `in`-on-list you introduced while writing.
- **Use the word "amortized" precisely** when a nested loop is bounded globally (monotonic stack, two-stack queue, doubling arrays). Interviewers notice both the presence and the misuse of the word.
- **State the output-space convention** ("excluding the output") in one clause and move on — it forestalls a pedantic detour.
- **When complexity is bad, own it with a plan:** "This is O(n²); the bottleneck is the inner rescan; a hashmap of previous indices should make it O(n)." Diagnosis-plus-direction is worth more than a lucky memorized optimum.
- **If you're unsure of a bound, reason out loud from first principles** — states × work, or count total element moves. A visibly derived near-miss scores better than a silently recalled guess, and you'll usually land the right answer anyway.

---

[⬅ README](../README.md) · [Next: 04 — Arrays, Strings & Hashing ➡](../part-2-coding/04-arrays-strings-hashing.md)
