# Google Senior Software Engineer (L5) Interview Prep — Complete Curriculum

A self-contained preparation curriculum for Google's Senior Software Engineer interviews, written for an experienced **Python** developer. Everything you need is in this folder: the interview process, all coding patterns with Python templates and worked problems, distributed systems and system design, behavioral (Googleyness & Leadership) prep, curated problem lists, study plans, and mock-interview rubrics.

**How to start:** Read this README fully (15 min) → do the Week-0 diagnostic in [00-study-plans.md](00-study-plans.md) → follow your plan week by week.

---

## The curriculum at a glance

| Part | Chapters | What it gives you |
|---|---|---|
| **Foundations** | 01–03 | How Google's process and scoring actually work, your Python interview toolkit, complexity analysis |
| **Coding** | 04–17 | Every pattern Google tests: templates, worked problems, pitfalls, practice sets (all in Python) |
| **System design** | 18–22 | Distributed-systems fundamentals, building blocks, the interview framework, 13 worked case studies |
| **Behavioral** | 23 | Googleyness & Leadership: story building, question bank, senior-level signals |
| **Practice** | 24–25 | The master problem list (tiered), practice protocol, mock-interview rubrics, final-week runbook |

### Full file map

**Foundations** (`part-1-foundations/`)
- [01 — Interview Process & Strategy](part-1-foundations/01-interview-process-and-strategy.md): pipeline, L5 bar, scoring rubric, the 45-minute arc, communication protocol
- [02 — Python Interview Toolkit](part-1-foundations/02-python-interview-toolkit.md): stdlib weapons (heapq, bisect, collections, itertools, functools), gotchas, complexity of built-ins, idioms
- [03 — Complexity Analysis](part-1-foundations/03-complexity-analysis.md): Big-O in practice, recursion analysis, amortized analysis, input-size → target-complexity mapping

**Coding patterns** (`part-2-coding/`)
- [04 — Arrays, Strings & Hashing](part-2-coding/04-arrays-strings-hashing.md)
- [05 — Two Pointers & Sliding Window](part-2-coding/05-two-pointers-and-sliding-window.md)
- [06 — Binary Search](part-2-coding/06-binary-search.md)
- [07 — Linked Lists](part-2-coding/07-linked-lists.md)
- [08 — Stacks & Queues](part-2-coding/08-stacks-and-queues.md) (incl. monotonic stack)
- [09 — Trees & BSTs](part-2-coding/09-trees-and-bsts.md)
- [10 — Heaps & Priority Queues](part-2-coding/10-heaps-and-priority-queues.md)
- [11 — Backtracking](part-2-coding/11-backtracking.md)
- [12 — Tries](part-2-coding/12-tries.md)
- [13 — Graphs](part-2-coding/13-graphs.md) (BFS/DFS, topo sort, union-find, Dijkstra, MST)
- [14 — Dynamic Programming](part-2-coding/14-dynamic-programming.md)
- [15 — Greedy & Intervals](part-2-coding/15-greedy-and-intervals.md)
- [16 — Math & Bit Manipulation](part-2-coding/16-math-and-bit-manipulation.md)
- [17 — Advanced Topics & Design Problems](part-2-coding/17-advanced-topics-and-design-problems.md) (segment trees/BIT, string algorithms, LFU/LRU-style design questions, concurrency basics)

**System design** (`part-3-system-design/`)
- [18 — Distributed Systems Fundamentals](part-3-system-design/18-distributed-systems-fundamentals.md): storage engines, replication, sharding, transactions, consistency, consensus, failure patterns
- [19 — System Design Building Blocks](part-3-system-design/19-system-design-building-blocks.md): load balancers, databases in practice, caches/CDNs, queues & streams, blob storage, real-time delivery, observability, rate limiting, ID generation
- [20 — The Design Interview Framework](part-3-system-design/20-design-interview-framework.md): the 45-minute structure, back-of-envelope math drills, how an L5 answer differs from L4, a full worked transcript
- [21 — Case Studies: Core](part-3-system-design/21-case-studies-core.md): URL shortener, rate limiter, key-value store, web crawler, notification system, news feed
- [22 — Case Studies: Advanced](part-3-system-design/22-case-studies-advanced.md): chat/messenger, video platform, typeahead, Drive/Dropbox, proximity service, distributed scheduler, ticket booking

