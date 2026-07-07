# 07. Linked Lists

Linked-list problems look beneath a senior engineer's dignity — the data structure is trivial, the algorithms are short — yet they are among the highest-signal screens in a Google loop, because they expose whether you can mutate structure under pressure without losing nodes or creating accidental cycles. This chapter rebuilds that pointer discipline deliberately: a small toolkit (the sentinel node, save-before-rewire), three core moves (in-place reversal, fast/slow pointers, dummy-head splicing), then the composite problems that are just those moves in sequence, ending with the flagship LRU Cache — a hash map fused with a doubly-linked list, and the most-asked design-lite problem in senior interviews.

---

## The toolkit: nodes, sentinels, pointer surgery

### The node class

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

Write it from memory in ten seconds. Two Python facts matter more than the class: variables hold *references* (`a = b` makes two names for one node — mutating `a.next` mutates what `b` sees), and node equality defaults to *identity* (`a is b`), which is exactly what cycle and intersection problems need — compare nodes, never values, when the question is "is this the same node?".

### The sentinel (dummy head)

**Rule: the moment the head of your result might change, or might not exist yet, allocate a sentinel and build after it.**

```python
dummy = ListNode()            # sentinel — never part of the data
tail = dummy
# ... splice real nodes onto tail ...
return dummy.next             # the real head, whatever it turned out to be
```

Without a sentinel, every operation that can touch the first node needs an "am I at the head?" branch — merging (LC 21), deletions (LC 19), partitioning (LC 86), reversing a prefix (LC 92 with `left = 1`) — and those branches are where bugs live. One allocation removes them all. The idea scales: the LRU cache at the end of this chapter uses *two* sentinels (head and tail of a doubly-linked list) so insertion and removal never special-case the ends.

### Pointer-surgery discipline

1. **Draw boxes and arrows.** Sketch three nodes and number the pointer moves before coding. Interviewers actively like watching this.
2. **Save before you sever.** About to overwrite `curr.next`? Capture it first (`nxt = curr.next`) — once overwritten, the rest of the list is unreachable.
3. **One rewiring per line.** Python tuple assignment evaluates the whole right side first — safe, but it hides ordering; under pressure, prefer explicit temporaries.
4. **Trace two nodes, then zero and one.** Nearly every off-by-one shows up on a 2-node list; `None` and single-node inputs catch the rest.

---

## Pattern: in-place reversal

**Recognition cues:** "reverse", "reorder from the back", "in groups of k" — walking a list backwards without extra space. **Complexity:** O(n) time, O(1) space (iterative).

### Reverse Linked List (LC 206) — the fundamental move

Paraphrase: reverse a singly linked list, return the new head.

Reasoning: brute force copies values into a Python list, reverses, rebuilds — O(n) extra space, and it dodges the point. The insight is that reversal is a local flip repeated n times: at each node, point `next` backwards. Doing that without losing the remainder takes exactly three names: `prev`, `curr`, and a saved `nxt`.

```python
def reverse_list(head: ListNode | None) -> ListNode | None:
    prev, curr = None, head
    while curr:
        nxt = curr.next        # 1. save — or the tail is lost
        curr.next = prev       # 2. flip the arrow
        prev = curr            # 3. advance prev
        curr = nxt             # 4. advance curr
    return prev                # curr is None; prev is the new head
```

Complexity: O(n) time, O(1) space. The recursive version comes up as a follow-up:

```python
def reverse_list_rec(head: ListNode | None) -> ListNode | None:
    if not head or not head.next:
        return head
    new_head = reverse_list_rec(head.next)   # reverses everything after head
    head.next.next = head                    # old successor now points back
    head.next = None                         # head becomes the tail
    return new_head
```

Follow-ups: *recursive cost?* — same O(n) time, O(n) stack; a 10⁵-node list can blow CPython's recursion limit (chapter 02). *Why not swap values?* — other code may hold references to specific nodes, and the interviewer wants pointer work anyway. *Partial reversal?* — that's LC 92 / LC 25, next.

### Reverse Linked List II (LC 92)

