# 15. Greedy & Intervals

A greedy algorithm builds a solution by repeatedly taking the choice that looks best *right now*, never reconsidering. When it works it's beautifully simple; when it fails it fails silently, returning a plausible wrong answer. That gap is exactly what Google interviewers probe: they care less about whether you can code the greedy loop and more about whether you can **argue it's correct** — or notice that it isn't and switch to DP. Intervals are greedy's most common playground (scheduling, merging, sweeping), so they get the second half of this chapter. The meta-skill here is the *exchange argument*: a one-sentence justification for why the locally optimal choice is also globally optimal.

---

## Recognition cues

- "Maximum number of non-overlapping…", "minimum number of X to cover…", "can you reach/complete…" — selection and covering problems.
- Sorting the input by some key makes the right choice obvious at each step (greedy almost always starts with a sort).
- Interval inputs `[start, end]`: merging, overlap counting, room/resource allocation, calendar bookings.
- A DP formulation exists but feels like overkill — greedy is the O(n log n) shortcut *if* you can justify it.

## The greedy mindset: prove it or break it

Before committing to greedy, do one of two things in your head, out loud:

- **Exchange argument (prove it):** assume an optimal solution differs from the greedy one; show you can swap the greedy choice in without making the solution worse. If every greedy choice survives this swap, greedy is optimal. You don't need a formal proof in an interview — one sentence of the exchange idea is what earns the signal.
- **Find a counterexample (break it):** try to construct a small input where the local choice sabotages the global answer. Coin change with coins `{1, 3, 4}` and target `6` is the canonical greedy-fails case (greedy takes `4+1+1=3` coins; optimal is `3+3=2`) — that's why coin change is DP, not greedy.

**At Google:** stating the exchange argument (or the counterexample that rules greedy out) is often worth more than the code. A greedy solution offered without justification reads as "I got lucky"; the same code with "end-sort is safe because the earliest-finishing interval leaves the most room for the rest" reads as mastery.

---

## Greedy classics

### Jump Game (LC 55) and Jump Game II (LC 45) — worked examples

**Jump Game (can you reach the end?).** Track the farthest index reachable so far; if you ever stand at an index beyond that reach, you're stuck.

```python
def can_jump(nums: list[int]) -> bool:
    reach = 0
    for i, jump in enumerate(nums):
        if i > reach:
            return False                   # can't even get to i
        reach = max(reach, i + jump)
    return True
```

O(n) / O(1). The exchange argument: extending `reach` never hurts, and any reachable index is reachable via the greedy frontier.

**Jump Game II (fewest jumps to reach the end)** is the one people botch. It's an implicit BFS: think in **levels**, where level `k` is the set of indices reachable in `k` jumps. Walk the array; `current_end` marks the boundary of the current level, and `farthest` tracks how far the *next* level reaches. When you hit `current_end`, you must take a jump and advance to the next level.

```python
def jump(nums: list[int]) -> int:
    jumps = 0
    current_end = 0                        # right edge of the level reachable in `jumps` steps
    farthest = 0                           # right edge reachable in jumps+1 steps
    for i in range(len(nums) - 1):         # no need to jump from the last index
        farthest = max(farthest, i + nums[i])
        if i == current_end:               # exhausted this level → must jump
            jumps += 1
            current_end = farthest
    return jumps
```

O(n) / O(1). Say "this is BFS on an implicit graph where each index's neighbors are the indices it can jump to; I'm just tracking level boundaries instead of a queue" — that framing is the insight and it connects to [Chapter 13](13-graphs.md).

### Gas Station (LC 134) — worked example

**Problem:** at each station `i` you gain `gas[i]` and spend `cost[i]` to reach the next; find a start index to complete the circuit, or −1.

**Reasoning.** Two facts make it O(n): (1) if total gas < total cost, it's impossible — return −1. (2) Otherwise a valid start exists and is unique-ish; if you run out of fuel somewhere between start `s` and station `i`, then **no** station in `[s, i]` can be a valid start (each earlier start had *at least* as much fuel entering `i` and still failed), so jump the candidate start to `i + 1`.

