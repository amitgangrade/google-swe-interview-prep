# 00. Study Plans & Diagnostic

This chapter turns the curriculum into a schedule. Do the Week-0 diagnostic first — it tells you which plan to run (12-week, 8-week, or 4-week) and where your weak spots are. Then follow the plan literally: the ordering is deliberate (each pattern builds on earlier ones), and the quotas are calibrated so Tier-1 and Tier-2 of the [master problem list](part-5-practice/24-problem-lists-and-practice-protocol.md) are complete before your interviews.

---

## Week 0: Diagnostic (one sitting, ~3 hours)

Set up interview conditions first: a plain text editor (VS Code with autocomplete/Copilot **disabled**, or a Google Doc), a visible timer, and no running of code until you declare a solution finished. Solve these six, in order, with the time caps shown:

| # | Problem | Cap | Tests |
|---|---|---|---|
| 1 | Two Sum (LC 1) | 15 min | Hash-map fluency, basic Python speed |
| 2 | Valid Parentheses (LC 20) | 15 min | Stack basics, edge-case instinct |
| 3 | Longest Substring Without Repeating Characters (LC 3) | 30 min | Sliding window derivation |
| 4 | Course Schedule (LC 207) | 30 min | Graph modeling + BFS/DFS/topo sort |
| 5 | Coin Change (LC 322) | 30 min | DP state derivation |
| 6 | Serialize and Deserialize Binary Tree (LC 297) | 40 min | Tree recursion, design sense, careful coding |

After each: run the real tests on LeetCode, record result and time. **Score:** solved-and-accepted within cap = 1 point; solved but over cap or after fixing failed submissions = 0.5; otherwise 0.

| Score | Reading | Plan |
|---|---|---|
| 5–6 | Rusty polish only | **8-week** (or 4-week if interview is booked) |
| 3–4.5 | Solid base, patchy patterns | **12-week**, can compress weeks 1–2 |
| 0–2.5 | Rebuild foundations | **12-week**, no compression — and that's fine; the plan works |

Also note *how* it felt: Did you talk out loud? Did you test before submitting? Those habits are scored in real interviews and are part of every practice session from here on.

> **If you haven't scheduled interviews yet:** do the diagnostic, pick the plan, and only tell recruiters dates you can defend. It is far better to interview 4 weeks later than to burn an attempt — a rejection usually means a ~6–12 month cooldown.

---

## The 12-week plan (default)

**Time budget:** ~2–2.5 h on weekdays, ~4–5 h each weekend day → 18–22 h/week. If you can't sustain that, run the same plan over 16–18 weeks by stretching each phase ~1.5×; do not thin the content instead.

**Weekly rhythm (every week):**
- Mon–Fri: the daily routine (below).
- Saturday: deep session — new chapter reading + its harder problems.
- Sunday: review day — spaced-repetition re-solves, error-log review, one **timed set** (2 unseen problems, 60 min, back to back).
- From week 4: one **coding mock** per week. From week 8: add one **design mock** per week. (How to run mocks: [Chapter 25](part-5-practice/25-mock-interviews-and-final-prep.md).)

### Phase 1 — Foundations (weeks 1–2)

| Week | Chapters | Problems |
|---|---|---|
| 1 | [01 Process](part-1-foundations/01-interview-process-and-strategy.md), [02 Python toolkit](part-1-foundations/02-python-interview-toolkit.md), [03 Complexity](part-1-foundations/03-complexity-analysis.md); start [04 Arrays/Hashing](part-2-coding/04-arrays-strings-hashing.md) | 10–12 (chapter sets 02–04) |
| 2 | Finish 04; [05 Two Pointers & Sliding Window](part-2-coding/05-two-pointers-and-sliding-window.md) | 14–16 |

Deliverables: your Python cheat-sheet handwritten once from memory (ch. 02); error log started; all templates from 04–05 typed out yourself.

### Phase 2 — Core patterns (weeks 3–6)

| Week | Chapters | Problems |
|---|---|---|
| 3 | [06 Binary Search](part-2-coding/06-binary-search.md), [07 Linked Lists](part-2-coding/07-linked-lists.md) | 15–18 |
| 4 | [08 Stacks & Queues](part-2-coding/08-stacks-and-queues.md), [09 Trees & BSTs](part-2-coding/09-trees-and-bsts.md) (first half) · **first mock** · **Gate A** | 15–18 |
| 5 | Finish 09; [10 Heaps](part-2-coding/10-heaps-and-priority-queues.md), [11 Backtracking](part-2-coding/11-backtracking.md) | 15–18 |
| 6 | [12 Tries](part-2-coding/12-tries.md), [13 Graphs](part-2-coding/13-graphs.md) (BFS/DFS/topo/union-find) | 15–18 |

