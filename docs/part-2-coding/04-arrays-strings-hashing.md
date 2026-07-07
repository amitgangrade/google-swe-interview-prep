# 04. Arrays, Strings & Hashing

This chapter covers the workhorse patterns behind a large fraction of coding-interview questions: frequency tables, complement lookups, prefix aggregates, in-place array tricks, and matrix/string mechanics. None of these are individually deep, but Google interviews assume instant recall of them — the interesting problems are built on top of this vocabulary, and every minute you spend re-deriving Two Sum is a minute you do not spend on the actual hard part. Treat this chapter as muscle memory to build: read each template, close the page, and re-type it from the recognition cue alone.

---

## The mental model

Almost every "clever" array or string trick in this chapter is one of six moves:

1. **Count things** — build a frequency table (dict/Counter) and reason about counts instead of positions.
2. **Remember what you have seen** — store seen values (or prefix aggregates) in a hash map so a later element can look back in O(1).
3. **Precompute aggregates** — prefix sums/products turn "range question" into "two lookups".
4. **Use the array itself as the hash table** — when values are bounded by the array length, index-as-hash gives O(1) extra space.
5. **Rewrite in place with a write pointer** — one pointer reads, one writes; never shift elements one at a time.
6. **Decompose transformations** — matrix rotation, spiral walks, and string parsing are compositions of simple, separately-testable steps.

If you can name which move a problem wants within the first two minutes, you are in good shape. The recognition cues under each pattern below are the triggers to memorize.

**At Google:** interviewers routinely ask *why* a dict lookup is O(1) and when it is not. Know the honest answer: average O(1) amortized via open addressing, worst case O(n) under adversarial collisions. CPython randomizes string hashing (SipHash) precisely to blunt adversarial inputs, but integers hash to themselves modulo 2^61 − 1, so colliding integer keys are constructible. Saying "O(1) average, and here is the caveat" is a senior signal; saying "O(1), always" is a flag. See [chapter 02](../part-1-foundations/02-python-interview-toolkit.md) for dict internals and [chapter 03](../part-1-foundations/03-complexity-analysis.md) for amortized analysis.

---

## Pattern: frequency counting (the anagram family)

Count occurrences of each element, then reason purely about the counts. Two multisets are equal iff their frequency tables are equal — that single fact powers the whole anagram family.

### Template

```python
from collections import Counter, defaultdict

# One-shot counting
counts = Counter(s)                    # dict-like: element -> count

# Incremental counting (streams, windows)
counts = defaultdict(int)
for x in items:
    counts[x] += 1

# Fixed small alphabet: a plain list is faster and interviewer-friendly
counts = [0] * 26
for ch in s:
    counts[ord(ch) - ord("a")] += 1
```

**Complexity:** O(n) time to build over n items; O(k) space for k distinct elements (O(26) = O(1) for a lowercase alphabet).

**Recognition cues:**

- "anagram", "permutation of", "rearrange to form", "can you build X from the letters of Y"
- "same characters/elements regardless of order"
- Any question where *order is irrelevant but multiplicity matters*.

The smallest member of the family, Valid Anagram (LC 242), is one line — `Counter(s) == Counter(t)` — or the O(n log n) alternative `sorted(s) == sorted(t)`. Say both, write the Counter one, and mention that comparing two Counters costs O(alphabet).

### Worked example: Group Anagrams (LC 49)

**Problem:** given a list of strings, bucket together the ones that are anagrams of each other.

**Reasoning.** Brute force compares every pair with an anagram check: O(n² · k) for n strings of length up to k — clearly wasteful because anagram-ness is an equivalence relation, and equivalence relations beg for a *canonical key*. Two candidates: the sorted string (`"eat" → "aet"`, costs O(k log k) per string) or the frequency signature as a 26-tuple (costs O(k) per string). Either becomes a dict key; strings with equal keys are anagrams. That reduces the problem to one pass with a `defaultdict(list)`.

```python
from collections import defaultdict

def group_anagrams(strs: list[str]) -> list[list[str]]:
    groups: defaultdict[tuple, list[str]] = defaultdict(list)
    for s in strs:
        key = [0] * 26
        for ch in s:
            key[ord(ch) - ord("a")] += 1
        groups[tuple(key)].append(s)          # lists are unhashable; tuple is the key
    return list(groups.values())
```

**Complexity:** O(n · k) time (count signature per string), O(n · k) space for the buckets. The sorted-key variant is O(n · k log k) time — perfectly acceptable in an interview, and simpler if the alphabet is not fixed (`tuple(sorted(s))` works for arbitrary Unicode).

**Likely follow-ups:**

