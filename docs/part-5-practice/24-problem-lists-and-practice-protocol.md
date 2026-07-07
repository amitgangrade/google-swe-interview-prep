# 24. Problem Lists & Practice Protocol

Volume without a system is the most common way people waste months of prep. This chapter gives you the *system*: a tiered master list (~150 problems) that is the spine of the whole curriculum, and a practice protocol that turns each attempt into retained skill. The tiers map to the coding chapters — read a chapter, then solve its slice of Tier 1, then Tier 2. **Conditions are non-negotiable:** timed, bare editor, out loud, no execution until you declare done ([Chapter 00](../00-study-plans.md)). Time caps: **Easy 15 min, Medium 25–30 min, Hard 40 min.** A problem solved comfortably in an IDE with autocomplete teaches you almost nothing about interview performance.

---

## How to use these lists

- **Tier 1 (the core 75)** is mandatory — it covers every pattern Google tests, with the canonical problems. Finish it before you interview.
- **Tier 2 (the next 50)** is breadth and follow-up variants — do it if you have time (the 12- and 8-week plans include it).
- **Tier 3 (25 stretch hards)** is the Google-hard flavor — attempt these once your fundamentals are solid; they're for polish, not foundation.
- **Ordering:** follow the chapters. Don't grind 50 array problems then 50 DP problems — interleave as the curriculum does, because pattern *recognition* (knowing which tool to reach for) is trained by variety, not repetition.
- **Track every attempt** in your error log ([Chapter 00](../00-study-plans.md)) and feed failures into spaced repetition. This is where retention actually comes from.

---

## Tier 1 — the core 75

Grouped by chapter. The "teaches" column is the *one thing* to internalize from each.

### Arrays, strings & hashing (ch. 04)
| Problem | Difficulty | Teaches |
|---|---|---|
| Two Sum (LC 1) | Easy | Hash-map complement lookup |
| Group Anagrams (LC 49) | Medium | Canonical-key bucketing |
| Product of Array Except Self (LC 238) | Medium | Prefix/suffix products, no division |
| Longest Consecutive Sequence (LC 128) | Medium | Set + only-start-of-run |
| Subarray Sum Equals K (LC 560) | Medium | Prefix sum + hashmap (negatives!) |
| Sort Colors (LC 75) | Medium | Dutch national flag partition |

### Two pointers & sliding window (ch. 05)
| Problem | Difficulty | Teaches |
|---|---|---|
| 3Sum (LC 15) | Medium | Sorted opposite-ends + dedupe discipline |
| Container With Most Water (LC 11) | Medium | Move-the-shorter-wall argument |
| Trapping Rain Water (LC 42) | Hard | Two-pointer invariant |
| Longest Substring Without Repeating (LC 3) | Medium | The variable-window template |
| Minimum Window Substring (LC 76) | Hard | Have/need counters, shrink-to-optimal |
| Sliding Window Maximum (LC 239) | Hard | Monotonic deque |

### Binary search (ch. 06)
| Problem | Difficulty | Teaches |
|---|---|---|
| Find First and Last Position (LC 34) | Medium | Boundary search / bisect |
| Search in Rotated Sorted Array (LC 33) | Medium | Which-half-is-sorted |
| Koko Eating Bananas (LC 875) | Medium | Binary search on the answer |
| Split Array Largest Sum (LC 410) | Hard | Minimize-the-maximum framework |
| Median of Two Sorted Arrays (LC 4) | Hard | Partition invariant |

### Linked lists (ch. 07)
| Problem | Difficulty | Teaches |
|---|---|---|
| Reverse Linked List (LC 206) | Easy | Three-pointer reversal |
| Merge Two Sorted Lists (LC 21) | Easy | Dummy-head merging |
| Reorder List (LC 143) | Medium | Compose middle + reverse + merge |
| Copy List with Random Pointer (LC 138) | Medium | Interleaved clone / hashmap |
| Reverse Nodes in k-Group (LC 25) | Hard | Careful pointer surgery |
| LRU Cache (LC 146) | Medium | Hashmap + doubly-linked list |

