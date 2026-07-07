# 16. Math & Bit Manipulation

This chapter covers the "did you actually understand the machine and the math" problems: bit tricks, modular arithmetic, primes, randomized algorithms, and a little geometry. Individually these are rarely a full 45-minute Google round, but they show up constantly as *components* (a bitmask in a DP, a weighted random pick in a design problem, a gcd to avoid floating-point) and as quick warm-ups. The recurring senior theme is the **Python overflow talk-track**: Python integers are arbitrary-precision, so you never overflow — but you should know exactly where a Java/C++ solution *would*, and how to simulate fixed-width arithmetic when a problem demands it.

---

## Recognition cues

- Problem mentions bits, binary, XOR, "without using `+`", "single number", powers of two, or subsets of ≤ ~20 items (bitmask).
- Counting/number-theory flavor: primes, gcd/lcm, factorials, "modulo 10⁹+7", digit manipulation, base conversion.
- "Random", "uniformly", "weighted", "sample from a stream" → randomized algorithms.
- Points, slopes, "on the same line", rectangle overlap → geometry-lite (and a warning to avoid floats).

## Part I — bit manipulation

### The operator toolkit

| Op | Meaning | Common use |
|---|---|---|
| `a & b` | AND | mask/test bits; `x & 1` = is-odd |
| `a \| b` | OR | set bits |
| `a ^ b` | XOR | toggle; pairing/cancellation |
| `~a` | NOT | bitwise complement (`~a == -a-1` in Python) |
| `a << k` | left shift | multiply by 2ᵏ; build masks (`1 << i`) |
| `a >> k` | right shift | divide by 2ᵏ (floor for non-negatives) |

**Precedence caution:** bitwise operators bind *looser* than comparisons in Python, so `x & 1 == 0` parses as `x & (1 == 0)` — always parenthesize: `(x & 1) == 0`. This is a real, silent bug source.

### Masks as sets

An integer is a set of bit-indices. The four operations to know cold:

```python
mask = 0
mask |= (1 << i)          # add element i
mask &= ~(1 << i)         # remove element i
toggled = mask ^ (1 << i) # toggle element i
present = (mask >> i) & 1 # test element i
```

Two identities that power many tricks:

- **`x & (x - 1)` clears the lowest set bit.** So `x & (x-1) == 0` tests a power of two (for `x > 0`), and looping `x &= x - 1` counts set bits in O(popcount) rather than O(bitwidth).
- **`x & -x` isolates the lowest set bit** (because of two's-complement negation). This is the engine of Fenwick trees ([Chapter 17](17-advanced-topics-and-design-problems.md)).

```python
def count_bits_kernighan(x: int) -> int:
    count = 0
    while x:
        x &= x - 1                # drop the lowest set bit each iteration
        count += 1
    return count
```

Python 3.10+ has `int.bit_count()` (equivalent to `bin(x).count("1")`) — use it and mention the manual version if asked to implement it.

### XOR problems — cancellation is the theme

XOR has three properties that solve a whole problem class: `x ^ x == 0`, `x ^ 0 == x`, and it's commutative/associative (order doesn't matter).

- **Single Number (LC 136):** XOR everything; pairs cancel, the lone element remains. `reduce(xor, nums)` — O(n), O(1).
- **Missing Number (LC 268):** XOR all indices `0..n` with all values; everything cancels except the missing index.
- **Single Number III (LC 260) — worked:** two elements appear once, the rest twice. XOR-all gives `a ^ b`. Any set bit of that result is a bit where `a` and `b` differ; use `diff = xor_all & -xor_all` (lowest differing bit) to partition all numbers into two groups and XOR each separately.

```python
from functools import reduce
from operator import xor

def single_number_iii(nums: list[int]) -> list[int]:
    xor_all = reduce(xor, nums)           # == a ^ b
    low_bit = xor_all & -xor_all          # a bit where a and b differ
    a = 0
    for x in nums:
        if x & low_bit:                   # partition on that bit
            a ^= x
    return [a, xor_all ^ a]               # b = (a^b) ^ a
```

**Single Number II (LC 137)** (every element thrice except one) generalizes: count each bit position mod 3, or use the two-variable "ones/twos" bit-automaton — worth knowing the mod-3 counting idea even if you don't memorize the automaton.

### Counting Bits (LC 338) — the DP recurrence

`dp[i] = dp[i >> 1] + (i & 1)` — a number's popcount is its right-shift's popcount plus its last bit. O(n), a neat bit-DP bridge to [Chapter 14](14-dynamic-programming.md).

```python
def count_bits(n: int) -> list[int]:
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)
    return dp
```

### The Python 32-bit discipline — Sum of Two Integers (LC 371)