- *Why not use a Counter as the key?* Counters are dicts and dicts are unhashable. You would need `frozenset(Counter(s).items())` — correct but clunky; the tuple signature is cleaner.
- *What if strings contain arbitrary Unicode?* The 26-slot array assumption breaks; fall back to `tuple(sorted(s))` or a sorted tuple of `(char, count)` pairs.
- *Scale: 100M strings across machines?* Canonical key doubles as a shard key — hash-partition by signature so all anagrams land on the same worker. This is exactly the MapReduce "group by key" shape, worth saying out loud at Google.

---

## Pattern: hash-map complement lookup (the two-sum family)

You are scanning and, for each element, asking "have I already seen the thing that *completes* this one?" Store seen elements (value → index, or value → count) in a dict; each element does one O(1) look-back instead of an O(n) rescan.

### Template

```python
def find_pair(nums: list[int], target: int) -> tuple[int, int] | None:
    seen: dict[int, int] = {}             # value -> index
    for i, x in enumerate(nums):
        need = target - x                 # what would complete x?
        if need in seen:
            return seen[need], i
        seen[x] = i                       # insert AFTER checking (see below)
    return None
```

The check-then-insert order matters: it guarantees the two indices are distinct (an element cannot pair with itself) and it handles duplicate values for free — when `nums = [3, 3]` and `target = 6`, the second 3 finds the first.

**Complexity:** O(n) time, O(n) space.

**Recognition cues:**

- "find two elements that sum/multiply/xor to X"
- "does a pair exist with property P(a, b)" where P can be rewritten as `b == f(a)` — a *complement* you can compute and look up
- "count pairs such that ..." — same template with value → count instead of value → index.

### Worked example: Two Sum (LC 1)

**Problem:** return the indices of two numbers in an (unsorted) array that add up to a target; exactly one solution exists.

**Reasoning.** Brute force checks all pairs: O(n²). The insight is that once you fix one element `x`, the partner is fully determined: `target − x`. So the question becomes "have I seen `target − x` yet?" — a set/dict membership test. Sorting first and using two pointers (see [chapter 05](05-two-pointers-and-sliding-window.md)) also works in O(n log n), but sorting destroys the original indices, which this problem asks for — you would have to sort index pairs. The dict is both faster and simpler here.

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen: dict[int, int] = {}                 # value -> index
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return [seen[need], i]
        seen[x] = i
    return []                                 # unreachable per problem guarantee
```

**Complexity:** O(n) time, O(n) space. One pass, no sort.

**Likely follow-ups:**

- *Input is sorted — better?* Two pointers from both ends: O(n) time, O(1) space. That is LC 167 and the opening pattern of [chapter 05](05-two-pointers-and-sliding-window.md).
- *Return all pairs, with duplicates in the input?* Switch `seen` to value → count (or value → list of indices) and collect matches instead of returning early; be explicit about whether (i, j) and (j, i) count once.
- *The array does not fit in memory?* Classic Google systems probe: shard by hash of value, and route each value `x` and its complement `target − x` so they meet on the same shard (e.g., shard by `hash(min(x, target − x))`), then run the in-memory algorithm per shard.

---

## Pattern: prefix sums (1D) + hash map

Precompute running totals so any range sum becomes a subtraction: with `prefix[i]` = sum of the first `i` elements, `sum(nums[i:j]) == prefix[j] - prefix[i]`. Pair the running total with a hash map of previously seen prefix values and you can answer "how many subarrays ending here have sum k" in O(1) per element.

### Template

```python
from itertools import accumulate

# Build: prefix[i] = sum of nums[:i]; length n + 1, prefix[0] = 0
prefix = [0] * (len(nums) + 1)
for i, x in enumerate(nums):
    prefix[i + 1] = prefix[i] + x
# or: prefix = list(accumulate(nums, initial=0))

# Range sum of nums[i:j] (i inclusive, j exclusive):
range_sum = prefix[j] - prefix[i]
```

The `n + 1`-length array with a leading 0 is deliberate: it makes the empty prefix a first-class value, which kills most off-by-one bugs. Resist the urge to special-case index 0.

**Complexity:** O(n) build, O(1) per range query, O(n) space.

**Recognition cues:**

- "sum of a contiguous subarray/range", especially with *many* queries over a static array
- "subarray with sum equal to / divisible by / at most K" — combine with a hash map
- Values can be **negative** — the giveaway that sliding window is out and prefix sums are in (explained below).

### Worked example: Product of Array Except Self (LC 238)

**Problem:** for each index, compute the product of every other element — no division allowed, O(n) time.

**Reasoning.** `answer[i]` is (product of everything left of i) × (product of everything right of i). That is a prefix aggregate and a suffix aggregate — the prefix-sum idea with × instead of +. Division (`total_product / nums[i]`) is explicitly banned and would break on zeros anyway, which is *why* it is banned. Naively you build `prefix[]` and `suffix[]` arrays (O(n) extra space); the polish is noticing the output array can serve as the prefix array, and the suffix product can be a single running scalar folded in on a second, right-to-left pass.

```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n

    prefix = 1                       # product of nums[:i]
    for i in range(n):
        result[i] = prefix
        prefix *= nums[i]

    suffix = 1                       # product of nums[i+1:]
    for i in range(n - 1, -1, -1):
        result[i] *= suffix
        suffix *= nums[i]

    return result