### Stacks & queues (ch. 08)
| Problem | Difficulty | Teaches |
|---|---|---|
| Valid Parentheses (LC 20) | Easy | Stack matching |
| Min Stack (LC 155) | Medium | Auxiliary state alongside a stack |
| Decode String (LC 394) | Medium | Nested-structure stack |
| Daily Temperatures (LC 739) | Medium | Monotonic stack |
| Basic Calculator II (LC 227) | Medium | Expression parsing with a stack |
| Largest Rectangle in Histogram (LC 84) | Hard | Monotonic stack with spans |

### Trees & BSTs (ch. 09)
| Problem | Difficulty | Teaches |
|---|---|---|
| Maximum Depth (LC 104) | Easy | Return-up pattern |
| Diameter of Binary Tree (LC 543) | Easy | Global accumulator + height |
| Binary Tree Level Order (LC 102) | Medium | BFS level-size loop |
| Lowest Common Ancestor (LC 236) | Medium | The split recursion |
| Validate BST (LC 98) | Medium | Bounds pass-down |
| Kth Smallest in BST (LC 230) | Medium | Controlled inorder |
| Binary Tree Right Side View (LC 199) | Medium | Level order, last per level |
| All Nodes Distance K (LC 863) | Medium | Graph-ify a tree + BFS |
| Vertical Order Traversal (LC 987) | Hard | Precision on tie rules |
| Serialize and Deserialize (LC 297) | Hard | Format design + rebuild |
| Binary Tree Maximum Path Sum (LC 124) | Hard | Return-up vs accumulator |

### Heaps (ch. 10)
| Problem | Difficulty | Teaches |
|---|---|---|
| Kth Largest Element (LC 215) | Medium | Heap vs quickselect |
| Top K Frequent Elements (LC 347) | Medium | Heap vs bucket sort |
| Merge K Sorted Lists (LC 23) | Hard | K-way merge with a heap |
| Find Median from Data Stream (LC 295) | Hard | Two-heap balance |
| Task Scheduler (LC 621) | Medium | Greedy + heap simulation |

### Backtracking (ch. 11)
| Problem | Difficulty | Teaches |
|---|---|---|
| Subsets (LC 78) | Medium | The pick/skip template |
| Permutations (LC 46) | Medium | used-set / swap-in-place |
| Combination Sum (LC 39) | Medium | Reuse via recursing on i |
| Generate Parentheses (LC 22) | Medium | Prune-to-validity invariants |
| Word Search (LC 79) | Medium | Grid DFS + in-place visited |
| Palindrome Partitioning (LC 131) | Medium | Prefix-validity pruning |
| N-Queens (LC 51) | Hard | Diagonal-set pruning |

### Tries (ch. 12)
| Problem | Difficulty | Teaches |
|---|---|---|
| Implement Trie (LC 208) | Medium | Core trie operations |
| Design Add and Search Words (LC 211) | Medium | Wildcard DFS |
| Word Search II (LC 212) | Hard | One trie + single grid DFS |

### Graphs (ch. 13)
| Problem | Difficulty | Teaches |
|---|---|---|
| Number of Islands (LC 200) | Medium | Grid components |
| Rotting Oranges (LC 994) | Medium | Multi-source BFS |
| Clone Graph (LC 133) | Medium | Traversal + old→new map |
| Pacific Atlantic Water Flow (LC 417) | Medium | Reverse-flow insight |
| Course Schedule II (LC 210) | Medium | Topological sort (Kahn) |
| Alien Dictionary (LC 269) | Hard | Topo sort + edge extraction |
| Accounts Merge (LC 721) | Medium | Union-find on real keys |
| Word Ladder (LC 127) | Hard | Implicit graph BFS |
| Network Delay Time (LC 743) | Medium | Dijkstra |
| Cheapest Flights Within K Stops (LC 787) | Medium | Bellman-Ford rounds |
| Min Cost to Connect All Points (LC 1584) | Medium | MST |

