# 02. Python Interview Toolkit

This chapter is the language layer under everything else in this course: the stdlib modules, idioms, gotchas, and complexity facts you need to write correct Python at interview speed, in a bare shared editor, with no execution and no autocomplete. You are an experienced Python developer, so the goal is not to teach you Python — it is to promote the *interview-critical* subset from "I'd look that up" to "my hands know it," and to arm you with the senior-level asides (GIL, overflow, CPython internals) that turn a coding round into an L5 coding round. Everything here is Python 3.10+ stdlib; every later chapter assumes it.

---

## The language choice

### Why Python wins interviews

Python is arguably the best mainstream interview language, and Google interviewers accept it universally for SWE loops (any mainstream language is fine — confirm with your recruiter). The advantages compound under a 45-minute clock:

- **Density:** a heap-based solution is 15 lines, not 40. Less code = fewer bugs = more time for testing and follow-ups.
- **Batteries:** `deque`, `heapq`, `Counter`, `bisect`, `@cache` are one import away — you implement the *algorithm*, not the plumbing.
- **Readable pseudocode:** interviewers who don't write Python daily can still follow it, which keeps the conversation on ideas.
- **No overflow, no manual memory:** two entire bug categories deleted.

### The two real risks

Be able to name these yourself before the interviewer does — that's senior signal.

**1. The recursion limit.** CPython caps recursion depth at ~1000 frames by default. A DFS on a linked list of 10⁵ nodes or a maximally skewed tree will raise `RecursionError`. The fix is *not* just raising the limit (see the recursion section below) — it's knowing how to convert to iteration.