**Behavioral** (`part-4-behavioral/`)
- [23 — Googleyness & Leadership](part-4-behavioral/23-googleyness-and-leadership.md): what's assessed at L5, STAR+Reflection, story portfolio worksheet, ~50-question bank, red flags

**Practice** (`part-5-practice/`)
- [24 — Problem Lists & Practice Protocol](part-5-practice/24-problem-lists-and-practice-protocol.md): the tiered master list (~150 problems), spaced repetition, error log
- [25 — Mock Interviews & Final Prep](part-5-practice/25-mock-interviews-and-final-prep.md): interviewer rubrics, mock cadence, final-2-weeks taper, interview-day runbook

**Plans**: [00 — Study Plans](00-study-plans.md): Week-0 diagnostic, 12-week / 8-week / 4-week plans, daily routines, milestone gates

---

## What you're walking into (the 5-minute version)

The full detail is in [Chapter 01](part-1-foundations/01-interview-process-and-strategy.md); here is the shape of it:

1. **Recruiter screen** → **technical phone screen(s)**: 1–2 rounds, 45 min each, coding in a shared editor.
2. **Onsite loop (virtual or in person)**: typically 4–5 interviews for Senior — usually **2–3 coding**, **1–2 system design**, and **1 Googleyness & Leadership (behavioral)**. 45 minutes each.
3. Interviewers submit written feedback with scores → **Hiring Committee** reviews the whole packet → **team matching** → offer review → offer. Expect several weeks end to end.

Interviewers assess four attributes: **General Cognitive Ability** (problem solving), **Role-Related Knowledge** (coding / design depth), **Leadership**, and **Googleyness** (collaboration, integrity, comfort with ambiguity). Every round feeds all four — a coding round with poor communication loses GCA and Leadership points even if the code works.

**What "Senior" changes:** the coding bar is similar to L4 but you're expected to be *faster, more autonomous, and cleaner* — near-optimal solutions with minimal hints, rigorous testing unprompted. The real differentiator is **system design** (you must drive the conversation, quantify, and make justified trade-offs) and **leadership evidence** (influence beyond your own code). Weight your prep accordingly: coding gets you to the bar; design and behavioral get you the level.

> Process details (number of rounds, platform, AI-tool policy, in-person vs. virtual) vary by region and change over time — **always confirm specifics with your recruiter.** Nothing in these interviews requires or permits an IDE with autocomplete/execution unless explicitly stated: practice in a bare editor.

---

## How to use this material

The loop for every coding chapter:

1. **Read the chapter** (60–90 min). Type out every template yourself — don't copy-paste. You're building muscle memory.
2. **Solve the practice set** on LeetCode under interview conditions: bare editor or the site's editor with autocomplete off, **timer on** (Easy 15 min, Medium 25–30 min, Hard 40 min), talking out loud.
3. **After each problem**: whether you solved it or not, write one line in your error log (template in [Chapter 24](part-5-practice/24-problem-lists-and-practice-protocol.md)) — what pattern, what you missed, what the trigger cue was.
4. **Spaced repetition**: re-solve every failed problem after 3 days, 1 week, and 2 weeks. This is where retention actually comes from; do not skip it.

For system design chapters: read actively (redraw every diagram yourself), then practice by *speaking* designs out loud against a timer — design skill is verbal, not just conceptual.

### The 45-minute coding arc (memorize this)

| Minutes | What you're doing |
|---|---|
| 0–5 | Restate problem. Clarify: input size, value ranges, duplicates, sorted?, edge cases, expected output format. State assumptions. |
| 5–12 | Brute force out loud → identify bottleneck → propose optimal approach → state complexity → **get interviewer buy-in before coding**. |
| 12–32 | Write clean, real code. Narrate as you go. Production-quality names. |
| 32–40 | Test: hand-trace one normal case line by line, then 2 edge cases. Fix bugs yourself — finding your own bug is a *positive* signal. |
| 40–45 | Complexity recap, follow-up/extension discussion. |