**Problem:** add two integers **without `+` or `-`**. The bit approach: `a ^ b` is the sum without carries; `(a & b) << 1` is the carry; repeat until no carry. In a fixed-width language this just works. In Python, integers are unbounded, so negative numbers (with their conceptually-infinite leading 1s) make the carry loop **never terminate** unless you *simulate* 32-bit wraparound with a mask. This is the single most notorious Python bit trap — know it cold.

```python
def get_sum(a: int, b: int) -> int:
    MASK = 0xFFFFFFFF                      # keep only the low 32 bits
    INT_MAX = 0x7FFFFFFF
    while b & MASK:                        # loop until no carry within 32 bits
        carry = (a & b) << 1
        a = a ^ b
        b = carry
    a &= MASK                             # confine to 32 bits
    # reinterpret as signed: values above INT_MAX are negative in two's complement
    return a if a <= INT_MAX else ~(a ^ MASK)
```

Walk the interviewer through *why* the mask is needed ("Python ints don't wrap, so I emulate 32-bit two's complement") — that explanation is the entire point of the problem; the code alone doesn't demonstrate understanding.

### More bit problems, briefly

- **Number of 1 Bits (LC 191)** and **Reverse Bits (LC 190):** direct applications; for reverse, shift the result left and OR in the input's lowest bit, 32 times.
- **Bitwise AND of Numbers Range (LC 201):** the AND of `[m, n]` is the common binary *prefix* of m and n (the differing low bits all get zeroed somewhere in the range) — shift both right until equal, then shift back.
- **Subset enumeration of a mask:** `sub = (sub - 1) & mask` iterates all submasks of `mask` in O(2^popcount) — the engine of subset-partition bitmask DP ([Chapter 14](14-dynamic-programming.md)).
- **UTF-8 Validation (LC 393):** examine the leading bits of each byte to determine how many continuation bytes (`10xxxxxx`) should follow. **At Google:** flavored — mechanical but detail-heavy; a clean state count wins.
- **Gray code:** consecutive values differ by one bit; the sequence is `i ^ (i >> 1)`.

---

## Part II — number theory & math

### GCD, LCM, and fast exponentiation

```python
import math

g = math.gcd(a, b)                        # Euclid, built in
l = a * b // math.gcd(a, b)               # or math.lcm(a, b) in 3.9+
```

**Pow(x, n) (LC 50) — worked (fast/binary exponentiation).** Square the base and halve the exponent; O(log n) multiplications instead of n. Handle negative exponents by inverting.

```python
def my_pow(x: float, n: int) -> float:
    if n < 0:
        x, n = 1 / x, -n
    result = 1.0
    while n:
        if n & 1:                         # odd exponent → fold in one factor of x
            result *= x
        x *= x                            # square the base
        n >>= 1
    return result
```

For **modular** exponentiation use the built-in `pow(base, exp, mod)` — it's fast and overflow-proof; know it exists so you don't hand-roll it.

### Modular arithmetic

Counting problems often ask for the answer **modulo 10⁹+7** (a prime chosen to fit in 32/64 bits and to make modular inverses well-defined). Apply `% MOD` after each addition/multiplication to keep numbers bounded (in Python this is about staying fast, not avoiding overflow). Division under a modulus uses the **modular inverse**: `a / b mod p == a * pow(b, p-2, p) % p` by Fermat's little theorem (p prime). You rarely need to implement this, but naming it when a problem needs modular division is a senior signal.

### Primes — Sieve of Eratosthenes

**Count Primes (LC 204) — worked.** To count primes below n, mark multiples of each prime as composite; O(n log log n), far better than testing each number by trial division.

```python
def count_primes(n: int) -> int:
    if n < 3:
        return 0
    is_prime = [True] * n
    is_prime[0] = is_prime[1] = False
    for i in range(2, int(n ** 0.5) + 1):
        if is_prime[i]:
            for multiple in range(i * i, n, i):   # start at i*i; smaller multiples already marked
                is_prime[multiple] = False
    return sum(is_prime)
```

For a single primality test, **trial division up to √n** suffices. The sieve wins when you need *all* primes up to a bound.

### Base conversion and digit problems

**Excel Sheet Column Title (LC 168) — worked.** This is base-26 with a twist: there's **no zero digit** (columns run A–Z, then AA), so you decrement before each `divmod`.

```python
def convert_to_title(n: int) -> str:
    result = []
    while n:
        n -= 1                            # shift to 0-indexed because there's no 'zero' letter
        n, rem = divmod(n, 26)
        result.append(chr(ord("A") + rem))
    return "".join(reversed(result))
```

The `n -= 1` is the entire difficulty — standard base conversion would produce a phantom zero digit. The reverse direction (**Column Number, LC 171**) is a clean Horner's-rule accumulation: `result = result * 26 + (ord(ch) - ord('A') + 1)`.

