# 25. Mock Interviews & Final Prep

This is the final chapter, and it covers the part most self-studiers skip: converting practiced knowledge into *interview performance* through mocks, then tapering into interview day without burning out. Solo problem-solving can't train the things that actually decide rounds — being interrupted, taking a hint gracefully, talking while coding, managing 45 minutes under a stranger's gaze. Mocks are the transfer layer. This chapter gives you the rubrics to run them, how to read your results, a day-by-day taper for the final two weeks, and an interview-day runbook. Then you're ready.

---

## Why mocks are non-negotiable

Everything you've drilled ([Chapters 04–24](../part-2-coding/04-arrays-strings-hashing.md)) is necessary but insufficient. The mock trains what solo practice can't:

- **Talking while coding** — narrating your reasoning without losing your place in the code.
- **Interruptions and hints** — staying composed when an interviewer redirects you mid-thought.
- **Clock pressure with a witness** — the anxiety of being watched is real and only desensitizes with exposure.
- **Reading the room** — picking up on an interviewer's steer toward a particular deep dive.

**Cadence** (from [Chapter 00](../00-study-plans.md)): one coding mock/week from week 4; add a design mock/week from week 8; ramp to 2–3/week in the final two weeks, including a behavioral mock. A candidate who has done ten mocks walks into the real thing having already felt the discomfort; a candidate who's done zero is experiencing it for the first time when it counts.

## Sourcing mocks

- **Peers/colleagues** with the rubrics below — the best ROI. Hand a friend this chapter; they don't need to be a Google engineer, just able to follow the interviewer script and grade against anchors.
- **Paid/community platforms** — interviewing.io (anonymous mocks with real engineers), Pramp/Exponent (free peer matching). One neutral line each: useful for anonymity and variety; quality varies with your match.
- **The self-mock protocol** (do this weekly regardless): record your screen + audio, set a 45-minute timer, pick an unseen Tier-2 problem, solve it *out loud as if an interviewer were present*, then grade yourself against the rubric within 24 hours. Watching yourself is uncomfortable and extraordinarily effective — you'll catch silent stretches, un-tested "done" declarations, and rambling you can't feel in the moment.

## Running a mock with a friend

Hand your friend this section.

**Interviewer script (coding):**
1. Pick a medium the candidate hasn't seen (from a list they don't have access to).
2. Read the problem once; answer clarifying questions but don't volunteer the approach.
3. **Let the candidate drive.** Stay mostly quiet. Note whether they clarify, state complexity, and get buy-in before coding.
4. If they're stuck for **more than ~7 minutes**, give **one** small hint — and note that a hint was needed.
5. At ~30 minutes, add a **follow-up twist** ("now the input is 100× larger," "now it streams") to test adaptation.
6. Take notes against the rubric throughout.
7. **10-minute debrief:** what went well, the single biggest improvement, and the rubric scores.

**Interviewer script (design):** pose one prompt from [Chapters 21–22](../part-3-system-design/21-case-studies-core.md); let the candidate run the framework; probe one component deeply ("how does that cache handle invalidation?"); at the end, "kill" a component and ask how the system responds. Grade against the design rubric.

## The rubrics

Score each dimension 1–4. **Consistent 3s with an occasional 4 is the senior hire zone.** A single **2 on correctness or communication usually loses the round** — those are the hard gates.

### Coding rubric (5 dimensions)

| Dimension | 1 | 2 | 3 (hire) | 4 (strong) |
|---|---|---|---|---|
| **Problem comprehension & clarification** | Starts coding blind | Asks one or two questions | Clarifies size/edges/output before starting | Surfaces every ambiguity + states assumptions crisply |
| **Approach & optimization path** | No viable approach | Brute force only | Derives optimal with justified complexity before coding | Multiple approaches weighed, optimal reached fast |
| **Code correctness & quality** | Doesn't work | Works with major bugs found by interviewer | Clean, correct, idiomatic; minor bugs self-caught | Flawless, production-quality naming/structure |
| **Testing & debugging** | Declares done, never tests | Tests only when prompted | Hand-traces normal + edge cases unprompted, fixes own bugs | Systematic testing, anticipates edge cases proactively |
| **Communication & collaboration** | Silent | Narrates sporadically, ignores hints | Thinks out loud, incorporates hints well | Continuous clear narration, collaborative, calibrates |

Anchor examples: a **4** on correctness = "derived the optimal approach with stated complexity before writing a line, produced clean idiomatic Python, and found and fixed their own off-by-one via a systematic trace." A **2** = "reached a working brute force, needed multiple hints to optimize, and the interviewer found the bug."