### The 45-minute design arc

| Minutes | What you're doing |
|---|---|
| 0–5 | Functional requirements (agree on top 2–3), non-functional with numbers (DAU, QPS, latency, availability, consistency). Scope explicitly. |
| 5–10 | Back-of-envelope math that *drives decisions*; API sketch. |
| 10–20 | High-level architecture: components + read path + write path, narrated. |
| 20–38 | 2–3 deep dives on the crux (interviewer-guided) — alternatives, trade-offs, a decision each time. |
| 38–45 | Failure walk (kill each component), bottlenecks, evolution, monitoring. |

---

## The ten rules

1. **Never code before clarifying.** Restate the problem; ask about size, ranges, duplicates, sortedness, nulls/empties, memory limits.
2. **Think out loud, always.** Silence is indistinguishable from being stuck.
3. **Brute force first, out loud.** Then name the bottleneck and optimize it. Jumping straight to "the trick" that doesn't come is how mediums are failed.
4. **State complexity unprompted** — before you code (proposed) and after (actual).
5. **Write real code.** No hand-waving, no "and then I'd handle this somehow." Variable names like production code.
6. **Test before declaring done.** Hand-trace a normal case and two edge cases, line by line.
7. **Take hints gracefully and use them.** Fighting a hint is a red flag; incorporating one well is a hire signal.
8. **Practice like you'll play:** bare editor, timer, no execution, speaking out loud — from day one.
9. **Every miss goes in the error log** and gets re-solved at 3 days / 1 week / 2 weeks.
10. **In design: numbers drive decisions,** and every choice comes with its trade-off stated. Commit to choices; don't hedge forever.

---

## Progress tracker

Copy this into a note or print it. A chapter counts as done when the practice set is done, not when the reading is.

- [ ] 00 Study plan chosen · Week-0 diagnostic done
- [ ] 01 Process & strategy — [ ] 02 Python toolkit — [ ] 03 Complexity
- [ ] 04 Arrays/hashing — [ ] 05 Pointers/window — [ ] 06 Binary search
- [ ] 07 Linked lists — [ ] 08 Stacks/queues — [ ] 09 Trees/BSTs
- [ ] 10 Heaps — [ ] 11 Backtracking — [ ] 12 Tries
- [ ] 13 Graphs — [ ] 14 DP — [ ] 15 Greedy/intervals
- [ ] 16 Math/bits — [ ] 17 Advanced
- [ ] 18 Distributed fundamentals — [ ] 19 Building blocks — [ ] 20 Framework
- [ ] 21 Core case studies — [ ] 22 Advanced case studies
- [ ] 23 Behavioral: 8–10 stories written and rehearsed
- [ ] 24 Tier-1 problem list complete (75) — [ ] Tier-2 (50)
- [ ] 25 ≥ 4 coding mocks + ≥ 2 design mocks + 1 behavioral mock passed
- [ ] Final-week taper + interview-day runbook reviewed

**Milestone gates** (details in [00-study-plans.md](00-study-plans.md)):
- **Gate A** (~week 4 of 12): unseen medium (arrays/pointers/trees) solved cleanly in ≤ 30 min, 3 out of 4 attempts.
- **Gate B** (~week 8): unseen medium from *any* topic in ≤ 30 min with unprompted complexity + tests.
- **Gate C** (~week 10): full 45-min design mock scoring ≥ 3/4 on the rubric in Chapter 25.
- **Gate D** (week 12): two consecutive full mock days passed.

---

## Sources worth owning (optional, not required)

This curriculum is self-contained, but if you want to go deeper: *Designing Data-Intensive Applications* (Kleppmann) for Part 3, the free **Google SRE book** (sre.google/books) for reliability vocabulary, and LeetCode (problems referenced throughout by name/number) for drilling. Skip everything else — more sources is a common procrastination trap.

---

*Built July 2026. Interview processes evolve — verify logistics with your recruiter. Problems are referenced by LeetCode name/number for practice; solve them there.*

**Start now:** [00 — Study Plans & Diagnostic ➡](00-study-plans.md)
