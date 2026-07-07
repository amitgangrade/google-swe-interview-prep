# 17. Advanced Topics & Design Problems

This chapter is the high-ROI grab bag that separates strong senior candidates from adequate ones: range-query data structures, string-matching algorithms, the "design a class" problems Google loves, a working knowledge of concurrency primitives, and the coding-round problems that quietly turn into system-design questions. You don't need research-level depth on any of these — you need **recognition and a clean template**: the ability to say "that's a Fenwick tree" or "that's LFU with frequency buckets" and produce workable code. Treat this as breadth insurance for the topics that don't fit the earlier pattern chapters.

---

## Recognition cues

- Interleaved **range queries and updates** on an array → segment tree or Fenwick/BIT.
- Substring search, "repeated substring", rolling comparison → Rabin–Karp or KMP.
- "Design a data structure that supports X and Y in O(1)/O(log n)" → the design canon below.
- Multiple threads, "print in order", producer/consumer, bounded buffer → concurrency primitives.
- "The input doesn't fit in memory", "a stream of…", "top-k over a huge file" → the streaming bridge to system design ([Part 3](../part-3-system-design/18-distributed-systems-fundamentals.md)).

---

## Part I — range-query structures

### The decision table

| Structure | Point update | Range query | Range update | Build | Use when |
|---|---|---|---|---|---|
| Prefix sums | ✗ (O(n) rebuild) | O(1) | ✗ | O(n) | Array is **static** |
| Fenwick / BIT | O(log n) | O(log n) prefix | (with tricks) | O(n) | Point updates + prefix sums |
| Segment tree | O(log n) | O(log n) any assoc. op | O(log n) w/ lazy | O(n) | Range ops, min/max/sum/gcd |
| Sqrt decomposition | O(1) | O(√n) | O(√n) | O(n) | Simpler to code; when log-factor structures are overkill |

The instinct to build: if the array never changes, prefix sums ([Chapter 04](04-arrays-strings-hashing.md)) answer range sums in O(1) — don't reach for a tree. The moment values *update between queries*, prefix sums cost O(n) per update, and you upgrade to a BIT (for sums) or a segment tree (for arbitrary range ops).

### Fenwick tree (Binary Indexed Tree) — worked

A BIT supports point-update and prefix-query in O(log n) using the `i & -i` lowest-set-bit trick ([Chapter 16](16-math-and-bit-manipulation.md)) to walk a implicit tree over the array. It's ~10 lines — memorize them.

```python
class BIT:
    def __init__(self, n: int):
        self.tree = [0] * (n + 1)         # 1-indexed

    def update(self, i: int, delta: int) -> None:
        i += 1                            # to 1-indexed
        while i < len(self.tree):
            self.tree[i] += delta
            i += i & -i                   # jump to the next node covering i

    def prefix_sum(self, i: int) -> int:  # sum of [0, i]
        i += 1
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & -i                   # walk down to the root
        return s

    def range_sum(self, lo: int, hi: int) -> int:
        return self.prefix_sum(hi) - (self.prefix_sum(lo - 1) if lo else 0)
```

**Range Sum Query — Mutable (LC 307)** is the direct drill: build a BIT, `update` on assignment (delta = new − old), `range_sum` on query.

### Segment tree — worked (iterative, sum)

When you need range operations beyond prefix sums (range min/max, range assignment), use a segment tree. The **iterative, size-2n** version is compact and avoids recursion:

