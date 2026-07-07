# 08. Stacks & Queues

Python hands you both structures for free — a `list` is a stack, a `collections.deque` is a queue — so this chapter is not about implementing them. It is about *recognizing* when a problem has LIFO or FIFO structure hidden inside it: matching and undoing (parsing problems), deferring elements until a later element resolves them (monotonic stacks), or processing things strictly in arrival order (queues, BFS). The monotonic stack in particular is one of the highest-ROI patterns in all of interview prep: it turns a whole family of "for each element, find the nearest bigger/smaller thing" problems from O(n²) into O(n), and it anchors several Google phone-screen staples (Daily Temperatures, Largest Rectangle in Histogram).

---

## The tools: `list` is your stack, `deque` is your queue

```python
# Stack: plain list, operate on the RIGHT end only.
stack = []
stack.append(x)        # push          — amortized O(1)
top = stack[-1]        # peek          — O(1); guard with `if stack:` first
x = stack.pop()        # pop           — O(1); raises IndexError when empty

# Queue: collections.deque, append right / pop left.
from collections import deque
queue = deque()
queue.append(x)        # enqueue       — O(1)
x = queue.popleft()    # dequeue       — O(1)
front = queue[0]       # peek front    — O(1)
```

Three rules worth internalizing (see [Chapter 02](../part-1-foundations/02-python-interview-toolkit.md) for the underlying container mechanics):

