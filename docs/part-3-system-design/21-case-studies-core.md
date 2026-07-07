# 21. Case Studies: Core

Six worked designs, each following the [Chapter 20](20-design-interview-framework.md) framework exactly: requirements (with numbers) → estimates → API → data model → high-level design → deep dives (options → decision → trade-off) → failure walk → follow-ups → variants. These are the foundational systems every candidate should be able to design cold. **Don't memorize the diagrams** — memorize the *reasoning*, because interviewers probe one level below any layer you present. The right way to use this chapter is the re-derivation drill in the closing section: read one, close the file, rebuild it out loud in 35 minutes, then diff.

---

## Design a URL shortener

### Requirements
**Functional (agreed scope):** create a short URL from a long one (with optional custom alias and expiry); redirect a short URL to its long URL. Out of scope: user accounts, editing. Analytics discussed as a follow-up.
**Non-functional:** read-heavy (redirects ≫ creates), low-latency redirects (p99 < ~100 ms), high availability (a dead redirect breaks links everywhere), eventual consistency is fine.

### Estimates
Assume 100M new URLs/day. Writes: 100M ÷ 10⁵ = **1k QPS** avg, ~3k peak. Read:write ~100:1 → **100k read QPS** avg, ~300k peak. Storage: 100M/day × 365 × 5 yr × ~500 B ≈ **90 TB** over 5 years (×replication). Key space: 7 base62 chars = 62⁷ ≈ **3.5 trillion** — ample. → *Reads dominate: caching + CDN are the main levers; the write path and storage are modest.*

### API
```text
POST /urls {long_url, custom_alias?, expiry?} → {short_url}
GET  /{short_code} → 301/302 redirect to long_url
```
Create is idempotent per (long_url, owner) or a client-supplied key.

### Data model
`url_mappings(short_code PK, long_url, created_at, expiry, owner)`. A point lookup by `short_code` — any store works; partition by `short_code`. Small rows, highly cacheable.

### High-level design
```text
Create:   Client → LB → URL Service → Key Generation Service → DB
Redirect: Client → CDN → LB → URL Service → Cache → DB  → 301 redirect
```
Write path: get a unique key from the KGS, store the mapping, return the short URL. Read path: look up the code in cache (Redis), fall through to the DB on miss, issue the redirect.

### Deep dives

