# 12. Tries

A trie (prefix tree) stores a set of strings by sharing common prefixes along tree edges. Its superpower is answering *prefix* questions — "which words start with `app`?", "is any prefix of this stream a dictionary word?" — in time proportional to the query length, independent of how many words are stored. Google reaches for tries in autocomplete/typeahead, dictionary-matching, and word-grid problems; the same structure reappears in the [typeahead system-design case study](../part-3-system-design/22-case-studies-advanced.md), so this chapter does double duty. The data structure is simple; the interview value is in knowing *when* it beats a hash set and how to prune grid searches with it.

---

## Recognition cues

- The problem is about **prefixes**: "starts with", "shortest/longest prefix", autocomplete, "words matching a pattern with wildcards".
- You'll issue **many queries** against a **fixed dictionary** — build once, query cheaply.
- A grid/word search where a plain per-word DFS would repeat prefix work (Word Search II).
- Bitwise "maximum XOR pair" problems — a binary trie over the bits (bridges to [Chapter 16](16-math-and-bit-manipulation.md)).

If you only need exact-match membership with no prefix logic, a `set` is simpler and faster — say so; over-reaching for a trie when a set suffices is a mild negative signal.

## Node design

Two common layouts. In Python, **default to a dict of children** — it's concise, handles any alphabet, and only allocates for characters that actually appear:

```python
class TrieNode:
    def __init__(self) -> None:
        self.children: dict[str, "TrieNode"] = {}
        self.is_word = False               # True if a word ends exactly here
```

The **fixed array of 26** (`children = [None] * 26`, index `ord(ch) - ord('a')`) trades memory for a small constant-factor speedup and is worth mentioning for a known lowercase-only alphabet. It wastes space on sparse nodes, so the dict version is the better default unless the interviewer constrains the alphabet and asks about cache locality.

Optional per-node payloads unlock harder problems: a **count** of words passing through (for prefix-frequency queries), or a stored **list of top-k words/suggestions** (for typeahead). Add them only when the problem needs them.

## Implement Trie (LC 208) — the core operations

**Problem:** support `insert(word)`, `search(word)` (exact), and `startsWith(prefix)`.

```python
class Trie:
    def __init__(self) -> None:
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_word = True

    def _find(self, prefix: str) -> TrieNode | None:
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node

    def search(self, word: str) -> bool:
        node = self._find(word)
        return node is not None and node.is_word    # must land on a word-end

    def starts_with(self, prefix: str) -> bool:
        return self._find(prefix) is not None       # any node suffices
```

The only subtlety is the difference between `search` and `startsWith`: both walk to a node, but `search` additionally requires `is_word` — otherwise `"app"` would "match" merely because `"apple"` was inserted.

**Complexity.** Every operation is O(L) time, L = length of the word/prefix, *independent of the number of stored words* — that's the entire selling point. Space is O(total characters inserted) worst case, less when prefixes are shared.

### When a trie actually beats a hash set

| Need | Trie | Hash set |
|---|---|---|
| Exact membership | O(L), more memory | O(L) to hash, simpler — **prefer set** |
| "Any word with prefix P?" | O(L) natural | O(n·L) scan — **trie wins** |
| Enumerate all words with prefix P | O(subtree) | O(n·L) scan — **trie wins** |
| Streaming char-by-char matching | natural (walk one edge per char) | awkward — **trie wins** |
| Memory with many shared prefixes | shares prefixes | stores each word fully |

State this trade-off out loud; choosing the right structure *and explaining why* is the signal.

---

## Wildcard matching: Add and Search Words (LC 211) — worked example

**Problem:** support `addWord` and `search`, where a search string may contain `'.'` matching **any single character**.

**Reasoning.** Insert is the standard trie insert. Search becomes a small DFS: on a normal character, follow that one edge; on `'.'`, branch into *every* child and succeed if any branch matches. The recursion is over (node, index-in-pattern).

```python
class WordDictionary:
    def __init__(self) -> None:
        self.root = TrieNode()

    def add_word(self, word: str) -> None:
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.is_word = True

    def search(self, word: str) -> bool:
        def dfs(node: TrieNode, i: int) -> bool:
            if i == len(word):
                return node.is_word
            ch = word[i]
            if ch == ".":
                return any(dfs(child, i + 1) for child in node.children.values())
            if ch in node.children:
                return dfs(node.children[ch], i + 1)
            return False
        return dfs(self.root, 0)
```

**Complexity.** Insert O(L). Search is O(L) when there are no dots; each `'.'` multiplies the work by the branching factor, so worst case O(26^(number of dots) · L)-ish — mention that a pattern of all dots degrades to scanning the whole trie level by level. **Follow-ups:** *`'*'` (zero or more)?* → that's regex matching, a different (DP) problem — [Chapter 14](14-dynamic-programming.md). *Bound the dots?* → few dots keeps it cheap, which is the realistic case.

`setdefault` is the idiomatic one-liner for "get the child or create it" — worth knowing ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).