```python
class SegmentTree:
    def __init__(self, data: list[int]):
        self.n = len(data)
        self.tree = [0] * (2 * self.n)
        self.tree[self.n:] = data          # leaves in the second half
        for i in range(self.n - 1, 0, -1): # build internal nodes bottom-up
            self.tree[i] = self.tree[2 * i] + self.tree[2 * i + 1]

    def update(self, i: int, value: int) -> None:
        i += self.n
        self.tree[i] = value
        while i > 1:
            i >>= 1
            self.tree[i] = self.tree[2 * i] + self.tree[2 * i + 1]

    def range_sum(self, lo: int, hi: int) -> int:   # inclusive [lo, hi]
        lo += self.n
        hi += self.n + 1
        s = 0
        while lo < hi:
            if lo & 1:                     # lo is a right child → include and move right
                s += self.tree[lo]; lo += 1
            if hi & 1:                     # hi is a right child → include the left sibling
                hi -= 1; s += self.tree[hi]
            lo >>= 1; hi >>= 1
        return s
```

Swap `+` for `min`/`max`/`gcd` to get other range queries — the structure is identical. **Lazy propagation** (for range *updates* like "add 5 to all of [l, r]") is the next tier: store pending updates at internal nodes and push them down only when needed — a 5-line-idea outline is enough for an interview ("defer the update, push it to children on the next touch"); implementing it live is rarely required.

### Count of Smaller Numbers After Self (LC 315) — worked

**Problem:** for each element, count how many elements to its **right** are smaller.

**BIT approach:** iterate right-to-left, coordinate-compress the values into ranks, and for each value query "how many already-seen values have a smaller rank" (a prefix sum), then insert it.

```python
from bisect import bisect_left

def count_smaller(nums: list[int]) -> list[int]:
    ranks = {v: i for i, v in enumerate(sorted(set(nums)))}   # coordinate compression
    bit = BIT(len(ranks))
    result = []
    for x in reversed(nums):
        r = ranks[x]
        result.append(bit.prefix_sum(r - 1) if r else 0)      # count of strictly-smaller seen
        bit.update(r, 1)
    return result[::-1]
```

O(n log n). **The merge-sort alternative** counts the same inversions during the merge step (when an element from the right half is placed before elements remaining in the left half); mention it as the "no extra structure" option. Being able to offer *both* — BIT and merge-sort — is the senior signal.

---

## Part II — string algorithms

### Rabin–Karp — rolling hash

**Problem (Implement strStr, LC 28):** find a pattern in text. The rolling hash lets you slide a window and update its hash in O(1) instead of O(pattern-length) per position, giving O(n + m) average.

```python
def str_str(haystack: str, needle: str) -> int:
    n, m = len(haystack), len(needle)
    if m == 0:
        return 0
    if m > n:
        return -1
    BASE, MOD = 256, (1 << 61) - 1
    high = pow(BASE, m - 1, MOD)          # weight of the leading char
    target = win = 0
    for i in range(m):
        target = (target * BASE + ord(needle[i])) % MOD
        win = (win * BASE + ord(haystack[i])) % MOD
    for i in range(n - m + 1):
        if win == target and haystack[i:i + m] == needle:   # verify on hash match (collisions!)
            return i
        if i < n - m:                     # roll the window forward
            win = ((win - ord(haystack[i]) * high) * BASE + ord(haystack[i + m])) % MOD
    return -1
```

**Collision honesty:** hashes can collide, so you must verify the actual substring on a hash match — that's the `haystack[i:i+m] == needle` check. A double hash (two moduli) makes collisions astronomically unlikely; mention it for adversarial inputs. **Repeated DNA Sequences (LC 187)** and **Longest Duplicate Substring (LC 1044** — binary search the length + rolling hash, **At Google:** flavored hard) build on this.

### KMP — the failure function

KMP finds a pattern in **guaranteed** O(n + m) (no average-case caveat) by precomputing, for each pattern prefix, the length of its longest proper prefix that is also a suffix (the "failure function"). On a mismatch, you jump the pattern back by that length instead of restarting.

```python
def kmp_search(text: str, pattern: str) -> int:
    m = len(pattern)
    lps = [0] * m                         # longest proper prefix-suffix per position
    length = 0
    for i in range(1, m):
        while length and pattern[i] != pattern[length]:
            length = lps[length - 1]      # fall back
        if pattern[i] == pattern[length]:
            length += 1
        lps[i] = length
    j = 0                                 # index into pattern
    for i, ch in enumerate(text):
        while j and ch != pattern[j]:
            j = lps[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == m:
            return i - m + 1
    return -1
```

