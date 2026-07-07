# 13. Graphs

Graphs are the single most common coding topic in Google interviews — not because interviewers love graph theory, but because so many real problems (dependency resolution, network routing, permission propagation, social connectivity) *are* graphs. The interview skill has two halves: **modeling** — recognizing that a grid, a word list, or a lock dial is a graph, and saying out loud what the nodes and edges are — and **algorithm selection** — BFS vs. DFS vs. topological sort vs. union-find vs. Dijkstra. This chapter builds every template you need from `collections` and `heapq` alone, works the canonical problems end to end, and closes with a decision guide that maps problem phrasing to algorithm.

---

## Representations

### Adjacency list — the default

Interview problems almost never hand you a graph object. You get an edge list, a grid, or a description, and the first 3–5 minutes are spent building an adjacency list. Practice this until it is muscle memory:

```python
from collections import defaultdict

def build_graph(n: int, edges: list[list[int]]) -> dict[int, list[int]]:
    graph = defaultdict(list)
    for a, b in edges:
        graph[a].append(b)
        graph[b].append(a)          # undirected: add both ways
    return graph

# Directed:  only graph[a].append(b)
# Weighted:  graph[a].append((b, w))  — store (neighbor, weight) tuples
```

Two `defaultdict` gotchas worth stating in an interview because they are real bugs:

- **Isolated nodes never appear as keys.** A node with no edges is absent from `graph`, so iterate `range(n)` (or a known node set), never `graph.keys()`, when you must visit every node — e.g., counting components.
- **Reading a missing key inserts it.** `graph[x]` on a `defaultdict` *creates* `x: []`. If you do that while iterating `graph`, you get `RuntimeError: dictionary changed size during iteration`. Use `graph.get(x, [])` when you only want to peek, or iterate over a fixed node range.

### Adjacency matrix

`matrix[u][v]` = weight (or `True`). O(1) edge lookup and O(V²) space, so it only wins when the graph is dense or V is small (≤ ~500) — exactly the regime of Floyd–Warshall (later in this chapter). For the sparse graphs that dominate interviews (E ≪ V²), the adjacency list is strictly better: O(V + E) space and you never scan V entries to find a node's neighbors.

### Edge list

Sometimes you don't convert at all. Kruskal's MST and Bellman–Ford consume the raw edge list directly — a useful thing to notice before you build an adjacency list nobody uses.

| Representation | Space | Enumerate neighbors | Edge lookup | Use when |
|---|---|---|---|---|
| Adjacency list | O(V + E) | O(deg) | O(deg) | Default; sparse graphs |
| Adjacency matrix | O(V²) | O(V) | O(1) | Dense, small V, Floyd–Warshall |
| Edge list | O(E) | O(E) | O(E) | Kruskal, Bellman–Ford |
| Implicit | O(1) | O(branching) | — | State-space search (below) |

### Grids as graphs

A 2-D grid is a graph where each cell has up to four neighbors. Every grid problem starts with the same three conventions — write them without thinking:

```python
DIRS = ((-1, 0), (1, 0), (0, -1), (0, 1))       # up, down, left, right

rows, cols = len(grid), len(grid[0])

for dr, dc in DIRS:
    nr, nc = r + dr, c + dc
    if 0 <= nr < rows and 0 <= nc < cols:       # bounds check, chained comparison
        ...
```

For 8-directional movement add the four diagonals. For knight moves, list the eight offsets. Same skeleton every time.

**Visited: set vs. in-place marking.** You must track visited cells or you will loop forever. Two idioms:

- `visited: set[tuple[int, int]]` of `(r, c)` tuples — O(R·C) extra space, input untouched. Tuples, not lists: lists aren't hashable.
- **Mutate the grid** — flip `"1"` to `"0"`, land to water, fresh to rotten. Zero extra space and often semantically natural ("sink the island"). But it destroys the input, which matters if the caller needs it again or if the interviewer asks about concurrent readers. The senior move is to *ask*: "May I mutate the input, or should I keep it intact?" — then use whichever, and mention you could restore markers post-traversal if needed.

### Implicit graphs — "a graph is any state space with transitions"

The highest-leverage graph insight for Google interviews: you never need an explicit node/edge structure. If you can (1) represent a **state** hashably and (2) enumerate its **neighbor states**, then BFS and DFS run unchanged. The graph exists only in your neighbor function.

- **Word Ladder (LC 127):** nodes = words, edges = one-letter differences.
- **Open the Lock (LC 752):** nodes = 4-digit strings, edges = one wheel turned ±1.
- **Sliding Puzzle (LC 773):** nodes = board layouts (as tuples), edges = one tile slide.
- **Water jugs, chess endgames, compiler states:** same idea.

When a problem says "minimum number of operations/moves/transformations to get from A to B," your first thought should be *shortest path in an implicit unweighted graph → BFS*.

**Recognition cues for graph modeling:** "connected", "reachable", "shortest sequence of moves", "prerequisites/dependencies", "spreads/infects", pairs of items with relationships, any 2-D grid.

---

## Breadth-first search

BFS explores nodes in increasing distance from the start: first the start, then everything one edge away, then two edges, and so on. That property makes it *the* tool for shortest paths in unweighted graphs.

### The template

```python
from collections import deque

def bfs(graph: dict[int, list[int]], start: int) -> dict[int, int]:
    """Shortest edge-count distance from start to every reachable node."""
    dist = {start: 0}                   # doubles as the visited set
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for nbr in graph[node]:
            if nbr not in dist:         # mark WHEN ENQUEUED, not when dequeued
                dist[nbr] = dist[node] + 1
                queue.append(nbr)
    return dist
```

Time O(V + E) — each node enqueued once, each edge examined once (twice if undirected). Space O(V) for the queue plus the distance map. On a grid, V = R·C and E ≤ 4·R·C, so O(R·C).

**The classic bug: marking visited on dequeue.** If you check/mark `visited` when you *pop* a node instead of when you *push* it, a node can be enqueued once per incoming edge before its first copy is processed. Distances stay correct (the earliest copy wins and later ones get skipped), but the queue balloons to O(E) entries — on a dense graph or a big grid that's the difference between passing and TLE/MLE, and it's a bug interviewers specifically watch for. Mark on enqueue; the `dist`-dict-as-visited idiom above makes it hard to get wrong.

**Why BFS finds shortest paths (say this in the interview):** the queue only ever holds nodes at the current distance d followed by nodes at d+1 — enqueueing a neighbor adds exactly 1 to the parent's distance, so distances in the queue are non-decreasing. By induction, the first time you reach a node is via a shortest path, and marking it visited then means no longer path can overwrite it. This argument is also exactly why BFS *fails* on weighted graphs: an edge of weight 5 breaks the "one level at a time" invariant, and you need Dijkstra.

### Level-by-level traversal

When you need "how many rounds/minutes/steps," two equivalent styles:

```python
def bfs_levels(graph: dict[int, list[int]], start: int) -> int:
    visited = {start}
    queue = deque([start])
    level = 0
    while queue:
        for _ in range(len(queue)):     # freeze size: exactly one level
            node = queue.popleft()
            # ... process node, which is `level` edges from start ...
            for nbr in graph[node]:
                if nbr not in visited:
                    visited.add(nbr)
                    queue.append(nbr)
        level += 1
    return level - 1                    # levels completed after the last node
```

Style 2: store `(node, dist)` tuples in the queue and skip the size loop. Both are standard; the size loop shines when you act on a whole generation at once (rotting oranges), the tuple style when each node just needs its own distance (word ladder). Use whichever, but be consistent — mixing them is how off-by-ones happen.

### Multi-source BFS

Nothing in BFS requires a single start. Seed the queue with *all* sources at distance 0 and run the same loop; every node then gets its distance to the *nearest* source. Any time a problem says "distance to the nearest X" or "spreads simultaneously from several points," resist the urge to BFS from each source separately (O(sources · V)) — run one BFS from all of them (O(V + E) total).

### Worked example: Rotting Oranges (LC 994)

**Problem paraphrase.** A grid holds empty cells (0), fresh oranges (1), and rotten oranges (2). Each minute, every fresh orange adjacent to a rotten one rots. Return the minutes until nothing fresh remains, or −1 if some orange never rots.

**Reasoning.** "Rot spreads one step per minute, simultaneously, from every rotten orange" is multi-source BFS in disguise: sources = all initially rotten oranges, the answer = number of BFS levels until fresh oranges are exhausted. Simulating minute-by-minute with grid scans (O(minutes · R·C)) works but is the brute force; BFS touches each cell once.

