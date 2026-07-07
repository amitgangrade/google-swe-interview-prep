# 09. Trees & BSTs

Trees are the highest-frequency data structure in Google coding interviews, and the good news for a rusty candidate is that the space is *compressible*: perhaps 80% of tree problems are one of three recursion shapes applied to a fifteen-line template. This chapter names those shapes, drills the traversals until they're reflexive, works through the problems Google actually asks (maximum path sum, vertical order, distance-k, serialization), and then gives binary search trees the separate treatment their ordering invariant deserves. Throughout, the discipline is the same: define what your function does for *one* subtree, trust it on the children, and state your space complexity in terms of tree height — with the balanced-vs-skewed caveat said out loud.

---

## TreeNode and the recursion mindset

Every problem below assumes the LeetCode node definition. Write it from memory without ceremony:

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

The single most useful sentence in tree recursion: **define what the function returns for one subtree, then trust that definition on the children.** You do not mentally trace into the leaves — that way lies madness and 20 lost minutes. You verify two things only: the base case (almost always `if node is None`), and the combining step (given *correct* answers for `node.left` and `node.right`, does this line produce the correct answer for `node`?). That is structural induction, and it is the entire skill.

### The three answer-flow patterns — memorize these names

Information in a tree recursion flows in one of three directions. Naming the flow *before* you code is both a design aid and a strong interview signal; this chapter reuses these names constantly.

| Pattern | Information flows | Function shape | Canonical problems |
|---|---|---|---|
| **Return-up** | children → parent | `f(node) -> value` | Max Depth 104, Balanced 110, House Robber III 337 |
| **Pass-down** | parent → children, via arguments | `f(node, state) -> value` | Validate BST 98, Count Good Nodes 1448, Path Sum 112/113 |
| **Global-accumulator** | every node → an enclosing "best" | `f(node) -> helper value`, plus `nonlocal best` | Diameter 543, Max Path Sum 124 |

The tell for global-accumulator: **the value the recursion must return to keep itself working differs from the value the problem asks for.** Diameter is the classic — the recursion needs each subtree's *height*, but the answer is a *path length* observed somewhere in the middle. When you feel that mismatch, don't fight it: return the helper value, accumulate the answer on the side (or return a tuple, if you prefer purity — both are interview-acceptable).

---

## Traversals — the substrate everything runs on

### Recursive depth-first traversals

All three are the same three lines permuted; the *position of the visit* relative to the recursive calls is the entire difference.

```python
def preorder(node):           # node, left, right
    if node:
        visit(node)
        preorder(node.left)
        preorder(node.right)

def inorder(node):            # left, node, right
    if node:
        inorder(node.left)
        visit(node)
        inorder(node.right)

def postorder(node):          # left, right, node
    if node:
        postorder(node.left)
        postorder(node.right)
        visit(node)
```

Time O(n) — every node visited once. Space O(h) for the call stack, where h is the tree height: O(log n) balanced, O(n) skewed. Say that qualification every single time; it is free credit.

### Iterative inorder — the one to know cold

Interviewers ask for iterative inorder both directly and as the engine inside BST problems (Kth Smallest 230, BST Iterator 173, Validate BST 98). The idea: an explicit stack replaces the call stack. Dive left as far as possible, pushing deferred nodes; pop to visit; then repeat the dive from the popped node's right child.

```python
def inorder_iterative(root: TreeNode | None) -> list[int]:
    result = []
    stack = []                    # ancestors whose left side is done being explored
    node = root
    while node or stack:
        while node:               # dive left, deferring each node
            stack.append(node)
            node = node.left
        node = stack.pop()        # leftmost unvisited node
        result.append(node.val)
        node = node.right         # now its right subtree, same dance
    return result
```

Trace on the BST `2 ← (1, 3)`: dive pushes 2 then 1; pop 1 (visit), right is None; pop 2 (visit); dive to 3; pop 3. Output `[1, 2, 3]` — sorted, because inorder on a BST *is* sorted order. The loop condition `while node or stack` is the part people fumble: `node` non-None means "still diving", non-empty stack means "ancestors still owed a visit".

Time O(n); space O(h).

### Iterative preorder

Simplest of the three — a stack of pending subtrees, push right before left so left pops first:

```python
def preorder_iterative(root: TreeNode | None) -> list[int]:
    if not root:
        return []
    result = []
    stack = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right:                # right pushed first ⇒ left processed first
            stack.append(node.right)
        if node.left:
            stack.append(node.left)
    return result
```

### Iterative postorder — the two-stack (reversed preorder) trick

True one-stack postorder needs a "last visited" pointer and is fiddly under pressure. The reliable trick: produce **node, right, left** (a mirrored preorder, one comparison changed), then reverse it into **left, right, node**.

```python
def postorder_iterative(root: TreeNode | None) -> list[int]:
    if not root:
        return []
    result = []
    stack = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)       # building node-right-left
        if node.left:                 # left pushed first ⇒ right processed first
            stack.append(node.left)
        if node.right:
            stack.append(node.right)
    return result[::-1]               # reversed ⇒ left-right-node
```