---

## Word Search II (LC 212) — worked example

**Problem:** given a grid of letters and a list of words, return all words that appear as adjacent-cell paths. **At Google:** a classic, precisely because the naive approach is obvious and the trie upgrade is the point.

**Reasoning.** Running Word Search ([Chapter 11](11-backtracking.md)) once per word re-walks shared prefixes over and over — O(W · rows · cols · 4^L). Instead, build **one trie of all the words**, then DFS the grid **once**, walking the trie in lockstep with the path. A cell only continues if the current node has that letter as a child, so all words sharing a prefix are explored together. When you reach a node marked `is_word`, record it.

```python
def find_words(board: list[list[str]], words: list[str]) -> list[str]:
    root = TrieNode()
    for word in words:                     # build the trie; store the word at its end node
        node = root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
        node.word = word                   # attach the full word for easy collection

    rows, cols = len(board), len(board[0])
    found = []

    def dfs(r: int, c: int, node: TrieNode) -> None:
        ch = board[r][c]
        nxt = node.children.get(ch)
        if nxt is None:
            return                         # prune: no word continues this way
        if getattr(nxt, "word", None):
            found.append(nxt.word)
            nxt.word = None                # de-duplicate: don't report the same word twice
        board[r][c] = "#"                  # mark visited
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and board[nr][nc] != "#":
                dfs(nr, nc, nxt)
        board[r][c] = ch                   # restore

    for r in range(rows):
        for c in range(cols):
            dfs(r, c, root)
    return found
```

**Two optimizations interviewers probe for:**
1. **Store the whole word at its end node** (as above) so you collect without reconstructing the path.
2. **Prune the trie as you find words** — setting `nxt.word = None` avoids duplicate reports; a fuller optimization removes leaf nodes with no children so the search shrinks over time. Mentioning leaf-pruning even without coding it signals depth.

**Complexity.** O(rows · cols · 4^L) in the worst case, but dramatically better in practice because the trie cuts every branch that no word extends — the whole reason to use it here. Building the trie is O(total characters in words).

---

## Search Suggestions System (LC 1268) — worked example

**Problem:** given products and a search word typed one character at a time, after each character return up to 3 lexicographically smallest products sharing the typed prefix.

**Two solutions, and the choice matters.**

**Solution A — sort + binary search (simpler, often preferred):** sort the products; for each prefix, binary-search the first product ≥ prefix, then scan forward up to 3 while the prefix still matches.

```python
from bisect import bisect_left

def suggested_products(products: list[str], search_word: str) -> list[list[str]]:
    products.sort()
    result = []
    prefix = ""
    start = 0
    for ch in search_word:
        prefix += ch
        start = bisect_left(products, prefix, start)   # narrowing lower bound each step
        matches = []
        for p in products[start:start + 3]:
            if p.startswith(prefix):
                matches.append(p)
            else:
                break
        result.append(matches)
    return result
```

**Solution B — trie with top-3 stored per node:** at each node, precompute (during insert) the 3 lexicographically smallest words passing through it; then each prefix query is a single O(L) walk returning the stored list. Costs more memory and build time, wins when queries vastly outnumber builds.

**Which to pick?** In an interview, Solution A is usually the better answer — less code, easy to reason about, and O(sort + total prefix work). Bring up the trie version to show you understand the query/build trade-off. This is exactly the tension the [typeahead system design](../part-3-system-design/22-case-studies-advanced.md) resolves at scale with precomputed prefix→top-k tables — the coding problem and the design problem are the same idea at different scales, and connecting them is a strong senior move.

**Complexity.** Solution A: O(n log n) sort + O(total query length) for the scans. Solution B: O(total chars · 3) build, O(L) per query.

---

## Maximum XOR of Two Numbers (LC 421) — worked example

**Problem:** given integers, find the maximum XOR of any pair.

**Reasoning.** The O(n²) pair scan is the baseline. The trie insight: build a **binary trie** of the numbers' bits from most-significant to least. For each number, greedily walk the trie trying to take the *opposite* bit at each level (opposite bits XOR to 1, maximizing the result); if the opposite child exists, go there, else take the same bit. Each query is O(bit-width) = O(32).

```python
def find_maximum_xor(nums: list[int]) -> int:
    HIGH = max(nums).bit_length() - 1 if max(nums) else 0    # top meaningful bit
    root: dict = {}

    def insert(num: int) -> None:
        node = root
        for b in range(HIGH, -1, -1):
            bit = num >> b & 1
            node = node.setdefault(bit, {})

    def best_xor(num: int) -> int:
        node, xor = root, 0
        for b in range(HIGH, -1, -1):
            bit = num >> b & 1
            want = bit ^ 1                 # prefer the opposite bit → contributes 1 at this position
            if want in node:
                xor |= 1 << b
                node = node[want]
            else:
                node = node[bit]           # forced to take the same bit → contributes 0
        return xor

    best = 0
    for num in nums:
        insert(num)                        # insert-then-query; every pair gets considered once
        best = max(best, best_xor(num))
    return best
```