```

Trace on `[1, 2, 3, 4]`: after the forward pass `result = [1, 1, 2, 6]`; the backward pass multiplies in `[24, 12, 4, 1]` giving `[24, 12, 8, 6]`.

**Complexity:** O(n) time, O(1) extra space (the output array does not count, per the problem's convention — say that convention out loud).

**Likely follow-ups:**

- *Why exactly does division fail?* One zero makes `total_product` 0 and every division meaningless; two zeros mean every answer is 0. You would need to special-case zero counts — doable but ugly, and interviewers usually ban it to force the prefix/suffix idea.
- *Can you do it in one pass?* One loop can update both ends simultaneously (`result[i] *= left_running; result[n-1-i] *= right_running`), still two "logical" passes. Fine to mention, rarely worth the code.
- *Overflow?* Not in Python (arbitrary-precision ints — worth saying explicitly as a Python advantage); in Java/C++ you would discuss 64-bit bounds or modular arithmetic.

### Worked example: Subarray Sum Equals K (LC 560) — the canonical prefix+hashmap problem

**Problem:** count the contiguous subarrays of an integer array (negatives allowed) whose elements sum to exactly k.

**Reasoning — and why sliding window fails.** The reflex "contiguous subarray + sum → sliding window" is a trap here, and interviewers set it deliberately. A shrink-when-too-big window is only sound when growing the window can never *decrease* the sum — i.e., when all values are non-negative, so the window sum is monotonic in both endpoints. With negatives that monotonicity dies. Concretely: `nums = [4, -1]`, `k = 3`. The window sees `[4]`, says "4 > 3, shrink", slides past index 0, and never considers `[4, -1]`, which is the answer. There is no local rule that tells a window whether to grow or shrink, because a bigger window can have a smaller sum.

The fix: subarray sums are prefix differences. `sum(nums[i:j]) == k` iff `prefix[j] - prefix[i] == k` iff `prefix[i] == prefix[j] - k`. So walk left to right maintaining the running prefix; at each position, ask "how many earlier prefixes equal `current − k`?" — a hash map from prefix value to its count of occurrences answers that in O(1). Seed the map with `{0: 1}` so subarrays starting at index 0 are counted (the empty prefix).

```python
from collections import defaultdict

def subarray_sum(nums: list[int], k: int) -> int:
    count = 0
    prefix = 0
    seen: defaultdict[int, int] = defaultdict(int)   # prefix value -> occurrences
    seen[0] = 1                                      # the empty prefix
    for x in nums:
        prefix += x
        count += seen[prefix - k]     # subarrays ending here with sum k
        seen[prefix] += 1             # AFTER counting — an element can't pair with itself
    return count
```

Trace on `nums = [1, 1, 1]`, `k = 2`: prefixes run 1, 2, 3; at prefix 2 we find `seen[0] = 1` (subarray `[1,1]` from the start), at prefix 3 we find `seen[1] = 1` (subarray `[1,1]` ending at the last element). Answer 2.

The counting-before-inserting order is load-bearing: with `k = 0`, inserting first would let every position pair with itself and overcount.

**Complexity:** O(n) time, O(n) space.

**Likely follow-ups:**

- *All numbers positive — better space?* Yes: now the window logic is sound; a two-pointer scan gives O(1) space. Being able to articulate *when* each tool applies is the real point of this problem.
- *Return the subarrays themselves / the longest one?* Store first (or all) indices per prefix value instead of counts. Longest-with-sum-k stores the earliest index per prefix and maximizes `i - first[prefix - k]`.
- *Sum divisible by k instead of equal to k?* Store `prefix % k` in the map — same skeleton, see LC 523/974 below.

Two siblings worth pre-loading, both one twist away:

- **Contiguous Array (LC 525)** — longest subarray with equal 0s and 1s. Remap 0 → −1; now you want the longest subarray with sum 0, i.e., two equal prefixes as far apart as possible. Store the *first* index of each prefix value and maximize `i - first_index[prefix]`. O(n)/O(n).
- **Continuous Subarray Sum (LC 523)** — is there a subarray of length ≥ 2 whose sum is a multiple of k? Two indices with equal `prefix % k` bracket such a subarray. Store the first index of each remainder, seeded `{0: -1}`; report true when the same remainder recurs at distance ≥ 2. The length constraint is exactly why you store the *earliest* index and never overwrite it.

### 2D prefix sums (brief)

Same idea, one dimension up: precompute `P[i][j]` = sum of the rectangle from (0, 0) to (i−1, j−1); any rectangle sum becomes four lookups via inclusion–exclusion.

```python
# P has an extra top row and left column of zeros
P = [[0] * (n + 1) for _ in range(m + 1)]
for i in range(m):
    for j in range(n):
        P[i + 1][j + 1] = grid[i][j] + P[i][j + 1] + P[i + 1][j] - P[i][j]