**The honest interview move:** for plain substring search, say "I'd use `str.find()` in production — here's KMP if you want the algorithm." Reproducing the failure-function construction on demand demonstrates you understand it rather than importing it. The z-function is an alternative with similar power (one-line mention).

---

## Part III — the design-problem canon

**At Google:** "design a data structure" problems are a favorite because they test API thinking, invariant maintenance, and complexity trade-offs in one shot. The recurring technique is **combining two structures** so each operation is fast: a hash map for O(1) lookup plus a list/linked-list/heap for ordering.

### LRU Cache (LC 146)

Covered in full in [Chapter 07](07-linked-lists.md) — hash map + doubly-linked list with sentinels, or `OrderedDict`. The pattern (map for lookup + linked list for recency order) is the template the rest of this section varies.

### LFU Cache (LC 460) — worked outline

**Problem:** evict the **least frequently used** item; break ties by least recently used.

**Structure:** three maps working together — `key → value`, `key → frequency`, and `frequency → ordered set of keys at that frequency` (an `OrderedDict` per frequency to get LRU-within-a-frequency for free). Track `min_freq` so eviction is O(1).

```python
from collections import defaultdict, OrderedDict

class LFUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.val: dict[int, int] = {}
        self.freq: dict[int, int] = {}
        self.buckets: dict[int, OrderedDict] = defaultdict(OrderedDict)
        self.min_freq = 0

    def _bump(self, key: int) -> None:
        f = self.freq[key]
        del self.buckets[f][key]
        if not self.buckets[f]:
            del self.buckets[f]
            if self.min_freq == f:
                self.min_freq += 1        # the last key at min_freq moved up
        self.freq[key] = f + 1
        self.buckets[f + 1][key] = None

    def get(self, key: int) -> int:
        if key not in self.val:
            return -1
        self._bump(key)
        return self.val[key]

    def put(self, key: int, value: int) -> None:
        if self.cap == 0:
            return
        if key in self.val:
            self.val[key] = value
            self._bump(key)
            return
        if len(self.val) >= self.cap:     # evict LRU key in the lowest-frequency bucket
            evict, _ = self.buckets[self.min_freq].popitem(last=False)
            del self.val[evict]; del self.freq[evict]
        self.val[key] = value
        self.freq[key] = 1
        self.buckets[1][key] = None
        self.min_freq = 1                 # a brand-new key always has frequency 1
    # All operations O(1).
```

The `min_freq` bookkeeping is the whole difficulty; walk through why a `put` always resets it to 1 and why a `get` only raises it when the last key leaves its bucket.

### Insert Delete GetRandom O(1) (LC 380) — worked

**Problem:** `insert`, `remove`, and `getRandom` all in O(1).

**Structure:** a dynamic array for O(1) random indexing plus a map `value → index`. The trick for O(1) `remove`: swap the element with the **last** array element, pop, and fix the moved element's index — avoiding the O(n) shift a normal list removal costs.

```python
import random

class RandomizedSet:
    def __init__(self):
        self.items: list[int] = []
        self.index: dict[int, int] = {}

    def insert(self, val: int) -> bool:
        if val in self.index:
            return False
        self.index[val] = len(self.items)
        self.items.append(val)
        return True

    def remove(self, val: int) -> bool:
        if val not in self.index:
            return False
        i = self.index[val]
        last = self.items[-1]
        self.items[i] = last              # move last element into the hole
        self.index[last] = i
        self.items.pop()
        del self.index[val]
        return True

    def get_random(self) -> int:
        return random.choice(self.items)
```

The **swap-with-last-then-pop** idiom is broadly useful — remember it for any "O(1) removal from an array" need. The duplicates variant (LC 381) stores a *set* of indices per value.