```python
from collections import deque

def orangesRotting(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))            # all sources, minute 0
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    while queue and fresh:                      # stop once nothing fresh remains
        minutes += 1
        for _ in range(len(queue)):             # one minute = one level
            r, c = queue.popleft()
            for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2            # mark visited = rot it now
                    fresh -= 1
                    queue.append((nr, nc))
    return minutes if fresh == 0 else -1
```

**Complexity.** Time O(R·C), space O(R·C) for the queue.

**Note the guard `while queue and fresh`.** Without the `fresh` check you'd count one extra minute for the final level's (childless) dequeues — the most common off-by-one in this problem. The other classic failure: forgetting that a grid with no fresh oranges must return 0, which this handles because the loop never runs.

**Interviewer follow-ups.**
- *What if we can't mutate the grid?* Keep a `visited` set (or a copy); complexity unchanged, O(R·C) extra space becomes explicit.
- *What if rot takes k minutes to spread per cell?* Edges now have weight k — still uniform, so BFS still works; multiply the answer by k. Non-uniform times → Dijkstra.
- *Stream of new rotten oranges arriving over time?* Re-seed the queue with the new sources and continue — BFS tolerates late sources as long as their distance (arrival minute) is ≥ the current frontier's.

### Walls and Gates (LC 286) — the same shape

Fill each empty room with the distance to its nearest gate (gates are 0, walls −1, empty rooms INF). One BFS seeded with every gate; the INF marker doubles as the visited check:

```python
from collections import deque

def wallsAndGates(rooms: list[list[int]]) -> None:
    INF = 2**31 - 1
    rows, cols = len(rooms), len(rooms[0])
    queue = deque((r, c) for r in range(rows) for c in range(cols)
                  if rooms[r][c] == 0)
    while queue:
        r, c = queue.popleft()
        for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and rooms[nr][nc] == INF:
                rooms[nr][nc] = rooms[r][c] + 1
                queue.append((nr, nc))
```

### Worked example: 01 Matrix (LC 542)

**Problem paraphrase.** For every cell of a binary matrix, return the distance to the nearest 0.

**Reasoning.** Brute force: BFS from *each* cell to find its nearest 0 — O((R·C)²), dead on arrival for 10⁴×10⁴ cells. The insight is to invert the direction: instead of asking "how far is each 1 from a 0?", ask "how far does each 0 reach?" — one multi-source BFS from all zeros simultaneously. First arrival at any cell is, by the BFS property, from the *nearest* zero.

```python
from collections import deque

def updateMatrix(mat: list[list[int]]) -> list[list[int]]:
    rows, cols = len(mat), len(mat[0])
    dist = [[-1] * cols for _ in range(rows)]   # -1 = unvisited
    queue = deque()
    for r in range(rows):
        for c in range(cols):
            if mat[r][c] == 0:
                dist[r][c] = 0
                queue.append((r, c))

    while queue:
        r, c = queue.popleft()
        for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and dist[nr][nc] == -1:
                dist[nr][nc] = dist[r][c] + 1
                queue.append((nr, nc))
    return dist
```

**Complexity.** Time O(R·C), space O(R·C).

**Interviewer follow-ups.**
- *Can you do it without a queue?* Yes — two-pass DP: sweep top-left→bottom-right taking `min(up, left) + 1`, then bottom-right→top-left with `min(down, right) + 1`. Same O(R·C), O(1) extra beyond the output. (DP on grids: [Chapter 14](14-dynamic-programming.md).)
- *Why does first-arrival guarantee nearest?* The BFS level invariant — all distance-d cells dequeue before any distance-(d+1) cell.

### BFS on implicit graphs — Word Ladder (LC 127)

**Problem paraphrase.** Given `beginWord`, `endWord`, and a dictionary, find the length of the shortest transformation sequence where each step changes exactly one letter and every intermediate word is in the dictionary.

**Reasoning.** "Shortest sequence of one-letter changes" = shortest path in an implicit graph: nodes are words, edges connect words differing in one position. Never build that graph explicitly — generate neighbors on the fly.

Two neighbor strategies, and the complexity math matters (interviewers ask):

- **Pairwise comparison:** test all word pairs for one-letter difference — O(N² · L) to build the graph. With N = 5000, L = 10: ~2.5 × 10⁸ character comparisons. Too slow, and it front-loads work you may never use.
- **26-letter substitution:** for a word of length L, generate L × 26 candidate strings and test membership in a word *set* — O(26 · L²) per word popped (each candidate build/hash is O(L)), so O(N · 26 · L²) ≈ 1.3 × 10⁷ total. The set lookup replaces the pairwise scan. When N ≫ 26·L, substitution wins decisively — say those numbers out loud.

```python
from collections import deque
import string

def ladderLength(beginWord: str, endWord: str, wordList: list[str]) -> int:
    words = set(wordList)                       # O(1) membership
    if endWord not in words:
        return 0
    queue = deque([(beginWord, 1)])             # (word, sequence length so far)
    words.discard(beginWord)                    # never revisit
    while queue:
        word, steps = queue.popleft()
        if word == endWord:
            return steps
        for i in range(len(word)):
            for ch in string.ascii_lowercase:
                nxt = word[:i] + ch + word[i + 1:]
                if nxt in words:
                    words.remove(nxt)           # mark visited when enqueued
                    queue.append((nxt, steps + 1))
    return 0
```

**Complexity.** Time O(N · 26 · L²), space O(N · L) for the set and queue. Removing words from the set *is* the visited-marking — destructive, but the set is ours, not the caller's.

**Bidirectional BFS — the improvement to mention.** Run BFS from both `beginWord` and `endWord`, always expanding the *smaller* frontier, and stop when the frontiers intersect. If the branching factor is b and the distance d, single-ended BFS explores ~b^d states while bidirectional explores ~2·b^(d/2) — for b = 100, d = 6, that's 10¹² vs. 2·10⁶. It's the standard answer to "this is too slow" for two-endpoint searches on implicit graphs. Implementation sketch: keep two visited sets `front` and `back` as dict-of-distances, swap so you always expand the smaller, and on generating a neighbor found in the other side's set, return the sum of both depths + 1. Bidirectional BFS is a strong thing to *mention*; implement it only if asked — the single-ended version is what you should write first.

**Interviewer follow-ups.**
- *Return the actual sequence, not just its length.* Store parent pointers (`came_from[nxt] = word`) and walk them back from `endWord`. For *all* shortest sequences (LC 126), BFS level by level recording all parents, then backtrack — substantially harder, worth acknowledging rather than improvising.
- *Words of different lengths, allowing insert/delete?* The neighbor function changes (generate inserts/deletes/substitutions — edit distance 1); BFS itself is untouched. This is the payoff of the implicit-graph framing.

### Open the Lock (LC 752)

Same implicit-graph BFS, different costume: states are 4-digit strings starting at `"0000"`, each move turns one wheel ±1 (with wrap), deadends are forbidden states. Checking the target on dequeue keeps the edge cases honest (target = "0000" returns 0; a target inside `deadends` is simply never enqueued, returning −1):

```python
from collections import deque

def openLock(deadends: list[str], target: str) -> int:
    dead = set(deadends)
    if "0000" in dead:
        return -1
    queue = deque([("0000", 0)])
    seen = {"0000"}
    while queue:
        state, turns = queue.popleft()
        if state == target:
            return turns
        for i in range(4):
            digit = int(state[i])
            for move in (1, -1):
                nxt = state[:i] + str((digit + move) % 10) + state[i + 1:]
                if nxt not in seen and nxt not in dead:
                    seen.add(nxt)
                    queue.append((nxt, turns + 1))
    return -1
```

Time O(10⁴ · 8) — the state space is all 10,000 combinations, each with 8 neighbors. Space O(10⁴). The general lesson: for implicit graphs, complexity is *(number of reachable states) × (branching factor)*, not V and E of any materialized structure.

### Worked example: Shortest Bridge (LC 934) — DFS to find, BFS to expand

**Problem paraphrase.** A binary grid contains exactly two islands. Return the minimum number of 0-cells you must flip to 1 to connect them.