# Sum of rows r1..r2, cols c1..c2 (inclusive):
total = P[r2 + 1][c2 + 1] - P[r1][c2 + 1] - P[r2 + 1][c1] + P[r1][c1]
```

O(mn) build, O(1) per query. This is LC 304 (Range Sum Query 2D) verbatim and the standard opener for "count/max submatrices with property X" problems. Memorize the sign pattern: add the far corner, subtract the two strips, add back the double-subtracted corner.

### Difference arrays (brief)

The inverse of prefix sums: to apply many range *updates* and read the final array once, record only the deltas at range boundaries, then integrate.

```python
diff = [0] * (n + 1)
for start, end, amount in updates:     # add `amount` to every index in [start, end]
    diff[start] += amount
    diff[end + 1] -= amount

arr = []
running = 0
for i in range(n):                     # integrate
    running += diff[i]
    arr.append(running)
```

O(1) per update, O(n) to materialize. Recognition cue: "n booking/seat/interval updates, then a final state question" — LC 1109 (Corporate Flight Bookings), LC 370, and the counting layer under many interval problems in [chapter 15](15-greedy-and-intervals.md).

---

## Pattern: index as hash (in-place value marking)

When the array has length n and the values of interest live in `1..n` (or `0..n−1`), the array can be its own hash table: value `v` belongs at index `v − 1`. You buy O(1) extra space by either **placing** each value at its home index (cycle sort) or **marking** visited homes by flipping the sign of what lives there.

**Recognition cues:**

- "O(1) extra space" + "values are in the range 1..n" (or bounded by n)
- "find the missing / duplicated number(s)" in such a range
- Mutation of the input is allowed (ask! — if not, the trick is off the table).

**Marking via negation** — Find All Duplicates (LC 442): every value in `1..n`, some appear twice. Visiting value `v`, flip the sign at index `v − 1`; if it is already negative, `v` was seen before.

```python
def find_duplicates(nums: list[int]) -> list[int]:
    result = []
    for x in nums:
        i = abs(x) - 1                # abs: x itself may have been flipped already
        if nums[i] < 0:
            result.append(abs(x))     # second visit to home i
        else:
            nums[i] = -nums[i]        # first visit: mark
    return result
```

O(n) time, O(1) space (output aside). The `abs()` calls are where candidates slip: once marking starts, every read of a *value* must strip the sign.

### Worked example: First Missing Positive (LC 41)

**Problem:** given an unsorted integer array (any values, any signs), return the smallest positive integer not present — O(n) time, O(1) extra space.

**Reasoning.** First, bound the answer: among n slots you can host at most n distinct values from `1..n`, so the answer is always in `1..n+1` — pigeonhole. That kills "sort" (O(n log n)) and "put everything in a set" (O(n) space) as final answers, though both are worth *saying* as baselines. Since only values in `1..n` matter, use index-as-hash: put value `v` at index `v − 1` by swapping until the current slot holds either an out-of-range value or its correct resident. Then scan for the first index where `nums[i] != i + 1`.

```python
def first_missing_positive(nums: list[int]) -> int:
    n = len(nums)
    for i in range(n):
        # Keep swapping nums[i] toward its home until this slot stabilizes.
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            home = nums[i] - 1                       # compute BEFORE the swap
            nums[i], nums[home] = nums[home], nums[i]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

Trace on `[3, 4, -1, 1]`: i=0 swaps 3 home → `[-1, 4, 3, 1]`, stops (−1 out of range). i=1 swaps 4 home → `[-1, 1, 3, 4]`, then 1 home → `[1, -1, 3, 4]`, stops. i=2, i=3 already home. Scan: index 1 holds −1, not 2 → answer 2.

Two details interviewers watch for:

- **The duplicate guard.** The swap condition is `nums[nums[i] - 1] != nums[i]`, not `nums[i] != i + 1`. With a duplicate (`[1, 1]`), the weaker condition swaps two equal values forever. Checking "is the *destination* already correct" terminates.
- **Why this is O(n) despite the nested while.** Every swap moves at least one value to its final home, and homed values never move again — at most n swaps total across the entire outer loop. Amortized argument; say it unprompted.