### Time-Based Key-Value Store (LC 981) — worked

**Problem:** `set(key, value, timestamp)` and `get(key, timestamp)` returning the value with the largest timestamp ≤ the query.

Since timestamps arrive increasing per key, store an append-only list of `(timestamp, value)` per key and **binary-search** it on `get` ([Chapter 06](06-binary-search.md)).

```python
from bisect import bisect_right
from collections import defaultdict

class TimeMap:
    def __init__(self):
        self.store: dict[str, list[tuple[int, str]]] = defaultdict(list)

    def set(self, key: str, value: str, timestamp: int) -> None:
        self.store[key].append((timestamp, value))     # timestamps increasing → stays sorted

    def get(self, key: str, timestamp: int) -> str:
        arr = self.store[key]
        i = bisect_right(arr, (timestamp, chr(0x10FFFF)))   # first entry strictly after
        return arr[i - 1][1] if i else ""
```

O(1) set, O(log n) get. **Snapshot Array (LC 1146)** is the same shape — store `(snap_id, value)` per index and binary-search on `get(index, snap_id)` — a nice demonstration that "versioned value + binary search on version" is a reusable pattern.

### Iterators — laziness is the senior answer

**Flatten Nested List Iterator (LC 341) — worked.** Given arbitrarily nested lists, implement `next()`/`hasNext()`. The naive approach eagerly flattens everything up front; the senior approach is **lazy** — a stack that unpacks one level only when asked, so it handles huge/infinite structures and doesn't pay for elements never consumed.

```python
class NestedIterator:
    def __init__(self, nested_list):
        self.stack = list(reversed(nested_list))   # top of stack = next to process

    def _prime(self) -> None:
        while self.stack and not self.stack[-1].isInteger():
            nested = self.stack.pop().getList()
            self.stack.extend(reversed(nested))    # expand one level, lazily

    def next(self) -> int:
        self._prime()
        return self.stack.pop().getInteger()

    def has_next(self) -> bool:
        self._prime()
        return bool(self.stack)
```

State the trade-off: eager flattening is simpler but O(total) upfront memory and time; lazy is O(depth) memory and does work only on demand. **Peeking Iterator (LC 284)** (cache one lookahead) and **Zigzag Iterator (LC 281)** (round-robin queues) are cousins.

### Design Tic-Tac-Toe (LC 348) — worked

**Problem:** support `move(row, col, player)` returning the winner, efficiently.

The insight: you don't need to scan the board — maintain per-row, per-column, and two diagonal **counters** that increment for player 1 and decrement for player 2; a magnitude of `n` means a win. O(1) per move, O(n) space.

```python
class TicTacToe:
    def __init__(self, n: int):
        self.n = n
        self.rows = [0] * n
        self.cols = [0] * n
        self.diag = 0
        self.anti = 0

    def move(self, row: int, col: int, player: int) -> int:
        delta = 1 if player == 1 else -1
        self.rows[row] += delta
        self.cols[col] += delta
        if row == col:
            self.diag += delta
        if row + col == self.n - 1:
            self.anti += delta
        if self.n in (abs(self.rows[row]), abs(self.cols[col]),
                      abs(self.diag), abs(self.anti)):
            return player
        return 0
```

### More design problems, briefly

- **Design Hit Counter (LC 362):** a `deque` of timestamps; `getHits` pops entries older than 5 minutes. Follow-up for scale: bucket by second (fixed-size circular array) so memory is bounded regardless of traffic — a direct bridge to rate-limiter design ([Chapter 19](../part-3-system-design/19-system-design-building-blocks.md)).
- **Logger Rate Limiter (LC 359):** a map `message → next-allowed-timestamp`. **At Google:** a warm-up favorite.
- **Design Browser History (LC 1472):** two stacks or an array + current pointer.
- **Design Underground System (LC 1396):** map check-ins, accumulate `(total_time, count)` per route for average travel time.
- **Design In-Memory File System (LC 588) — outline:** a tree of dict nodes (directory → children, file → content); implementation-heavy path parsing. **At Google:** flavored precisely because it's a lot of careful code.
- **Range Module (LC 715) — outline:** maintain sorted disjoint intervals; `bisect` to find affected ranges on add/remove/query. Hard, fiddly interval merging.

