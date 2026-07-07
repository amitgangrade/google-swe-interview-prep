# 11. Backtracking

Backtracking is systematic brute force: build a candidate solution one choice at a time, abandon a partial candidate the moment it can't lead anywhere ("prune"), and undo the last choice to try the next. Google leans on this family for combinatorial-generation problems (subsets, permutations, partitions) and constraint-satisfaction problems (N-Queens, Sudoku, word search). The reason it's a good senior filter: the *template* is trivial, but doing it well requires honest exponential-complexity analysis, disciplined pruning, and airtight de-duplication logic — three places where under-prepared candidates visibly stumble.

---

## Recognition cues

- "Generate **all** …" / "find **every** …" — enumeration, not optimization. (If it says "count" or "find the best," suspect DP instead — [Chapter 14](14-dynamic-programming.md).)
- Small constraints that scream exponential: n ≤ ~20 for subsets/bitmask, n ≤ ~10–12 for permutations, board sizes ≤ ~9. Tiny bounds are a *license* to search ([Chapter 03](../part-1-foundations/03-complexity-analysis.md)'s constraint table).
- The answer is a sequence of decisions (pick/skip an element, place a piece, choose a digit) with constraints that let you reject partial answers early.

## The universal template

Every backtracking solution is this shape. Internalize it so you spend interview time on the *choices and pruning*, not the scaffolding.

```python
def solve(inputs):
    results = []
    path = []                      # the partial candidate being built

    def backtrack(state):
        if is_complete(state):
            results.append(path[:])    # snapshot — path is mutated in place
            return
        for choice in choices(state):
            if not valid(choice, state):
                continue               # prune: skip choices that can't lead to a solution
            path.append(choice)        # choose
            backtrack(advance(state))  # explore
            path.pop()                 # un-choose (backtrack)

    backtrack(initial_state)
    return results
```

Three non-negotiable details:

1. **`path[:]` (copy) when recording.** `path` is one list mutated throughout; appending it by reference records the same object every time, and it ends up empty. This is the single most common backtracking bug.
2. **Every `append` has a matching `pop`.** The choose/un-choose pair keeps `path` correct across sibling branches. If you `return` early between them, you leak state.
3. **Prune before recursing, not after.** The whole speedup of backtracking over raw enumeration is cutting dead branches early.

## Complexity — say the bounds out loud

Backtracking complexity is *output-sensitive*: it's roughly (number of nodes in the search tree) × (work per node). Memorize these, because **At Google:** interviewers routinely ask "what's the complexity?" and a crisp answer separates you from candidates who wave their hands:

| Problem shape | Count of outputs | Total time |
|---|---|---|
| Subsets of n items | 2ⁿ | O(n · 2ⁿ) (each subset costs O(n) to copy) |
| Permutations of n items | n! | O(n · n!) |
| Combinations C(n, k) | C(n, k) | O(k · C(n, k)) |
| Generate n pairs of parentheses | Catalan(n) ≈ 4ⁿ/n^1.5 | O(n · Catalan(n)) |
| N-Queens | — | O(n!) upper bound, far less with pruning |

The `× n` factor is almost always the cost of copying a completed `path` into results — don't forget it. Pruning changes the *constant and the practical runtime* dramatically but usually not the worst-case bound; be honest about that distinction.

---

## Subsets — the foundational pattern

### Subsets (LC 78) — three views worth knowing

**Problem:** return all subsets of a list of distinct integers.

**View 1 — backtracking (pick/skip via a start index):** the `start` index enforces that we only ever move forward, so each subset is generated exactly once (no permutations of the same set).

```python
def subsets(nums: list[int]) -> list[list[int]]:
    results, path = [], []

    def backtrack(start: int) -> None:
        results.append(path[:])            # every node is a valid subset — record on entry
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1)               # i + 1: don't reuse or revisit earlier elements
            path.pop()

    backtrack(0)
    return results
```

**View 2 — iterative doubling:** start with `[[]]`; for each number, append it to copies of every existing subset. Clean and often faster to write.

```python
def subsets_iter(nums: list[int]) -> list[list[int]]:
    result = [[]]
    for x in nums:
        result += [subset + [x] for subset in result]
    return result
```

**View 3 — bitmask enumeration:** each integer in `[0, 2ⁿ)` encodes a subset by its set bits. Bridges to [Chapter 16](16-math-and-bit-manipulation.md).

```python
def subsets_bitmask(nums: list[int]) -> list[list[int]]:
    n = len(nums)
    return [[nums[i] for i in range(n) if mask >> i & 1]
            for mask in range(1 << n)]
```

All three are O(n · 2ⁿ). Know the backtracking version cold (it generalizes to constraints the other two can't handle) and mention the alternatives to show range.

### Subsets II (LC 90) — the level-skip dedupe rule

**Problem:** the input has duplicates; return all *unique* subsets.

**The rule that recurs everywhere in this chapter:** sort first, then within a single recursion level, skip a value equal to the previous one. "Same level" is the key phrase — using a duplicate is fine at a *deeper* level (that's a different position in the subset), but choosing it as the *sibling* of an identical earlier choice produces a duplicate subset.

```python
def subsets_with_dup(nums: list[int]) -> list[list[int]]:
    nums.sort()
    results, path = [], []

    def backtrack(start: int) -> None:
        results.append(path[:])
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue                   # skip duplicate at THIS level only
            path.append(nums[i])
            backtrack(i + 1)
            path.pop()

    backtrack(0)
    return results
```

The `i > start` guard is what limits the skip to siblings: the first choice at each level (`i == start`) is always allowed; only repeats *after* it are pruned. Trace `[1, 2, 2]` by hand once — it's the clearest way to see why this works, and interviewers often ask you to justify it.

---

## Permutations

### Permutations (LC 46) — two idioms

**Problem:** all orderings of distinct integers.

**Idiom A — `used` set (or boolean array):** at each position, try every element not yet placed.

```python
def permute(nums: list[int]) -> list[list[int]]:
    results, path = [], []
    used = [False] * len(nums)

    def backtrack() -> None:
        if len(path) == len(nums):
            results.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack()
            path.pop()
            used[i] = False

    backtrack()
    return results
```

**Idiom B — swap in place:** partition the array into "fixed prefix" and "the rest"; swap each candidate into position `k`. Saves the `used` array and the `path` copy overhead, at the cost of slightly trickier reasoning.

```python
def permute_swap(nums: list[int]) -> list[list[int]]:
    results = []

    def backtrack(k: int) -> None:
        if k == len(nums):
            results.append(nums[:])
            return
        for i in range(k, len(nums)):
            nums[k], nums[i] = nums[i], nums[k]     # choose nums[i] for position k
            backtrack(k + 1)
            nums[k], nums[i] = nums[i], nums[k]     # swap back

    backtrack(0)
    return results
```

Both are O(n · n!). Know idiom A by default; reach for B when asked to reduce auxiliary space.

### Permutations II (LC 47) — dedupe with duplicates present

Sort, use a `used` array, and skip a duplicate whose identical predecessor hasn't been used *in the current partial permutation*:

```python
def permute_unique(nums: list[int]) -> list[list[int]]:
    nums.sort()
    results, path = [], []
    used = [False] * len(nums)

    def backtrack() -> None:
        if len(path) == len(nums):
            results.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue           # predecessor duplicate not yet used → skip to avoid mirror
            used[i] = True
            path.append(nums[i])
            backtrack()
            path.pop()
            used[i] = False

    backtrack()
    return results
```

**Why `not used[i-1]`?** When two equal values exist, we force them to always be consumed left-to-right. If `nums[i-1]` is unused, then choosing `nums[i]` first would later let `nums[i-1]` fill the same relative slot — producing an identical permutation via a different path. Blocking that case keeps exactly one representative. This condition trips up almost everyone the first time; be ready to explain it, not just recite it.

---

## Combinations & combination sums

### Combinations (LC 77) — with pruning

**Problem:** all k-length combinations from `1..n`.

The pruning that matters: if not enough numbers remain to fill the combination, stop. With `need = k - len(path)` still to pick, the last viable start is `n - need + 1`.

```python
def combine(n: int, k: int) -> list[list[int]]:
    results, path = [], []

    def backtrack(start: int) -> None:
        if len(path) == k:
            results.append(path[:])
            return
        need = k - len(path)
        for i in range(start, n - need + 2):    # prune: leave room for `need` picks
            path.append(i)
            backtrack(i + 1)
            path.pop()

    backtrack(1)
    return results
```

Without the `n - need + 2` bound the code is still correct but explores doomed branches; adding it is exactly the "prune early" instinct interviewers reward.

### Combination Sum (LC 39) — reuse allowed

**Problem:** distinct candidates, each usable **unlimited** times; find combinations summing to `target`.

The reuse toggle is entirely in the recursion index: pass `i` (not `i + 1`) to allow picking the same element again. Passing `start = i` (never going backward) prevents permutation-duplicates like `[2,3]` and `[3,2]`.

```python
def combination_sum(candidates: list[int], target: int) -> list[list[int]]:
    candidates.sort()                      # enables the early break below
    results, path = [], []

    def backtrack(start: int, remaining: int) -> None:
        if remaining == 0:
            results.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break                      # sorted → all later candidates too big, stop
            path.append(candidates[i])
            backtrack(i, remaining - candidates[i])   # i (not i+1): reuse allowed
            path.pop()

    backtrack(0, target)
    return results
```

### Combination Sum II (LC 40) — each element once, with duplicates

Combine both dedupe ideas: pass `i + 1` (no reuse) **and** apply the level-skip rule for duplicate values.

```python
def combination_sum2(candidates: list[int], target: int) -> list[list[int]]:
    candidates.sort()
    results, path = [], []

    def backtrack(start: int, remaining: int) -> None:
        if remaining == 0:
            results.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break
            if i > start and candidates[i] == candidates[i - 1]:
                continue                   # level-skip duplicates (same rule as Subsets II)
            path.append(candidates[i])
            backtrack(i + 1, remaining - candidates[i])   # i+1: use each element at most once
            path.pop()

    backtrack(0, target)
    return results
```

The `i` vs `i + 1` distinction between 39 and 40 is a favorite thing to probe — be able to state it in one sentence: "39 reuses so it recurses on `i`; 40 uses each once so it recurses on `i + 1`, and additionally dedupes equal values at each level."

---

## Building strings under constraints

### Letter Combinations of a Phone Number (LC 17)

Cartesian product over per-digit letter sets — pure backtracking with no pruning needed:

```python
def letter_combinations(digits: str) -> list[str]:
    if not digits:
        return []
    pad = {"2": "abc", "3": "def", "4": "ghi", "5": "jkl",
           "6": "mno", "7": "pqrs", "8": "tuv", "9": "wxyz"}
    results, path = [], []

    def backtrack(i: int) -> None:
        if i == len(digits):
            results.append("".join(path))
            return
        for ch in pad[digits[i]]:
            path.append(ch)
            backtrack(i + 1)
            path.pop()

    backtrack(0)
    return results
```

### Generate Parentheses (LC 22) — worked example

**Problem:** all valid strings of `n` pairs of parentheses.

**Reasoning.** Instead of generating all 2^(2n) strings and filtering, prune with two invariants maintained as you build: you may add `'('` while `open < n`, and `')'` only while `close < open` (never close more than you've opened). Every leaf is therefore valid by construction — no post-hoc check.

```python
def generate_parenthesis(n: int) -> list[str]:
    results, path = [], []

    def backtrack(open_count: int, close_count: int) -> None:
        if len(path) == 2 * n:
            results.append("".join(path))
            return
        if open_count < n:                 # room to open
            path.append("(")
            backtrack(open_count + 1, close_count)
            path.pop()
        if close_count < open_count:       # only close what's open
            path.append(")")
            backtrack(open_count, close_count + 1)
            path.pop()

    backtrack(0, 0)
    return results
```

**Complexity:** O(n · Catalan(n)) — the number of valid strings times the cost to materialize each. **Follow-ups:** *count only?* → the nth Catalan number, closed-form `C(2n, n)/(n+1)` — recognizing it's Catalan is the point. *Validate an arbitrary string?* → a running counter, [Chapter 08](08-stacks-and-queues.md).

### Palindrome Partitioning (LC 131) — worked example

**Problem:** partition a string so every substring is a palindrome; return all partitionings.

**Reasoning.** At each position, try every prefix; if the prefix is a palindrome, fix it and recurse on the rest. The two-pointer palindrome check is O(len); an optional DP table precomputes all `is_pal[i][j]` in O(n²) to make each check O(1) — mention it as the optimization.

```python
def partition(s: str) -> list[list[str]]:
    results, path = [], []

    def is_pal(lo: int, hi: int) -> bool:
        while lo < hi:
            if s[lo] != s[hi]:
                return False
            lo, hi = lo + 1, hi - 1
        return True

    def backtrack(start: int) -> None:
        if start == len(s):
            results.append(path[:])
            return
        for end in range(start, len(s)):
            if is_pal(start, end):         # prune: only recurse on palindromic prefixes
                path.append(s[start:end + 1])
                backtrack(end + 1)
                path.pop()

    backtrack(0)
    return results
```

**Complexity:** O(n · 2ⁿ) worst case (a string like `"aaaa"` has 2^(n-1) partitionings). **Follow-up:** *minimum cuts (LC 132)?* → that's an optimization, so DP, not backtracking — a clean example of the enumerate-vs-optimize fork.

---

## Grid & board constraint problems

### Word Search (LC 79) — worked example

**Problem:** does a word exist as a path of orthogonally-adjacent cells (no cell reused)?

**Reasoning.** DFS from each cell that matches the first letter; mark cells visited *in place* (temporarily overwrite, then restore) to avoid a separate visited set; prune the instant a letter mismatches.

```python
def exist(board: list[list[str]], word: str) -> bool:
    rows, cols = len(board), len(board[0])

    def dfs(r: int, c: int, i: int) -> bool:
        if i == len(word):
            return True
        if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[i]:
            return False
        board[r][c] = "#"                  # mark visited (temporary)
        found = (dfs(r + 1, c, i + 1) or dfs(r - 1, c, i + 1) or
                 dfs(r, c + 1, i + 1) or dfs(r, c - 1, i + 1))
        board[r][c] = word[i]              # restore — the backtrack step
        return found

    return any(dfs(r, c, 0) for r in range(rows) for c in range(cols))
```

**Complexity:** O(rows · cols · 4^L) where L = len(word); the branching factor is really 3 after the first step (can't go back), but 4^L is the honest upper bound. **Follow-ups:** *search many words at once?* → build a trie of the words and DFS the grid against it — that's Word Search II ([Chapter 12](12-tries.md)), and naming the trie upgrade is the expected senior move. *In-place marking mutates input* → say it, and offer a visited set if immutability is required.

### N-Queens (LC 51) — worked example

**Problem:** place n queens on an n×n board so none attack each other; return all board configurations.

**Reasoning.** Place one queen per row (that alone eliminates row conflicts). Track threatened columns and both diagonals with sets for O(1) checks. The two diagonal identities are the trick: cells on a `↘` diagonal share `row - col`; cells on a `↙` diagonal share `row + col`.

```python
def solve_n_queens(n: int) -> list[list[str]]:
    results = []
    cols, diag, anti = set(), set(), set()     # threatened columns, r-c, r+c
    placement = []                              # placement[r] = column of the queen in row r

    def backtrack(r: int) -> None:
        if r == n:
            results.append(["." * c + "Q" + "." * (n - c - 1) for c in placement])
            return
        for c in range(n):
            if c in cols or (r - c) in diag or (r + c) in anti:
                continue                        # prune attacked squares
            cols.add(c); diag.add(r - c); anti.add(r + c)
            placement.append(c)
            backtrack(r + 1)
            placement.pop()
            cols.discard(c); diag.discard(r - c); anti.discard(r + c)

    backtrack(0)
    return results
```

**Complexity:** O(n!) branches upper bound, slashed hugely by the three-set pruning. **Follow-up:** *just the count (LC 52)?* → identical, increment a counter instead of building boards; note the known values plateau (there's no closed form — it's computed). This problem is the canonical demonstration that *good pruning is the difference between a solution that runs and one that times out.*

### Sudoku Solver (LC 37) — outline

Find the next empty cell; try digits `1–9`; a digit is valid if absent from its row, column, and 3×3 box; recurse; on failure, erase and try the next. Maintain three arrays of sets (`rows[9]`, `cols[9]`, `boxes[9]`, box index = `(r // 3) * 3 + c // 3`) so validity is O(1) instead of rescanning. Return `True` up the stack on the first complete board (a decision problem, so stop at the first solution). The structure is identical to N-Queens; only the constraint bookkeeping differs.

### Restore IP Addresses (LC 93) — outline

Split the string into exactly 4 segments; each segment is 1–3 digits, numeric value ≤ 255, and has no leading zero (except the literal `"0"`). Backtrack over segment boundaries with those three validity checks as the pruning. It's a bounded search (at most 3^4 = 81 splits), so the pruning is about correctness more than speed.

### Expression Add Operators (LC 282) — outline

**At Google:** a favorite hard problem. Insert `+`, `-`, `*` (or nothing) between digits of a numeric string to reach a target. Two things make it more than a template exercise:

- **The `*` problem:** multiplication binds tighter than the running sum, so you can't just track a running total. Carry an extra parameter `prev` = the value of the last additive operand. For `+operand`: `value + operand`, new `prev = +operand`. For `-operand`: `value - operand`, new `prev = -operand`. For `*operand`: `value - prev + prev * operand` — you *undo* the last term and re-add it multiplied. This "keep the last operand to fix up multiplication" trick is the whole insight.
- **Leading zeros:** an operand like `"05"` is invalid; allow a multi-digit operand only if it doesn't start with `'0'` (a lone `"0"` is fine).

Complexity is roughly O(4ⁿ) over the n−1 gaps. Even as an outline, being able to explain the `prev` fix-up out loud is what earns the signal.

---

## Backtracking vs. dynamic programming — the fork

They share a recursive skeleton, so know when each applies:

- **Backtracking** *enumerates* — it produces every solution, so its output can be exponential and you generally can't memoize (the whole `path` is part of the state).
- **DP** *counts or optimizes* — it collapses many paths into a single best/total per state, so overlapping subproblems can be cached ([Chapter 14](14-dynamic-programming.md)).

Litmus test: "list all partitionings" → backtracking; "minimum cuts" or "number of partitionings" → DP. Some problems (Partition to K Equal Sum Subsets, LC 698) start as backtracking with bucket-filling pruning and upgrade to bitmask DP when n grows — knowing both framings is a senior signal.

## Pitfalls & gotchas

**Algorithmic**

- **Recording `path` by reference** instead of `path[:]` — records aliases that all end empty. The number-one bug.
- **Mismatched choose/un-choose** — a missing `pop` (or a `return` between append and pop) corrupts every sibling branch.
- **Dedupe confusion:** the level-skip guard is `i > start` (or `i > 0 and not used[i-1]` for permutations) — using `i > 0` for the subset/combination case wrongly skips legitimate first-choices.
- **Reuse vs no-reuse:** recursing on `i` reuses the current element; `i + 1` moves past it. Getting this backwards silently changes the problem.
- **No pruning** on N-Queens/Sudoku/word-search → correct but times out. Pruning is not optional at interview scale.
- **Mutating shared input** (in-place grid marking) without restoring it, or without telling the interviewer.

**Python-specific**

- Recursion depth: deep searches (long strings, big boards) can approach Python's ~1000-frame limit; usually fine for interview sizes, but know `sys.setrecursionlimit` and the iterative-stack conversion ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).
- Building result strings with `"".join(path)` from a list is O(total); repeated `str +=` inside recursion is O(n²) — use a list as `path` and join at the leaf.
- Passing mutable default arguments (`def backtrack(path=[])`) shares one list across calls — never do it; thread state explicitly or close over an outer variable.
- Copying with `path[:]` (or `list(path)`) is a shallow copy — fine for lists of immutables, but if `path` held mutable objects you'd need `copy.deepcopy`.

## Interview tips

1. **Write the template first, fill in the four holes** (`is_complete`, `choices`, `valid`, `advance`). Interviewers love seeing the structure appear before the details — it signals you've internalized the pattern.
2. **State the complexity unprompted:** "there are 2ⁿ subsets and copying each is O(n), so O(n·2ⁿ)." This is expected, not bonus.
3. **Justify every prune and every dedupe** in one sentence. "Sorted, so once a candidate exceeds the remaining target, all later ones do too — I can break." That sentence is worth more than the code.
4. **Confirm the output contract:** all solutions? just the count? just existence (stop at first)? It changes whether you keep searching after a hit.
5. **Trace a 3-element input by hand** to demonstrate the choose/explore/un-choose rhythm and to catch dedupe bugs before the interviewer does.
6. If asked to optimize past backtracking, the escalation is usually **memoization/DP** (when counting/optimizing) or **constraint propagation** (Sudoku-style) — name the direction even if you don't code it.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Subsets (LC 78) | Medium | The foundational pick/skip + three views |
| Combinations (LC 77) | Medium | Start index + room-to-fill pruning |
| Permutations (LC 46) | Medium | `used` array vs swap-in-place |
| Letter Combinations (LC 17) | Medium | Cartesian product backtracking |
| Generate Parentheses (LC 22) | Medium | Constraint invariants that prune to validity |
| Combination Sum (LC 39) | Medium | Reuse via recursing on `i` |
| Combination Sum II (LC 40) | Medium | No-reuse + level-skip dedupe |
| Subsets II (LC 90) | Medium | The `i > start` dedupe rule |
| Permutations II (LC 47) | Medium | The `not used[i-1]` dedupe rule |
| Word Search (LC 79) | Medium | Grid DFS + in-place visited marking |
| Palindrome Partitioning (LC 131) | Medium | Prefix validity as the prune |
| Restore IP Addresses (LC 93) | Medium | Bounded search with 3 validity rules |
| N-Queens (LC 51) | Hard | Diagonal-identity pruning with sets |
| Partition to K Equal Sum Subsets (LC 698) | Hard | Bucket-filling prune; the backtracking↔DP fork |
| Expression Add Operators (LC 282) | Hard | The `prev` fix-up for multiplication |

---

[⬅ README](../README.md) · [Next: 12 — Tries ➡](12-tries.md)