```python
def can_complete_circuit(gas: list[int], cost: list[int]) -> int:
    if sum(gas) < sum(cost):
        return -1                          # provably impossible
    start, tank = 0, 0
    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:                       # can't reach i+1 from `start`
            start = i + 1                  # …and no station in [start, i] works either
            tank = 0
    return start
```

O(n) / O(1). The "reset the start" argument is the exchange argument in action — be ready to explain *why* skipping the whole failed prefix is safe, because that's the entire problem.

### Partition Labels (LC 763) — worked example

**Problem:** partition a string into the maximum number of pieces so each letter appears in at most one piece.

**Reasoning.** A piece can't end before the last occurrence of any letter it contains. Precompute each letter's last index; sweep, extending the current piece's end to the max last-index seen; when the scan pointer reaches that end, the piece is forced to close.

```python
def partition_labels(s: str) -> list[int]:
    last = {ch: i for i, ch in enumerate(s)}    # last index of each char
    result = []
    start = end = 0
    for i, ch in enumerate(s):
        end = max(end, last[ch])           # this piece must reach at least here
        if i == end:                       # every letter so far is fully contained
            result.append(end - start + 1)
            start = i + 1
    return result
```

O(n) / O(1) (26-letter map). This "extend the frontier, close when you reach it" sweep is the same shape as Jump Game II and the interval-merge below — recognizing the shared skeleton is the point.

### Valid Parenthesis String (LC 678) — worked example

**Problem:** a string of `(`, `)`, and `*` (each `*` is `(`, `)`, or empty); decide if it can be valid.

