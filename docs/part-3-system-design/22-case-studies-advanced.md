# 22. Case Studies: Advanced

Seven L5-differentiating designs, each following the [Chapter 20](20-design-interview-framework.md) framework. These carry more architectural weight than the core six — real-time connection fleets, transcoding pipelines, geo-indexing, distributed coordination — and the deep dives are where senior candidates separate themselves. As before: **memorize the reasoning, not the diagrams.** Use the re-derivation drill from [Chapter 21](21-case-studies-core.md). Several of these reuse the connection-gateway pattern and the metadata-vs-blob split from [Chapter 19](19-system-design-building-blocks.md) — notice the shared machinery.

---

## Design a chat/messaging system (WhatsApp-scale)

### Requirements
**Functional (agreed scope):** 1:1 and group messaging; delivery and read receipts; online presence; offline delivery via push. Out of scope unless asked: calls, stories, search. **Non-functional:** low delivery latency (< ~500 ms), reliable ordered delivery within a conversation, huge concurrent connection count, offline support.

### Estimates
1B users, 40 messages/user/day → sends: 1B×40 ÷ 10⁵ = **400k/s** avg; with group fan-out (~3×) ~1.2M/s writes. Concurrent connections: perhaps 500M online → at 100k connections/gateway node = **~5,000 gateway nodes**. → *Connection fleet + registry + per-conversation ordering.*

### API
```text
WebSocket: send(conversation_id, content), receive(message)
REST: GET /conversations/{id}/messages?cursor=  (history)
```

### Data model
`messages(conversation_id, seq, sender_id, content, created_at)` — keyed by **(conversation_id, seq)** with a server-assigned per-conversation sequence number. `conversations(id, member_ids)`, `connection_registry(user_id → gateway)`, per-device `cursors(user_id, device_id, last_read_seq)`.

### High-level design
```text
Client ⇄ WebSocket Gateway fleet ⇄ Chat Service ⇄ Message store
                    ↑                     ↓
            Connection registry     Connection registry lookup (recipient's gateway)
                                          ↓ (recipient offline)
                                    Push service (FCM/APNs)
```

### Deep dives

**1. Send path & ordering.** A message goes sender → their gateway → chat service, which **assigns a per-conversation sequence number** and persists it, then looks up each recipient in the **connection registry** and pushes to their gateway (or, if offline, stores and triggers a push notification). **Per-conversation ordering suffices** — global ordering across all conversations is unnecessary and would be a scalability disaster; say this. *Trade-off:* the sequence assignment is a per-conversation serialization point, but conversations are independent so it shards cleanly.

**2. Group fan-out (the crux).** Options: **write-time fan-out** to each member's inbox (good for small groups — reads are cheap) vs **single conversation partition + read-time pull** (good for large groups — one write, members pull). **Decision: hybrid** by group size — small groups fan out to member inboxes; large groups keep one conversation log that members read from. *Trade-off:* two code paths; the threshold is tuned from group-size distribution. (Same hybrid logic as the news-feed celebrity problem — [Chapter 21](21-case-studies-core.md).)

**3. Presence at scale.** Heartbeats from clients; a user is "online" if a heartbeat arrived within a TTL. Presence changes fan out to *interested* subscribers (people viewing that user's chat), not everyone. **Debounce** flapping (brief disconnects shouldn't broadcast offline→online churn). *Trade-off:* presence is best-effort and eventually consistent — acceptable.

### Failure & scale walk
Gateway node dies → its connections drop; clients reconnect (to another node) and re-register; **draining** on planned deploys migrates gracefully. Registry lookup fails → queue the message, retry; never lose it (persisted first). Recipient offline → stored + push. Multi-device: per-device cursors track each device's read position in the conversation log so all devices sync.

### Likely follow-ups
- *End-to-end encryption?* Signal-protocol-style E2EE — the **server still sees metadata** (who talks to whom, when), and media is exchanged as encrypted blobs. Be honest about the boundary; don't claim to design the crypto in 45 minutes.
- *Message history/retention?* Store in a wide-column store keyed by (conversation_id, seq); retention/deletion policies.
- *Media?* Blob store + CDN, message carries a pointer ([Chapter 19](19-system-design-building-blocks.md)).
- *Exactly-once delivery?* At-least-once + client dedup by (conversation_id, seq).