- **Never `list.pop(0)` or `list.insert(0, x)`** to simulate a queue. Both shift every remaining element — O(n) per operation, O(n²) for a full drain. Interviewers notice. `deque` exists precisely for this.
- **`deque` is not a drop-in list replacement.** It gives O(1) at *both ends* but O(k) indexing into the middle (it's a linked list of blocks internally). If you find yourself doing `dq[len(dq)//2]`, you wanted a different structure.
- **`queue.Queue` is for threads, not algorithms.** It carries locking overhead and a blocking API. In interview code, `deque` is always what you mean.

Emptiness checks are just truthiness: `while stack:`, `if not queue:`.

### Recognition cues for the whole family

| You hear / see | Reach for |
|---|---|
| "matching", "balanced", "most recent unmatched", "undo", nested brackets or nested structure | Plain stack |
| "next greater", "previous smaller", "span until a warmer/cheaper day", "how far until X" | Monotonic stack |
| "maximum/minimum of every window", "best candidate that hasn't expired" | Monotonic deque |
| "process in arrival order", "level by level", "first come, first served", shortest path in unweighted graph | Queue / BFS |

---

## Design problems

These are "build the API" questions. They test whether you can pick invariants and defend the complexity of each operation — say your invariant out loud before coding.

### Min Stack (LC 155) — worked example

**Problem.** Design a stack supporting `push`, `pop`, `top`, and `getMin`, each in O(1) time.

**Thinking it through.** Brute force: keep a normal stack and scan it for the min on demand — O(n) `getMin`, rejected. The observation that unlocks O(1): *the minimum only changes when you push a new smaller value, and popping restores exactly the minimum that was in effect before that push.* So the min history is itself stack-shaped. Snapshot the running minimum alongside every element; popping automatically rewinds it.

```python
class MinStack:
    def __init__(self):
        self._stack = []  # (value, min of everything at or below this entry)

    def push(self, val: int) -> None:
        current_min = min(val, self._stack[-1][1]) if self._stack else val
        self._stack.append((val, current_min))

    def pop(self) -> None:
        self._stack.pop()

    def top(self) -> int:
        return self._stack[-1][0]

    def getMin(self) -> int:
        return self._stack[-1][1]
```

**Complexity.** All four operations O(1); space O(n) (each entry stores one extra int).

**Variant: two stacks.** Keep a second stack that only receives values `<=` the current min; pop from it when the main pop equals its top. Saves memory when the min changes rarely. The classic bug: pushing to the min stack only on *strictly* smaller values — then two pushes of the same minimum followed by one pop corrupts `getMin`. Use `<=`.

**Interviewer follow-ups.**
- *Can you do O(1) extra space?* — Yes, by storing encoded differences `val - current_min` and reconstructing on pop. Know it exists; deriving it live is rarely expected.
- *Add `getMax` too?* — Symmetric: store a `(val, min, max)` triple.
- *What should `pop` on an empty stack do?* — LeetCode guarantees valid calls; in production code say so explicitly and raise (`IndexError`) rather than returning a sentinel.

### Implement Queue using Stacks (LC 232) — worked example

**Problem.** Build a FIFO queue using only stack operations, with amortized O(1) per operation.

**Thinking it through.** One stack reverses order; two reversals restore it. Push everything onto an `inbox`; serve `pop`/`peek` from an `outbox`; and — the crucial design decision — refill the outbox by draining the inbox **only when the outbox is empty**. Transferring eagerly on every operation would be O(n) each time; transferring while the outbox still holds elements would interleave old and new elements and break FIFO order (a correctness bug, not just a performance one).

```python
class MyQueue:
    def __init__(self):
        self._in = []    # newest elements, push side
        self._out = []   # oldest elements, reversed, serve side

    def push(self, x: int) -> None:
        self._in.append(x)

    def pop(self) -> int:
        self.peek()               # ensures _out is non-empty
        return self._out.pop()

    def peek(self) -> int:
        if not self._out:
            while self._in:       # lazy transfer, only when needed
                self._out.append(self._in.pop())
        return self._out[-1]

    def empty(self) -> bool:
        return not self._in and not self._out
```

**The amortized O(1) argument** (the part interviewers actually want — see [Chapter 03](../part-1-foundations/03-complexity-analysis.md) for the aggregate method): any individual `pop` can cost O(n) when it triggers a transfer. But track a single element's lifetime: it is pushed onto `_in` once, moved to `_out` at most once, and popped from `_out` at most once — at most three constant-time stack operations *ever*. So n operations cost at most ~3n stack ops total, i.e., amortized O(1) each. Say "amortized" explicitly; claiming plain O(1) is the classic overreach.

**Complexity.** Amortized O(1) per operation (worst case O(n) for a single call); space O(n).

**Interviewer follow-ups.**
- *When is amortized O(1) not good enough?* — Hard real-time / latency-SLO contexts where one O(n) spike is unacceptable; then use a `deque` or ring buffer directly.
- *Make it thread-safe?* — Wrap operations in a lock, or use `queue.Queue`, which exists for exactly this.

### Implement Stack using Queues (LC 225) — briefly

The mirror problem, mostly a teaching exercise (and worth saying so, politely, if asked). Single-queue trick: after enqueueing `x`, rotate the previous `len - 1` elements behind it, so the newest element is always at the front.

```python
from collections import deque

class MyStack:
    def __init__(self):
        self._q = deque()

    def push(self, x: int) -> None:            # O(n)
        self._q.append(x)
        for _ in range(len(self._q) - 1):
            self._q.append(self._q.popleft())   # rotate: newest to the front

    def pop(self) -> int:                       # O(1)
        return self._q.popleft()

    def top(self) -> int:                       # O(1)
        return self._q[0]

    def empty(self) -> bool:
        return not self._q
```

**Complexity.** Push O(n), everything else O(1); space O(n). (You can instead make `pop` the O(n) operation — either trade is acceptable if you state it.)

---

## Parsing & expression evaluation

The unifying mental model: **the stack holds the most recent thing that is still open.** Every problem in this family is a walk over the string that pushes context when something opens (`(`, a digit run, a `k[`) and pops-and-resolves when it closes. Before coding any of these, enumerate the token types and what each one does to the stack — then the code is a transcription.

**Recognition cues:** nested anything (brackets, directories, encoded strings), "valid/balanced", "evaluate", "decode", "most recent unclosed".

### Valid Parentheses (LC 20)

**Problem.** Given a string of `()[]{}`, decide whether every bracket closes the most recently opened one of the same type.

The definition *is* a stack: push openers; a closer must match the top.

```python
def is_valid(s: str) -> bool:
    pairs = {')': '(', ']': '[', '}': '{'}
    stack = []
    for ch in s:
        if ch in pairs:                              # closer
            if not stack or stack.pop() != pairs[ch]:
                return False
        else:                                        # opener (input is brackets-only)
            stack.append(ch)
    return not stack                                 # leftovers = unclosed openers
```

Three failure modes, all covered: closer with empty stack (`"]"`), mismatched pair (`"(]"`), and unclosed openers at the end (`"("`) — the final `return not stack` is the line people forget.

**Complexity.** O(n) time, O(n) space.

### Minimum Remove to Make Valid Parentheses (LC 1249) — worked example

**Problem.** A string contains letters and parentheses; delete the minimum number of parentheses so the result is valid, and return any such result.

**Thinking it through.** Brute force — try subsets of deletions — is exponential; dead on arrival. The insight: a `)` is *forced* to go exactly when no unmatched `(` exists to its left, and any `(` still unmatched at the end of the scan is also forced to go. Both conditions are detectable with a stack of indices: seeing `)` pops a match if one exists, otherwise that `)` is deleted; whatever indices remain in the stack afterward are unmatched `(`s. Everything not forced is kept, so the removal count is minimal.

```python
def min_remove_to_make_valid(s: str) -> str:
    chars = list(s)
    stack = []                       # indices of currently unmatched '('
    for i, ch in enumerate(chars):
        if ch == '(':
            stack.append(i)
        elif ch == ')':
            if stack:
                stack.pop()          # matched
            else:
                chars[i] = ''        # orphan ')': delete
    for i in stack:                  # leftover '(' are orphans too
        chars[i] = ''
    return ''.join(chars)
```

Trace `"lee(t(c)o)de)"`: the final `)` finds an empty stack and is deleted; everything else matches → `"lee(t(c)o)de"`. Trace `"a)b(c)d"`: index 1 deleted, `(c)` matches → `"ab(c)d"`.

Working on a `list` of characters and `''.join`-ing once avoids O(n²) string rebuilding ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).

**Complexity.** O(n) time, O(n) space.

**Interviewer follow-ups.**
- *Only the count of removals, in O(1) extra space?* — Two counters: scan left-to-right counting orphan `)`, and track unmatched `(`; answer is their sum.
- *Multiple bracket types?* — Now nesting order matters and you genuinely need the stack of *which* opener, as in LC 20; the counter shortcut dies.
- *Why is greedy deletion minimal?* — Every deleted bracket is provably unmatched in any valid subsequence containing the kept ones; you delete only forced characters.

### Evaluate Reverse Polish Notation (LC 150)

**Problem.** Evaluate a postfix token list like `["2","1","+","3","*"]` (→ 9). Operands stack up; each operator consumes the top two.

```python
def eval_rpn(tokens: list[str]) -> int:
    ops = {
        '+': lambda a, b: a + b,
        '-': lambda a, b: a - b,
        '*': lambda a, b: a * b,
        '/': lambda a, b: int(a / b),   # C-style truncation toward zero
    }
    stack = []
    for tok in tokens:
        if tok in ops:
            b = stack.pop()             # right operand pops FIRST
            a = stack.pop()
            stack.append(ops[tok](a, b))
        else:
            stack.append(int(tok))
    return stack[0]
```