---

## Part IV — concurrency-lite

A senior loop sometimes includes a concurrency probe. You need working familiarity with the primitives, not deep systems expertise.

```python
import threading

lock = threading.Lock()         # mutual exclusion; use `with lock:`
sem = threading.Semaphore(3)    # allow up to 3 concurrent holders
cond = threading.Condition()    # wait/notify on a predicate
event = threading.Event()       # one-shot / broadcast signal
```

### Print in Order (LC 1114) — worked (Events)

**Problem:** three methods called on separate threads must execute in order regardless of scheduling. Use events as gates:

```python
import threading

class Foo:
    def __init__(self):
        self.done_first = threading.Event()
        self.done_second = threading.Event()

    def first(self, printFirst) -> None:
        printFirst()
        self.done_first.set()             # unblock second

    def second(self, printSecond) -> None:
        self.done_first.wait()            # block until first completes
        printSecond()
        self.done_second.set()

    def third(self, printThird) -> None:
        self.done_second.wait()
        printThird()
```

### Bounded Blocking Queue (LC 1188) — worked (Condition)

The producer/consumer classic: a `Condition` guards a `deque`; producers wait when full, consumers wait when empty, and each `notify`s the other after changing state.

```python
from collections import deque
import threading

class BoundedBlockingQueue:
    def __init__(self, capacity: int):
        self.q = deque()
        self.cap = capacity
        self.cv = threading.Condition()

    def enqueue(self, element: int) -> None:
        with self.cv:
            self.cv.wait_for(lambda: len(self.q) < self.cap)   # block while full
            self.q.append(element)
            self.cv.notify()              # wake a possible waiting dequeuer

    def dequeue(self) -> int:
        with self.cv:
            self.cv.wait_for(lambda: self.q)                   # block while empty
            item = self.q.popleft()
            self.cv.notify()              # wake a possible waiting enqueuer
            return item
```

`wait_for(predicate)` is the safe idiom — it loops re-checking the condition, avoiding the "spurious wakeup" and "check-then-act race" bugs of a bare `wait()`.

**The GIL honesty paragraph** ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)): CPython's Global Interpreter Lock means Python threads don't run bytecode truly in parallel — they're great for **I/O-bound** concurrency (network, disk) but give no speedup for **CPU-bound** work, where you'd use `multiprocessing` or a native extension. Say this if asked "will threads speed this up?" — it's the expected senior nuance. `asyncio` is the cooperative single-threaded alternative for high-concurrency I/O (event loop, `async`/`await`) — one paragraph of vocabulary is enough.

---

## Part V — the streaming / big-data bridge

Some coding problems are **mini system-design questions**: the data doesn't fit in memory, so you answer at both the algorithm and the architecture level. Recognizing the dual nature is the senior move.

- **Top-K in a file too big for memory:** stream it, maintain a size-k min-heap ([Chapter 10](10-heaps-and-priority-queues.md)) — O(n log k) time, O(k) memory. At true scale, this becomes distributed top-k (per-shard heaps merged), which is a [Part 3](../part-3-system-design/18-distributed-systems-fundamentals.md) conversation.
- **Merge N sorted files:** `heapq.merge` (or a k-way merge heap) streams the merge without loading everything — the external-sort primitive.
- **Moving Average from a data stream (LC 346):** a fixed-size `deque` with a running sum — O(1) per element.
- **Count distinct elements at scale:** an exact `set` works until it doesn't fit; then "I'd use HyperLogLog — it estimates cardinality in ~kilobytes with a few percent error by tracking the maximum leading-zero run of hashed values." A two-sentence intuition is exactly the right depth for a coding round.

