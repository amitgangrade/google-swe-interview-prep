# 14. Dynamic Programming

Dynamic programming is the topic candidates fear most, and the fear is misplaced — DP is not a bag of memorized recurrences, it's one repeatable *derivation process* applied to problems with two properties: **optimal substructure** (the answer is built from answers to smaller subproblems) and **overlapping subproblems** (the same subproblem recurs, so caching pays off). This chapter teaches the process first, then works through every family Google tests, always via the same path: brute-force recursion → identify the state → memoize → (optionally) tabulate → (optionally) optimize space. Master the process and you can *derive* any of these in the room instead of hoping you've seen it. **At Google:** stopping at a clean memoized recursion is frequently the ideal answer — clarity beats a hand-optimized table when the complexity is already right.

---

## Recognition cues

- "Count the number of ways…", "minimum/maximum cost/length/value…", "is it possible to…" over sequences, grids, or choices.
- Choices compound and **overlap**: a naive recursion recomputes the same arguments. (If choices *don't* overlap, it's plain recursion/backtracking — [Chapter 11](11-backtracking.md).)
- Small-ish dimensions that permit polynomial state: string lengths ≤ a few thousand, grids ≤ ~10⁶ cells, "at most k" with small k.
- A greedy attempt has an obvious counterexample. DP is greedy's rigorous cousin: when you can't prove a local choice is safe ([Chapter 15](15-greedy-and-intervals.md)), enumerate choices and cache.

## The reliable derivation path

Follow these five steps *every time*. In an interview, narrate them — the interviewer is grading your derivation, not your recall.

1. **Write the brute-force recursion.** Define a function that answers the problem for a subproblem and recurses on smaller ones. Don't optimize yet — just get a correct exponential solution.
2. **Identify overlapping subproblems.** If the same arguments recur, caching helps. If not, you don't have a DP.
3. **Memoize.** Add `@cache` (or a dict). This alone turns exponential into polynomial and is often the finished answer.
4. **Tabulate (optional).** Convert to a bottom-up table when you want to avoid recursion-depth limits or need a specific iteration order.
5. **Optimize space (optional).** If each state depends only on the last row/few values, keep just those.

### The state-finding catechism

The one question that unlocks every DP: **"To extend a partial solution by one step, what is the minimum I must remember?"** That answer *is* your state.

- The variables in that answer are the **dimensions of the DP** (the function's arguments / the table's axes).
- The ways to take the next step are the **transitions** (the recurrence).
- The smallest honest subproblem is the **base case**.
- **Complexity = (number of distinct states) × (work per transition).** This formula ([Chapter 03](../part-1-foundations/03-complexity-analysis.md)) lets you state the cost the instant you've named the state — do it unprompted.

### Memoized recursion mechanics in Python

`functools.cache` (Python 3.9+) or `lru_cache` memoizes automatically:

```python
from functools import cache

@cache
def f(i, j):
    ...                # arguments must be hashable
```

Pitfalls that bite in interviews:

- **Unhashable arguments.** You can't `@cache` a function taking a `list`. Pass **indices** into a fixed outer array instead of slices — this also avoids O(n) copying per call. (If you truly need a collection as a key, convert to a `tuple`.)
- **Recursion depth.** A 1-D DP over n ≈ 10⁵ recurses ~10⁵ deep and hits Python's ~1000-frame limit. Either `sys.setrecursionlimit(...)` with a comment, or tabulate ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).
- **Stale cache across test cases.** `@cache` persists between calls; call `f.cache_clear()` between independent inputs, or (cleaner) define the memoized helper *inside* the outer function so it's fresh each call.

Defining the helper inside the outer function is the idiom I'll use throughout — it closes over the input, keeps arguments to plain indices, and sidesteps the stale-cache trap:

```python
def solve(nums):
    @cache
    def dp(i):
        ...
    return dp(0)       # fresh cache per call to solve
```

---

## Family 1 — 1-D linear DP

The state is a single index; the answer at `i` depends on a few earlier indices. This is where you build fluency.

**Climbing Stairs (LC 70)** (30 seconds): ways to reach step `i` = ways to `i-1` + ways to `i-2`. It's Fibonacci. `a, b = 1, 1; for _ in range(n): a, b = b, a + b; return a`. Two-variable space. Everything below is this idea with richer transitions.

