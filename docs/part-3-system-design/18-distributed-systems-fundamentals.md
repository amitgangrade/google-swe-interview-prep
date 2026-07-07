# 18. Distributed Systems Fundamentals

The system design round is what decides your level at Google. Coding rounds establish that you can build; the design round establishes that you can *architect at scale, reason about trade-offs, and drive a technical conversation* — the L5 differentiators. This chapter is the vocabulary and trade-off fluency you'll deploy: storage engines, replication, sharding, transactions, consistency, consensus, and the failure patterns that dominate real distributed systems. The goal is **not** to lecture theory in the interview — it's to make choices and justify them fluently. You'll notice everything here is framed as "what to say and when," because that's how this knowledge earns points. [Chapter 19](19-system-design-building-blocks.md) turns these fundamentals into concrete components; [Chapter 20](20-design-interview-framework.md) is the method; [Chapters 21–22](21-case-studies-core.md) are worked cases.

---

## Networking & communication

You rarely design at the packet level, but the vocabulary comes up constantly.

- **TCP vs UDP:** TCP is reliable, ordered, connection-oriented (the default for almost everything); UDP is fire-and-forget, lower latency, used where occasional loss beats waiting for retransmission — video/voice, gaming, DNS queries, some metrics. Interview framing: "I'll use TCP for correctness; UDP only if this is latency-critical and can tolerate loss."
- **HTTP versions:** HTTP/1.1 (one request per connection at a time, head-of-line blocking), HTTP/2 (multiplexed streams over one connection, header compression), HTTP/3/QUIC (runs over UDP, eliminates TCP-level head-of-line blocking, faster connection setup). Know that HTTP/2 multiplexing matters for many small requests.
- **REST vs gRPC vs GraphQL:** REST (JSON over HTTP, ubiquitous, human-readable, cache-friendly); **gRPC** (binary protobuf over HTTP/2, strongly typed, streaming, low overhead — **At Google:** protobuf is the internal lingua franca, so gRPC is the default for service-to-service); GraphQL (client specifies exactly the fields it wants — good for varied frontend needs, at the cost of caching and query-complexity control). Say "gRPC internally for efficiency and typing, REST at the public edge for reach."
- **Connection patterns for server→client push:** long-polling (client re-requests, server holds until data — simple, works everywhere), **SSE** (server-sent events, one-way server→client stream over HTTP), **WebSocket** (full-duplex, stateful, for chat/collaboration/live updates). Decision: one-way updates → SSE; bidirectional/interactive → WebSocket; can't change infra → long-poll.
- **DNS:** maps names to IPs; TTLs control cache duration (low TTL = faster failover, more DNS load); GeoDNS and anycast route users to the nearest region (more in [Chapter 19](19-system-design-building-blocks.md)).

## Latency numbers everyone should know

Order-of-magnitude figures on modern hardware. Memorize the shape (each line is roughly 10–100× the previous); use them to justify decisions ("that's a disk seek per request — cache it").

| Operation | Rough latency |
|---|---|
| L1 cache reference | ~1 ns |
| Branch mispredict | ~5 ns |
| L2 cache reference | ~5 ns |
| Mutex lock/unlock | ~20 ns |
| Main memory reference | ~100 ns |
| Compress 1 KB (fast) | ~1 µs |
| Read 1 MB sequentially from memory | ~10 µs |
| SSD random read | ~100 µs |
| Round trip within same datacenter | ~500 µs |
| Read 1 MB sequentially from SSD | ~1 ms |
| Disk (HDD) seek | ~5–10 ms |
| Read 1 MB from disk | ~10–20 ms |
| Round trip across continents | ~50–150 ms |

**Powers of two/ten helper:** 2¹⁰ ≈ 10³ (KB/thousand), 2²⁰ ≈ 10⁶ (MB/million), 2³⁰ ≈ 10⁹ (GB/billion), 2⁴⁰ ≈ 10¹² (TB/trillion). A day is ~86,400 s ≈ **10⁵ seconds** — the single most useful number for QPS math.