Two classic bugs live here. **Operand order:** the first pop is the *right* operand — `6 3 -` means `6 - 3`, not `3 - 6`. **Division:** LC 150 truncates toward zero, but Python's `//` floors: `-13 // 5 == -3` while the expected answer is `-2`. `int(a / b)` truncates correctly. Also note token classification: `'-3'.isdigit()` is `False`, so testing `isdigit()` misroutes negative literals — test membership in the operator set instead.

**Complexity.** O(n) time, O(n) space.

### Basic Calculator II (LC 227) — worked example

**Problem.** Evaluate an expression string containing non-negative integers, `+ - * /`, and spaces — no parentheses. Integer division truncates toward zero.

**Thinking it through.** The heavyweight answer is a full shunting-yard/two-stack evaluator — correct, but overkill for four operators in 45 minutes. The insight that collapses it: rewrite the expression as a **sum of signed terms**, where `*` and `/` bind immediately. Keep a stack of finished terms. Each time a number completes, look at the operator *before* it: `+` pushes the number, `-` pushes its negation, and `*`/`/` combine it with the previous term in place (that's precedence, handled). The answer is the sum of the stack.

```python
def calculate(s: str) -> int:
    stack = []          # completed signed terms
    num = 0
    prev_op = '+'       # operator preceding the number being read
    for i, ch in enumerate(s):
        if ch.isdigit():
            num = num * 10 + int(ch)
        if ch in '+-*/' or i == len(s) - 1:     # operator or end: flush the number
            if prev_op == '+':
                stack.append(num)
            elif prev_op == '-':
                stack.append(-num)
            elif prev_op == '*':
                stack.append(stack.pop() * num)
            else:  # '/'
                stack.append(int(stack.pop() / num))  # truncate toward zero
            prev_op = ch
            num = 0
    return sum(stack)
```

Note the two `if`s are deliberately **not** `if/elif`: the last character is usually a digit and must both extend `num` and trigger the flush. Spaces mid-string hit neither branch and fall through harmlessly.

Trace `"3+5 / 2"`: flush at `+` pushes 3; flush at `/` pushes 5; final flush (`i == len-1`, digit `2`) pops 5, pushes `int(5/2) = 2`; `sum([3, 2]) = 5`. ✓

**Complexity.** O(n) time, O(n) space for the term stack.

**Interviewer follow-ups.**
- *O(1) space?* — Keep `total`, `last_term`, `num`: on `+`/`-`, fold `last_term` into `total` and start a new signed term; on `*`/`/`, mutate `last_term`. Same logic, two variables instead of a stack.
- *Why `int(5 / -2)` and not `5 // -2`?* — Truncation vs floor again: `5 // -2 == -3`, spec wants `-2`. (For huge operands where float division could lose precision, use `-(-a // b)` when signs differ — worth *mentioning*.)
- *Add parentheses?* — That's LC 224, next.

**At Google:** the calculator family is a perennial favorite because it layers cleanly — interviewers start with 227 and bolt on parentheses, unary minus, or O(1) space depending on your pace.

### Basic Calculator (LC 224) — the parentheses upgrade

**Problem.** Now the expression has `+`, `-`, parentheses, and unary minus (`"-(2+3)"`), but no `*`/`/`.

With only additive operators, you never need a term stack — just a running `result` and the `sign` of the next term. Parentheses are the stack-worthy part: `(` must *suspend* the current computation and start a fresh one; `)` finishes the inner result and folds it into the suspended outer one. So the stack holds `(result, sign)` frames — exactly a call stack for a recursive-descent parser, made explicit.

```python
def calculate(s: str) -> int:
    result = 0      # running total at the current nesting depth
    sign = 1        # +1 / -1 applying to the next term
    num = 0
    stack = []      # suspended (result, sign) frames from enclosing depths
    for ch in s:
        if ch.isdigit():
            num = num * 10 + int(ch)
        elif ch in '+-':
            result += sign * num
            num = 0
            sign = 1 if ch == '+' else -1
        elif ch == '(':
            stack.append((result, sign))   # suspend outer computation
            result, sign = 0, 1
        elif ch == ')':
            result += sign * num           # close out the inner expression
            num = 0
            outer_result, outer_sign = stack.pop()
            result = outer_result + outer_sign * result
        # spaces: fall through
    return result + sign * num             # flush the final number
```

Unary minus works with no special-casing: in `"-(2+3)"`, the `-` sets `sign = -1` with `num = 0` (a harmless flush of zero), then `(` records that pending sign in the frame. Trace `"(1+(4+5+2)-3)+(6+8)"` → 23. The recursive version (parse until `)` and return) is equally acceptable; the explicit stack sidesteps recursion limits on deeply nested input ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).

**Complexity.** O(n) time; O(d) space for nesting depth d (worst case O(n)).

### Decode String (LC 394) — worked example

**Problem.** Expand an encoding where `k[segment]` means "repeat segment k times", with arbitrary nesting: `"3[a2[c]]"` → `"accaccacc"`.

**Thinking it through.** A recursive-descent parser is the natural first idea and works fine. The iterative version makes the state explicit: while reading a bracketed segment you must remember (1) the string built *before* the bracket and (2) the multiplier attached to it. That pair is pushed on `[` and popped on `]` — at which point the just-finished segment gets multiplied and appended to the restored prefix.

```python
def decode_string(s: str) -> str:
    stack = []       # (prefix built before '[', repeat count for the bracket)
    current = []     # pieces of the segment in progress (list to avoid O(n²) +=)
    num = 0
    for ch in s:
        if ch.isdigit():
            num = num * 10 + int(ch)          # multi-digit counts like 12[ab]
        elif ch == '[':
            stack.append((current, num))
            current, num = [], 0
        elif ch == ']':
            prefix, count = stack.pop()
            prefix.append(''.join(current) * count)
            current = prefix
        else:
            current.append(ch)
    return ''.join(current)
```

