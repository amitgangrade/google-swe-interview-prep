# 10. Heaps & Priority Queues

A heap is what you reach for when a problem repeatedly asks "give me the current best item" — smallest, largest, closest, earliest-ending — while items keep arriving. That covers a huge slice of interviews: top-k selection, merging k sorted streams, streaming medians, and nearly every scheduling/simulation problem. This chapter covers how a binary heap actually works (including the O(n) heapify argument interviewers probe), the full `heapq` API with its sharp corners, and the four heap patterns that account for essentially every heap problem you will see.

---

## Heap mechanics in five minutes

### A complete binary tree living in an array

A binary heap is a *complete* binary tree — every level full except possibly the last, which fills left to right. Completeness lets us store it in a flat array with zero pointers:

- node at index `i` → children at `2i + 1` and `2i + 2`; parent at `(i - 1) // 2`
- the last node with a child is at index `n // 2 - 1`

The **min-heap property**: every parent ≤ its children. That is the *only* ordering guarantee — siblings are unordered and the array is *not* sorted. `heap[0]` is the minimum; the second-smallest is one of `heap[1]`/`heap[2]`, nothing more specific. Height is `⌊log₂ n⌋`, which is where every log factor below comes from.

### Sift up and sift down

Two repair moves maintain the property, each walking one root-to-leaf path → O(log n), O(1) space. **Push** appends at the end (keeps the tree complete) and *sifts up*: swap with the parent while smaller than it. **Pop** swaps the root with the last element, removes it, and *sifts down* the new root:

```python
def sift_down(a: list[int], i: int, n: int) -> None:
    while (child := 2 * i + 1) < n:
        if child + 1 < n and a[child + 1] < a[child]:
            child += 1                        # pick the smaller child
        if a[i] <= a[child]:
            return
        a[i], a[child] = a[child], a[i]
        i = child
```

You'll use `heapq` in interviews, but "implement a heap" is a real warm-up question — be able to produce this plus the three-line sift-up on demand.

### Why heapify is O(n), not O(n log n) — a senior aside