The Python-specific trap: `nums[i], nums[nums[i] - 1] = nums[nums[i] - 1], nums[i]` is buggy. Python evaluates the right side first, then assigns targets left to right — after `nums[i]` is overwritten, the second target's index expression `nums[i] - 1` uses the *new* value. Computing `home` first (as above) sidesteps the whole question.

**Complexity:** O(n) time, O(1) extra space.

**Likely follow-ups:**

- *Not allowed to mutate the input?* Then O(1) space is impossible for this spec; offer the O(n)-space set version and say the trade-off explicitly.
- *Alternative in-place scheme?* First clamp irrelevant values (≤ 0 or > n) to n + 1, then negate at home indices as a "present" mark, then scan for the first positive slot. Same complexity; the cycle-sort version generalizes better (it also solves Missing Number, Find Duplicate, Set Mismatch).
- *Why not Find the Duplicate Number (LC 287) with this?* 287 forbids modifying the array — that variant becomes Floyd's cycle detection on the value graph, covered in [chapter 07](07-linked-lists.md).

---

## Pattern: write-pointer in-place edits (brief)

Filtering or compacting an array in place is a two-pointer job: `read` scans every element, `write` marks where the next keeper lands. Never shift the tail left one element at a time — that is the accidental O(n²) that interviews are designed to catch.

```python
def remove_matching(nums: list[int], val: int) -> int:
    write = 0
    for read in range(len(nums)):
        if nums[read] != val:          # "keep" predicate
            nums[write] = nums[read]
            write += 1
    return write                       # new logical length; nums[write:] is garbage
```

O(n) time, O(1) space. Recognition cues: "in place", "return the new length", "remove/compact/move X". The full family — Remove Duplicates I/II, Move Zeroes, Dutch national flag — gets systematic treatment in [chapter 05](05-two-pointers-and-sliding-window.md); the template lives here because it is a hashing-chapter reflex too (e.g., dedupe-with-a-set when order must be preserved but the array is not sorted).

---

## Pattern: matrix manipulation

Matrix problems are rarely algorithmically deep; they test whether you can decompose a spatial transformation into simple steps and manage boundaries without off-by-ones. Three set pieces cover most of what appears.

**Recognition cues:** "rotate/transpose the matrix", "traverse in spiral order", "in place" on a 2D grid, "use O(1) extra space" where the grid itself must store your bookkeeping.

### Worked example: Rotate Image (LC 48)

**Problem:** rotate an n×n matrix 90 degrees clockwise, in place.

**Reasoning.** Brute force allocates a second matrix and writes `rotated[j][n-1-i] = matrix[i][j]` — correct, O(n²) extra space, and exactly what "in place" bans. The four-way cycle swap (move four cells at a time around each layer) works but is fiddly: three index expressions to get right under pressure. The decomposition insight: a clockwise rotation is **transpose, then reverse each row**. Check the coordinate algebra once — transpose maps (i, j) → (j, i); reversing rows maps (j, i) → (j, n−1−i); composed: (i, j) → (j, n−1−i), which is precisely the rotation. Each step is independently verifiable in seconds.

```python
def rotate(matrix: list[list[int]]) -> None:
    n = len(matrix)
    # 1) Transpose in place — swap across the main diagonal.
    for i in range(n):
        for j in range(i + 1, n):          # j > i: touch each pair once
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    # 2) Reverse each row.
    for row in matrix:
        row.reverse()
```

Trace on `[[1,2,3],[4,5,6],[7,8,9]]`: transpose → `[[1,4,7],[2,5,8],[3,6,9]]`; reverse rows → `[[7,4,1],[8,5,2],[9,6,3]]`. Column 1-4-7 became row 7-4-1: correct.

The classic transpose bug is looping `j` over `range(n)` instead of `range(i + 1, n)` — every pair swaps twice and the matrix comes back unchanged.

**Complexity:** O(n²) time (every cell touched a constant number of times), O(1) space.

**Likely follow-ups:**

- *Counterclockwise?* Transpose then reverse each **column** — or equivalently reverse rows first, then transpose. Deriving it live from the coordinate map is the point.
- *180 degrees?* Reverse rows and reverse columns (or apply 90 twice); no transpose needed.
- *Rectangular m×n matrix?* In-place rotation is impossible in the same buffer shape (dimensions swap); you must allocate. Recognizing the impossibility quickly is the senior answer.

### Spiral traversal (LC 54) — the boundary-shrinking template

Maintain four boundaries; peel one ring per loop iteration. The two `if` guards are the entire difficulty: after walking the top row and right column, a single-row or single-column remainder would otherwise be walked twice.