### Dynamic programming (ch. 14)
| Problem | Difficulty | Teaches |
|---|---|---|
| Climbing Stairs (LC 70) | Easy | 1-D DP shape |
| House Robber (LC 198) | Medium | Take/skip |
| Coin Change (LC 322) | Medium | Unbounded knapsack |
| Word Break (LC 139) | Medium | 1-D over splits |
| Longest Increasing Subsequence (LC 300) | Medium | O(n²) and O(n log n) |
| Longest Common Subsequence (LC 1143) | Medium | Two-sequence DP |
| Edit Distance (LC 72) | Medium | Three-op string DP |
| Partition Equal Subset Sum (LC 416) | Medium | 0/1 subset sum |
| Longest Palindromic Substring (LC 5) | Medium | Expand-around-center |
| Best Time with Cooldown (LC 309) | Medium | State-machine DP |
| Longest Increasing Path in Matrix (LC 329) | Hard | Memoized DFS on a DAG |

### Greedy & intervals (ch. 15)
| Problem | Difficulty | Teaches |
|---|---|---|
| Merge Intervals (LC 56) | Medium | The merge template |
| Insert Interval (LC 57) | Medium | Three-phase scan |
| Non-overlapping Intervals (LC 435) | Medium | End-sort activity selection |
| Meeting Rooms II (LC 253) | Medium | Heap / sweep-line |
| Jump Game II (LC 45) | Medium | Level-sweep greedy |
| Gas Station (LC 134) | Medium | Reset-start argument |
| Partition Labels (LC 763) | Medium | Frontier-extension sweep |

### Math & bits (ch. 16)
| Problem | Difficulty | Teaches |
|---|---|---|
| Single Number (LC 136) | Easy | XOR cancellation |
| Pow(x, n) (LC 50) | Medium | Fast exponentiation |
| Random Pick with Weight (LC 528) | Medium | Prefix sums + binary search |

### Advanced & design (ch. 17)
| Problem | Difficulty | Teaches |
|---|---|---|
| Insert Delete GetRandom O(1) (LC 380) | Medium | Array + index map, swap-pop |
| Time-Based Key-Value Store (LC 981) | Medium | Versioned values + bisect |