Other quick ones: **Roman numerals (LC 13/12)** — a value table plus the "smaller-before-larger means subtract" rule; **Happy Number (LC 202)** — iterate digit-square sums and detect a cycle with Floyd's tortoise/hare ([Chapter 07](07-linked-lists.md)); **Sqrt(x) (LC 69)** — binary search or Newton's method; **Plus One (LC 66)** and **Multiply Strings (LC 43)** — grade-school arithmetic on digit arrays (43 is fiddly carry management; outline it).

---

## Part III — randomized algorithms

**At Google:** these appear more than you'd expect, especially weighted sampling (it underlies load balancing, A/B bucketing, ad selection).

### Fisher–Yates Shuffle (LC 384) — worked, with the correctness note

To shuffle uniformly, walk the array and swap each position `i` with a random position in `[i, n)` (**not** `[0, n)`). The restricted range is what makes it uniform — the naive "swap each element with any random index" produces a biased distribution (n^n equally-likely swap sequences don't map evenly onto n! permutations).

```python
import random

def shuffle(nums: list[int]) -> list[int]:
    a = nums[:]                           # don't mutate the original
    for i in range(len(a)):
        j = random.randrange(i, len(a))   # random index in [i, n) — the key detail
        a[i], a[j] = a[j], a[i]
    return a
```

O(n), and each of the n! orderings is equally likely. Being able to explain *why the naive version is biased* is the interview signal.

### Random Pick with Weight (LC 528) — worked

**Problem:** pick index `i` with probability proportional to `w[i]`.

Build prefix sums of the weights; a uniform random number in `[0, total)` maps to an index via **binary search** on the prefix array — the width of each prefix "bucket" equals its weight.

```python
from bisect import bisect_right
import random

class WeightedPicker:
    def __init__(self, weights: list[int]):
        self.prefix = []
        running = 0
        for w in weights:
            running += w
            self.prefix.append(running)
        self.total = running

    def pick_index(self) -> int:
        target = random.random() * self.total     # uniform in [0, total)
        return bisect_right(self.prefix, target)   # first prefix strictly greater → the bucket
```

O(n) build, O(log n) per pick. **At Google:** a favorite because it composes prefix sums + binary search + probability — three fundamentals in one clean solution.

### Reservoir Sampling — worked (k = 1)

**Problem:** sample one element uniformly from a stream of unknown length (can't store it all) — e.g. **Linked List Random Node (LC 382)**.

Keep the current pick; for the `i`-th element (1-indexed), replace the pick with probability `1/i`. Inductively, every element ends up equally likely.

```python
import random

def get_random(head) -> int:
    chosen = None
    node = head
    count = 0
    while node:
        count += 1
        if random.randrange(count) == 0:   # replace with probability 1/count
            chosen = node.val
        node = node.next
    return chosen
```

**The k=1 proof (state it):** element `i` is chosen at step `i` with prob `1/i`, then *survives* every later step `j>i` with prob `(1 - 1/j)`; the product telescopes to `1/n`. O(n) time, O(1) space. Generalizes to keeping `k` samples (replace a random one of the `k` with probability `k/i`). **Random Pick Index (LC 398)** is the same idea over duplicate positions.

**Rand10 from Rand7 (LC 470)** uses **rejection sampling**: generate a uniform value in a range larger than 10 (e.g. `(rand7()-1)*7 + rand7()` gives 1–49), accept the first 40 and reject the rest to stay uniform; expected calls ≈ 49/40 × 2. The rejection-to-preserve-uniformity idea is the point.

---

## Part IV — geometry-lite

### Max Points on a Line (LC 149) — worked

**Problem:** the maximum number of points that lie on a single straight line.

**Reasoning.** For each anchor point, group the others by the **slope** to the anchor; the largest group + the anchor is the best line through it. The critical detail: **never use floating-point slope** (precision errors merge or split lines wrongly). Represent slope as a reduced integer pair `(dy/g, dx/g)` where `g = gcd(dy, dx)`, normalizing signs so `(1,2)` and `(-1,-2)` hash equal.

```python
import math
from collections import defaultdict

def max_points(points: list[list[int]]) -> int:
    n = len(points)
    if n <= 2:
        return n
    best = 0
    for i in range(n):
        slopes = defaultdict(int)
        for j in range(n):
            if i == j:
                continue
            dy = points[j][1] - points[i][1]
            dx = points[j][0] - points[i][0]
            g = math.gcd(dy, dx)           # gcd(0, x) == |x|; handles vertical/horizontal
            key = (dy // g, dx // g) if g else (0, 0)
            # normalize sign so opposite directions share a key
            if key[1] < 0 or (key[1] == 0 and key[0] < 0):
                key = (-key[0], -key[1])
            slopes[key] += 1
            best = max(best, slopes[key])
    return best + 1                        # + the anchor itself
```

O(n²) time. **At Google:** a classic precisely because the float trap is a correctness landmine — using exact rational slopes is the senior move. Related geometry-lite problems (rectangle overlap/area LC 223, Detect Squares LC 2013) reuse the "compare exact integer coordinates, never floats" principle.

---

## The overflow talk-track — deploy it deliberately

Because Python integers are unbounded, several classic "overflow" concerns vanish — but flagging them shows cross-language depth:

- Computing `mid = (lo + hi) // 2` in binary search: "no overflow in Python; in Java/C++ I'd write `lo + (hi - lo) // 2`." ([Chapter 06](06-binary-search.md))
- Multiplying large numbers or accumulating factorials: "Python handles big ints natively; elsewhere I'd take a modulus or use 64-bit and watch for wraparound."
- Reversing an integer (LC 7) or any 32-bit-constrained problem: "I'll check the ±2³¹ bounds explicitly since the problem specifies 32-bit, even though Python wouldn't overflow."

Drop these as one-liners where relevant — they signal you understand the machine beneath the language, which is exactly what a math/bits round is testing.

## Pitfalls & gotchas

**Algorithmic**

- **Sign/negative handling in bit tricks** — the Sum-of-Two-Integers mask dance is the archetype; any fixed-width bit problem in Python needs explicit masking for negatives.
- **Floating-point slopes** in geometry — use gcd-reduced integer pairs; never hash a float.
- **Biased shuffles** — Fisher–Yates must draw from `[i, n)`, not `[0, n)`.
- **Off-by-one in base conversion** without a zero digit (Excel columns) — the `n -= 1` before `divmod`.
- **Sieve starting multiple** — begin marking at `i*i`, not `2*i`, or you redo work (minor) and, more importantly, get the loop bounds right.

**Python-specific**

- Operator precedence: `x & 1 == 0` is a bug; write `(x & 1) == 0`.
- `~x == -x - 1` (Python's `~` on unbounded ints) — for a fixed-width complement, XOR with a mask instead.
- `>>` on negative numbers is an *arithmetic* shift (sign-extending), which differs from a logical shift — mask if you need logical behavior.
- `random.random()` yields `[0.0, 1.0)`; `random.randrange(a, b)` yields an integer in `[a, b)` — mixing up the half-open bounds skews samples.
- Integer `//` floors toward negative infinity (`-7 // 2 == -4`), and `%` follows suit — occasionally surprising in digit math ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).

## Interview tips

1. **Reach for the standard library first:** `math.gcd`, `math.lcm`, `pow(b, e, m)`, `int.bit_count()`. Reinventing them wastes time; knowing they exist is itself competence.
2. **For any fixed-width bit problem, say the masking plan out loud** before coding — it's the difference between an infinite loop and a solution in Python.
3. **Prove randomized correctness briefly** — the 1/i reservoir argument, the Fisher–Yates range, the weighted-bucket widths. These problems are *about* the probability reasoning.
4. **Never introduce a float where an exact integer will do** (slopes, modular math) — precision bugs are silent and interviewers know to look for them.
5. **Use the overflow talk-track** as a one-liner to show cross-language awareness, then move on — don't belabor it.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Number of 1 Bits (LC 191) | Easy | Kernighan bit-clear loop |
| Counting Bits (LC 338) | Easy | Bit-DP recurrence |
| Reverse Bits (LC 190) | Easy | Shift-and-OR construction |
| Missing Number (LC 268) | Easy | XOR cancellation |
| Single Number (LC 136) | Easy | XOR cancellation, canonical |
| Happy Number (LC 202) | Easy | Cycle detection on a function |
| Plus One (LC 66) | Easy | Digit-array carry |
| Pow(x, n) (LC 50) | Medium | Fast exponentiation |
| Excel Sheet Column Title (LC 168) | Medium | Base-26 with no zero digit |
| Count Primes (LC 204) | Medium | Sieve of Eratosthenes |
| Random Pick with Weight (LC 528) | Medium | Prefix sums + binary search + probability |
| Single Number III (LC 260) | Medium | XOR partition on a differing bit |
| Sum of Two Integers (LC 371) | Medium | The Python 32-bit mask discipline |
| Linked List Random Node (LC 382) | Medium | Reservoir sampling, k=1 |
| Multiply Strings (LC 43) | Medium | Grade-school arithmetic on arrays |
| Max Points on a Line (LC 149) | Hard | Exact rational slopes, no floats |

---

[⬅ README](../README.md) · [Next: 17 — Advanced Topics & Design Problems ➡](17-advanced-topics-and-design-problems.md)