Reverse positions `left..right` (1-indexed) in one pass, by **head insertion**: park `prev` just before the window, then repeatedly unlink the node after `curr` and re-insert it at the window front. After `right − left` moves the window is reversed. The sentinel handles `left = 1`.

```python
def reverse_between(head: ListNode, left: int, right: int) -> ListNode:
    dummy = ListNode(0, head)
    prev = dummy
    for _ in range(left - 1):          # prev = node just before the window
        prev = prev.next
    curr = prev.next                   # first node of the window; ends up last
    for _ in range(right - left):
        nxt = curr.next                # node to move to the front
        curr.next = nxt.next           # unlink nxt
        nxt.next = prev.next           # nxt points at current window head
        prev.next = nxt                # nxt becomes the new window head
    return dummy.next
```

Trace on `1→2→3→4→5, left=2, right=4`: `1→3→2→4→5`, then `1→4→3→2→5`. O(n) time, O(1) space.

### Reverse Nodes in k-Group (LC 25) — worked

Paraphrase: reverse the list k nodes at a time; a final group shorter than k stays as-is.

Reasoning: this is LC 206 run repeatedly — the entire difficulty is bookkeeping. For each group: (a) confirm k nodes exist, (b) reverse that window, (c) stitch it between neighbors. Name the anchors — `group_prev` (before the group) and `group_next` (after) — and note that after reversal the group's *old head* is its new tail, i.e. the next `group_prev`.

```python
def reverse_k_group(head: ListNode, k: int) -> ListNode:
    dummy = ListNode(0, head)
    group_prev = dummy
    while True:
        kth = group_prev                     # find the k-th node of this group
        for _ in range(k):
            kth = kth.next
            if not kth:
                return dummy.next            # fewer than k left: done
        group_next = kth.next
        # reverse group_prev.next .. kth, seeding prev with group_next
        prev, curr = group_next, group_prev.next
        while curr is not group_next:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt
        old_head = group_prev.next           # old head is now the group's tail
        group_prev.next = kth                # attach reversed group
        group_prev = old_head
```

Seeding `prev = group_next` is the elegant part: the old head's `next` lands on the following group automatically — no separate stitch. Complexity: each node is visited twice (scan + reversal) → O(n) time, O(1) space.

Follow-ups: *reverse the leftover partial group too?* — when the `kth` scan fails, reverse the remainder instead of returning. *Recursive version?* — natural, but O(n/k) stack; say why you chose iterative. *"Is this one pass?"* — each node is touched O(1) times; state that rather than hand-waving.

---

## Pattern: fast & slow pointers

**Recognition cues:** "middle", "cycle", "k-th from the end" — questions about *position* in a list of unknown length, one pass. **Complexity:** O(n) time, O(1) space.

### Middle of the Linked List (LC 876)

```python
def middle_node(head: ListNode) -> ListNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow                # even length: the SECOND middle
```

For even lengths this returns the second middle (what LC 876 wants). To get the **first** middle — what you want when *splitting* a list (LC 143, 234) — change the guard to `while fast.next and fast.next.next`. Know both cold; this off-by-one is the most common bug in composite problems.

### Linked List Cycle (LC 141)

```python
def has_cycle(head: ListNode | None) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:       # identity, not value
            return True
    return False
```

Why must they meet? Once both are in the cycle, `fast` gains exactly one position per step on `slow` — the gap shrinks to 0 and cannot be jumped over. O(n) time, O(1) space; the hash-set version is O(n) space — offer it as the obvious opener, then improve.

### Linked List Cycle II (LC 142) — where the cycle starts

Floyd's argument, sketchable on demand: let `a` = head→entry distance, `b` = entry→meeting-point distance (along the cycle), `L` = cycle length. Slow has walked `a + b` (it can't be lapped before meeting); fast has walked `a + b + kL`, and exactly twice as far: `2(a + b) = a + b + kL`, so **`a = kL − b = (k−1)L + (L − b)`**. `L − b` is the distance from the meeting point *forward* to the entry — so a pointer from the head and one from the meeting point, stepping together, meet at the entry.