Time O(n); space O(n) for the result-reversal version (call it out; the one-stack version is O(h) but harder to write correctly live).

### BFS level-order — the level-size loop

The template with the frozen level size is the one to burn in, because half the BFS problems (right side view, zigzag, level averages) need level boundaries:

```python
from collections import deque

def level_order(root: TreeNode | None) -> list[list[int]]:
    if not root:
        return []
    levels = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):    # freeze size: exactly one level's nodes
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        levels.append(level)
    return levels
```

`len(queue)` is evaluated once per level, *before* children start arriving — that is the entire mechanism. Time O(n); space O(w) where w is the maximum width, up to n/2 for the last level of a complete tree — so O(n) worst case, and note that BFS space is width-bound while DFS space is height-bound. On bushy trees DFS is cheaper; on skewed trees BFS is.

### Which traversal is the answer?

| Traversal | Order | Reach for it when |
|---|---|---|
| Inorder | left, node, right | BSTs — it yields sorted order (98, 230, 173, 99) |
| Preorder | node, left, right | Copying/serializing (297), root-first construction (105) |
| Postorder | left, right, node | Bottom-up aggregation: heights, subtree sums, tree DP (110, 543, 124, 337, 968) |
| BFS | by levels | Anything phrased per-level (102, 199, 103), or "shallowest/nearest" |

One-line existence note: **Morris traversal** achieves O(1)-space inorder by temporarily threading right pointers through the tree; know the name and the trade-off (it mutates and restores the tree), and spend zero prep time implementing it.

---

## The return-up family: depth, symmetry, balance, diameter

### Maximum Depth of Binary Tree (LC 104) — worked example, pattern-setter

**Problem.** Return the number of nodes on the longest root-to-leaf path.

**Thinking it through.** This is the purest return-up problem, worth doing slowly *because* it's easy — the shape recurs in everything harder. Define: `max_depth(node)` returns the depth of the subtree rooted at `node`. Base case: the empty tree has depth 0. Combine: a node's deepest path goes through whichever child is deeper.

```python
def max_depth(root: TreeNode | None) -> int:
    if root is None:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

That's the whole solution, and *how you talk about it* is the point: "I define the function's contract, handle the empty tree, and trust the recursion on both children." No tracing into leaves.

**Complexity.** Time O(n); space O(h) call stack — O(log n) balanced, O(n) skewed. State the assumption.

**Interviewer follow-ups.**
- *Iterative?* — BFS counting levels with the level-size loop, or DFS with an explicit stack of `(node, depth)` pairs. Have the `(node, depth)` version in your fingers; it is the generic recursion-to-iteration recipe from [Chapter 02](../part-1-foundations/02-python-interview-toolkit.md).
- *What breaks on a 10⁶-node skewed tree?* — Python's ~1000-frame recursion limit: `RecursionError`. Mention `sys.setrecursionlimit` and prefer the iterative version when depth is adversarial.
- *Minimum depth instead?* — Careful: a node with one child is not a leaf, so `min` over children is wrong when one side is None (LC 111's trap).

### Invert Binary Tree (LC 226) — briefly

Swap children everywhere. Return-up in its smallest form (the returned values are just the subtrees themselves):

```python
def invert_tree(root: TreeNode | None) -> TreeNode | None:
    if root:
        root.left, root.right = invert_tree(root.right), invert_tree(root.left)
    return root
```

The simultaneous tuple assignment dodges the temp-variable shuffle. Time O(n), space O(h).

### Same Tree (LC 100) and Subtree of Another Tree (LC 572)

Structural comparison is recursion on **two trees in lockstep** — the base cases are the entire problem:

```python
def is_same_tree(p: TreeNode | None, q: TreeNode | None) -> bool:
    if p is None and q is None:
        return True                     # both absent: match
    if p is None or q is None or p.val != q.val:
        return False                    # one absent, or values differ
    return (is_same_tree(p.left, q.left)
            and is_same_tree(p.right, q.right))
```

Symmetric Tree (LC 101) is the same lockstep recursion mirrored — compare `left.left` with `right.right` and `left.right` with `right.left`.

Subtree check: try `is_same_tree` anchored at every node of the host tree.

```python
def is_subtree(root: TreeNode | None, sub_root: TreeNode | None) -> bool:
    if root is None:
        return sub_root is None
    if is_same_tree(root, sub_root):
        return True
    return is_subtree(root.left, sub_root) or is_subtree(root.right, sub_root)
```

**Complexity.** O(n · m) worst case (host size n, pattern size m) — think a host of all 4s and a pattern of all 4s with one differing leaf. Follow-up escalation: serialize both trees preorder *with null markers* and do substring search (KMP / rolling hash) for O(n + m); or Merkle-hash every subtree bottom-up and compare hashes. Knowing the escalation exists matters more than executing it in 45 minutes.

### Balanced Binary Tree (LC 110)

Height-balanced: every node's subtree heights differ by ≤ 1. The naive top-down version calls `max_depth` per node — O(n log n) balanced, O(n²) skewed. The senior version computes height *and* balance in one postorder pass, smuggling the failure signal through the height return value:

```python
def is_balanced(root: TreeNode | None) -> bool:
    def check(node: TreeNode | None) -> int:
        """Height of the subtree, or -1 if it is unbalanced anywhere."""
        if node is None:
            return 0
        left = check(node.left)
        if left == -1:
            return -1                   # short-circuit the failure upward
        right = check(node.right)
        if right == -1:
            return -1
        if abs(left - right) > 1:
            return -1
        return 1 + max(left, right)

    return check(root) != -1