**2. Slower constants.** Pure-Python loops run rough orders of magnitude slower than C/C++/Java loops — plan around ~10⁷ simple loop iterations per second as a conservative interview rule of thumb (recent CPython is faster, but don't bet the round on it). This never matters for correctness in an interview, but when asked *"would this scale in production?"*, answer like a senior:

> "Algorithmically this is O(n log n), which scales fine. In CPython the constant factor is high, so for a hot path at scale I'd profile first, then reach for vectorization (NumPy), a C extension, or a compiled service. For I/O-bound scale, Python is rarely the bottleneck at all."

That answer shows you distinguish asymptotics from constants — exactly the distinction chapter [03](03-complexity-analysis.md) drills.

---

## collections: the workhorse module

### collections.deque

A doubly-linked block list: **O(1) append and pop at both ends** (vs `list.pop(0)` / `insert(0, …)` at O(n)). Indexing into the middle is O(n) — it is not a random-access structure.

**Recognition cues:** you need a FIFO queue (BFS!), a sliding window of recent items, or push/pop at both ends (monotonic deque, ch. [05](../part-2-coding/05-two-pointers-and-sliding-window.md)).

```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)        # right end:  deque([1, 2, 3, 4])
q.appendleft(0)    # left end:   deque([0, 1, 2, 3, 4])
q.pop()            # -> 4
q.popleft()        # -> 0        (this is the O(1) BFS dequeue)

d = deque([1, 2, 3, 4])
d.rotate(1)        # deque([4, 1, 2, 3])  — right rotation; rotate(-1) goes left

recent = deque(maxlen=3)          # bounded: old items fall off the left
for x in [1, 2, 3, 4]:
    recent.append(x)              # -> deque([2, 3, 4])
```

The canonical BFS skeleton you will write dozens of times (ch. [13](../part-2-coding/13-graphs.md)):

```python
def bfs(start, graph):
    seen = {start}
    q = deque([start])
    while q:
        node = q.popleft()
        for nxt in graph[node]:
            if nxt not in seen:
                seen.add(nxt)     # mark when ENQUEUING, not when popping
                q.append(nxt)
```

Time O(V+E), space O(V). Using a `list` as a BFS queue silently turns O(V+E) into O(V²) via `pop(0)` — a classic complexity leak interviewers watch for.

### collections.Counter

A dict subclass for counting. Missing keys read as `0` **without** being inserted (unlike `defaultdict`).

**Recognition cues:** frequency counting, anagram checks, "top k frequent," multiset comparison ("does `s` contain the letters of `t`?").

```python
from collections import Counter

c = Counter("mississippi")   # Counter({'i': 4, 's': 4, 'p': 2, 'm': 1})
c["s"]                       # 4
c["z"]                       # 0 — no KeyError, and no key created
c.most_common(2)             # [('i', 4), ('s', 4)] — ties keep first-seen order
```

`most_common(k)` runs in O(n log k) via a heap; `most_common()` with no argument sorts, O(n log n).

Counter arithmetic is a hidden gem — multiset operations in one line:

```python
have = Counter("aabbcc")
need = Counter("abc")
have - need        # Counter({'a': 1, 'b': 1, 'c': 1}) — drops zero/negative counts
need - have        # Counter() — empty means "have covers need"
have & need        # min per key: Counter({'a': 1, 'b': 1, 'c': 1})
have | need        # max per key
```

So "can I build ransom note `t` from magazine `s`?" is `not (Counter(t) - Counter(s))`, and an anagram check is `Counter(s) == Counter(t)` — O(n+m) time, O(1) space for fixed alphabets (at most 26 keys), O(n+m) generally.

### collections.defaultdict

A dict that manufactures a default value on first access to a missing key. The factory patterns:

```python
from collections import defaultdict

freq = defaultdict(int)          # counting: freq[x] += 1 just works
index = defaultdict(list)        # grouping: index[key].append(item)
edges = defaultdict(set)         # dedup adjacency: edges[u].add(v)
```

The graph-adjacency idiom used throughout ch. [13](../part-2-coding/13-graphs.md):

```python
graph = defaultdict(list)
for u, v in edge_list:
    graph[u].append(v)
    graph[v].append(u)           # drop this line for directed graphs
```

**The accidental-key-creation gotcha — reads insert.** Any `d[k]` access on a missing key *creates* it. Two ways this bites:

```python
g = defaultdict(list)
g[1].append(2)

if g[3]:            # BUG: this just CREATED key 3 -> []
    ...
3 in g              # True now — membership checks and .get() are the safe reads

for node in list(g):        # iterate a snapshot if the body may touch new keys;
    for nxt in g[node]:     # touching g[missing] while iterating g itself
        ...                 # raises RuntimeError: dictionary changed size
```

Rule: with a `defaultdict`, use `k in d` / `d.get(k)` for pure reads, and never index missing keys inside a loop over the dict.

### namedtuple and dataclass

For when bare tuples get unreadable. `namedtuple` gives you an immutable record that still behaves like a tuple (unpacking, comparison):

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
p.x, p.y                     # 1, 2 — clearer than p[0], p[1]
```

`dataclass` is the fast mutable class — great for trie nodes, tree nodes, or anything with defaulted fields:

```python
from dataclasses import dataclass, field

@dataclass
class TrieNode:
    children: dict = field(default_factory=dict)   # NEVER `= {}` — shared default!
    is_word: bool = False
```

Both are optional sugar — a plain class or tuple is always acceptable — but `field(default_factory=...)` is the correct spelling of "mutable default," which matters (see the mutability traps section).

---

## heapq: the priority queue

Python's heap is a set of functions operating on a plain `list`, and it is **min-heap only**. `heap[0]` is always the smallest element.

**Recognition cues:** "k-th largest/smallest," "top k," "merge k sorted…," "schedule by earliest/cheapest next," Dijkstra/Prim, "median of stream" (two heaps, ch. [10](../part-2-coding/10-heaps-and-priority-queues.md)).

```python
import heapq

h = []
heapq.heappush(h, 3)         # O(log n)
heapq.heappush(h, 1)
h[0]                         # 1 — peek min, O(1)
heapq.heappop(h)             # 1 — O(log n)

nums = [5, 2, 8, 1]
heapq.heapify(nums)          # in place, O(n) — NOT O(n log n); say this correctly
```

### Max-heap via negation

There is no max-heap flag. Negate on the way in, negate on the way out:

```python
h = []
for x in [3, 1, 4]:
    heapq.heappush(h, -x)
-heapq.heappop(h)            # 4
```

For objects, either negate the numeric key inside a tuple, or define `__lt__` (see Classes below).

### Tuple entries and the tie-breaking counter

Heap entries are compared element-wise, so `(priority, payload)` tuples order by priority. If priorities tie, Python then compares payloads — and **crashes if payloads aren't comparable** (e.g., two `ListNode`s). The standard fix is a strictly increasing counter as the middle field, which also makes ordering stable:

```python
from itertools import count

tie = count()                            # 0, 1, 2, ...
heapq.heappush(h, (priority, next(tie), task))   # task is never compared
```

You need exactly this in Merge k Sorted Lists (ch. [07](../part-2-coding/07-linked-lists.md)) and any scheduler-style problem with non-comparable payloads.

### nlargest / nsmallest and merge

```python
heapq.nlargest(2, [("a", 3), ("b", 5), ("c", 4)], key=lambda t: t[1])
# [('b', 5), ('c', 4)]  — O(n log k), and it accepts key= like sorted()

list(heapq.merge([1, 4, 9], [2, 3, 10]))   # [1, 2, 3, 4, 9, 10]
# lazy k-way merge of already-sorted iterables, O(N log k) total
```

For k close to n, just sort; for k ≪ n, `nlargest`/a size-k heap wins — say the trade-off out loud.

### No decrease-key → the lazy-deletion idiom

`heapq` has no decrease-key and no delete-arbitrary. The interview-standard workaround: push the improved entry as a *duplicate* and **skip stale entries when popped**. This is exactly how you write Dijkstra in Python (used verbatim in ch. [13](../part-2-coding/13-graphs.md)):

```python
import heapq

def dijkstra(graph, src):
    """graph: {u: [(v, weight), ...]} — returns shortest-distance dict from src."""
    dist = {src: 0}
    heap = [(0, src)]                              # (best-known distance, node)
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist.get(u, float("inf")):          # stale entry — lazy deletion
            continue
        for v, w in graph.get(u, ()):
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                heapq.heappush(heap, (nd, v))      # push duplicate; old one goes stale
    return dist
```

Trace on `graph = {0: [(1, 4), (2, 1)], 2: [(1, 1)]}`, `src=0`: pop `(0,0)` → push `(4,1)`, `(1,2)`; pop `(1,2)` → improves node 1 to 2, push `(2,1)`; pop `(2,1)` → final for node 1; pop `(4,1)` → `4 > dist[1]=2`, skipped. Result `{0: 0, 2: 1, 1: 2}`. Correct — and the `continue` line is the whole trick.

Complexity with duplicates: O(E log E) time (E pushes max), O(E) heap space — say "log E = O(log V) up to constants since E ≤ V²," which is the tight senior answer.

The same idea generalizes: to "remove" arbitrary items from a heap, keep a `removed` counter/multiset and discard matching entries as they surface at the top.

---

## bisect: binary search over sorted lists

`bisect` gives you the two canonical binary-search insertion points. Getting `_left` vs `_right` confused causes real bugs, so nail the semantics — worked example:

```python
import bisect

a = [10, 20, 20, 20, 30]

bisect.bisect_left(a, 20)    # 1 — first index where 20 could be inserted
                             #     keeping order == index of the FIRST 20
bisect.bisect_right(a, 20)   # 4 — one PAST the last 20
bisect.bisect_right(a, 20) - bisect.bisect_left(a, 20)   # 3 — count of 20s

bisect.bisect_left(a, 25)    # 4 — for absent values, left == right
bisect.bisect_right(a, 25)   # 4

bisect.insort(a, 25)         # a == [10, 20, 20, 20, 25, 30]
```

The identities worth memorizing (they power all of ch. [06](../part-2-coding/06-binary-search.md)):

- `bisect_left(a, x)` = first index `i` with `a[i] >= x`
- `bisect_right(a, x)` = first index `i` with `a[i] > x`
- last index with `a[i] <= x` = `bisect_right(a, x) - 1`
- exact search: `i = bisect_left(a, x)`; found iff `i < len(a) and a[i] == x`

Since Python 3.10 all bisect functions accept `key=`, e.g. `bisect_left(rows, deadline, key=lambda r: r.end)` — handy, but be ready to write the raw `lo/hi` loop when the interviewer wants to see it (ch. 06 does exactly that).

**The maintenance caveat, said out loud:** `insort` is O(log n) to *find* but **O(n) to insert** (list shifting). A "sorted list with O(log n) insert" does not exist in the stdlib. If a problem wants a dynamic ordered multiset:

> "In production I'd use `sortedcontainers.SortedList`, but that's third-party, not stdlib. Within stdlib I'd choose between: a heap if I only need the min/max; two heaps for medians; `insort` if n is small (≤ ~10⁴ inserts is fine); or offline processing — sort all queries first."

Naming the library, flagging it as non-stdlib, and offering alternatives is a textbook senior move.

**Recognition cues:** input is sorted (or you sort it) and you need positions/counts/predecessors; "how many are less than x"; longest increasing subsequence in O(n log n) (ch. [14](../part-2-coding/14-dynamic-programming.md)).

---

## itertools: combinatorics and iteration

Interviewers usually allow these — but be ready to hand-implement any of them via backtracking if asked (ch. [11](../part-2-coding/11-backtracking.md) does permutations/combinations from scratch).

```python
from itertools import (product, permutations, combinations, accumulate,
                       groupby, chain, pairwise, zip_longest)

list(product([0, 1], repeat=2))    # [(0,0), (0,1), (1,0), (1,1)] — nested loops as data
list(permutations("ab"))           # [('a','b'), ('b','a')]           n!·n total work
list(combinations([1, 2, 3], 2))   # [(1,2), (1,3), (2,3)]            order-free picks

list(accumulate([2, 5, 1]))        # [2, 7, 8] — running sums
list(accumulate([1, 3, 2], max))   # [1, 3, 3] — running max (any 2-arg function)

prefix = list(accumulate(nums, initial=0))
# len(nums)+1 entries; sum(nums[i:j]) == prefix[j] - prefix[i]  — THE prefix-sum idiom

[(k, len(list(g))) for k, g in groupby("aaabbc")]   # [('a',3), ('b',2), ('c',1)]

list(chain([1], [2, 3]))           # [1, 2, 3] — concatenate iterables lazily
list(pairwise([1, 2, 3]))          # [(1,2), (2,3)] — adjacent pairs (3.10+)
list(zip_longest([1, 2, 3], "ab", fillvalue=0))     # [(1,'a'), (2,'b'), (3,0)]
```

**The groupby trap:** `groupby` groups **consecutive** equal keys only — `[k for k, _ in groupby("aabba")]` is `['a', 'b', 'a']`, not `['a', 'b']`. For global grouping, sort by the same key first (or use a `defaultdict(list)`). Consecutive-run behavior is a *feature* for run-length encoding (Count and Say, LC 38) and for collapsing runs.

`zip_longest` is the clean way to compare sequences of unequal length — e.g., Compare Version Numbers (LC 165): zip the split components with `fillvalue="0"`.

---

## functools: memoization and custom order

### @cache and @lru_cache

`@cache` (3.9+) is an unbounded `@lru_cache` — the one-line memoizer that turns exponential recursion into DP (the workhorse of ch. [14](../part-2-coding/14-dynamic-programming.md)):

```python
from functools import cache

@cache
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)
```

Time becomes O(distinct states × work per state); space O(states) plus recursion depth.

**The unhashable-argument limitation:** cached functions hash their arguments, so you cannot pass lists/dicts. The standard pattern — close over the data, **pass indices**:

```python
def longest_common_subsequence(a: str, b: str) -> int:
    @cache
    def dp(i: int, j: int) -> int:
        if i == len(a) or j == len(b):
            return 0
        if a[i] == b[j]:
            return 1 + dp(i + 1, j + 1)
        return max(dp(i + 1, j), dp(i, j + 1))
    return dp(0, 0)            # O(len(a)·len(b)) time and space