```python
def detect_cycle(head: ListNode | None) -> ListNode | None:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            p = head
            while p is not slow:      # both advance 1 step: meet at entry
                p = p.next
                slow = slow.next
            return p
    return None
```

O(n) time, O(1) space. Follow-up: *remove the cycle* — walk from the entry until `.next` is the entry again; set it to `None`.

---

## Pattern: dummy-head splicing

**Recognition cues:** merge, remove, partition, rearrange — building an output list out of the input's nodes. Splice nodes; never copy unless asked. **Complexity:** everything below is O(n) time, O(1) extra space.

### Merge Two Sorted Lists (LC 21)

The merge step of mergesort; building block for LC 148 here and LC 23 (k-way merge, chapter 10).

```python
def merge_two_lists(l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
    dummy = tail = ListNode()
    while l1 and l2:
        if l1.val <= l2.val:           # <= keeps the merge stable
            tail.next, l1 = l1, l1.next
        else:
            tail.next, l2 = l2, l2.next
        tail = tail.next
    tail.next = l1 or l2               # splice the leftover run
    return dummy.next
```

### Remove Nth Node From End of List (LC 19) — one pass

Two pointers a gap of `n` apart: when the lead reaches the last node, the trailer sits just *before* the victim. Starting both from a dummy makes "delete the head" fall out for free.

```python
def remove_nth_from_end(head: ListNode, n: int) -> ListNode:
    dummy = ListNode(0, head)
    lead = trail = dummy
    for _ in range(n):
        lead = lead.next
    while lead.next:                   # stop when lead is AT the tail
        lead = lead.next
        trail = trail.next
    trail.next = trail.next.next       # unlink the n-th from the end
    return dummy.next
```

### Partition List (LC 86)

Stable partition around x: two output lists (two dummies), then join. The classic bug: forgetting `after_tail.next = None`, leaving a dangling pointer into the old order — often an accidental cycle.

```python
def partition(head: ListNode | None, x: int) -> ListNode | None:
    before = before_tail = ListNode()
    after = after_tail = ListNode()
    while head:
        if head.val < x:
            before_tail.next = head
            before_tail = head
        else:
            after_tail.next = head
            after_tail = head
        head = head.next
    after_tail.next = None             # cut the old tail — crucial
    before_tail.next = after.next
    return before.next
```

### Odd Even Linked List (LC 328)

Same two-list idea without dummies: chain odd- and even-indexed nodes in place, then append the even list. Save `even_head` before you start.

```python
def odd_even_list(head: ListNode | None) -> ListNode | None:
    if not head:
        return None
    odd, even = head, head.next
    even_head = even
    while even and even.next:
        odd.next = even.next
        odd = odd.next
        even.next = odd.next
        even = even.next
    odd.next = even_head
    return head
```

### Rotate List (LC 61)

Rotating right by k = close the list into a ring, cut at position `n − (k mod n)`. Counting the length first is the clean solution, not a compromise. The `k %= n` is the interview signal — k may vastly exceed n.

```python
def rotate_right(head: ListNode | None, k: int) -> ListNode | None:
    if not head or not head.next or k == 0:
        return head
    n, tail = 1, head
    while tail.next:
        n += 1
        tail = tail.next
    k %= n
    if k == 0:
        return head
    tail.next = head                   # ring
    new_tail = head
    for _ in range(n - k - 1):
        new_tail = new_tail.next
    new_head = new_tail.next
    new_tail.next = None               # cut
    return new_head
```

---

## Composing the moves

The mid-tier classics are not new algorithms — they are sequences of the moves above. Say the decomposition out loud before coding: it turns one scary problem into three easy ones and shows your pattern library is real.

### Reorder List (LC 143) — worked

Paraphrase: rearrange `L0→L1→…→Ln` into `L0→Ln→L1→Ln−1→…` in place.

Reasoning: brute force walks to the back for each front node — O(n²). A deque of nodes popped alternately from both ends works in O(n) space. The O(1)-space insight: the target order is exactly *first half interleaved with reversed second half* — three moves you already own: find middle (first-middle variant), reverse (LC 206), interleave.