**Reasoning.** Track a **range** of possible open-paren counts, `[lo, hi]`: `lo` = min opens assuming every `*` closes (or is empty), `hi` = max opens assuming every `*` opens. If `hi` ever goes negative, there are too many `)` even in the best case → invalid. Clamp `lo` at 0 (you can't have negative open parens; a `*` that would drive it below zero is treated as empty). Valid iff `lo` can reach 0 at the end.

```python
def check_valid_string(s: str) -> bool:
    lo = hi = 0                            # range of possible unmatched '(' counts
    for ch in s:
        if ch == "(":
            lo, hi = lo + 1, hi + 1
        elif ch == ")":
            lo, hi = lo - 1, hi - 1
        else:                              # '*': could be ')', '(', or empty
            lo, hi = lo - 1, hi + 1
        if hi < 0:
            return False                   # too many ')' even in the best case
        lo = max(lo, 0)                    # can't drop below zero opens
    return lo == 0
```

O(n) / O(1). Tracking a *range of states* instead of one value is a slick technique worth having in your kit — it also appears in DP problems with uncertainty.

### A few more, briefly

- **Candy (LC 135):** two passes — left-to-right giving more candy than a lower-rated left neighbor, then right-to-left doing the same, taking the max. Each pass enforces one direction of the constraint; the max satisfies both. O(n).
- **Two City Scheduling (LC 1029):** send everyone to city A, then sort by the *savings* of switching to B (`costB - costA`) and switch the cheapest-to-switch half. The sort key *is* the exchange argument — a clean mini-case-study in "sort by the marginal difference."
- **Hand of Straights (LC 846):** repeatedly form groups starting from the smallest remaining card (a `Counter` + sorted keys); if the required consecutive cards aren't available, it's impossible. Smallest-first is forced because the minimum card must start *some* group.
- **Wiggle Subsequence, Assign Cookies (LC 455), Lemonade Change (LC 860):** all "take the obvious local move" greedy warm-ups. **Remove K Digits (LC 402)** and **Boats to Save People (LC 881)** are greedy too but live in [Chapter 08](08-stacks-and-queues.md) and [Chapter 05](05-two-pointers-and-sliding-window.md) respectively.

---

## Intervals — the core toolkit

Almost every interval problem starts with a sort, and the **sort key is the decision**:

- **Merging / overlap detection** → sort by **start**. You process intervals left to right and compare each to the current merged block.
- **Maximum non-overlapping selection** → sort by **end**. Finishing earliest leaves the most room for future picks (the classic activity-selection result).

Two intervals `[a, b]` and `[c, d]` (with `a <= c`) overlap iff `c <= b`. Decide up front whether touching endpoints (`b == c`) count as overlapping — it depends on the problem (a meeting ending at 10 and one starting at 10 usually *don't* conflict) and asking is part of the test.

### Merge Intervals (LC 56) — worked example

Sort by start; walk through, extending the last merged interval when the current one overlaps it, else starting a new block.

```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda iv: iv[0])
    merged = []
    for start, end in intervals:
        if merged and start <= merged[-1][1]:      # overlaps the last block
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged
```

O(n log n) for the sort, O(n) scan. The `max` on the end is essential — a fully-contained interval (`[1, 10]` then `[2, 3]`) must not shrink the block.

### Insert Interval (LC 57) — worked example

Given a sorted, non-overlapping list, insert a new interval. Three phases: copy intervals entirely before the new one, merge all that overlap it into one, then copy the rest.

```python
def insert(intervals: list[list[int]], new: list[int]) -> list[list[int]]:
    result = []
    i, n = 0, len(intervals)
    # Phase 1: intervals ending before `new` starts — no overlap
    while i < n and intervals[i][1] < new[0]:
        result.append(intervals[i]); i += 1
    # Phase 2: absorb every interval overlapping `new`
    while i < n and intervals[i][0] <= new[1]:
        new = [min(new[0], intervals[i][0]), max(new[1], intervals[i][1])]
        i += 1
    result.append(new)
    # Phase 3: the remainder
    while i < n:
        result.append(intervals[i]); i += 1
    return result
```

O(n), single pass, no sort needed (input already sorted). The three-phase structure is worth memorizing as a template.

### Non-overlapping Intervals (LC 435) — worked example, with the proof

**Problem:** minimum intervals to remove so the rest don't overlap. Equivalent to: *keep* the maximum number of non-overlapping intervals (activity selection).

**Reasoning — and the exchange argument you must state.** Sort by **end**. Greedily keep an interval if it starts at or after the last kept interval's end; otherwise drop it. **Why end-sort is optimal:** among intervals competing for the same slot, keeping the one that *finishes earliest* leaves the most room for everything after it — and any optimal solution can be transformed to agree with this choice without reducing the count (swap in the earliest-finishing interval; it can't conflict with anything the replaced one didn't).

```python
def erase_overlap_intervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda iv: iv[1])   # sort by END
    kept_end = -math.inf
    removed = 0
    for start, end in intervals:
        if start >= kept_end:              # no overlap with the last kept
            kept_end = end                 # keep it
        else:
            removed += 1                   # overlaps → remove this one
    return removed
```

O(n log n). **Minimum Number of Arrows to Burst Balloons (LC 452)** is the same algorithm wearing a costume (count the *kept* groups instead of the removed ones) — recognizing the equivalence is the lesson.

### Meeting Rooms II (LC 253) — worked example, two ways

**Problem:** minimum number of rooms to host all meetings (the max number overlapping at any instant). **At Google:** perennial — it's identical to "minimum train platforms" and "maximum concurrent calls."

**Way 1 — min-heap of end times.** Sort by start; keep a heap of the end times of ongoing meetings. For each new meeting, if the earliest-ending ongoing meeting has already finished (`heap[0] <= start`), reuse that room (pop); always push the new end. The heap size is the room count.

```python
import heapq

def min_meeting_rooms(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda iv: iv[0])   # by start
    ongoing: list[int] = []                # min-heap of end times
    for start, end in intervals:
        if ongoing and ongoing[0] <= start:
            heapq.heappop(ongoing)         # a room freed up — reuse it
        heapq.heappush(ongoing, end)
    return len(ongoing)
```

**Way 2 — two-pointer sweep of sorted starts and ends.** Sort starts and ends separately; sweep: each start that occurs before the next end needs a new room; each end frees one. The running peak is the answer.

```python
def min_meeting_rooms_sweep(intervals: list[list[int]]) -> int:
    starts = sorted(iv[0] for iv in intervals)
    ends = sorted(iv[1] for iv in intervals)
    rooms = peak = 0
    e = 0
    for s in starts:
        while ends[e] <= s:                # meetings that ended by time s free their rooms
            rooms -= 1
            e += 1
        rooms += 1
        peak = max(peak, rooms)
    return peak
```

Both are O(n log n). Knowing *both* — and that they're the same idea (the sweep is the heap made explicit) — is a strong signal. The heap version generalizes to "which specific room" questions; the sweep generalizes to the sweep-line technique below.

### More interval problems, briefly

- **Meeting Rooms (LC 252):** just detect *any* overlap — sort by start, check adjacent pairs.
- **Interval List Intersections (LC 986):** two sorted lists, two pointers; the intersection of `A[i]` and `B[j]` is `[max(starts), min(ends)]` when non-empty; advance the pointer with the smaller end.
- **Employee Free Time (LC 759) — outline:** flatten all intervals, sort by start, merge; the *gaps* between merged blocks are the common free time. A merge-then-find-gaps composition.
- **My Calendar I (LC 729):** keep booked intervals sorted; `bisect` to find the neighbor and check overlap in O(log n) per booking. My Calendar III (max concurrent over time) escalates to a sweep-line or a segment tree ([Chapter 17](17-advanced-topics-and-design-problems.md)).

---

## Sweep line — the named technique

When you care about a quantity that changes at interval boundaries (how many are active *now*), model each interval as two **events**: `+1` at the start, `-1` at the end. Sort all events by position (with a tie rule you must decide), then sweep, maintaining a running count. The Meeting Rooms II sweep above is the simplest instance; here's the general form.

### Car Pooling (LC 1094) — worked example

**Problem:** a vehicle with `capacity` seats does a sequence of pickups/dropoffs `[passengers, from, to]`; can it serve everyone without exceeding capacity?

Two idiomatic implementations. The **difference array** is cleanest when positions are small integers: add passengers at `from`, subtract at `to`, then prefix-sum and check the running total never exceeds capacity.

```python
def car_pooling(trips: list[list[int]], capacity: int) -> bool:
    delta = [0] * 1001                     # locations bounded by the constraints
    for passengers, start, end in trips:
        delta[start] += passengers         # board
        delta[end] -= passengers           # alight (they're gone by `end`)
    running = 0
    for change in delta:                   # sweep locations in order
        running += change
        if running > capacity:
            return False
    return True
```

O(range + trips). For unbounded coordinates, use the event-list form: create `(position, ±passengers)` events, sort, sweep — O(n log n). **Corporate Flight Bookings (LC 1109)** is a pure difference-array problem (range increments, then one prefix sum) — recognizing "range update + final query" → difference array is the transferable cue ([Chapter 04](04-arrays-strings-hashing.md)).

### The Skyline Problem (LC 218) — worked example, hard

**Problem:** given buildings `[left, right, height]`, output the skyline as a list of "key points" where the outline's height changes. **At Google:** flavored; a genuine test of careful event handling.

**Reasoning.** Sweep left to right over building edges. At each x, the skyline height is the tallest building currently covering x. Model events as `(x, height)`: a **start** event adds a height, an **end** event removes one. Maintain the set of active heights in a max-structure; whenever the current max changes after processing all events at an x, emit a key point. The tricky parts are the tie rules and removals:

- **Tie ordering:** process all events at the same x together; sort so that at equal x, starts come before ends, and among starts the taller first, among ends the shorter first — this prevents spurious points.
- **Removal from a heap:** Python's heap has no delete, so use **lazy deletion** ([Chapter 10](10-heaps-and-priority-queues.md)) — keep a count of heights pending removal and pop them off the top when they surface.

```python
import heapq

def get_skyline(buildings: list[list[int]]) -> list[list[int]]:
    # Split into events; encode starts with negative height so sorting puts taller starts first.
    events = []
    for left, right, height in buildings:
        events.append((left, -height, right))     # start
        events.append((right, 0, 0))              # end marker (height 0)
    events.sort()

    result = []
    live = [(0, math.inf)]                          # max-heap via negatives: (-height, end_x)
    for x, neg_h, right in events:
        while live[0][1] <= x:                      # lazily drop buildings that have ended
            heapq.heappop(live)
        if neg_h:                                   # a start event
            heapq.heappush(live, (neg_h, right))
        cur = -live[0][0]                           # current max height
        if not result or result[-1][1] != cur:      # height changed → key point
            result.append([x, cur])
    return result
```

O(n log n). Don't expect to nail every edge case first try under pressure — the win is explaining the event model, the tie rules, and *why* lazy deletion is needed. Getting the framework and reasoning right outscores a flawless-but-unexplained memorized solution.

---

## Pitfalls & gotchas

**Algorithmic**

- **Assuming greedy works without justification.** The failure is silent. Always state the exchange argument or actively look for a counterexample; if you can't rule greedy out, suspect DP.
- **Wrong sort key:** by start for merging, by end for max-selection. Sorting by the wrong key produces confidently wrong answers.
- **Touching endpoints:** is `[1, 5]` vs `[5, 8]` an overlap? Clarify before coding; it flips `<` to `<=` in your comparisons.
- **Losing contained intervals** in merge (`[1,10]` then `[2,3]`) by assigning the end instead of `max`-ing it.
- **Sweep-line tie rules:** at equal coordinates, the order of `+1`/`-1` events matters (a meeting ending exactly when another starts should usually free the room *first*). Get the tie convention explicit.
- **Jump Game II** coded as O(n²) (re-scanning reachable indices) instead of the O(n) level sweep.

**Python-specific**

- `intervals.sort(key=lambda iv: iv[0])` sorts by start; `key=lambda iv: iv[1]` by end — trivial to swap and easy to get backward under stress. Double-check against your stated strategy.
- `heapq` is a min-heap; for "latest end" or "tallest building" you negate ([Chapter 10](10-heaps-and-priority-queues.md)).
- Difference arrays need bounds that fit the coordinate range; when coordinates are large or sparse, switch to sorted events to avoid a giant array.
- Mutating interval sublists in place (`merged[-1][1] = ...`) aliases the input's lists — fine here, but be aware you're touching caller data; copy if that matters.

## Interview tips

1. **Lead with the justification.** "I'll sort by end and greedily keep the earliest-finishing interval; that's optimal because it leaves maximal room for the rest." Say this *before* coding — it's the graded part.
2. **When unsure greedy is correct, spend 30 seconds hunting a counterexample.** Finding one saves you from a wrong answer; failing to find one builds confidence you can articulate.
3. **Name the sort key as a decision,** not a reflex: "merging, so start-sort" / "selection, so end-sort."
4. **For interval problems, draw the intervals on a number line.** Overlaps, gaps, and the right sort key become visually obvious.
5. **Recognize the shared skeleton** — Jump Game II, Partition Labels, and Merge Intervals all "extend a frontier, close when reached." Pattern-spotting across these is senior-level fluency.
6. **If greedy genuinely can't be justified, pivot to DP out loud** ([Chapter 14](14-dynamic-programming.md)) — recognizing the boundary between the two is itself the signal.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Assign Cookies (LC 455) | Easy | Greedy warm-up, sort + two pointers |
| Lemonade Change (LC 860) | Easy | Local-choice simulation |
| Meeting Rooms (LC 252) | Easy | Overlap detection via start-sort |
| Merge Intervals (LC 56) | Medium | The merge template (start-sort) |
| Insert Interval (LC 57) | Medium | Three-phase insertion |
| Interval List Intersections (LC 986) | Medium | Two-pointer interval intersection |
| Partition Labels (LC 763) | Medium | Frontier-extension sweep |
| Jump Game (LC 55) | Medium | Reachability greedy |
| Jump Game II (LC 45) | Medium | Level-sweep (implicit BFS) |
| Gas Station (LC 134) | Medium | Reset-the-start exchange argument |
| Valid Parenthesis String (LC 678) | Medium | Range-of-states greedy |
| Non-overlapping Intervals (LC 435) | Medium | End-sort activity selection + proof |
| Minimum Arrows (LC 452) | Medium | Same as 435, reframed |
| Meeting Rooms II (LC 253) | Medium | Heap and sweep-line, both |
| Car Pooling (LC 1094) | Medium | Sweep line / difference array |
| Candy (LC 135) | Hard | Two-pass constraint satisfaction |
| Employee Free Time (LC 759) | Hard | Merge-then-find-gaps |
| The Skyline Problem (LC 218) | Hard | Event sweep + lazy-deletion heap |

---

[⬅ README](../README.md) · [Next: 16 — Math & Bit Manipulation ➡](16-math-and-bit-manipulation.md)