# 19. System Design Building Blocks

If [Chapter 18](18-distributed-systems-fundamentals.md) is the theory, this chapter is the parts catalog: the concrete components you assemble in a design interview — load balancers, databases, caches, queues, blob stores, real-time delivery, observability, rate limiters, ID generators. For each, the pattern is the same: **what it is / when to reach for it / the trade-offs / what to say in the interview / the probes to expect.** The senior skill isn't listing components — it's choosing the *right* one for the stated requirements and defending the choice against alternatives. Resist the urge to sprinkle every buzzword; a design with three well-justified components beats one with ten name-dropped ones.

---

## Load balancing

**What it is:** distributes incoming requests across a pool of servers; the front door of almost every design.

- **L4 vs L7:** L4 (transport) balances by IP/port — fast, protocol-agnostic, can't inspect content. L7 (application) understands HTTP — can route by path/header/cookie, terminate TLS, do content-based routing — richer, slightly more overhead. Most web systems want L7 at the edge.
- **Algorithms:** round-robin (simple), weighted round-robin (uneven server capacities), least-connections (long-lived requests), latency-aware (route to fastest), consistent-hash (sticky-ish routing to the same backend for cache locality — [Chapter 18](18-distributed-systems-fundamentals.md)).
- **Health checks + outlier ejection:** the LB probes backends and removes unhealthy ones; ejects nodes showing high error rates even if "healthy."
- **Global traffic:** GeoDNS (resolve to the nearest region), anycast (same IP announced from many locations, routed to nearest), GSLB (global server load balancing across datacenters).
- **Service discovery:** how services find each other — DNS-based, a registry (Consul/etcd), or a sidecar/mesh.
- **Sticky sessions:** pinning a user to one backend (via cookie). **Avoid when possible** — it defeats even load distribution and complicates failover. When unavoidable (long-lived WebSocket connections), prefer a connection-aware routing layer over cookie stickiness.

**Probes:** "How does the LB know a backend is down?" (health checks + ejection) · "What happens to in-flight requests when a backend dies?" (retry to another; needs idempotency) · "How do you balance stateful WebSocket connections?" (connection registry + draining on deploy).

## API design & gateway

**What it is:** the contract between clients and your system.

- **REST resource design + verb semantics:** GET (safe, idempotent), PUT/DELETE (idempotent), POST (not idempotent). Idempotency matters for safe retries.
- **Idempotency keys:** for unsafe operations (POST a payment), the client sends a unique key; the server dedupes so a retry doesn't double-execute. Essential for any money/side-effect endpoint.
- **Pagination:** offset-based (`LIMIT/OFFSET` — simple, but deep offsets scan-and-discard and results shift as data changes) vs **cursor-based** (opaque pointer to the last item — stable under inserts, no deep-scan cost). **Cursor wins at scale** — state this; it's a common probe.
- **Filtering, versioning, error models:** version via URL (`/v2/`) or header; return structured errors with codes; include rate-limit headers (`X-RateLimit-Remaining`, `Retry-After`).
- **API gateway** (authn/z, quotas, routing, WAF, request shaping) vs **service mesh** (sidecar proxies handling east-west service-to-service traffic — mTLS, retries, observability). Gateway = north-south (client↔system); mesh = east-west (service↔service).
- **gRPC streaming modes:** unary, server-streaming, client-streaming, bidirectional — mention when low-latency or streaming is needed.
- **Webhooks:** for server→client-server callbacks; sign payloads (HMAC), retry with backoff, and make the receiver dedupe (delivery is at-least-once).

**Probes:** "How do clients safely retry a payment?" (idempotency key) · "Why cursor over offset pagination?" (stability + no deep scan).

## Authentication & authorization

**What it is:** who are you (authN) and what may you do (authZ).