```python
def reorder_list(head: ListNode) -> None:
    slow, fast = head, head            # 1. first middle: front half gets the extra
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next
    second = slow.next
    slow.next = None                   # split

    prev = None                        # 2. reverse the second half
    while second:
        nxt = second.next
        second.next = prev
        prev = second
        second = nxt

    first, second = head, prev         # 3. interleave; first is never shorter
    while second:
        t1, t2 = first.next, second.next
        first.next = second
        second.next = t1
        first, second = t1, t2
```

O(n) time, O(1) space. Trace `1→2→3→4`: split `1→2 / 3→4`, reverse to `4→3`, interleave to `1→4→2→3`.

Follow-ups: *why the first-middle variant?* — it guarantees `len(first) ≥ len(second)`, so `while second` is the only termination condition needed. *Why return `None`?* — in-place mutation, same contract as `list.sort()`; worth remarking on.

### Palindrome Linked List (LC 234) — O(1) space

Same skeleton: middle, reverse second half, compare — then, the senior move, **restore the list before returning**. Mention restoration even if waived: read-only queries that mutate their input are production landmines (and still not thread-safe even with restore — say that too).

```python
def is_palindrome(head: ListNode) -> bool:
    slow, fast = head, head
    while fast.next and fast.next.next:     # first middle
        slow = slow.next
        fast = fast.next.next

    prev, curr = None, slow.next             # reverse second half
    while curr:
        nxt = curr.next
        curr.next = prev
        prev = curr
        curr = nxt

    ok, p1, p2 = True, head, prev            # compare (second half is shorter/equal)
    while p2:
        if p1.val != p2.val:
            ok = False
            break
        p1, p2 = p1.next, p2.next

    curr, back = prev, None                  # restore: reverse again, re-attach
    while curr:
        nxt = curr.next
        curr.next = back
        back = curr
        curr = nxt
    slow.next = back
    return ok
```

O(n) time, O(1) space. The O(n)-space opener (`vals == vals[::-1]`) is fine — name its cost and offer the upgrade.

---

## Two-list pointer tricks

### Intersection of Two Linked Lists (LC 160)

Paraphrase: two lists may share a suffix; return the first shared node (by identity), else `None`.

The pointer-switching trick: walk `a` through list A then B, and `b` through B then A. Why it works: with unique prefixes `x`, `y` and shared suffix `c`, pointer `a` reaches the junction after `x + c + y` steps and `b` after `y + c + x` — equal, so they arrive together. If there's no intersection, both hit `None` simultaneously after `lenA + lenB` steps and the loop returns `None`. No lengths, no hash set.

```python
def get_intersection_node(headA: ListNode, headB: ListNode) -> ListNode | None:
    a, b = headA, headB
    while a is not b:
        a = a.next if a else headB     # switch only when you fall OFF the end
        b = b.next if b else headA
    return a
```

O(n + m) time, O(1) space. Gotchas: compare with `is`, and switch lists when the pointer is `None` — switching one node early loops forever on non-intersecting inputs.

### Add Two Numbers (LC 2) — and the MSB-first variant (LC 445)

Digits stored least-significant first is exactly schoolbook addition. Memorize the loop shape: **`while l1 or l2 or carry`** absorbs unequal lengths and the final carry with zero special cases.

```python
def add_two_numbers(l1: ListNode | None, l2: ListNode | None) -> ListNode:
    dummy = tail = ListNode()
    carry = 0
    while l1 or l2 or carry:
        s = carry
        if l1:
            s += l1.val
            l1 = l1.next
        if l2:
            s += l2.val
            l2 = l2.next
        carry, digit = divmod(s, 10)
        tail.next = ListNode(digit)
        tail = tail.next
    return dummy.next
```

LC 445 stores digits most-significant first; if reversing the inputs is disallowed, stacks recover the digits back-to-front and you build the result by *prepending*:

```python
def add_two_numbers_ii(l1: ListNode | None, l2: ListNode | None) -> ListNode:
    s1, s2 = [], []
    while l1:
        s1.append(l1.val)
        l1 = l1.next
    while l2:
        s2.append(l2.val)
        l2 = l2.next
    head, carry = None, 0
    while s1 or s2 or carry:
        s = carry + (s1.pop() if s1 else 0) + (s2.pop() if s2 else 0)
        carry, digit = divmod(s, 10)
        head = ListNode(digit, head)       # prepend — result emerges MSB-first
    return head
```

Both O(n + m) time; LC 2 uses O(1) extra space, LC 445 O(n + m) for the stacks. Don't lead with "convert to Python ints and add" — it sidesteps the exercise — but mentioning it shows fluency.

---

## Copy List with Random Pointer (LC 138) — worked

Paraphrase: nodes carry `next` plus a `random` pointer to an arbitrary node or `None`; produce a deep copy. (`Node` has fields `val`, `next`, `random`.)

Reasoning: the difficulty is that `random` may point *forward* to a node not yet cloned. Brute force re-walks the list per node to locate each random target's clone — O(n²). The fix: separate *allocation* from *wiring* — create all clones first, then set pointers via a lookup. The lookup is either a hash map (O(n) space) or, elegantly, the list itself, by interleaving each clone right after its original (O(1) extra space).

**Way 1 — hash map, two passes.** Seeding `{None: None}` removes every branch from the wiring pass:

```python
def copy_random_list(head: "Node | None") -> "Node | None":
    old_to_new = {None: None}
    curr = head
    while curr:                              # pass 1: allocate
        old_to_new[curr] = Node(curr.val)
        curr = curr.next
    curr = head
    while curr:                              # pass 2: wire
        old_to_new[curr].next = old_to_new[curr.next]
        old_to_new[curr].random = old_to_new[curr.random]
        curr = curr.next
    return old_to_new[head]
```

O(n) time, O(n) space. The keys are *nodes* — fine in Python; objects hash by identity by default.

**Way 2 — interleaved clones, O(1) extra space.** Weave `A→A′→B→B′→…`, set each clone's random via the invariant *clone(X) = X.next*, then unweave (which also restores the original — say so, interviewers check):

```python
def copy_random_list(head: "Node | None") -> "Node | None":
    if not head:
        return None
    curr = head                              # pass 1: interleave clones
    while curr:
        clone = Node(curr.val, curr.next)
        curr.next = clone
        curr = clone.next
    curr = head                              # pass 2: randoms via original.random.next
    while curr:
        if curr.random:
            curr.next.random = curr.random.next
        curr = curr.next.next
    curr, new_head = head, head.next         # pass 3: unweave, restore original
    while curr:
        clone = curr.next
        curr.next = clone.next
        clone.next = clone.next.next if clone.next else None
        curr = curr.next
    return new_head
```

O(n) time, O(1) extra space. Follow-ups: *which would you ship?* — the hash map: obviously correct and safe under concurrent readers; the interleaved version temporarily corrupts the shared list. *Why does `curr.random.next` work?* — during the woven phase, every node's clone is literally its `next`; that single invariant is the whole trick.

---

## Sort List (LC 148) — worked

Paraphrase: sort a singly linked list in O(n log n); follow-up asks for O(1) memory.

Reasoning: quicksort is a poor fit — decent pivot selection wants random access, so you're stuck with head-ish pivots and O(n²) on sorted/adversarial input. Merge sort is the natural match: splitting is fast/slow, merging is LC 21, access is purely sequential, and — unlike array mergesort — the merge needs no O(n) buffer because you splice nodes. Heapsort would need O(n) extra to hold nodes. Top-down merge sort it is.

```python
def sort_list(head: ListNode | None) -> ListNode | None:
    if not head or not head.next:
        return head
    slow, fast = head, head.next        # fast starts ahead: slow = end of 1st half
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    mid = slow.next
    slow.next = None                    # split — forget this and recurse forever
    left = sort_list(head)
    right = sort_list(mid)
    return merge_two_lists(left, right) # LC 21 above; <= keeps the sort stable
```