Trace `"3[a2[c]]"`: `[` pushes `([], 3)`; `a` accumulates; `[` pushes `(['a'], 2)`; `c` accumulates; first `]` pops → `['a', 'cc']`; second `]` pops → `['accacc' * …]` — precisely `['acc' * 3] = ['accaccacc']`. ✓

**Complexity.** O(m) time and space where m is the *output* length — which can be exponentially larger than the input (`2[2[2[…]]]`), so quote complexity in terms of output, not input. Interviewers respect that distinction.

**Interviewer follow-ups.**
- *Recursive version?* — A helper that consumes an index and returns at `]`; same state, implicit stack.
- *Malformed input?* — Add validation states (digit-before-`[` required, balanced brackets); enumerate token transitions.
- *Why a list for `current`?* — Repeated string `+=` in a loop is O(n²) churn; join once per bracket close.

### Simplify Path (LC 71)

**Problem.** Canonicalize a Unix path: collapse `//`, resolve `.` and `..`, no trailing slash.

`split('/')` does the tokenizing for you; the stack holds confirmed directory names, and `..` pops one if possible.

```python
def simplify_path(path: str) -> str:
    stack = []
    for part in path.split('/'):
        if part in ('', '.'):
            continue                 # empty from '//' or leading '/', or self-reference
        if part == '..':
            if stack:
                stack.pop()          # '..' at root is a no-op
        else:
            stack.append(part)
    return '/' + '/'.join(stack)
```

Edge cases that catch people: `"/../"` → `"/"` (pop on empty is a no-op, not an error), and names like `"..."` or `"a..b"` are *valid directory names* — only exactly `".."` means parent, which the equality check (not a `startswith`) handles.

**Complexity.** O(n) time, O(n) space.

---

## Monotonic stack — the pattern that pays rent

The setup: an array question asks, for each element, something about the **nearest element to the left or right that is greater/smaller** — or a quantity (span, width, area, contribution) derived from those boundaries. Brute force re-scans per element, O(n²). The monotonic stack answers all n queries in one pass, O(n), by maintaining this invariant:

> **The stack holds indices whose query is still unresolved, and their values are kept sorted (monotonic) from bottom to top. The current element resolves — pops — every stacked element it dominates.**

Each index is pushed exactly once and popped at most once, so despite the nested `while`, total work is O(n) — the aggregate/amortized argument again ([Chapter 03](../part-1-foundations/03-complexity-analysis.md)). Store **indices, not values**: you almost always need positions for distances/widths, and you can recover values as `nums[i]`.

**Recognition cues:** "next/previous greater/smaller element", "days until a warmer temperature", "span of days since a higher price", "largest rectangle/area under constraint", "remove digits/letters to make smallest result", "sum over all subarrays of min/max".

### The generic template

"Next strictly greater element's index, for every position" — the shape every variant is edited from:

```python
def next_greater_indices(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [-1] * n            # -1 = no greater element exists to the right
    stack = []                   # indices; nums[stack] non-increasing bottom→top
    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] < x:
            result[stack.pop()] = i      # x is the first greater element for stack top
        stack.append(i)
    return result
```

Reading the four variants off one table — the *pop condition* is the entire difference:

| You want (for each element) | Pop while | Stack values (bottom→top) |
|---|---|---|
| next **strictly greater** | `nums[top] < x` | non-increasing |
| next **greater-or-equal** | `nums[top] <= x` | strictly decreasing |
| next **strictly smaller** | `nums[top] > x` | non-decreasing |
| next **smaller-or-equal** | `nums[top] >= x` | strictly increasing |

**Previous-X queries need no second pass:** at the moment you *push* `i` (after popping), the element now at `stack[-1]` is exactly the previous element that survived the pop condition — e.g., with pop-on-`>=`, the new top is `i`'s previous *strictly smaller* element. One pass can therefore harvest both directions.

### Strict vs non-strict — when it actually matters

For simple "next greater" questions, ties just follow the problem statement. But two situations make strictness load-bearing:

1. **Counting/attribution problems** (LC 907 below, and the width argument in LC 84): when every subarray must be counted *exactly once*, equal elements threaten double-counting. The fix is deliberate asymmetry — strict comparison on one side, non-strict on the other — so each tied group has exactly one owner. If you take one thing from this section, take that.
2. **Greedy build problems** (LC 402, LC 316): popping on *equality* spends a precious removal for zero improvement. Pop only on strict improvement.

### Daily Temperatures (LC 739) — worked example

**Problem.** For each day, how many days until a strictly warmer temperature? 0 if it never comes.

**Thinking it through.** Brute force scans forward from each day: O(n²), and clearly wasteful — a hot day at position j answers *many* cold days at once. So let cold days wait on a stack: each new temperature pops (resolves) every stacked day strictly colder than it. What remains stacked is always non-increasing — a colder day arriving on top of warmer ones just waits.

```python
def daily_temperatures(temps: list[int]) -> list[int]:
    answer = [0] * len(temps)
    stack = []                        # indices awaiting a warmer day; temps non-increasing
    for i, t in enumerate(temps):
        while stack and temps[stack[-1]] < t:
            j = stack.pop()
            answer[j] = i - j         # distance, not value — why we stack indices
        stack.append(i)
    return answer
```

Trace `[73,74,75,71,69,72,76,73]`: 74 resolves 73; 75 resolves 74; 71 and 69 pile up; 72 resolves 69 then 71 (distances 1, 2); 76 resolves 72 and 75 (1, 4); 73 waits forever. → `[1,1,4,2,1,1,0,0]`. ✓