```

Defining the cached function *inside* the solver also gives each call a fresh cache. If you cache at module level instead, call `fib.cache_clear()` between test cases to avoid cross-test leakage — worth mentioning; it shows you know the cache is real state.

### cmp_to_key: when key= can't express the order

Some orderings are defined by *comparison between two items*, not by a per-item key. Classic: Largest Number (LC 179) — order strings so concatenation is maximal:

```python
from functools import cmp_to_key

def largest_number(nums: list[int]) -> str:
    s = list(map(str, nums))
    def cmp(a: str, b: str) -> int:
        if a + b > b + a: return -1        # a should come first
        if a + b < b + a: return 1
        return 0
    s.sort(key=cmp_to_key(cmp))
    result = "".join(s)
    return "0" if result[0] == "0" else result   # handle [0, 0] -> "0"
```

Trace `[10, 2]`: compare `"102"` vs `"210"` → `"2"` first → `"210"`. Correct.

### reduce — sparingly

```python
from functools import reduce
reduce(lambda x, y: x ^ y, [4, 1, 2, 1, 2])    # 4 — XOR-fold (Single Number, LC 136)
```

Fine for folds like XOR/gcd across a list, but an explicit loop is usually clearer in an interview — readability is part of your score.

---

## math: the six you actually use

```python
import math