**1. Key generation (the crux).** Options: (a) **hash the long URL** (MD5/SHA, take first 7 base62 chars) — but collisions require probing, and identical URLs collide (maybe desirable, maybe not); (b) **base62-encode an auto-increment counter** — no collisions, but sequential keys leak volume and the counter needs coordination; (c) **key-generation service (KGS)** — pre-generate random unique 7-char keys into an "available" table, hand them out in batches to app servers. **Decision: KGS.** It removes collision handling and per-request coordination from the hot path. *Trade-off:* another service to run and make highly available; mitigated by batch pre-allocation (each app server caches a range) and a used/unused table. *Revisit if* key exhaustion nears (it won't at 62⁷).

**2. Read path & caching.** Redirects are the 100k-QPS hot path over immutable-ish data. **Decision:** cache-aside in Redis (code→long_url) plus CDN edge caching for popular codes. **Negative caching** for nonexistent codes (short TTL) so bogus/expired lookups don't hit the DB repeatedly. *Trade-off:* stale entries after deletion/expiry — bounded by TTL. This offloads ~all read traffic from the DB.

**3. 301 vs 302 (redirect type).** **301 (permanent)** lets browsers/proxies cache the redirect — fewer hits to your service, but you *lose per-click analytics* (the browser skips you on repeat visits). **302 (temporary)** routes every click through you — enables analytics, costs traffic. **Decision:** 302 if analytics matter, 301 if raw redirect performance matters. Name the trade-off explicitly — it's a favorite probe.

### Failure & scale walk
Cache cluster dies → fall through to DB; guard against stampede with single-flight + jittered TTLs. DB primary dies → failover to replica; redirects still served from cache; creates briefly unavailable. KGS dies → app servers use pre-fetched key batches, so creates continue; replicate the KGS. Global latency → deploy read replicas/caches regionally or lean on the CDN. 10× reads → add CDN/Redis capacity (horizontal).

### Likely follow-ups
- *Analytics (click counts)?* Emit a click event to a queue; aggregate async (stream/batch); store approximate counts. Don't increment a DB row per click.
- *Custom aliases?* Check availability in the DB on create; reserve atomically to avoid races.
- *Expiry?* TTL on cache + lazy check on read + background purge of expired rows.
- *Prevent abuse (malicious URLs)?* Scan on create against a safe-browsing list; rate-limit creators.

### Variants
Adapts to: pastebin (add blob storage for content — [Chapter 20](20-design-interview-framework.md) transcript), any "generate a short opaque handle for a resource" service.

---

## Design a rate limiter (as a service)

### Requirements
**Functional:** given a request identity (user/IP/API key) and a rule, decide allow/deny; support per-second/minute/hour limits and multiple tiers. **Non-functional:** very low added latency (< ~5 ms), high availability, accurate *enough* (some slop acceptable), horizontally scalable to gateway traffic.

### Estimates
If the gateway handles 1M QPS, the limiter must make 1M decisions/s with sub-ms overhead → in-memory/edge enforcement; a per-request round trip to a central store must be cheap or avoided.

### API
```text
POST /check {key, rule_id} → {allowed: bool, retry_after?}
```
Usually embedded as a gateway middleware rather than a network call.

### Data model
Per (key, window): a counter or token-bucket state. Rules: `rule(id, limit, window, scope)`.

### High-level design
```text
Request → Gateway (rate-limit middleware) → [local bucket | central Redis+Lua] → allow/deny
Rules distributed from a config service to all gateway nodes.
```

### Deep dives

**1. Algorithm.** Options (from [Chapter 19](19-system-design-building-blocks.md)): fixed window (boundary-burst flaw), sliding log (accurate, memory-heavy), sliding window counter (good balance), **token bucket** (burst-tolerant, O(1) state). **Decision: token bucket** — allows controlled bursts, tiny state (tokens + last-refill timestamp), simple. *Trade-off:* permits short bursts up to bucket size — usually desirable; if strict smoothing is required, leaky bucket.

**2. Enforcement placement (the crux).** Options: (a) **in-process** per node — zero latency, but N nodes each allow the full limit, so global limit is N× too loose; (b) **central Redis + Lua** — one atomic counter, globally accurate, but a network hop per request; (c) **cell-local budgets** — divide the global limit across nodes/cells, each enforces its share locally. **Decision:** depends on accuracy needs — central Redis+Lua for hard global limits (atomic check-and-decrement in a Lua script avoids races), cell-local for latency-critical approximate limits. State the **accuracy vs latency** trade explicitly.

**3. Fail-open vs fail-closed.** If the limiter's backing store is unavailable, do you allow or deny? **Decision:** per endpoint — fail-**open** for non-critical endpoints (don't break the product over a limiter outage), fail-**closed** for sensitive ones (login, payments — better to deny than allow abuse). Deciding this per-endpoint rather than globally is the senior move.

### Failure & scale walk
Central Redis down → fail-open/closed per policy; degrade to local approximate limits. Hot tenant hammering one key → the key's shard is hot; shard by (tenant, resource) and cap per-tenant. Config service down → gateways use last-known rules (cache locally).

### Likely follow-ups
- *Distributed accuracy?* Central store with atomic ops, or cell-local budgets with periodic rebalancing.
- *Multi-tenant isolation?* Per-tenant buckets; prevent one tenant exhausting shared capacity.
- *Response semantics?* `429 Too Many Requests` + `Retry-After`.
- *Different limits per API tier?* Rule lookup by API key → tier → limit.

### Variants
Adapts to: quota systems, DDoS protection front-ends, per-user action throttling.

---

## Design a distributed key-value store (Dynamo-style)

### Requirements
**Functional:** `get(key)`, `put(key, value)` over a cluster; highly available, horizontally scalable. **Non-functional:** always-writable (AP under partition), tunable consistency, no single point of failure, low latency.

### Estimates
Design for, say, 10k+ nodes, petabytes, millions of ops/s — so no coordinator, data spread evenly, replicated for durability.

### API
```text
put(key, value, [context])   # context = version info for conflict resolution
get(key) → (value(s), context)
```

### Data model
Opaque bytes keyed by a string; each key replicated to N nodes.

### High-level design
```text
Client → any node (coordinator) → consistent-hash ring → N replica nodes
Gossip for membership; per-node LSM storage engine.
```
Any node can coordinate a request; it routes to the key's replicas on the ring.

### Deep dives

