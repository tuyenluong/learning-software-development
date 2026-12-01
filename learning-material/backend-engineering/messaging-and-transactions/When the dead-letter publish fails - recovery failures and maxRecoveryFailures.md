---
Creation_date: 2026-12-01 22:30
Modification_date: Tuesday 1st December 2026 22:30:00
Indexes:
  - "[[permanent_notes]]"
  - "[[Kafka]]"
  - "[[Messaging and Transactions]]"
Source: docs (Spring for Apache Kafka 4.2 "What's new": "Bounded Recovery Failures in Error Handlers"; reference "Handling Exceptions" and "Publishing Dead-letter Records")
---

----
# When the dead-letter publish fails: recovery failures and maxRecoveryFailures

> **Source type: official docs, plus general practice marked as such.** Behaviour is from the Spring for Apache Kafka reference ([what's new in 4.2](https://docs.spring.io/spring-kafka/reference/whats-new.html), [handling exceptions](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html)). Market signal: senior backend postings in the [1 Dec 2026 backend report](../../../job-market/backend-engineer/backend-job-market-2026-12-01.md) ask for "delivery semantics, error handling, retries, idempotency" and for "what happens when a consumer falls over at volume".

## Part A: the failure nobody tests
The usual retry story (see [[Spring Kafka retries and dead-letter topics]]) ends with: retries are exhausted, the **recoverer** (usually a `DeadLetterPublishingRecoverer`) sends the record to the dead-letter topic (DLT), the offset moves on.

But **the recoverer can fail too**: the DLT does not exist, the broker rejects the write, the record is too large for the DLT, the DLT has fewer partitions than the source topic, or the producer times out. What happens then (reference docs):
1. If the recoverer throws, the failed record is **included in the seeks**: it is redelivered, not skipped.
2. By default the **BackOff is reset** after a recovery failure, so the record goes through the full retry sequence again before recovery is tried again. Setting `resetStateOnRecoveryFailure` to `false` skips the retries and retries the recovery directly on the next failure.
3. Before 4.2 there was **no upper bound**: a record whose recovery keeps failing is redelivered indefinitely and **blocks its partition**. Consumer lag on that partition grows while every other partition looks healthy.

So a DLT does not guarantee progress. It moves the question to "what if the DLT is unavailable?"

## Part B: what 4.2 adds
`DefaultErrorHandler` and `DefaultAfterRollbackProcessor` (through `FailedRecordProcessor`) have a new `setMaxRecoveryFailures(int)` property:
- When the recoverer throws for the **nth** time for the same record, the record is **logged at ERROR and treated as recovered**: it is not included in the seeks and the consumer **moves past its offset**.
- `RetryListener.recoveryFailed()` is called for every failure, including the last one; `RetryListener.recovered()` is **not** called, because recovery never succeeded.
- **Record listeners only**; batch listeners are not affected.
- **Default: no limit** (the old behaviour).

Related 4.2 change: for batch listeners, the `DeadLetterPublishingRecoverer` now checks that the destination DLT partition exists, as it already did for record listeners. Previously a record on a partition the DLT does not have failed to publish and the batch was redelivered indefinitely.

On the publishing side, `DeadLetterPublishingRecoverer.setFailIfSendResultIsError` makes the recoverer throw when the DLT send fails, and `setWaitForSendResultTimeout` sets how long it waits for the send result. If the recoverer is not set to fail on a send error, a lost DLT write is not seen as a recovery failure at all; check both settings in the version in use.

## Part C: the trade-off (general practice)
| Setting | Partition keeps moving? | Record kept somewhere? | Risk |
|---|---|---|---|
| No limit (default) | **No**: blocks until the DLT works again | Yes, still in the source topic at that offset | One bad record or a DLT outage stops the partition; lag alerts fire |
| `maxRecoveryFailures = n` | **Yes**, after n recovery failures | **Only in the ERROR log** (and the source topic until retention deletes it) | Silent data loss unless the ERROR log or `recoveryFailed()` triggers an alert and a replay path exists |

Choosing a limit is choosing **availability over completeness** for that record. That is acceptable only when:
- the skip is **observable** (a metric or alert from a `RetryListener`, not just a log line);
- the record can be **found and replayed** later (topic, partition and offset are logged; retention is long enough);
- the handler is **idempotent**, so a later replay of a record that was partly processed does no harm.

For payments or wallet events, blocking (no limit) plus a lag alert is often the safer default; for telemetry or notifications, a limit is usually fine (general practice, est.).

## How it connects to the core topics
- **Core focus:** this is the at-least-once guarantee meeting a real outage. Skipping after n recovery failures turns at-least-once into "at most once for this record" unless there is a replay path.
- **Idempotency:** replaying skipped records from the source topic only works if handlers dedupe (see [[Kafka exactly-once and its limits]]).
- **Ordering:** blocking keeps per-key order; skipping and replaying later breaks it for that key (see [[Out-of-order messages and consumer rebalancing]]).
- **Schema changes:** a deserialization failure after a deploy is a common source of poison records that then hit DLT problems (see [[Backward-compatible event changes during rolling and canary deploys]]).
- **QA tests to design:**
  1. **DLT missing:** delete or never create the DLT, send a record that always fails; with no limit, assert the partition stops and lag grows while other partitions keep moving.
  2. **Bounded:** set `maxRecoveryFailures` to 3; assert the record is skipped after the third recovery failure, an ERROR is logged with topic/partition/offset, `recoveryFailed()` fired 3 times and `recovered()` never.
  3. **Send result:** make the DLT write fail (for example, a record larger than the DLT's `max.message.bytes`); assert the failure is surfaced as a recovery failure, not as a silent success.
  4. **Partition mismatch:** give the DLT fewer partitions than the source topic; assert the behaviour for both a record listener and a batch listener.
  5. **Replay drill:** replay the skipped offset after the DLT is fixed; assert the side effect happens exactly once (idempotent handler).
  6. **Reset vs no reset:** compare total delay before the next recovery attempt with `resetStateOnRecoveryFailure` true and false.

## Related
[[Spring Kafka retries and dead-letter topics]] · [[Kafka exactly-once and its limits]] · [[Out-of-order messages and consumer rebalancing]] · [[Backward-compatible event changes during rolling and canary deploys]] · [[Messaging and Transactions]]

---
## Flash cards section
What happens by default when the DeadLetterPublishingRecoverer throws?::The failed record is included in the seeks and redelivered; the BackOff is reset, so it goes through the retries again before recovery is retried.
What does resetStateOnRecoveryFailure=false change?::Retries are skipped after a recovery failure, so recovery is attempted again directly on the next delivery.
What does maxRecoveryFailures do (Spring for Apache Kafka 4.2)?::After the recoverer throws for the nth time for the same record, the record is logged at ERROR, treated as recovered and skipped, so the consumer moves past its offset.
What is the default for maxRecoveryFailures?::No limit: a record whose recovery keeps failing is redelivered indefinitely and blocks its partition.
Does maxRecoveryFailures apply to batch listeners?::No, record listeners only.
Which RetryListener callbacks fire when the limit is reached?::recoveryFailed() fires for every failure including the last; recovered() is not called.
Why can a lost DLT write go unnoticed?::If the recoverer is not set to throw on a send error (setFailIfSendResultIsError) and to wait for the send result (setWaitForSendResultTimeout), the failed write is not seen as a recovery failure.
What is the trade-off of setting a recovery-failure limit?::The partition keeps moving (availability) but the record is only in the log and the source topic, so it is lost unless the skip is alerted on and replayed.
