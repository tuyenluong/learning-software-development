---
Creation_date: 2026-12-08 22:30
Modification_date: Tuesday 8th December 2026 22:30:00
Indexes:
  - "[[permanent_notes]]"
  - "[[Kafka]]"
  - "[[Messaging and Transactions]]"
Source: docs (Apache Kafka 4.4 consumer, producer and broker configuration reference; KIP-1396 "Consumer isolation level read-committed by default")
---

----
# read_committed and the last stable offset: how open transactions hold consumers back

> **Source type: official docs, plus general practice marked as such.** Config behaviour is from the Apache Kafka 4.4 reference ([consumer configs](https://kafka.apache.org/44/configuration/consumer-configs/), [producer configs](https://kafka.apache.org/44/configuration/producer-configs/), [broker configs](https://kafka.apache.org/44/configuration/broker-configs/)). The proposal is [KIP-1396](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1396%3A+Consumer+isolation+level+read-committed+by+default) (status "Under Discussion" on 8 Dec 2026), summarised in the [Kafka Monthly Digest, November 2026](https://developers.redhat.com/blog/2026/12/02/kafka-monthly-digest-november-2026). Market signal: backend postings in the [8 Dec 2026 backend report](../../../job-market/backend-engineer/backend-job-market-2026-12-08.md) ask for "idempotent transaction-processing systems", reconciliation and eventual consistency on Kafka.

## Part A: what a read_committed consumer actually returns
[[Kafka exactly-once and its limits]] covers why exactly-once needs `isolation.level=read_committed` downstream. This note is about the side effect: **what the consumer cannot see yet**.

From the `isolation.level` reference:
- `read_committed`: `poll()` returns transactional records **only once committed**; aborted ones are never returned.
- `read_uncommitted` (**the current default**): `poll()` returns everything, **including records from aborted transactions**.
- **Non-transactional records are returned in either mode**, and records always come back **in offset order**.
- Because of offset order, a `read_committed` consumer only reads up to the **last stable offset (LSO)**, which the docs define as "one less than the offset of the first open transaction". **Every record after an open transaction is held back until that transaction completes**, including non-transactional records written later to the same partition.
- So a `read_committed` consumer "will not be able to read up to the high watermark" while transactions are in flight, and `seekToEnd()` returns the **LSO**, not the log end.

| On one partition, in offset order | read_uncommitted | read_committed |
|---|---|---|
| Committed transactional record | returned | returned |
| Record from an **aborted** transaction | **returned** | skipped |
| Record from a transaction **still open** | returned | **held** |
| Non-transactional record **after** an open transaction | returned | **held** (offset order) |

## Part B: how long can an open transaction hold a partition?
- The producer's `transaction.timeout.ms` (default **60,000 ms**) is the longest a transaction stays open "before the coordinator proactively aborts it". A producer that crashes mid-transaction therefore holds `read_committed` consumers on that partition until the timeout passes and the abort is written.
- The broker's `transaction.max.timeout.ms` (default **900,000 ms = 15 min**) caps what a producer may ask for. The docs give the reason directly: it "prevents a client from too large of a timeout, which can stall consumers reading from topics included in the transaction".
- The broker checks for timed-out transactions every `transaction.abort.timed.out.transaction.cleanup.interval.ms` (default **10,000 ms**), so the real stall can be a little longer than the timeout.
- Producer `transaction.two.phase.commit.enable=true` (two-phase commit with an external coordinator): the docs say transactions this client starts **"never expire"**. Then nothing aborts a stuck transaction automatically; the external coordinator must finish it, or consumers stay held.

**General practice (est.):** keep transactions short (one read → process → write loop, not a batch job), keep `transaction.timeout.ms` well under the broker cap, and alert on "LSO stuck while the log end keeps moving" per partition. Lag tools that compare the committed offset with the log end offset can show lag a `read_committed` consumer cannot work off until the transaction ends; check which offset a given tool or metric uses.

## Part C: KIP-1396 (proposed for Kafka 5.0)
- **Proposal:** change the default `isolation.level` (consumers) and `share.isolation.level` (share groups) from `read_uncommitted` to **`read_committed`** in Apache Kafka 5.0. Embedded consumers are included: Kafka Connect sink connectors and Kafka Streams consumers running with the at-least-once guarantee.
- **Why:** Kafka 3.0 (KIP-679) already made the producer default to idempotence and `acks=all`; no matching change was made for consumers.
- **Visible effects listed in the KIP:** consumers that never set an isolation level "will no longer see aborted transactional records", and their progress "will be held back to the Last Stable Offset if there are any open transactions on a partition".
- **Status:** under discussion, not accepted. Nothing changes until a 5.0 release ships with it.
- **Practical step now (general practice):** set `isolation.level` explicitly in every consumer config, so a future default change is a no-op and the choice is visible in code review.

## Part D: setting it in the three stacks
- **Spring Boot / Spring for Apache Kafka:** `spring.kafka.consumer.isolation-level=read_committed` (or `isolation.level` in the consumer factory properties).
- **Quarkus (SmallRye Reactive Messaging Kafka):** Kafka client properties can be set on the channel, e.g. `mp.messaging.incoming.orders.isolation.level=read_committed` (check the connector docs for the version in use).
- **Go:** each Kafka client has its own option and default; check both in the client's docs rather than assuming the Java default.

## How it connects to the core topics
- **Core focus:** this is the consumer half of Kafka transactions. `read_committed` stops aborted records from causing side effects, but it trades **latency and progress** for that: one long or stuck transaction pauses a whole partition.
- **Outbox vs transactions:** a transactional outbox relay that publishes without Kafka transactions does not create this stall; a relay that wraps big batches in one transaction does (general practice).
- **Idempotency:** `read_committed` does not remove duplicates caused by consumer retries or rebalances; handlers still need dedup (see [[Kafka exactly-once and its limits]]).
- **Ordering:** held records are released in offset order, so per-key order is kept (see [[Out-of-order messages and consumer rebalancing]]).
- **Reconciliation:** a reconciliation job that reads with `read_uncommitted` can count records from aborted transactions as real; one that reads with `read_committed` can lag behind the log end while transactions are open. Both need to be stated in the job's design.
- **QA tests to design (Testcontainers Kafka):**
  1. **Aborted records:** produce in a transaction, abort; assert a `read_committed` consumer never sees the records and a `read_uncommitted` consumer does.
  2. **Held behind an open transaction:** begin a transaction and send record A without committing; then send non-transactional record B to the **same partition**. Assert a `read_committed` consumer sees neither A nor B until commit, and a `read_uncommitted` consumer sees both at once.
  3. **Crashed producer:** begin a transaction, send, then kill the producer without commit or abort. Measure how long until the `read_committed` consumer moves again; assert it is roughly `transaction.timeout.ms` plus up to the cleanup interval, and set a short timeout in the test to keep it fast.
  4. **seekToEnd:** with an open transaction, assert `seekToEnd()` on a `read_committed` consumer lands at the LSO, not the log end offset.
  5. **Config guard:** a unit test or startup check that fails if a consumer config does not set `isolation.level` explicitly.

## Related
[[Kafka exactly-once and its limits]] · [[Out-of-order messages and consumer rebalancing]] · [[Spring Kafka retries and dead-letter topics]] · [[When the dead-letter publish fails - recovery failures and maxRecoveryFailures]] · [[Messaging and Transactions]]

---
## Flash cards section
What is the default Kafka consumer isolation.level today, and what does it return?::read_uncommitted: poll() returns all records, including records from aborted transactions and from transactions still open.
What does a read_committed consumer return?::Committed transactional records and all non-transactional records, in offset order, only up to the last stable offset (LSO).
What is the last stable offset?::One less than the offset of the first open transaction on the partition; read_committed consumers cannot read past it.
Why can a non-transactional record be held back from a read_committed consumer?::Records are returned in offset order, so any record written after an open transaction on the same partition waits until that transaction commits or aborts.
What does seekToEnd() return in read_committed mode?::The last stable offset, not the log end offset.
How long can a crashed transactional producer hold a partition by default?::Until transaction.timeout.ms (default 60 s) passes and the coordinator aborts it; the broker checks for timed-out transactions every 10 s by default.
Why does the broker cap transaction.max.timeout.ms (default 15 min)?::Per the docs, to prevent a client from using too large a timeout, which can stall consumers reading from topics in the transaction.
What happens to transactions when transaction.two.phase.commit.enable=true?::They never expire, so an external coordinator must finish them or read_committed consumers stay held.
What does KIP-1396 propose?::Changing the default isolation.level and share.isolation.level to read_committed in Kafka 5.0, including for Connect sinks and Kafka Streams at-least-once consumers. Status: under discussion.
What is the practical step regardless of KIP-1396's outcome?::Set isolation.level explicitly in every consumer config so a default change does not alter behaviour silently.