### House Robber (LC 198) — worked example

**Problem:** maximize the sum of non-adjacent values in a list.

**Derivation.** To decide at house `i`, what must I remember? Just the best totals for the prefixes ending around `i`. State: `dp[i]` = max loot from houses `0..i`. Transition — rob `i` (skip `i-1`): `dp[i-2] + nums[i]`, or skip `i`: `dp[i-1]`. Take the max.

```python
def rob(nums: list[int]) -> int:
    skip, take = 0, 0                      # best if we've decided up to the previous house
    for x in nums:
        skip, take = max(skip, take), skip + x
    return max(skip, take)
```

`skip` = best not taking the previous house; `take` = best having just taken it. Each step is O(1), overall O(n) time / O(1) space. **Follow-ups:** *reconstruct which houses?* → store back-pointers or re-derive by walking the decisions. *2-D grid version?* → that's a different DP (max independent set is NP-hard on general graphs, but a grid/tree has structure).

### House Robber II (LC 213) — reduction

Houses in a **circle**: first and last are now adjacent. The trick is to *reduce to the linear version*: the optimal either excludes the first house or excludes the last, so run House Robber on `nums[1:]` and on `nums[:-1]` and take the max (handle n == 1 separately). Recognizing that a circular constraint splits into two linear cases is a transferable move.

### Decode Ways (LC 91) — worked example

**Problem:** count decodings of a digit string where `1→A … 26→Z`.