**Reasoning.** Two phases, two traversals. Phase 1: find one island in its entirety — DFS (or BFS, but DFS is shorter) from the first 1-cell, relabeling its cells so we can tell the islands apart. Phase 2: the minimum flips from island A to island B is a shortest-path question over water → multi-source BFS seeded with *every* cell of island A, expanding through water until we touch a cell of island B. Level count at contact = water cells crossed.

```python
from collections import deque

def shortestBridge(grid: list[list[int]]) -> int:
    n = len(grid)
    DIRS = ((-1, 0), (1, 0), (0, -1), (0, 1))
    queue = deque()                             # island A cells, distance 0

    def claim(r: int, c: int) -> None:          # DFS phase: relabel island A as 2
        if not (0 <= r < n and 0 <= c < n) or grid[r][c] != 1:
            return
        grid[r][c] = 2
        queue.append((r, c, 0))
        for dr, dc in DIRS:
            claim(r + dr, c + dc)

    found = False
    for r in range(n):
        if found:
            break
        for c in range(n):
            if grid[r][c] == 1:
                claim(r, c)
                found = True
                break

    while queue:                                # BFS phase: expand through water
        r, c, d = queue.popleft()
        for dr, dc in DIRS:
            nr, nc = r + dr, c + dc
            if 0 <= nr < n and 0 <= nc < n:
                if grid[nr][nc] == 1:           # untouched island = island B
                    return d
                if grid[nr][nc] == 0:
                    grid[nr][nc] = 2            # visited water
                    queue.append((nr, nc, d + 1))
    return -1                                   # unreachable per problem constraints
```

**Complexity.** Time O(n²), space O(n²). The relabel-to-2 trick gives us visited marking for both phases with no extra structure.

**Interviewer follow-ups.**
- *More than two islands — connect the closest pair?* Label every island with a distinct id (DFS per island), multi-source BFS from *all* islands at once carrying each frontier's island id; the first meeting of two different ids gives the answer.
- *Why DFS then BFS, not DFS for both?* Phase 2 is a shortest-path question — DFS finds *a* path, not the shortest. Phase 1 is mere reachability, where either works.

**BFS recognition cues:** "shortest/fewest/minimum number of moves," "spreads per unit time," "nearest X," "level by level," unweighted edges (or uniform cost per move). If any of those appear, reach for the BFS template before anything fancier.

---

## Depth-first search

DFS dives down one path until it dead-ends, then backtracks. It answers *reachability* and *structure* questions — components, regions, cycles, orderings — where BFS's level-order property buys nothing. On trees and small state spaces it is also the natural skeleton for backtracking ([Chapter 11](11-backtracking.md)).

### Templates

```python
def dfs_recursive(graph: dict[int, list[int]], start: int) -> set[int]:
    visited: set[int] = set()

    def dfs(node: int) -> None:
        visited.add(node)
        for nbr in graph[node]:
            if nbr not in visited:
                dfs(nbr)

    dfs(start)
    return visited


def dfs_iterative(graph: dict[int, list[int]], start: int) -> set[int]:
    visited = {start}
    stack = [start]
    while stack:
        node = stack.pop()
        for nbr in graph[node]:
            if nbr not in visited:
                visited.add(nbr)                # mark on push, same as BFS
                stack.append(nbr)
    return visited
```

Both are O(V + E) time, O(V) space. The iterative version visits neighbors in a different order than the recursive one (it's still a valid DFS ordering for reachability, though not the identical preorder); when exact recursive ordering or post-order actions matter, either recurse or push `(node, state)` frames.

**Python recursion depth is a real constraint.** CPython's default limit is 1000 frames. A 300×300 grid can produce a 90,000-deep recursion on a snake-shaped island — a guaranteed `RecursionError`. In an interview, write the recursive version (it's clearer), *say* "in production/large inputs I'd raise the limit with `sys.setrecursionlimit` or convert to the iterative form," and be ready to actually convert. This observation is a senior signal, and at Google specifically the follow-up "what breaks at scale?" is routine.

### Worked example: Number of Islands (LC 200)

**Problem paraphrase.** Count connected groups of `"1"` cells (4-directional) in a grid of `"1"`/`"0"` characters.

**Reasoning.** Scan every cell; each time you find unvisited land, that's one new island — flood it entirely (DFS) so you never count it again. Marking visited by sinking the island (`"1"` → `"0"`) needs no extra memory. This is *the* canonical Google warm-up: the bar is writing it quickly and cleanly, and the real conversation is whichever follow-up comes next.

```python
def numIslands(grid: list[list[str]]) -> int:
    rows, cols = len(grid), len(grid[0])

    def sink(r: int, c: int) -> None:
        if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] != "1":
            return
        grid[r][c] = "0"
        for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            sink(r + dr, c + dc)

    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                count += 1
                sink(r, c)
    return count
```

**Complexity.** Time O(R·C) — each cell is visited a constant number of times. Space O(R·C) worst-case recursion depth (that snake island).

**Interviewer follow-ups.**
- *Input must stay intact?* `visited` set, or restore markers afterward.
- *Islands appear one cell at a time, count after each?* That's Number of Islands II (LC 305) — union-find, covered below. **At Google:** this exact streaming twist is a favorite; recognizing "dynamic connectivity → union-find" is the point of the question.
- *Grid too large for one machine?* Shard it; count islands per shard, then merge islands that touch shard boundaries with union-find over boundary cells. You're not expected to code it — you're expected to have the decomposition.

### Max Area of Island (LC 695)

Same skeleton, but the DFS *returns* the flooded size:

```python
def maxAreaOfIsland(grid: list[list[int]]) -> int:
    rows, cols = len(grid), len(grid[0])

    def area(r: int, c: int) -> int:
        if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] != 1:
            return 0
        grid[r][c] = 0
        return 1 + sum(area(r + dr, c + dc)
                       for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)))

    return max(area(r, c) for r in range(rows) for c in range(cols))
```

O(R·C) time — sunk cells return 0 instantly on re-query. The pattern "DFS returns a value about its subtree/region" recurs constantly (tree problems, [Chapter 09](09-trees-and-bsts.md)).

### Flood Fill (LC 733)

```python
def floodFill(image: list[list[int]], sr: int, sc: int, color: int) -> list[list[int]]:
    start = image[sr][sc]
    if start == color:                  # nothing to do — and prevents infinite loop
        return image
    rows, cols = len(image), len(image[0])
    stack = [(sr, sc)]
    while stack:
        r, c = stack.pop()
        if 0 <= r < rows and 0 <= c < cols and image[r][c] == start:
            image[r][c] = color
            stack.extend(((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)))
    return image
```

The `start == color` guard is the whole interview: without it, recoloring 1→1 revisits cells forever (recursive version: infinite recursion). O(R·C) time and space.

### Worked example: Pacific Atlantic Water Flow (LC 417)

**Problem paraphrase.** Water on a height grid flows to 4-directional neighbors of *equal or lower* height. The Pacific touches the top and left edges, the Atlantic the bottom and right. Return all cells from which water can reach both oceans.

**Reasoning.** Brute force: from every cell, DFS downhill and see which oceans you reach — O((R·C)²). The insight is to reverse the flow: instead of asking "which cells reach the ocean?", ask "which cells can the ocean reach, climbing uphill?" Start from all ocean-edge cells (multi-source), traverse to neighbors with height **≥** current (reversed inequality!), and collect the reachable set per ocean. Answer = intersection of the two sets. Two traversals, O(R·C) total.

```python
def pacificAtlantic(heights: list[list[int]]) -> list[list[int]]:
    rows, cols = len(heights), len(heights[0])

    def spread(starts: list[tuple[int, int]]) -> set[tuple[int, int]]:
        reach = set(starts)
        stack = list(starts)
        while stack:
            r, c = stack.pop()
            for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
                nr, nc = r + dr, c + dc
                if (0 <= nr < rows and 0 <= nc < cols
                        and (nr, nc) not in reach
                        and heights[nr][nc] >= heights[r][c]):  # climb uphill
                    reach.add((nr, nc))
                    stack.append((nr, nc))
        return reach

    pacific = spread([(0, c) for c in range(cols)] +
                     [(r, 0) for r in range(rows)])
    atlantic = spread([(rows - 1, c) for c in range(cols)] +
                      [(r, cols - 1) for r in range(rows)])
    return [[r, c] for r, c in pacific & atlantic]
```

**Complexity.** Time O(R·C) — each `spread` visits each cell at most once. Space O(R·C) for the two sets.