math.gcd(12, 18)       # 6      (gcd of absolute values; gcd(0, x) == abs(x))
math.lcm(4, 6)         # 12     (3.9+)
math.comb(52, 5)       # 2598960 — exact n-choose-k, no float error
math.isqrt(10**18)     # 10**9 exactly; int(math.sqrt(n)) can be OFF for big ints
math.log2(1 << 20)     # 20.0  (float — for exact powers prefer bit tricks, ch. 16)
math.prod([2, 3, 4])   # 24
math.inf               # same object semantics as float("inf")
```

`isqrt` deserves the callout: `math.sqrt` goes through a 53-bit float, so for n beyond ~2⁵³ the rounded result can be wrong. `isqrt` is exact for any int — use it for "is this a perfect square" and binary-search-on-squares problems.

---

## Sorting mastery

Sorting is the most common first move in interviews; own every detail.

### sorted vs .sort

```python
top = sorted(nums, reverse=True)   # NEW list, works on any iterable
nums.sort()                        # in place, lists only, returns None
bad = nums.sort()                  # bad is None — the classic chaining bug
```

Both are Timsort: **stable**, O(n log n) worst case, O(n) auxiliary space, and *adaptive* — nearly-sorted input runs close to O(n). "Python's sort is Timsort — stable, adaptive on nearly-sorted data" is a one-liner worth saying when relevant.

### key= patterns

```python
events.sort(key=lambda e: (e[0], e[1]))      # primary, then secondary (tuple key)
players.sort(key=lambda p: (-p[1], p[0]))    # numeric DESC, then string ASC — negate!
words.sort(key=len)                          # any callable
```

Negation only works for numbers. For "string descending + something ascending" you cannot negate a string — use the stability trick below or `cmp_to_key`.

### Exploiting stability: the multi-pass sort

Stable means equal keys keep their relative order. So you can sort by the **secondary key first, then the primary**, and the secondary order survives within primary ties:

```python
rows.sort(key=lambda r: r.name)     # pass 1: secondary (ascending name)
rows.sort(key=lambda r: -r.score)   # pass 2: primary (descending score)
# result: score desc; ties broken by name asc — including string/number mixes
# that a single tuple key can't express
```

Two O(n log n) passes are still O(n log n). Explaining *why* this works (stability) is cheap senior signal.

---

## Strings

### Immutability and the join rule

Python strings are immutable — every `s += piece` builds a brand-new string, so concatenation in a loop is O(n²) worst case. The idiom: **collect in a list, join once** — O(n) total:

```python
parts = []
for token in tokens:
    parts.append(token.upper())
result = " ".join(parts)
```

(CPython sometimes optimizes `s += t` in place, but that's an implementation detail — never rely on it, and never claim `+=` in a loop is linear.)

### The methods that earn their keep

```python
s.split()            # on any whitespace runs, no empties: " a  b ".split() == ['a','b']
s.split(",")         # on a delimiter, KEEPS empties: "a,,b".split(",") == ['a','','b']
s.strip()            # also lstrip/rstrip; accepts a char set: "xxhixx".strip("x")
s.startswith(p), s.endswith(p)
s.find(t)            # index or -1;  s.index(t) raises ValueError instead
s.count(t)           # non-overlapping occurrences
s.lower(), s.isdigit(), s.isalpha(), s.isalnum()
f"{name}: {score:.2f}"                  # f-strings for output formatting
```

The `split()` vs `split(",")` empty-string difference is a real bug source in parsing problems (LC 165, LC 68).

### ord/chr letter math

```python
idx = ord(ch) - ord("a")        # 'a'->0 ... 'z'->25
ch = chr(ord("a") + idx)
is_letter_shift = (ord(c) - ord(s)) % 26   # cyclic distance, Caesar-style problems
```

### Character counting: array-of-26 vs Counter

```python
freq = [0] * 26
for ch in word:
    freq[ord(ch) - ord("a")] += 1