```python
def spiral_order(matrix: list[list[int]]) -> list[int]:
    result = []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1
    while top <= bottom and left <= right:
        for c in range(left, right + 1):               # top row, left -> right
            result.append(matrix[top][c])
        top += 1
        for r in range(top, bottom + 1):               # right column, top -> bottom
            result.append(matrix[r][right])
        right -= 1
        if top <= bottom:                              # guard: a row remains
            for c in range(right, left - 1, -1):       # bottom row, right -> left
                result.append(matrix[bottom][c])
            bottom -= 1
        if left <= right:                              # guard: a column remains
            for r in range(bottom, top - 1, -1):       # left column, bottom -> top
                result.append(matrix[r][left])
            left += 1
    return result
```

O(mn) time, O(1) extra space. Test mentally on a 1×3 and a 3×1 matrix before declaring victory — those are exactly the shapes the guards exist for.

### Set Matrix Zeroes (LC 73) — O(1) space via in-matrix markers

Zero out every row and column that contains a zero. The O(m + n) solution stores flag arrays; the O(1) refinement stores those flags **in the first row and first column of the matrix itself**, after first recording (in two booleans) whether the first row/column themselves need zeroing.

```python
def set_zeroes(matrix: list[list[int]]) -> None:
    m, n = len(matrix), len(matrix[0])
    first_row_zero = any(matrix[0][j] == 0 for j in range(n))
    first_col_zero = any(matrix[i][0] == 0 for i in range(m))

    for i in range(1, m):                    # mark: row/col headers become flags
        for j in range(1, n):
            if matrix[i][j] == 0:
                matrix[i][0] = 0
                matrix[0][j] = 0

    for i in range(1, m):                    # apply flags to the interior
        for j in range(1, n):
            if matrix[i][0] == 0 or matrix[0][j] == 0:
                matrix[i][j] = 0

    if first_row_zero:
        for j in range(n):
            matrix[0][j] = 0
    if first_col_zero:
        for i in range(m):
            matrix[i][0] = 0
```

O(mn) time, O(1) space. The ordering discipline — mark interior, apply interior, *then* resolve the first row/column — exists because the marker row/column must not be destroyed while still in use. This "borrow part of the structure as scratch space" move is the 2D cousin of index-as-hash.

---

## Pattern: string building and parsing

Two mechanical rules, then one worked serialization problem.

**Building:** strings are immutable; `s += piece` inside a loop copies the whole string each time — O(n²) in the worst case (CPython sometimes optimizes it, but never rely on that in an interview or in review). Collect pieces in a list and `"".join(parts)` once: O(total length).

```python
parts: list[str] = []
for token in tokens:
    parts.append(transform(token))
result = "".join(parts)
```

**Parsing:** prefer an explicit index/cursor over repeated slicing (`s = s[1:]` in a loop is also O(n²) — every slice copies). Walk `i` forward; helper functions that take and return the cursor keep the code testable.

### Encode and Decode Strings (LC 271) — length-prefix framing

**Problem:** serialize a list of strings into one string and deserialize it back, when the strings may contain *any* characters.

**Reasoning.** Any fixed delimiter can appear inside a payload, so `",".join()` is unsound — and escaping delimiters works but doubles the parsing complexity. The robust move is **length-prefix framing**: emit each string as `<length>#<payload>`. The decoder reads digits up to the first `#`, then consumes exactly that many characters as payload — no character inside the payload is ever inspected as syntax, so nothing can be confused for a delimiter.

```python
def encode(strs: list[str]) -> str:
    return "".join(f"{len(s)}#{s}" for s in strs)

def decode(data: str) -> list[str]:
    result = []
    i = 0
    while i < len(data):
        j = data.index("#", i)            # first '#' after the digits is ours
        length = int(data[i:j])
        result.append(data[j + 1 : j + 1 + length])
        i = j + 1 + length                # jump over the payload entirely
    return result
```

Round-trip check on `["ab", "c#d", ""]`: encodes to `"2#ab3#c#d0#"`; decode reads 2 → `"ab"`, 3 → `"c#d"` (the interior `#` is skipped as payload, never searched), 0 → `""`. Note the scheme cleanly distinguishes `[]` (empty encoding) from `[""]` (`"0#"`).

**Complexity:** O(total characters) both directions, O(1) extra beyond output.

**At Google:** this is a miniature of real wire formats — protobuf's length-delimited fields and netstrings work exactly this way. Mentioning that you have seen the idea in serialization formats, and why length-prefixing beats escaping (single pass, no payload scanning), lands well with Google interviewers.

---

## Pattern: set membership for runs

### Worked example: Longest Consecutive Sequence (LC 128)

**Problem:** given an unsorted array, find the length of the longest run of consecutive integers (e.g., `[100, 4, 200, 1, 3, 2]` → 4 for `1,2,3,4`) in O(n).