Building a heap from n existing items does *not* need n pushes. Bottom-up heapify runs `sift_down` on every internal node from the last parent back to the root (`for i in range(n // 2 - 1, -1, -1)`). The lazy analysis — n nodes × O(log n) — is true but not tight: a sift-down costs O(*that node's height*), and almost all nodes sit near the bottom. A complete tree has at most `⌈n / 2^(h+1)⌉` nodes at height h, so total work is

```
Σ (h = 0 → log n)  n / 2^(h+1) · O(h)  =  O(n · Σ h / 2^h)  =  O(2n)  =  O(n)
```

since the series `Σ h/2^h` converges to 2. Intuition: half the nodes are leaves and cost nothing; only one node can pay the full log n. Contrast n pushes, where every element can travel the *full* height → Θ(n log n). "Build a heap from n items — cost?" is a classic Google probe: answer "heapify, O(n), sum-of-heights argument" and be ready to sketch the series.

---

## `heapq`: the whole API, including the corners

Python's `heapq` operates on a plain `list` and is **min-heap only** — no heap class, no max-heap flag, no decrease-key. Each gap has a standard idiom you must know cold.

### The core operations

```python
import heapq

h: list[int] = []
heapq.heappush(h, 5)         # O(log n)
smallest = h[0]              # peek — O(1)
smallest = heapq.heappop(h)  # O(log n)

lst = [5, 1, 8, 3]
heapq.heapify(lst)           # in place, O(n); returns None (like list.sort)
```

### `heappushpop` vs `heapreplace`

Both fuse a push and a pop into one sift, but in opposite orders — and the difference matters:

```python
h = [3, 5, 8]
heapq.heappushpop(h, 1)  # push THEN pop → returns 1; heap untouched
heapq.heapreplace(h, 1)  # pop THEN push → returns 3 (old min); heap [1, 5, 8]
```

`heappushpop` when the newcomer might not deserve a slot (bounded top-k); `heapreplace` when the root must go regardless (k-way merge advancing a stream).

### `nlargest` / `nsmallest` (with `key=`) and `heapq.merge`

```python
heapq.nlargest(3, nums)                                   # 3 biggest, descending
heapq.nsmallest(2, points, key=lambda p: p[0]**2 + p[1]**2)
heapq.nlargest(k, counts.keys(), key=counts.get)

merged = heapq.merge([1, 4, 7], [2, 5], [3, 6])           # lazy → 1,2,3,4,5,6,7
heapq.merge(*runs, key=lambda r: r.ts)                    # external-sort merge step
```

`nlargest`/`nsmallest` stream the input through a bounded heap: O(n log k) time, O(k) space; k = 1 degrades to `min`/`max`, k ≥ n to a sort. Using them is fine *if* you can explain the internals — expect the follow-up. `heapq.merge` lazily k-way merges sorted iterables in O(N log k) with O(k) memory.

### Min-heap only: building a max-heap

The idiom is **negation**: push `-x`, negate on the way out; for tuples negate the key component: `(-count, ch)`. Negation needs numbers — for strings or other keys, wrap in a comparison-inverting class:

```python
class Rev:
    def __init__(self, v): self.v = v
    def __lt__(self, other): return other.v < self.v   # reversed
```

Simplest negation drill: Last Stone Weight (LC 1046) — heapify the negated list, pop the two largest, push back the negated difference.

### Tuples, tie-breaking, and non-comparable payloads

Heap entries are compared with `<`; tuples compare lexicographically. `(priority, payload)` works — until two priorities tie and Python tries to compare payloads. If the payload is a `ListNode` or `dict`, you get `TypeError: '<' not supported`. Fix: a monotonically increasing counter between key and payload, so comparison resolves before touching the payload:

```python
from itertools import count

tie = count()
heapq.heappush(h, (priority, next(tie), task))   # task is never compared
```

This bites constantly in Merge k Sorted Lists (below) and any Dijkstra with rich state. Know the failure mode *and* the fix.

### No decrease-key: the lazy-deletion idiom

Textbook priority queues support decrease-key (Dijkstra needs it) and arbitrary delete; `heapq` supports neither. The Pythonic answer is **lazy deletion**: never edit an entry — push the new, better one, and discard stale entries when they surface at the top.

Form 1 — *stale-check on pop*, the version [ch. 13's Dijkstra](13-graphs.md) is built on:

```python
import heapq

def dijkstra(graph: dict[int, list[tuple[int, int]]], src: int) -> dict[int, int]:
    dist = {src: 0}
    heap = [(0, src)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist.get(u, float("inf")):
            continue                      # STALE: a better entry was pushed later
        for v, w in graph[u]:
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                heapq.heappush(heap, (nd, v))   # push NEW entry; never edit old
    return dist
```

The heap may hold O(E) entries instead of O(V) — say that memory-for-simplicity trade out loud; it's the accepted answer.

Form 2 — *deletion counter*, for deleting arbitrary values (sliding-window problems):

```python
from collections import Counter

class LazyHeap:
    """Min-heap supporting remove(x) in O(log n) amortized."""
    def __init__(self) -> None:
        self._heap: list = []
        self._dead = Counter()            # value -> pending removals
        self._n = 0                       # live count; len(self._heap) lies

    def push(self, x) -> None:
        heapq.heappush(self._heap, x)
        self._n += 1

    def remove(self, x) -> None:          # x must currently be in the heap
        self._dead[x] += 1
        self._n -= 1

    def _prune(self) -> None:
        while self._heap and self._dead[self._heap[0]]:
            self._dead[self._heap[0]] -= 1
            heapq.heappop(self._heap)

    def top(self):
        self._prune()
        return self._heap[0]

    def pop(self):
        self._prune()
        self._n -= 1
        return heapq.heappop(self._heap)

    def __len__(self) -> int:
        return self._n
```

Every operation is amortized O(log n): each pushed entry is popped at most once, ever.

---

## Pattern: Top-K

**Recognition cues:** "k largest / smallest / closest / most frequent"; n huge, k small; streaming input; full sorted order not required. **Cost:** O(n log k) time, O(k) space.

**Core idea:** to track the k *largest*, keep a **min**-heap of size k. The inversion trips people up, so internalize the why: the heap holds your k best candidates, and a newcomer only ever needs comparing against the *weakest* of them — exactly what a min-heap exposes at the root in O(1). Newcomer beats root → evict, insert, O(log k). Symmetrically, k smallest → max-heap. Works on streams, since the whole input is never in memory.

### Worked example: Kth Largest Element in an Array (LC 215)

**Paraphrase.** Given an unsorted array and k, return the value that would sit k-from-the-end in sorted order — duplicates count, so kth largest, not kth distinct.

**Reasoning.** Brute force: `sorted(nums)[-k]` — O(n log n) time, O(n) space; a fine opening sentence, not a fine final answer. We don't need total order, only the k biggest → bounded min-heap, O(n log k). If pushed further ("beat n log k?"), quickselect gives average O(n).

**Way 2 — size-k min-heap (the default answer):**

```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    heap = nums[:k]
    heapq.heapify(heap)                    # O(k)
    for x in nums[k:]:
        if x > heap[0]:                    # beats our weakest candidate?
            heapq.heapreplace(heap, x)     # evict weakest, admit x — O(log k)
    return heap[0]                         # weakest of the k best = kth largest
```

Time O(n log k), space O(k); `heapq.nlargest(k, nums)[-1]` is the same in one line. Worth a remark: heapifying all n as a max-heap and popping k times is O(n + k log n) — actually better for large k; the size-k heap wins on space and streaming.

**Way 3 — quickselect:** next subsection; important enough to own one.

**Follow-ups.**
- *"Input is a stream you can't store"* → the size-k heap already handles it (LC 703 below); sort and quickselect cannot.
- *"Many duplicates?"* → heap unaffected; naive quickselect degrades — see three-way partitioning below.
- *"Guaranteed O(n)?"* → median-of-medians pivots; name it, state O(n) worst case, admit nobody writes it in 45 minutes.

### Quickselect — for when the interviewer pushes past the heap

Quickselect reuses quicksort's partition: place a pivot at its final sorted index `p`, then recurse into only the side containing the target index. One side, not two — that turns O(n log n) into expected O(n): random pivots discard a constant fraction per round in expectation, a geometric series `n + n/2 + n/4 + ... ≈ 2n`.

```python
import random

def find_kth_largest(nums: list[int], k: int) -> int:
    target = len(nums) - k                 # kth largest = this sorted index

    def partition(lo: int, hi: int) -> int:
        """Lomuto with random pivot; returns pivot's final index."""
        r = random.randint(lo, hi)
        nums[r], nums[hi] = nums[hi], nums[r]          # park pivot at the end
        pivot = nums[hi]
        store = lo                                     # nums[lo:store] < pivot
        for i in range(lo, hi):
            if nums[i] < pivot:
                nums[store], nums[i] = nums[i], nums[store]
                store += 1
        nums[store], nums[hi] = nums[hi], nums[store]  # pivot to final home
        return store

    lo, hi = 0, len(nums) - 1
    while True:
        p = partition(lo, hi)
        if p == target:
            return nums[p]
        if p < target:
            lo = p + 1
        else:
            hi = p - 1
```

Trace `[3,2,1,5,6,4]`, k=2 → target 4. Pivot 4 → lands at index 3 → lo=4; region `[5,6]`, pivot 6 → p=5 → hi=4; region `[5]` → p=4 = target → 5. Correct.

**Honesty requirements.** Worst case O(n²) — with random pivots that takes adversarial luck, but say it unprompted. Duplicate-heavy inputs degrade Lomuto (equals pile on one side); fix is three-way / Dutch-flag partitioning `< | == | >`. Quickselect **mutates the input** and can't stream — ask if that's acceptable. Guaranteed O(n): median-of-medians; mention, don't implement.

### Worked example: Top K Frequent Elements (LC 347)

**Paraphrase.** Return the k values occurring most often in an array; order among them is free.

**Reasoning.** Count with a hash map; now it's top-k over (value, count) → bounded heap on count, O(n log k). Follow-up insight: *frequencies are bounded by n*, so bucket values by frequency and read buckets high-to-low — O(n), no comparisons. Whenever a sort key has small integer range, suspect bucket/counting sort ([ch. 04](04-arrays-strings-hashing.md)).

```python
from collections import Counter
import heapq

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    counts = Counter(nums)
    return heapq.nlargest(k, counts.keys(), key=counts.get)   # O(n log k)
```

```python
def top_k_frequent_bucket(nums: list[int], k: int) -> list[int]:
    counts = Counter(nums)
    buckets: list[list[int]] = [[] for _ in range(len(nums) + 1)]
    for x, c in counts.items():
        buckets[c].append(x)                 # index = frequency, 1..n
    out: list[int] = []
    for c in range(len(nums), 0, -1):        # highest frequency first
        for x in buckets[c]:
            out.append(x)
            if len(out) == k:
                return out
    return out                               # unreachable for valid k
```

**Complexity.** Heap O(n log k) time; bucket O(n); both O(n) space (the counter dominates).

**Follow-ups.** *"Better than O(n log n)?"* — both already are; justify why bucketing applies. *"Streaming with bounded memory?"* — exact needs the full counter; approximate uses count-min sketch / space-saving — naming them suffices here.

### K Closest Points to Origin (LC 973)

Return the k points nearest the origin. Two details signal seniority: compare **squared** distances (monotone — never call `sqrt`), and since we want k *smallest*, the bounded heap is a **max**-heap via negation:

```python
import heapq

def k_closest(points: list[list[int]], k: int) -> list[list[int]]:
    heap: list[tuple[int, int, int]] = []      # (-dist², x, y)
    for x, y in points:
        d = x * x + y * y
        if len(heap) < k:
            heapq.heappush(heap, (-d, x, y))
        elif d < -heap[0][0]:                  # closer than our farthest keeper
            heapq.heapreplace(heap, (-d, x, y))
    return [[x, y] for _, x, y in heap]
```

O(n log k) time, O(k) space. Distance ties fall through to comparing int coordinates — no tie-break counter needed here. Canonical follow-up: "average O(n)?" → quickselect on squared distance.

### Kth Largest Element in a Stream (LC 703)

Design-flavored: the size-k min-heap *is* the persistent state, and the invariant — "heap holds the k largest seen; root is the answer" — must survive across calls. State it before coding; that's what design-flavored questions grade.

```python
import heapq

class KthLargest:
    def __init__(self, k: int, nums: list[int]):
        self.k = k
        self.heap = nums[:]
        heapq.heapify(self.heap)
        while len(self.heap) > k:
            heapq.heappop(self.heap)          # shrink to the k largest

    def add(self, val: int) -> int:
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]
```

Constructor O(n + (n−k) log n); `add` O(log k); space O(k).

---

## Pattern: K-way merge

**Recognition cues:** "k sorted lists/arrays/streams"; "matrix with sorted rows"; "merge logs from k servers"; "kth smallest across sorted sources." **Cost:** O(N log k) time, O(k) space — vs O(N log N) concatenate-and-sort, and O(k) memory suits huge streams.

**Core idea:** keep exactly one candidate per source in a min-heap — the *frontier*. The global next-smallest must be some source's current head, so pop the min, emit, push that source's next element.

### Worked example: Merge k Sorted Lists (LC 23)

**Paraphrase.** Given k sorted singly linked lists, splice them into one sorted list.

**Reasoning.** Brute force: collect all N values, sort, rebuild — O(N log N), ignoring the given sortedness. The frontier heap gives O(N log k). The classic Python trap: entries can't be bare nodes — `ListNode` has no `__lt__`, so on a value tie the tuple comparison falls through to the nodes and raises `TypeError`. Wedge the list index between value and node.

```python
import heapq

# ListNode(val, next) as defined in ch. 07.

def merge_k_lists(lists: list["ListNode | None"]) -> "ListNode | None":
    heap = [(node.val, i, node) for i, node in enumerate(lists) if node]
    heapq.heapify(heap)                       # O(k)
    dummy = tail = ListNode()
    while heap:
        val, i, node = heapq.heappop(heap)    # global min of all frontiers
        tail.next = node
        tail = node
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))
    return dummy.next
```

**Complexity.** O(N log k) time — each of N nodes passes through a heap of size ≤ k; O(k) auxiliary space (output relinks existing nodes).

**Follow-ups.**
- *"Why the `i`?"* — ties resolve on the index before Python ever compares nodes; `itertools.count()` works too and makes the merge stable.
- *"Without a heap?"* — divide and conquer: merge pairwise in rounds, log k rounds × O(N) = O(N log k), O(log k) stack, better constants; the merge step is [ch. 07](07-linked-lists.md)'s.
- *"Iterables instead of lists?"* — this is exactly `heapq.merge(*sources)`.

### Kth Smallest Element in a Sorted Matrix (LC 378)

n×n matrix, rows and columns sorted ascending; return the kth smallest overall. Treat each *row* as a sorted list, k-way merge, stop after k pops — seeding only `min(k, n)` rows, since the answer can't start below row k:

```python
import heapq

def kth_smallest(matrix: list[list[int]], k: int) -> int:
    n = len(matrix)
    heap = [(matrix[r][0], r, 0) for r in range(min(k, n))]   # (value, row, col)
    heapq.heapify(heap)
    for _ in range(k - 1):
        _, r, c = heapq.heappop(heap)
        if c + 1 < n:
            heapq.heappush(heap, (matrix[r][c + 1], r, c + 1))
    return heap[0][0]
```

O(k log min(k, n)) time, O(min(k, n)) space. Trace `[[1,5,9],[10,11,13],[12,13,15]]`, k=8: pops 1,5,9,10,11,12,13 → top is 13. Correct. Know the alternative: **binary search on the value range**, counting elements ≤ mid with an O(n) staircase walk → O(n log(max−min)) time, O(1) space, independent of k — the "binary search on the answer" pattern from [ch. 06](06-binary-search.md). Heap wins for small k; binary search for huge k. Present both and choose deliberately.

### Worked example: Smallest Range Covering Elements from K Lists (LC 632)

**Paraphrase.** Given k sorted lists, find the smallest interval [a, b] containing at least one element from every list (width first, then smaller a).

**Reasoning.** Any candidate is pinned by one element per list: range = [min, max] of the chosen k. Brute force over combinations is hopeless. The pointer argument: from a current choice, the only move that can possibly *shrink* the range is advancing the list holding the **minimum** — moving anything else can only raise the max. So: min-heap over the k frontiers (k-way merge again), running max on the side, record the best window, advance the min. When any list runs out, stop — no full cover remains.

```python
import heapq

def smallest_range(nums: list[list[int]]) -> list[int]:
    heap = [(lst[0], i, 0) for i, lst in enumerate(nums)]   # (value, list, index)
    heapq.heapify(heap)
    cur_max = max(lst[0] for lst in nums)
    best = [heap[0][0], cur_max]
    while True:
        val, i, j = heapq.heappop(heap)          # current global minimum
        if cur_max - val < best[1] - best[0]:
            best = [val, cur_max]
        if j + 1 == len(nums[i]):                # this list is exhausted
            return best
        nxt = nums[i][j + 1]
        cur_max = max(cur_max, nxt)
        heapq.heappush(heap, (nxt, i, j + 1))
```

Trace `[[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]`: best starts [0,5] (width 5) and tightens to **[20,24]** (width 4) just before list 1 exhausts — the known answer. **Complexity:** O(N log k) time, O(k) space.

**Follow-ups.** *Why is advance-the-min complete?* For each possible minimum value, the algorithm evaluates the tightest available max — every optimal candidate gets scored. *Ties?* Strict `<` keeps the earliest (smallest-a) best, matching the tie rule.

**At Google:** this shape arrives dressed as infra — "k replicas each emit a sorted stream of checkpoint timestamps; find the smallest time window in which every replica reported." Recognizing "one element per sorted source, optimize the spread" as a frontier heap is the transferable skill; it's also the merge under log-structured storage.

---

## Pattern: Two heaps

**Recognition cues:** median or any percentile of a stream; "balance two halves dynamically." **Cost:** O(log n) insert, O(1) query, O(n) space.

**Core idea:** a **max-heap `lo`** for the smaller half, a **min-heap `hi`** for the larger, with two invariants: (1) every element of `lo` ≤ every element of `hi`; (2) sizes differ by at most one (`lo` carries the extra). The median reads off the roots. Any quantile works by fixing a different size ratio (p99 → 99:1).

### Worked example: Find Median from Data Stream (LC 295)

**Paraphrase.** Accept numbers one at a time; return the median of everything seen so far on demand.

**Reasoning.** Brute force: sorted list + `bisect.insort` — the insert's O(n) memmove kills it. One heap gives an extreme, not the middle; but the middle is *the boundary between two halves*, so keep each half in a heap facing the boundary. The subtle part is insertion: the newcomer might belong to either half. The bulletproof dance: push onto `lo`, immediately move `lo`'s max to `hi` (re-establishes invariant 1 unconditionally), then if `hi` outgrew `lo`, move one back. No case analysis, O(1) heap ops per insert.

```python
import heapq

class MedianFinder:
    def __init__(self) -> None:
        self.lo: list[int] = []   # max-heap via negation: smaller half
        self.hi: list[int] = []   # min-heap: larger half

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lo, -num)
        heapq.heappush(self.hi, -heapq.heappop(self.lo))   # enforce lo ≤ hi
        if len(self.hi) > len(self.lo):                    # enforce size rule
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def findMedian(self) -> float:
        if len(self.lo) > len(self.hi):
            return float(-self.lo[0])          # odd count: lo holds the extra
        return (-self.lo[0] + self.hi[0]) / 2  # even count: average the roots
```

Trace: add 1 → lo={1}; add 2 → lo={1}, hi={2}, median 1.5; add 3 → 3 lands in hi, hi outweighs, 2 moves back → lo={1,2}, hi={3}, median 2. Correct throughout.

**Complexity.** `addNum` O(log n); `findMedian` O(1); space O(n).

**Follow-ups (asked nearly every time).**
- *"All numbers in [0, 100]?"* → 101-slot count array; median by walking prefix counts.
- *"99% in [0, 100]?"* → count array plus two overflow lists for outliers.
- *"Sliding window?"* → LC 480, next.

**At Google:** streaming quantiles are daily bread (p50/p99 latency dashboards). Two heaps is the exact version; noting that production uses mergeable sketches (t-digest et al.) is a well-received senior aside.

### Follow-up: Sliding Window Median (LC 480) — outline

Same two heaps, but elements also *leave* → **lazy deletion** (the `LazyHeap` idiom). Outline:

1. Keep `lo`/`hi` plus a `dead` counter and `balance` = live(`lo`) − live(`hi`).
2. Per slide: push the incoming element into the correct heap (compare vs `-lo[0]`); mark the outgoing element dead, adjusting `balance` by which heap it *logically* belongs to — not where tombstones physically sit.
3. Rebalance until `balance ∈ {0, 1}` by moving roots (pruning dead tops first); prune again before reading the median.

Amortized O(log n) per slide, O(n) space including tombstones. Most interviewers accept this description plus working `LazyHeap` mechanics; if asked to code it, build on `LazyHeap` rather than inlining prune logic everywhere.

---

## Pattern: Scheduling and greedy + heap

**Recognition cues:** meetings/tasks/CPUs/machines; "minimum rooms/servers"; "cooldown"; "process in order of X but prefer Y"; simulations where the next event is the earliest/cheapest/most-frequent remaining thing. **Typical cost:** O(n log n) time, O(n) space.

**Core idea:** sort once by one dimension (usually start/arrival), then run a heap keyed on the *other* dimension (end time, duration, profit, count) to make each greedy pick. The exchange arguments *justifying* the greedy live in [ch. 15](15-greedy-and-intervals.md); this is their heap execution.

### Meeting Rooms II (LC 253)

Minimum rooms so no two overlapping meetings share one. Sort by start; min-heap of **end times of rooms in use**. If the earliest-ending room frees before this start, reuse it (pop); either way push this end. Since we pop only when we push, the final heap size is the answer:

```python
import heapq

def min_meeting_rooms(intervals: list[list[int]]) -> int:
    intervals.sort()                          # by start time
    ends: list[int] = []                      # min-heap of active end times
    for start, end in intervals:
        if ends and ends[0] <= start:         # earliest-freeing room is free
            heapq.heappop(ends)               # reuse it
        heapq.heappush(ends, end)
    return len(ends)
```

O(n log n) time, O(n) space. Trace `[[0,30],[5,10],[15,20]]` → heap ends {20,30} → 2. The sweep-line version (sort starts and ends separately) lives in [ch. 15](15-greedy-and-intervals.md) — know both; they're the same counting argument.

### Worked example: Task Scheduler (LC 621)

**Paraphrase.** Tasks are letters; identical letters must be ≥ n slots apart; idle slots allowed. Minimize total slots.

**Reasoning.** The most frequent letter is the bottleneck → schedule most-frequent-available first. Clean formulation: process a **round of n+1 slots** at a time — pop up to n+1 distinct most-frequent tasks (one cooldown window, no conflicts), decrement, re-push survivors. If work remains after a round, the full n+1 slots elapsed (idles included); on the final round only the placed tasks count.

```python
from collections import Counter
import heapq

def least_interval(tasks: list[str], n: int) -> int:
    heap = [-c for c in Counter(tasks).values()]   # max-heap of remaining counts
    heapq.heapify(heap)
    time = 0
    while heap:
        round_counts = []
        for _ in range(n + 1):                     # one cooldown window
            if heap:
                round_counts.append(heapq.heappop(heap))
        for c in round_counts:
            if c + 1 < 0:                          # copies left
                heapq.heappush(heap, c + 1)
        time += (n + 1) if heap else len(round_counts)
    return time
```

Trace `AAABBB`, n=2: rounds place A,B / A,B / A,B → 3 + 3 + 2 = **8** = `A B _ A B _ A B`. Correct.

The **closed-form alternative** — frame layout: the max count m forces m−1 gaps of width n+1, plus one slot per letter tied at m; everything else fills gaps for free, hence the floor:

```python
def least_interval_formula(tasks: list[str], n: int) -> int:
    counts = Counter(tasks)
    m = max(counts.values())
    ties = sum(1 for c in counts.values() if c == m)
    return max(len(tasks), (m - 1) * (n + 1) + ties)
```

**Complexity.** Simulation O(T log 26) ≈ O(T), space O(1); formula O(T), O(1).

**Follow-ups.** *"Return the actual schedule"* → simulation produces it (record letters while popping); formula can't. *"Why the `max`?"* → with many distinct letters the gaps overflow and no idles are ever needed. *"n = 0?"* → both give `len(tasks)`.

### Reorganize String (LC 767)

Rearrange a string so no two neighbors are equal, or return "". Feasibility: any count > ⌈len/2⌉ is impossible (pigeonhole). Greedy: repeatedly pop the **two** most frequent and emit both — emitting in pairs guarantees no immediate repeat and keeps the pigeonhole invariant true for the suffix, so the final leftover is at most one single character.

```python
from collections import Counter
import heapq

def reorganize_string(s: str) -> str:
    counts = Counter(s)
    if max(counts.values()) > (len(s) + 1) // 2:
        return ""
    heap = [(-c, ch) for ch, c in counts.items()]
    heapq.heapify(heap)
    out: list[str] = []
    while len(heap) >= 2:
        c1, ch1 = heapq.heappop(heap)      # most frequent
        c2, ch2 = heapq.heappop(heap)      # runner-up
        out += [ch1, ch2]
        if c1 + 1 < 0:
            heapq.heappush(heap, (c1 + 1, ch1))
        if c2 + 1 < 0:
            heapq.heappush(heap, (c2 + 1, ch2))
    if heap:                                # at most one char, count exactly 1
        out.append(heap[0][1])
    return "".join(out)
```

O(n log 26) = O(n) time, O(1) heap space. Alternative worth naming: counting-sort then fill even indices `0,2,4,...` with the most frequent letter, then odds — O(n), no heap.

### Single-Threaded CPU (LC 1834)

Tasks have (enqueue time, duration); an idle CPU runs the available task with shortest duration, index breaking ties; return execution order. Canonical **event simulation**: sort by arrival, sweep a clock, heap of *currently available* work keyed by the tie-break tuple. The one trap: when idle with nothing available, **jump** the clock to the next arrival — never increment.

```python
import heapq

def get_order(tasks: list[list[int]]) -> list[int]:
    order = sorted(range(len(tasks)), key=lambda i: tasks[i][0])  # by arrival
    heap: list[tuple[int, int]] = []       # (duration, original index)
    out: list[int] = []
    time, i, n = 0, 0, len(tasks)
    while len(out) < n:
        while i < n and tasks[order[i]][0] <= time:    # admit all arrivals
            idx = order[i]
            heapq.heappush(heap, (tasks[idx][1], idx))
            i += 1
        if not heap:
            time = tasks[order[i]][0]      # idle: jump to next arrival
            continue
        dur, idx = heapq.heappop(heap)
        time += dur
        out.append(idx)
    return out
```

O(n log n) time, O(n) space. Trace `[[1,2],[2,4],[3,2],[4,1]]` → run 0 (t=1→3), then 2, then 3, then 1 → `[0,2,3,1]`. The tuple `(duration, index)` encodes the tie-break for free — say so.

### IPO (LC 502)

Start with capital w, run at most k projects; each needs `capital[i]` upfront (not consumed) and pays `profits[i]`. Greedy: among affordable projects always take max profit — capital only ever unlocks more options, so hoarding never helps. Two structures: projects sorted by requirement (locked queue) + max-heap of unlocked profits:

```python
import heapq

def find_maximized_capital(k: int, w: int,
                           profits: list[int], capital: list[int]) -> int:
    projects = sorted(zip(capital, profits))     # locked, cheapest first
    avail: list[int] = []                        # max-heap of unlocked profits
    i = 0
    for _ in range(k):
        while i < len(projects) and projects[i][0] <= w:
            heapq.heappush(avail, -projects[i][1])   # unlock
            i += 1
        if not avail:                            # nothing affordable, ever
            break
        w += -heapq.heappop(avail)               # take the best profit
    return w
```

O((n + k) log n) time, O(n) space — each project is pushed once; the sliding unlock pointer is the same amortization as sorted admission in 1834. Trace k=2, w=0, capital `[0,1,1]`, profits `[1,2,3]`: take 1 → w=1; unlock rest, take 3 → **4**.

### Minimum Cost to Connect Sticks (LC 1167)

Combining sticks a and b costs a+b; merge all into one at minimum cost. Always combine the two smallest — each merge's weight is re-paid inside every later merge containing it, so heavy sticks must merge as few times as possible. This is Huffman tree construction:

```python
import heapq

def connect_sticks(sticks: list[int]) -> int:
    heapq.heapify(sticks)
    cost = 0
    while len(sticks) > 1:
        a, b = heapq.heappop(sticks), heapq.heappop(sticks)
        cost += a + b
        heapq.heappush(sticks, a + b)
    return cost
```

O(n log n) time, O(1) extra space. Recognize "Huffman" → "two smallest via min-heap" and you're done; the exchange-argument proof pattern is [ch. 15](15-greedy-and-intervals.md)'s.

### Minimum Cost to Hire K Workers (LC 857) — outline

**Paraphrase.** Each worker has a quality and a minimum wage; hire exactly k, pay proportionally to quality at one shared rate, meet every minimum. Minimize total pay.

**Reasoning (the whole problem).** The group's rate must be ≥ every member's `wage[i]/quality[i]`, so the rate *is* the group's max ratio, and cost = rate × Σquality. That collapses two constraints into: pick who sets the price, then minimize total quality under it. Sort by ratio ascending and sweep — when worker j is the price-setter, all previous workers are eligible, and we want the smallest qualities among them → **max-heap of qualities** with a running sum, evicting the largest when the pool exceeds k:

```python
import heapq

def mincost_to_hire_workers(quality: list[int], wage: list[int], k: int) -> float:
    workers = sorted(zip(wage, quality), key=lambda t: t[0] / t[1])  # by ratio
    pool: list[int] = []          # max-heap (negated) of qualities in the pool
    qsum = 0
    best = float("inf")
    for w, q in workers:
        heapq.heappush(pool, -q)
        qsum += q
        if len(pool) > k:
            qsum += heapq.heappop(pool)      # pops -q_max → subtracts largest
        if len(pool) == k:
            best = min(best, (w / q) * qsum) # w/q = this worker's ratio (the max)
    return best
```

O(n log n) time, O(k) space. Sanity trace: quality `[10,20,5]`, wage `[70,50,30]`, k=2 → ratios 7, 2.5, 6 → sweep yields 6×25=150 then 7×15=105 → **105.0**, the known answer.

**At Google:** this is the house style for hard greedy — a continuous knob (the rate) plus a discrete pool (which k workers), untangled by sorting on the knob and heaping the pool. Narrating *why* someone's ratio must be the binding constraint is exactly the L5 bar: reasoning about the structure of optimal solutions, not just executing a pattern.

---

## Pitfalls & gotchas

**Algorithmic**

- **Peeking wrong.** Only `heap[0]` means anything; the kth smallest is *not* `heap[k-1]`. Heap order is not sorted order.
- **Min/max inversion.** Top-k *largest* → *min*-heap of size k, and vice versa. If you're draining the heap to find the max, you built the wrong polarity.
- **Missing lazy deletion.** Any heap-plus-removals design (sliding windows, Dijkstra updates) needs tombstones or stale-checks; `heapq` has no O(log n) arbitrary delete.
- **Heap when a sort suffices.** All data up front, processed once → `sort()` is simpler and usually faster. Heaps earn their keep with interleaved insert/extract or streaming.
- **Simulation clocks.** When idle, jump to the next event time (LC 1834); incrementing by 1 turns O(n log n) into O(max_time).

**Python-specific**

- **`TypeError` on tie.** `(key, payload)` explodes when keys tie and payloads aren't comparable. Insert a counter: `(key, next(count()), payload)`. The single most common live heap crash.
- **Mutating heap entries.** Changing a referenced object's sort key silently corrupts heap order. Push a new entry; lazy-delete the old.
- **`heapify` returns `None`** — it works in place, like `list.sort()`. `h = heapq.heapify(lst)` leaves you holding `None`.
- **Negation edge:** works for numbers only; for strings use a `Rev` wrapper, or mix per-field as in `(-count, word)` (count descending, word ascending — exactly Top K Frequent *Words*, LC 692).
- **`heappushpop` vs `heapreplace` swapped** silently drops or duplicates an element — one can return the incoming item, the other never does.
- **Claiming O(n log k) for `nsmallest(k, ...)` when k ≈ n** — it quietly becomes a full sort; fine to use, just state costs accurately.

## Interview tips

- Say the invariant before coding: "min-heap of size k holding the k largest so far; the root is the answer." Most heap bugs are invariant confusion, and stating it recruits the interviewer as a pair-programmer.
- "k sorted anythings" should trigger *frontier heap, O(N log k)* in seconds; "kth largest" should trigger the sort / bounded-heap / quickselect ladder — present all rungs with trade-offs before writing code.
- Know costs cold: push/pop O(log n), peek O(1), heapify O(n) (ready for "why?"), build-by-pushes O(n log n), `nlargest` O(n log k).
- For two-heap problems, write the rebalance as an unconditional round-trip (push lo → move top to hi → maybe move back): three lines, no case analysis, hard to break under pressure.
- If you use a one-liner (`nlargest`, `heapq.merge`), immediately volunteer its complexity and internals — used knowingly it reads as fluency; as a black box it invites a "now implement it" detour.
- Whenever your heap answer is O(n log k), ask aloud whether an O(n) alternative exists — bucket sort for bounded keys (347), quickselect for one-shot selection (215), sweep line for intervals (253). Choosing deliberately between them is L5 behavior.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Kth Largest Element in a Stream (LC 703) | Easy | Size-k min-heap invariant across calls |
| Last Stone Weight (LC 1046) | Easy | Max-heap via negation; pop-two simulation |
| Kth Largest Element in an Array (LC 215) | Medium | Sort vs bounded heap vs quickselect ladder |
| Top K Frequent Elements (LC 347) | Medium | Counter + heap; O(n) bucket-sort alternative |
| K Closest Points to Origin (LC 973) | Medium | Bounded max-heap with squared distances |
| Task Scheduler (LC 621) | Medium | Round simulation vs closed-form frame counting |
| Reorganize String (LC 767) | Medium | Greedy pop-two with pigeonhole feasibility |
| Kth Smallest Element in a Sorted Matrix (LC 378) | Medium | K-way merge on rows; binary-search-on-value alternative |
| Single-Threaded CPU (LC 1834) | Medium | Event simulation: sorted arrivals + availability heap |
| Merge k Sorted Lists (LC 23) | Hard | Frontier heap; tuple tie-breaking with indices |
| Find Median from Data Stream (LC 295) | Hard | Two-heap balance invariants; quantile follow-ups |
| IPO (LC 502) | Hard | Unlock-then-take greedy with two orderings |
| Smallest Range Covering Elements from K Lists (LC 632) | Hard | Advance-the-min argument over k frontiers |
| Minimum Cost to Hire K Workers (LC 857) | Hard | Sort by ratio + max-heap pool; binding-constraint greedy |

---

[⬅ README](../README.md) · [Next: 11 — Backtracking ➡](11-backtracking.md)