O(n log n) time; O(log n) recursion stack (no data buffer). `fast = head.next` is load-bearing: on a 2-node list it makes the split 1+1 instead of 0+2, which would never terminate.

Follow-ups: *true O(1) space?* — **bottom-up merge sort**: iteratively merge runs of width 1, 2, 4, … along the list; no recursion, O(1) auxiliary. It's fiddly sublist surgery — in 45 minutes, state it exists, sketch the loop, write only if pushed. *Stable?* — with `<=` in the merge, yes; relevant when sorting records by one key. *Why not `sorted()`?* — O(n) space and abandons the structure; a fine aside, not an answer.

---

## Flagship: LRU Cache (LC 146) — worked

**At Google:** LRU is a perennial favorite — it reads like a data-structures exercise but grades like design: pick the right composite structure, argue O(1) per operation, write clean mutation code, then survive follow-ups (thread safety, TTL, sharding). Chapter 17 covers the harder sibling, LFU (LC 460).

Paraphrase: fixed-capacity key→value cache; `get` and `put` in O(1) average time; when full, evict the least-recently-*used* entry (both `get` and `put` count as use).

Reasoning: O(1) lookup demands a hash map. Eviction needs a *recency order* updatable in O(1): move-to-front on use, evict from the back. Arrays can't move-to-front in O(1); a singly linked list can't unlink a middle node in O(1) (no `prev`). So: **hash map from key → node of a doubly-linked list**, ordered most→least recent, with sentinel head and tail so insertion/removal never branch on the ends. Nodes must store their *key* too — at eviction you hold the node (`tail.prev`) and need its key to delete the map entry.

```python
class LRUCache:
    class _Node:
        __slots__ = ("key", "val", "prev", "next")
        def __init__(self, key=0, val=0):
            self.key, self.val = key, val
            self.prev = self.next = None

    def __init__(self, capacity: int):
        self.cap = capacity
        self.map: dict[int, LRUCache._Node] = {}
        self.head = self._Node()          # sentinel: most-recent side
        self.tail = self._Node()          # sentinel: least-recent side
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_front(self, node) -> None:
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.map:
            return -1
        node = self.map[key]
        self._remove(node)                # refresh recency
        self._add_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.map:
            node = self.map[key]
            node.val = value
            self._remove(node)
            self._add_front(node)
            return
        if len(self.map) == self.cap:
            lru = self.tail.prev          # a real node: map is non-empty here
            self._remove(lru)
            del self.map[lru.key]         # THIS is why nodes store their key
        node = self._Node(key, value)
        self.map[key] = node
        self._add_front(node)
```

O(1) time per operation, O(capacity) space. The two private helpers are the whole trick: once `_remove` and `_add_front` are right (four pointer writes each), `get`/`put` are policy, not surgery.

**The `OrderedDict` shortcut.** The stdlib ships exactly this structure — `collections.OrderedDict` is a hash map threaded with a doubly-linked list:

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.od: OrderedDict[int, int] = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.od:
            return -1
        self.od.move_to_end(key)              # mark most-recent
        return self.od[key]

    def put(self, key: int, value: int) -> None:
        if key in self.od:
            self.od.move_to_end(key)
        self.od[key] = value
        if len(self.od) > self.cap:
            self.od.popitem(last=False)       # evict least-recent