**Mini-exercises:**
1. *A request that makes 3 sequential cross-continent round trips?* ~3 × 100 ms = 300 ms — unacceptable for interactive; batch or move data closer.
2. *Serving a 1 MB image from SSD vs a CDN edge 5 ms away?* SSD read ~1 ms but origin RTT could be 100 ms cross-continent; the CDN wins by cutting the network, not the disk.
3. *Random-reading 1000 rows from disk per request?* 1000 × 8 ms = 8 s — you must batch, index, or cache; this is why random disk I/O per item is a design smell.

## Storage engines

How a database physically stores and retrieves data shapes its performance profile.

- **B-tree** (used by most relational DBs — Postgres, MySQL/InnoDB): keeps data sorted in fixed-size pages, updates in place. Excellent for reads and range scans; writes may require random I/O and page splits. Predictable, mature.
- **LSM-tree** (log-structured merge — used by Cassandra, RocksDB, LevelDB, **At Google:** Bigtable's lineage): buffers writes in an in-memory **memtable**, flushes sorted **SSTables** to disk, and merges them via background **compaction**. Writes are fast (sequential appends); reads may check multiple SSTables (mitigated by Bloom filters); compaction consumes background I/O.
- **The amplification trade-off:** *write amplification* (LSM compaction rewrites data), *read amplification* (LSM may read several SSTables), *space amplification* (both keep some redundant data). LSM favors write-heavy workloads; B-tree favors read-heavy/range-scan workloads. Say which and why.
- **Write-ahead log (WAL):** before applying a change, append it to a durable log; on crash, replay the log to recover. The foundation of durability and of replication (followers replay the leader's log).
- **Indexes:** a secondary structure mapping column values to rows. Primary (clustered) vs secondary; composite (multi-column, order matters); covering (index contains all queried columns → no table lookup). Every index speeds reads but slows writes and costs space — **don't index everything**; index the columns you filter/sort on.
- **Bloom filters:** a probabilistic set membership test — "definitely not present" or "probably present," never a false negative. Tiny memory footprint; used to skip SSTable/disk lookups for absent keys. Great to name when asked "how do you avoid disk reads for keys that don't exist?"

## Replication

Keeping copies of data on multiple nodes — for durability, availability, and read scaling.

- **Leader–follower (primary–replica):** all writes go to the leader, which streams its change log to followers. **Synchronous** replication (wait for followers to ack) is durable but slow and stalls if a follower is down; **asynchronous** is fast but can lose recently-acknowledged writes on leader failure; **semi-synchronous** (ack from at least one follower) is the common compromise.
- **Failover hazards:** promoting a follower on leader death risks **split brain** (two nodes both think they're leader — needs fencing/consensus to prevent) and **lost writes** (async writes not yet replicated vanish). These are the failure modes to raise unprompted.
- **Replication lag anomalies** (with async): a user may not see their own just-written data. Fixes: **read-your-writes** (route a user's reads to the leader or a replica known to have their write for a while), **monotonic reads** (a user always reads from the same replica so time doesn't appear to go backward). Naming these consistency guarantees is a strong senior signal.
- **Multi-leader:** multiple nodes accept writes (e.g., one per region). Improves write latency and availability but introduces **write conflicts** requiring resolution — painful; use only when the latency/availability win is essential.
- **Leaderless / quorum (Dynamo-style):** clients write to and read from multiple replicas directly. With N replicas, requiring W acks on write and R responses on read, **R + W > N** guarantees a read overlaps the latest write (strong-ish consistency). Worked example: N=3, W=2, R=2 → any read sees at least one node with the newest value. Supporting machinery: **sloppy quorum + hinted handoff** (temporarily write to healthy substitute nodes during failures, hand off later), **read repair** (fix stale replicas discovered during reads), **Merkle-tree anti-entropy** (efficiently compare replicas to sync differences). This is the Dynamo/Cassandra vocabulary.

## Partitioning / sharding

Splitting data across nodes because it no longer fits (or the write load doesn't fit) on one.

- **Hash partitioning:** `shard = hash(key) % N`. Even distribution, but **range queries scatter** across all shards, and changing N reshuffles everything.
- **Range partitioning:** contiguous key ranges per shard. Great for range scans, but **hot spots** form if access skews to one range (e.g., recent timestamps all hitting the newest shard).
- **Consistent hashing:** map both keys and nodes onto a ring (hash space); a key belongs to the next node clockwise. Adding/removing a node reshuffles only ~1/N of keys instead of everything — the fix for hash partitioning's resharding pain. **Virtual nodes** (each physical node owns many ring positions) smooth out imbalance and make rebalancing gradual. Small worked example: with nodes at ring positions and a key hashing between them, only the keys in the affected arc move when a node joins.
- **Rebalancing:** moving data as nodes join/leave; do it gradually to avoid overwhelming the network.
- **Hot keys / celebrity problem:** one key (a viral post, a mega-follower) overwhelms its shard. Mitigations: **salting** (split the key into `key#1..key#k`), dedicated caches for hot keys, or replicating the hot key across shards. Always mention this for social/media systems.
- **Secondary indexes across shards:** **local** (each shard indexes its own data — writes are cheap, but queries must scatter-gather across all shards) vs **global** (index partitioned by the indexed term — queries hit one shard, but writes update a remote index). A real trade-off to state explicitly.

## Transactions

- **ACID:** **Atomicity** (all-or-nothing), **Consistency** (invariants preserved), **Isolation** (concurrent transactions don't corrupt each other), **Durability** (committed data survives crashes).
- **The anomaly zoo** (why isolation levels exist), each with a one-line example:
  - *Dirty read:* read another transaction's uncommitted write that later rolls back.
  - *Non-repeatable read:* the same row read twice returns different values (another txn committed between).
  - *Phantom:* a range query returns different rows on re-execution (another txn inserted/deleted matching rows).
  - *Lost update:* two txns read-modify-write the same value; one overwrites the other.
  - *Write skew:* two txns read an overlapping set, make disjoint writes that together violate an invariant (e.g., both doctors go off-call because each saw the other on-call).
- **Isolation levels** (weaker → stronger): Read Committed (no dirty reads), Snapshot/Repeatable Read (consistent snapshot, prevents non-repeatable reads; may allow write skew), Serializable (as if transactions ran one at a time — strongest, slowest).
- **MVCC (multi-version concurrency control):** keep multiple versions so readers see a consistent snapshot without blocking writers — how Postgres and many others implement snapshot isolation.
- **Concurrency control:** **2PL** (two-phase locking — acquire locks, then release; pessimistic) vs **optimistic** (assume no conflict, validate at commit, retry on conflict — better under low contention).
- **Distributed transactions:** **2PC (two-phase commit)** — a coordinator asks all participants to *prepare*, then *commit* if all agreed. Correct but **blocks if the coordinator fails** after prepare (participants hold locks indefinitely) — a serious flaw to name. **Sagas** — a sequence of local transactions with **compensating actions** to undo on failure; used for long-running cross-service workflows where 2PC is impractical (accept eventual consistency). **The pragmatic real-world pattern:** most systems avoid distributed transactions entirely, using **idempotency keys + retries + reconciliation** — make each operation safely retryable, retry on failure, and reconcile discrepancies asynchronously.

## Consistency models

A ladder from strongest to weakest, each with a concrete example:

- **Linearizability (strong):** every operation appears to take effect atomically at a single point between its call and return; once a write completes, all reads see it. Example: after you change your password, every server rejects the old one immediately. Expensive at scale.
- **Sequential consistency:** all nodes see operations in the *same order*, but not necessarily real-time. 
- **Causal consistency:** operations causally related are seen in order by everyone (you see a reply only after the message it replies to), but unrelated operations may be seen in different orders. Often the sweet spot.
- **Eventual consistency:** replicas converge *eventually* if writes stop; reads may be stale meanwhile. Example: a new profile photo appears on some devices before others. Cheapest, highest availability.

**CAP theorem — stated correctly:** during a **network partition**, you must choose between **Consistency** and **Availability** — you cannot have both while partitioned. It is *not* "pick 2 of 3": partitions are a fact of distributed life, not a choice. So systems are **CP** (refuse writes to stay consistent — e.g., a config store) or **AP** (accept writes, reconcile later — e.g., a shopping cart). **PACELC** extends it: *else* (when **not** partitioned), you still trade **Latency** vs **Consistency** — synchronous replication is consistent but slow. Say "CP or AP under partition; and even healthy, strong consistency costs latency." **Tunable consistency** (Cassandra's per-query R/W levels) lets you choose per operation.

## Consensus & coordination

- **What Raft/Paxos give you:** agreement on a single, replicated, ordered **log** across nodes despite failures — the foundation for leader election, replicated state machines, and distributed locks. You almost never implement these; you *use* systems built on them.
- **Raft in brief:** nodes have **terms** (logical time); a **leader** is elected by majority vote each term; the leader accepts writes, replicates log entries, and an entry is **committed** once a majority has it. If the leader dies, a new election starts. Understandable and widely implemented (etcd, Consul).
- **Where it lives:** **ZooKeeper / etcd** provide coordination (leader election, config, locks) as a service. **At Google:** **Chubby** is the internal lock/coordination service; **Spanner** runs Paxos groups per shard for globally-consistent replication.
- **Distributed locks done right — leases + fencing tokens:** a naive lock ("set a key, delete on release") breaks if the holder pauses (GC, network) past its lease and a second holder acquires it — now two clients think they hold the lock. The fix: the lock service issues a monotonically increasing **fencing token** with each grant; the protected resource **rejects** any operation carrying a token older than the highest it has seen. This defeats the stale-leaseholder bug and is superb interview material — walk through it when locking comes up.
- **Spanner + TrueTime:** Spanner achieves external (globally strong) consistency by bounding clock uncertainty with GPS/atomic clocks (**TrueTime** gives a time interval `[earliest, latest]`) and *waiting out* the uncertainty before committing. Name it when asked for globally strong, ordered transactions across regions — "that's the Spanner/TrueTime approach."

## Time in distributed systems

Clocks are unreliable coordinators. **Clock skew** is real; NTP synchronizes wall clocks only approximately. Ordering events by wall-clock timestamp lies (two servers' clocks disagree). **Logical clocks** fix ordering without physical time: **Lamport clocks** (a single counter — if A→B causally then Lamport(A) < Lamport(B), but not the converse) and **vector clocks** (per-node counters — can *detect* concurrency: two events are concurrent if neither's vector dominates the other). Use vector clocks when you must know whether two updates conflict (Dynamo-style conflict detection); Lamport when a total order suffices.

## Failure patterns & resilience

This is where senior signal concentrates — real distributed systems are mostly about handling failure gracefully.

- **Timeouts + retries:** every network call needs a timeout (never wait forever). Retry with **exponential backoff + jitter** (randomize delays so retries don't synchronize into a stampede). Use **retry budgets** (cap the fraction of traffic that is retries) and **only retry idempotent operations** — retrying a non-idempotent write can double-charge a customer.
- **Idempotency keys:** attach a unique key to each mutating request; the server deduplicates by key so retries are safe. The backbone of reliable payments, messaging, and any at-least-once pipeline.
- **Circuit breakers:** after N consecutive failures to a dependency, "open the circuit" — fail fast without calling it — then periodically test if it recovered. Prevents a slow dependency from exhausting your threads.
- **Bulkheads:** isolate resource pools (thread pools, connection pools) per dependency so one failing dependency can't sink the whole service.
- **Load shedding + graceful degradation:** under overload, drop low-priority work (shed load) and serve a reduced experience (stale cache, fewer features) rather than collapsing.
- **Backpressure:** signal upstream to slow down when you're overwhelmed. The cautionary tale: an **unbounded queue** in front of a slow consumer grows without limit, latency explodes, and memory exhausts — the "death spiral." Bound your queues and drop/shed when full.
- **Thundering herd / cache stampede:** when a hot cache entry expires, thousands of requests hit the database simultaneously. Fixes: **single-flight** (one request recomputes while others wait), **request coalescing**, **jittered TTLs** (so entries don't all expire together).
- **Hedged requests & tail latency:** **At Google:** *"The Tail at Scale"* is required reading. When a service fans out to many backends, the slowest backend determines the response time (tail amplification) — with 100 backends, even a rare p99 slowness almost always hits *some* backend. Mitigation: **hedged requests** (send a duplicate to a second replica if the first is slow, take the first to respond). Think in **p99, not averages**.
- **Health checks:** **liveness** (is the process alive? restart if not) vs **readiness** (is it ready to serve traffic? remove from the load balancer if not, without killing it). Confusing the two causes needless restarts or routing to unready nodes.
- **Chaos testing:** deliberately inject failures to verify resilience (Netflix's Chaos Monkey; **At Google:** DiRT — Disaster Recovery Testing).

## Caching theory

- **Patterns:** **cache-aside** (app checks cache, on miss reads DB and populates — most common), **read-through** (cache library fetches on miss), **write-through** (write to cache and DB together — consistent, slower writes), **write-behind** (write to cache, flush to DB async — fast, risk of loss). Each has a consistency implication; state it.
- **Eviction:** LRU (least recently used — default), LFU (least frequently used), TTL (time-based expiry). Often combined.
- **Invalidation** ("one of the two hard things"): TTL-only (simple, allows staleness), explicit delete on write (fresher, risk of races), versioned keys (write a new key, never mutate — avoids races). **The delete-then-set race, walked through:** thread A reads DB (old value), thread B writes DB + deletes cache, thread A writes the *old* value into cache → stale forever. Fixes: delete *after* the DB write, short TTL as a safety net, or versioned keys.
- **Layered caches:** client → CDN → edge → service (in-memory/Redis) → DB buffer pool. Each layer absorbs load from the next.
- **Negative caching:** cache "not found" results too, so repeated lookups for missing keys don't hammer the DB (with a short TTL).

## The Google-systems canon

Public knowledge that lands well in a Google interview. Lead with the **generic term**, name-drop the Google system naturally, never bluff depth beyond what's public.

| Google system | What it is | Generic equivalent |
|---|---|---|
| **GFS / Colossus** | Distributed file system for huge files | HDFS, cluster file systems |
| **MapReduce → Flume / Dataflow** | Batch/stream data processing | Hadoop, Spark, Beam |
| **Bigtable** | Wide-column store on an LSM/SSTable engine | Cassandra, HBase, DynamoDB |
| **Spanner** | Globally-consistent, TrueTime-backed SQL | CockroachDB, YugabyteDB |
| **Chubby** | Lock/coordination service (Paxos) | ZooKeeper, etcd |
| **Borg → Kubernetes** | Cluster/container orchestration | Kubernetes (its descendant) |
| **Dremel / BigQuery** | Columnar interactive analytics | ClickHouse, Snowflake |
| **Pub/Sub** | Managed messaging/streaming | Kafka, SQS/SNS |
| **Zanzibar** | Global authorization (relationship-based) | Custom ACL services |
| **Monarch** | Planet-scale monitoring/time-series | Prometheus, M3 |

Advice: "I'd use a wide-column store like Bigtable" beats "I'd use a database," and it signals you know Google's stack — but only claim what you can defend.

## Capacity planning worksheet

The math that turns "at scale" into concrete decisions. Always tie a number to a choice.

- **DAU → QPS:** `QPS ≈ DAU × actions_per_user_per_day ÷ 86,400`. Peak is typically **2–5× average** — design for peak.
- **Storage:** `rows × bytes_per_row × replication_factor × retention_period`. Add index and overhead margin.
- **Bandwidth:** `QPS × payload_size` (separately for read and write paths).
- **Rough per-node capacity** (all *rough*, tuning-dependent): a stateless service node ~1–10k RPS; Redis ~100k+ ops/s; a relational DB ~5–20k simple transactions/s; a Kafka partition ~tens of MB/s. Use these to compute node counts: `nodes ≈ peak_QPS ÷ per_node_capacity`.

**Three worked examples:**
1. *200M DAU, 10 reads + 2 writes each per day.* Reads: 200M × 10 ÷ 10⁵ = 20k QPS average, ~60–100k peak. Writes: 200M × 2 ÷ 10⁵ = 4k QPS avg, ~12–20k peak → a single primary DB can't take the write peak alone → shard or use a distributed store.
2. *Storage for 5 years of the above writes at 1 KB/write, ×3 replication.* 200M × 2/day × 365 × 5 × 1 KB × 3 ≈ 2.2 PB → object store + tiered storage, not one big table.
3. *Serving 20k read QPS at 50 KB average payload.* 20k × 50 KB = 1 GB/s egress → CDN offload is mandatory; origin can't serve that economically.

## Self-check questions

1. During a network partition, what does CAP force you to choose, and what does PACELC add when there's *no* partition?
2. Why does a naive distributed lock need fencing tokens, and how do they prevent the stale-holder bug?
3. In a quorum system with N=5, what (R, W) gives strong consistency while tolerating one node down for writes?
4. Why do LSM-trees favor write-heavy workloads over B-trees?
5. Walk through the delete-then-set cache race and one fix.
6. What's the difference between liveness and readiness checks, and what breaks if you confuse them?

**Answers.** (1) C vs A while partitioned; PACELC adds Latency-vs-Consistency in the healthy case. (2) A paused holder can exceed its lease while a second client acquires the lock; the monotonic fencing token lets the resource reject the stale holder's later writes. (3) R + W > N with W ≤ 4 to tolerate one down: e.g., W=3, R=3 (R+W=6>5). (4) Writes are sequential appends to a memtable/log rather than in-place random-I/O page updates. (5) Reader gets old value, a writer updates DB and busts cache, the reader then repopulates cache with the stale value; fix with delete-after-write + short TTL or versioned keys. (6) Liveness = "restart if dead"; readiness = "pull from LB if not ready"; confusing them causes needless restarts or routing to unready nodes.

## Pitfalls & gotchas

- **Misstating CAP** as "pick 2 of 3" — the single most common conceptual error; partitions aren't optional.
- **Claiming "exactly-once" delivery** as if it's easy — it's not; the honest formulation is at-least-once + idempotent consumers ([Chapter 19](19-system-design-building-blocks.md)).
- **Forgetting replication lag** — assuming a follower read sees the latest write.
- **Ignoring the coordinator-failure flaw of 2PC** when you propose distributed transactions.
- **Treating clocks as reliable** for ordering across machines.
- **Unbounded queues / no backpressure** — the classic overload death spiral.
- **Reaching for strong consistency everywhere** when eventual consistency is fine and far cheaper — or the reverse, hand-waving consistency where money/inventory demands it.

## Interview tips

1. **Deploy this knowledge as decisions, not lectures.** "I'll use async replication with read-your-writes routing" — one sentence, a choice, and its guarantee. Never recite the CAP theorem unprompted.
2. **Always pair a choice with its trade-off:** "eventual consistency here, because the product tolerates stale likes and we gain availability." The trade-off *is* the signal.
3. **Raise failure modes before you're asked** — split brain, replication lag, hot keys, cache stampede, tail latency. Proactively naming them is what separates L5 from L4.
4. **Use numbers to force decisions** — the capacity math should *drive* your architecture, not decorate it.
5. **Name Google systems naturally** where they fit, and be honest about the limits of your knowledge — bluffing depth is worse than saying "I know the shape, not the internals."
6. **Further reading that pays off:** *Designing Data-Intensive Applications* (Kleppmann) maps almost 1:1 to this chapter; the free **Google SRE book** (sre.google/books) for reliability vocabulary; *"The Tail at Scale"* for latency thinking.

---

[⬅ README](../README.md) · [Next: 19 — System Design Building Blocks ➡](19-system-design-building-blocks.md)