```

Return-up with an in-band error value — a pattern worth naming, since `-1` can't be a real height. Time O(n), space O(h).

### Diameter of Binary Tree (LC 543) — worked example: enter the global accumulator

**Problem.** Longest path between any two nodes, measured in **edges**; the path need not pass through the root.

**Thinking it through.** Brute force: for every node, the longest path *through* it is `height(left) + height(right)`; take the max over nodes. Computed naively that's O(n²) of repeated height work. The fix is the diameter *mismatch*: the recursion needs to hand each parent a **height**, but the answer is the best **left + right** seen at any node. That is precisely the global-accumulator tell from the pattern table — return the helper value, record the candidate answer as a side effect.

```python
def diameter_of_binary_tree(root: TreeNode | None) -> int:
    best = 0

    def height(node: TreeNode | None) -> int:
        nonlocal best
        if node is None:
            return 0
        left = height(node.left)                 # height in NODES of left subtree
        right = height(node.right)
        best = max(best, left + right)           # path through node, in EDGES
        return 1 + max(left, right)

    height(root)
    return best
```

Why `left + right` is edges: with height counted in nodes, a node with leaf children gets `1 + 1 = 2` — and the leaf-to-leaf path through it has exactly 2 edges. The units work out, but only because heights are node-counts; keep your units straight and say which convention you're using. A single-node tree gives `best = 0`, correct.

**Complexity.** Time O(n); space O(h).

**Interviewer follow-ups.**
- *Avoid `nonlocal`?* — Return `(height, best_so_far)` tuples and combine; pure but noisier. Both fine; pick one and be fluent.
- *Diameter in nodes, not edges?* — `best = max(best, left + right + 1)`. Clarify the unit before coding; interviewers deliberately leave it ambiguous.
- *N-ary tree?* — Track the top two child heights per node (LC 1522); same accumulator shape.

The `nonlocal` line matters: without it, `best = max(...)` inside the closure creates a *new local* and Python raises `UnboundLocalError` — a classic live-coding stumble (see Pitfalls).

---

## Lowest common ancestor

### LCA of a Binary Tree (LC 236) — worked example

**Problem.** Given the root and two nodes p and q guaranteed to exist in the tree, return their lowest common ancestor (a node may be its own ancestor).

**Thinking it through.** Brute force: record root-to-p and root-to-q paths, then compare — two passes plus storage, workable but clunky. The celebrated recursion defines: `f(node)` returns p or q if the subtree contains exactly one of them (whichever it saw), the LCA if it contains both, else None. Then at each node: if the left and right calls *both* return something, p and q are split across the two subtrees and `node` is their lowest meeting point. If only one side returns something, pass it up unchanged.

```python
def lowest_common_ancestor(root: TreeNode | None,
                           p: TreeNode, q: TreeNode) -> TreeNode | None:
    if root is None or root is p or root is q:
        return root                    # found a target (or ran out of tree)
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    if left and right:
        return root                    # p, q split across subtrees: this is the LCA
    return left or right               # bubble up whichever side found anything