```

How to play it: open with "in production I'd use `OrderedDict` — `move_to_end` plus `popitem(last=False)` is the whole cache — but shall I build the underlying structure by hand?" Nearly every interviewer says yes; the question exists to watch you write the doubly-linked list. You get credit for both. (Trivia: plain `dict` keeps insertion order in 3.7+, and `d.pop(key)` + reinsert fakes move-to-end — but `OrderedDict` states the intent.)

Follow-ups: *thread safety?* — one `threading.Lock` around both ops (both mutate); under contention, shard into N caches by `hash(key) % N`, memcached-style. *TTLs?* — store an expiry per node, treat expired entries as misses, evict lazily on touch. *LFU in O(1)?* — frequency buckets, each a doubly-linked list; chapter 17.

**Related, briefly:** Flatten a Multilevel Doubly Linked List (LC 430) is DFS with a stack — at a node with a `child`, push `node.next`, splice the child chain in, pop when a chain ends; O(n) time, O(depth) stack. It tests the same skill as everything above: not losing pointers mid-splice.

---

## Pitfalls & gotchas

Algorithmic:

- **Losing the rest of the list** — overwriting `curr.next` before saving it. The save-before-sever ritual exists for this.
- **Off-by-one at the middle** — know both fast/slow variants; *splitting* wants the first middle (`while fast.next and fast.next.next`).
- **Forgetting to cut** — `after_tail.next = None` (86), `slow.next = None` (143/148), `new_tail.next = None` (61). Dangling tails become accidental cycles that present as infinite loops.
- **Head-change blindness** — any delete/merge/reverse that can touch the head needs a sentinel (preferred) or an explicit branch.
- **Comparing values when the problem means nodes** — cycles (141/142) and intersection (160) are identity questions; duplicate values fool a value-based check.

Python-specific:

- `a is b` vs `a == b`: bare objects compare by identity either way, but the moment someone defines `__eq__` the semantics diverge — write `is` when you mean identity.
- Tuple assignment evaluates the entire right side first (`a.next, b = b, a.next` is safe), but a mis-ordered variant reads identically at a glance; prefer explicit temporaries under pressure.
- Nodes are hashable by identity out of the box — `dict`/`set` of nodes (138, the easy 141) just works.
- Recursive list algorithms hit CPython's ~1000-frame default limit near n = 10³, and LeetCode lists reach 10⁴–10⁵. Default to iterative; chapter 02 has the recursion-limit recipe.
- No pointer arithmetic exists to save you: "k-th from end" is either the two-pointer gap or an explicit length count — both O(n); pick one and say why.

## Interview tips

- **Narrate the decomposition.** "Find middle, reverse back half, interleave — three moves I know" is exactly what interviewers want to hear on 143/234; it proves the pattern library is real.
- **Draw before you code.** Two boxes, arrows, numbered rewires. Thirty seconds of drawing beats five minutes of debugging.
- **State space costs unprompted.** "The deque version is O(n) space; want O(1)?" pre-empts the follow-up and reads senior.
- **Test the degenerate trio** — empty, one node, two nodes — by tracing your actual code aloud before declaring done. Most linked-list bugs live there.
- **Flag mutation of shared structure** (234's restore, 138's temporary weave being unsafe under concurrent readers). One sentence of systems awareness lands disproportionately well at Google.

## Practice set

| Problem | Difficulty | What it teaches |
|---|---|---|
| Reverse Linked List (LC 206) | Easy | The three-pointer move everything else builds on |
| Merge Two Sorted Lists (LC 21) | Easy | Dummy-head splicing; the merge step of Sort List |
| Linked List Cycle (LC 141) | Easy | Floyd fast/slow; identity comparison |
| Middle of the Linked List (LC 876) | Easy | Fast/slow positioning; the two middle variants |
| Intersection of Two Linked Lists (LC 160) | Easy | Pointer switching; why path lengths equalize |
| Palindrome Linked List (LC 234) | Easy | Middle + reverse + compare in O(1) space; restoring input |
| Remove Nth Node From End (LC 19) | Medium | Gap-of-n pointers hung off a sentinel |
| Add Two Numbers (LC 2) | Medium | The `while l1 or l2 or carry` loop shape |
| Reorder List (LC 143) | Medium | Composing three known moves |
| Copy List with Random Pointer (LC 138) | Medium | Allocation/wiring split; hashmap vs interleaved clone |
| Reverse Linked List II (LC 92) | Medium | Head insertion inside a window |
| Sort List (LC 148) | Medium | Merge sort on lists; why quicksort loses here |
| LRU Cache (LC 146) | Medium | Dict + doubly-linked list with sentinels; the design classic |
| Reverse Nodes in k-Group (LC 25) | Hard | Group reversal with anchor bookkeeping |

---

[⬅ README](../README.md) · [Next: 08 — Stacks & Queues ➡](08-stacks-and-queues.md)