key = tuple(freq)               # hashable — the Group Anagrams (LC 49) bucket key
```

Trade-off to state: the array is O(1) space with tiny constants but assumes a fixed alphabet; `Counter(word)` handles arbitrary characters and reads more clearly. For sorting-free anagram keys, `tuple(freq)` beats `"".join(sorted(word))` — O(n) vs O(n log n) per word.

---

## dict and set mastery

### Hashability rules

Keys (and set members) must be hashable:

| Type | Hashable? |
|---|---|
| `int`, `str`, `float`, `bool`, `bytes`, `None` | yes |
| `tuple` | yes **iff all elements are** — `(1, [2])` is not |
| `frozenset` | yes |
| `list`, `dict`, `set` | **no** |

So grid cells are `(r, c)` tuples, board states are tuples of tuples, and unordered key-pairs are `frozenset({a, b})`.

### The core idioms

```python
freq[k] = freq.get(k, 0) + 1              # count without defaultdict
groups.setdefault(key, []).append(item)   # group without defaultdict
d = {}                                     # insertion order is GUARANTEED (3.7+)
```

Insertion order makes dicts double as ordered structures — an LRU cache is a dict plus move-to-end logic; first-unique-character problems can iterate the dict in insertion order. **Sets do not guarantee order** — never depend on set iteration order.

### dict as a sparse grid

When a grid is huge but mostly empty, store only occupied cells:

```python
live = {(1, 2), (2, 3), (3, 1)}                    # set of live cells
neighbor_counts = Counter(
    (r + dr, c + dc)
    for r, c in live
    for dr in (-1, 0, 1) for dc in (-1, 0, 1)
    if (dr, dc) != (0, 0)
)   # Game of Life on an infinite board in 6 lines
```

### Set algebra, used elegantly

```python
a, b = {1, 2, 3}, {2, 3, 4}
a | b        # union        {1, 2, 3, 4}
a & b        # intersection {2, 3}
a - b        # difference   {1}
a ^ b        # symmetric    {1, 4}
set(word) <= set("abc")     # subset test: word uses only allowed letters
required - seen             # what's still missing — often the whole answer
```

Set ops are C-speed and often replace a hand-written loop entirely; `a & b` iterates the smaller set — O(min(len(a), len(b))) average.

---

## Numbers

### Arbitrary-precision integers: no overflow

Python ints grow without bound — `2**200` just works, and `(lo + hi) // 2` cannot overflow. Two integer-overflow bug classes are simply gone. **The senior aside** (say it when mid-computations or products appear):

> "In Java or C++ I'd guard this — `lo + (hi - lo) / 2` for the midpoint, or a 64-bit accumulator for the product. Python ints are arbitrary precision, so it's a non-issue here, at a small constant cost for big-int arithmetic."

One sentence, shows cross-language depth, costs nothing.

### Floor division and modulo with negatives — different from C/Java

Python `//` floors toward **negative infinity**, and `%` takes the **sign of the divisor**:

```python
-7 // 2      # -4   (C/Java integer division gives -3 — truncation toward zero)
-7 % 2       #  1   (C gives -1)
 7 // -2     # -4
 7 % -2      # -1
q, r = divmod(-7, 2)     # (-4, 1) — always satisfies q*2 + r == -7
```

The payoff: for a positive modulus, `x % n` is **always in [0, n)**, so circular indexing never needs a special case:

```python
prev_idx = (i - 1) % n        # i == 0 wraps to n-1, no if-statement
```

The cost: when a problem *specifies* truncation toward zero (Basic Calculator II, LC 227 — see ch. [08](../part-2-coding/08-stacks-and-queues.md)), `//` is wrong for negatives. Exact truncating division:

```python
def trunc_div(a: int, b: int) -> int:
    q = abs(a) // abs(b)
    return q if (a >= 0) == (b >= 0) else -q     # trunc_div(-7, 2) == -3
```

(`int(a / b)` also truncates but routes through a float — unsafe for huge ints.)

### Floats: handle with gloves

- Never compare floats with `==`; never use floats as dict/set keys.
- `float("inf")` / `float("-inf")` are the standard sentinels for min/max initialization.
- When a ratio must be an exact key — slopes in Max Points on a Line — store a **reduced fraction**, not a float:

```python
import math

def norm_slope(x1, y1, x2, y2):
    dx, dy = x2 - x1, y2 - y1          # caller handles coincident points (g == 0)
    g = math.gcd(dx, dy)               # gcd of absolute values, always >= 0
    dx, dy = dx // g, dy // g
    if dx < 0 or (dx == 0 and dy < 0): # canonical sign: (1,-2) and (-1,2) unify
        dx, dy = -dx, -dy
    return (dx, dy)                    # exact, hashable
```

---

## Truthiness & mutability traps

### Truthiness

Empty collections, `0`, `0.0`, `""`, and `None` are all falsy. `if not lst:` is the idiomatic empty-check — but when `None` and empty mean *different* things (e.g., "no list provided" vs "empty list"), test identity explicitly: `if lst is None:`.

### The `or`-default trap

```python
timeout = user_timeout or 30     # BUG: user_timeout=0 silently becomes 30
timeout = user_timeout if user_timeout is not None else 30   # correct
```

`or` swallows every falsy value — `0`, `""`, `[]` — not just `None`.

### The mutable default argument bug

Defaults are evaluated **once at function definition**, then shared across calls:

```python
def append_to(x, bucket=[]):     # ONE list, created at def time
    bucket.append(x)
    return bucket

append_to(1)     # [1]
append_to(2)     # [1, 2]  — surprise: same list

def append_to(x, bucket=None):   # the standard fix
    if bucket is None:
        bucket = []
    bucket.append(x)
    return bucket
```

This bites for real in recursive helpers with `path=[]` accumulators (ch. [11](../part-2-coding/11-backtracking.md)).

### The `[[0]*n]*m` aliasing bug

```python
grid = [[0] * 3] * 2      # TWO references to ONE row object
grid[0][0] = 1
grid                      # [[1, 0, 0], [1, 0, 0]]  — both "rows" changed

grid = [[0] * 3 for _ in range(2)]     # correct: m distinct rows
```

`[0] * n` itself is fine — ints are immutable so sharing them is harmless. The bug is replicating a reference to a *mutable* row. This is the single most common Python bug in whiteboard DP/grid code; interviewers know to look for it.

### copy vs deepcopy

```python
import copy
a = [[1], [2]]
b = a[:]                  # shallow: new outer list, SAME inner lists (b[0] is a[0])
c = copy.deepcopy(a)      # fully independent clone, O(total size)
```

In interviews you rarely want `deepcopy` — needing it usually hints your design mutates shared state it shouldn't. For backtracking, snapshot with `path[:]` or `list(path)` at record time (shallow is enough for a list of immutables).

---

## Comparisons & identity