**Gate A (end of week 4):** 3 out of 4 unseen mediums (arrays / pointers / linked lists / stacks) solved cleanly in ≤ 30 min. Failing the gate → repeat week-2/3 material before advancing; don't push on with a cracked foundation.

### Phase 3 — Hard patterns + design begins (weeks 7–9)

| Week | Chapters | Problems |
|---|---|---|
| 7 | Finish 13 (Dijkstra, MST); [14 Dynamic Programming](part-2-coding/14-dynamic-programming.md) (1D + knapsack) | 15–18 |
| 8 | Finish 14 (2D, strings, state machine); [15 Greedy & Intervals](part-2-coding/15-greedy-and-intervals.md) · start [18 Distributed Fundamentals](part-3-system-design/18-distributed-systems-fundamentals.md) on weekends · **design mocks begin** · **Gate B** | 12–15 |
| 9 | [16 Math & Bits](part-2-coding/16-math-and-bit-manipulation.md), [17 Advanced](part-2-coding/17-advanced-topics-and-design-problems.md); finish 18, read [19 Building Blocks](part-3-system-design/19-system-design-building-blocks.md) | 10–12 + BOE drills |

**Gate B (end of week 8):** unseen medium from *any* topic in ≤ 30 min, with complexity stated unprompted and hand-traced tests. 3 out of 4 attempts.

### Phase 4 — Design depth + behavioral (week 10)

- [20 Framework](part-3-system-design/20-design-interview-framework.md) — do every back-of-envelope drill in it.
- [21 Core case studies](part-3-system-design/21-case-studies-core.md) + [22 Advanced case studies](part-3-system-design/22-case-studies-advanced.md): for each, read → close the file → **re-derive the design out loud in 35 min** → reopen and diff against the chapter. Two designs per day is a good pace.
- [23 Behavioral](part-4-behavioral/23-googleyness-and-leadership.md): draft your 8–10 stories this week (2 evenings). Coding drops to maintenance: spaced-repetition re-solves only.
- **Gate C:** one full design mock scoring ≥ 3/4 on the Chapter-25 rubric.

### Phase 5 — Mocks & consolidation (weeks 11–12)

- Week 11: 2 coding mocks + 1 design mock + 1 behavioral mock. Daily mixed timed sets from Tier-1/Tier-2 re-solves and error log. Rehearse stories out loud (record yourself once — painful, effective).
- Week 12: taper. First half: error-log final pass, re-derive every template from memory (blank-page test, ~2 h), one last full mock day (**Gate D**: pass two consecutive mocks). Last 48 h: review only your error log, template sheet, and story bullets; verify logistics; no new hard problems; sleep. Full runbook: [Chapter 25](part-5-practice/25-mock-interviews-and-final-prep.md).

Total volume: ~150 problems solved once plus ~60–80 spaced re-solves — matching Tier 1 + Tier 2 of [Chapter 24](part-5-practice/24-problem-lists-and-practice-protocol.md).

---

## The 8-week plan