```

Two subtleties worth voicing. First, `root is p` returns immediately *without* searching below p — correct because if q is inside p's subtree, p is the LCA anyway. Second, the guarantee that both nodes exist is load-bearing: with it, "left and right both non-None" is the *only* way a node becomes the LCA, and a single non-None result really means "the other target is below it or absent from this subtree entirely."

**Complexity.** Time O(n); space O(h).

**Interviewer follow-ups.**
- *p or q might not exist?* — The plain version can wrongly return p when q is absent. Fix: recurse fully and return `(found_p, found_q, lca)` triples, or count found targets; answer only if both confirmed.
- *Parent pointers available?* — That's LC 1650: climb from p collecting ancestors in a set, then climb from q until you hit the set — or the elegant two-pointer switcheroo, exactly the Intersection of Two Linked Lists trick from [Chapter 07](07-linked-lists.md).
- *Millions of (p, q) queries on a static tree?* — Preprocess: Euler tour + sparse-table RMQ, or binary lifting — name them, don't implement.

### LCA of a BST (LC 235) — the bounds-walk

In a BST you don't need postorder logic at all: the LCA is the first node whose value falls *between* p and q — walking from the root, go right while both targets are larger, left while both are smaller, stop at the split point.

```python
def lowest_common_ancestor_bst(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    lo, hi = min(p.val, q.val), max(p.val, q.val)
    node = root
    while node:
        if node.val < lo:
            node = node.right
        elif node.val > hi:
            node = node.left
        else:
            return node                # lo <= node.val <= hi: the split point
    return None                        # unreachable given valid input
```

**Complexity.** Time O(h), space O(1) — the BST invariant converts a structural search into an ordered descent. This 236-vs-235 pair is the cleanest illustration of why BSTs get their own section below.

## Path problems — the global accumulator earns its keep

### Binary Tree Maximum Path Sum (LC 124) — worked example

**Problem:** find the maximum sum over all paths in the tree, where a path is any chain of connected nodes (it need not pass through the root or touch a leaf).

**Thinking it through.** The hard part is that a path can *bend* at any node — go up through it and back down. So define two different quantities and keep them straight: the **gain** a subtree can contribute to a path continuing upward (node value plus the better of the two child gains, never both), and the **best bending path anchored at this node** (node value plus *both* child gains). The first is what the recursion returns; the second can never be extended, so it goes into the global accumulator. Negative child gains would only drag a path down — clamp them to zero, which is exactly "don't include that subtree."

```python
import math

def max_path_sum(root: TreeNode) -> int:
    best = -math.inf

    def gain(node: TreeNode | None) -> int:
        nonlocal best
        if node is None:
            return 0
        left = max(gain(node.left), 0)      # clamp: never accept a negative contribution
        right = max(gain(node.right), 0)
        best = max(best, node.val + left + right)   # path that bends here — recorded, not returned
        return node.val + max(left, right)          # path that continues upward — returned
    gain(root)
    return best
```

**Complexity.** Time O(n), space O(h).

**Interviewer follow-ups.**
- *Why can't the recursion return the bent value?* — A bent path can't be extended by the parent; returning it would let the parent build an illegal Y-shaped "path." The return-up/record-globally split is the whole solution.
- *All values negative?* — The clamps make both child gains 0 and `best` still sees each single node (`node.val + 0 + 0`), so the answer is the largest node. Initializing `best = 0` instead of −∞ is the classic bug here.
- *Return the path itself?* — Track argmax alongside: store the best (node, used-left?, used-right?) and reconstruct by walking the recorded choices.

**At Google:** a perennial favorite precisely because it separates candidates who apply the pattern names from those who fuse "returned value" and "answer" into one confused quantity.

### Path Sum III (LC 437) — prefix sums climb a tree

**Problem:** count downward paths (start anywhere, go only toward leaves) whose values sum to a target.

**Thinking it through.** Brute force starts a downward sum at every node: O(n²) on skewed trees, O(n log n) balanced — fine to say. The optimal move imports the subarray-sum-equals-K technique from [Chapter 04](04-arrays-strings-hashing.md): on the *current root-to-node path*, a path ending here with sum `target` exists for every ancestor prefix equal to `running − target`. Keep a counter of prefix sums along the current path, and — the tree-specific twist — **decrement on the way back up** so a finished branch's prefixes can't leak into its sibling.

```python
from collections import defaultdict

def path_sum(root: TreeNode | None, target: int) -> int:
    prefix = defaultdict(int)
    prefix[0] = 1                      # empty prefix: paths starting at the root
    count = 0

    def dfs(node: TreeNode | None, running: int) -> None:
        nonlocal count
        if node is None:
            return
        running += node.val
        count += prefix[running - target]
        prefix[running] += 1           # enter: this prefix is now an available start
        dfs(node.left, running)
        dfs(node.right, running)
        prefix[running] -= 1           # leave: backtrack so siblings don't see it

    dfs(root, 0)
    return count
```

**Complexity.** Time O(n), space O(h) for the map + stack.

**Interviewer follow-ups.**
- *Why the decrement?* — The counter must describe exactly the current root-to-node path. Without it you'd count "paths" that jump between cousins. This is backtracking state discipline wearing a tree costume.
- *Negative values?* — Handled for free; that's why sliding windows can't do this but prefix counting can.

## Seeing the tree by levels: view problems

Three problems that are all "BFS with a twist" — cheap points if the level-size loop is automatic.

**Right Side View (LC 199):** the last node of each BFS level. (DFS alternative: recurse right-first, record the first node seen at each depth.)

```python
def right_side_view(root: TreeNode | None) -> list[int]:
    if not root:
        return []
    view, level = [], [root]
    while level:
        view.append(level[-1].val)
        level = [child for node in level
                 for child in (node.left, node.right) if child]
    return view
```

**Zigzag Level Order (LC 103):** normal level order; reverse every other level *when appending output* (don't contort the traversal itself — say that choice out loud).

### Vertical Order Traversal (LC 987) — worked example

**Problem:** report node values column by column, where a left child sits one column left of its parent and a right child one column right; within a column, order by row; if two nodes share (row, column), order by value.

**Thinking it through.** Don't be clever — be *precise*. Collect one `(col, row, val)` triple per node with a single DFS, then let tuple sorting implement the specification exactly: primary key column, then row, then value. The entire difficulty of this problem is the tie rule, and the tuple encodes it.

```python
def vertical_traversal(root: TreeNode) -> list[list[int]]:
    entries: list[tuple[int, int, int]] = []   # (col, row, val)

    def dfs(node: TreeNode | None, row: int, col: int) -> None:
        if node is None:
            return
        entries.append((col, row, node.val))
        dfs(node.left, row + 1, col - 1)
        dfs(node.right, row + 1, col + 1)

    dfs(root, 0, 0)
    entries.sort()

    result: list[list[int]] = []
    prev_col = None
    for col, _row, val in entries:
        if col != prev_col:
            result.append([])
            prev_col = col
        result[-1].append(val)
    return result
```

**Complexity.** Time O(n log n) for the sort; space O(n).

**Interviewer follow-ups.**
- *Avoid the global sort?* — Bucket by column in a dict, track min/max column, sort only within columns: O(n log w) where w is the widest column. Worth mentioning, rarely worth the code.
- *How does this differ from LC 314?* — 314 orders within a column by *appearance* (BFS order), no value tiebreak — so 314 must use BFS and must not sort. Asking "what's the tie rule?" **is** the interview; **At Google** this problem is beloved because the spec, not the algorithm, is the hard part.

## Serialization and reconstruction

### Serialize and Deserialize Binary Tree (LC 297) — worked example

**Problem:** turn a binary tree into a string and back, any format you like.

**Thinking it through.** Preorder with explicit null markers is the format to reach for: the first token is always the root, and nulls make the structure self-describing — no indices, no length headers. Deserialization consumes tokens with an iterator in the same preorder rhythm; the recursion's shape *is* the tree's shape.

```python
class Codec:
    def serialize(self, root: TreeNode | None) -> str:
        parts: list[str] = []

        def dfs(node: TreeNode | None) -> None:
            if node is None:
                parts.append("#")
                return
            parts.append(str(node.val))
            dfs(node.left)
            dfs(node.right)

        dfs(root)
        return ",".join(parts)

    def deserialize(self, data: str) -> TreeNode | None:
        tokens = iter(data.split(","))

        def build() -> TreeNode | None:
            tok = next(tokens)
            if tok == "#":
                return None
            node = TreeNode(int(tok))
            node.left = build()          # consume exactly the left subtree's tokens
            node.right = build()         # then exactly the right's
            return node

        return build()
```

**Complexity.** O(n) both ways; the string is ~2n tokens (n values + n+1 nulls, interleaved).

**Interviewer follow-ups.**
- *BFS format instead?* — Works (it's what LeetCode's own bracket format resembles); needs a queue and produces trailing nulls worth trimming. Preorder recursion is fewer moving parts.
- *Values containing commas / arbitrary bytes?* — Length-prefix each token (the Encode/Decode Strings trick from [Chapter 04](04-arrays-strings-hashing.md)); delimiters alone are a bug waiting for adversarial input.
- *A BST specifically?* — Nulls become unnecessary: preorder alone reconstructs via bounds (mini-version of the validate-BST bounds idea). Saying this earns the BST-section bridge.

### Construct Binary Tree from Preorder and Inorder (LC 105) — worked example

**Problem:** rebuild the (duplicate-free) tree from its preorder and inorder sequences.

**Thinking it through.** Preorder hands you roots in order; inorder tells you how many nodes go left vs right of each root. The naive version slices both lists around the root — O(n²) worst case and O(n) copying per call. The clean version: one hashmap from value → inorder index, one iterator over preorder, and recursion on inorder *bounds* `[lo, hi)`. Consume the preorder iterator left-subtree-first — the order of the two recursive calls is load-bearing.

```python
def build_tree(preorder: list[int], inorder: list[int]) -> TreeNode | None:
    idx = {val: i for i, val in enumerate(inorder)}
    pre = iter(preorder)

    def build(lo: int, hi: int) -> TreeNode | None:   # inorder window [lo, hi)
        if lo >= hi:
            return None
        val = next(pre)                # next preorder value is this window's root
        root = TreeNode(val)
        mid = idx[val]
        root.left = build(lo, mid)     # must run before the right call
        root.right = build(mid + 1, hi)
        return root

    return build(0, len(inorder))
```

**Complexity.** Time O(n), space O(n) for the map (+ O(h) stack).

**Interviewer follow-ups.**
- *Postorder + inorder?* — Same idea, consume postorder from the *end* and build right subtree first.
- *Preorder + postorder?* — Ambiguous for single-child nodes; any consistent choice is acceptable, and noticing the ambiguity is the point.
- *Why do duplicates break it?* — `idx` stops being well-defined; you'd need the bounds recursion to disambiguate by position.

## Quick hits — pointer surgery on trees

- **Flatten Binary Tree to Linked List (LC 114):** visit in *reverse* preorder (right, left, node), threading each node's `right` to the previously visited node — a three-line `prev` recursion with O(1) extra state beyond the stack. Classic because the naive "stitch left subtree in" version loses the right subtree unless saved first.

```python
def flatten(root: TreeNode | None) -> None:
    prev: TreeNode | None = None

    def dfs(node: TreeNode | None) -> None:
        nonlocal prev
        if node is None:
            return
        dfs(node.right)                 # reverse preorder: right first
        dfs(node.left)
        node.right, node.left, prev = prev, None, node
    dfs(root)
```

- **Populating Next Right Pointers (LC 116):** on a *perfect* tree, walk level by level using the `next` pointers you've already installed — `head.left.next = head.right; head.right.next = head.next.left if head.next else None` — O(1) space, no queue. LC 117 (arbitrary trees) keeps the idea but stitches each level behind a dummy head.
- **Count Good Nodes (LC 1448):** pass down the max seen so far; increment when `node.val >= running_max`. The pass-down pattern in its purest form.

### All Nodes Distance K (LC 863) — worked example

**Problem:** given a target node, return every node exactly k edges away — in any direction, including up through parents.

**Thinking it through.** "Distance in any direction" is a *graph* statement, and the tree is just a graph missing its upward edges. So manufacture them: one DFS builds a child → parent map, and then a plain BFS from the target — neighbors are (left, right, parent) — walks outward k rings. This graph-ify-then-BFS move recurs across tree problems (burning tree, closest leaf); learn it as a named technique.

```python
def distance_k(root: TreeNode, target: TreeNode, k: int) -> list[int]:
    parent: dict[TreeNode, TreeNode] = {}

    def index(node: TreeNode) -> None:
        for child in (node.left, node.right):
            if child:
                parent[child] = node
                index(child)
    index(root)

    frontier, seen = [target], {target}
    for _ in range(k):
        nxt = []
        for node in frontier:
            for nbr in (node.left, node.right, parent.get(node)):
                if nbr and nbr not in seen:
                    seen.add(nbr)
                    nxt.append(nbr)
        frontier = nxt
    return [n.val for n in frontier]
```

**Complexity.** Time O(n), space O(n).

**Interviewer follow-ups.**
- *Without the parent map?* — A subtler recursion returns each node's distance to the target and searches "across" the split point; it's error-prone under time pressure — offering the graph view first is the senior move. **At Google:** this problem (and its "burning tree" cousin) appears regularly precisely to see whether you'll re-model rather than fight the tree.
- *Distance ≤ k instead of exactly k?* — Collect every ring along the way instead of only the last.

## Tree DP in two exhibits (bridge to Chapter 14)

**House Robber III (LC 337):** each node returns a pair — best haul if this node *is* robbed vs *isn't*. Children's pairs combine in O(1); the pattern (return a small tuple of states per subtree) is tree DP in full generality, developed in [Chapter 14](14-dynamic-programming.md).

```python
def rob(root: TreeNode | None) -> int:
    def dfs(node: TreeNode | None) -> tuple[int, int]:   # (robbed, skipped)
        if node is None:
            return 0, 0
        l, r = dfs(node.left), dfs(node.right)
        robbed = node.val + l[1] + r[1]     # children must be skipped
        skipped = max(l) + max(r)           # children free to choose
        return robbed, skipped
    return max(dfs(root))
```

**Binary Tree Cameras (LC 968) — outline.** Same shape, three states per node (has-camera / covered / needs-coverage), resolved greedily in postorder: when a child needs coverage, place a camera at the parent. Know the state set and the "cameras go at parents of leaves, never at leaves" intuition; the full derivation is a [Chapter 15](15-greedy-and-intervals.md)-style greedy proof on top of tree DP mechanics.

---

## BSTs — the invariant is the whole game

A binary search tree promises: **every** node in the left subtree is smaller, **every** node in the right subtree is larger — the entire subtree, not merely the immediate children. Two consequences drive every BST problem: inorder traversal visits values in sorted order, and any search can discard half the tree per step (O(h), which is O(log n) only if someone guarantees balance — always ask, and state which you're assuming).

### Validate BST (LC 98) — worked example, and the classic wrong answer

**Problem:** decide whether a binary tree satisfies the BST invariant.

**Thinking it through.** The famous trap first — checking only parent-child pairs:

```python
# WRONG — checks children, not subtrees
def is_valid_wrong(node):
    if not node:
        return True
    if node.left and node.left.val >= node.val:
        return False
    if node.right and node.right.val <= node.val:
        return False
    return is_valid_wrong(node.left) and is_valid_wrong(node.right)
```

A tree like `5 → (left 3 → right 6)` passes this check and is not a BST: the 6 is in 5's left subtree. The invariant is about *ranges*, so pass ranges down — each step tightens one bound:

```python
import math

def is_valid_bst(root: TreeNode | None) -> bool:
    def valid(node: TreeNode | None, lo: float, hi: float) -> bool:
        if node is None:
            return True
        if not (lo < node.val < hi):
            return False
        return (valid(node.left, lo, node.val) and
                valid(node.right, node.val, hi))
    return valid(root, -math.inf, math.inf)
```

The equally good alternative: iterative inorder, checking the sequence is strictly increasing (one `prev` variable, no list). Offer both; the bounds version *is* the pass-down pattern, the inorder version *is* the sorted-order consequence.

**Complexity.** Time O(n), space O(h). **Follow-ups:** duplicates allowed on one side? — adjust one inequality; ask which side. Values at int extremes? — that's why `±inf` bounds beat "min/max int" initializers in Python.

### Kth Smallest in a BST (LC 230)

Inorder, stop early — iterative so you *can* stop:

```python
def kth_smallest(root: TreeNode, k: int) -> int:
    stack: list[TreeNode] = []
    node = root
    while True:
        while node:
            stack.append(node)
            node = node.left
        node = stack.pop()
        k -= 1
        if k == 0:
            return node.val
        node = node.right
```

O(h + k) time. **The follow-up interviewers actually want (At Google:** it's the point of asking**):** *frequent inserts/deletes with repeated kth queries?* Augment each node with its subtree size; kth becomes an O(h) rank-descent, and inserts maintain sizes on the way down. Name the design; implement only if pushed.

### BST Iterator (LC 173) — worked example

**Problem:** an iterator over a BST yielding values in sorted order with `next()` and `has_next()`, using O(h) memory.

**Thinking it through.** This is "pause the inorder traversal between calls." The explicit-stack inorder from earlier in this chapter, cut at its yield point: the stack always holds the path of "unvisited lefts"; `next()` pops one node and pushes the left spine of its right child.

```python
class BSTIterator:
    def __init__(self, root: TreeNode | None):
        self.stack: list[TreeNode] = []
        self._push_left(root)

    def _push_left(self, node: TreeNode | None) -> None:
        while node:
            self.stack.append(node)
            node = node.left

    def next(self) -> int:
        node = self.stack.pop()
        self._push_left(node.right)
        return node.val

    def has_next(self) -> bool:
        return bool(self.stack)
```

**Complexity.** O(h) space; `next()` is amortized O(1) — every node is pushed and popped exactly once across the whole iteration (the [Chapter 03](../part-1-foundations/03-complexity-analysis.md) argument again). **Follow-ups:** `prev()` too? — either a second right-spine stack (mirrored logic, fiddly) or materialize lazily with memory trade-offs; discussing the trade-off is the answer. This class is also the building block for "merge two BSTs' contents in sorted order" — two iterators, two-pointer merge.

### Inorder Successor (LC 285)

No parent pointers: descend from the root, recording the last node you stepped *left* from — the tightest ancestor larger than p:

```python
def inorder_successor(root: TreeNode | None, p: TreeNode) -> TreeNode | None:
    succ = None
    node = root
    while node:
        if p.val < node.val:
            succ, node = node, node.left     # node is a candidate; try to tighten
        else:
            node = node.right                # too small — successor is rightward
    return succ
```

With parent pointers: if `p.right` exists, leftmost of that subtree; otherwise climb until you arrive from a left child. O(h) either way. Predecessor mirrors everything.

### Insert / Delete — the mutation pair

**Insert (LC 701)** — descend and attach; the "return the (possibly new) subtree root and reassign" shape keeps it four lines and handles the empty tree:

```python
def insert_into_bst(root: TreeNode | None, val: int) -> TreeNode:
    if root is None:
        return TreeNode(val)
    if val < root.val:
        root.left = insert_into_bst(root.left, val)
    else:
        root.right = insert_into_bst(root.right, val)
    return root
```

**Delete (LC 450) — worked example.** Three cases, only one of them interesting: no children → return None; one child → return it; two children → overwrite with the inorder successor's value (leftmost of the right subtree), then delete *that* node from the right subtree — it has at most one child by construction, so the recursion terminates in one more step.

```python
def delete_node(root: TreeNode | None, key: int) -> TreeNode | None:
    if root is None:
        return None
    if key < root.val:
        root.left = delete_node(root.left, key)
    elif key > root.val:
        root.right = delete_node(root.right, key)
    else:
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left
        succ = root.right                  # two children: find inorder successor…
        while succ.left:
            succ = succ.left
        root.val = succ.val                # …promote its value…
        root.right = delete_node(root.right, succ.val)   # …and remove the donor
    return root
```

**Complexity.** O(h). **Follow-ups:** why the successor specifically? — any value preserving the invariant works; successor/predecessor are the two that exist for free. Repeated deletes skew the tree? — real systems re-balance (AVL/red-black — name, don't implement).

### The BST minor canon — one line each

- **Sorted Array to BST (LC 108):** middle element as root, recurse on halves — balance by construction.
- **Range Sum of BST (LC 938):** DFS but *prune*: skip left subtree entirely when `node.val <= lo`, right when `>= hi`. The pruning is the problem.
- **Trim BST (LC 669):** same pruning, but *return* the rebuilt subtree: out-of-range root → recurse into the surviving side.
- **Recover BST (LC 99) — outline:** two values were swapped; inorder scan finds the "descents" (`prev > cur`): first descent's `prev` and last descent's `cur` are the culprits — swap their values. One pass, O(h) space (Morris gets O(1); mention only).
- **Closest BST Value (LC 270):** standard descent, tracking the best-so-far by absolute difference — O(h), no traversal needed.

## N-ary trees, briefly

Nodes carry `children: list`. Everything transfers: DFS recursion iterates the list, BFS is unchanged, "binary" patterns that used left/right become loops or `max` over children (max depth = `1 + max(depths, default=0)`). Serialization needs child counts or an end-of-children sentinel since "null left child" no longer exists. If you're fluent in the binary versions, say the transfer sentence and move on.

## Complexity discipline for tree answers

Every traversal-based answer is O(n) time — the interesting statement is **space**: O(h) for recursion or an explicit stack, O(w) for BFS queues (w = max width, up to n/2), and h ranges from log₂ n (balanced) to n (degenerate chain). The senior habit: *state your assumption* — "O(h) stack, which is O(log n) if balanced, O(n) worst case" — and remember Python's ~1000-frame recursion limit means a 10⁵-node chain needs the iterative version or a raised limit ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)).

## Pitfalls & gotchas

**Algorithmic**

- **Validating a BST via children only** — the canonical wrong answer (shown above). Ranges or inorder; nothing less.
- **Fusing "returned value" and "answer"** in path problems: the recursion returns what a *parent may extend*; the answer lives in the accumulator. When these blur, LC 124-style problems collapse.
- **Level-order without the level-size snapshot:** taking `len(queue)` inside the loop as it grows mixes levels; snapshot first (or rebuild the level list wholesale as in the Right Side View code).
- **Serialization without null markers** (or without a delimiter) is ambiguous — `12` vs `1,2`. State the format contract before coding.
- **Off-by-one in "depth" vs "height" vs "edges":** distance-k and diameter problems count *edges*; max-depth counts *nodes*. Fix definitions with the interviewer in the first minute.
- **Mutating the tree** (flatten, delete) while also traversing it — save pointers before rewiring, exactly the [Chapter 07](07-linked-lists.md) discipline.

**Python-specific**

- Recursion limit: deep/skewed trees crash at ~1000 frames — the single most common Python-specific tree failure. Convert to iterative or raise the limit *with a spoken justification*.
- `if node.left:` vs `if node.left is not None:` are equivalent for nodes, but `if node.val:` is a bug when values can be 0 — compare against `None` explicitly for values.
- Default-mutable pitfalls in helper signatures (`def dfs(node, path=[])`) — pass state explicitly or use `nonlocal`.
- Tuples of (row, col, val) sort exactly per the vertical-order spec — lean on tuple comparison instead of hand-written comparators (and know `functools.cmp_to_key` exists when you can't).

## Interview tips

1. **Open with the pattern name:** "this is a return-up problem" / "pass-down bounds" / "global accumulator" — then the code writes itself and the interviewer hears structured thinking.
2. **Draw a 5–7 node tree** and trace your recursion on it before running test cases; tree bugs are 10× easier to see on a picture than in code.
3. **Ask the two shape questions early:** balanced or possibly skewed (drives space claims and Python recursion strategy)? Values distinct (drives BST index maps, LCA-by-value shortcuts)?
4. **BST problems: say the invariant sentence first** ("entire subtrees, so I'll pass bounds / use inorder order"). Most BST failures are invariant misstatements, and interviewers listen for it.
5. **Traversal choice is a claim** — "postorder, because I need children's results before the parent" — make it explicitly; it substitutes for a paragraph of justification later.
6. Edge cases that catch tree code: empty tree, single node, all-left chain, duplicate values (if allowed), target at the root.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Invert Binary Tree (LC 226) | Easy | Recursion warm-up |
| Maximum Depth (LC 104) | Easy | Return-up in pure form |
| Same Tree (LC 100) | Easy | Simultaneous recursion |
| Symmetric Tree (LC 101) | Easy | Mirrored simultaneous recursion |
| Subtree of Another Tree (LC 572) | Easy | Composing equality checks |
| Balanced Binary Tree (LC 110) | Easy | Returning richer info to avoid re-walks |
| Binary Tree Level Order (LC 102) | Medium | The level-size loop |
| Right Side View (LC 199) | Medium | Level order, last per level |
| Count Good Nodes (LC 1448) | Medium | Pass-down running max |
| Diameter of Binary Tree (LC 543) | Easy | Global accumulator debut |
| Validate BST (LC 98) | Medium | Bounds pass-down; the classic trap |
| Kth Smallest in BST (LC 230) | Medium | Controlled inorder + augmentation follow-up |
| LCA of BST (LC 235) | Medium | Ordered descent |
| LCA of Binary Tree (LC 236) | Medium | The celebrated split recursion |
| Construct from Preorder+Inorder (LC 105) | Medium | Index map + bounds recursion |
| Path Sum III (LC 437) | Medium | Prefix-sum counting on a path |
| BST Iterator (LC 173) | Medium | Paused traversal, amortized O(1) |
| Delete Node in BST (LC 450) | Medium | Three-case surgery |
| All Nodes Distance K (LC 863) | Medium | Graph-ify + BFS |
| Vertical Order Traversal (LC 987) | Hard | Precision on tie rules |
| Serialize/Deserialize (LC 297) | Hard | Format design + iterator rebuild |
| Binary Tree Max Path Sum (LC 124) | Hard | Return-up vs accumulator, mastered |

---

[⬅ README](../README.md) · [Next: 10 — Heaps & Priority Queues ➡](10-heaps-and-priority-queues.md)
