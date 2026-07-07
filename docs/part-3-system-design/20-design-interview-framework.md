# 20. The Design Interview Framework

Knowing the building blocks ([Chapters 18–19](18-distributed-systems-fundamentals.md)) is necessary but not sufficient. The design round is a *performance* — 45 minutes where you must drive a structured conversation, quantify with back-of-envelope math, make justified trade-offs, and go deep on demand. This chapter is the method: a minute-by-minute framework, the estimation drills that let numbers *drive* your decisions, the deep-dive technique, and a full worked transcript. The single most important idea: **at L5 you own the agenda.** A candidate who waits to be prompted at each step is demonstrating L4 behavior no matter how good their components are.

---

## What the design round measures at L5

Six things, and they map directly to what interviewers write down:

1. **Drive** — you propose the structure, manage the clock, and move the conversation without being pulled along.
2. **Structured decomposition** — requirements → estimates → high level → deep dives → wrap, cleanly.
3. **Quantitative instinct** — you compute QPS/storage/bandwidth and *use* the numbers to choose.
4. **Trade-off honesty** — every choice comes with its downside stated and a revisit trigger named.
5. **Depth on demand** — when the interviewer probes a component, you can go two levels deeper.
6. **Operational awareness** — failure modes, monitoring, rollout, cost — you think about running it, not just drawing it.

### The same question at three levels

"Design a URL shortener," answered at L4, L5, and L6 — the contrast is the most useful calibration you can have:

- **L4:** Gathers requirements when asked. Proposes a sensible single-region design: a service, a database mapping short→long, a cache. Codes the hash/encode logic well. Handles deep dives *when prompted*. Solid, correct, reactive.
- **L5:** Opens with "let me get the scale first" and computes write/read QPS and 5-year storage *unprompted*, then uses those numbers to drive: "at 100:1 read:write I'll cache aggressively and the DB choice is easy." Proactively raises the interesting decision (ID generation: counter vs hash vs key-generation-service) and picks one *with its trade-off*. Walks the failure modes ("if the cache cluster dies, here's the DB fallback and the stampede risk"). Discusses global latency and evolution. **Drives the whole conversation.**
- **L6:** Everything L5 does, plus the organizational and lifecycle concerns: multi-tenancy and quota, cost modeling ("at this QPS the CDN egress dominates spend"), a migration plan from an existing system, abuse prevention at scale, and how three teams would own the pieces.

The jump from L4 to L5 is *proactivity and quantification*, not more components. Internalize the L5 utterances — "let me size this first," "the interesting decision here is X," "the trade-off I'm accepting is Y," "if this component dies, then Z."

## The framework — mapped to 45 minutes

| Time | Stage | Goal | Exit criteria |
|---|---|---|---|
| 0–5 | Requirements | Agree scope; get the numbers | Top 2–3 features fixed; DAU, QPS, latency SLO, consistency needs written down |
| 5–10 | Estimates + API | Size the system; sketch the interface | Read/write QPS, storage, bandwidth computed; 3–5 endpoints |
| 10–20 | High-level design | Components + read path + write path | A diagram the interviewer agrees traces one user action end-to-end |
| 20–38 | Deep dives | 2–3 crux decisions with trade-offs | Each: options → decision → accepted downside → revisit trigger |
| 38–45 | Failure & scale wrap | Resilience, bottlenecks, evolution | Each component "killed"; SLIs named; 10× answer given |

### Stage 1 — Requirements (0–5 min)

Don't skip this to look fast — skipping it is the most common way to fail. Two parts:

**Functional (what it does):** list candidate features, then **agree with the interviewer on the top 2–3** and explicitly park the rest. *Sample script:* "For a chat system I'll focus on 1:1 and group messaging with delivery/read receipts, and treat search, calls, and stories as out of scope unless you'd like otherwise — agreed?"