**Interviewer follow-ups.**
- *Why is reversing the direction valid?* "Water flows from A to B downhill" is an edge A→B; we're traversing the reverse graph from the sinks, which reaches exactly the nodes that can reach the sinks. Reverse-graph thinking is a reusable trick (also: "which nodes can reach a terminal state" in Safe States, LC 802).
- *Corner cells touch which ocean?* Top-left seeds Pacific, bottom-right Atlantic — the seed lists above handle corners naturally; no special-casing.

### Surrounded Regions (LC 130) — the border-first trick

Flip every `"O"` region that is fully surrounded by `"X"` — i.e., every region that does *not* touch the border. Finding "surrounded" directly is awkward; finding "touches the border" is trivial: DFS from every border `"O"`, mark those as safe, then flip everything else in one sweep.

```python
def solve(board: list[list[str]]) -> None:
    rows, cols = len(board), len(board[0])
    stack = [(r, c) for r in range(rows) for c in (0, cols - 1)]
    stack += [(r, c) for r in (0, rows - 1) for c in range(cols)]
    while stack:
        r, c = stack.pop()
        if 0 <= r < rows and 0 <= c < cols and board[r][c] == "O":
            board[r][c] = "S"                       # safe: connected to border
            stack.extend(((r + 1, c), (r - 1, c), (r, c + 1), (r, c - 1)))
    for r in range(rows):
        for c in range(cols):
            board[r][c] = "O" if board[r][c] == "S" else "X"
```

O(R·C) time. Inverting the condition — mark the *complement*, then sweep — is the same move as Pacific Atlantic's reverse flow: when a property is hard to verify locally, chase its negation from the places where it's obvious.

### Worked example: Clone Graph (LC 133)

**Problem paraphrase.** Deep-copy an undirected graph given one node; nodes hold a value and a neighbor list.

**Reasoning.** The trap is cycles: naive recursive copying re-copies nodes forever. The fix is a hashmap from original node → its clone, created the *first* time we see each node. The map is simultaneously the visited set and the identity-preserver (two originals pointing at the same neighbor must share one clone).

```python
from collections import deque

def cloneGraph(node: 'Node') -> 'Node':
    if node is None:
        return None
    clones = {node: Node(node.val)}             # original -> its clone
    queue = deque([node])
    while queue:
        cur = queue.popleft()
        for nbr in cur.neighbors:
            if nbr not in clones:
                clones[nbr] = Node(nbr.val)
                queue.append(nbr)
            clones[cur].neighbors.append(clones[nbr])
    return clones[node]
```

**Complexity.** Time O(V + E), space O(V).

**Interviewer follow-ups.**
- *Recursive version?* `def clone(n): if n in memo: return memo[n]; copy = Node(n.val); memo[n] = copy (before recursing!); copy.neighbors = [clone(x) for x in n.neighbors]; return copy`. Registering the clone in the map *before* recursing is what breaks the cycle — same discipline as memoized DFS.
- *Where else does old→new mapping appear?* Copy List with Random Pointer (LC 138, [Chapter 07](07-linked-lists.md)) — identical idea on a stranger structure.

**DFS recognition cues:** "count regions/components," "does a path exist," "explore all reachable," "detect cycle," "ordering with dependencies" (DFS post-order), grid flood-fill verbs ("sink," "capture," "infect region"). Distance not asked → DFS is usually simpler than BFS.

---

## Cycle detection

Cycle detection differs fundamentally between undirected and directed graphs — using the wrong one is a real and common interview error.

### Undirected: DFS with a parent, or union-find

In an undirected graph, a cycle is an edge to an already-visited node that *isn't the node you just came from* (the trivial back-and-forth along one edge doesn't count).

```python
from collections import defaultdict

def has_cycle_undirected(n: int, edges: list[list[int]]) -> bool:
    graph = defaultdict(list)
    for a, b in edges:
        graph[a].append(b)
        graph[b].append(a)
    visited: set[int] = set()

    def dfs(node: int, parent: int) -> bool:
        visited.add(node)
        for nbr in graph[node]:
            if nbr not in visited:
                if dfs(nbr, node):
                    return True
            elif nbr != parent:             # back edge to a non-parent: cycle
                return True
        return False

    return any(node not in visited and dfs(node, -1) for node in range(n))
```

O(V + E). Caveat worth saying: the parent trick assumes no parallel edges (two edges between the same pair *are* a cycle but look like the parent). Union-find (below) handles that case cleanly — adding an edge whose endpoints are already connected means a cycle, full stop.

### Directed: three colors, and what GRAY means

A directed cycle is an edge back to a node **on the current recursion path** — not merely a previously-visited node (two paths converging on a shared node is a "cross edge," perfectly legal in a DAG). So we need three states, conventionally:

- **WHITE** — never visited.
- **GRAY** — visit in progress: the node is on the current recursion stack, i.e., it is an *ancestor* of wherever DFS is right now. An edge to a GRAY node is a back edge: you've found a path from a node to its own ancestor. That is exactly a cycle.
- **BLACK** — fully explored; every path out of it has been proven cycle-free. Edges into BLACK nodes are always safe.

```python
from collections import defaultdict

def has_cycle_directed(n: int, edges: list[list[int]]) -> bool:
    WHITE, GRAY, BLACK = 0, 1, 2
    graph = defaultdict(list)
    for a, b in edges:
        graph[a].append(b)
    color = [WHITE] * n

    def dfs(node: int) -> bool:             # True = cycle found
        color[node] = GRAY
        for nbr in graph[node]:
            if color[nbr] == GRAY:          # back edge to an ancestor
                return True
            if color[nbr] == WHITE and dfs(nbr):
                return True
        color[node] = BLACK                 # finished: provably cycle-free
        return False

    return any(color[node] == WHITE and dfs(node) for node in range(n))
```

O(V + E) time, O(V) space. A two-color version (visited/not) *cannot* work for directed graphs — rehearse explaining why with the cross-edge example: edges 1→2, 1→3, 2→3, 3 gets visited twice with no cycle present.

---

## Topological sort

A topological order of a DAG lists nodes so every edge points forward. It exists **iff the graph has no directed cycle**, which is why "can these tasks be ordered?" and "is there a dependency cycle?" are the same question.

**Recognition cues:** "prerequisites," "build/course/task order," "must come before," "can all tasks finish?", compilation or spreadsheet dependencies.

### Kahn's algorithm (BFS) — worked via Course Schedule (LC 207)

**Problem paraphrase.** Given `numCourses` and prerequisite pairs `[course, prereq]`, determine whether every course can be completed.

**Reasoning.** Model courses as nodes, an edge prereq → course for "prereq unlocks course." Courses are completable iff the graph is a DAG. Kahn's algorithm simulates actually taking courses: repeatedly take anything with no outstanding prerequisites (indegree 0), and taking a course decrements the indegree of everything it unlocks. If a cycle exists, its members never reach indegree 0 and are never taken — so we detect a cycle by *counting* what we processed.

```python
from collections import defaultdict, deque

def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    graph = defaultdict(list)
    indegree = [0] * numCourses
    for course, prereq in prerequisites:
        graph[prereq].append(course)        # prereq unlocks course
        indegree[course] += 1

    queue = deque(c for c in range(numCourses) if indegree[c] == 0)
    taken = 0
    while queue:
        course = queue.popleft()
        taken += 1
        for nxt in graph[course]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:          # last prerequisite just cleared
                queue.append(nxt)
    return taken == numCourses              # leftovers ⇒ cycle
```

**Complexity.** Time O(V + E), space O(V + E).

### Course Schedule II (LC 210) — return the order

Identical loop; collect what you dequeue.

```python
from collections import defaultdict, deque

def findOrder(numCourses: int, prerequisites: list[list[int]]) -> list[int]:
    graph = defaultdict(list)
    indegree = [0] * numCourses
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        indegree[course] += 1

    queue = deque(c for c in range(numCourses) if indegree[c] == 0)
    order = []
    while queue:
        course = queue.popleft()
        order.append(course)
        for nxt in graph[course]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)
    return order if len(order) == numCourses else []
```

**Interviewer follow-ups (for both).**
- *Which courses are stuck?* Everything with `indegree > 0` at the end — they're on or downstream of a cycle.
- *Minimum number of semesters, unlimited parallel courses?* Kahn's level by level (the BFS size-loop): each level is one semester (LC 1136).
- *Why a queue and not a stack?* Either works — any container of ready nodes yields a valid order. A min-heap gives the lexicographically smallest order, a common follow-up.