For diagnostic scores ≥ 5, or experienced interviewers refreshing. Same structure, compressed reading, same problem totals (you'll lean harder on the problem lists than the chapters):

| Week | Content |
|---|---|
| 1 | Ch. 01–04 + 05. ~18 problems |
| 2 | Ch. 06–08. ~18 problems |
| 3 | Ch. 09–11. ~18 problems · first mock · Gate A |
| 4 | Ch. 12–13. ~16 problems |
| 5 | Ch. 14–15. ~16 problems · Gate B standard applies |
| 6 | Ch. 16–17 (skim 17 to recognition level) + 18–19. ~10 problems + BOE drills · design mock 1 |
| 7 | Ch. 20–22 (all case studies, re-derive out loud) + 23 (stories). Coding = re-solves. Gate C |
| 8 | Mocks (2 coding, 1–2 design, 1 behavioral), error-log pass, taper per Chapter 25. Gate D |

Weekly hours: 22–25. If any gate fails, add a week rather than skipping — gates predict outcomes better than calendar time.

## The 4-week plan (interview already scheduled)

Triage mode. You will not cover everything; cover what moves the needle. Weight for L5: coding fluency you mostly have → **design and behavioral are where crash prep pays most**.

| Week | Content |
|---|---|
| 1 | Ch. 01, 02 (skim to cheat-sheet), 04–06, 09. Tier-1 problems only, ~18 |
| 2 | Ch. 10, 13, 14 (1D + LCS/edit-distance + knapsack only), 15. ~18 problems · 1 coding mock |
| 3 | Ch. 18–20 fully; case studies 21 (all) + 22 (chat, typeahead, Drive). 1 design mock + 1 coding mock. Ch. 23: write 6 stories minimum |
| 4 | Remaining case studies at read-only pace · 2 mocks (1 coding, 1 design) early in week · error-log review · taper last 3 days |

Skip entirely if needed: 12 (tries — know the data structure from ch. 17 references), 16–17 (recognition-level skim), advanced graph algorithms beyond Dijkstra. Never skip: sliding window, trees, graphs BFS/DFS/topo, DP basics, heaps, intervals — these carry most of the coding rounds.

---

## The daily routine (weekdays, ~2–2.5 h)

| Block | Time | What |
|---|---|---|
| Warm-up | 15 min | Spaced-repetition re-solves due today (from error log). Speed matters: aim to re-solve a known medium in ~12–15 min. |
| New material | 60–75 min | Current chapter's reading or its practice problems, interview conditions always: timer, bare editor, out loud. |
| Hard thing | 30 min | One problem a notch above comfort (the current chapter's hards), OR one BOE/design drill in Phases 3+. It's fine not to finish; struggle is the training stimulus. |
| Log & close | 10 min | Error log entries, schedule re-solves, tick the tracker. |

Two immovable habits: **speak out loud even alone** (whisper if you must — the skill being tested is narrated problem-solving, and it does not transfer from silent practice), and **no IDE assistance** (autocomplete off, no Copilot, no running until "done").

### Spaced repetition mechanics

When you fail or struggle with a problem on day D, schedule re-solves at **D+3, D+7, D+14** (calendar reminders or a simple text file). A re-solve means from a blank page, timed at ~60% of the original cap. If a re-solve fails, reset its cycle. Problems solved cleanly first try don't enter the cycle — re-solving what you already know is comfortable and useless, which is why most people do it.

### Error log (the highest-leverage 10 minutes)

Keep one markdown table. One row per problem attempted, same day, no exceptions:

```markdown
| Date | Problem | Pattern | Result | Root cause (one line) | Trigger cue I missed | Re-solve |
|------|---------|---------|--------|----------------------|---------------------|----------|
| 7/10 | LC 560 Subarray Sum Equals K | prefix sum + hashmap | ✗ 35m | tried sliding window; negatives break it | "contiguous subarray + negatives allowed" → prefix sums | 7/13 ✓ 7/17 ☐ 7/24 ☐ |
```

The "root cause" and "trigger cue" columns are the whole point: after ~30 rows, read the column top to bottom — your personal failure modes (off-by-one in binary search? forgetting visited-on-enqueue? missing the DP state?) will be obvious and fixable. This log is also your final-48-hours review material.

---

## Managing the human variables

- **Plateaus are normal around weeks 5–7** (mediums still take 35+ min). The fix is usually not "more problems" but *tighter review*: for one week, cut new problems by half and double re-solves and template drills. Fluency comes from consolidation, not volume.
- **If you're consistently missing the daily routine**, shrink it to 60 minutes rather than skipping days. Streak > intensity; a cold restart after a week off costs more than five short days.
- **Burnout check** every Sunday: if you dread starting, take one full day off — it repays itself. The plan has slack; your motivation doesn't.
- **Schedule anchoring:** book your interview dates around Gate B. Passing Gate B on time → confirm dates for ~4 weeks out. Failing it by a wide margin → move dates early (recruiters handle "I need 3 more weeks" routinely and it costs you nothing; a failed loop costs a year).
- Life happens: losing a week to work/family doesn't break the plan — resume where you were and shift dates. What breaks it is silently downgrading conditions (untimed, IDE-assisted, silent practice) to preserve the calendar.

---

*Everything here assumes honest conditions: timed, out loud, no assistance. Ten problems done that way beat thirty done comfortably.*

---
[⬅ README](README.md) · [Next: 01 — Interview Process & Strategy ➡](part-1-foundations/01-interview-process-and-strategy.md)