- **Session cookies vs JWTs — the honest trade-off:** server-side **sessions** (a session ID cookie, state in a store) are simple and **revocable instantly** — fine for most designs. **JWTs** (signed, self-contained tokens) are stateless and scale well for service-to-service and short-lived tokens, but **can't be revoked before expiry** without extra machinery (a denylist, which reintroduces state). Don't cargo-cult JWTs; say "server sessions unless I need stateless cross-service auth."
- **Refresh tokens:** long-lived token to mint short-lived access tokens — limits the blast radius of a leaked access token.
- **OAuth2 / OIDC:** OAuth2 authorizes third-party access (authorization-code flow + **PKCE** for public clients); **OIDC** layers *authentication* (an ID token) on top. Two-sentence version is enough unless the problem is auth-centric.
- **API keys** (service identity), **mTLS** (mutual TLS between services — both sides present certs), **RBAC** (roles → permissions) vs **relationship-based** auth (**At Google:** Zanzibar — "user X can view doc Y because they're in group Z that owns folder W"). Name Zanzibar for fine-grained sharing (Drive, Docs).

**Probes:** "How do you revoke a compromised token?" (sessions: delete it; JWT: denylist until expiry) · "How do services authenticate to each other?" (mTLS / signed service tokens).

## Databases in practice — choose and defend

**The default:** start with a **relational database** (Postgres/MySQL, or Vitess/Spanner for scale) unless access patterns force otherwise. Relational gives you transactions, flexible queries, and mature ops "for free." Justify moving away by *specific* access patterns, not fashion.

**Decision inputs:** data shape (relational? document? key-value? graph?), query patterns (point lookups? range scans? aggregations? full-text?), scale (QPS, data size), consistency needs, and operational maturity.

| Type | Examples | Choose when |
|---|---|---|
| Relational | Postgres, MySQL, Vitess, Spanner | Default; transactions, joins, flexible queries |
| Key-value | Redis, Memcached, DynamoDB | Simple lookups by key, caching, sessions, extreme QPS |
| Wide-column | Bigtable, Cassandra, DynamoDB | Massive write throughput, known access patterns; **partition-key design is everything** — avoid hot partitions |
| Document | MongoDB, Firestore | Nested/varied schemas, developer velocity |
| NewSQL | Spanner, CockroachDB | Need SQL + transactions **and** horizontal/global scale |
| Search | Elasticsearch, OpenSearch | Full-text/relevance search; **inverted index** maps terms→docs; indexing is eventually consistent |
| Columnar/OLAP | BigQuery, ClickHouse, Redshift | Analytical scans over billions of rows (columnar reads only needed columns) |
| Time-series | Prometheus, InfluxDB | Metrics/monitoring, time-bucketed writes |
| Graph | Neo4j | Deep relationship traversals — **rarely justified**; say so |
| Vector / ANN | HNSW/IVF indexes, pgvector | Semantic search, recsys retrieval, embeddings |

**The inverted index in five sentences:** search engines don't scan documents; they precompute, for each term, the list of documents containing it (the "posting list"). A query intersects/unions posting lists and ranks by relevance (TF-IDF/BM25). Writes update the index asynchronously, so search results are eventually consistent. This is why Elasticsearch is a separate system fed by a pipeline, not your primary store. Name it when full-text search appears.

**The polyglot-persistence rule:** every additional datastore must *pay for itself* — it adds a sync pipeline (dual writes, CDC) and operational burden. Prefer one store with a search/cache layer over five specialized stores unless the requirements genuinely demand them.

**Probes:** "Why this database?" (map it to access patterns) · "How do you avoid hot partitions in Bigtable/Cassandra?" (partition-key design: high-cardinality, well-distributed keys; salt if needed) · "How does search stay consistent with the primary DB?" (async indexing pipeline, eventual consistency).

## Caching in practice

**What it is:** fast storage in front of a slower one; the highest-leverage performance lever.