```python
x is None                 # identity — the right test for None (also True/False)
a == b                    # value equality — the right test for everything else
```

Never use `is` for numbers or strings — CPython interns small ints and some strings, so `x is 257` can be `True` on one line and `False` on another. `is` is for singletons only.

Tuples and lists compare **lexicographically** — element by element, first difference wins. Exploit it instead of writing comparison logic:

```python
(1, 2) < (1, 3)                          # True
min([(2, "b"), (1, "z"), (1, "a")])      # (1, 'a') — min by first, ties by second
candidate = min(candidates)              # e.g. (distance, name) pairs: nearest, then
                                         # alphabetical — zero custom code
```

Chained comparisons read like math and evaluate each operand once:

```python
0 <= r < rows and 0 <= c < cols          # the bounds check, idiomatic form
```

---

## Iteration idioms

```python
for i, ch in enumerate(s):            ...   # index + value; enumerate(s, start=1)
for a, b in zip(xs, ys):              ...   # stops at the shorter; zip(strict=True)
                                            # raises on length mismatch (3.10+)
for x in reversed(nums):              ...   # O(1)-space reverse VIEW (no copy,
                                            # unlike nums[::-1])
if any(v == target for v in row):     ...   # short-circuits on first hit
if all(x > 0 for x in nums):          ...   # vacuously True on empty input!
best = max(freq, key=freq.get)              # dict key with the largest value
mx = max(nums, default=0)                   # empty-safe (bare max([]) raises)
total = sum(x * x for x in nums)            # generator expression: O(1) space
```

The walrus operator is interview-legal — use it where it genuinely removes duplication, not to show off:

```python
while (line := next(stream, None)) is not None:
    process(line)

if (n := len(nums)) < 2:
    return n
```

---

## Classes, fast

Interview classes are minimal — no properties, no ABCs:

```python
class ListNode:
    def __init__(self, val=0, nxt=None):
        self.val = val
        self.next = nxt
```

**Making objects heapable / sortable:** define `__lt__` and both `heapq` and `sort` work:

```python
class Task:
    def __init__(self, priority, name):
        self.priority = priority
        self.name = name
    def __lt__(self, other):
        return self.priority < other.priority
```

Or let `dataclass` generate the comparisons from field order:

```python
from dataclasses import dataclass, field

@dataclass(order=True)
class Task:
    priority: int
    name: str = field(compare=False)    # exclude from ordering
```

---

## Recursion in Python

CPython's default recursion limit is ~1000 frames. Any recursion whose depth is O(n) with n up to 10⁴–10⁵ will crash:

- **Linked lists** (n up to 10⁵): recursive reversal/traversal — crashes. Iterate.
- **Skewed trees**: "height ≤ n" means a degenerate tree recurses n deep.
- **Deep DP**: memoized recursion on one big index (e.g., `dp(i) -> dp(i-1)`, n = 10⁵).
- **DFS on long path graphs**: a 10⁵-node path is a 10⁵-deep recursion.

You *can* raise the limit:

```python
import sys
sys.setrecursionlimit(300_000)
```

…but say the caveat: this raises Python's *guard*, not the OS thread stack — every frame still consumes real memory, and deep enough recursion can crash the process outright rather than raise a catchable error. The senior answer is: "I'd mention `setrecursionlimit` but convert to iteration."

**The generic conversion recipe** — a recursive DFS becomes a loop over an explicit stack (learn it once here; reused in ch. [09](../part-2-coding/09-trees-and-bsts.md) and [13](../part-2-coding/13-graphs.md)):

```python
def dfs(node):                     # recursive original
    if node is None:
        return
    visit(node)
    for child in node.children:
        dfs(child)

def dfs_iter(root):                # iterative equivalent
    stack = [root]
    while stack:
        node = stack.pop()
        if node is None:
            continue
        visit(node)
        stack.extend(reversed(node.children))   # reversed => visit left-to-right
```

The mapping: call → push, return → pop, "state between recursive calls" → push tuples like `(node, phase)` when you need post-order work. Practice it until mechanical; announcing "n is 10⁵, so I'll write this iteratively to dodge Python's recursion limit" before the interviewer thinks of it is free RRK signal.

---

## Complexity of built-ins — the table to know cold

| Structure | Operation | Time | Notes |
|---|---|---|---|
| `list` | `a[i]`, `a[i] = x` | O(1) | dynamic array |
| `list` | `append`, `pop()` | O(1) amortized | over-allocation (see trivia) |
| `list` | `insert(0, x)`, `pop(0)` | **O(n)** | shifts everything — use `deque` |
| `list` | `x in a` | **O(n)** | linear scan — use a set |
| `list` | `a.sort()` / `sorted` | O(n log n) | Timsort; O(n) auxiliary space |
| `list` | `a[i:j]` slice | O(j−i) time **and space** | it's a copy — memory matters |
| `deque` | append/pop, both ends | O(1) | |
| `deque` | `d[i]` middle indexing | O(n) | not random access |
| `dict`/`set` | get / put / `in` | O(1) average, O(n) worst | worst = pathological collisions; say "average" once, then move on |
| `str` | `s + t` | O(len(s)+len(t)) | new string every time |
| `str` | `"".join(parts)` | O(total length) | the loop-safe way |
| `str` | `t in s` (substring) | O(n·m) worst | fast in practice; not O(1) |
| any | `len(x)` | O(1) | stored, not counted |
| iterable | `min`/`max`/`sum` | O(n) | beware inside loops |
| `heapq` | push / pop | O(log n) | `heapify` is O(n) |

Two rows cause most interview complexity leaks: `x in list` inside a loop (accidental O(n²)) and slices in recursion (`solve(nums[1:])` — O(n) copy per level, O(n²) total and O(n²) allocated memory). Chapter [03](03-complexity-analysis.md) drills both.