**Complexity.** O(n) time (each index pushed/popped once), O(n) space.

**Interviewer follow-ups.**
- *Isn't the nested loop O(n²)?* — Pre-empt it: every index enters and leaves the stack at most once; total pops ≤ n.
- *"At least as warm" instead of strictly warmer?* — Change the pop to `<=`; be explicit about the tie policy.
- *O(1) extra space?* — Scan right-to-left, and from `i+1` jump via `answer` values (`j += answer[j]`) to skip colder runs; O(n) total by a similar amortization.

### Next Greater Element II (LC 503) — circular arrays

**Problem.** Same "next strictly greater", but the array wraps around; report values, `-1` if none.

The circular trick: run the standard loop for `2n` iterations with index `i % n`, so every element sees the elements "after" it across the wrap. Push only during the first pass — second-pass pushes could only produce answers that the first pass already produced or wrap twice.

```python
def next_greater_elements(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [-1] * n
    stack = []                       # indices from the first pass
    for i in range(2 * n):
        x = nums[i % n]
        while stack and nums[stack[-1]] < x:
            result[stack.pop()] = x
        if i < n:
            stack.append(i)
    return result
```

Trace `[1,2,1]` → `[2,-1,2]`: the trailing 1 finds its greater element (2) on the wrapped pass. The global maximum never pops — its answer stays `-1`, which is correct: nothing is greater.

**Complexity.** O(n) time (2n iterations, ≤ n pops), O(n) space.

### Online Stock Span (LC 901) — the streaming variant

**Problem.** Prices arrive one at a time; for each, report its span — the count of consecutive days ending today with price ≤ today's.

This is "distance to previous *strictly greater*" in streaming form, with one twist: popped elements can never matter again, so collapse each popped run into its span and stack `(price, span)` pairs instead of every raw price.

```python
class StockSpanner:
    def __init__(self):
        self._stack = []             # (price, span); prices strictly decreasing

    def next(self, price: int) -> int:
        span = 1
        while self._stack and self._stack[-1][0] <= price:
            span += self._stack.pop()[1]     # absorb the dominated run
        self._stack.append((price, span))
        return span
```

Trace `[100, 80, 60, 70, 60, 75, 85]` → spans `[1, 1, 1, 2, 1, 4, 6]`: the 75 absorbs the 60 (span 1) and the 70 (span 2) for 4; the 85 absorbs the 75's 4 and the 80's 1 for 6.