- **Redis vs Memcached:** Redis has rich data structures (strings, hashes, sorted sets, lists), TTLs, pipelines, **Lua for atomic multi-step ops**, pub/sub, streams, and cluster mode (hash-slot sharding). Memcached is simpler, multithreaded, pure KV. Default to Redis for versatility.
- **Redis cluster** shards by hash slot; watch for **hot keys** overwhelming one shard (same celebrity problem — [Chapter 18](18-distributed-systems-fundamentals.md)).
- **What to cache:** hot objects (user profiles), expensive query results, computed aggregates (feed lists, counts). 
- **Distributed locks — the honest version:** `SET key val NX PX ttl` gives a simple lock, but for correctness under GC pauses you still want **fencing tokens** ([Chapter 18](18-distributed-systems-fundamentals.md)). **Redlock** (multi-node Redis locking) is *controversial* — Kleppmann's critique is well known; prefer single-writer designs or a real coordination service (etcd/ZooKeeper) when correctness matters. Say this honestly rather than presenting Redlock as settled.
- **CDN:** caches static (and cacheable dynamic) content at edge locations near users. **Pull** (CDN fetches from origin on first miss) vs **push** (you upload to the CDN). Invalidation via TTL or **versioned URLs** (`/img/v2/logo.png` — never mutate a URL's content, just publish a new URL); signed URLs for access control; edge compute for logic at the edge.

**Probes:** "Cache invalidation strategy?" (TTL + explicit bust, or versioned keys — walk the race, [Chapter 18](18-distributed-systems-fundamentals.md)) · "Hot key in the cache?" (local replicas, key splitting) · "Is Redlock safe?" (know the controversy).

## Async processing & messaging

**What it is:** decouple producers from consumers so slow/bursty work doesn't block the request path.

- **Queues vs streams:** **queues** (RabbitMQ, SQS) deliver a message to *one* consumer and typically remove it after ack — good for task distribution. **Streams / logs** (Kafka, **At Google:** Pub/Sub) are an append-only, retained, replayable log; **consumer groups** read independently at their own **offsets**; **partitions** provide parallelism; **retention** allows replay. Choose streams when you need multiple independent consumers, replay, or ordering-per-key.
- **Delivery guarantees:** at-most-once (may lose), at-least-once (may duplicate — the practical default), "exactly-once" (hard; Kafka transactions / Dataflow approximate it). **The interview-safe formulation: at-least-once delivery + idempotent consumers = effectively-once.** Never claim exactly-once is easy.
- **Ordering:** global ordering kills scalability; **per-key ordering** (same partition key → same partition) is the scalable compromise.
- **DLQs & poison pills:** messages that repeatedly fail go to a **dead-letter queue** for inspection instead of blocking the pipeline forever.
- **The dual-write problem → outbox pattern:** writing to the DB *and* publishing to a queue in two steps can leave them inconsistent if one fails. The **outbox pattern** writes the event to an outbox table in the *same DB transaction*, and a separate process (or **CDC** — change data capture) publishes it — guaranteeing the event iff the data was committed.
- **Fan-out topologies, delayed delivery, priority** (separate queues per priority), and **backpressure** (bounded queues + drop/shed when full — [Chapter 18](18-distributed-systems-fundamentals.md)).
- **Orchestration vs choreography:** central coordinator (Temporal, step functions) driving a workflow vs services reacting to each other's events. Orchestration is easier to reason about; choreography is more decoupled.

**Probes:** "How do you avoid double-processing?" (idempotent consumers + dedup keys) · "How do you guarantee the event fires iff the DB write commits?" (outbox/CDC) · "What if a message keeps failing?" (retry with backoff → DLQ).

## Batch & stream processing

- **MapReduce model:** map (transform records in parallel) → shuffle (group by key — the expensive network step) → reduce (aggregate per key). The shuffle is the bottleneck.
- **Where each fits:** Spark/Flink/Dataflow for large-scale batch and streaming; Flink/Dataflow shine at low-latency streaming.
- **Streaming vocabulary that comes up:** **windows** (tumbling = fixed non-overlapping, sliding = overlapping, session = activity-gap-bounded), **watermarks** (how the system handles late-arriving data), **checkpointing** (fault-tolerant state snapshots).
- **Lambda vs Kappa:** Lambda runs a batch layer *and* a speed layer (complex, two codebases); Kappa uses a single streaming layer for both (simpler, reprocess by replaying the log). 
- **Lake vs warehouse:** a **data lake** stores raw data cheaply (object storage); a **warehouse** (BigQuery) stores structured, query-optimized data.

**Probes:** "How do you handle late data in a streaming aggregation?" (watermarks + allowed lateness).

## Blob / object storage

**What it is:** storage for large immutable binaries — images, video, backups, documents.

- **The S3/GCS model:** immutable objects in buckets, accessed by key; **multipart/resumable upload** for large files; **presigned URLs** (time-limited, signed links so clients upload/download directly, bypassing your servers); lifecycle tiers (hot → cold → archive) for cost; versioning.
- **The default split:** **metadata in a database, bytes in object storage.** The DB row points to the object key; the file itself never touches your DB. This pattern recurs in Drive, video, chat-media.
- **Media pipeline:** upload → virus/content scan → **transcode** (generate a resolution/bitrate ladder) → thumbnails → publish to CDN. Adaptive bitrate (**HLS/DASH**) serves segments at qualities the client switches between based on bandwidth.
- **Replication vs erasure coding:** replication (store N full copies — simple, N× storage) vs erasure coding (split into k data + m parity chunks — survives m failures at ~1.5× storage instead of 3×; more CPU). Mention erasure coding for cost-sensitive durable storage.

**Probes:** "How do clients upload a 5 GB file?" (multipart + presigned URL direct to object store) · "Where does the file live vs its metadata?" (object store vs DB).

## Real-time delivery

**What it is:** pushing updates to connected clients (chat, live feeds, presence, notifications). This is the reusable pattern the chat and ride-sharing case studies build on.

- **WebSockets at scale:** a fleet of stateful **gateway servers** holds the connections; a **connection registry** (fast KV: user → gateway) lets other services find where a user is connected; **heartbeats** detect dead connections; **draining** on deploy migrates connections gracefully.
- **SSE** for one-way server→client streams (simpler than WebSocket when you don't need client→server over the same channel).
- **Pub/sub fan-out tiers:** a message routing layer subscribes gateways to the topics/users they hold and pushes matching events.
- **Presence:** heartbeat + TTL (online if a heartbeat arrived recently) + debounce (don't flap on brief disconnects).
- **Mobile push:** **FCM** (Android) / **APNs** (iOS) for pushing to backgrounded/offline apps; manage token lifecycle (tokens rotate/expire), and use collapse keys to coalesce redundant notifications.

**The reusable architecture** (chat, live scores, ride tracking all use it): **connection gateway fleet + connection registry + subscription/routing service.** Learn it once here.

**Probes:** "How does a message reach a user connected to a different server?" (registry lookup → route to their gateway) · "What happens to connections on deploy?" (drain + reconnect).

## Observability & operations

**What it is:** knowing what your system is doing in production — the SRE toolkit. **At Google:** SRE vocabulary lands *very* well.

- **Metrics:** **RED** (Rate, Errors, Duration — for services) and **USE** (Utilization, Saturation, Errors — for resources). Track **percentiles, not averages** — p50/p99/p999; averages hide tail latency, and under fan-out the tail dominates ([Chapter 18](18-distributed-systems-fundamentals.md)). Use histograms.
- **Logs:** structured (JSON), with sampling at high volume.
- **Distributed tracing:** propagate a trace/context ID across service hops to reconstruct a request's full path (Dapper → OpenTelemetry).
- **SLI / SLO / error budgets:** an **SLI** is a measured indicator (e.g., % of requests < 200 ms); an **SLO** is the target (99.9% of requests < 200 ms); the **error budget** is `1 − SLO` — the allowed unreliability, which you "spend" on releases/risk. Example SLO table:

| SLI | SLO | Error budget/30 days |
|---|---|---|
| Availability | 99.9% | ~43 min |
| Latency (p99 < 300 ms) | 99% of requests | ~7.2 h over budget |

- **Alert on symptoms, not causes** (alert on "users see errors," not "CPU is high").
- **Deployment safety:** **canary** (release to a small % first), **blue-green** (two environments, switch traffic), **feature flags** (decouple deploy from release), **rollback-first** culture.
- **Autoscaling:** scale on the right signal (QPS/queue depth, not just CPU); account for warm-up; avoid flapping (hysteresis).
- **Multi-region:** active-passive (failover) vs active-active (serve from all); define **RTO** (recovery time objective — how fast you recover) and **RPO** (recovery point objective — how much data you can lose); test failovers regularly.

**Probes:** "What's your SLO and how do you measure it?" · "Why p99 not average?" (tail amplification under fan-out) · "How do you deploy safely?" (canary + flags + fast rollback).

## Rate limiting & quotas

**What it is:** protecting your system (and enforcing fairness/monetization) by capping request rates. **At Google:** quota is a first-class production concept.

**Algorithms:**
- **Fixed window:** count per time window — simple, but allows a **2× burst at the window boundary** (all of window A's budget at its end + all of B's at its start).
- **Sliding log:** timestamp every request, count those in the trailing window — accurate but memory-heavy.
- **Sliding window counter:** weighted blend of current and previous window — good accuracy, low memory.
- **Token bucket (the default):** tokens refill at a fixed rate up to a capacity; each request spends one; allows controlled bursts up to the bucket size. **Leaky bucket** is the smoothing cousin (constant outflow).

```python
import time

class TokenBucket:
    def __init__(self, rate: float, capacity: float):
        self.rate = rate            # tokens per second
        self.capacity = capacity
        self.tokens = capacity
        self.last = time.monotonic()

    def allow(self, cost: float = 1.0) -> bool:
        now = time.monotonic()
        self.tokens = min(self.capacity, self.tokens + (now - self.last) * self.rate)
        self.last = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False                # rate limited → return 429 + Retry-After
```

- **Enforcement placement:** in-process (fast, per-node inaccurate under a fleet), at the **gateway** (central), or a **central Redis + Lua** store (accurate global limits, atomic via Lua, adds a network hop). **Cell-local budgets** approximate global limits without the central hop. Trade accuracy vs latency explicitly.
- **Responses:** `429 Too Many Requests` + `Retry-After`. **Tiers:** per-user, per-IP, per-API-key, global.

**Probes:** "Global rate limit across many servers?" (central Redis+Lua vs cell-local approximation) · "Which algorithm and why?" (token bucket for burst tolerance).

## Unique ID generation

**What it is:** generating unique identifiers at scale — needed everywhere (message IDs, object IDs).

**Requirements matrix:** uniqueness (always), ordering (sortable by time?), size (64-bit vs 128-bit), coordination (can nodes generate independently?).

- **UUIDv4** (random 128-bit): no coordination, but **random → poor database index locality** (inserts scatter across the B-tree).
- **UUIDv7 / ULID** (time-ordered): sortable by creation time, good index locality — prefer these when you need both uniqueness and rough ordering.
- **Snowflake** (Twitter): a 64-bit ID = `41-bit millisecond timestamp | 10-bit machine ID | 12-bit per-ms sequence`. Time-sortable, coordination-free (each machine has a unique ID), ~4096 IDs/ms/machine. Handle clock skew (wait or refuse to go backward). Worth being able to lay out the bits.
- **DB auto-increment / ticket servers:** a central sequence — simple, but a bottleneck/SPOF; mitigate with ranges handed out in batches.
- **Pre-generated key pools (KGS):** a service pre-generates unique keys (used in URL shorteners — [Chapter 21](21-case-studies-core.md)).
- **Content-addressed hashing:** the ID *is* the content hash (dedup for free — Drive/Git).

**Probes:** "Why not UUIDv4 for a primary key?" (index locality) · "How does Snowflake avoid coordination?" (machine ID in the bits) · "Clock goes backward?" (refuse/wait).

## Security & privacy checklist

Deploy these one-liners in any design to show maturity:

- **TLS everywhere** (in transit); **encryption at rest** with **KMS / envelope encryption** (data keys encrypted by a master key).
- **Secrets management** (Vault/KMS, never in code).
- **PII classification + minimization** — know what's sensitive, collect the minimum.
- **Deletion pipelines** — tombstone then async purge; **mentioning GDPR-style "right to be forgotten" deletion wins points**.
- **Audit logs** for sensitive access.
- **Abuse/fraud** — rate limits, anomaly detection, bot defense.

**Probes:** "How do you handle a user's deletion request?" (tombstone + async purge across stores + caches) · "How is data encrypted at rest?" (envelope encryption via KMS).

## Self-check questions

1. When would you choose cursor pagination over offset, and why?
2. Give the interview-safe formulation of "exactly-once" delivery.
3. What problem does the outbox pattern solve, and how?
4. Why is p99 latency more important than average under service fan-out?
5. Lay out the bit fields of a Snowflake ID and what each buys you.
6. Where can you enforce a *global* rate limit, and what's the trade-off?

**Answers.** (1) When data mutates or offsets get deep — cursors are stable and avoid scan-and-discard. (2) At-least-once delivery + idempotent consumers. (3) The dual-write inconsistency — it writes the event in the same DB transaction as the data, then publishes via a poller/CDC, so the event exists iff the data committed. (4) With many backends per request, the slowest backend sets the latency; even rare tail slowness almost always hits *some* backend. (5) 41-bit ms timestamp (time-sortable, ~69 yrs), 10-bit machine ID (coordination-free uniqueness across 1024 nodes), 12-bit sequence (4096 IDs/ms/node). (6) Central Redis+Lua (accurate, adds a hop) or cell-local budgets (approximate, no hop) — accuracy vs latency.

## Pitfalls & gotchas

- **Buzzword salad** — naming Kafka/Redis/Cassandra without justifying each against a requirement. The fastest way to look junior.
- **Reaching for JWTs / microservices / a new datastore reflexively** — each has real costs; default to the boring, justified choice.
- **Claiming exactly-once delivery** or ignoring at-least-once duplicates.
- **Offset pagination at scale**, or **UUIDv4 primary keys**, without noting the index/scan costs.
- **Forgetting the dual-write problem** when you write to a DB and a queue.
- **Averages instead of percentiles** for latency.
- **No security/privacy story** — at least mention TLS, encryption at rest, and deletion.

## Interview tips

1. **Introduce each component with its justification:** "I'll add a Redis cache here because the read:write ratio is 100:1 and these objects are hot." Never add a box without a reason.
2. **Compare against the alternative you rejected** — "cursor over offset pagination because results shift," "sessions over JWTs because I need instant revocation." The rejected option shows you considered it.
3. **Default to boring, proven components** and upgrade only when a requirement forces it — that judgment is senior signal.
4. **Weave in the SRE vocabulary** (SLOs, error budgets, canary, p99) — it resonates strongly at Google.
5. **Have the security/privacy one-liners ready** — TLS, encryption at rest, deletion pipelines — and drop them without derailing.
6. **Know each component one level deeper than you present it**, so you can answer the inevitable "how does that actually work?" probe.

---

[⬅ README](../README.md) · [Next: 20 — The Design Interview Framework ➡](20-design-interview-framework.md)