*(That's exactly 75 problems spanning chapters 04–17.)*

---

## Tier 2 — the next 50

Breadth and follow-up variants. Same conditions and caps.

| Problem | Difficulty | Chapter |
|---|---|---|
| Contains Duplicate (LC 217) | Easy | 04 |
| Valid Anagram (LC 242) | Easy | 04 |
| Encode and Decode Strings (LC 271) | Medium | 04 |
| First Missing Positive (LC 41) | Hard | 04 |
| Spiral Matrix (LC 54) | Medium | 04 |
| Set Matrix Zeroes (LC 73) | Medium | 04 |
| Valid Palindrome (LC 125) | Easy | 05 |
| Longest Repeating Character Replacement (LC 424) | Medium | 05 |
| Permutation in String (LC 567) | Medium | 05 |
| Find All Anagrams (LC 438) | Medium | 05 |
| Subarrays with K Different Integers (LC 992) | Hard | 05 |
| Search in Rotated Sorted Array II (LC 81) | Medium | 06 |
| Find Peak Element (LC 162) | Medium | 06 |
| Find Minimum in Rotated Sorted Array (LC 153) | Medium | 06 |
| Add Two Numbers (LC 2) | Medium | 07 |
| Linked List Cycle II (LC 142) | Medium | 07 |
| Palindrome Linked List (LC 234) | Easy | 07 |
| Sort List (LC 148) | Medium | 07 |
| Evaluate Reverse Polish Notation (LC 150) | Medium | 08 |
| Car Fleet (LC 853) | Medium | 08 |
| Remove K Digits (LC 402) | Medium | 08 |
| Construct Binary Tree from Preorder+Inorder (LC 105) | Medium | 09 |
| Path Sum III (LC 437) | Medium | 09 |
| BST Iterator (LC 173) | Medium | 09 |
| Delete Node in a BST (LC 450) | Medium | 09 |
| K Closest Points to Origin (LC 973) | Medium | 10 |
| Kth Smallest in a Sorted Matrix (LC 378) | Medium | 10 |
| Reorganize String (LC 767) | Medium | 10 |
| Subsets II (LC 90) | Medium | 11 |
| Combination Sum II (LC 40) | Medium | 11 |
| Letter Combinations of a Phone Number (LC 17) | Medium | 11 |
| Restore IP Addresses (LC 93) | Medium | 11 |
| Search Suggestions System (LC 1268) | Medium | 12 |
| Maximum XOR of Two Numbers (LC 421) | Medium | 12 |
| Surrounded Regions (LC 130) | Medium | 13 |
| Graph Valid Tree (LC 261) | Medium | 13 |
| Redundant Connection (LC 684) | Medium | 13 |
| Reconstruct Itinerary (LC 332) | Hard | 13 |
| Decode Ways (LC 91) | Medium | 14 |
| Maximum Product Subarray (LC 152) | Medium | 14 |
| Coin Change II (LC 518) | Medium | 14 |
| Unique Paths (LC 62) | Medium | 14 |
| Interleaving String (LC 97) | Medium | 14 |
| Palindromic Substrings (LC 647) | Medium | 14 |
| House Robber II (LC 213) | Medium | 14 |
| Best Time to Buy and Sell Stock III (LC 123) | Hard | 14 |
| Minimum Number of Arrows (LC 452) | Medium | 15 |
| Car Pooling (LC 1094) | Medium | 15 |
| Counting Bits (LC 338) | Easy | 16 |
| Happy Number (LC 202) | Easy | 16 |

*(Exactly 50.)*

---

## Tier 3 — 25 stretch hards (the Google flavor)

Attempt these once fundamentals are solid — polish, not foundation. Extended time caps are fine; the goal is to stretch and recognize the shapes.

| Problem | Difficulty | Note |
|---|---|---|
| Trapping Rain Water II (LC 407) | Hard | Heap-based flood on a grid |
| The Skyline Problem (LC 218) | Hard | Sweep + lazy-deletion heap |
| Expression Add Operators (LC 282) | Hard | **At Google:** favorite; the `*` fix-up |
| Word Ladder II (LC 126) | Hard | BFS + path reconstruction |
| Sliding Window Median (LC 480) | Hard | Two heaps + lazy deletion |
| Burst Balloons (LC 312) | Hard | Interval DP, last-operation |
| Regular Expression Matching (LC 10) | Hard | `*` two-case string DP |
| Distinct Subsequences (LC 115) | Hard | Counting string DP |
| Longest Duplicate Substring (LC 1044) | Hard | Binary search + rolling hash |
| Count of Smaller Numbers After Self (LC 315) | Hard | BIT / merge-sort counting |
| Range Module (LC 715) | Hard | Sorted disjoint intervals |
| Smallest Range Covering K Lists (LC 632) | Hard | K-way pointer + heap |
| Shortest Subarray with Sum ≥ K (LC 862) | Hard | Prefix sums + monotonic deque |
| Bus Routes (LC 815) | Hard | Model routes as nodes |
| Swim in Rising Water (LC 778) | Hard | Dijkstra/binary-search duality |
| Critical Connections (LC 1192) | Hard | Tarjan bridges |
| Employee Free Time (LC 759) | Hard | Merge + find gaps |
| LFU Cache (LC 460) | Hard | Frequency buckets + min-freq |
| Serialize/Deserialize N-ary Tree (LC 428) | Hard | Child-count encoding |
| Text Justification (LC 68) | Medium* | **At Google:** implementation-heavy favorite (*hard in practice) |
| Guess the Word (LC 843) | Hard | **At Google:** interactive/minimax lore |
| Robot Room Cleaner (LC 489) | Hard | Backtracking with relative movement |
| Cracking the Safe (LC 753) | Hard | Eulerian path / de Bruijn |
| Number of Islands II (LC 305) | Hard | Streaming union-find |
| Maximum Profit in Job Scheduling (LC 1235) | Hard | DP + binary search on intervals |

*(Exactly 25.)*

---

## The Google flavor

A few honest observations about Google's coding style so you calibrate correctly:

- **Google bans leaked questions and rotates constantly.** Chasing "Google-tagged" lists is low-value — you can't out-memorize a rotating bank. **Pattern mastery is what transfers**; that's why this curriculum is organized by pattern, not by company tag.
- **The *style* is stable**, even as specific problems change:
  - **Deliberately ambiguous statements** — clarifying the problem is *part of the test*. A vague prompt is intentional; ask.
  - **Chained follow-ups that mutate the problem** — "now the array doesn't fit in memory," "now updates stream in." The senior signal is adapting your solution, not having pre-memorized the variant.
  - **Implementation-heavy simulations** — Text Justification, calculator variants, game boards. These reward clean, careful code over algorithmic cleverness.
  - **Design-a-class problems** — LRU/LFU/iterator-style ([Chapter 17](../part-2-coding/17-advanced-topics-and-design-problems.md)).
  - **"Medium that becomes hard via follow-up"** — the base problem is approachable; the interviewer escalates until you reach your limit. Expect it and stay composed.

Don't optimize for "have I seen this exact problem." Optimize for "can I recognize the pattern and derive the solution live" — that's what the rotation is designed to test.

---

## The practice protocol

### The when-stuck protocol (the cardinal rule)

**Reading a solution before an honest attempt is the single worst practice habit** — it creates the illusion of learning while training nothing. Instead:

1. **Attempt honestly for the full cap** (25–30 min for a medium). Struggling is the training stimulus; don't cut it short.
2. **If still stuck, read the *approach*, not the code** — just enough to unblock the idea (a hint, the pattern name), then close it.
3. **Implement it yourself** from the idea. If you read code, you learned nothing; if you implemented from an idea, you learned the pattern.
4. **Next day, re-solve from a blank page** — this is when you find out whether it stuck.
5. **Log it** and enter the spaced-repetition cycle (D+3, D+7, D+14 — [Chapter 00](../00-study-plans.md)).

### Per-problem self-score

After each attempt, jot a one-line self-score (1–4 each): **communication** (did I talk out loud?), **approach** (did I find the optimal path?), **code** (clean, correct, idiomatic?), **testing** (did I test before declaring done?). Trends across these four columns reveal your specific weakness — maybe your code is fine but you never test, or you solve silently. Fix the trend, not individual problems.

### Quota mapping

The three study plans ([Chapter 00](../00-study-plans.md)) map to these tiers:
- **12-week:** all of Tier 1 + Tier 2, plus ~half of Tier 3 (~150 attempts + spaced re-solves).
- **8-week:** all of Tier 1 + Tier 2 (~125).
- **4-week:** all of Tier 1 (75), triaged toward the highest-frequency patterns (arrays, windows, trees, graphs, DP, heaps, intervals).

### The error log

Your highest-leverage habit — one row per attempt, same day, in the template from [Chapter 00](../00-study-plans.md). After ~30 rows, read the "root cause" and "trigger cue" columns top to bottom: your personal failure modes become obvious and fixable, and this log becomes your final-48-hours review material.

## Pitfalls & gotchas

- **Grinding volume in comfortable conditions** (IDE, untimed, silent) — it doesn't transfer to the interview. Practice like you'll play.
- **Reading solutions before attempting** — the cardinal sin; it feels productive and teaches nothing.
- **Never re-solving** — first-time solves fade; the spaced re-solves are where retention lives.
- **Chasing company-tagged lists** instead of building pattern mastery.
- **Skipping the "test before done" step** in practice — you're training the habit of *not* testing, which shows up in the real round.
- **Not logging** — without the error log you'll repeat the same mistakes for months without noticing the pattern.

## Interview tips

1. **Every practice rep is a dress rehearsal** — timer on, talking out loud, no execution until you declare done. The habits you drill are the habits you'll perform.
2. **Prioritize breadth of patterns over depth of any one** — Google's rotation rewards recognition across the whole space.
3. **Treat the escalating follow-up as the norm** — practice adapting a solved problem ("now it streams," "now n is 10⁹") rather than only solving from scratch.
4. **Re-solve your failures on schedule** — the spaced-repetition cycle is not optional; it's the mechanism.
5. **Read your error log weekly** — it's a mirror of your specific weaknesses and the fastest way to improve.

---

[⬅ README](../README.md) · [Next: 25 — Mock Interviews & Final Prep ➡](25-mock-interviews-and-final-prep.md)