### DFS alternative: reverse post-order

DFS from every unvisited node; after finishing all of a node's descendants, append it. The reversed append order is a topological order. Cycle detection comes from the same GRAY state as before:

```python
from collections import defaultdict

def topo_dfs(n: int, edges: list[list[int]]) -> list[int]:
    WHITE, GRAY, BLACK = 0, 1, 2
    graph = defaultdict(list)
    for a, b in edges:
        graph[a].append(b)                  # a before b
    color = [WHITE] * n
    order: list[int] = []

    def dfs(node: int) -> bool:
        color[node] = GRAY
        for nbr in graph[node]:
            if color[nbr] == GRAY:
                return False                # cycle
            if color[nbr] == WHITE and not dfs(nbr):
                return False
        color[node] = BLACK
        order.append(node)                  # post-order: after all descendants
        return True

    for node in range(n):
        if color[node] == WHITE and not dfs(node):
            return []
    return order[::-1]
```

Kahn's is usually the better interview choice: iterative (no recursion-depth worries), and the cycle check falls out of a counter instead of threading booleans through recursion. Reach for the DFS form when you *already* need DFS structure (e.g., you're computing something per-subtree anyway).

### Worked example: Alien Dictionary (LC 269)

**At Google:** a classic — it tests modeling (extracting the graph from data) more than the sort itself, which is why it keeps showing up.

**Problem paraphrase.** Given words sorted by an unknown alphabet, recover a possible letter ordering; return `""` if the data is inconsistent.

