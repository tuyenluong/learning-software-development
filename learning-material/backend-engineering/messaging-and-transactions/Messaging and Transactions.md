---
Creation_date: 2026-10-21 15:47
Modification_date: Wednesday 21st October 2026 15:47:35
Indexes:
  - "[[home]]"
  - "[[permanent_notes]]"
---

----
# Messaging & Transactions (curriculum)

Status: **lessons 1–8 reviewed**, in reading order, with review corrections applied. Lessons with a letter (4a, 6a, 7a…) were **added 2026-10-21 to fill gaps found in review**. Each is placed right after the lesson it builds on.

Legend: 🎥 = anonystick video note (Vietnamese, timestamped) · 📘 = permanent note written from official docs (not from the channel).

| # | Lesson | Type | Core-focus topics |
|---|---|---|---|
| 1 | [[DQRj7I3PcuM]]: when to use a message queue | 🎥 | decoupling, async, peak shaving, RabbitMQ vs Kafka |
| 2 | [[az2VNMgNFrk]]: RabbitMQ reliability (ack, TTL, durable, persistent) | 🎥 | lost messages, at-least-once, **Spring AMQP AUTO ≠ noAck** |
| 3 | [[hrSP7UocdJ8]]: RabbitMQ dead-letter exchange | 🎥 | poison messages, DLX, retry limits, **when a DB table beats DLX** |
| 4 | [[GLqyIqWtRiA]]: race conditions and stock deduction | 🎥 | read-check-write, lost update, atomic UPDATE, **Postgres RC behaviour** |
| 4a | [[VWXZUWzT46U]]: MySQL's 4 isolation levels, two-session demo | 🎥 (new) | dirty / non-repeatable reads, savepoints (2 errors corrected) |
| 4b | [[Isolation levels and anomalies (Postgres vs MySQL)]] | 📘 (new) | anomaly × level table, lost update, write skew, retries |
| 5 | [[9kpISaXHBvM]]: deadlocks in Java | 🎥 | Coffman conditions, jstack, lock ordering, tryLock |
| 6 | [[inUimYVAGv0]]: idempotency for duplicate payments | 🎥 | duplicates, FOR UPDATE, version column, unique key |
| 6a | [[2TBqQBEI56A]]: Saga + Outbox, part 1 | 🎥 (new) | dual write, Saga compensation, outbox, CDC |
| 7 | [[DQN0pRV8RnU]]: Kafka + Outbox + Saga, part 2 | 🎥 | who marks published, producer acks vs offset commits, **SKIP LOCKED, per-aggregate order, 3.0 defaults** |
| 7a | [[A9gqa8q-l1w]]: Stripe-style idempotency, part 1 | 🎥 (new) | producer idempotence ≠ consumer idempotence, TOCTOU, lock pitfalls |
| 7b | [[G4-_ckYTtvo]]: Stripe-style idempotency, part 2 (INSERT IGNORE) | 🎥 (new) | unique-key dedup in the same transaction |
| 7c | [[yiXL052rNNI]]: Kafka message-order mistake | 🎥 (new) | per-partition order, keys, multi-threading trap |
| 7d | [[Out-of-order messages and consumer rebalancing]] | 📘 (new) | causes of reordering, version checks, rebalancing, static membership, cooperative-sticky |
| 7e | [[Spring Kafka retries and dead-letter topics]] | 📘 (new) | DefaultErrorHandler, DeadLetterPublishingRecoverer, @RetryableTopic, ordering trade-off |
| 7f | [[Kafka exactly-once and its limits]] | 📘 (new, 2026-11-13) | transactional producer, read_committed, what EOS does not cover, DB-first commit order, idempotent consumer vs outbox |
| 7g | [[Backward-compatible event changes during rolling and canary deploys]] | 📘 (new, 2026-11-24) | schema compatibility types, upgrade order, transitive checks, expand-then-contract, poison messages after a deploy |
| 7h | [[When the dead-letter publish fails - recovery failures and maxRecoveryFailures]] | 📘 (new, 2026-12-01) | recoverer failures, BackOff reset, `resetStateOnRecoveryFailure`, Spring for Apache Kafka 4.2 `maxRecoveryFailures`, blocking vs skipping, DLT send results |
| 7i | [[read_committed and the last stable offset - how open transactions hold consumers back]] | 📘 (new, 2026-12-08) | `isolation.level`, last stable offset, records held behind open transactions, `transaction.timeout.ms` and the broker cap, KIP-1396 (read_committed by default in Kafka 5.0, proposed) |
| 7j | [[Timeouts and unknown outcomes - idempotency keys, status checks and duplicate callbacks]] | 📘 (new, 2026-12-15) | timeout as an unknown outcome, Stripe and Adyen idempotency keys (lifetimes, saved responses, concurrent duplicates), duplicate and out-of-order webhooks, `ON CONFLICT DO NOTHING` dedupe, payment-attempt state machine |
| 8 | [[aJ5kLfn8AtI]]: Kafka share groups ("queues for Kafka") | 🎥 | queue semantics on Kafka; **GA since 4.2** |

## Gap coverage
- Spring Kafka retries + dead-letter topics → **7e (docs)**. No public channel video found.
- Out-of-order messages and rebalancing → **7c (channel)** for the problem, plus **7d (docs)** for causes, fixes and rebalancing. The channel's solution videos look members-only, and "7 things about topics/partitions/consumers" (a7lmP5hdgB0) was rate-limited and is queued for retry.
- Exactly-once limits (Kafka transactions vs database side effects) → **7f (docs)**, added 2026-11-13 after the phrase appeared as a written requirement in a backend job posting.
- Event changes while old and new versions coexist (rolling/canary deploys) → **7g (docs)**, added 2026-11-24 after a backend posting named backward-compatible changes during canary releases as a requirement.
- Dead-letter publish failures (blocked partitions vs skipped records) → **7h (docs)**, added 2026-12-01 after Spring for Apache Kafka 4.2 added `maxRecoveryFailures` and senior backend postings asked for error handling, retries and delivery semantics.
- Transactional consumers held at the last stable offset → **7i (docs)**, added 2026-12-08 after KIP-1396 proposed `read_committed` as the consumer default and backend postings asked for idempotent transaction processing and reconciliation on Kafka.
- Calls to third parties that time out, and duplicate callbacks → **7j (docs)**, added 2026-12-15 after backend postings asked for handling timeouts, retries and duplicate requests to third-party services, and for idempotency and retry mechanisms in payment systems.
- Isolation-level anomalies table → **4a (channel, MySQL only)** plus **4b (docs, MySQL vs Postgres)**.
- Saga part 1 (2TBqQBEI56A) and Stripe idempotency (A9gqa8q-l1w) → **6a, 7a**, plus 7b because A9gqa8q-l1w only sets up the problem.

## Still open / candidates for Module 1
- "MySQL deadlocks (JDCbKBhmrC4)": that id isn't in the catalogue. The matching video is **JDbKCDj3pMs** ("Section 116: When do DEADLOCKS happen?"), whose hidden view count suggests it's members-only. Same for **Debezium CDC (KqLzls2xCnQ)**. They're queued; the fetcher will mark them if they're locked.
- Transcripts already fetched that could extend the module: retries from the client side, "Retry API carefully" (gyaoxeCKkRY) and "retryable / retryDelay" (uuaST5OhCx4); MVCC in MySQL (WKGIz5ViT7Y), the follow-up to 4a.

## Suggested pacing
One lesson per study session. 4a+4b and 7a+7b work as pairs. Each note ends with flash cards for review.