Frame these explicitly: "In memory I'd do X; if this is a stream or a cluster, the same idea becomes Y." That bilingual answer — algorithm *and* system — is what an L5 interviewer is listening for, and it's the natural handoff into the system-design chapters.

## Pitfalls & gotchas

**Algorithmic**

- **Reaching for a segment tree when prefix sums suffice** (static array) or a **BIT when a simple counter works** — over-engineering is a negative signal. Match the structure to the update pattern.
- **BIT is 1-indexed** internally — the off-by-one between external 0-indexing and internal 1-indexing is the classic bug; convert explicitly.
- **Rabin–Karp without verification** — hash equality is *not* string equality; always confirm on a match.
- **LFU `min_freq` maintenance** — forgetting to reset it to 1 on insert, or to raise it when a bucket empties, silently breaks eviction.
- **Iterator eagerness** — flattening upfront when the problem rewards laziness; state the trade-off.

**Python-specific**

- `random.choice(list)` is O(1) and needs a list, not a set — that's why GetRandom keeps a backing array.
- Concurrency: always `with lock:`/`with cond:`; a manually acquired lock not released on an exception deadlocks. Prefer `wait_for(predicate)` over bare `wait()`.
- `heapq.merge` returns a lazy iterator — it streams, so it's memory-friendly for external merges.
- Deep recursion in a recursive segment tree can hit the frame limit; the iterative version above avoids it.
- Big-integer hashing (`(1 << 61) - 1` as a modulus) leverages Python's arbitrary precision — a legitimately good choice for rolling hashes.

## Interview tips

1. **Name the structure/algorithm immediately** — "point updates plus prefix sums, that's a Fenwick tree" — then build the template you've drilled. Recognition speed is the whole game here.
2. **For design problems, state the two-structure combo first:** "hash map for O(1) lookup, doubly-linked list for order." The interviewer sees the plan before the code.
3. **Declare each operation's complexity as you specify the API** — these problems are graded on hitting the required bounds (O(1) get, O(log n) update).
4. **Offer laziness and trade-offs** on iterator/streaming problems — it distinguishes senior thinking from a working-but-naive answer.
5. **On concurrency, mention the GIL** proactively when asked about speedup, and use `wait_for` to show you know the race-condition pitfalls.
6. **Speak the streaming problems in both dialects** — in-memory algorithm and at-scale architecture — to bridge naturally toward the design rounds.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Moving Average from Data Stream (LC 346) | Easy | Fixed-window deque + running sum |
| Logger Rate Limiter (LC 359) | Easy | Timestamp map; rate-limit warm-up |
| Design Hit Counter (LC 362) | Medium | Deque + the bucketing follow-up |
| Insert Delete GetRandom O(1) (LC 380) | Medium | Array + index map, swap-pop |
| Time-Based Key-Value Store (LC 981) | Medium | Versioned values + binary search |
| Flatten Nested List Iterator (LC 341) | Medium | Lazy stack iteration |
| Design Tic-Tac-Toe (LC 348) | Medium | O(1) via counters |
| Range Sum Query — Mutable (LC 307) | Medium | Fenwick / segment tree |
| Count of Smaller Numbers After Self (LC 315) | Hard | BIT + coordinate compression |
| LFU Cache (LC 460) | Hard | Frequency buckets + min_freq |
| Longest Duplicate Substring (LC 1044) | Hard | Binary search + rolling hash |
| Range Module (LC 715) | Hard | Sorted disjoint intervals + bisect |
| Print in Order (LC 1114) | Easy | Thread coordination with Events |
| Bounded Blocking Queue (LC 1188) | Medium | Producer/consumer with Condition |

---

[⬅ README](../README.md) · [Next: 18 — Distributed Systems Fundamentals ➡](../part-3-system-design/18-distributed-systems-fundamentals.md)