### Variants
Adapts to: Slack (add channels + search), Messenger, Discord, any real-time comms.

---

## Design a video platform (YouTube-scale)

### Requirements
**Functional:** upload video; transcode to multiple qualities; stream with adaptive bitrate; metadata (title, views); search/recommendations (abstract). **Non-functional:** massive storage and egress, reliable uploads, low startup latency, global delivery.

### Estimates
500 hrs uploaded/min → 720k hrs/day. Each hour → a ladder of ~5 renditions; effective storage ~3× raw. At ~1 GB/hr raw → **~2+ PB/day** stored. Views are read-heavy and CDN-served. → *Object storage + huge transcode fleet + aggressive CDN.*

### API
```text
POST /videos (resumable upload) → {video_id}
GET  /videos/{id}/manifest → HLS/DASH manifest
GET  /watch/{id} → metadata + stream URL
```

### Data model
`videos(id, uploader, title, state, created_at)` where state ∈ {uploading, processing, live}; renditions/segments in blob storage; view counts in a counter store.

### High-level design
```text
Upload:  Client → resumable upload → raw bucket → transcode DAG (workers) → rendition buckets → CDN
Serve:   Client → CDN (manifest + segments) → origin (rare misses)
Metadata: Video service ↔ metadata DB
```

### Deep dives