**Reasoning.** The sort order of *words* encodes pairwise constraints between *letters*: for each adjacent word pair, the first position where they differ says `w1[i]` comes before `w2[i]` — one directed edge — and later positions say nothing (they're tie-broken earlier). Two subtleties decide the interview:

1. **Only adjacent pairs matter.** Comparing all pairs adds no information (order is transitive) and costs O(N²).
2. **The invalid-prefix case.** If `w2` is a proper prefix of `w1` — e.g., `["abc", "ab"]` — no letter ordering can make that sorted, since a prefix must sort first. There's no edge to extract; you must detect "no mismatch found and `w1` is longer" explicitly and fail. Miss this and you return a confident wrong answer.

Then topological-sort the letter graph; a cycle (contradictory constraints) means return `""`.

```python
from collections import defaultdict, deque

def alienOrder(words: list[str]) -> str:
    graph: dict[str, set[str]] = defaultdict(set)
    indegree = {ch: 0 for word in words for ch in word}   # every letter seen

    for w1, w2 in zip(words, words[1:]):
        for a, b in zip(w1, w2):
            if a != b:
                if b not in graph[a]:       # dedupe: don't double-count indegree
                    graph[a].add(b)
                    indegree[b] += 1
                break
        else:                               # no mismatch: one is a prefix
            if len(w1) > len(w2):           # ["abc", "ab"] — impossible
                return ""

    queue = deque(ch for ch in indegree if indegree[ch] == 0)
    order: list[str] = []
    while queue:
        ch = queue.popleft()
        order.append(ch)
        for nxt in graph[ch]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)

    return "".join(order) if len(order) == len(indegree) else ""
```

The `for ... else` is doing real work: the `else` clause runs only when the inner loop *didn't* `break`, i.e., no differing position was found. If that syntax feels too clever under pressure, use a `found_diff` flag — clarity beats cleverness.

**Complexity.** Time O(C + K²) where C = total characters (edge extraction) and K = alphabet size ≤ 26 (at most K² edges to sort over). Space O(K²).

**Interviewer follow-ups.**
- *Multiple valid orders?* Any is accepted; constraints under-determine the alphabet. To ask "is the order unique?" check that the queue never holds more than one letter — more than one means two letters are unconstrained relative to each other.
- *Letters that appear but have no constraints?* They must still appear in the output — that's why `indegree` is seeded from *all* letters, not just those with edges. (A very common lost point.)

### Minimum Height Trees (LC 310) — leaf peeling

Which roots minimize a tree's height? Answer: the 1 or 2 *centers* of the tree. Find them by peeling leaves layer by layer — like topological sort with "degree 1" playing the role of "indegree 0" — until ≤ 2 nodes remain. Each peel removes nodes whose eccentricity is maximal; the survivors are the centers.

```python
from collections import defaultdict

def findMinHeightTrees(n: int, edges: list[list[int]]) -> list[int]:
    if n <= 2:
        return list(range(n))
    graph = defaultdict(set)
    for a, b in edges:
        graph[a].add(b)
        graph[b].add(a)

    leaves = [node for node in range(n) if len(graph[node]) == 1]
    remaining = n
    while remaining > 2:
        remaining -= len(leaves)
        next_leaves = []
        for leaf in leaves:
            nbr = graph[leaf].pop()         # a leaf's single neighbor
            graph[nbr].discard(leaf)
            if len(graph[nbr]) == 1:
                next_leaves.append(nbr)
        leaves = next_leaves
    return leaves
```

O(V) time — every node is peeled once. A tree has at most 2 centers (peeling is symmetric from all directions), which is why the loop stops at 2.

### Longest path in a DAG — a pointer forward

Shortest paths get all the press, but "longest chain of dependencies" (critical path, longest increasing chain in a DAG) is solved by DP over a topological order — or equivalently memoized DFS, since a DAG's recursion terminates. That is a dynamic programming pattern; see [Chapter 14](14-dynamic-programming.md). On *general* graphs longest-path is NP-hard — worth saying if an interviewer probes.

---

## Union-Find (Disjoint Set Union)

Union-find maintains a partition of items into disjoint sets under two operations: `find(x)` — which set is x in? — and `union(a, b)` — merge two sets. It answers connectivity questions *incrementally*, which is what BFS/DFS can't do without a full recompute.

### The implementation to memorize

Two optimizations make it effectively O(1) per operation: **path compression** (point nodes directly at the root during `find`) and **union by size** (attach the smaller tree under the larger). With both, m operations cost O(m·α(n)) where α is the inverse Ackermann function — ≤ 4 for any conceivable n, so "amortized near-constant" ([Chapter 03](../part-1-foundations/03-complexity-analysis.md)).

```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.size = [1] * n
        self.components = n

    def find(self, x: int) -> int:
        root = x
        while self.parent[root] != root:
            root = self.parent[root]
        while self.parent[x] != root:           # path compression, second pass
            self.parent[x], x = root, self.parent[x]
        return root

    def union(self, a: int, b: int) -> bool:
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False                        # already connected — a cycle edge
        if self.size[ra] < self.size[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra                    # smaller tree under larger
        self.size[ra] += self.size[rb]
        self.components -= 1
        return True

    def connected(self, a: int, b: int) -> bool:
        return self.find(a) == self.find(b)
```

The two-pass iterative `find` avoids recursion entirely. The swap line `self.parent[x], x = root, self.parent[x]` evaluates the right side first — it repoints `x` at the root and steps to `x`'s old parent in one statement. Returning a bool from `union` is deliberate: "this edge connected two previously-separate sets" is exactly the signal most problems need. For string or tuple nodes, swap the arrays for dicts (`self.parent: dict[str, str]`) or map names to indices first.

### The applications

**Number of Connected Components (LC 323).** Union every edge; answer is the `components` counter. (DFS works too — union-find wins when edges arrive incrementally or V is huge and you never need traversal.)

```python
def countComponents(n: int, edges: list[list[int]]) -> int:
    uf = UnionFind(n)
    for a, b in edges:
        uf.union(a, b)
    return uf.components
```

**Graph Valid Tree (LC 261).** A graph is a tree iff it has exactly n−1 edges *and* no cycle (which then forces connectivity — n−1 successful unions leave exactly one component):

```python
def validTree(n: int, edges: list[list[int]]) -> bool:
    if len(edges) != n - 1:
        return False
    uf = UnionFind(n)
    return all(uf.union(a, b) for a, b in edges)
```

**Redundant Connection (LC 684).** A tree plus one extra edge: the answer is the first edge whose endpoints are *already* connected — the `union` returning `False`:

```python
def findRedundantConnection(edges: list[list[int]]) -> list[int]:
    uf = UnionFind(len(edges) + 1)              # nodes are 1..n
    for a, b in edges:
        if not uf.union(a, b):
            return [a, b]
    return []                                   # unreachable per constraints
```

### Worked example: Accounts Merge (LC 721)

**At Google:** a favorite, because it's messy-real-world (identity resolution) and rewards disciplined bookkeeping rather than a trick.

**Problem paraphrase.** Each account is `[name, email, email, ...]`. Two accounts belong to the same person if they share any email. Merge them; output each person's name with their sorted, deduplicated emails.

**Reasoning.** Accounts are nodes; a shared email is an edge. You *could* build that graph and DFS, but union-find matches the "merge groups as evidence arrives" shape directly. The discipline that keeps the code clean: **union account indices, never emails**, and maintain one map `email → first account index that claimed it`. When an email shows up again, union the current account with that first claimant. At the end, group emails by their account's root.

```python
from collections import defaultdict

def accountsMerge(accounts: list[list[str]]) -> list[list[str]]:
    uf = UnionFind(len(accounts))
    email_owner: dict[str, int] = {}            # email -> first account index

    for i, (_name, *emails) in enumerate(accounts):
        for email in emails:
            if email in email_owner:
                uf.union(i, email_owner[email])
            else:
                email_owner[email] = i

    merged = defaultdict(list)                  # root account -> its emails
    for email, owner in email_owner.items():
        merged[uf.find(owner)].append(email)

    return [[accounts[root][0]] + sorted(emails)
            for root, emails in merged.items()]
```

**Complexity.** With E total emails of length L: union-find work O(E·α), hashing O(E·L), and the sort dominates at O(E log E · L) comparisons-worth of work. Space O(E·L).

**Interviewer follow-ups.**
- *Same person, different names?* Can't happen per constraints (same person ⇒ same name), but if names could differ you'd need a rule for which to keep — good place to ask a clarifying question instead of assuming.
- *Streaming — accounts arrive forever?* Union-find is already incremental; keep `email_owner` and the DSU live, and emit merged views on demand. This is exactly why you chose union-find over DFS, and saying so is the senior answer.

### More union-find, briefly

- **Most Stones Removed (LC 947).** Stones sharing a row or column form components; the answer is `stones − components`. Trick: union stone-rows with stone-columns (offset column ids by 10⁰⁵) instead of stone pairs — O(n·α) instead of O(n²).
- **Number of Islands II (LC 305).** Land cells appear one at a time; report island count after each. Each new cell: `components += 1`, then union with adjacent land (each successful union decrements). O(k·α) for k additions. **At Google:** the canonical streaming follow-up to LC 200 — this pairing (static problem, then "now make it dynamic") is a house pattern; anticipate it.

**When union-find beats DFS/BFS:** edges arrive over time (streaming/online), connectivity queries interleave with edge insertions, or you only care about "same set?" and never need actual paths. When the graph is static and given up front, DFS is simpler and equally fast — say the trade-off, then pick.

**Union-Find recognition cues:** "merge," "same group/network/circle," "connected after each operation," "redundant edge," "friend circles," dynamic connectivity of any kind.

---

## Weighted shortest paths

BFS counts edges; once edges have *weights*, you need Dijkstra (non-negative), Bellman–Ford (negatives or hop limits), or Floyd–Warshall (all pairs, small V).

### Dijkstra with `heapq` — the clean template

Dijkstra is BFS with a priority queue: instead of "nearest by edge count first," it settles nodes "nearest by total weight first." Python's `heapq` has no decrease-key, so the interview-standard variant is **lazy deletion**: push duplicates freely, and on pop, skip any entry for a node that's already settled.

```python
import heapq

def dijkstra(graph: dict[int, list[tuple[int, int]]], src: int,
             dst: int | None = None) -> dict[int, int]:
    """graph[u] = [(v, weight), ...]; returns settled shortest distances."""
    dist: dict[int, int] = {}                   # node -> final distance
    heap = [(0, src)]                           # (distance-so-far, node)
    while heap:
        d, node = heapq.heappop(heap)
        if node in dist:
            continue                            # stale entry — skip
        dist[node] = d                          # settled: d is final
        if node == dst:
            break                               # early exit at the target
        for nbr, w in graph.get(node, []):
            if nbr not in dist:
                heapq.heappush(heap, (d + w, nbr))
    return dist
```

Three habits baked into this template are worth narrating in an interview:

- **Skip stale on pop.** A node may sit in the heap several times with different tentative distances. The smallest pops first and settles it; the `if node in dist: continue` line discards the rest. Without it you re-relax nodes and can go quadratic.
- **Early exit.** If you only need `dst`, `break` when it settles — its distance is final at that moment, not before. Popping the target is the certificate; *seeing* it pushed is not.
- **Why non-negative weights are required.** The whole algorithm rests on: "the unsettled node with smallest tentative distance can't be improved later." A negative edge breaks that — some longer-looking path could shrink after the node settles. If negatives are possible, switch to Bellman–Ford and say why.

Complexity with lazy deletion: each edge can push one heap entry, so **O(E log E)** time (log E = O(log V), so it's the familiar O(E log V)), **O(V + E)** space.

### Worked example: Network Delay Time (LC 743)

**Problem paraphrase.** A signal leaves node k in a directed weighted graph; edge weights are travel times. Return when the last node receives it, or −1 if some node never does.

**Reasoning.** "When does each node get the signal" is single-source shortest path with non-negative weights — textbook Dijkstra. The answer is the *max* settled distance, provided all n nodes settled.

```python
import heapq
from collections import defaultdict

def networkDelayTime(times: list[list[int]], n: int, k: int) -> int:
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    dist: dict[int, int] = {}
    heap = [(0, k)]
    while heap:
        d, node = heapq.heappop(heap)
        if node in dist:
            continue
        dist[node] = d
        for nbr, w in graph[node]:
            if nbr not in dist:
                heapq.heappush(heap, (d + w, nbr))
    return max(dist.values()) if len(dist) == n else -1
```

**Complexity.** Time O(E log E), space O(V + E).

**Interviewer follow-ups.**
- *Return the actual path to a given node?* Record `parent[nbr] = node` at push time — but only trust `parent` for settled nodes; reconstruct by walking back from the target. Cleaner: store the parent alongside in the heap tuple and freeze it at settle time.
- *Edge weights could be negative (a link "gains" time)?* Dijkstra's settle argument dies; Bellman–Ford, O(V·E). Negative *cycles* make "shortest" undefined — detect via an extra relaxation round still finding improvements.
- *All nodes to all nodes?* n small → Floyd–Warshall O(V³); otherwise Dijkstra from each node.

### Dijkstra on a different metric: Path With Minimum Effort (LC 1631)

Minimize, over paths through a height grid, the *maximum* absolute height difference along the path. Dijkstra doesn't require the metric to be a sum — it requires that extending a path never *decreases* its cost (monotonicity). `new_cost = max(cost_so_far, |Δheight|)` satisfies that, so Dijkstra works with `max` in place of `+`:

```python
import heapq

def minimumEffortPath(heights: list[list[int]]) -> int:
    rows, cols = len(heights), len(heights[0])
    effort = [[float("inf")] * cols for _ in range(rows)]
    effort[0][0] = 0
    heap = [(0, 0, 0)]                          # (effort, r, c)
    while heap:
        e, r, c = heapq.heappop(heap)
        if (r, c) == (rows - 1, cols - 1):
            return e
        if e > effort[r][c]:
            continue                            # stale
        for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                ne = max(e, abs(heights[nr][nc] - heights[r][c]))
                if ne < effort[nr][nc]:
                    effort[nr][nc] = ne
                    heapq.heappush(heap, (ne, nr, nc))
    return 0
```

O(R·C log(R·C)) time. Elegant alternative: binary search the answer t and BFS using only edges with |Δ| ≤ t — O(R·C log(max height)); the "binary search on the answer + feasibility check" pattern is developed in [Chapter 06](06-binary-search.md). **Swim in Rising Water (LC 778)** is the same shape with `max(effort, height[cell])` as the metric — recognize it as "minimax path → Dijkstra variant or binary search + BFS" (union-find over cells sorted by height also works).

### Worked example: Cheapest Flights Within K Stops (LC 787)

**Problem paraphrase.** Directed flight graph with prices. Find the cheapest src→dst itinerary using at most k intermediate stops (i.e., at most k+1 edges), or −1.

**Reasoning — why vanilla Dijkstra breaks.** Dijkstra settles a node the first time it pops, assuming cheapest-so-far can never be beaten. The stop budget invalidates that: a *cheaper* path to some node may burn *more* stops, leaving too few to reach dst — while a pricier-but-shorter path survives. Settling by price alone throws away exactly the paths you may need. Two fixes:

1. **Dijkstra over an expanded state** `(cost, node, stops_used)` — correct, but you must keep dominated states straight, and the state space is V·k.
2. **Bellman–Ford, capped at k+1 rounds** — simpler and the intended solution. Bellman–Ford's invariant is: after i rounds of relaxing every edge, `dist[v]` is the cheapest path using ≤ i edges. "At most k stops" = "at most k+1 edges" = run exactly k+1 rounds.

**The copy-of-distances subtlety:** within one round you must relax every edge against the *previous* round's values. If you update in place, one round can chain several edges (u improves, then u's improvement propagates to v in the same round), silently using more than i edges after i rounds — the answer comes back too cheap. Snapshot the array each round:

```python
def findCheapestPrice(n: int, flights: list[list[int]],
                      src: int, dst: int, k: int) -> int:
    INF = float("inf")
    dist = [INF] * n
    dist[src] = 0
    for _ in range(k + 1):                      # ≤ k stops ⇒ ≤ k+1 edges
        new_dist = dist[:]                      # relax against LAST round only
        for u, v, w in flights:
            if dist[u] + w < new_dist[v]:
                new_dist[v] = dist[u] + w
        dist = new_dist
    return dist[dst] if dist[dst] < INF else -1
```

**Complexity.** Time O(k·E), space O(V). (Full Bellman–Ford = V−1 rounds, O(V·E), plus one extra round to detect negative cycles.)

**Interviewer follow-ups.**
- *k ≥ n−1?* The constraint is vacuous (no simple path has more edges); plain Dijkstra is now valid and faster.
- *Trace why in-place relaxation is wrong.* One round with edges (src→a, a→b) in that list order updates b via a's *fresh* value — two edges in "one" round. The snapshot makes each round add at most one edge to any path.

### Floyd–Warshall — all pairs, small V

Triple loop, k outermost (k = "intermediate nodes allowed so far" — putting it innermost is *the* classic transcription error). O(V³) time, O(V²) space; practical up to V ≈ 400–500.

```python
def floyd_warshall(n: int, edges: list[tuple[int, int, int]]) -> list[list[float]]:
    INF = float("inf")
    dist = [[INF] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
    for u, v, w in edges:
        dist[u][v] = min(dist[u][v], w)         # tolerate parallel edges
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    return dist
```

Handles negative edges (not negative cycles — those show up as `dist[i][i] < 0`, a tidy detection trick). Canonical use: **Find the City With the Smallest Number of Neighbors at a Threshold Distance (LC 1334)** — n ≤ 100 and you need all-pairs distances, so V³ is free.

### 0-1 BFS — the deque trick

When every edge weighs 0 or 1, you don't need a heap: run BFS with a `deque`, pushing 0-weight neighbors to the *front* (`appendleft` — same distance, so they belong with the current level) and 1-weight neighbors to the *back*. The deque stays sorted by distance and you get Dijkstra's answer in O(V + E). Canonical application: Minimum Cost to Make at Least One Valid Path in a Grid (LC 1368), where following the existing arrow costs 0 and overriding costs 1. Knowing this exists — and saying "0/1 weights, so I can dodge the heap" — is a strong senior signal.

---

## Minimum spanning trees

**Recognition cues:** "connect all points/cities/computers at minimum total cost," "minimum cost to make everything reachable" — no source, no destination, no per-path requirement, just global connectivity. If the problem cares *which* path is short, it's shortest-path; if it only cares that everything is attached cheaply, it's MST.

### Kruskal (sort + union-find) — worked via Min Cost to Connect All Points (LC 1584)

**Problem paraphrase.** Connect n points in the plane, where linking two points costs their Manhattan distance, so that all points are connected at minimum total cost.

**Reasoning.** Complete graph on n points, minimize total edge weight with everything connected — MST verbatim. Kruskal: sort all edges ascending; greedily take any edge joining two *different* components (union-find answers that in O(α)); stop after n−1 accepted edges. The greedy is safe by the standard cut argument: the lightest edge crossing any cut belongs to some MST — worth stating in one sentence, not proving.

```python
def minCostConnectPoints(points: list[list[int]]) -> int:
    n = len(points)
    edges = []
    for i in range(n):
        xi, yi = points[i]
        for j in range(i + 1, n):
            xj, yj = points[j]
            edges.append((abs(xi - xj) + abs(yi - yj), i, j))
    edges.sort()

    uf = UnionFind(n)                           # implementation from earlier
    total = used = 0
    for w, i, j in edges:
        if uf.union(i, j):
            total += w
            used += 1
            if used == n - 1:                   # spanning tree complete
                break
    return total
```

**Complexity.** E = n(n−1)/2 edges: time O(n² log n) for the sort, space O(n²).

**Interviewer follow-ups.**
- *Dense graph like this — anything better?* Prim's with a plain array (no heap) runs O(V²), which beats sorting V² edges when the graph is complete. Trade-off worth naming even if you code Kruskal.
- *Output the chosen edges?* Collect `(i, j)` whenever `union` succeeds.

### Prim (heap) — the sketch

Grow one tree from an arbitrary start; repeatedly take the cheapest edge leaving the tree. Structure is *identical to Dijkstra* with the heap keyed on single-edge weight instead of accumulated distance:

```python
import heapq

def prim(n: int, adj: dict[int, list[tuple[int, int]]]) -> int:
    total = 0
    seen: set[int] = set()
    heap = [(0, 0)]                             # (edge weight, node)
    while heap and len(seen) < n:
        w, node = heapq.heappop(heap)
        if node in seen:
            continue                            # lazy deletion again
        seen.add(node)
        total += w
        for nbr, nw in adj[node]:
            if nbr not in seen:
                heapq.heappush(heap, (nw, nbr))
    return total
```

O(E log E) time. Choose Kruskal when edges are handed to you as a list (it composes with union-find you've already written); choose Prim when you have adjacency structure or the graph is dense.

---

## Advanced patterns — know the shape

Full implementations of these are rarely demanded at L5, but you should recognize them instantly, sketch the idea, and code them with some interviewer collaboration. Honest self-assessment beats bluffing: "this is Tarjan's bridge-finding; I know the low-link idea and can derive the details" is a fine answer.

### Bridges — Critical Connections in a Network (LC 1192)

**Shape:** find every edge whose removal disconnects the graph. Brute force removes each edge and re-runs DFS: O(E·(V+E)) — state it, then improve. **Tarjan's low-link idea:** run one DFS, stamping each node with a discovery time `disc[u]`. Let `low[u]` be the earliest discovery time reachable from u's subtree using tree edges plus at most one back edge. After exploring child v, if `low[v] > disc[u]`, nothing in v's subtree can reach u or above except through the tree edge (u, v) — so (u, v) is a bridge. One pass, O(V+E).

```python
def critical_connections(n: int, connections: list[list[int]]) -> list[list[int]]:
    adj = defaultdict(list)
    for a, b in connections:
        adj[a].append(b)
        adj[b].append(a)
    disc = [0] * n          # 0 = unvisited; times start at 1
    low = [0] * n
    bridges, timer = [], 1

    def dfs(u: int, parent: int) -> None:
        nonlocal timer
        disc[u] = low[u] = timer
        timer += 1
        for v in adj[u]:
            if v == parent:
                continue                    # don't reuse the tree edge backwards
            if disc[v]:                     # visited: back edge
                low[u] = min(low[u], disc[v])
            else:
                dfs(v, u)
                low[u] = min(low[u], low[v])
                if low[v] > disc[u]:
                    bridges.append([u, v])

    dfs(0, -1)                              # graph is connected by constraints
    return bridges
```

Recursion depth can hit n — mention the iterative rewrite or a raised recursion limit ([Chapter 02](../part-1-foundations/02-python-interview-toolkit.md)). Articulation *points* use the same machinery with `low[v] >= disc[u]` plus a root special case — know that sentence.

### Eulerian path — Reconstruct Itinerary (LC 332)

**Shape:** use every edge exactly once (not every node — that's Hamiltonian and NP-hard; saying this distinction out loud is worth points). Hierholzer's algorithm: greedily walk edges, and when you dead-end, the finished node goes to the *front* of the route — equivalently, append on post-order and reverse at the end. For the lexicographically-smallest itinerary, always take the smallest available destination first (sort once, consume with an index or heap).

```python
def find_itinerary(tickets: list[list[str]]) -> list[str]:
    adj = defaultdict(list)
    for src, dst in sorted(tickets, reverse=True):
        adj[src].append(dst)               # each list ends sorted ascending; pop() takes smallest
    route = []

    def visit(airport: str) -> None:
        while adj[airport]:
            visit(adj[airport].pop())      # consume the edge before recursing? No — pop chooses smallest,
        route.append(airport)              # and consuming it *is* using the edge exactly once
    visit("JFK")
    return route[::-1]
```

The subtle point to narrate: nodes are appended only when they have no unused departures left (post-order), which is exactly why reversing yields a valid edge-covering path even when a greedy walk dead-ends early. O(E log E) for the sort, O(E) for the walk.

### The rest of the recognition shelf

- **A\*** — Dijkstra plus an admissible heuristic (never overestimates) added to the priority key; grid pathfinding with Manhattan/Chebyshev distance. Mention when asked to speed up point-to-point Dijkstra; almost never worth coding in 45 minutes.
- **Strongly connected components** — Kosaraju: DFS once for finish order, reverse every edge, DFS in reverse finish order; each tree is an SCC. Use case: condensing a directed graph into a DAG before other reasoning.
- **Bus Routes (LC 815)** — the modeling lesson, **At Google:** flavored. Nodes are *routes*, not stops (routes sharing a stop are adjacent); BFS counts route-boardings. When a graph problem looks huge, ask "what should a node be?" before coding — the right node choice collapses the problem.
- **0-1 BFS** — weights restricted to {0, 1}: use a deque, pushing weight-0 neighbors to the front and weight-1 to the back. Dijkstra's answer at BFS cost.

---

## Choosing the algorithm

Run this decision list out loud at the start of any graph problem — it is precisely what interviewers hope to hear:

1. **Unweighted shortest path / fewest steps** → BFS (multi-source if many starts; bidirectional if start and goal are both known and branching is wide).
2. **Weighted, non-negative** → Dijkstra with the heap + lazy deletion.
3. **Weighted with negative edges, or "at most k hops"** → Bellman-Ford (k+1 rounds with the copied-distances subtlety).
4. **Reachability / components / flood fill** → DFS or BFS, whichever you write faster; DFS for grids, BFS when depth could blow the stack.
5. **Order things under prerequisites / detect dependency cycles** → topological sort (Kahn's).
6. **Connectivity that *changes over time* (edges stream in, queries interleave)** → union-find.
7. **Connect everything at minimum total cost** → MST: Kruskal (edge list) or Prim (adjacency).
8. **All-pairs distances, small V (≤ ~400)** → Floyd-Warshall.
9. **"Every edge exactly once"** → Eulerian path; **"every node exactly once"** → NP-hard, expect small n + bitmask ([Chapter 14](14-dynamic-programming.md)).
10. **Which edges/nodes are single points of failure** → bridges / articulation points.

## Complexity reference

| Algorithm | Time | Space | Notes |
|---|---|---|---|
| BFS / DFS | O(V + E) | O(V) | Grid: V = rows·cols, E ≈ 4V |
| Multi-source BFS | O(V + E) | O(V) | Seed the queue with all sources |
| Topological sort (Kahn) | O(V + E) | O(V) | Leftover count < V ⇒ cycle |
| Union-find (m ops) | O(m · α(n)) ≈ O(m) | O(n) | Path compression + union by size |
| Dijkstra (heapq) | O(E log E) | O(V + E) | Lazy deletion; non-negative only |
| Bellman-Ford | O(V · E) — or O(k · E) for k rounds | O(V) | Negative edges OK; detects neg. cycles |
| Floyd-Warshall | O(V³) | O(V²) | All pairs; tiny V only |
| Kruskal / Prim | O(E log E) | O(V + E) | MST |
| Tarjan bridges | O(V + E) | O(V) | Single DFS, low-links |
| Hierholzer | O(E log E) w/ sorting | O(E) | Eulerian path |

## Pitfalls & gotchas

**Algorithmic**

- **Marking visited on dequeue instead of enqueue** — the classic BFS bug: the same node enters the queue many times and "O(V+E)" quietly becomes exponential-ish on dense graphs. Mark when you *add*.
- **Forgetting that BFS shortest-path proofs need unweighted edges.** The moment weights appear, reach for Dijkstra — and the moment negatives appear, drop Dijkstra.
- **Directed vs undirected cycle detection are different algorithms.** Parent-skipping works only undirected; colors/rec-stack only directed. Using the wrong one produces confident wrong answers.
- **Building the graph wrong:** missing the reverse edge on undirected input; including self-loops in cycle logic; forgetting isolated nodes that appear in `n` but not in the edge list (iterate `range(n)`, not just adjacency keys).
- **Union-find without compression/size** is O(n) per op on adversarial inputs — write both optimizations by default; they're four lines.
- **Grid in-place marking** mutates the caller's input — fine in interviews *if you say it* and offer the visited-set alternative.

**Python-specific**

- Recursive DFS dies around depth ~1000: a 1000×1000 grid *will* overflow. Either `sys.setrecursionlimit(...)` with a comment, or write iterative DFS/BFS — and say why.
- `defaultdict` inside membership checks creates phantom nodes (`if adj[x]` inserts x). Use `.get()` or check `x in adj` when reading.
- Tuples for heap entries compare element-by-element — ensure the second element is always comparable or add a counter ([Chapter 10](10-heaps-and-priority-queues.md)).
- `deque.popleft()` is your BFS queue; `list.pop(0)` is an O(n) trap.

## Interview tips

1. **Say the modeling sentence first:** "Nodes are X, edges are Y, and the question is really Z (shortest path / ordering / connectivity)." Half of Google's graph questions are modeling tests wearing a costume — word ladders, currency conversion, prerequisite chains, bus routes.
2. **Ask about the graph's shape:** directed? weighted? can it be disconnected? cycles possible? size bounds? Each answer prunes the algorithm menu, and asking is itself scored.
3. **Write the template you drill, not a bespoke variant.** Interviewers watch for fluency; the visited-on-enqueue BFS and the lazy-deletion Dijkstra should come out of your hands identically every time.
4. **Complexity in V and E, unprompted,** and translate for grids (V = m·n).
5. **When stuck, enumerate the decision list above out loud** — it usually locates the tool, and even when it doesn't, it shows systematic thinking, which is the actual thing being graded.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Flood Fill (LC 733) | Easy | Grid DFS warm-up |
| Number of Islands (LC 200) | Medium | Components on a grid — the canonical |
| Max Area of Island (LC 695) | Medium | DFS with aggregation |
| Rotting Oranges (LC 994) | Medium | Multi-source BFS + level timing |
| Clone Graph (LC 133) | Medium | Traversal + old→new mapping |
| Pacific Atlantic Water Flow (LC 417) | Medium | Reverse-flow insight, two searches |
| Surrounded Regions (LC 130) | Medium | Border-first inversion |
| Course Schedule (LC 207) | Medium | Cycle detection = topo sort feasibility |
| Course Schedule II (LC 210) | Medium | Kahn's algorithm, order output |
| Graph Valid Tree (LC 261) | Medium | n−1 edges + connected; UF or DFS |
| Number of Connected Components (LC 323) | Medium | Union-find basics |
| Redundant Connection (LC 684) | Medium | First edge that closes a cycle (UF) |
| Accounts Merge (LC 721) | Medium | Union-find on real-world keys |
| Word Ladder (LC 127) | Hard | Implicit graph + BFS + neighbor generation |
| Network Delay Time (LC 743) | Medium | Dijkstra template |
| Path With Minimum Effort (LC 1631) | Medium | Dijkstra on a max-edge metric |
| Cheapest Flights Within K Stops (LC 787) | Medium | Bellman-Ford rounds; why Dijkstra breaks |
| Min Cost to Connect All Points (LC 1584) | Medium | MST in disguise |
| Reconstruct Itinerary (LC 332) | Hard | Eulerian path, post-order reversal |
| Alien Dictionary (LC 269) | Hard | Topo sort + edge extraction + edge cases |
| Swim in Rising Water (LC 778) | Hard | Dijkstra/binary-search duality |
| Bus Routes (LC 815) | Hard | Choosing what a node is |
| Critical Connections (LC 1192) | Hard | Tarjan low-links |

---

[⬅ README](../README.md) · [Next: 14 — Dynamic Programming ➡](14-dynamic-programming.md)