**Reasoning.** Sorting solves it in O(n log n) — state that, then note the problem explicitly asks for O(n), which is the hint to reach for hashing. Dump everything into a set; now `x + 1 in nums` is O(1), so you *could* walk forward from every element — but walking from every element of a length-L run costs L + (L−1) + ... = O(L²). The insight: only walk from the **start of a run**, and starts are detectable in O(1): `x` starts a run iff `x - 1` is not in the set. Every element is then touched at most twice (once by the start-check loop, once by the single walk over its run), so the total is O(n).

```python
def longest_consecutive(nums: list[int]) -> int:
    num_set = set(nums)
    best = 0
    for x in num_set:                    # iterate the set: duplicates already gone
        if x - 1 in num_set:
            continue                     # not a run start; some other x will cover it
        length = 1
        while x + length in num_set:
            length += 1
        best = max(best, length)
    return best
```

**Complexity:** O(n) time on average (hash operations; say "average" — a senior candidate does not claim worst-case O(n) for hash-based code), O(n) space.

**Likely follow-ups:**

- *Prove the O(n) bound.* Each element is examined once as a potential start; inner-walk steps sum to the total length of all runs ≤ n. The start-of-run guard is what prevents the O(n²) blowup — expect to be asked exactly this.
- *Why iterate `num_set` and not `nums`?* Correct either way, but iterating the array re-checks duplicates pointlessly; with many duplicates the set iteration is strictly less work.
- *Follow the data:* return the run itself (remember the best start), or handle streaming input (maintain interval endpoints in a dict: on insert of x, merge the intervals ending at x−1 and starting at x+1 — a nice harder variant to discuss, no code expected).

---

## Two ideas to know by name

### Boyer–Moore majority vote (LC 169)

Find the element appearing more than n/2 times, O(1) space. Keep a candidate and a counter; matching elements increment, mismatches decrement, and at zero you adopt the current element as the new candidate.

```python
def majority_element(nums: list[int]) -> int:
    candidate, count = None, 0
    for x in nums:
        if count == 0:
            candidate = x
        count += 1 if x == candidate else -1
    return candidate          # valid only because a majority is guaranteed
```

Intuition: every decrement pairs one candidate occurrence against one different element, annihilating both. An element with a strict majority cannot be fully annihilated — more than half the pairs would be needed. Two things to say unprompted: (1) if a majority is *not* guaranteed, a second verification pass (count the candidate) is mandatory; (2) the generalization to elements appearing more than n/3 times (LC 229) runs the same machine with two candidate slots.

### Kadane's algorithm — see chapter 14

Maximum-sum contiguous subarray (LC 53) is historically filed under arrays, but it is really the smallest interesting DP: "best subarray ending here = max(current element, best ending at previous + current)". It is covered with the DP framing it deserves in [chapter 14](14-dynamic-programming.md); cross-reference it when an interviewer says "max subarray" so you can name the technique immediately.

---

## Pitfalls & gotchas

**Algorithmic**