**1. Partitioning + replication.** **Consistent hashing with virtual nodes** ([Chapter 18](18-distributed-systems-fundamentals.md)) spreads keys evenly and moves only ~1/N keys on membership change. Each key replicates to the next **N** nodes clockwise. *Trade-off:* virtual nodes add metadata but fix load imbalance.

**2. Tunable consistency via quorums (the crux).** With N replicas, require **W** acks on write and **R** on read. **R + W > N** guarantees a read overlaps the latest write (strong-ish). **Decision:** default N=3, W=2, R=2 (balanced); expose per-operation tuning (W=1 for write-heavy/available, R=1 for fast reads). *Trade-off:* higher W/R = more consistency, more latency and less availability. Supporting machinery: **sloppy quorum + hinted handoff** (write to healthy substitutes during failures, hand off when the owner recovers) keeps writes available during partitions.

**3. Conflict resolution.** Concurrent writes to the same key create conflicts. Options: **last-writer-wins** (by timestamp — simple, silently drops data, needs synced clocks) vs **vector clocks** (detect concurrent versions, return both to the client to merge — the Dynamo shopping-cart story: never lose an "add to cart"). **Decision:** LWW for simple/idempotent data, vector-clock + client merge for data where losing writes is unacceptable. **Read repair** fixes stale replicas found during reads; **Merkle-tree anti-entropy** syncs replicas in the background.

### Failure & scale walk
Node dies → its keys are still on N−1 replicas; hinted handoff covers writes; gossip detects the failure and rebalances. Network partition → both sides stay writable (AP), reconcile via vector clocks/read repair on heal. Hot key → replicate/split it. **The contrast to state:** if the requirement were *strong* consistency, you'd switch to per-shard leader + Raft/Paxos replication (the Spanner-flavored answer) — losing some availability under partition. Knowing when to abandon the Dynamo model is senior-level.

### Likely follow-ups
- *Strong consistency instead?* Per-shard consensus (Raft), accept CP behavior.
- *Range queries?* Consistent hashing scatters them — add an ordered index layer or use range partitioning instead.
- *Durability of a single node?* LSM engine + WAL ([Chapter 18](18-distributed-systems-fundamentals.md)).

### Variants
Adapts to: Cassandra/DynamoDB clones, session stores, shopping carts, any AP KV need.

---

## Design a web crawler