**Complexity.** Amortized O(1) per call (each pair pushed/popped once); space O(n) worst case, but only O(#strictly-decreasing runs) live at any time — a point worth making for unbounded streams.

### Largest Rectangle in Histogram (LC 84) — worked example, carefully

**Problem.** Given bar heights, find the area of the largest axis-aligned rectangle that fits entirely under the skyline.

**Thinking it through.** Brute force over (left, right) pairs with a running minimum is O(n²). Reframe per *bar* instead of per *pair*: the best rectangle that uses bar j at its **full height** extends from just after the previous shorter bar to just before the next shorter bar. So: `area(j) = heights[j] × (next_smaller(j) − prev_smaller(j) − 1)`, and the answer is the max over j. Both boundaries come from one monotonic pass: keep stacked indices with strictly increasing heights; when the incoming bar is not taller than the top, the top has *found its right boundary* — pop it and score it. The element under it in the stack is its left boundary, already computed for free.

One mechanical problem remains: bars still stacked at the end never got popped. Appending a **sentinel bar of height 0** forces everything to pop through the same code path — no duplicated scoring logic after the loop.

```python
def largest_rectangle_area(heights: list[int]) -> int:
    stack = []                                # indices; heights strictly increasing
    best = 0
    for i, h in enumerate(heights + [0]):     # sentinel 0 flushes the stack at the end
        while stack and heights[stack[-1]] >= h:
            height = heights[stack.pop()]
            left = stack[-1] if stack else -1     # boundary sentinel: virtual index -1
            best = max(best, height * (i - left - 1))
        stack.append(i)
    return best
```

**Why `width = i − stack[-1] − 1`.** When index j pops, the trigger `heights[j] >= h` means position `i` is the first bar to the right that is *not taller* than j — j's rectangle cannot include i. After the pop, the new `stack[-1]` is the nearest surviving index to the left, and it survives because its height is *strictly less* than `heights[j]` — j's rectangle cannot include it either. Both boundaries are **exclusive**, so the bar count between them is `i − stack[-1] − 1`. With an empty stack, the left boundary is the virtual index `−1` (nothing to the left constrains j), giving width `i − (−1) − 1 = i`. Off-by-one errors here are *the* classic failure; re-derive the formula from "exclusive boundaries" rather than memorizing it.

**Why ties are safe (the `>=` subtlety).** With pop-on-`>=`, an equal-height neighbor pops j early, undercounting j's true width. This never loses the optimum: in a run of equal bars, the *last* one popped extends across the entire run and scores the full-width rectangle. Intermediate undercounts are dominated, and the max survives. (Pop-on-`>` also works — then the *first* bar of the run scores full width instead.) Being able to explain this earns real credit.

Trace `[2,1,5,6,2,3]`: the `2` at i=4 pops 6 (area 6·1=6) then 5 (area 5·2=**10**); the sentinel pops 3 (3), 2 (2·4=8), 1 (1·6=6). Answer 10. ✓

**Complexity.** O(n) time, O(n) space.

**Interviewer follow-ups.**
- *Prove the per-bar reframing is exhaustive.* — Any candidate rectangle has some minimum bar in its range; the rectangle at that bar's full height and maximal width is at least as large. So checking every bar's maximal rectangle covers every candidate.
- *Three-pass version?* — Compute `prev_smaller` / `next_smaller` arrays separately, then one scoring pass. Same O(n), easier to reason about, more code — a legitimate interview choice if the one-pass indices feel risky under pressure.
- *2D version?* — Next.

### Maximal Rectangle (LC 85) — outline

Largest rectangle of 1s in a binary matrix. Reduce to LC 84 row by row: maintain `heights[c]` = number of consecutive 1s ending at the current row in column c (reset to 0 on a 0); each row's `heights` is a histogram, and the best rectangle overall is the best histogram rectangle over all rows — any maximal rectangle has some bottom row, and that row's histogram captures it.

```python
def maximal_rectangle(matrix: list[list[str]]) -> int:
    if not matrix:
        return 0
    heights = [0] * len(matrix[0])
    best = 0
    for row in matrix:
        for c, cell in enumerate(row):
            heights[c] = heights[c] + 1 if cell == '1' else 0
        best = max(best, largest_rectangle_area(heights))
    return best
```

**Complexity.** O(R·C) time (each row is an O(C) histogram pass), O(C) space. A textbook example of "hard problem = easy reduction + known subroutine" — name the reduction before writing code.

### Car Fleet (LC 853)

**Problem.** Cars at given positions/speeds drive toward a target; a faster car that catches a slower one locks into a fleet at the slower speed. How many fleets arrive?

**Insight.** Cars can't pass, so only the order by starting position matters. Compute each car's *solo* arrival time `(target − pos) / speed`, process cars from nearest-to-target outward, and keep a stack of fleet-leader arrival times: a car catches the fleet ahead iff its solo time is ≤ the leader's time (it would arrive sooner but is blocked); otherwise it leads a new fleet.

```python
def car_fleet(target: int, position: list[int], speed: list[int]) -> int:
    stack = []                                    # fleet leaders' arrival times, increasing
    for pos, spd in sorted(zip(position, speed), reverse=True):
        time = (target - pos) / spd
        if not stack or time > stack[-1]:
            stack.append(time)                    # can't catch the fleet ahead
    return len(stack)
```

Note the strict `>`: catching the car ahead *exactly at the target* still counts as one fleet, so equal times merge. Trace target 12, `position=[10,8,0,5,3]`, `speed=[2,4,1,1,3]`: times in position order (10→0) are `1, 1, 7, 3, 12` → stack `[1, 7, 12]` → 3 fleets. ✓

**Complexity.** O(n log n) for the sort, O(n) space. (The "stack" only ever grows — it's really "count increases of a running maximum", but the stack framing is how you'll recognize it.)

### Remove K Digits (LC 402) — worked example (greedy meets stack)

**Problem.** Delete exactly k digits from a decimal string so the remaining number is as small as possible (no reordering).

**Thinking it through.** Brute force over C(n, k) subsets is hopeless. Think about what a single good deletion looks like: in `1432219`, deleting the `4` beats deleting anything later, because lowering a **more significant digit** dominates every less significant change. Generalizing: scanning left to right, whenever the previous kept digit is *strictly greater* than the current one, deleting that previous digit is never worse — the exchange argument from [Chapter 15](15-greedy-and-intervals.md). That "delete previous while it's bigger" is literally a monotonic non-decreasing stack. Two loose ends: if the scan ends with deletions unspent, the kept digits are non-decreasing, so delete from the *end* (the largest); and strip leading zeros.

```python
def remove_k_digits(num: str, k: int) -> str:
    stack = []
    for d in num:
        while k > 0 and stack and stack[-1] > d:   # strictly greater: popping equal wastes k
            stack.pop()
            k -= 1
        stack.append(d)
    if k:
        stack = stack[:-k]              # digits now non-decreasing; drop the largest tail
    return ''.join(stack).lstrip('0') or '0'
```

Traces: `("1432219", 3)` → pops 4, then 3, then a 2 → `"1219"`. ✓ `("10200", 1)` → pops the 1 → `"0200"` → lstrip → `"200"`. ✓ `("10", 2)` → everything goes → `''` → the `or '0'` fallback returns `"0"`. ✓ That fallback and the lstrip are where most submissions die; test them.

**Complexity.** O(n) time, O(n) space.

**Interviewer follow-ups.**
- *Why is popping on equality wrong?* — It spends a deletion with zero improvement (`"112"` with k=1: popping the equal `1` gives `12`; keeping it gives `11`).
- *Largest number instead?* — Flip the comparison (pop while top < current); same skeleton.
- *Related problems?* — LC 316 below, and LC 321 (Create Maximum Number) composes this exact subroutine.

### Honorable mentions

- **Remove Duplicate Letters (LC 316)** — smallest lexicographic result containing each letter exactly once. Same greedy stack as 402 plus two guards: only pop a letter if it *occurs again later* (track last-occurrence indices), and skip letters already in the stack (an in-stack set). A step up in bookkeeping; excellent practice.
- **Trapping Rain Water (LC 42), stack variant** — pop-based version fills water *layer by horizontal layer*: popping a valley floor bounded by the new bar and the new stack top adds `width × (min(bounding heights) − floor)` water. The two-pointer solution in [Chapter 05](05-two-pointers-and-sliding-window.md) is usually cleaner to write live, but knowing the stack variant shows you see "pop = resolve a bounded region" as a general tool — the same move as LC 84.

### Sum of Subarray Minimums (LC 907) — stretch: contribution counting

**Problem.** Sum `min(subarray)` over all n(n+1)/2 contiguous subarrays, mod 1e9+7.

**Thinking it through.** Enumerating subarrays is O(n²) at best. Flip the summation: instead of "for each subarray, its min", count "for each element, in how many subarrays is *it* the minimum" — then `answer = Σ arr[i] · count(i)`. Element i is the min of every subarray that starts within its left reach and ends within its right reach, where the reach is bounded by the nearest smaller elements: `count(i) = left[i] × right[i]` with `left[i] = i − prev_smaller(i)` and `right[i] = next_smaller(i) − i`.

**The tie trap:** with equal values (`[1, 1]`), symmetric strictness either counts the subarray `[1,1]` twice or zero times. The fix is the deliberate asymmetry from earlier: bound the left reach by the previous **strictly smaller** element, and the right reach by the next **smaller-or-equal** element. Then among tied minima, exactly one — the rightmost — owns each subarray.

```python
def sum_subarray_mins(arr: list[int]) -> int:
    MOD = 10**9 + 7
    n = len(arr)
    left = [0] * n     # i - index of previous STRICTLY smaller element
    right = [0] * n    # index of next smaller-OR-EQUAL element - i
    stack = []
    for i in range(n):
        while stack and arr[stack[-1]] >= arr[i]:   # pop >=  ⇒ strictly smaller survives
            stack.pop()
        left[i] = i - (stack[-1] if stack else -1)
        stack.append(i)
    stack = []
    for i in range(n - 1, -1, -1):
        while stack and arr[stack[-1]] > arr[i]:    # pop >   ⇒ smaller-or-equal survives
            stack.pop()
        right[i] = (stack[-1] if stack else n) - i
        stack.append(i)
    return sum(a * l * r for a, l, r in zip(arr, left, right)) % MOD
```

Verify on `[3,1,2,4]`: contributions `3·1·1 + 1·2·3 + 2·1·2 + 4·1·1 = 3 + 6 + 4 + 4 = 17`. ✓ And `[1,1]`: `1·1·1 + 1·2·1 = 3` — the three subarrays each counted once. ✓

**Complexity.** O(n) time, O(n) space.

The same contribution-counting skeleton solves Sum of Subarray Ranges (LC 2104: run it for max, subtract the min version) and is the analytical heart of LC 84's boundary argument — one template, three hard problems.

---

## Monotonic deque

A deque earns its keep when candidates **expire from the front** while **dominated candidates leave from the back** — i.e., sliding windows. The invariant is the monotonic stack's, plus an eviction rule at the front.

**Recognition cues:** "maximum/minimum of each window of size k", "best previous position within reach", any monotonic-stack cue combined with a range restriction.

### Sliding Window Maximum (LC 239) — recap

Full treatment (and the two-pointer family around it) lives in [Chapter 05](05-two-pointers-and-sliding-window.md); the template is short enough to re-state because LC 862 builds on it:

```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    dq = deque()                     # indices; values strictly decreasing front→back
    out = []
    for i, x in enumerate(nums):
        while dq and nums[dq[-1]] <= x:
            dq.pop()                 # dominated: older AND not larger
        dq.append(i)
        if dq[0] <= i - k:
            dq.popleft()             # expired: out of the window
        if i >= k - 1:
            out.append(nums[dq[0]])  # front is always the window max
    return out
```

O(n) time, O(k) space. The two `while`/`if` guards are the whole idea: back-pops enforce monotonicity, front-pops enforce the window.

### Shortest Subarray with Sum ≥ K (LC 862) — worked example

**Problem.** Shortest contiguous subarray with sum ≥ k — but elements may be **negative**. Return −1 if none exists.

**Thinking it through.** With all-positive elements this is a standard shrinking sliding window (Chapter 05): growing the window only increases the sum, so the window can shrink greedily. Negatives destroy that monotonicity — growing can *decrease* the sum — so the window method is unsound, and that realization is the first thing to say out loud. Fall back to prefix sums ([Chapter 04](04-arrays-strings-hashing.md)): with `P[j] = nums[0] + … + nums[j-1]`, we want the minimum `j − i` such that `P[j] − P[i] ≥ k`. For each right end j, the best i is the **largest** index with `P[i] ≤ P[j] − k`.

Maintain a deque of candidate start indices with strictly increasing prefix values. Two pruning rules, each with a one-line safety argument:

1. **Pop from the back** while `P[back] ≥ P[j]`: index j is *later* with a *no-larger* prefix — any future window starting at `back` is strictly beaten by starting at j. Dominated, gone.
2. **Pop from the front** while `P[j] − P[front] ≥ k`: that's a valid window — record it — and no *future* j′ > j can form a **shorter** window with this same front, so the front is spent. Gone.

Both rules discard only candidates that provably cannot improve the answer; what remains is exactly the useful frontier.

```python
from collections import deque
from itertools import accumulate

def shortest_subarray(nums: list[int], k: int) -> int:
    prefix = [0] + list(accumulate(nums))      # prefix[j] = sum of nums[:j]
    dq = deque()                               # candidate i's; prefix values increasing
    best = len(nums) + 1
    for j, pj in enumerate(prefix):
        while dq and pj - prefix[dq[0]] >= k:  # rule 2: valid window, front is spent
            best = min(best, j - dq.popleft())
        while dq and prefix[dq[-1]] >= pj:     # rule 1: back is dominated by j
            dq.pop()
        dq.append(j)
    return best if best <= len(nums) else -1
```

Traces: `([2,-1,2], 3)` → prefix `[0,2,1,3]`; at j=2 the back-rule evicts index 1 (prefix 2 ≥ 1); at j=3, `3 − prefix[0] ≥ 3` fires → length 3. ✓ `([1,2], 4)` → nothing fires → −1. ✓

**Complexity.** O(n) time — each index enters and leaves the deque at most once — and O(n) space.

**Interviewer follow-ups.**
- *Why is popping the front safe? Might it serve a later j?* — Only with a longer window (`j′ − front > j − front`); we already recorded its best.
- *All elements positive?* — Prefix sums are then strictly increasing, rule 1 never fires, and the deque degenerates into the plain two-pointer window — nice consistency check.
- *Return the subarray itself?* — Record `(front, j)` at each improvement; O(1) extra.

**At Google:** 862 is a known escalation from 209/239 — interviewers use it to see whether you can articulate *why* the easier technique fails before reaching for the harder one. Practice saying the "negatives break window monotonicity" sentence.

---

## Pitfalls & gotchas

**Algorithmic**

- **Peeking or popping an empty stack.** Every `stack[-1]` / `stack.pop()` needs a live `if stack` guard or an argument for why it can't be empty (e.g., a sentinel guarantees non-emptiness).
- **Strictness of comparisons.** Ties are where monotonic-stack solutions silently break: double-counted subarrays (907), wasted deletions (402), wrongly split car fleets (853 needs strict `>`). Decide the tie policy *before* coding and say it.
- **Forgetting the flush.** In LC 84 without the sentinel (and in 227 without the end-of-string trigger), elements still on the stack at loop end never get scored. If your answer only updates on pops, ask "what pops the survivors?"
- **Width off-by-ones.** `i − stack[-1] − 1` counts *between two exclusive boundaries*. Re-derive it each time; don't pattern-match.
- **RPN operand order.** First pop is the right operand. `6 3 -` is 3, not −3.
- **Truncation vs floor.** LC 150/227 truncate toward zero; Python `//` floors negatives. Use `int(a / b)`.
- **503 second-pass pushes.** Pushing indices when `i >= n` corrupts results; guard the push.

**Python-specific**

- **`list.pop(0)` / `list.insert(0, …)`** — O(n) each; the single most common Python queue mistake. `deque.popleft()` ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).
- **`deque[i]` mid-container is O(i)** — only the ends are O(1). Iterate; don't index.
- **`'-3'.isdigit()` is `False`** (and `'②'.isdigit()` is `True`). Classify RPN tokens by membership in the operator set, never by `isdigit`.
- **String `+=` in a loop is O(n²)** — accumulate list pieces and `''.join` once (394, 1249).
- **`queue.Queue` in algorithm code** — thread-safety overhead and a blocking API you don't want; it also has no O(1) peek. Use `deque`.
- **Recursion for deeply nested input** (224, 394): Python's ~1000-frame default limit is reachable with adversarial nesting; the explicit-stack versions in this chapter are immune. Mention this trade-off when you choose recursion.