**1. Transcoding pipeline (the crux).** On upload to the raw bucket, kick off a **DAG of transcode jobs** producing a resolution/codec ladder (240p→4K, multiple codecs) plus thumbnails, fanned out across a worker fleet with priority lanes (a creator's first upload vs a re-encode). **Storage-multiplier math:** raw + 5 renditions ≈ 3× the raw size effective — this is why storage dominates cost. *Trade-off:* transcoding is compute-heavy and slow; users see "processing" until enough renditions are ready. Segment output for adaptive streaming.

**2. Serving with adaptive bitrate.** Video is chunked into short **segments**; an **HLS/DASH manifest** lists available qualities. The **player** measures bandwidth and requests the next segment at an appropriate quality, switching seamlessly. CDN strategy: hot content edge-cached; the long tail served from regional caches/origin; **pre-warm** the CDN when a video goes viral. *Trade-off:* more renditions = smoother adaptation but more storage/transcode cost.

**3. View counting at scale.** A synchronous per-view DB increment dies at this scale (write amplification + single-row contention). **Decision:** emit view events to a queue, aggregate with a stream processor (batched/sharded counters), flush approximate counts periodically. **Approximate-then-reconcile** — the exact count isn't critical moment to moment. Dedup/fraud detection filters bot views (one-liner).

### Failure & scale walk
Transcode worker dies → job retried (idempotent by segment). Raw upload interrupted → resumable upload resumes from the last chunk. CDN origin overload → tiered caching + pre-warming. View pipeline lag → counts are eventually consistent (fine). Storage is the durability anchor — replicated/erasure-coded.

### Likely follow-ups
- *Live streaming?* Ingest → segmenter → low-latency CDN; a DVR window buffers recent segments; latency ladder (low-latency HLS vs standard).
- *Recommendations?* Abstract as an embedding-retrieval + ranking service; don't go ML-deep.
- *Search?* Inverted index over titles/metadata ([Chapter 19](19-system-design-building-blocks.md)).

### Variants
Adapts to: Netflix (VOD, pre-transcoded catalog), TikTok (short-form + feed), any media platform.

---

## Design typeahead / autocomplete

### Requirements
**Functional:** as a user types, return top suggestions matching the prefix; ranked by popularity; fast. **Non-functional (the requirement IS latency):** end-to-end p99 < ~100 ms → server budget ~20 ms → **precomputation is forced**; freshness (trending terms); safety (filter offensive suggestions).

### Estimates
100M searches/day × 5 keystrokes = 500M prefix queries/day ÷ 10⁵ = **5k QPS** avg, ~15–25k peak, each < ~20 ms server-side. → *Precomputed prefix→top-k in memory; never a DB query per keystroke.*

### API
```text
GET /suggest?prefix= → {suggestions: top-k}
```

### Data model
Offline-built **prefix → top-k suggestions** table (for prefixes up to ~length 5) + a trending delta layer.

### High-level design
```text
Query:  Client (debounced) → Suggest Service → in-memory prefix→top-k (base) ⊕ trending delta → top-k
Build:  Query logs → aggregation (windowed counts + decay) → build prefix tables → version → atomic swap
```

### Deep dives

**1. Data structure (the crux).** Options: a **trie with top-k stored per node** (the [Chapter 12](../part-2-coding/12-tries.md) coding version — elegant, but rebuild/update complexity at scale) vs a **flat prefix→top-10 key-value table** precomputed for common prefixes. **Decision: the flat KV table.** At serving time, boring beats clever — a hash lookup of prefix→top-k is O(1), trivially shardable, and cache-friendly; the trie's per-node cleverness buys little when you can precompute. *Trade-off:* precompute cost + only covers prefixes up to a length bound (fall back to the trie/scan for rare long prefixes). **The senior move is choosing the simple, operable structure at the serving layer** and justifying it.

**2. Freshness — static + delta layers.** Suggestions must reflect trending queries without rebuilding the whole table constantly. **Decision:** a **layered architecture** — a large **base table** rebuilt hourly/daily from query logs, plus an **in-memory trending delta** updated frequently; merge base ⊕ delta at query time. *Trade-off:* merge adds a little latency but keeps suggestions fresh cheaply. **At Google:** this static+delta insight is exactly what the question is fishing for.

**3. Build pipeline & sharding.** Aggregate query logs with **time-windowed counts and decay** (recent queries weighted higher), build the tables, **version** them, and **atomically swap** the live table (no partial-update inconsistency). Shard the prefix space by prefix; replicate **hot prefixes**.

### Failure & scale walk
Build pipeline fails → serve the last good versioned table (stale but functional). A shard dies → replicas; hot-prefix shard overloaded → replicate. Client sends stale requests → debounce + cancel superseded requests + local cache.

### Likely follow-ups
- *Personalization?* A per-user layer merged with the global suggestions (adds latency/storage).
- *Safety?* Filter offensive/unsafe terms at **both** build and serve time.
- *Multi-language?* Per-locale tables.

### Variants
Adapts to: search autocomplete, IDE completion, emoji/@mention pickers.

---

## Design Google Drive / Dropbox

### Requirements
**Functional:** upload/download files; sync across devices; file/folder hierarchy; sharing with permissions; version history. **Non-functional:** durability (never lose a file), efficient sync (don't re-upload unchanged data), consistency of the file tree, large files.

### Estimates
Focus on the sync efficiency: with chunking + dedup, editing a 1 GB file re-uploads only the changed chunks (~MBs), not the whole file — a huge bandwidth saving that justifies the design.

### API
```text
POST /files (chunked upload), GET /files/{id}
GET  /changes?cursor=  (sync journal)
POST /share {file_id, user, role}
```

### Data model
**Metadata service** (file tree: `nodes(id, parent_id, name, type, version, owner)`) split from the **content store** (chunks in object storage). Per-account **change journal** with a monotonic cursor. ACLs for sharing.

### High-level design
```text
Client (chunker) → Upload service → chunk store (content-addressed blobs)
                 → Metadata service (tree + versions) → change journal
Sync: Client polls/subscribes → GET /changes?cursor → pulls changed metadata → fetches missing chunks
```

### Deep dives

**1. Chunking + content-addressed storage (the crux).** Split files into **fixed ~4–8 MB chunks**, hash each chunk, and store by hash (**content-addressed**). Dedup: identical chunks are stored once. **Delta sync:** on edit, the client computes chunk hashes and uploads only chunks whose hashes the server doesn't have. **Dedup scope trade-off:** global dedup (across all users) saves the most storage but has a **privacy angle** (existence of a chunk could leak information) and cross-user complexity; per-user dedup is safer. **Decision:** per-user (or per-org) dedup for privacy, global for public/shared content. *BOE:* a one-line edit to a 1 GB file → one changed chunk → ~8 MB uploaded, not 1 GB.

**2. Sync & change notification (the crux).** How does a client learn what changed? **Decision:** a **per-account change journal** with monotonically increasing cursors; clients hold their last cursor, get notified (long-poll/push) that changes exist, then **pull the journal** from their cursor and apply. This cursor model is the heart of the design — it makes sync incremental and resumable. *Trade-off:* the journal is per-account write-amplified but bounded. **Conflict handling:** concurrent edits to the same file → **no silent merge**; create a "conflicted copy" (version fork) and let the user resolve. Decide and defend this — silent merges lose data.

### Failure & scale walk
Upload interrupted → resumable (chunks already stored persist; resume the manifest). Metadata service down → reads from replicas; writes queue. Chunk store is the durability anchor (replicated/erasure-coded). Client offline → queues local changes, syncs on reconnect with conflict detection via versions.

### Likely follow-ups
- *Sharing & permissions?* ACL model; **At Google:** Zanzibar-style relationship-based auth ([Chapter 19](19-system-design-building-blocks.md)).
- *Offline edits?* Local change queue + conflict forks on sync.
- *Encryption at rest?* Envelope encryption via KMS.
- *Storage quota?* Per-account accounting on the metadata side.

### Variants
Adapts to: Dropbox, iCloud Drive, OneDrive, any file-sync product.

---

## Design a proximity service (Yelp / Uber-flavored)

### Requirements
**Functional (static version first):** find places/objects within a radius of a location, ranked by distance. Then the **dynamic (Uber) variant:** match riders to nearby moving drivers. **Non-functional:** low-latency geo queries, high update rate (for moving objects), scale to millions of objects.

### Estimates (dynamic variant)
1M active drivers pinging location every 4 s → 1M ÷ 4 = **250k location updates/s**. Rider searches at lower QPS but must be < ~100 ms. → *In-memory geo-index with TTLs; can't hit disk per update.*

### API
```text
GET /nearby?lat=&lng=&radius= → {places/drivers}
POST /location {driver_id, lat, lng}   (dynamic)
```

### Data model
Geo-index mapping **cells → objects**; place metadata in a DB (static) or in-memory with TTL (dynamic driver positions).

### High-level design
```text
Static:  Query → cell computation → candidate objects in cell + neighbors → distance filter → rank
Dynamic: Driver → location ingest → in-memory cell→driver index (TTL) 
         Rider → nearby cells → filter/rank → match/offer
```

### Deep dives

**1. Geo-indexing (the crux).** Options: **geohash** (encode lat/lng into a string prefix; nearby points share prefixes — query the cell + 8 neighbors to avoid edge misses; a precision table maps prefix length → cell size), **quadtree** (adaptive — subdivides dense areas, good for skewed density), **S2 cells** (**At Google:** Google's own library — hierarchical cells on a sphere, avoids lat/lng distortion near the poles). **Decision:** geohash for simplicity, or S2 if precision/coverage matters — justify from the density/accuracy needs. **Query pattern:** compute the query cell, gather candidates from it + neighboring cells (to handle objects near cell borders), then exact-distance filter and rank. Handle **hot cities** (dense cells) by finer subdivision.

**2. Dynamic driver index (the crux for Uber).** 250k updates/s → keep driver positions in an **in-memory cell→driver index** with **TTL** (a driver not seen in N seconds ages out). Updates move a driver between cells. Reads (rider searches) hit the in-memory index. *Trade-off:* in-memory means volatile — persist location history separately to cold storage; the live index is a cache rebuilt from the ping stream.

**3. Matching & the locking race.** Rider requests → find nearby drivers → filter (available, direction) → rank (ETA) → **offer**. **The race:** two riders match the same driver simultaneously. **Decision:** a **driver lock** (reserve the driver atomically when offered; release on decline/timeout) so a driver is offered to one rider at a time. *Trade-off:* locking adds latency and a lock-management component, but prevents double-booking.

### Failure & scale walk
Location ingest lag → drivers appear slightly stale (bounded by ping interval + TTL). Index node dies → rebuild from the ping stream (it's a cache). Hot city → finer cells + more index shards. Match service down → riders see "finding driver" retries.

### Likely follow-ups
- *ETA/surge?* Abstract as pricing/routing services.
- *Location history?* Stream to cold storage (analytics, disputes).
- *Search ranking?* Distance + rating + availability.

### Variants
Adapts to: Yelp/Google Maps nearby (static), Uber/Lyft/DoorDash matching (dynamic), "find friends nearby."

---

## Design a distributed job scheduler (cron service)

### Requirements
**Functional:** register jobs (cron expression or one-off) with a payload/target and retry policy; fire them at the right time; execute reliably. **Non-functional:** fire on time at scale, **no double-fires** (or idempotent), survive node failures, observability. **The idempotency contract, stated up front:** at-least-once firing + executor dedup key — don't promise exactly-once.

### Estimates
Millions of jobs; the interesting spike is many jobs due at the same instant (midnight). → *Partition jobs; smooth the thundering herd.*

### API
```text
POST /jobs {schedule, payload, target, retry_policy} → {job_id}
```

### Data model
`jobs(id, schedule, next_fire_time, payload, target, retry_policy, status)` indexed by **next_fire_time**.

### High-level design
```text
Scheduler (partitioned, leased) → scans due jobs → enqueue → execution queue → worker pool → target
                                                                    ↓ (failure)
                                                            retry / DLQ; run-history store
```

### Deep dives

**1. Firing at scale without double-fires (the crux).** **Partition jobs** by hash; each partition is **owned by exactly one scheduler node via a lease** from a coordination service (etcd/ZooKeeper — [Chapter 18](18-distributed-systems-fundamentals.md)). **Fencing tokens** guard against a stale owner (a paused node whose lease expired can't still fire jobs — the resource rejects its old token). Each owner scans its partition for `next_fire_time <= now` and enqueues due jobs. **Decision:** at-least-once firing + **executor dedup by (job_id, fire_time)** so a rare double-enqueue doesn't double-execute. *Trade-off:* leasing + fencing add coordination, but they're the only correct way to avoid split-brain double-fires.

**2. The midnight thundering herd (the crux).** 1M jobs scheduled at 00:00 → a spike. **Decision:** **jitter** firing within a small window, **rate-smoothed dispatch** (enqueue at a bounded rate rather than all at once), and priority lanes so critical jobs fire first. *BOE:* 1M jobs over a 60 s jitter window = ~17k/s dispatch — smooth vs an unservable instantaneous spike. *Trade-off:* jobs fire within a window, not to-the-millisecond — acceptable for almost all cron use.

### Failure & scale walk
Scheduler node dies → its lease expires, another node takes over the partition (fencing prevents the dead node from also firing). Worker dies → job re-enqueued (at-least-once); dedup key prevents duplicate side effects. Missed window (node down over a fire time) → **misfire policy** per job: skip vs catch-up. Queue backed up → autoscale workers.

### Likely follow-ups
- *Exactly-once execution?* Impossible in general; at-least-once + idempotent executor is the honest answer.
- *Observability?* Run history, SLA alerts (job didn't fire/complete in time).
- *Long-running jobs?* Heartbeat + visibility timeout so a slow job isn't re-fired.

**At Google:** the SRE book's distributed-cron chapter is the public reference; its ideas (leader election for the scheduler, idempotent execution) land well.

### Variants
Adapts to: cron replacements, workflow schedulers, delayed-task systems, reminder services.

---

## Design a ticket booking / flash-sale system

### Requirements
**Functional:** browse events, reserve and purchase seats; handle extreme contention (a popular sale). **Non-functional:** **no overselling** (correctness is paramount — unlike airlines, you can't oversell a concert), fairness, survive massive traffic spikes.

### Estimates
500k people, 10k seats, selling in minutes → **50:1 demand:supply**, huge concurrent contention on a small inventory. → *The problem is correctness under contention, not throughput.*

### API
```text
GET  /events/{id}/seats
POST /reserve {event_id, seats} → {reservation_id, expires_at}
POST /purchase {reservation_id, payment} → {confirmation}
```

### Data model
`seats(event_id, seat_id, state)` where state ∈ {available, reserved(until), sold}; `reservations(id, seats, user, expires_at)`.

### High-level design
```text
User → (virtual waiting room) → Booking service → inventory (reserve w/ TTL) → payment (saga) → confirm
```

### Deep dives

**1. Inventory correctness (the crux).** Options: **transactional decrement with row locks** (strong consistency, but lock contention under 50:1 demand) vs **reservation-with-TTL** (hold seats for N minutes, confirm or auto-release). **Decision: reservation-with-TTL** — reserving a seat marks it `reserved(until=now+5min)`; if payment doesn't complete, it auto-releases. Combined with an atomic compare-and-set on seat state (optimistic) or a short-held lock (pessimistic) to prevent two users grabbing the same seat. **Optimistic vs pessimistic trade-off:** optimistic (retry on conflict) scales better under moderate contention; pessimistic (lock) is simpler to reason about under extreme contention — pick per the contention level and state why. Overselling is **not** acceptable here (unlike airlines who intentionally oversell) — so correctness beats availability for the inventory operation.

**2. Fairness + protection (the crux).** 500k users hitting "buy" at once will crush the booking service. **Decision:** a **virtual waiting room / queue-based admission** — users enter a queue, receive a token, and are admitted to the booking flow at a rate matched to capacity. This converts a stampede into a controlled stream and provides fairness (FIFO-ish). Bot defense (CAPTCHA, rate limits) one-liner. *Trade-off:* users wait, but the system stays correct and up.

### Failure & scale walk
Payment fails mid-flow → the reservation TTL auto-releases the seats (a **saga**: reserve → pay → confirm, with compensations; **idempotency keys** end-to-end so a retried payment doesn't double-charge). Booking service overload → the waiting room throttles admission. Reservation store is the correctness anchor — strongly consistent.

### Likely follow-ups
- *Seat-map real-time updates?* Push availability changes to browsing clients via SSE.
- *Prevent one user grabbing all seats?* Per-user reservation caps.
- *Idempotent purchase?* Idempotency key on the payment call.

### Variants
Adapts to: concert/movie/flight booking, limited-drop e-commerce (sneaker releases), any oversell-intolerant inventory.

---

## Variant map

How common interview prompts map onto these designs (and [Chapter 21](21-case-studies-core.md)'s):

| Prompt | Maps to |
|---|---|
| Design Instagram | News feed (§21) + media serving (§video) |
| Design Twitter | News feed (§21) with celebrity-hybrid fan-out |
| Design WhatsApp / Messenger | Chat (§1) |
| Design Slack | Chat (§1) + channels + message search |
| Design YouTube / Netflix | Video platform (§2) |
| Design TikTok | Video (§2) + feed ranking (§21) |
| Design Uber / Lyft / DoorDash | Proximity dynamic variant (§5) + trip lifecycle |
| Design Yelp / Maps nearby | Proximity static variant (§5) |
| Design Google Drive / Dropbox | Drive (§4) |
| Design Google Search autocomplete | Typeahead (§3) |
| Design a cron / task scheduler | Job scheduler (§6) |
| Design Ticketmaster / a flash sale | Ticket booking (§7) |
| Design a URL shortener / Pastebin | §21 URL shortener |
| Design a rate limiter | §21 rate limiter |
| Design DynamoDB / Cassandra | §21 KV store |
| Design a web crawler / search indexer | §21 crawler |
| Design a notification / alerting system | §21 notifications |
| Design Google Docs (collaborative editing) | **Honesty note:** name **operational transformation (OT)** or **CRDTs** as the concurrent-edit mechanism, describe the doc-as-a-stream-of-operations model in one paragraph, and *don't fake* the conflict-resolution math — bound your claim to "I know the approach, not the full algorithm." |

---

## Pitfalls & gotchas

- **Global ordering / global consistency** where per-key/per-conversation suffices — a scalability killer in chat and messaging.
- **Synchronous per-event writes** on hot paths (view counts, location pings) — always async-aggregate.
- **Ignoring the connection fleet's statefulness** — WebSocket gateways need a registry and draining; treating them as stateless is wrong.
- **Underestimating transcode/storage multipliers** in video — the 3× storage is the cost story.
- **Faking depth on E2EE, OT/CRDTs, or ML ranking** — name the concept, bound your claim, move on.
- **Overselling-tolerant inventory** for concerts — correctness is non-negotiable there.
- **No admission control** for flash sales — the stampede sinks the system.

## Interview tips

1. **Reuse the shared patterns** — connection gateway + registry (chat, proximity), metadata-vs-blob split (video, Drive, chat media), hybrid fan-out (feed, group chat). Naming the reuse shows architectural maturity.
2. **Do the BOE that drives the design** — driver update rate (proximity), transcode storage multiplier (video), demand:supply ratio (ticketing).
3. **Go deep on the stated crux** and run options→decision→trade-off — geo-indexing, sync cursors, inventory correctness are where these rounds are won.
4. **Be honest at the edges** — E2EE metadata leakage, OT/CRDT complexity, ML abstraction. Bounded honesty outscores confident hand-waving.
5. **Always close with the failure walk** — connection fleet failure, transcode retries, lease expiry, payment saga compensation.

---

[⬅ README](../README.md) · [Next: 23 — Googleyness & Leadership ➡](../part-4-behavioral/23-googleyness-and-leadership.md)