---
Creation_date: 2026-12-15 22:30
Modification_date: Tuesday 15th December 2026 22:30:00
Indexes:
  - "[[permanent_notes]]"
  - "[[Messaging and Transactions]]"
Source: docs (Stripe API reference "Idempotent requests"; Stripe "Receive Stripe events in your webhook endpoint"; Adyen "API idempotency"; PostgreSQL INSERT reference, ON CONFLICT clause)
---

----
# Timeouts and unknown outcomes: idempotency keys, status checks and duplicate callbacks

> **Source type: official docs, plus general practice marked as such.** Provider behaviour is from [Stripe idempotent requests](https://docs.stripe.com/api/idempotent_requests), [Stripe webhooks](https://docs.stripe.com/webhooks) and [Adyen API idempotency](https://docs.adyen.com/development-resources/api-idempotency); the database part is from the [PostgreSQL INSERT reference](https://www.postgresql.org/docs/current/sql-insert.html). Market signal: backend postings in the [15 Dec 2026 backend report](../../../job-market/backend-engineer/backend-job-market-2026-12-15.md) ask for "idempotency, retry mechanisms, and data consistency", for handling "timeouts, retries and duplicate requests" when calling third-party services, and for "ordering, idempotency, retries" in messaging.

## Part A: the problem is a missing answer, not an error
A call to a payment provider (or any third party that moves money or sends something) can end in three ways: **success**, **a clear failure**, or **no answer** (timeout, dropped connection, 5xx after the request left). The third case is the hard one: the provider may or may not have done the work.

- Treating "no answer" as failure and **retrying with a new request** risks doing the work twice (a double charge).
- Treating it as failure and **giving up** risks leaving the customer charged while your system says "failed".
- So "no answer" needs its own state, for example `UNKNOWN` or `PENDING_CONFIRMATION`, next to `SUCCEEDED` and `FAILED` (general practice).

Both providers below describe the same fix: send an **idempotency key** with the request so that a retry is recognised as the same operation.

## Part B: what the providers actually guarantee
| | Stripe (API v1) | Adyen |
|---|---|---|
| Header | `Idempotency-Key` on `POST` requests | `idempotency-key` on `POST` requests |
| Key format | client-generated, up to **255 characters**; V4 UUID suggested; no personal data | client-generated, up to **64 characters**; V4 UUID recommended |
| How long a key is remembered | removed after it is **at least 24 hours old**; reuse after that is treated as a new request | valid for **7 to 14 days** after first submission, scoped to the company account |
| What a retry returns | the **saved status code and body of the first request**, "including `500` errors" | "the response to the first attempt", without duplication |
| Same key, different parameters | **error** (parameters are compared) | – |
| Concurrent duplicate | not saved if it "conflicts with another request that's executing concurrently"; can be retried | **HTTP 422 or 409, error code 704** "request already processed or in progress" |
| When to retry again | results are saved only after the endpoint begins executing; validation failures can be retried | retry only when the response has header `transient-error: true`; otherwise do not retry. Data store unavailable → **503, code 703** |

What this means in practice:
- **Reuse the same key for every retry of the same business operation.** A new key per attempt defeats the mechanism. Derive it from something stable, such as your own payment-attempt id stored before the first call (general practice).
- **Retry inside the key's lifetime.** A retry job that runs after Stripe's 24-hour window, or a reconciliation job that resubmits after Adyen's 7–14 days, is a new request (general practice, from the windows above).
- **A saved `500` comes back as `500`.** With Stripe v1, retrying the same key after a server error returns the saved error. To learn what really happened you need a **status check** (fetch the object by your reference) or the webhook, not another retry (general practice).
- **Back off.** Adyen asks for exponential backoff to avoid rate limiting.
- Adyen also recommends **asynchronous webhooks** because they "keep track of missing responses, a common consequence of a data transmission timeout".

## Part C: the other direction, duplicate and out-of-order callbacks
From Stripe's webhook guide:
- Endpoints "might occasionally receive the same event more than once". Guard by **logging processed event IDs** and skipping already-logged ones.
- In some cases **two separate Event objects** describe the same change; to dedupe those, use the ID of the object in `data.object` together with `event.type`, not only the event ID.
- Stripe **does not guarantee order**. Do not use the `created` timestamp to order events or to detect duplicates; snapshot events record `created` in seconds, so distinct events can share a timestamp. Track event IDs instead, and use the API to retrieve any missing objects.
- Live-mode deliveries are retried for **up to three days** with exponential backoff, and a manual resend does not cancel the automatic retries.
- Return a **2xx quickly**, before slow work (for example, before marking an invoice paid in an accounting system).

The consumer-side rule is the same as for Kafka or RabbitMQ consumers: **at-least-once delivery means the handler must be idempotent** ([[Kafka exactly-once and its limits]], [[Spring Kafka retries and dead-letter topics]]).

## Part D: making the dedupe atomic in PostgreSQL
A "check, then insert" in two statements has a race: two deliveries of the same event can both pass the check. Use a unique constraint and let the insert decide:

```sql
CREATE TABLE processed_event (
  event_id     text PRIMARY KEY,
  received_at  timestamptz NOT NULL DEFAULT now()
);

-- inside the same transaction as the business update
INSERT INTO processed_event (event_id) VALUES ($1)
ON CONFLICT (event_id) DO NOTHING;
-- 1 row inserted → first delivery: apply the change
-- 0 rows inserted → duplicate: skip and still return 2xx
```

The PostgreSQL docs say `ON CONFLICT DO NOTHING` "simply avoids inserting a row as its alternative action", and that `ON CONFLICT DO UPDATE` "guarantees an atomic INSERT or UPDATE outcome", "even under high concurrency". Doing the dedupe insert and the business update **in one transaction** means a crash between them cannot leave the event marked done without its effect (general practice; see [[Isolation levels and anomalies (Postgres vs MySQL)]] for why a plain read-then-write is not enough).

## Part E: a state machine for one outbound payment attempt (general practice)
| State | Enter when | Next step |
|---|---|---|
| `CREATED` | attempt row and idempotency key saved, before the call | call the provider |
| `SUCCEEDED` / `FAILED` | clear answer from the provider | done |
| `UNKNOWN` | timeout, dropped connection, or a saved 5xx | status check or retry **with the same key**, with backoff, inside the key's lifetime |
| resolved by webhook | a verified callback for this attempt arrives (deduped as in Part D) | move to `SUCCEEDED` / `FAILED` |
| `NEEDS_RECONCILIATION` | still unknown after the retry budget or the key's lifetime | compare with the provider's report; never resubmit blindly |

## Test ideas (Testcontainers + a stub provider)
1. **Timeout then success:** stub the provider to apply the charge and then time out; assert the attempt goes to `UNKNOWN`, the retry reuses the same key, and exactly one charge exists in the stub.
2. **New key bug:** a test that fails if two calls for the same attempt carry different idempotency keys.
3. **Saved 500:** stub returns 500 and then repeats the same 500 for the same key; assert the system switches to a status check instead of retrying forever.
4. **Concurrent duplicate:** fire two identical requests at once; assert one is processed and the other gets the "in progress" response (Adyen 409/422 code 704 in the stub), then succeeds on a later retry.
5. **Duplicate webhook:** deliver the same event twice, including in parallel; assert one business update and two 2xx responses.
6. **Out-of-order webhooks:** deliver "succeeded" before "created"; assert the final state is correct and no timestamp-based ordering is used.
7. **Key lifetime:** a retry scheduled after the key window must go to `NEEDS_RECONCILIATION`, not resubmit.

## Related
[[Kafka exactly-once and its limits]] · [[Spring Kafka retries and dead-letter topics]] · [[Isolation levels and anomalies (Postgres vs MySQL)]] · [[Out-of-order messages and consumer rebalancing]] · [[Messaging and Transactions]]

---
## Flash cards section
Why is a timeout different from a failure when calling a payment provider?::The provider may or may not have done the work, so the outcome is unknown; it needs its own state and a safe follow-up, not a blind retry or a give-up.
What makes a retry safe with Stripe or Adyen?::Sending the same idempotency key as the first attempt, so the provider returns the first result instead of doing the work again.
How long does Stripe (API v1) remember an idempotency key?::Keys are removed once they are at least 24 hours old; reusing one after that creates a new request.
How long are Adyen idempotency keys valid?::7 to 14 days after first submission, scoped to the company account.
What does Stripe return when you retry a key whose first attempt got a 500?::The saved status code and body of the first request, including the 500.
What does Adyen return for a duplicate sent while the first is still running?::HTTP 422 or 409 with error code 704, "request already processed or in progress".
When should you retry an Adyen request that returned an error?::Only when the response has the header transient-error: true, using the same idempotency key and backoff.
How do you guard a webhook endpoint against duplicate events?::Log processed event IDs and skip ones already logged; for duplicate Event objects, also dedupe on the ID in data.object together with event.type.
Why not use the event's created timestamp to order webhooks?::Stripe does not guarantee delivery order and created is in seconds, so distinct events can share it; track event IDs and use the API to retrieve missing objects instead.
How do you make "already processed?" checks race-free in PostgreSQL?::A unique key on the event id and INSERT ... ON CONFLICT DO NOTHING in the same transaction as the business update; zero rows inserted means duplicate.