**Complexity.** O(n · 32) time and space — a clean win over O(n²) that also demonstrates modeling a numeric problem as a prefix-tree walk. **Follow-up:** *max XOR with a value constraint (LC 1707)?* → offline queries sorted by the constraint, inserting eligible numbers as you go; same trie, extra bookkeeping.

Here I used plain dicts as trie nodes rather than a class — a legitimate, lightweight style for a binary trie. Know both; the dict-of-dicts form is faster to write under time pressure.

---

## The rest of the trie shelf — recognition level

- **Replace Words (LC 648):** build a trie of dictionary roots; for each word, walk until you hit the shortest stored root and replace. O(total chars).
- **Longest Word in Dictionary (LC 720):** insert all; a word is buildable only if every prefix is also a word — DFS the trie collecting words whose entire path is word-marked, keeping the longest/lexicographically-smallest.
- **Map Sum Pairs (LC 677):** trie with an integer value at each end node and a running prefix-sum per node; `sum(prefix)` reads the subtree total (store deltas on update to handle key reassignment).
- **Prefix and Suffix Search (LC 745):** insert every `suffix + '{' + word` combination (or use two tries) so a `(prefix, suffix)` query becomes a single combined-key lookup — the "wrapped word" trick. Know the idea; it's fiddly to code.
- **Stream of Characters (LC 1032):** insert words **reversed**; on each incoming character, walk the reversed trie backward over the recent-character buffer to detect a completed word — a neat "match a suffix of the stream" application.

## Pitfalls & gotchas

**Algorithmic**

- **Confusing `search` with `startsWith`:** the `is_word` flag is what distinguishes "this is a stored word" from "this is a prefix of one." Forgetting it makes every prefix look like a word.
- **Word Search II without marking visited / without restoring** — you'll reuse cells or corrupt the grid for later starts. Same in-place discipline as [Chapter 11](11-backtracking.md).
- **Forgetting to dedupe** results in Word Search II when the same word is reachable by multiple paths — null out the stored word on first find.
- **Over-engineering:** reaching for a trie when a sorted list + `bisect` or a plain `set` is simpler and sufficient. The interviewer notices unjustified complexity.
- **MSB/LSB direction** in a binary trie: you must insert and query from the most-significant bit so greedy opposite-bit choices maximize correctly.

**Python-specific**

- `node.children.setdefault(ch, TrieNode())` **always constructs** a `TrieNode`, even when `ch` already exists (the argument is evaluated eagerly), so it's a hair wasteful; the `if ch not in ...` form avoids the throwaway allocation. Fine either way in an interview — know the nuance if asked.
- Deep tries (very long words) plus recursive DFS can approach the recursion limit; iterative walks avoid it for pure insert/search.
- Using `getattr(node, "word", None)` (as in Word Search II) tolerates nodes that never had the attribute set — or initialize `self.word = None` in `__init__` for clarity.
- A `dict`-of-children trie has real per-node overhead in CPython; for tight-memory framing mention the array-of-26 or a compressed/radix trie, but don't prematurely optimize.

## Interview tips

1. **Justify the trie against a `set`** in one sentence before building it — "we have repeated prefix queries against a fixed dictionary, so a trie answers each in O(L) regardless of dictionary size." If you can't justify it, use a set.
2. **Draw the trie** for 3–4 short words; the shared-prefix branching makes the algorithm self-evident and catches the `is_word` bug.
3. For grid problems, **lead with the trie upgrade**: "running the single-word search per word repeats prefix work; I'll build one trie and DFS the grid once." Naming that upgrade is the whole point of LC 212.
4. **State O(L) per operation and that it's independent of word count** — that property is why the structure exists.
5. Mention the **storage trade-off** (dict vs array-26, memory vs speed) and the **build-vs-query trade-off** (precomputing top-k per node) — these show you're thinking about the real system, which connects directly to the design rounds.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Implement Trie (LC 208) | Medium | Core insert/search/startsWith; the `is_word` flag |
| Longest Word in Dictionary (LC 720) | Medium | Every-prefix-is-a-word DFS |
| Replace Words (LC 648) | Medium | Shortest-root prefix replacement |
| Map Sum Pairs (LC 677) | Medium | Per-node payloads and prefix sums |
| Design Add and Search Words (LC 211) | Medium | Wildcard DFS over children |
| Search Suggestions System (LC 1268) | Medium | Trie vs sort+bisect trade-off; typeahead bridge |
| Word Search II (LC 212) | Hard | One trie + single grid DFS + pruning |
| Maximum XOR of Two Numbers (LC 421) | Medium | Binary trie, greedy opposite-bit walk |
| Stream of Characters (LC 1032) | Hard | Reversed-trie suffix matching on a stream |
| Prefix and Suffix Search (LC 745) | Hard | The wrapped-key / two-trie trick |

---

[⬅ README](../README.md) · [Next: 13 — Graphs ➡](13-graphs.md)