### Design rubric (6 dimensions — mirrors [Chapter 20](../part-3-system-design/20-design-interview-framework.md))

| Dimension | 1 | 2 | 3 (hire) | 4 (strong) |
|---|---|---|---|---|
| **Requirements & scoping** | Dives in, no scoping | Lists features, no numbers | Agrees scope + gets key numbers | Scopes crisply, numbers tied to decisions |
| **Quantitative reasoning** | No math | Math but unused | Correct BOE that informs choices | Numbers drive every major decision |
| **Architecture & data model** | Incoherent | Works but generic | Clean, justified components + keys | Elegant, access-pattern-driven |
| **Deep-dive depth & trade-offs** | Shallow | One option, no trade-off | Options→choice→trade-off on the crux | Multiple crisp deep dives + revisit triggers |
| **Failure & operations** | Happy path only | Vague failure mention | Kills components, names SLIs | Thorough resilience + cost + evolution |
| **Drive & communication** | Passive | Needs prompting | Drives, narrates, checks in | Owns the room, commits, calibrates |

### Behavioral rubric (5 dimensions)

| Dimension | 1 | 2 | 3 (hire) | 4 (strong) |
|---|---|---|---|---|
| **Specificity & role clarity** | Vague, all "we" | Some detail, unclear role | Concrete, clear "I" contribution | Vivid specifics, unmistakable ownership |
| **Scope & impact** | Trivial, no metrics | Modest, unquantified | Senior-scale, quantified impact | Cross-team impact, strong metrics |
| **Values alignment** | Red flags (blame, ego) | Neutral | Clear Googleyness signals | Exemplary collaboration/integrity |
| **Reflection & growth** | "Nothing to change" | Superficial reflection | Genuine "what I'd do differently" | Deep self-awareness, applied lessons |
| **Delivery & structure** | Rambling, no structure | Loose STAR | Clean STAR, ~2 min, invites follow-ups | Compelling, tight, handles follow-ups well |

## Reading your results

Track rubric scores across mocks. The rule: **the same dimension scoring < 3 twice in a row is a targeted-fix trigger.** The fix menu:

| Weak dimension | The targeted drill |
|---|---|
| Clarification | Before every practice problem, write down 3 clarifying questions first — build the reflex ([Chapter 01](../part-1-foundations/01-interview-process-and-strategy.md)) |
| Approach/optimization | Drill "brute force → bottleneck → optimize" out loud; re-read the relevant pattern chapter |
| Code correctness | Slow down; type more carefully; re-read [Chapter 02](../part-1-foundations/02-python-interview-toolkit.md) for idiom fluency |
| Testing | Make "hand-trace before declaring done" a hard rule in every rep — no exceptions |
| Communication | Do only self-mocks for a week; watch the recordings; narrate continuously |
| Design: quantitative | Drill the [Chapter 20](../part-3-system-design/20-design-interview-framework.md) BOE exercises until the math is reflexive |
| Design: deep dives | Re-derive case studies out loud, forcing options→decision→trade-off each time |
| Behavioral: reflection | Rewrite each story's "what I'd do differently" until it's specific and honest ([Chapter 23](../part-4-behavioral/23-googleyness-and-leadership.md)) |

Don't spread yourself across all dimensions — attack the one or two that repeatedly score low. That's where your marginal hour pays the most.

## The final two weeks

A taper — reduce volume, consolidate, arrive fresh. Cramming hard problems in the last days *lowers* performance.

**Days 14–8 (consolidation week):**
- One coding mock + one design mock + one behavioral mock, spread out.
- Daily: spaced-repetition re-solves + one timed mixed set (2 unseen mediums, back to back).
- Re-read your error log; re-solve anything still shaky.
- Finalize and rehearse your 8–10 behavioral stories out loud.

**Days 7–1 (taper):**

| Day | Focus |
|---|---|
| D-7 | Last full mock (coding). Light re-solves. |
| D-6 | Error-log pass — re-solve your top 5 recurring failures. |
| D-5 | One design mock. Re-derive 2 case studies out loud. |
| D-4 | Template blank-page test: rewrite every core template from memory (~2 h). |
| D-3 | **Last mock — must be ≥ 3 days before the real one** so you can act on feedback. Behavioral rehearsal. |
| D-2 | Light: review error log + cheat sheet + story bullets only. Verify logistics. |
| D-1 | Rest. One easy problem to stay warm. No new hard material. Sleep early. |