**Derivation.** State: `dp[i]` = ways to decode the prefix of length `i`. From position `i`, you can consume one digit (if it's `'1'–'9'`, not `'0'`) or two digits (if they form `10–26`). The `'0'` handling is the whole difficulty: a `'0'` can only be the second digit of `10` or `20` — a leading or stranded `'0'` means zero decodings.

```python
def num_decodings(s: str) -> int:
    if not s or s[0] == "0":
        return 0
    prev2, prev1 = 1, 1                     # dp[0]=1 (empty), dp[1]=1 (valid first char)
    for i in range(1, len(s)):
        cur = 0
        if s[i] != "0":                    # single-digit decode 1–9
            cur += prev1
        if "10" <= s[i - 1:i + 1] <= "26": # two-digit decode 10–26
            cur += prev2
        if cur == 0:                       # a '0' that fits neither → dead string
            return 0
        prev2, prev1 = prev1, cur
    return prev1
```

O(n) / O(1). **Follow-ups:** *`'*'` = any digit 1–9 (LC 639)?* → the state is identical; each branch contributes a *count* of matching digits instead of 0/1. Say "the state doesn't change" out loud — that's the insight. *Return one valid decoding?* → record which step you took and walk it back.

### Word Break (LC 139) — worked example

**Problem:** can `s` be segmented into a sequence of dictionary words? **At Google:** very common.

**Derivation.** State: `dp[i]` = can the prefix of length `i` be segmented? Transition: `dp[i]` is true if some `j < i` has `dp[j]` true **and** `s[j:i]` is a word.

```python
def word_break(s: str, word_dict: list[str]) -> bool:
    words = set(word_dict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True                           # empty prefix is trivially segmentable
    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in words:
                dp[i] = True
                break
    return dp[n]
```

O(n²) substring checks (each slice is O(n), so O(n³) pedantically; bounding word length or using a trie tightens it). **Follow-ups:** *return all segmentations (LC 140)?* → that's enumeration → backtracking with memoization on the suffix, and the output can be exponential ([Chapter 11](11-backtracking.md)). *Why not greedy?* → matching the longest word first fails (`"aaaab"` with `{"a","aa"}`-style traps); DP considers all split points.

### Maximum Subarray (LC 53) — Kadane as DP

**Problem:** maximum sum of a contiguous subarray.

**The DP lens on Kadane:** `best_ending_here` = the max subarray sum that *must end at the current index*. Either extend the previous one or start fresh at the current element:

```python
def max_sub_array(nums: list[int]) -> int:
    best_ending_here = best = nums[0]
    for x in nums[1:]:
        best_ending_here = max(x, best_ending_here + x)   # extend or restart
        best = max(best, best_ending_here)
    return best
```

O(n) / O(1). Seeing Kadane as "a 1-D DP where the state is the best subarray ending here" demystifies a dozen variants. **Maximum Product Subarray (LC 152)** is the important twist: because a negative times a negative flips to large-positive, you must track **both** the max and min product ending here and swap them when the current number is negative:

```python
def max_product(nums: list[int]) -> int:
    cur_max = cur_min = best = nums[0]
    for x in nums[1:]:
        if x < 0:
            cur_max, cur_min = cur_min, cur_max          # negative flips the roles
        cur_max = max(x, cur_max * x)
        cur_min = min(x, cur_min * x)
        best = max(best, cur_max)
    return best
```

### Longest Increasing Subsequence (LC 300) — both ways

**Problem:** length of the longest strictly increasing subsequence.

**O(n²) DP:** `dp[i]` = LIS length ending at `i` = `1 + max(dp[j] for j < i if nums[j] < nums[i])`.

```python
def length_of_lis_dp(nums: list[int]) -> int:
    dp = [1] * len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
```

**O(n log n) patience sorting** — the one worth knowing cold. Maintain `tails`, where `tails[k]` is the **smallest possible tail of any increasing subsequence of length k+1**. For each number, binary-search ([Chapter 06](06-binary-search.md)) the first tail ≥ it and replace it (or append if it extends all):

```python
from bisect import bisect_left

def length_of_lis(nums: list[int]) -> int:
    tails: list[int] = []
    for x in nums:
        i = bisect_left(tails, x)          # first tail >= x (strictly increasing)
        if i == len(tails):
            tails.append(x)                # x extends the longest subsequence
        else:
            tails[i] = x                   # x gives a smaller tail for that length
    return len(tails)
```

Understand what `tails` *means* — it is **not** an actual subsequence, just per-length optimal tails; its *length* is the answer. Interviewers ask "does `tails` hold an LIS?" (no) to check comprehension. **Follow-ups:** *count the LIS (LC 673)?* → augment the O(n²) DP with a count array. *Russian Doll Envelopes (LC 354)?* → sort by width ascending, height **descending** within equal widths (so equal widths can't stack), then LIS on heights — the descending tiebreak is the whole trick.

---

## Family 2 — knapsack (subset-selection DP)

The shared shape: choose a subset of items under a capacity/target constraint. The variants differ on three axes — memorize this table, it tells you the loop structure:

| Variant | Each item used… | Objective | Inner-loop order (1-D) |
|---|---|---|---|
| 0/1 knapsack, subset sum | at most once | max value / feasibility | **descending** capacity |
| Unbounded knapsack, coin change | any number of times | min/max / count | **ascending** capacity |
| Combinations (order-blind count) | — | count | items outer, target inner |
| Permutations (order matters, LC 377) | — | count | target outer, items inner |

### Coin Change (LC 322) — worked example (unbounded, minimize)

**Problem:** fewest coins summing to `amount` (unlimited supply of each coin).

**Derivation.** State: `dp[a]` = fewest coins to make `a`. Transition: `dp[a] = 1 + min(dp[a - c] for each coin c <= a)`. Unbounded reuse → iterate amounts ascending so a coin can be reused within the same pass.

```python
import math

def coin_change(coins: list[int], amount: int) -> int:
    dp = [0] + [math.inf] * amount         # dp[0] = 0 coins
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a:
                dp[a] = min(dp[a], dp[a - c] + 1)
    return dp[amount] if dp[amount] != math.inf else -1
```

O(amount × #coins) / O(amount). **Follow-up:** *return which coins?* → back-pointers.

### Coin Change II (LC 518) — the loop-order lesson

**Problem:** **count** the number of combinations summing to `amount`.

The subtle, frequently-tested point: to count **combinations** (order-blind: `1+2` and `2+1` are the same), put **coins in the outer loop**. Putting the target outer would count **permutations**.

```python
def change(amount: int, coins: list[int]) -> int:
    dp = [1] + [0] * amount                # one way to make 0: choose nothing
    for c in coins:                        # coins OUTER → combinations
        for a in range(c, amount + 1):     # ascending → unbounded reuse
            dp[a] += dp[a - c]
    return dp[amount]
```

Contrast **Combination Sum IV (LC 377)**, which despite its name counts **permutations** — there you swap the loops (target outer, coins inner). Being able to explain *why the loop order changes the meaning* — with the `1+2` vs `2+1` example — is a strong signal; it's the single most common knapsack interview probe.

### Partition Equal Subset Sum (LC 416) — worked example (0/1 subset sum)

**Problem:** can the array be split into two equal-sum halves?

**Derivation.** If total is odd, no. Otherwise the question is "is there a subset summing to total/2?" — 0/1 subset sum. `dp[s]` = is sum `s` achievable? The 1-D optimization requires iterating the inner loop **descending**, so each item is used at most once (ascending would let one item be reused, silently turning it into unbounded knapsack).

```python
def can_partition(nums: list[int]) -> bool:
    total = sum(nums)
    if total % 2:
        return False
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True
    for x in nums:
        for s in range(target, x - 1, -1):     # DESCENDING → each item used once
            dp[s] = dp[s] or dp[s - x]
    return dp[target]
```

**Why descending?** In the 1-D array, `dp[s]` and `dp[s-x]` share storage across items. Descending guarantees `dp[s-x]` still refers to the *previous* item's state when you read it; ascending would read a value already updated *this* item, double-counting `x`. Spell this out — it's the classic senior probe on knapsack.

A Python flourish worth knowing: subset-sum feasibility can be done with a bitset, one shift-or per number — `bits = 1; for x in nums: bits |= bits << x` — then bit `target` of `bits` tells you the answer. It's elegant and fast; mention it as "in Python I could use big-integer bitsets here," but lead with the readable DP. **Target Sum (LC 494)** reduces to this: assigning ± signs to reach a target is equivalent to choosing a positive subset summing to `(total + target) / 2`, then counting subsets.

---

## Family 3 — 2-D grid DP

State is `(row, col)`; you arrive from a small set of neighbors.

**Unique Paths (LC 62):** paths from top-left to bottom-right moving only right/down. `dp[r][c] = dp[r-1][c] + dp[r][c-1]`, one row of rolling storage suffices. (Aside: the closed form is `C(m+n-2, m-1)` — a combinatorics one-liner worth mentioning.) **Unique Paths II (LC 63)** adds obstacles: an obstacle cell contributes 0 ways. **Minimum Path Sum (LC 64):** replace `+` with `cost + min(up, left)`. **Triangle (LC 120):** same idea on a triangular grid, cleanest bottom-up. **Dungeon Game (LC 174)** is the instructive one: you must DP **backward** from the princess because the health constraint depends on the *future* path, not the past — a three-sentence lesson that direction of iteration follows the direction of the dependency.

```python
def min_path_sum(grid: list[list[int]]) -> int:
    m, n = len(grid), len(grid[0])
    dp = [math.inf] * n
    dp[0] = 0
    for r in range(m):
        dp[0] = dp[0] + grid[r][0] if r else grid[0][0]
        for c in range(1, n):
            dp[c] = grid[r][c] + min(dp[c], dp[c - 1])   # dp[c]=up (old), dp[c-1]=left (new)
    return dp[-1]
```

---

## Family 4 — two-sequence / string DP

State is a pair of indices `(i, j)`, one into each string. This family is a Google staple.

### Longest Common Subsequence (LC 1143) — worked example

**Problem:** length of the longest subsequence present in both strings.

**Derivation.** State: `dp[i][j]` = LCS of `a[:i]` and `b[:j]`. If the last characters match, they're in the LCS: `dp[i-1][j-1] + 1`. Otherwise drop one character from either string: `max(dp[i-1][j], dp[i][j-1])`.

```python
def longest_common_subsequence(a: str, b: str) -> int:
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]
```

Trace `a="abcde"`, `b="ace"` on paper and watch the table fill to 3 — that walkthrough builds real intuition for the whole family:

```
      ""  a  c  e
  ""   0  0  0  0
  a    0  1  1  1
  b    0  1  1  1
  c    0  1  2  2
  d    0  1  2  2
  e    0  1  2  3
```

O(mn) / O(mn), reducible to O(min(m,n)) with two rows. **Follow-ups:** *reconstruct the subsequence?* → walk the table from `dp[m][n]`: on a match step diagonally and emit the char, else move toward the larger neighbor. *Delete Operation (LC 583)* and *Min ASCII Delete Sum (LC 712)* are LCS variants — the deletions to make strings equal is `m + n − 2·LCS`. *Longest Common **Substring**?* → different recurrence (reset to 0 on mismatch), don't confuse them.

### Edit Distance (LC 72) — worked example

**Problem:** minimum insert/delete/replace operations to turn `a` into `b`. **At Google:** a classic.

**Derivation.** State: `dp[i][j]` = edits to turn `a[:i]` into `b[:j]`. If last chars match, no new cost: `dp[i-1][j-1]`. Else 1 + the cheapest of three moves, each mapping to one neighboring cell — **replace** (`dp[i-1][j-1]`), **delete** from `a` (`dp[i-1][j]`), **insert** into `a` (`dp[i][j-1]`).

```python
def min_distance(a: str, b: str) -> int:
    m, n = len(a), len(b)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i                       # delete all of a[:i]
    for j in range(n + 1):
        dp[0][j] = j                       # insert all of b[:j]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j - 1],   # replace
                                   dp[i - 1][j],       # delete
                                   dp[i][j - 1])       # insert
    return dp[m][n]
```

The base-row/base-column initialization (turning a string into empty = its length) is where bugs hide — set them explicitly. O(mn). **Follow-up:** *weighted operations?* → multiply each of the three terms by its cost; the structure is unchanged.

### Regular Expression Matching (LC 10) — worked example

**Problem:** does `p` (with `.` = any char, `*` = zero-or-more of the *preceding* element) match all of `s`?

**Derivation.** State: `dp[i][j]` = does `p[:j]` match `s[:i]`? The `*` is the hard case: `p[j-1] == '*'` means the pair `p[j-2..j-1]` can be used **zero times** (skip it: `dp[i][j-2]`) or **one-more time** if `p[j-2]` matches `s[i-1]` (consume one `s` char: `dp[i-1][j]`). A plain char or `.` matches when the char lines up and `dp[i-1][j-1]` held.

```python
def is_match(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for j in range(1, n + 1):              # empty s vs patterns like a*b*c*
        if p[j - 1] == "*":
            dp[0][j] = dp[0][j - 2]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == "*":
                zero = dp[i][j - 2]        # the char+* matches zero occurrences
                one_more = (p[j - 2] in (s[i - 1], ".")) and dp[i - 1][j]
                dp[i][j] = zero or one_more
            elif p[j - 1] in (s[i - 1], "."):
                dp[i][j] = dp[i - 1][j - 1]
    return dp[m][n]
```

The empty-`s` base row (patterns like `a*b*` match the empty string) is the most-forgotten piece. O(mn). *Wildcard Matching (LC 44)* is a cousin where `*` matches any *sequence* independently (not tied to a preceding char) — the recurrence differs, so don't paste this one in.

---

## Family 5 — palindromes

**Longest Palindromic Substring (LC 5):** the DP table works, but **expand-around-center** is simpler and O(1) space — for each of the 2n−1 centers (each char, and each gap between chars), expand while the two sides match:

```python
def longest_palindrome(s: str) -> str:
    if not s:
        return ""
    start, end = 0, 0

    def expand(lo: int, hi: int) -> tuple[int, int]:
        while lo >= 0 and hi < len(s) and s[lo] == s[hi]:
            lo, hi = lo - 1, hi + 1
        return lo + 1, hi - 1              # last matching bounds

    for i in range(len(s)):
        for lo, hi in ((i, i), (i, i + 1)):        # odd- and even-length centers
            l, r = expand(lo, hi)
            if r - l > end - start:
                start, end = l, r
    return s[start:end + 1]
```

O(n²) time, O(1) space. **Palindromic Substrings (LC 647)** counts them with the same expansion. **Longest Palindromic *Subsequence* (LC 516)** is LCS of `s` with `reversed(s)`, or an interval DP. **Palindrome Partitioning II (LC 132)** (min cuts) is a 1-D DP over cut positions layered on a precomputed palindrome table — an optimization, hence DP not backtracking.

---

## Family 6 — interval DP

State is a **range** `[i, j]`; you solve it by choosing a split point or a "last event" `k` inside the range, combining subranges `[i, k]` and `[k, j]`. Iterate by **increasing interval length** so subranges are ready.

### Burst Balloons (LC 312) — worked example

**Problem:** bursting balloon `i` yields `nums[i-1] * nums[i] * nums[i+1]`; the neighbors shift after each burst. Maximize total coins.

**The key inversion:** forward, "which balloon to burst first" is a mess because neighbors change. Instead think about which balloon is burst **last** in a range — when balloon `k` is last in `(i, j)`, its neighbors are exactly the range boundaries `i` and `j` (everything else inside is already gone). That makes the subproblems independent.

```python
def max_coins(nums: list[int]) -> int:
    balloons = [1] + nums + [1]            # padding boundaries
    n = len(balloons)
    dp = [[0] * n for _ in range(n)]       # dp[i][j] = max coins bursting all strictly between i and j
    for length in range(2, n):             # distance between the boundaries
        for i in range(n - length):
            j = i + length
            for k in range(i + 1, j):      # k = last balloon burst in (i, j)
                coins = balloons[i] * balloons[k] * balloons[j]
                dp[i][j] = max(dp[i][j], dp[i][k] + coins + dp[k][j])
    return dp[0][n - 1]
```

O(n³) time / O(n²) space. The "think about the last operation, not the first" reframe recurs in interval DP (matrix-chain multiplication, Minimum Cost to Merge Stones) — it's the transferable lesson.

---

## Family 7 — state-machine DP

Model the problem as a small set of **states** with transitions per step — natural for the stock-trading series.

- **Best Time to Buy and Sell Stock (LC 121):** one transaction — track the running min price; barely DP.
- **LC 122 (unlimited):** greedy — sum every upward step (equivalently, a two-state hold/cash machine).
- **With Cooldown (LC 309) — worked below.**
- **With fee (LC 714):** subtract the fee on each sell transition.
- **At most k transactions (LC 123 = k2, LC 188 = general k):** add a transaction-count dimension.

### Best Time with Cooldown (LC 309) — worked example

Three states each day, with a one-day cooldown after selling:

```
  hold  = own a share       →  stay held, or buy today (only from `rest`)
  sold  = just sold today    →  must come from `hold`
  rest  = idle / cooled down →  stay rested, or arrive from yesterday's `sold`
```

```python
def max_profit_cooldown(prices: list[int]) -> int:
    hold, sold, rest = -math.inf, 0, 0
    for p in prices:
        hold, sold, rest = (
            max(hold, rest - p),           # keep holding, or buy today from rest
            hold + p,                      # sell today
            max(rest, sold),               # stay idle, or cool down after a sale
        )
    return max(sold, rest)                 # end holding nothing
```

O(n) / O(1). The habit to build: **draw the state diagram in text first**, list legal transitions, *then* translate — the code becomes transcription. The general k-transaction version (LC 188) adds a `for t in range(1, k+1)` layer with `buy[t]`/`sell[t]` arrays; if `k >= n // 2` it collapses to the unlimited (greedy) case — a nice optimization to mention.

---

## Family 8 — DP on grids/DAGs via memoized DFS

When states form a **DAG** (no cycles among dependencies), top-down memoized DFS is often the cleanest expression — no explicit ordering needed, the recursion discovers it.

### Longest Increasing Path in a Matrix (LC 329) — worked example

**Problem:** longest strictly increasing path in a grid (4-directional).

**Derivation.** `dp(r, c)` = longest increasing path starting at `(r, c)` = `1 + max(dp(neighbor))` over strictly-greater neighbors. Crucially, **no visited set is needed**: strict increase means you can never revisit a cell, so the dependency graph is a DAG and `@cache` is safe.

```python
def longest_increasing_path(matrix: list[list[int]]) -> int:
    if not matrix:
        return 0
    rows, cols = len(matrix), len(matrix[0])

    @cache
    def dp(r: int, c: int) -> int:
        best = 1
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and matrix[nr][nc] > matrix[r][c]:
                best = max(best, 1 + dp(nr, nc))
        return best

    return max(dp(r, c) for r in range(rows) for c in range(cols))
```

O(rows·cols) states, O(1) transition each → O(rows·cols) total. **At Google:** a favorite precisely because the "why is no visited set needed?" question tests whether you understand the DAG property. **Knight Probability (LC 688)** is a probability-DP cousin: `dp(k, r, c)` = probability of staying on the board after `k` moves = average of the 8 next-cell probabilities.

---

## Family 9 — bitmask DP

When a dimension is "**which subset** of a small set (n ≤ ~20) have I used/visited?", encode it as the bits of an integer. State is `(mask, ...)`; transitions flip one bit.

- **Partition to K Equal Sum Subsets (LC 698):** the [Chapter 11](11-backtracking.md) backtracking upgrades to `dp[mask]` = can the chosen items (bits in `mask`) be packed into complete buckets? — memoize on the used-item mask.
- **The TSP template** (shortest tour visiting all nodes): `dp[mask][i]` = min cost to have visited exactly `mask`, currently at node `i`. O(2ⁿ · n²).

```python
def tsp(dist: list[list[int]]) -> int:
    n = len(dist)
    FULL = (1 << n) - 1

    @cache
    def dp(mask: int, i: int) -> int:      # min cost to finish the tour from node i, `mask` already visited
        if mask == FULL:
            return dist[i][0]              # return to start
        best = math.inf
        for j in range(n):
            if not (mask >> j & 1):
                best = min(best, dist[i][j] + dp(mask | (1 << j), j))
        return best

    return dp(1, 0)                        # start at node 0, only it visited
```

**Shortest Path Visiting All Nodes (LC 847)** is a close relative solved with **BFS over `(node, mask)` states** — a reminder that "DP" and "BFS over a state graph" are the same idea when transitions have unit cost. Enumerating subsets of a mask (`sub = (sub - 1) & mask`) connects to [Chapter 16](16-math-and-bit-manipulation.md).

---

## Family 10 — tree DP

The state is a subtree; each node returns a small tuple of sub-answers that its parent combines in O(1). Full treatment is in [Chapter 09](09-trees-and-bsts.md); the canonical exhibit is **House Robber III (LC 337)** — each node returns `(rob_this, skip_this)`:

```python
def rob_tree(root) -> int:
    def dfs(node):
        if not node:
            return 0, 0                    # (robbed, skipped)
        l, r = dfs(node.left), dfs(node.right)
        robbed = node.val + l[1] + r[1]    # if we rob node, children must be skipped
        skipped = max(l) + max(r)          # children free to choose their best
        return robbed, skipped
    return max(dfs(root))
```

The pattern "return a tuple of states per subtree, combine at the parent" generalizes to tree coloring, tree matching, and diameter-style problems.

## Counting DP, MOD, and digit DP (brief)

**Counting DP** replaces `max`/`min` with `+` and typically wants the answer modulo `10⁹+7` — apply `% MOD` after each addition ([Chapter 16](16-math-and-bit-manipulation.md) on why that prime). **Digit DP** counts numbers in `[0, N]` with some digit property; state is `(position, tight?, started?, accumulated-property)` where `tight` marks whether you're still bounded by `N`'s prefix. It's rare and advanced — recognize the shape ("count numbers ≤ N with digit constraint"), sketch the state, and note it's a stretch topic rather than memorizing a template.

```python
# Digit DP skeleton — recognize, don't memorize
def count_valid(N: int) -> int:
    digits = list(map(int, str(N)))
    @cache
    def dp(pos: int, tight: bool, prop) -> int:
        if pos == len(digits):
            return 1 if is_ok(prop) else 0
        limit = digits[pos] if tight else 9
        total = 0
        for d in range(0, limit + 1):
            total += dp(pos + 1, tight and d == limit, update(prop, d))
        return total
    return dp(0, True, initial_prop)
```

---

## Talking DP in the interview

The behaviors that turn a correct DP into a *strong* DP round:

1. **Derive out loud, don't recall.** Start from brute-force recursion; narrate the state-finding catechism. Even if you recognize the problem, showing the derivation is what's graded.
2. **State the recurrence in English before coding:** "the state is the best I can do considering the first `i` items with `c` capacity remaining." One sentence prevents most bugs.
3. **Announce complexity as states × transition, unprompted** — the instant you name the state.
4. **Stop at memoized recursion if it's optimal.** Convert to tabulation only when asked, when recursion depth is a real risk, or when you need a specific fill order. Don't perform ceremony.
5. **Optimize space only after correctness**, and say what you're collapsing ("each row depends only on the previous, so one array suffices").
6. **Handle the common escalations gracefully:** reconstruct one optimal solution (store choices/back-pointers), reduce space (rolling array), or "constraints grew so the O(2ⁿ) backtracking dies — now I need DP." Recognizing *when* a problem crosses from backtracking into DP is itself a senior signal.

## Pitfalls & gotchas

**Algorithmic**

- **Wrong or incomplete state** — the root cause of most failures. If your recurrence needs information you didn't store, the state is too small; add a dimension.
- **Base cases** (empty string/array, zero capacity, single element) — get them explicit and correct; string-DP base rows are a notorious bug nest.
- **Knapsack loop order:** descending for 0/1 (item used once), ascending for unbounded; items-outer for combinations, target-outer for permutations. Getting this backward silently solves a different problem.
- **Off-by-one between "length i" and "index i"** in string DP — pick one convention (I use "prefix of length i", so `s[i-1]` is the current char) and hold it.
- **Iterating in the wrong direction** relative to the dependency (Dungeon Game needs backward). The fill order must respect what each state depends on.

**Python-specific**

- `@cache` on an unhashable argument raises `TypeError` — pass indices, not lists/slices. Slicing in recursive calls also silently makes each call O(n).
- Recursion depth on 1-D DP over ~10⁵ elements overflows the stack — tabulate or raise the limit *with a comment*.
- `@cache` persists across test cases — clear it or define the helper inside the outer function.
- `[[0]*n]*m` creates `m` references to **one** row — every "row" mutates together. Use `[[0]*n for _ in range(m)]` ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)). This bug is especially vicious in grid DP.
- `math.inf` is a float; if a problem needs exact large integers, use a big sentinel int instead to avoid float contamination of `min`/`max`.

## Interview tips

1. **Practice the derivation, not the answers.** Drill "find the state" on unfamiliar problems until it's reflexive — that skill transfers; memorized recurrences don't.
2. **Group problems by family** as you practice (this chapter's ten). Recognizing "this is interval DP" collapses a scary problem into a known template.
3. **Write the memoized version first** — it's closer to how you reason, easier to get right, and often the final answer. Tabulate only on demand.
4. **Draw the table** for small inputs on 2-D problems; watching it fill catches transition and base-case errors instantly.
5. **When greedy tempts you, find the counterexample or prove it.** If you can't prove the greedy choice safe, DP over the choices — and say that's why.
6. Say the magic sentence for space: "each state depends only on the previous row, so I can roll to O(n)."

## Practice set

Tiered by family — do them roughly in this order.

| Problem | Difficulty | Family / what it teaches |
|---|---|---|
| Climbing Stairs (LC 70) | Easy | 1-D, Fibonacci shape |
| Min Cost Climbing Stairs (LC 746) | Easy | 1-D with per-step cost |
| House Robber (LC 198) | Medium | Take/skip 1-D |
| House Robber II (LC 213) | Medium | Circular → two linear reductions |
| Decode Ways (LC 91) | Medium | 1-D with tricky `'0'` cases |
| Word Break (LC 139) | Medium | 1-D feasibility over splits |
| Maximum Subarray (LC 53) | Medium | Kadane as DP |
| Maximum Product Subarray (LC 152) | Medium | Track max & min together |
| Coin Change (LC 322) | Medium | Unbounded knapsack, minimize |
| Coin Change II (LC 518) | Medium | Counting; combinations loop order |
| Partition Equal Subset Sum (LC 416) | Medium | 0/1 subset sum; descending loop |
| Target Sum (LC 494) | Medium | Reduction to subset count |
| Longest Increasing Subsequence (LC 300) | Medium | O(n²) and O(n log n) tails |
| Unique Paths (LC 62) | Medium | 2-D grid counting |
| Minimum Path Sum (LC 64) | Medium | 2-D grid optimization |
| Longest Common Subsequence (LC 1143) | Medium | Two-sequence DP foundation |
| Edit Distance (LC 72) | Medium | Three-op two-sequence DP |
| Longest Palindromic Substring (LC 5) | Medium | Expand-around-center |
| Palindromic Substrings (LC 647) | Medium | Center expansion counting |
| Best Time with Cooldown (LC 309) | Medium | State-machine DP |
| Interleaving String (LC 97) | Medium | Two-sequence boolean DP |
| Longest Increasing Path in Matrix (LC 329) | Hard | Memoized DFS on a DAG |
| Burst Balloons (LC 312) | Hard | Interval DP, "last operation" |
| Regular Expression Matching (LC 10) | Hard | `*` two-case string DP |
| Best Time to Buy/Sell IV (LC 188) | Hard | k-transaction state machine |

---

[⬅ README](../README.md) · [Next: 15 — Greedy & Intervals ➡](15-greedy-and-intervals.md)