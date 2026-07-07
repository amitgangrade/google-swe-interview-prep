# 05. Two Pointers & Sliding Window

Two pointers and sliding windows are the highest-value patterns per hour of prep: they convert quadratic scans into linear ones, they appear constantly at every level of interview difficulty, and — crucially for a Google loop — they force you to articulate *invariants*, which is what separates a candidate who codes a memorized solution from one who can defend why each pointer movement is safe. This chapter builds both families from templates, proves the non-obvious pointer moves (Container With Most Water, Trapping Rain Water, LC 424's stale maximum), and finishes with the monotonic deque, which gets its full treatment here.

---

## Recognition cues

Train these triggers first; everything else in the chapter hangs off them.

| Signal in the problem statement | Reach for |
|---|---|
| Sorted array + "find a pair/triple with sum ..." | Opposite-end two pointers |
| "Remove/compact in place", "return the new length" | Same-direction writer pointer |
| "Partition into three groups / sort 0s,1s,2s" | Dutch national flag |
| Two sorted inputs to combine or compare | Merge pointers |
| Cycle detection, middle of a linked list | Fast/slow pointers ([chapter 07](07-linked-lists.md)) |
| "Longest/shortest/count of **contiguous** subarray or substring" under a constraint | Sliding window |
| "At most K distinct / at most K violations" | Variable window with counts |
| "**Exactly** K" of something countable | `atMost(K) − atMost(K−1)` |
| "Maximum/minimum of every window of size k" | Monotonic deque |
| Subarray **sum** target and values may be negative | *Not* a window — prefix sums + hash map ([chapter 04](04-arrays-strings-hashing.md)) |

That last row is the classic false positive. A window's shrink/grow decisions require monotonicity — growing the window must push the tracked quantity in one known direction. Negative numbers break that for sums; duplicate-count and distinct-count constraints keep it. When in doubt, ask: "if I extend the window, does my constraint metric move monotonically?" If not, no window.

---

## Part I: Two pointers

### Archetype 1: opposite ends

Start pointers at both ends of a *sorted* array and squeeze inward. Each comparison lets you discard one endpoint permanently, so the scan is O(n) — but you must be able to argue *why* the discarded endpoint can never be part of a better answer. That argument is the interview.

```python
def two_sum_sorted(numbers: list[int], target: int) -> list[int]:
    lo, hi = 0, len(numbers) - 1
    while lo < hi:                       # lo == hi would reuse one element
        s = numbers[lo] + numbers[hi]
        if s == target:
            return [lo + 1, hi + 1]      # LC 167 wants 1-based indices
        if s < target:
            lo += 1                      # sum too small: only a bigger lo can help
        else:
            hi -= 1                      # sum too big: only a smaller hi can help
    return []
```

Why discarding is safe: if `s < target`, then `numbers[lo]` paired with *any* element left of `hi` gives an even smaller sum — every remaining partner for `lo` fails, so `lo` is exhausted. Symmetric for `s > target`. **Complexity:** O(n) time, O(1) space (vs. the hash-map version's O(n) space — the reason this variant exists).

**Recognition cues:** input sorted (or sorting is harmless), pair/triple target, "O(1) space" pressure.

#### Worked example: 3Sum (LC 15)

**Problem:** find all *unique* triplets in an array that sum to zero.

**Reasoning.** Brute force is O(n³). Fixing the first element `a` reduces the rest to two-sum: find pairs summing to `−a`. On a sorted array that inner search is the O(n) squeeze above, giving O(n²) total — and sorting (O(n log n)) is absorbed. The real difficulty is **dedupe discipline**: the output must contain no duplicate triplets even when the input has duplicate values. Sorting makes duplicates adjacent, so dedupe = "skip over runs" at each of the three positions: skip repeated anchors, and after recording a hit, skip repeated second and third elements.

```python
def three_sum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    n = len(nums)
    result = []
    for i in range(n - 2):
        if nums[i] > 0:
            break                                  # smallest element positive: no zero triple exists
        if i > 0 and nums[i] == nums[i - 1]:
            continue                               # dedupe the anchor
        lo, hi = i + 1, n - 1
        target = -nums[i]
        while lo < hi:
            s = nums[lo] + nums[hi]
            if s == target:
                result.append([nums[i], nums[lo], nums[hi]])
                lo += 1
                hi -= 1
                while lo < hi and nums[lo] == nums[lo - 1]:
                    lo += 1                        # dedupe the second element
                while lo < hi and nums[hi] == nums[hi + 1]:
                    hi -= 1                        # dedupe the third element
            elif s < target:
                lo += 1
            else:
                hi -= 1
    return result
```

Trace on `[-1, 0, 1, 2, -1, -4]` → sorted `[-4, -1, -1, 0, 1, 2]`: anchor −4 finds nothing; anchor −1 (index 1) finds `[-1, -1, 2]` then `[-1, 0, 1]`; anchor at index 2 is skipped as a duplicate; anchor 0 finds nothing. Output has exactly the two unique triplets.

Note the dedupe placement: second/third-element skips run only *after a hit*. Between hits, the sum comparison already moves pointers correctly; skipping preemptively there would be redundant work, and skipping the anchor with `i > 0` (not unconditionally) preserves the first occurrence of each anchor value — the classic bug is `nums[i] == nums[i + 1]`-style skips that drop legitimate triplets like `[-1, -1, 2]`.

**Complexity:** O(n²) time (n anchors × linear squeeze), O(1) extra space beyond output (sort is in place; Python's Timsort uses O(n) internally — fine to mention).

**Likely follow-ups:**

- *3Sum Closest (LC 16)?* Same skeleton; instead of matching a target, track the sum minimizing `abs(s - target)`. No dedupe needed since you return a sum, not triplets.
- *kSum generalization (LC 18 is k = 4)?* Recurse: fix one element, solve (k−1)Sum on the suffix; base case is the pair squeeze. O(n^(k−1)) with dedupe at every level.
- *Why is sorting acceptable here but not in Two Sum I?* LC 1 returns original indices, which sorting scrambles; LC 15 returns values, so order is free. Knowing *what the output binds to* decides whether you may sort.

#### Worked example: Container With Most Water (LC 11)

**Problem:** given wall heights, choose two walls holding the most water — area = distance × shorter wall.

**Reasoning.** Brute force checks all pairs: O(n²). Start pointers at the extremes: that container has maximum width, so any better container must be taller where it counts. Move which pointer? **Always the shorter one** — and you should be able to prove it. Suppose `height[lo] <= height[hi]`. Any container keeping `lo` but using some `hi' < hi` has strictly smaller width, and its height is still capped by `height[lo]` (the shorter side can't be exceeded by shrinking the other). So every container with left wall `lo` and a nearer right wall is ≤ the one just measured — `lo` is fully exhausted, discard it. This is a dominance/exchange argument; the shorter wall is the binding constraint, so keeping it can never help.

```python
def max_area(height: list[int]) -> int:
    lo, hi = 0, len(height) - 1
    best = 0
    while lo < hi:
        h = min(height[lo], height[hi])
        best = max(best, h * (hi - lo))
        if height[lo] <= height[hi]:
            lo += 1                      # lo is the binding (shorter) wall: exhausted
        else:
            hi -= 1
    return best
```

**Complexity:** O(n) time, O(1) space. Each iteration permanently retires one wall.

**Likely follow-ups:**

- *What about ties (`height[lo] == height[hi]`)?* Moving either is safe — both walls are binding, and the measured area dominates every pair strictly inside. The `<=` handles it without a special case; be ready to say why.
- *Prove no optimal pair is skipped.* Induction on the invariant "the optimal pair has both walls in `[lo, hi]`": the discard argument shows the retired wall belongs to no pair better than one already measured, so the invariant survives every step.
- *Relation to Trapping Rain Water?* Same two-pointer skeleton, different quantity: LC 11 picks two walls and ignores the terrain between; LC 42 integrates water over every cell. Next example.

#### Worked example: Trapping Rain Water (LC 42)

**Problem:** given an elevation map, compute the total water trapped after rain.

**Reasoning.** The per-cell truth: water above cell i is `min(max_left(i), max_right(i)) - height[i]` (never negative). The direct implementation precomputes prefix-max and suffix-max arrays — O(n) time, O(n) space, and a perfectly good first answer; say it. The two-pointer refinement removes the arrays by observing you never need *both* maxima exactly — only the smaller one, and you can know which side is smaller without full information. Maintain `left_max` (max of everything at or left of `lo`) and `right_max` (max at or right of `hi`). **Invariant: when `left_max <= right_max`, the true `min(max_left, max_right)` for position `lo` equals its `left_max`** — because the true right max of any cell at or left of `hi` is at least `right_max >= left_max`. So the cell at the smaller-max side can be settled *now* and the pointer advanced.

```python
def trap(height: list[int]) -> int:
    if not height:
        return 0
    lo, hi = 0, len(height) - 1
    left_max, right_max = height[lo], height[hi]
    water = 0
    while lo < hi:
        if left_max <= right_max:
            lo += 1
            left_max = max(left_max, height[lo])
            water += left_max - height[lo]     # >= 0: left_max includes height[lo]
        else:
            hi -= 1
            right_max = max(right_max, height[hi])
            water += right_max - height[hi]
    return water
```

Trace on `[0,1,0,2,1,0,1,3,2,1,2,1]`: contributions accumulate 0,1,0 from the left, then the right side settles a cell, then the left side adds 1+2+1 across the valley, then the right adds 1 — total 6, the known answer. The update order (move pointer, *then* fold the new cell into the running max, then add) is what guarantees the contribution is never negative.

**Complexity:** O(n) time, O(1) space.

**Likely follow-ups:**

- *The O(n)-space version?* `left[i] = max(left[i-1], height[i])`, mirrored for right; then sum the per-cell formula. Offer it first if the interviewer looks unconvinced by pointer reasoning — correctness is transparent.
- *Monotonic stack version?* Process bars with a decreasing stack; on a taller bar, pop and fill horizontal layers. Same O(n); it generalizes to "next greater element" thinking — see [chapter 08](08-stacks-and-queues.md).
- *2D version (LC 407)?* Water flows over the lowest boundary: min-heap of border cells, pop the lowest, flood inward — Dijkstra-flavored, see [chapter 10](10-heaps-and-priority-queues.md). Knowing the 1D→2D jump exists is a senior differentiator.

### Archetype 2: same-direction writer

One pointer reads every element; a slower pointer marks where the next kept element is written. The invariant: `nums[:write]` is exactly the desired output so far, and `write <= read` always, so nothing unread is ever overwritten.

```python
def remove_duplicates_keep_two(nums: list[int]) -> int:   # LC 80
    write = 0
    for x in nums:                       # read pointer, implicit
        if write < 2 or x != nums[write - 2]:
            nums[write] = x
            write += 1
    return write
```

The condition `x != nums[write - 2]` is the elegant part: in a sorted array, "would writing x create a third copy?" is answerable by looking two slots back *in the output region* — no counters needed, and it generalizes to keep-at-most-k by replacing 2 with k. Trace `[1,1,1,2,2,3]`: writes 1,1, skips the third 1, writes 2,2,3 → first five slots `[1,1,2,2,3]`, returns 5.

The swap-flavored variant keeps relative order while pushing rejects to the back — Move Zeroes (LC 283):

```python
def move_zeroes(nums: list[int]) -> None:
    write = 0
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1
```

Swapping (rather than overwriting) preserves the zeros instead of destroying them; non-zeros keep their relative order because `read` visits them in order and each lands at the next `write` slot. **Complexity for both:** O(n) time, O(1) space.

**Recognition cues:** "in place", "return new length", "stable compaction", "move all X to the end".

### Archetype 3: partition — the Dutch national flag (LC 75)

Three-way partition in one pass: everything < pivot to the left, == pivot in the middle, > pivot to the right. The interview version is Sort Colors (values 0/1/2).

```python
def sort_colors(nums: list[int]) -> None:
    lo, mid, hi = 0, 0, len(nums) - 1
    # Invariant: nums[:lo] == 0s, nums[lo:mid] == 1s,
    #            nums[mid:hi+1] unexamined, nums[hi+1:] == 2s
    while mid <= hi:
        if nums[mid] == 0:
            nums[lo], nums[mid] = nums[mid], nums[lo]
            lo += 1
            mid += 1                     # swapped-in value came from the 1s region: safe to pass
        elif nums[mid] == 1:
            mid += 1
        else:                            # nums[mid] == 2
            nums[mid], nums[hi] = nums[hi], nums[mid]
            hi -= 1                      # do NOT advance mid: the swapped-in value is unexamined
```

The asymmetry is the whole problem: after swapping a 0 leftward, the value received comes from inside the already-classified 1s block (or is `mid` itself), so `mid` advances; after swapping a 2 rightward, the value received comes from the *unexamined* region and must be re-inspected. Advancing `mid` in both branches is the bug every interviewer has seen a hundred times. Loop condition `mid <= hi` (not `<`) — the last unexamined cell still needs classification. **Complexity:** O(n) time, single pass, O(1) space.

**Recognition cues:** exactly three classes, "one pass, constant space", quicksort partition discussions. This partition is also the core of quickselect ([chapter 10](10-heaps-and-priority-queues.md) covers the selection use).

### Archetype 4: merging two sorted sequences

```python
def merge_sorted(a: list[int], b: list[int]) -> list[int]:
    i = j = 0
    out: list[int] = []
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:                 # <= keeps the merge stable
            out.append(a[i]); i += 1
        else:
            out.append(b[j]); j += 1
    out.extend(a[i:])                    # exactly one of these is non-empty
    out.extend(b[j:])
    return out
```

O(m + n) time and space. Two variations matter in interviews: **Merge Sorted Array (LC 88)** merges into `a`'s spare tail capacity — fill *from the back* (largest first, three pointers) so unread elements of `a` are never overwritten; and k-way merging, which replaces the pairwise comparison with a heap ([chapter 10](10-heaps-and-priority-queues.md)). Merge pointers also power "count smaller elements after self"-style problems inside merge sort ([chapter 17](17-advanced-topics-and-design-problems.md)).

**Recognition cues:** two (or k) sorted inputs; "merge", "intersection/union of sorted lists", "median of two sorted arrays" (though that one upgrades to binary search — [chapter 06](06-binary-search.md)).

### Archetype 5: fast/slow pointers

Cycle detection, cycle entry, middle-of-list: one pointer moves 1 step, the other 2. These live naturally on linked lists, so the full treatment — Floyd's algorithm, the entry-point proof, Happy Number, Find the Duplicate Number (LC 287) as a value-graph cycle — is in [chapter 07](07-linked-lists.md). Here, just register the cue: **"detect a cycle / find the repeated element without extra space" → fast/slow.**

---

## Part II: Sliding window

A sliding window is two same-direction pointers bracketing a contiguous region, plus **O(1)-updatable state** describing that region (a sum, a Counter, a max-tracker). The pattern's power is that state updates on entry/exit replace recomputation from scratch — turning O(n·k) or O(n²) scans into O(n).

### Fixed-size windows

Size k is given. Slide by one: add the entering element, remove the leaving one.

```python
def max_window_sum(nums: list[int], k: int) -> int:      # e.g. LC 643 (max average)
    window = sum(nums[:k])
    best = window
    for right in range(k, len(nums)):
        window += nums[right] - nums[right - k]           # enter right, exit right-k
        best = max(best, window)
    return best
```

**Complexity:** O(n) time, O(1) space (or O(alphabet) when the state is a count table). **Recognition cues:** "every window of size k", "any substring of length k", fixed-length constraint stated outright.

### Variable-size windows: the expand-shrink template

The workhorse. Grow `right` one step per iteration; after each growth, shrink `left` while the window violates the constraint.

```python
left = 0
for right in range(len(s)):
    # 1) fold s[right] into window state
    while window_invalid():
        # 2) fold s[left] OUT of window state
        left += 1
    # 3) INVARIANT: [left, right] is the LARGEST valid window ending at right
    best = max(best, right - left + 1)
```

State the invariant exactly that way in interviews: *after the shrink loop, the window is the largest valid window ending at `right`*. Every window question is then a one-line harvest: longest → take `right - left + 1`; count-of-valid-subarrays → add `right - left + 1` (the number of valid windows ending at `right`, since shrinking a valid window keeps it valid for "at most"-type constraints); shortest-valid → invert the loop (shrink *while valid*, harvesting inside the shrink — LC 209's shape).

**Why it is O(n):** `left` and `right` each move only forward, at most n steps apiece — amortized analysis, ~2n pointer movements total regardless of how uneven individual shrinks are.

**The precondition (worth repeating):** shrinking must monotonically move the window toward validity. "Sum ≥ target with all-positive values" qualifies (LC 209); "sum == k with negatives" does not — that is prefix sums + hash map territory ([chapter 04](04-arrays-strings-hashing.md), LC 560).

#### Worked example: Longest Substring Without Repeating Characters (LC 3)

**Problem:** length of the longest substring with all distinct characters.

**Reasoning.** Brute force tests all O(n²) substrings with an O(n) distinctness check. Window fit: "longest contiguous substring" + a constraint ("no repeats") whose violation is *fixable by shrinking* — removing left characters can only reduce repetition. State = a set of characters in the window; the entering character forces shrinks until its earlier copy leaves.

```python
def length_of_longest_substring(s: str) -> int:
    seen: set[str] = set()
    left = 0
    best = 0
    for right, ch in enumerate(s):
        while ch in seen:                # shrink until ch can enter
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        best = max(best, right - left + 1)
    return best
```

The last-index refinement jumps `left` directly instead of crawling: keep `last_seen[ch]`; on a repeat, set `left = last_seen[ch] + 1` — but only if that previous occurrence is *inside* the current window (`last_seen[ch] >= left`), otherwise it is stale and must be ignored. Trace `"abba"`: at the final `'a'`, `last_seen['a'] = 0` but `left = 2` — moving left *backward* to 1 would wrongly re-admit a `'b'`. The `>= left` guard is the entire difficulty of the refined version; the set version has no such trap, which is why it is the safer interview default.

**Complexity:** O(n) time (each character enters and leaves the set at most once), O(min(n, alphabet)) space.

**Likely follow-ups:**

- *Return the substring itself?* Record `(best, best_left)` when the max updates; slice at the end.
- *What changes for "at most two repeats of each character"?* The set becomes a Counter; the shrink condition becomes `counts[ch] > 2`. Constraint swaps are free once the template is clean — say that.
- *Unicode input?* The dict/set versions already handle it; only fixed 26/128-slot arrays would break. Alphabet assumptions should be asked, not assumed.

#### Worked example: Longest Repeating Character Replacement (LC 424)

**Problem:** longest substring that can be made all-one-letter by changing at most k characters (uppercase alphabet).

**Reasoning.** A window is valid iff `window_size - count_of_most_frequent_char <= k` — the minority characters are the ones you replace. Window state: letter counts plus the max count. The subtlety: when the window shrinks, recomputing the true max frequency costs O(26) — fine, actually, and a correct `while`-shrink O(26·n) solution is a respectable answer. But the well-known refinement never decreases `max_freq` at all, and you should understand honestly why that is sound rather than hand-wave it.

```python
def character_replacement(s: str, k: int) -> int:
    counts = [0] * 26
    left = 0
    max_freq = 0        # highest single-letter count seen in ANY window so far
    best = 0
    for right, ch in enumerate(s):
        idx = ord(ch) - ord("A")
        counts[idx] += 1
        max_freq = max(max_freq, counts[idx])
        if (right - left + 1) - max_freq > k:      # note: if, not while
            counts[ord(s[left]) - ord("A")] -= 1
            left += 1                              # shrink exactly one — window never shrinks in net size
        best = max(best, right - left + 1)
    return best
```

**The honest explanation of the stale `max_freq`.** After a shrink, `max_freq` may exceed the window's true max frequency, so the window can sit in a technically *invalid* state. Three observations rescue correctness:

1. **The window never shrinks in net size** — each iteration adds one on the right and removes at most one on the left. So the final `best` equals the largest size the window ever attained.
2. **Every size the window attains was genuinely valid when first attained.** The window grows only on iterations with no shrink; between the moment `max_freq` last increased and the next shrink, `left` is frozen, so the growing window still *contains* the `max_freq` copies of the record-setting letter — making `size - true_max <= size - max_freq <= k` hold for real.
3. **A bigger answer would force a bigger `max_freq`.** Any window longer than `max_freq + k` needs some letter to appear more than `max_freq` times — which would have raised `max_freq` when scanned. So the stale value never suppresses a better answer; it only lets a dead window coast without shrinking, which affects nothing.

If that chain feels too delicate to reproduce under pressure, use `while` + an O(26) max recount on shrink — same asymptotics for a fixed alphabet, trivially correct. Choosing the defensible version and *saying why* is a senior move.

**Complexity:** O(n) time, O(26) space.

**Likely follow-ups:**

- *Why `if` rather than `while`?* Size grows by at most one per iteration, so one shrink step per iteration is enough to maintain `size <= max_freq + k`. A `while` would also be correct — it just can never run more than one iteration here.
- *k = 0?* Degenerates to "longest run of a single character" — the code handles it; a good self-test case.
- *Mixed case or Unicode?* Replace the 26-array with a dict and (in the recount variant) track the max over dict values; the never-decrease trick still applies unchanged.

### Windows over counters: matching a target multiset

When the constraint is "window contains (exactly / at least) these characters with these multiplicities", the state is a count table compared against a target table.

**Fixed-size flavor — Permutation in String (LC 567):** does `s2` contain any permutation of `s1`? A permutation of `s1` is any window of length `len(s1)` whose count table equals `s1`'s.

```python
def check_inclusion(s1: str, s2: str) -> bool:
    n1, n2 = len(s1), len(s2)
    if n1 > n2:
        return False
    a = ord("a")
    need = [0] * 26
    window = [0] * 26
    for ch in s1:
        need[ord(ch) - a] += 1
    for i, ch in enumerate(s2):
        window[ord(ch) - a] += 1
        if i >= n1:                                # evict the element leaving the window
            window[ord(s2[i - n1]) - a] -= 1
        if window == need:                         # O(26) list comparison
            return True
    return False
```

O(26·n) time, O(26) space. Find All Anagrams in a String (LC 438) is the same loop collecting indices instead of returning early. The O(26) comparison can be dropped to O(1) by maintaining a `matches` counter (number of letters whose window count equals the needed count, updated only for the two letters that changed) — mention it as the optimization, write it only if asked.

#### Worked example: Minimum Window Substring (LC 76)

**Problem:** the shortest window of `s` containing every character of `t`, with multiplicity.

**Reasoning.** Brute force checks all O(n²) windows against `t`'s counts. The window formulation: this is a *shortest-valid* problem, so the loop inverts — expand until valid, then shrink while still valid, harvesting the best window just before validity breaks. The classic implementation trick is the **need/have counter pair**: `need` maps each character to how many more of it the window still lacks (it goes negative to record surplus), and a single integer `missing` counts total outstanding characters. Validity check = `missing == 0`, O(1), no table scans.

```python
from collections import Counter

def min_window(s: str, t: str) -> str:
    if not t or len(s) < len(t):
        return ""
    need = Counter(t)                    # +ve: still required; -ve: surplus in window
    missing = len(t)                     # total characters still required
    best_len = float("inf")
    best_start = 0
    left = 0
    for right, ch in enumerate(s):
        if need[ch] > 0:                 # this occurrence satisfies a real need
            missing -= 1
        need[ch] -= 1
        while missing == 0:              # window covers t: shrink to the bone
            if right - left + 1 < best_len:
                best_len = right - left + 1
                best_start = left
            need[s[left]] += 1
            if need[s[left]] > 0:        # we just evicted a needed character
                missing += 1             # ... which ends the shrink loop
            left += 1
    return "" if best_len == float("inf") else s[best_start : best_start + best_len]
```

Trace on `s = "ADOBECODEBANC"`, `t = "ABC"`: the window first covers at `"ADOBEC"` (length 6), shrinks off the leading A; covers again at index 10 (`A`), shrinks to `"CODEBA"`; covers at the final `C`, and the shrink loop peels O, D, E, then records `"BANC"` (length 4) before evicting its B breaks coverage. Answer `"BANC"`.

Two details worth narrating: `need` counts go negative on purpose — negative means "the window holds surplus copies", and evicting a surplus copy (count rises but stays ≤ 0) does not break coverage; and `missing` decrements only when `need[ch] > 0` *before* the decrement — surplus occurrences must not count toward coverage.

**Complexity:** O(|s| + |t|) time — each character of `s` enters the window once and leaves at most once, all O(1) — and O(alphabet) space.

**Likely follow-ups:**

- *Why not compare Counters directly for validity?* Correct but O(alphabet) per step; `missing` makes validity O(1). For 26 letters it hardly matters — for a large alphabet (words as tokens, Unicode) it does; know which regime you are in.
- *`t` with duplicates?* Already handled — that is exactly why `need` stores counts and `missing` starts at `len(t)`, not the number of distinct characters. Point at the lines.
- *Minimum window subsequence (order matters) instead?* A different problem (LC 727): window techniques break because containment is order-sensitive; it becomes two-pointer forward/backward scanning or DP. Recognizing "multiset containment vs. subsequence containment" is the transferable skill.

**At Google:** LC 76 is a long-standing Google-loop classic precisely because the naive version is easy and every refinement (need/have, O(1) validity, the shrink harvest) is a discussable engineering decision rather than a memorized trick.

### The at-most-K trick: exactly-K via subtraction

Counting windows with an **exact** property is awkward for shrink-based windows (validity is not monotone in window size: growing a window with exactly K distinct can keep it at K or push it to K+1). Counting windows with an **at-most** property is natural — every valid window's sub-windows ending at the same right edge are also valid, so `total += right - left + 1` after the shrink. The identity that bridges them:

```
exactly(K) = atMost(K) - atMost(K - 1)
```

#### Subarrays with K Different Integers (LC 992)

```python
from collections import defaultdict

def subarrays_with_k_distinct(nums: list[int], k: int) -> int:
    def at_most(limit: int) -> int:
        counts: defaultdict[int, int] = defaultdict(int)
        left = 0
        total = 0
        for right, x in enumerate(nums):
            counts[x] += 1
            while len(counts) > limit:
                y = nums[left]
                counts[y] -= 1
                if counts[y] == 0:
                    del counts[y]         # keep len(counts) == number of DISTINCT values
                left += 1
            total += right - left + 1     # valid windows ending at right
        return total

    return at_most(k) - at_most(k - 1)
```

Trace on `nums = [1,2,1,2,3]`, `k = 2`: `at_most(2) = 12`, `at_most(1) = 5`, answer 7 — the seven subarrays with exactly two distinct values. The `del` on zero is load-bearing: `len(counts)` must mean "distinct values currently in the window", and a lingering zero entry corrupts it.

**Complexity:** O(n) time (two linear passes), O(k) space. **Recognition cues:** the word "exactly" next to a countable window property — distinct values, odd numbers (LC 1248), zeros. Rewrite as a difference of two at-most passes before touching code.

### Monotonic deque: Sliding Window Maximum (LC 239) — full treatment

**Problem:** for each window of size k over the array, report the window's maximum.

**Reasoning.** Brute force scans each window: O(nk). A heap of (value, index) with lazy eviction of out-of-window tops gives O(n log n) — a fine checkpoint answer. The O(n) structure is the **monotonic deque**: keep a deque of *indices* whose values are strictly decreasing front to back. The front is always the current window's maximum. Two maintenance rules as `right` advances:

1. **Dominance eviction (back):** before pushing index `i`, pop every back index whose value is `<= nums[i]`. Those elements are both older *and* no larger — they can never again be any window's maximum; `nums[i]` dominates them.
2. **Expiry eviction (front):** pop the front if it has slid out of the window (`front <= i - k`).

```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    dq: deque[int] = deque()          # indices; nums[dq] strictly decreasing
    result = []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                  # dominated: older and not larger
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()              # expired: outside the window
        if i >= k - 1:
            result.append(nums[dq[0]])
    return result
```

Trace on `nums = [1,3,-1,-3,5,3,6,7]`, `k = 3`: pushing 3 evicts 1; window maxima read off the front as `[3, 3, 5, 5, 6, 7]`. Every index is pushed once and popped at most once, so the whole run is O(n) despite the inner while — the same amortized argument as every monotonic structure.

Why indices, not values: expiry (rule 2) needs to know *where* the front element lives; values alone cannot tell you when the max has slid out of range. Storing values is the most common fatal bug in this problem.

On `<=` vs `<` in the eviction: popping equals (`<=`) keeps the deque shorter and is correct because a newer equal element wins every future window the older one is in. Keeping equals (`<`) is also correct — expiry eventually removes them — just slightly more memory. Pick one and be able to defend it; interviewers probe tie handling.

**Complexity:** O(n) time amortized (a single step can do up to k pops, but total pops ≤ n), O(k) space.

**Likely follow-ups:**

- *Sliding window minimum?* Flip the comparison — deque increasing instead of decreasing. The generalized structure underlies constrained-DP optimizations (e.g., Jump Game VI, LC 1696).
- *Why not a max-heap?* Works at O(n log n) with lazy deletion (pop the top while its index is expired). Worth offering as the simpler-to-justify alternative; the deque is the follow-up refinement.
- *Relationship to monotonic stacks?* Same dominance idea; a stack suffices when elements only expire from one end (next-greater-element problems). [Chapter 08](08-stacks-and-queues.md) recaps this deque briefly and develops the stack family in depth.

---

## Pitfalls & gotchas

**Algorithmic**

- **Sliding window on negatives.** The expand-shrink template requires monotonicity: growing the window must push the tracked quantity in one direction. Sums with negative numbers break this — that's prefix-sum + hashmap territory ([Chapter 04](04-arrays-strings-hashing.md), LC 560). Say this out loud when you reject the window; it's a senior signal.
- **Dedupe discipline in 3Sum-family problems.** Skip duplicates at *every level of choice* (the fixed element and both pointers), and only skip *after* recording a valid triple. Skipping before recording drops answers; skipping only the fixed element emits duplicates.
- **Shrink with `while`, not `if`.** One new right element can invalidate the window by more than one step. An `if` leaves the window invalid and corrupts every later answer.
- **Window answer timing.** Max-window problems record *after* restoring validity; count-of-subarrays variants record `right - left + 1` *inside* validity. Mixing these up is the most common at-most-K bug.
- **Fast/slow off-by-ones.** For middle-of-array/list problems decide up front whether even-length input should yield the left or right middle, and test both parities by hand.
- **Moving the wrong pointer.** In opposite-ends problems every move needs a one-line justification ("the shorter wall can never do better"). If you can't say why a move is safe, you've likely lost correctness, not just elegance.

**Python-specific**

- `while left < right` conditions that never re-check bounds inside nested skip-loops (`while nums[left] == nums[left+1]`) can run off the end — bound them (`left < right`) too.
- Slicing to "shrink" (`s[left:]`) copies O(n) per step and silently turns O(n) into O(n²). Move indices, never re-slice.
- `Counter` equality (`window == target`) is O(alphabet) per check — fine for 26 letters, but say so; the have/need counter avoids it.
- Deques: index the front with `dq[0]`, not `dq.popleft()`-and-push-back "peeks".

## Interview tips

1. **Name the archetype before coding.** "Sorted input, pair condition — I'll use opposite-end pointers" or "contiguous substring, maximize under a constraint — variable window." Naming the tool earns partial credit even before the first line compiles.
2. **State the invariant.** One sentence — "everything left of `write` is processed output," "the window is always valid when I record" — and keep it true. Most pointer bugs are invariant violations you'd have caught by saying it.
3. **Prove pointer moves.** The exchange-style argument ("moving the taller wall can only lose") takes ten seconds and is exactly what Google interviewers listen for.
4. **Know the escalation ladder.** Brute force O(n²)/O(nk) → heap/sorted-structure O(n log n) → pointers/deque O(n). Offering the middle rung shows judgment; landing the top rung shows skill.
5. **Amortized fluency.** "Each element enters and leaves the window/deque at most once, so the loop is O(n) total" — deliver this unprompted ([Chapter 03](../part-1-foundations/03-complexity-analysis.md)).
6. Test with: empty/size-1 input, all-identical values, k = 1 and k = n, answer-at-the-boundary cases.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Valid Palindrome (LC 125) | Easy | Opposite-end basics with filtering |
| Two Sum II (LC 167) | Easy | The sorted-pair archetype in pure form |
| Move Zeroes (LC 283) | Easy | Writer-pointer invariant |
| Remove Duplicates from Sorted Array II (LC 80) | Medium | Writer pointer with look-back condition |
| 3Sum Closest (LC 16) | Medium | Pointer moves driven by a target metric |
| Minimum Size Subarray Sum (LC 209) | Medium | Simplest shrinking window (positives only) |
| Longest Substring Without Repeating Characters (LC 3) | Medium | The canonical variable window |
| Fruit Into Baskets (LC 904) | Medium | At-most-2-distinct in disguise |
| Longest Repeating Character Replacement (LC 424) | Medium | Window with a lazily-stale max count |
| Permutation in String (LC 567) | Medium | Fixed window + counter matching |
| Find All Anagrams in a String (LC 438) | Medium | 567's sibling; collect all matches |
| Max Consecutive Ones III (LC 1004) | Medium | Budgeted window (at most k flips) |
| Boats to Save People (LC 881) | Medium | Greedy pairing with opposite ends |
| 4Sum (LC 18) | Medium | Generalizing dedupe discipline to k levels |
| Longest Substring with At Most K Distinct (LC 340) | Medium | The at-most-K workhorse |
| Subarrays with K Different Integers (LC 992) | Hard | Exactly-K = atMost(K) − atMost(K−1) |
| Minimum Window Substring (LC 76) | Hard | Have/need counters, shrink-to-optimal |
| Sliding Window Maximum (LC 239) | Hard | Monotonic deque, dominance + expiry |

---

[⬅ README](../README.md) · [Next: 06 — Binary Search ➡](06-binary-search.md)
