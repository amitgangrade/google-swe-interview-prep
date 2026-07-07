# 06. Binary Search

Binary search is the highest bug-density-per-line topic in interviews: everyone "knows" it, and a large fraction of candidates still produce an infinite loop or an off-by-one under pressure. This chapter gives you two templates to drill until they're reflexes, one unifying idea (search for the boundary of a monotonic predicate) that solves 90% of variants, and the Google-favorite extensions: rotated arrays, binary search on the *answer space*, peaks, and the median of two sorted arrays. Everything here composes with [Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)'s `bisect` module — know both the library call and the hand-rolled loop.

---

## Recognition cues

- The input is **sorted** (or sorted-with-a-twist: rotated, mountain, two sorted arrays).
- You're asked for a **threshold**: first/last occurrence, smallest value satisfying X, "minimum capacity such that…", "maximum size so that…".
- The constraints scream sublinear: n up to 10⁸+, or "O(log n) expected" ([Chapter 03](../part-1-foundations/03-complexity-analysis.md)'s constraints table).
- You can define a **cheap monotonic yes/no question**: if `pred(x)` is true, it stays true for every larger x. Monotonicity of the predicate — not sortedness of an array — is the real requirement. That's what unlocks "binary search on the answer."

## Template A — exact match (`while lo <= hi`)

For "find the index of `target`, or report absence":

```python
def binary_search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1          # inclusive on both ends
    while lo <= hi:                    # the window [lo, hi] may still hold the answer
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[mid] < target:
            lo = mid + 1               # mid is ruled out — move PAST it
        else:
            hi = mid - 1               # ditto on the other side
    return -1
```

The invariant: the answer, if it exists, is always inside `[lo, hi]`. Both updates *exclude* `mid`, so the window strictly shrinks — no infinite loop is possible. Time O(log n), space O(1).

**A senior aside on `mid`:** in Python `(lo + hi) // 2` cannot overflow — ints are arbitrary-precision. In Java/C/C++ this exact line was a famous real-world bug (it overflowed in the JDK's own binary search for arrays over ~2³⁰ elements); the fix is `lo + (hi - lo) / 2`. Knowing the lore and saying "not an issue in Python, would be in C" is a cheap credibility point.

## Template B — boundary search (`while lo < hi`)

The workhorse. Reframe the question as: **find the leftmost index where a monotonic predicate flips from False to True.**

```
index:  0   1   2   3   4   5   6
pred:   F   F   F   T   T   T   T
                    ^ answer
```

```python
def first_true(lo: int, hi: int, pred) -> int:
    """Smallest x in [lo, hi] with pred(x) True. Returns hi + 1 if none.
    Requires: pred is monotone (False...False True...True)."""
    hi += 1                            # half-open [lo, hi); hi acts as the "no answer" sentinel
    while lo < hi:
        mid = (lo + hi) // 2
        if pred(mid):
            hi = mid                   # mid might BE the answer — keep it in range
        else:
            lo = mid + 1               # mid is definitely not — move past it
    return lo                          # lo == hi == the boundary
```

Why this never loops forever: `mid = (lo + hi) // 2` with `lo < hi` gives `lo <= mid < hi`, so `hi = mid` strictly shrinks the window from the right and `lo = mid + 1` from the left. The one rule to burn in: **`hi = mid` pairs with `lo < hi` and floor division; `hi = mid - 1` pairs with `lo <= hi`.** Mixing the pairings is where the infinite loops live.

Nearly every variant in this chapter is `first_true` with a different predicate:

| Question | Predicate `pred(i)` | Answer |
|---|---|---|
| Lower bound (first ≥ target) | `nums[i] >= target` | boundary index — this *is* `bisect_left` |
| Upper bound (first > target) | `nums[i] > target` | boundary index — this *is* `bisect_right` |
| Last occurrence | first > target | boundary − 1 (check it matches) |
| First bad version (LC 278) | `is_bad(i)` | boundary |
| Smallest feasible capacity | `feasible(c)` | boundary over the *value* range |

`bisect_left(nums, t)` / `bisect_right(nums, t)` are these loops from the standard library. In interviews: use `bisect` when search is a *step* of a bigger solution; hand-write the loop when binary search *is* the problem (and say you'd normally use the library — both signals land).

### Find First and Last Position (LC 34) — worked example

**Problem:** in a sorted array with duplicates, return the first and last index of `target`, or `[-1, -1]`.

**Reasoning.** Two boundary searches: first index with `x >= target` (lower bound) and first index with `x > target` (upper bound); the answer is `[lower, upper - 1]` after verifying `lower` actually holds the target. No special-cased scanning — duplicates are exactly what boundary search is for.

```python
from bisect import bisect_left, bisect_right

def search_range(nums: list[int], target: int) -> list[int]:
    lo = bisect_left(nums, target)
    if lo == len(nums) or nums[lo] != target:
        return [-1, -1]
    return [lo, bisect_right(nums, target) - 1]
```

**Complexity:** O(log n) / O(1). **Follow-ups:** *count occurrences?* — `bisect_right − bisect_left`, no verification branch needed. *Hand-write it?* — produce `first_true` twice with the two predicates above; this is the standard "prove you own the template" escalation.

---

## Rotated sorted arrays

A sorted array rotated at an unknown pivot: `[4,5,6,7,0,1,2]`. The tool: at any `mid`, **at least one half is properly sorted**, and one comparison tells you which. Then check whether the target lies inside that sorted half's range — range checks are only trustworthy on the sorted half.

### Search in Rotated Sorted Array (LC 33) — worked example

**Problem:** find `target`'s index in a rotated sorted array of distinct values, O(log n).

**Reasoning.** Compare `nums[lo]` with `nums[mid]`. If `nums[lo] <= nums[mid]`, the left half is sorted (the rotation point is right of mid); otherwise the right half is. Whichever half is sorted, a simple range test decides whether the target is in it; recurse into the half that could contain it.

```python
def search_rotated(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        if nums[lo] <= nums[mid]:                      # left half sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1                           # target inside the sorted left
            else:
                lo = mid + 1
        else:                                          # right half sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1                           # target inside the sorted right
            else:
                hi = mid - 1
    return -1
```

**Complexity:** O(log n) / O(1). **Follow-ups:**
- *Duplicates (LC 81)?* — When `nums[lo] == nums[mid] == nums[hi]` you can't tell which half is sorted; shrink both ends by one (`lo += 1; hi -= 1`). Worst case degrades to O(n) (e.g. all-equal array with one different element) — say the degradation unprompted; it's the entire point of the variant.
- *Find the rotation point itself?* — That's LC 153 below.

### Find Minimum in Rotated Sorted Array (LC 153)

Boundary thinking: compare `mid` against `hi`. If `nums[mid] > nums[hi]`, the minimum is strictly right of mid; otherwise mid could be it.

```python
def find_min(nums: list[int]) -> int:
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] > nums[hi]:
            lo = mid + 1          # drop is to the right
        else:
            hi = mid              # mid may be the minimum — keep it
    return nums[lo]
```

Why compare against `hi` and not `lo`: an unrotated (fully sorted) array satisfies `nums[mid] < nums[hi]` everywhere and correctly walks to index 0; comparing against `lo` breaks on that case. This is Template B with the predicate "mid is in the final (post-drop) segment."

---

## Binary search on the answer space

The senior-level cluster. No array is searched — you binary-search over *candidate answers*, using a greedy feasibility check as the predicate. The framework, worth stating verbatim in interviews:

1. **Identify monotonicity:** "if capacity c works, every capacity > c works." That sentence is your license to binary search — say it explicitly.
2. **Bounds:** smallest conceivable answer, largest conceivable answer (usually `max(...)` and `sum(...)`-shaped).
3. **Feasibility check:** a greedy O(n) function `works(c)`.
4. Run `first_true` over `[lo, hi]`. Total: O(n log(range)).

### Koko Eating Bananas (LC 875) — worked example

**Problem:** given pile sizes and `h` hours, find the minimum eating speed k (bananas/hour, one pile per hour-slot) to finish everything in time.

**Reasoning.** Faster is never worse ⇒ feasibility is monotone in k. Bounds: 1 and `max(piles)` (eating faster than the largest pile can't help — each hour touches one pile). Check: hours needed at speed k is `sum(ceil(p / k))`.

```python
def min_eating_speed(piles: list[int], h: int) -> int:
    def hours(k: int) -> int:
        return sum((p + k - 1) // k for p in piles)    # integer ceil — no float traps

    lo, hi = 1, max(piles)
    while lo < hi:
        mid = (lo + hi) // 2
        if hours(mid) <= h:
            hi = mid              # feasible — try slower
        else:
            lo = mid + 1          # too slow — must speed up
    return lo
```

**Complexity:** O(n log max(piles)) / O(1). **Follow-ups:** *why is `hi = max(piles)` safe?* — hours at that speed equals `len(piles)`, the floor; going faster can't reduce it (and `h >= len(piles)` is guaranteed/should be clarified). *Why integer ceiling?* — `math.ceil(p / k)` on huge ints can hit float precision; `(p + k - 1) // k` is exact. Saying that unprompted is a Python-fluency signal.

### Split Array Largest Sum (LC 410) — worked example

**Problem:** split an array into k contiguous parts minimizing the largest part-sum.

**Reasoning.** Binary search the *cap*: "can we split into ≤ k parts, each with sum ≤ cap?" Feasibility is monotone in the cap. The check is greedy — pack elements into the current part until the cap would overflow, then start a new part; greedy packing minimizes part count for a given cap, which is exactly what the predicate needs. Bounds: `max(nums)` (every element must fit somewhere) to `sum(nums)` (one part).

```python
def split_array(nums: list[int], k: int) -> int:
    def parts_needed(cap: int) -> int:
        parts, run = 1, 0
        for x in nums:
            if run + x > cap:      # start a new part
                parts += 1
                run = 0
            run += x
        return parts

    lo, hi = max(nums), sum(nums)
    while lo < hi:
        mid = (lo + hi) // 2
        if parts_needed(mid) <= k:
            hi = mid
        else:
            lo = mid + 1
    return lo
```

**Complexity:** O(n log(sum)) / O(1). **Follow-ups:** *the DP alternative?* — O(k·n²) interval DP exists; binary search dominates here, and contrasting them is a strong moment. *Prove the greedy check?* — exchange argument: any valid split can be transformed into the greedy one without increasing part count.

**Same skeleton, different costumes:** Capacity to Ship Packages (LC 1011 — cap = ship capacity, check packs days), Minimum Days to Make Bouquets (LC 1482 — search over days), Kth Smallest Pair Distance (LC 719 — predicate counts pairs via two pointers). **At Google:** answer-space search is a favorite escalation — a problem starts as greedy/simulation, then "n is now 10⁹" forces this reframe. When constraints jump, reach here.

---

## 2D searching — and a famous non-binary-search

**Search a 2D Matrix (LC 74):** rows sorted, each row's first element greater than the previous row's last ⇒ the matrix is one sorted list wearing a costume. Search indices `0..m·n−1`, mapping `mid → (mid // n, mid % n)`. O(log mn).

**Search a 2D Matrix II (LC 240):** rows sorted and columns sorted, but *no* row-to-row guarantee. This is **not** binary-searchable as one list. The right tool is the **staircase walk**: start top-right; if the value is too big step left, too small step down — each comparison permanently eliminates a row or column, so O(m + n).

```python
def search_matrix_ii(matrix: list[list[int]], target: int) -> bool:
    r, c = 0, len(matrix[0]) - 1          # top-right corner
    while r < len(matrix) and c >= 0:
        v = matrix[r][c]
        if v == target:
            return True
        if v > target:
            c -= 1                        # everything below in this column is bigger — drop the column
        else:
            r += 1                        # everything left in this row is smaller — drop the row
    return False
```

The pair is a recognition lesson: sorted-ness must match the *shape* of your search. Interviewers deliberately follow 74 with 240 to see whether you notice the guarantee changed.

## Find Peak Element (LC 162) — worked example

**Problem:** any element strictly greater than its neighbors is a peak; find one in O(log n). The array isn't sorted.

**Reasoning.** No sortedness — so what's the invariant? Compare `nums[mid]` with `nums[mid+1]`. If the sequence is rising there, a peak must exist to the right (the array can't rise forever; the boundary `−∞` guarantees a turnaround). If it's falling, mid itself or something left is a peak. Either way half the range is discarded while *guaranteeing* the kept half contains a peak — binary search powered by an invariant rather than order.

```python
def find_peak_element(nums: list[int]) -> int:
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] < nums[mid + 1]:
            lo = mid + 1          # rising — a peak lies right
        else:
            hi = mid              # falling (or peak) — mid could be it
    return lo
```

`mid + 1` is always in bounds because `lo < hi` forces `mid < hi`. **Complexity:** O(log n) / O(1). **Follow-ups:** *2D peak?* — column-wise variant exists (find max of middle column, recurse toward the larger neighbor); describe, don't implement. *Why is any local answer acceptable?* — the problem asks for *a* peak; clarifying that up front is part of the test. **At Google:** this is a classic because it tests whether you understand binary search as invariant-maintenance, not as "sorted array lookup."

## Median of Two Sorted Arrays (LC 4) — worked, hard

**Problem:** two sorted arrays, sizes m and n; find the median of their union in O(log(min(m, n))).

**Reasoning.** Don't merge (O(m+n)) — *partition*. A median splits the combined data into a left part and right part of known sizes where `max(left) <= min(right)`. Choose a cut `i` in the smaller array `a`; the cut in `b` is forced: `j = half − i` where `half = (m + n + 1) // 2`. The partition is correct exactly when the cross conditions hold: `a[i−1] <= b[j]` and `b[j−1] <= a[i]`. If `a[i−1] > b[j]`, the cut in `a` is too far right — this is *monotone in i*, so binary search on i. Sentinels (±∞) erase every edge case at the array ends.

```python
import math

def find_median_sorted_arrays(a: list[int], b: list[int]) -> float:
    if len(a) > len(b):
        a, b = b, a                       # binary search over the smaller array
    m, n = len(a), len(b)
    half = (m + n + 1) // 2               # size of the combined left part (odd totals lean left)

    lo, hi = 0, m                         # i = how many elements of a go left
    while lo <= hi:
        i = (lo + hi) // 2
        j = half - i
        a_left  = a[i - 1] if i > 0 else -math.inf
        a_right = a[i]     if i < m else  math.inf
        b_left  = b[j - 1] if j > 0 else -math.inf
        b_right = b[j]     if j < n else  math.inf

        if a_left <= b_right and b_left <= a_right:   # valid partition
            if (m + n) % 2:
                return float(max(a_left, b_left))
            return (max(a_left, b_left) + min(a_right, b_right)) / 2
        if a_left > b_right:
            hi = i - 1                    # took too many from a
        else:
            lo = i + 1                    # took too few
    raise ValueError("inputs not sorted")
```

**Complexity:** O(log min(m, n)) / O(1). Learn the *invariant* (equal-size partition + cross conditions), not the code; under pressure you can re-derive from "left part has `half` elements and every left ≤ every right." **Follow-ups:** *kth smallest of two sorted arrays?* — same machinery with `half = k`. *Why search the smaller array?* — keeps `j = half − i` within `[0, n]` automatically and minimizes iterations. **At Google:** appears rarely as a main question but often as the "you finished early" extension; a clean invariant-first explanation outscores memorized code.

---

## Pitfalls & gotchas

**Algorithmic**

- **Infinite loops** come from one mismatch: `lo = mid` with floor division (when `hi = lo + 1`, mid == lo forever). If you ever need `lo = mid`, you must use ceiling division `mid = (lo + hi + 1) // 2` — or better, restructure into the `first_true` shape so you never need it.
- **Template mixing:** `while lo <= hi` with `hi = mid` double-checks forever; `while lo < hi` with `return` inside can exit without checking `lo`. Pick the pairing and stay in it.
- **Wrong bounds on answer-space searches:** off-by-one at the edges (`lo = 1` vs `0`; `hi = max` vs `sum`) silently returns feasible-but-not-minimal answers. Test the predicate at both bounds mentally before running the loop.
- **Duplicates** quietly break "which half is sorted" logic (LC 81) and make exact-match return an arbitrary occurrence — if position matters, boundary-search instead.
- **Unbounded / unknown-size search space** (infinite stream, hidden array size): double `hi` until the predicate flips (`hi = 1; while not pred(hi): hi *= 2`), then binary search `[hi // 2, hi]` — exponential search, O(log answer).
- **Predicate isn't actually monotone:** the search returns garbage with full confidence. Before coding, say the monotonicity sentence; if you can't, binary search is the wrong tool.

**Python-specific**

- `math.ceil(a / b)` goes through floats — exact for small ints, dangerous at 10¹⁸ scale; use `(a + b - 1) // b` or `-(-a // b)`.
- `bisect_left` vs `bisect_right`: left = first position with `x >= target`, right = first with `x > target`. Mixing them up shifts every duplicate-aware answer by the count of duplicates.
- `bisect` on a list you're also inserting into (`insort`) is O(n) per insert — fine for interviews if stated, but don't call the combination O(log n).
- Negative-index accident: `nums[lo - 1]` when `lo == 0` silently reads the last element instead of crashing — Python's negative indexing turns an off-by-one into a wrong answer instead of an error. Guard explicitly (the sentinel pattern above).

## Interview tips

1. **Say the predicate out loud before coding:** "I'm searching for the first index where `x >= target`" or "smallest capacity where the greedy check passes." A named predicate forces the right template and shows the interviewer a plan instead of a gamble.
2. **State the invariant of your window** ("answer always within [lo, hi]") and re-assert it when you update — most binary-search bugs are audible before they're visible.
3. **Trace the 2-element case by hand** (`lo=0, hi=1`) before declaring done; it's where every infinite loop and off-by-one lives.
4. **When constraints jump to 10⁹⁺ or "minimize the maximum" appears, announce the answer-space reframe** — recognizing it fast is precisely the senior signal this topic exists to test.
5. Offer `bisect` where search is incidental, hand-roll where it's the point — and say you're making that choice deliberately.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Binary Search (LC 704) | Easy | Template A, clean |
| First Bad Version (LC 278) | Easy | Template B / first-true in pure form |
| Search Insert Position (LC 35) | Easy | Lower bound = bisect_left |
| Sqrt(x) (LC 69) | Easy | Answer-space search, tiny scale |
| Find First and Last Position (LC 34) | Medium | Lower + upper bounds together |
| Search a 2D Matrix (LC 74) | Medium | Index flattening |
| Search a 2D Matrix II (LC 240) | Medium | The staircase — knowing when NOT to binary search |
| Find Minimum in Rotated Sorted Array (LC 153) | Medium | Boundary vs pivot reasoning |
| Search in Rotated Sorted Array (LC 33) | Medium | Which-half-is-sorted case analysis |
| Search in Rotated Sorted Array II (LC 81) | Medium | Duplicate degradation, honestly stated |
| Find Peak Element (LC 162) | Medium | Invariant-driven search without sortedness |
| Single Element in a Sorted Array (LC 540) | Medium | Parity invariant — a creative predicate |
| Koko Eating Bananas (LC 875) | Medium | Answer-space framework debut |
| Capacity to Ship Packages (LC 1011) | Medium | Answer-space, greedy check |
| Split Array Largest Sum (LC 410) | Hard | Minimize-the-maximum, full framework |
| Median of Two Sorted Arrays (LC 4) | Hard | Partition invariant mastery |

(Time-Based Key-Value Store (LC 981) — `bisect` as a component inside a design problem — lives in [Chapter 17](17-advanced-topics-and-design-problems.md).)

---

[⬅ README](../README.md) · [Next: 07 — Linked Lists ➡](07-linked-lists.md)