## Interview tips

- **State the stack invariant out loud** the moment you introduce the stack: *"the stack holds indices of bars with strictly increasing heights; anything the current bar pops has found its right boundary."* One sentence, and the interviewer now trusts the loop you're about to write.
- **Pre-empt the complexity question.** Nested `while` inside `for` looks quadratic; say "each index is pushed once and popped at most once — O(n) total" before being asked. Cross-reference: amortized analysis, [Chapter 03](../part-1-foundations/03-complexity-analysis.md).
- **Parsing problems: enumerate tokens first.** List the token types (digit, operator, `(`, `)`, space) and what each does to your state. Then the code writes itself and edge cases (final flush, unary minus) surface early.
- **Test adversarially, cheaply.** Empty input, single element, all-equal (`[2,2,2]` breaks half of all histogram attempts), strictly increasing, strictly decreasing. Thirty seconds of tracing catches the tie bugs that cost fifteen minutes of debugging.
- **Design questions: clarify the contract** — which operations, amortized or worst-case bounds, what happens on empty pops — *before* writing the class. That's the senior move the question exists to detect.
- **At Google:** expect a medium to escalate — 739 → 84 → 85, or 239 → 862 — inside one 45-minute slot. Write helpers with clean seams (`largest_rectangle_area` as a standalone function) so the follow-up drops in instead of forcing a rewrite.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Valid Parentheses (LC 20) | Easy | The matching invariant; all three failure modes |
| Implement Queue using Stacks (LC 232) | Easy | Lazy transfer; the amortized-O(1) argument |
| Min Stack (LC 155) | Medium | Snapshotting auxiliary state per entry |
| Evaluate Reverse Polish Notation (LC 150) | Medium | Operand order; truncation vs floor; token classification |
| Daily Temperatures (LC 739) | Medium | The canonical monotonic stack; stack indices, not values |
| Simplify Path (LC 71) | Medium | Tokenize-then-stack; edge-case discipline (`".."` vs `"..."`) |
| Decode String (LC 394) | Medium | Stacked (prefix, multiplier) context; output-sized complexity |
| Car Fleet (LC 853) | Medium | Sort + monotonic arrival times; tie policy at the target |
| Next Greater Element II (LC 503) | Medium | Circular arrays via the 2n sweep |
| Basic Calculator II (LC 227) | Medium | Signed-term stack; precedence without parsing |
| Remove K Digits (LC 402) | Medium | Greedy + monotonic stack; leftover-k and leading zeros |
| Largest Rectangle in Histogram (LC 84) | Hard | Sentinel flush; exclusive-boundary width; tie safety |
| Maximal Rectangle (LC 85) | Hard | Reducing 2D to a solved 1D subroutine |
| Shortest Subarray with Sum ≥ K (LC 862) | Hard | Prefix sums + monotonic deque; knowing why sliding window fails |

---

[⬅ README](../README.md) · [Next: 09 — Trees & BSTs ➡](09-trees-and-bsts.md)