- **Sliding window on signed sums.** The single most common wrong turn in this chapter: "contiguous subarray + sum" does *not* mean window unless values are non-negative. Negatives → prefix sums + hash map (LC 560's whole lesson).
- **Forgetting the empty-prefix seed.** `seen[0] = 1` in LC 560, `{0: -1}` in LC 523/525. Without it, every subarray starting at index 0 is silently dropped. If your answer is off by exactly the from-the-start cases, this is why.
- **Count-then-insert order.** In complement-lookup and prefix-count code, inserting the current element before checking lets it match itself (`target = 2x`, `k = 0` cases). Check first, insert after.
- **Prefix-sum off-by-ones.** Use the (n+1)-length convention with `prefix[0] = 0` and half-open ranges `sum(nums[i:j]) = prefix[j] - prefix[i]`. Mixing inclusive and exclusive conventions mid-solution is how correct ideas produce wrong answers.
- **In-place marking without the duplicate guard.** In cycle-sort placement (LC 41), swapping while `nums[i] != i + 1` loops forever on duplicates; the guard must compare against the *destination* slot (`nums[nums[i] - 1] != nums[i]`).
- **Double-walking rings in spiral traversal.** Single-row or single-column remainders get visited twice without the two boundary guards. Test 1×n and m×1 before saying "done".
- **Destroying markers you still need.** In LC 73, zeroing the first row/column before the interior pass wipes your own flags. Order: record, mark, apply, then resolve the marker row/column last.

**Python-specific**

- **`[[0] * n] * m` aliasing.** This creates m references to *one* row; writing `grid[0][0]` changes every row. Always `[[0] * n for _ in range(m)]`. This bug costs real interview minutes because the symptom (mysterious repeated writes) looks like a logic error.
- **String `+=` in loops.** O(n²) worst case. Accumulate in a list, `"".join` at the end. Same for `s = s[1:]` slicing loops — every slice copies.
- **Lists as dict keys.** Unhashable — convert to `tuple` (Group Anagrams key). Likewise `Counter`/`dict` can't key another dict; use `tuple(sorted(d.items()))` or `frozenset(d.items())` when counts must be the key.
- **Stale zero counts.** After decrementing a Counter, entries with count 0 still exist: they show up in `len(counter)`, iteration, and (on older Pythons) equality checks. When a "number of distinct keys" invariant matters, `del counts[k]` on reaching zero.
- **Tuple-swap with dependent indices.** `nums[i], nums[nums[i]-1] = nums[nums[i]-1], nums[i]` reads a mutated `nums[i]` when resolving the second target. Compute the target index into a local first.
- **Mutating while iterating.** Adding/removing dict or set keys during iteration raises `RuntimeError`. Iterate over a snapshot (`list(d.items())`) or collect changes and apply after.
- **`ord()` arithmetic assumptions.** `ord(ch) - ord("a")` silently misbehaves on uppercase or Unicode input. Ask about the alphabet before committing to a 26-slot array.

## Interview tips

- **Say the brute force in one sentence, then improve it.** "Check all pairs, O(n²); but each element determines its partner, so a hash lookup makes it O(n)" is a complete, senior-sounding opening for the entire two-sum family. Never code the brute force unless asked; never skip *mentioning* it.
- **Ask the three input questions early:** Can values be negative? (Decides window vs. prefix sums.) Are duplicates possible? (Decides dedupe logic and in-place guards.) May I mutate the input? (Decides whether O(1)-space tricks are legal.) Each question signals you know exactly which fork in the road it controls.
- **Name your invariants while coding.** "`seen` holds counts of all prefixes strictly before the current index" — one sentence, said as you type, converts silent coding into a demonstration of control. It also catches your own bugs: if the sentence is awkward to state, the code is probably wrong.
- **Trace before declaring done.** Pick a 3–5 element input that exercises the edge (a negative number, a duplicate, an empty string) and walk your code line by line, out loud. **At Google:** interviewers frequently do not run code — they read it. A candidate who finds their own off-by-one during a self-trace scores better than one whose code happened to be right but who never checked.
- **Claim hash complexity honestly.** "O(1) average per operation, O(n) adversarial worst case, and here the keys are trusted so average is the right model" — that one sentence preempts the standard follow-up.
- **Know your space accounting.** Output arrays conventionally do not count as extra space (LC 238); the input array used as scratch (LC 41, 73) counts as O(1) only if mutation is allowed. State the convention you are using.

## Practice set

Work these in order; they run easy → hard within each band. Do not skip the easies — the goal is speed and zero-defect execution, not novelty.

| Problem | Difficulty | What it teaches |
|---|---|---|
| Contains Duplicate (LC 217) | Easy | Set membership as the baseline hashing reflex |
| Valid Anagram (LC 242) | Easy | Frequency-table equality; Counter fluency |
| Two Sum (LC 1) | Easy | Complement lookup; check-then-insert ordering |
| Majority Element (LC 169) | Easy | Boyer–Moore voting; what the majority guarantee buys |
| Merge Sorted Array (LC 88) | Easy | In-place merge by filling from the back (three pointers) |
| Encode and Decode Strings (LC 271) | Medium | Length-prefix framing; ambiguity-proof serialization |
| Product of Array Except Self (LC 238) | Medium | Prefix/suffix aggregation without division |
| Valid Sudoku (LC 36) | Medium | Composite hash keys (row, col, box) in a single pass |
| Sort Colors (LC 75) | Medium | Dutch national flag partition — full treatment in [chapter 05](05-two-pointers-and-sliding-window.md) |
| Spiral Matrix (LC 54) | Medium | Boundary-shrinking traversal and its two guards |
| Set Matrix Zeroes (LC 73) | Medium | Borrowing the first row/column as O(1) marker space |
| Rotate Image (LC 48) | Medium | Decomposing a transform into transpose + reverse |
| Longest Consecutive Sequence (LC 128) | Medium | Set + start-of-run check for amortized O(n) |
| Subarray Sum Equals K (LC 560) | Medium | Prefix counts in a hash map; why windows fail on negatives |
| Contiguous Array (LC 525) | Medium | 0 → −1 remap; earliest-index map for longest span |
| Continuous Subarray Sum (LC 523) | Medium | Prefix sums modulo k; length-≥-2 bookkeeping |
| First Missing Positive (LC 41) | Hard | Index-as-hash cycle placement; amortized O(n) argument |
| Text Justification (LC 68) | Hard | Pure implementation discipline: greedy line packing, space distribution, last-line rules. **At Google:** a perennial favorite — zero algorithmic tricks, maximal edge-case pressure |

---

[⬅ README](../README.md) · [Next: 05 — Two Pointers & Sliding Window ➡](05-two-pointers-and-sliding-window.md)