---

## Grid idioms

Standard scaffolding for matrix problems (ch. [13](../part-2-coding/13-graphs.md) uses it constantly):

```python
DIRS = [(-1, 0), (1, 0), (0, -1), (0, 1)]          # up, down, left, right
rows, cols = len(grid), len(grid[0])

def in_bounds(r, c):
    return 0 <= r < rows and 0 <= c < cols

for dr, dc in DIRS:
    nr, nc = r + dr, c + dc
    if in_bounds(nr, nc) and grid[nr][nc] == target:
        ...
```

For 8-directional problems, generate: `DIRS8 = [(dr, dc) for dr in (-1,0,1) for dc in (-1,0,1) if (dr, dc) != (0, 0)]`.

The transpose trick:

```python
transposed = list(zip(*grid))     # rows become columns — but rows are now TUPLES
transposed = [list(row) for row in zip(*grid)]   # if you need mutable rows

# rotate 90° clockwise = transpose + reverse each row:
rotated = [list(row)[::-1] for row in zip(*grid)]
```

Say the tuple caveat out loud when you use `zip(*grid)` — assigning into a tuple row is a `TypeError` you don't want to discover mid-trace.

---

## Interview-mode discipline: Python in a bare doc

Without an interpreter, your habits are the compiler. The ones that pay:

- **Indentation is structure.** In a plain doc, pick 2 or 4 spaces and never mix; misaligned blocks are *logic bugs* in Python, not style issues. After editing (inserting a line into a loop), re-check the indent of every touched line.
- **Colons and parens sweep.** After finishing a function, do one deliberate pass: every `def`/`if`/`for`/`while` ends with `:`, every bracket closes. Ten seconds; catches the errors an IDE normally eats.
- **Hand-trace with a variable table.** Maintain it as a comment while tracing:

```python
# trace nums=[3,1,2], k=2
# x    heap        note
# 3    [3]
# 1    [1,3]
# 2    [1,2,3] -> pop -> [2,3]
```

- **Naming:** short conventional names are fine and expected — `lo/hi`, `l/r`, `i/j`, `dp`, `seen`, `freq`, `curr/prev`. Cryptic ones (`a2`, `tmp3`, `flag`) are not. Function names should say what they return: `first_bad(...)`, `can_finish(...)`.
- **Write signatures with type hints** (`def top_k(nums: list[int], k: int) -> list[int]:`) — cheap clarity, and it forces you to pin down the contract before the body.

---

## Senior Python trivia — ready answers

Interviewers sometimes probe language depth, especially if Python is your claimed strength. Twenty-second answers, rehearsed:

**The GIL.** "CPython's Global Interpreter Lock lets only one thread execute Python bytecode at a time. Threads are still great for I/O-bound work — the GIL is released during blocking I/O — but CPU-bound parallelism needs `multiprocessing`, C extensions that release the GIL (NumPy), or a subinterpreter/no-GIL build as those mature. In interviews: threads for I/O, processes for CPU."

**What is a list, really?** "A dynamic array of pointers to objects, over-allocated by a growth factor so `append` is amortized O(1). Index is O(1); insert/delete at the front is O(n) because everything shifts — hence `deque` for queues."

**What is a dict, really?** "An open-addressing hash table. Since 3.6/3.7 it's the 'compact dict': a dense entries array plus a sparse index table — that's why insertion order is preserved and memory is tighter. Average O(1) operations, degrading to O(n) under adversarial collisions."

**Parameter passing.** "Pass-by-object-reference (call-by-sharing): the callee receives a reference to the same object. Mutating the object is visible to the caller; *rebinding* the parameter name isn't. That's why `def f(lst): lst.append(1)` mutates but `lst = []` inside doesn't."

**Generators / `yield`.** "A function with `yield` returns a lazy iterator; state is suspended between `next()` calls. You get O(1) memory over sequences you'd otherwise materialize — that's why `sum(x*x for x in nums)` beats building the list."

**How Python runs.** "CPython compiles source to bytecode (`.pyc`), executed by a stack-based virtual machine — interpreted with a compilation step, plus increasing specialization/JIT-style optimization in recent versions. That's where the constant-factor gap versus C comes from."

**Why are strings immutable?** "So they're hashable and safely shareable — dict keys can't change under the table — and it enables interning. The trade-off is O(n) 'modification,' hence the join idiom."

**Shallow vs deep copy.** "Shallow (`list(a)`, `a[:]`, `copy.copy`) duplicates the outer container but shares inner objects; deep (`copy.deepcopy`) recurses. Most interview bugs blamed on 'copy' are aliasing bugs — two names, one object."

**`__slots__`.** "A class attribute that replaces the per-instance `__dict__` with fixed storage — meaningfully less memory and slightly faster attribute access when you're creating millions of small objects, at the cost of dynamic attributes."

---

## The cheat sheet

The condensed page. You should be able to rewrite this from memory the week of your interview — that's the test of whether this chapter stuck.