**The final 48 hours — hard rules:**
- Review **only** your error log, your [Chapter 02](../part-1-foundations/02-python-interview-toolkit.md) cheat sheet, and your story bullet points. **No new hard problems** — a failed hard problem the night before wrecks confidence for zero gain.
- **Verify logistics:** interview platform tested (camera, mic, screen-share), a backup device and internet (phone hotspot) ready, IDs/documents on hand, the schedule and time zones confirmed with your recruiter.
- **Notes policy:** ask your recruiter what's allowed; **assume nothing for coding rounds** unless told otherwise.
- **Sleep > cramming.** A rested brain solves mediums that a tired one fails. This is the highest-leverage thing you can do in the last 48 hours.

## Interview-day runbook

**Morning:**
- **Warm up** with one easy + one familiar medium — never a new hard problem. The goal is to get your brain into problem-solving mode, not to learn or to shake your confidence.
- Eat normally, hydrate, and set up your space **30 minutes early** — test the platform, close distractions, have water and scratch paper.

**During:**
- **Between rounds, reset (2 minutes):** stand up, drink water, take three slow breaths. **Rounds are scored independently** — a fresh start each time.
- **Write down each round's question** right after it ends — for your recruiter debrief and your own records.
- **If a round goes badly:** the packet is read **holistically** by the hiring committee — one weak round is survivable, and later strong rounds counterweight it. **Never carry a bad round into the next one.** Candidates routinely get offers after one rough interview; the fatal move is letting round 2 poison rounds 3–5.
- **Manage energy across 4–5 rounds** — it's a marathon. The breaks matter; use them.

**Behavioral mindset:** for the G&L round, remember it's evidence-gathering — give specific, quantified, "I"-owned stories with genuine reflection ([Chapter 23](../part-4-behavioral/23-googleyness-and-leadership.md)), and welcome the follow-ups.

## Afterwards

- **Recruiter debrief etiquette:** share your list of questions asked (helps them advocate for you), and ask about the timeline. Be gracious regardless of how it felt — your read on your own performance is often wrong.
- **Team matching** (if you pass the committee): it's **mutual** — you're interviewing the team too. Ask about on-call load, the team's roadmap, how decisions get made, growth opportunities. A good match matters as much as the offer.
- **Hiring committee timeline:** typically ~1–3 weeks from the loop to a decision; **silence is not bad news** — committees batch and deliberate. Let your recruiter drive the pace.
- **If rejected:** ask the recruiter for any signal they can share, and note the cooldown (**commonly ~6–12 months** — confirm the specifics). **At Google:** many current Googlers were hired on their second or third attempt — a "no" is a "not yet," not a verdict on your ability. Identify the weak area (usually design or a specific coding gap), target it, and come back.
- **If you get an offer:** compensation is typically **base + annual bonus + equity (RSUs, multi-year vesting)**; **verify current specifics with your recruiter**. Leveling discussions happen via the recruiter *before* the offer is finalized — that's the moment to make your case for L5 if there's any question. **A competing offer is your strongest negotiation lever.** Get everything in writing before you accept or decline anything.

## Pitfalls & gotchas

- **Skipping mocks** because solo practice feels productive — it doesn't train the interview-specific skills.
- **Cramming hard problems in the final days** — it lowers performance and confidence; taper instead.
- **No logistics check** — a broken camera or wrong time zone at the start of a loop is an avoidable disaster.
- **Carrying a bad round forward** — the single most common self-inflicted loss; each round is independent.
- **Under-sleeping to study** — the worst trade in the final 48 hours.
- **Treating the recruiter as adversarial** — they're your advocate; use them for logistics, leveling, and timeline.

## Interview tips

1. **Do the mocks** — they are the bridge from knowing to performing, and the single highest-leverage prep in the final month.
2. **Grade honestly against the rubrics** and attack your one or two persistent weak dimensions, not everything at once.
3. **Taper deliberately** — arriving rested and confident beats arriving crammed and frayed.
4. **Reset between rounds** — independence of rounds is your safety net; use it.
5. **Trust the process** — you followed a complete curriculum, hit the gates ([Chapter 00](../00-study-plans.md)), and did the reps. The gates are predictive. Focus on process, not outcome, and let the preparation carry you.

---

You've reached the end of the curriculum. If you've worked through the chapters, drilled the tiers under real conditions, kept your error log, rehearsed your stories, and done the mocks, you are prepared — not perfectly (no one is), but genuinely and thoroughly. The gates you passed are predictive of the real thing. Interviews have variance, and one loop is not a verdict on your worth as an engineer. Do the reps, taper, sleep, and walk in ready to think out loud with someone about interesting problems. That's all it is. Good luck.

---

[⬅ README](../README.md) · [Back to Study Plans ⬅](../00-study-plans.md)