### Requirements
**Functional:** given seed URLs, fetch pages, extract links, recurse; store page content for indexing. **Non-functional:** scale to billions of pages, **politeness** (don't hammer a host), freshness (recrawl), robustness (traps, huge pages, failures). **At Google:** explicitly scope — you're not rebuilding Googlebot in 45 minutes; say what you defer.

### Estimates
Target 1B pages/month → 1B ÷ (30×10⁵) ≈ **400 pages/s** avg, higher peak. At ~100 KB/page → 40 MB/s fetch bandwidth, ~2.6 TB/day raw content. → *Politeness + a distributed frontier are the design; storage goes to object storage.*

### API (internal)
Not user-facing; components communicate via queues.

### Data model
**URL frontier** (prioritized, politeness-aware queue), **seen-URL set** (dedup), **content store** (object storage), **metadata** (crawl time, status, content hash).

### High-level design
```text
Frontier → Fetcher pool → DNS cache → Parser → Link extractor → dedup → back to Frontier
                                          ↓
                                     Content store (blobs) + metadata DB
```

### Deep dives

**1. The frontier — priority + politeness (the crux).** Politeness = don't overload any single host. Design: **per-host queues** with an enforced crawl delay; a mapping from host → queue keeps a host's URLs together so one worker respects that host's rate. Priority (importance, freshness) orders which host-queue to pull next. Respect `robots.txt` (cached per host). *Trade-off:* per-host queues add bookkeeping but are the only way to be polite at scale. **Shard the frontier by host hash** so politeness stays local to a shard.

**2. Dedup.** Avoid re-crawling the same URL and near-duplicate content. **URL normalization** (canonicalize scheme/case/params) + a large **seen-set** (Bloom filter in front of a KV store to save memory — [Chapter 18](18-distributed-systems-fundamentals.md)). For content dedup, **simhash/minhash** to detect near-duplicates. *Trade-off:* Bloom filter false positives skip a few real URLs — acceptable at this scale.

**3. Traps & robustness.** Infinite calendars, session-ID loops, giant pages. Mitigations: max depth/pages per host, URL-length and content-size caps, cycle detection via the seen-set. **Freshness/recrawl:** schedule recrawls by change frequency (news often, static rarely) — adaptive.

### Failure & scale walk
Fetcher dies → its in-flight URLs return to the frontier (at-least-once). Frontier shard dies → replicate the queue state. A slow/malicious host → politeness delay + timeouts + circuit-break. 10× → add fetcher and frontier shards (horizontal).

### Likely follow-ups
- *Distributed politeness?* Host→shard mapping keeps each host on one shard.
- *Detect duplicate content across the web?* Content-hash/simhash index.
- *Prioritize important pages?* PageRank-like signals feed frontier priority (abstract it).

### Variants
Adapts to: focused/vertical crawlers, sitemap processors, monitoring bots.

---

## Design a notification system

### Requirements
**Functional:** send notifications across **channels** (push, SMS, email, in-app) via one API; support priorities, user preferences/opt-outs, templates, scheduling. **Non-functional:** high throughput, reliable delivery (at-least-once), don't spam users, per-channel provider failover.

### Estimates
500M users × 5 notifications/day = 2.5B/day ÷ 10⁵ = **25k/s** avg, higher peak (e.g., a broadcast). → *Queue-based pipeline with worker fleets and provider adapters.*

### API
```text
POST /notify {user_id, template_id, channel?, priority, data} → {notification_id}
```

### Data model
`notifications(id, user_id, channel, status, created_at)`, `user_prefs(user_id, channel opt-ins, quiet_hours)`, `templates(id, channel, body)`, `dedup_keys`.

### High-level design
```text
API → validate → preference/opt-out filter → dedup/collapse → per-channel queues
    → channel workers → provider adapters (with failover) → delivery/read tracking
```

### Deep dives

**1. Reliable, non-duplicate delivery (the crux).** Delivery is **at-least-once** (retries can duplicate). Ensure **idempotent sends** with a **dedup key** at the provider boundary: before sending, check/record the key so a retried job doesn't send twice. *Trade-off:* the dedup store adds a lookup per send — cheap insurance against double-notifying users. Retries use exponential backoff; terminal failures go to a **DLQ** for inspection.

**2. Priority & rate control.** Separate queues per priority (OTP/security = high, marketing = low) so a marketing blast can't delay a login code. Per-user rate limiting and **collapsing** (coalesce "3 people liked your post" into one) to avoid spamming — a first-class product concern, not an afterthought.

**3. Preferences & scheduling.** Enforce opt-outs and quiet hours *before* queueing. Support scheduled + **timezone-aware** sends (a "9am digest" fires at 9am local, so pre-compute per-timezone batches).

### Failure & scale walk
Provider (e.g., SMS gateway) down → failover to a secondary provider; queue absorbs the backlog. Worker fleet overwhelmed → autoscale on queue depth; shed/deprioritize low-priority. Dedup store down → fail-closed for critical (risk missing) vs fail-open (risk dupes) per policy.

### Likely follow-ups
- *Delivery/read receipts?* Provider callbacks update status; feed a tracking pipeline.
- *Don't spam?* Rate caps + collapsing + frequency rules per user.
- *Templating/localization?* Template service with per-locale variants.

### Variants
Adapts to: email marketing platforms, alerting systems, OTP delivery.

---

## Design a news feed

### Requirements
**Functional:** users follow others; a user's feed shows recent posts from followees, ranked; post creation with media; pagination. **Non-functional:** read-heavy, low feed-load latency (p99 < ~200 ms), eventual consistency acceptable, scale to hundreds of millions.

### Estimates
300M DAU × 10 feed loads/day = **30k read QPS** avg, ~100k peak. Posts: 300M × 0.5/day = 150M/day ÷ 10⁵ = **~1.5k write QPS**. Read:write ~50:1. → *Precompute + cache feeds; the write path fans out asynchronously.*

### API
```text
POST /posts {content, media?} → {post_id}
GET  /feed?cursor= → {posts[], next_cursor}
POST /follow {target_id}
```

### Data model
`posts(id, author_id, content, media_ptr, created_at)`, `follows(follower_id, followee_id)`, per-user **feed cache** (a capped list of post IDs in Redis), media in blob + CDN.

### High-level design
```text
Post:  Client → LB → Post Service → post store → fan-out queue → fan-out workers → followers' feed caches
Read:  Client → LB → Feed Service → per-user feed cache (IDs) → hydrate posts → rank → return
```

### Deep dives

**1. Fan-out on write vs read vs hybrid (the crux).** **Fan-out on write** (push each new post into every follower's feed cache): reads are O(1), but a celebrity with 50M followers = 50M writes per post. **Fan-out on read** (pull followees' posts at read time): cheap writes, but every feed load gathers+merges+ranks across all followees — and at 50:1 read-heavy, we'd pay that constantly. **Decision: hybrid** — fan-out on write for normal users; for accounts above a follower threshold (e.g., 100k), fan-out on read (their posts are merged in at read time). *Trade-off:* complexity + a merge step for feeds containing celebrity posts. *Revisit* the threshold from measured write amplification.

**2. Feed cache design.** Per-user list of recent post IDs (capped, e.g., 500) in Redis; on read, hydrate IDs → posts (from cache/store), then rank. Write path: post → store → enqueue fan-out → workers append the ID to followers' cached lists. *Trade-off:* storing IDs (not full posts) keeps the cache small and lets post edits/deletes propagate via the hydration step.

**3. Ranking, media, counters.** Ranking is a **pluggable service** (fetch features → score) — keep ML abstract ("a scorer ranks candidate posts; I won't design the model"). Media via **blob + CDN**. Counters (likes/views) at scale use **sharded/approximate counters** reconciled periodically — a synchronous per-event DB increment doesn't scale.

### Failure & scale walk
Fan-out workers backed up → feeds lag (eventually consistent — acceptable); autoscale on queue depth. Feed cache node dies → rebuild from the post store on demand (cold read is slower). Celebrity post storms → hybrid path shields the write fan-out. **Deletion & privacy propagation** (the often-missed follow-up): when a post is deleted or an account goes private, feeds already containing its IDs must reflect it — the hydration step re-checks visibility, so stale IDs resolve to "unavailable" rather than leaking content.

### Likely follow-ups
- *Consistency model?* Eventual — a new post appearing in feeds within seconds is fine; state this and the product justification.
- *Pagination?* **Cursor-based** (stable under new posts), not offset.
- *Ranking signals?* Recency, affinity, engagement — feed the scorer; don't over-design.

### Variants
Adapts to: Instagram/Twitter timelines, LinkedIn feed, activity streams. Combined with media serving ([Chapter 22](22-case-studies-advanced.md)) it's "design Instagram."

---

## How to practice these

**The re-derivation drill** is the whole point — reading a case study is nearly worthless; *rebuilding* it is where the learning lives:

1. Read one case study fully, including the reasoning behind each decision.
2. **Close the file.** Set a 35-minute timer.
3. Re-derive the design **out loud**, at a whiteboard or on paper, following the [Chapter 20](20-design-interview-framework.md) framework — requirements, numbers, high-level, deep dives, failure walk.
4. Reopen and diff: which numbers did you skip? Which deep dive did you hand-wave? Where did you list options but not decide?

**Warning: don't memorize the diagrams.** Interviewers deliberately probe one level below any layer you present ("you said 'cache' — what's the eviction policy and the invalidation race?"). A memorized architecture with no understanding beneath it collapses on the first probe. Memorize the *decisions and their trade-offs*; the diagram falls out of them.

## Pitfalls & gotchas

- **Reciting a memorized architecture** without being able to justify each piece — the fastest way to get probed into a corner.
- **Skipping the numbers** — every one of these designs is *driven* by its estimates (read:write ratio, fan-out cost, QPS).
- **Fan-out on write for a celebrity** without the hybrid escape — the classic feed mistake.
- **Synchronous counters/analytics** on the hot path (URL clicks, feed views) — always async-aggregate.
- **Ignoring deletion/privacy propagation** in the feed — a favorite follow-up.
- **No failure walk** — a happy-path-only design reads as incomplete at L5.

## Interview tips

1. **State the read:write ratio early** — it determines caching, fan-out, and DB strategy in every one of these.
2. **Name the crux and go deep there** — key generation (shortener), quorums (KV store), fan-out (feed), politeness (crawler), idempotent delivery (notifications).
3. **Always give the options→decision→trade-off** on the crux — that structure is what's graded.
4. **Exploit special properties** — immutability (shortener/pastebin caching), read-heaviness (feed precompute) — noticing them is senior signal.
5. **Do the failure walk and the deletion/privacy follow-up unprompted** — they distinguish a complete design.

---

[⬅ README](../README.md) · [Next: 22 — Case Studies: Advanced ➡](22-case-studies-advanced.md)