```python
# ---- imports (memorize as a block) ----
from collections import deque, Counter, defaultdict
import heapq
import bisect
import math
from functools import cache, cmp_to_key
from itertools import product, permutations, combinations, accumulate, \
                      groupby, chain, pairwise, zip_longest

# ---- the ~15 idioms ----
q = deque([start]); q.append(x); q.popleft()          # 1. BFS queue, O(1) ends
freq = Counter(s); freq.most_common(k)                # 2. counting / top-k
g = defaultdict(list); g[u].append(v)                 # 3. adjacency / grouping
heapq.heappush(h, (key, next(tie), item))             # 4. heap w/ tie-breaker
heapq.heappush(h, -x); top = -heapq.heappop(h)        # 5. max-heap via negation
i = bisect.bisect_left(a, x)                          # 6. first index a[i] >= x
prefix = list(accumulate(nums, initial=0))            # 7. prefix sums: sum(i..j)
                                                      #    = prefix[j] - prefix[i]
@cache                                                # 8. memoized DP on indices
def dp(i, j): ...
arr.sort(key=lambda t: (t[0], -t[1]))                 # 9. tuple key, mixed order
res = "".join(parts)                                  # 10. build strings via list
seen = {(r, c)}                                       # 11. tuple keys for states
x % n                                                 # 12. safe circular index
                                                      #     (non-negative in Python)
grid = [[0] * cols for _ in range(rows)]              # 13. 2-D init (NOT [[0]*c]*r)
0 <= r < rows and 0 <= c < cols                       # 14. bounds check, chained
best = max(items, key=score, default=None)            # 15. key= + empty-safe

# ---- constants ----
INF = float("inf")
DIRS = [(-1, 0), (1, 0), (0, -1), (0, 1)]

# ---- five facts ----
# heapify O(n) · sort O(n log n) stable/adaptive · dict/set avg O(1)
# list: append O(1) amortized, pop(0)/in O(n) · slices copy: O(k) time+space
# recursion limit ~1000 -> iterate for n >= ~10^4 depth
```

---

## Pitfalls & gotchas

- **`[[0]*n]*m`** — m references to one row. Use the comprehension. (The #1 Python whiteboard bug.)
- **Mutable default arguments** (`def f(path=[])`) — one shared object across all calls. Default to `None`, or `field(default_factory=list)` in dataclasses.
- **`x or default`** swallows `0`, `""`, `[]` — use `is None` when falsy values are legal.
- **`defaultdict` reads insert keys.** `if g[k]:` creates `k`; touching missing keys while iterating raises `RuntimeError`. Use `in` / `.get` for reads.
- **`nums.sort()` returns `None`** — `return nums.sort()` returns nothing. `sorted()` returns; `.sort()` mutates.
- **`groupby` needs sorted/grouped input** for global grouping — it only groups *consecutive* equals.
- **Slices copy.** `nums[1:]` in recursion is O(n) per call — pass indices. `s[::-1]` copies; `reversed(s)` doesn't.
- **`list.pop(0)` is O(n).** Any queue built on a list is an accidental O(n²). `deque`.
- **`is` vs `==`:** `is` only for `None`/`True`/`False`; small-int interning makes `is` on numbers randomly "work" until it doesn't.
- **Floats as keys / float `==`** — exact-fraction tuples or integer arithmetic instead.
- **`@cache` on list arguments** — `TypeError: unhashable`. Close over the data; pass indices.
- **Raising `sys.setrecursionlimit` and calling it solved** — the OS stack is still finite; conversion to iteration is the real fix.
- **Forgetting `Counter`/`defaultdict` are still dicts** — all dict methods work on them; you never need to convert back.

## Interview tips

- **Import up front.** Start your solution with the import block from the cheat sheet (trim unused later, or don't — nobody minds). Mid-solution "wait, what's the import" moments break flow.
- **Name the tool and its cost as you reach for it:** "I'll use a deque for O(1) pops from the left," "heapify is O(n), then each pop is O(log n)." You earn the RRK point *while* coding.
- **Flag the non-stdlib line.** If you're about to want `SortedList`, say it's third-party and pick a stdlib plan. Knowing the boundary of the standard library is senior signal.
- **Offer the hand-rolled version.** When you use `heapq`/`bisect`/`itertools`, add: "happy to implement this from scratch if you'd like" — and mean it (chs. [06](../part-2-coding/06-binary-search.md), [10](../part-2-coding/10-heaps-and-priority-queues.md), [11](../part-2-coding/11-backtracking.md) cover the from-scratch versions).
- **Use Python's honesty about its limits.** Recursion depth and constant factors are *your* talking points, volunteered — not gaps for the interviewer to expose.
- **Don't golf.** One-letter everything and nested comprehensions in comprehensions read as showing off and hide bugs. Clear beats clever; you're being scored on communication too.
- **Practice writing Python by hand in a plain doc** — no highlighting, no run button — until indentation, colons, and imports come out right the first time. This is a physical skill; it decays and retrains fast.

## Practice set

Problems chosen to exercise pure Python fluency — parsing, sorting, string building, edge discipline — rather than any one algorithm:

| # | LeetCode problem | What it drills |
|---|---|---|
| 179 | Largest Number | `cmp_to_key`, concatenation ordering, all-zeros edge |
| 68 | Text Justification | `join`, greedy line packing, off-by-one spaces |
| 65 | Valid Number | parsing states, `strip`, flag discipline |
| 8 | String to Integer (atoi) | sign/whitespace/overflow-clamp edges |
| 165 | Compare Version Numbers | `split(".")`, `zip_longest(fillvalue="0")` |
| 6 | Zigzag Conversion | bucket lists + `join`, direction flipping |
| 38 | Count and Say | `groupby` run-length encoding |
| 227 | Basic Calculator II | truncating division with negatives — see ch. [08](../part-2-coding/08-stacks-and-queues.md) |
| 49 | Group Anagrams | `tuple(freq)` dict keys, `defaultdict(list)` |
| 692 | Top K Frequent Words | `Counter` + heap with (−count, word) tie-breaking |

Do these early — they build the finger-memory everything in part 2 stands on.

---

[⬅ README](../README.md) · [Next: 03 — Complexity Analysis ➡](03-complexity-analysis.md)