**Non-functional (how it behaves) — always get numbers:**
- Scale: DAU/MAU, read and write QPS, data volume.
- Latency: p50 and p99 targets (interactive < ~200 ms).
- Availability: 99.9% vs 99.99% — *know the minutes*: 99.9% ≈ 43 min/month down, 99.99% ≈ 4.3 min/month.
- Consistency: per operation — does *this* action need strong consistency (money, inventory) or is eventual fine (likes, feed)?
- Durability, cost sensitivity, compliance (PII, data residency).

**Reusable question bank** (pick the relevant ones): How many users? Read or write heavy, and the ratio? Payload sizes? Latency target? Availability target? Which operations need strong consistency? How long is data retained? Global or single-region? Peak vs average traffic? Are there hot/celebrity entities? Any compliance constraints? Existing system to integrate/migrate? Budget sensitivity? Mobile clients (offline, push)?

### Stage 2 — Back-of-envelope estimation (5–10 min)

**The point is decision-driving math, not ritual.** Every number should connect to a design choice. Bad: "so that's 40k QPS" (then ignored). Good: "40k write QPS means a single Postgres primary won't keep up, so I'll partition by user ID." The toolkit:

- Seconds/day ≈ **10⁵** (86,400).
- QPS = DAU × actions/user/day ÷ 10⁵; **peak = 2–5× average**.
- Storage = items × size × replication × retention.
- Bandwidth = QPS × payload.
- Cache size = hot-fraction × dataset (often ~20% of keys serve ~80% of reads).
- Servers = peak QPS ÷ per-node capacity ([Chapter 18](18-distributed-systems-fundamentals.md) rough figures).

Round to one significant figure and sanity-check against known scales. Do the math *out loud* — the interviewer is watching your reasoning, not your arithmetic.

### Stage 3 — API sketch (part of 5–10 min)

Three to five endpoints with the request/response shape, idempotency, and the auth boundary. *Example (URL shortener):* `POST /urls {long_url, custom_alias?} → {short_url}` (idempotent via the long_url or a client key); `GET /{short_code} → 301 redirect`. Keep it brief — it clarifies the contract and surfaces pagination/auth needs.

### Stage 4 — High-level design (10–20 min)

Start from the standard skeleton **as vocabulary to customize**, never as a cargo-cult checklist:

```text
Client → CDN/Edge → Load Balancer → API Gateway → Services → Cache → Database
                                                      ↓
                                            Async queue → Workers → (stores, notifications)
```

Then **trace one user action end to end**, drawing the **read path and write path separately** with numbered arrows. *Narration ritual:* "A user posts a message: (1) client → gateway, (2) gateway authenticates and calls the chat service, (3) the service writes to the message store and (4) enqueues a fan-out job, (5) the fan-out worker looks up recipients' connection servers and pushes." Numbering forces completeness and lets the interviewer follow.

**The anti-buzzword rule:** don't introduce Kafka/Elasticsearch/Cassandra until a *requirement* demands it. "I'll add a queue *here* because fan-out must be async to keep the write path under 100 ms" — component justified by a number.

### Stage 5 — Data model (part of high-level)

Entities, keys, indexes, per-row size. **The partition-key choice IS the scaling decision** — call it out ("I'll partition messages by conversation_id so a conversation's history lives on one shard"). Justify the storage engine from access patterns ([Chapter 19](19-system-design-building-blocks.md)).

### Stage 6 — Deep dives (20–38 min)

The heart of the round. Choose the crux — either follow the interviewer's steer, or dive into **what breaks first at the stated scale**. For each deep dive, run the **decision pattern**:

1. Name **2–3 options**.
2. **Compare on the axes that matter *here*** (not a generic pros/cons dump — the axes relevant to *this* system's requirements).
3. **Choose one.**
4. **State the accepted downside.**
5. **Name the revisit trigger** ("I'd reconsider if writes grew 10×").

*Worked deep-dive dialogue (news feed fan-out):*
> **You:** The crux is feed generation. Three options: fan-out on write (push each post to followers' feeds), fan-out on read (pull followers' posts at read time), or hybrid.
> **You:** Fan-out on write makes reads O(1) — just read your precomputed feed — but a celebrity with 50M followers triggers 50M writes per post. Fan-out on read is cheap to write but expensive to read (gather + merge + rank across all followees on every feed load), and our read:write is 100:1, so we'd be paying the expensive operation constantly.
> **You:** I'll go **hybrid**: fan-out on write for normal users, and for accounts above a follower threshold (say 100k), fan-out on read — their posts are pulled and merged into followers' feeds at read time. Accepted downside: complexity, and a merge step for feeds that include celebrity posts. I'd revisit the threshold based on measured write amplification.
> **Interviewer:** How do you pick the threshold? **You:** Start with the follower distribution — set it where write cost per post exceeds the read cost it saves; tune from production metrics.

That five-step rhythm, repeated 2–3 times, *is* the deep-dive stage.

### Stage 7 — Failure & scale walk (38–45 min)

**Kill each component out loud:** "If the load balancer dies?" (redundant LBs, health checks). "The cache cluster?" (DB fallback + stampede protection via single-flight). "The DB primary?" (failover to a replica, brief write unavailability, possible lost async writes). "The queue?" (backpressure, DLQ, at-least-once redelivery). "A whole region?" (failover to another; RTO/RPO). For each: detection, blast radius, mitigation, data loss?

Then **the 10× question** ("what breaks if traffic grows 10×?"), the **single-point-of-failure sweep** ("the remaining SPOFs are X and Y; here's how I'd remove them"), and a one-line **evolution roadmap** (what you'd build next).

### Stage 8 — Wrap (last minute)

Name **3 SLIs for *this* system**, a rollout/testing note, and the **cost hotspot** ("CDN egress dominates spend at this scale"). Concise; it demonstrates operational maturity.

## Estimation drills (do all ten with the worked answers)

Practice these until the arithmetic is reflexive. Each ends with the *decision* the number drives.

1. **Tweet service, 200M DAU, 2 tweets + 100 reads each/day. Write QPS? 5-yr storage at 300 B/tweet?** Writes: 200M×2÷10⁵ = 4k avg, ~12k peak. Storage: 200M×2×365×5×300 B ≈ 219 TB (×3 replication ≈ 660 TB). → *Sharded store + object storage for media; single DB won't hold it.*
2. **Video upload: 500 hrs uploaded/min, transcoded to 5 renditions averaging 1 GB/hr total.** 500×60×24 = 720k hrs/day × 1 GB × (raw + 5 renditions ≈ 3× effective) ≈ 2+ PB/day. → *Object storage with tiering; transcode is a massive async fleet.*
3. **Chat, 1B users, 40 messages/user/day, avg 3 recipients (fan-out).** Sends: 1B×40÷10⁵ = 400k/s avg; fan-out writes ×3 ≈ 1.2M/s. → *Must partition by conversation; async fan-out.*
4. **Typeahead, 100M searches/day, 5 keystrokes each → a query per keystroke.** 100M×5÷10⁵ = 5k QPS avg, ~15–25k peak, each needing <100 ms. → *Precomputed prefix tables in memory; no DB per keystroke.*
5. **News feed, 300M DAU, 10 feed loads/day.** 300M×10÷10⁵ = 30k read QPS avg, ~100k peak. → *Precompute + cache feeds; CDN media.*
6. **Notifications, 500M users, 5 notifications/day.** 2.5B/day ÷ 10⁵ = 25k/s avg. → *Queue + worker fleet + provider adapters.*
7. **Log volume, 10k services × 100 req/s × 1 KB/log.** 1M logs/s × 1 KB = 1 GB/s ≈ 86 TB/day. → *Sample + tiered retention; can't store all raw forever.*
8. **Photo storage, 100M photos/day at 2 MB.** 200 TB/day × 3 replication = 600 TB/day. → *Object storage; erasure coding to cut the 3× cost.*
9. **50M concurrent WebSocket connections, ~100k per gateway node.** 50M ÷ 100k = 500 gateway nodes (+ headroom). → *Connection registry sized for 50M entries; plan for draining.*
10. **Cache sizing for a 1B-item catalog, 80/20 access, 1 KB/item.** Hot 20% = 200M items × 1 KB = 200 GB → *a Redis cluster of a handful of large nodes; doesn't fit one node.*

## Driving as a senior

- **Check-in cadence:** "I'm going to go deep on the fan-out strategy next — does that match what you want to see, or would you rather I cover storage first?" You lead, but you calibrate to the interviewer's interest.
- **Commit, don't hedge forever:** explore options, then *choose*. "I'll go with X" beats "we could do X or Y or Z" left dangling. You can always revisit.
- **Handle pushback by steel-manning:** if the interviewer questions a choice, restate their concern fairly, then either defend with reasoning or update — both are good; digging in irrationally is the only bad response.
- **Own the clock:** if you've spent 10 minutes on requirements, say "let me move to the high-level design to leave time for deep dives."
- **Whiteboard hygiene** (ask your recruiter which virtual tool): layer, don't erase; label arrows with verbs and numbers ("(3) write to store"); keep read and write paths visually distinct.

## Anti-patterns (ranked, each with its fix)

1. **Buzzword salad** — components with no justification. *Fix:* justify each against a requirement or a number.
2. **Skipping requirements** — jumping to boxes. *Fix:* always spend the first 5 minutes scoping and quantifying.
3. **No numbers** — qualitative hand-waving. *Fix:* compute QPS/storage and let them drive.
4. **Single-layer obsession** — over-engineering one part, ignoring the rest. *Fix:* cover the whole flow first, then deepen.
5. **Never committing** — endlessly listing options. *Fix:* choose, state the trade-off, move on.
6. **Ignoring steers** — not following the interviewer's hints about where to go. *Fix:* treat a probe as a signal of what they want to score.
7. **Silent drawing** — designing without narrating. *Fix:* think out loud continuously.
8. **Premature microservices** — distributing before it's warranted. *Fix:* start with a modular monolith unless scale/teams force splitting.
9. **Hand-waved consistency** — vague on what's strong vs eventual. *Fix:* state consistency per operation.
10. **No failure story** — a design that only works on the happy path. *Fix:* always do the failure walk.

## A full 45-minute walkthrough — Pastebin with expiry

An annotated transcript for a small-but-rich system (a text-paste service, read-heavy, pastes expire). Blockquote asides explain *why each move scores*.

> **[00:00] Interviewer:** Design Pastebin — users submit text, get a short URL, others read it. Pastes can expire.
>
> **[00:30] You:** Let me scope first. Functionally: create a paste (text + optional expiry + optional custom URL), and read a paste by URL. I'll treat editing, user accounts, and syntax highlighting as out of scope unless you want them. Sound right?
> **Interviewer:** Good, that's the core.
>
> *Aside: opened by taking control and agreeing scope — L5 drive from second one.*
>
> **[01:30] You:** Non-functional — a few numbers. How many pastes created per day, and read:write ratio?
> **Interviewer:** Assume 10M creates/day, read-heavy, say 100:1.
> **You:** So writes ≈ 10M ÷ 10⁵ = **100 QPS** average, maybe 300 peak. Reads ≈ 100× = **10k QPS** avg, ~30k peak. Pastes average, say, 10 KB. Storage per year: 10M × 365 × 10 KB ≈ **36 TB/year**, ×3 replication ≈ 110 TB. Latency: reads should be fast, p99 < 200 ms. Availability 99.9% is fine — a paste being briefly unavailable isn't catastrophic. Reads dominate massively, so **caching is the main lever** and the DB choice is easy.
>
> *Aside: numbers computed unprompted and immediately turned into "caching is the lever" — decision-driving math.*
>
> **[04:00] You:** API: `POST /pastes {content, expiry?, custom_alias?} → {url}` and `GET /{key} → content`. Create is idempotent if the client sends a request key.
>
> **[05:30] You:** High-level. Write path: client → LB → paste service → (1) generate a unique key, (2) store text in blob storage, metadata in a DB, (3) return the URL. Read path: client → CDN → LB → service → cache → (on miss) DB+blob. Let me draw it.
> ```text
> Write:  Client → LB → Paste Service → Key Gen
>                                     → Metadata DB (key, blob_ptr, expiry)
>                                     → Blob Store (paste text)
> Read:   Client → CDN → LB → Paste Service → Cache → Metadata DB → Blob Store
> ```
> **You:** I split text into blob storage and keep only metadata (key, pointer, expiry, created_at) in the DB — the text can be large, and this keeps the DB rows small and the hot path cacheable.
>
> *Aside: separated metadata from bytes with a stated reason — the recurring senior pattern.*
>
> **[08:00] Interviewer:** How do you generate the keys?
> **You:** Three options. (a) Hash the content and take the first N base62 chars — but collisions need handling and identical content collides. (b) A counter encoded in base62 — sequential, but leaks volume and needs a coordinated counter. (c) A **key-generation service** that pre-generates random unique keys into a pool and hands them out — no collision at request time, no coordination on the hot path. Given read-heavy simplicity, I'll go with **(c)**: a KGS pre-generates 7-char base62 keys (62⁷ ≈ 3.5 trillion — plenty), stored in an "available keys" table; the service claims one per create. Accepted downside: the KGS is a component to run and to make highly available; I'd give it a used/unused table and hand out keys in batches to each app server to avoid a per-request round trip.
>
> *Aside: three options, compared on the axes that matter (collision, coordination, volume-leak), a choice, the downside, and a mitigation. Textbook deep dive.*
>
> **[12:00] You:** Reads: 10k QPS, 100:1 read-heavy, pastes are immutable once created — ideal for caching. I'll cache key→content in Redis and also let the CDN cache popular pastes at the edge (immutable content, so caching is safe and invalidation is trivial — pastes don't change). Cache-aside: on miss, read DB+blob and populate. That takes almost all read load off the DB.
> **Interviewer:** What about expiry?
> **You:** Two mechanisms. Set a TTL on the cache entry matching the paste expiry. For storage, a lazy + active combo: on read, check `expiry < now` and treat as 404; and a background job periodically purges expired rows and blobs. Lazy alone would leak storage for never-read pastes, so the sweeper matters.
>
> *Aside: immutability recognized and exploited for caching; expiry handled with the lazy+active pattern and a reason for needing both.*
>
> **[16:00] You:** Data model: metadata table keyed by `key` (the short code) — a point-lookup by primary key, so any store works; I'll use a relational DB for simplicity, or a KV store like DynamoDB/Bigtable if I want effortless horizontal scale at these volumes. Partition by `key`. Blob store holds the text at a path derived from the key.
>
> **[19:00] Interviewer:** Suppose one paste goes viral — millions of reads.
> **You:** That's a hot-key problem. The CDN absorbs most of it (edge-cached, immutable). Behind the CDN, the Redis entry for that key is hot but Redis handles high QPS on a single key fine; if one Redis shard became a bottleneck I'd replicate the hot key across shards or add a local in-process cache on the app servers. The DB is shielded by both layers, so the origin barely notices.
>
> *Aside: named the hot-key problem and gave layered mitigation — proactive failure thinking.*
>
> **[24:00] You:** Failure walk. LB dies → redundant LBs + health checks. Redis cluster dies → reads fall through to DB+blob; risk is a stampede on a cold cache, so I'd use single-flight/request-coalescing on misses and jittered TTLs. DB primary dies → failover to a replica; brief write unavailability (creates fail, reads still served from cache/replicas). Blob store is the durability anchor — replicated/erasure-coded. KGS dies → app servers have pre-fetched key batches, so creates continue for a while; I'd make the KGS itself replicated.
>
> **[30:00] You:** 10× growth: reads to 100k QPS → add CDN capacity and Redis nodes, both scale horizontally; writes to 1k QPS → still modest, but I'd shard the metadata store by key. The remaining SPOF-ish concerns are the KGS and the DB primary, both addressed by replication.
>
> **[33:00] You:** SLIs: read availability (% of GETs succeeding), read latency p99, and create success rate. Rollout via canary. Cost hotspot at scale is CDN egress and blob storage, so I'd tier cold pastes to cheaper storage.
>
> **[35:00] Interviewer:** How would you add analytics — view counts per paste?
> **You:** I don't want a synchronous DB increment on every read (that reintroduces write load on the hot path and contends on a single row). I'd emit a view event to a queue, aggregate counts in a stream processor or batch job, and periodically write back approximate counts — eventually consistent, which is fine for view counts. For a real-time-ish number I could keep a sharded counter in Redis and flush periodically.
>
> *Aside: rejected the naive per-read increment with a reason, offered an async aggregation with the consistency trade-off stated — exactly the L5 move.*

The transcript shows the framework end to end: scope, numbers that drive decisions, separated read/write paths, a proper options→decision→trade-off deep dive on key generation, exploitation of immutability, a full failure walk, and graceful handling of a follow-up.

## Self-grading rubric

Score yourself (or a peer) on each dimension, 1–4. Consistent 3s with an occasional 4 is the senior hire zone; a 1–2 on any single dimension usually sinks the round. This rubric is reused by the mocks in [Chapter 25](../part-5-practice/25-mock-interviews-and-final-prep.md).

| Dimension | 1 (poor) | 2 (weak) | 3 (solid / hire) | 4 (strong) |
|---|---|---|---|---|
| **Requirements & scoping** | Dives in, no scoping | Lists features, no numbers | Agrees scope + gets key numbers | Scopes crisply, numbers tied to decisions |
| **Quantitative reasoning** | No math | Math, but unused | Correct BOE that informs choices | Numbers *drive* every major decision |
| **Architecture & data model** | Incoherent | Works but generic | Clean, justified components + keys | Elegant, access-pattern-driven, minimal |
| **Deep-dive depth & trade-offs** | Stays shallow | One option, no trade-off | Options→choice→trade-off on the crux | Multiple crisp deep dives, revisit triggers |
| **Failure & operations** | Happy path only | Mentions failure vaguely | Kills components, names SLIs | Thorough resilience + cost + evolution |
| **Drive & communication** | Passive, silent | Needs prompting | Drives, narrates, checks in | Owns the room, calibrates, commits |

## Ten prompts to self-run with this framework

Design a: (1) URL shortener, (2) rate limiter, (3) distributed key-value store, (4) news feed, (5) chat/messaging system, (6) typeahead/autocomplete, (7) Google Drive, (8) ride-matching proximity service, (9) distributed job scheduler, (10) ticket-booking/flash-sale system. Time yourself to 40 minutes, out loud, then grade against the rubric. Worked solutions are in [Chapters 21–22](21-case-studies-core.md).

## Pitfalls & gotchas

- **Spending too long on requirements** (>7 min) and running out of time for deep dives — box your stages.
- **Computing numbers then ignoring them** — the math must change what you build.
- **Drawing silently** — narrate every arrow.
- **Listing options without choosing** — commit and state the trade-off.
- **Only the happy path** — always do the failure walk.
- **Following a memorized diagram rigidly** — interviewers probe one level below any memorized layer; if you don't understand *why*, it collapses.

## Interview tips

1. **Rehearse the framework until it's muscle memory** — under stress you fall back on structure, so make the structure automatic.
2. **Say the L5 sentences** — "let me size this first," "the interesting decision is X," "the trade-off I accept is Y," "if this dies, then Z." They signal level directly.
3. **Practice out loud against a timer** — design skill is verbal; silent reading of case studies does not transfer.
4. **Let the interviewer steer** — a probe tells you what they want to score; go there.
5. **Leave the last 5–7 minutes for failure and wrap** — a design without a resilience story reads as incomplete regardless of how good the happy path is.

---

[⬅ README](../README.md) · [Next: 21 — Case Studies: Core ➡](21-case-studies-core.md)