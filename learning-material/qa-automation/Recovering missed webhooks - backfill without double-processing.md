---
Creation_date: 2026-12-04 22:30
Modification_date: Friday 4th December 2026 22:30:00
Indexes:
  - "[[permanent_notes]]"
  - "[[QA_Automation]]"
  - "[[Playwright]]"
Source: docs (Stripe "Process undelivered events", "List all events" API reference and "Receive Stripe events in your webhook endpoint"; Playwright docs for APIRequestContext and webServer)
---

----
# Recovering missed webhooks: backfill without double-processing

> **Source type: official docs**, checked 2026-12-04 against [Stripe: process undelivered events](https://docs.stripe.com/webhooks/process-undelivered-events), the [List all events](https://docs.stripe.com/api/events/list) API reference and **Playwright 1.65.2**. The tests below were run against a small local service (merchant endpoint plus a fake PSP) in two modes (unsafe: the backfill applies every listed event and a known event gets 409; safe: one atomic claim per event id and 200 for known events). Builds on [Testing payment webhooks: duplicates, out-of-order events and signatures](Testing%20payment%20webhooks%20-%20duplicates%2C%20out-of-order%20events%20and%20signatures.md) and [Test design for messaging and transaction edge cases](module-1/Test%20design%20for%20messaging%20and%20transaction%20edge%20cases.md).

## Why this matters

The webhook note covered events that arrive twice, late or out of order. This note covers the gap after an **outage**: the endpoint returned 5xx for two hours, the provider is still retrying, and someone runs a recovery script. Now two writers deliver the same events: the script and the provider's retries. Neither knows about the other.

What the Stripe guide says ([source](https://docs.stripe.com/webhooks/process-undelivered-events)):

| Fact from the docs | Consequence | What to test |
|---|---|---|
| Stripe "automatically retries undelivered events for up to three days"; the guide suggests processing the backlog manually "to speed up recovery" | there will be a backfill job, and it runs **while retries continue** | backfill and retry at the same moment → one movement |
| List Events with `ending_before` = the last event delivered **before** the outage, `types` = the types you handle, `delivery_success=false` = still pending or failed | the anchor decides the window; a wrong anchor skips or repeats events | events missed during the outage → each one processed once |
| "Stripe only returns events created in the last 30 days"; the API lists events "going back up to 30 days" ([API reference](https://docs.stripe.com/api/events/list)) | an outage found after 30 days cannot be backfilled from events; you need another source (the objects themselves) | not automated here; a review question |
| `ending_before` with auto-pagination "returns events in chronological order" | the script can apply events oldest first | if order matters (refund after success), assert the final state, as in the webhook note |
| "Your manual recovery script might run more than once, and Stripe's automatic retries might deliver some events while your script is running" | the script must be idempotent and safe to run in parallel with the endpoint | run the backfill twice → still one movement |
| "Stripe still considers manually processed events as undelivered and continues its automatic retry schedule"; verify the signature, and if already processed, "skip it and return a 200 response to stop further retries" | 409 or 422 for a duplicate looks tidy but makes the provider retry for days | retry after backfill → **200** and no movement |
| the guide's processing function uses three states: `is_processing_or_processed`, `mark_as_processing`, `mark_as_processed` | "processing" exists so the second writer skips while the first is still working | the concurrent test fails if only "processed" is checked |

## The service under test (excerpt)

The fake PSP stores events, delivers each one once when it is created, and answers `GET /psp/v1/events?ending_before=…&delivery_success=false`. A test helper triggers one automatic retry. The merchant side has `POST /webhooks/psp`, `POST /admin/backfill` and `GET /payments/:id`. Both writers call the same function:

```javascript
// MODE=safe: claim and check in one synchronous step (in a database: INSERT ... ON CONFLICT DO NOTHING
// on processed_events(event_id), in the same transaction as the ledger row)
async function processEvent(evt, from) {
  if (MODE === 'safe') {
    if (claims.has(evt.id)) return 'skipped';     // is_processing_or_processed
    claims.set(evt.id, 'processing');             // mark_as_processing
    await sleep(30);                              // the work: ledger write, downstream call
    apply(evt);
    claims.set(evt.id, 'processed');              // mark_as_processed
    return 'applied';
  }
  // MODE=unsafe: the backfill never checks; the webhook checks "processed" only,
  // and there is an await between the check and the write
  if (from === 'webhook' && processed.has(evt.id)) return 'skipped';
  await sleep(30);
  apply(evt);
  processed.add(evt.id);
  return 'applied';
}
// webhook: after signature check, 'skipped' -> 200 in safe mode, 409 in unsafe mode
```

## The tests (Playwright Test, TypeScript)

```typescript
import { test, expect, APIRequestContext } from '@playwright/test';

const uid = () => `pay_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;

async function charge(request: APIRequestContext, paymentId: string, amount = 100) {
  const res = await request.post('/psp/test/charge', { data: { paymentId, amount } });
  expect(res.ok()).toBeTruthy();
  return (await res.json()) as { id: string; attempts: number[] };
}
async function ledger(request: APIRequestContext, paymentId: string) {
  return (await (await request.get(`/payments/${paymentId}`)).json()).ledger as unknown[];
}
async function outage(request: APIRequestContext, paymentIds: string[]) {
  // one event delivered before the outage = the anchor for ending_before
  const anchor = await charge(request, uid());
  await request.post('/test/endpoint', { data: { down: true } });
  const missed = [];
  for (const id of paymentIds) missed.push(await charge(request, id));
  await request.post('/test/endpoint', { data: { down: false } });
  return { anchor: anchor.id, missed };
}
const backfill = (request: APIRequestContext, endingBefore: string) =>
  request.post('/admin/backfill', { data: { endingBefore } });

test('events missed during an outage are recovered by the backfill', async ({ request }) => {
  const ids = [uid(), uid(), uid()];
  const { anchor, missed } = await outage(request, ids);
  for (const m of missed) expect(m.attempts).toEqual([503]);          // the outage really happened

  expect((await backfill(request, anchor)).ok()).toBeTruthy();
  for (const id of ids) expect(await ledger(request, id)).toHaveLength(1);
});

test('running the backfill twice moves money once', async ({ request }) => {
  const id = uid();
  const { anchor } = await outage(request, [id]);
  await backfill(request, anchor);
  await backfill(request, anchor);                                    // operator runs it again
  expect(await ledger(request, id)).toHaveLength(1);
});

test('an automatic retry after the backfill gets 200 and no second movement', async ({ request }) => {
  const id = uid();
  const { anchor, missed } = await outage(request, [id]);
  await backfill(request, anchor);
  const retry = await (await request.post(`/psp/test/retry/${missed[0].id}`)).json();
  expect(retry.status).toBe(200);                                     // anything else = more retries for days
  expect(await ledger(request, id)).toHaveLength(1);
});

test('backfill and automatic retry at the same moment move money once', async ({ request }) => {
  const id = uid();
  const { anchor, missed } = await outage(request, [id]);
  await Promise.all([backfill(request, anchor), request.post(`/psp/test/retry/${missed[0].id}`)]);
  // both finished; check it stays at one, not just "was one at some point"
  for (let i = 0; i < 5; i++) {
    expect(await ledger(request, id)).toHaveLength(1);
    await new Promise((r) => setTimeout(r, 50));
  }
});
```

`playwright.config.ts` starts the service with `webServer: { command: 'node server.mjs', port: 3200 }` and runs with `workers: 1`, because the outage switch is shared state; each test still uses its own payment ids.

| Piece | Why | Doc |
|---|---|---|
| `outage()` returns the anchor | the backfill window starts after the last event that **was** delivered, as with `ending_before` in the Stripe guide | [process undelivered events](https://docs.stripe.com/webhooks/process-undelivered-events) |
| `expect(m.attempts).toEqual([503])` | proves the test created a real gap; without it a passing test might never have exercised the backfill | – |
| `Promise.all([backfill(), retry()])` | the two writers the docs warn about, at the same moment | – |
| the loop at the end of the last test | a "stays at" check: one read of the ledger can pass before a late second write lands | – |
| `webServer.port` | starts the service before the tests; `port` because the service has no health URL | [webServer](https://playwright.dev/docs/test-webserver) |

## Run results (4 Dec 2026, Playwright 1.65.2, Node 24)

| Test | unsafe service | safe service |
|---|---|---|
| events missed during an outage are recovered | passes | passes |
| running the backfill twice moves money once | **fails**: ledger length **2**, the same event id twice | passes |
| retry after the backfill gets 200, no second movement | **fails**: status **409**, expected 200 | passes |
| backfill and retry at the same moment move money once | **fails**: ledger length **2**, the same event id twice | passes |

The safe service passed all four in three runs in a row. The unsafe service passes the first test, the one most teams write. Recovery "works" until someone runs it a second time or a retry lands at the same time. The 409 failure costs no money in the test, but in production it keeps the provider retrying an event that was already handled.

## Design notes

- **One idempotency guard for both paths.** The webhook handler and the backfill must call the same "claim this event id" step. A backfill that skips the check because "these events were never delivered" is the bug in the unsafe mode: by the time it runs, a retry may have delivered them.
- **The claim must be atomic.** Check-then-insert with anything in between (an `await`, a network call, a separate transaction) lets two writers both pass the check. In a database, use a unique key on the event id (`INSERT … ON CONFLICT DO NOTHING` and check the row count) in the same transaction as the ledger write.
- **"Processing" can get stuck.** If the worker crashes between `mark_as_processing` and `mark_as_processed`, every later delivery skips the event and it is never applied. The Stripe guide does not cover this; a common answer is a claim timeout after which another writer may take the event over. Add a test: claim, kill the worker, wait past the timeout, retry, and expect exactly one movement.
- **Answer known events with 2xx.** The docs are explicit that manually processed events stay "undelivered" for the provider. Only a 2xx stops the retry schedule.
- **Anchor choice is a test input.** Run the backfill with an anchor one event too early: the event before the outage is listed again and must be skipped. With an anchor one event too late, the first missed event is lost; that one only a reconciliation against the provider's objects can catch.
- **The 30-day limit.** Events older than 30 days are not listed. A long-unnoticed outage needs a different recovery path, such as re-reading the payment objects themselves; that path needs the same idempotency guard.

## Exercise

1. Build the service (merchant endpoint, fake PSP with List Events and a retry trigger) and run the four tests in unsafe mode. Confirm the three failures above.
2. Add the atomic claim and the 200-for-known-events rule; confirm all four pass three runs in a row.
3. Add the stuck-"processing" test from the design notes with a 1-second claim timeout.
4. Add a test with an anchor one event too early and assert the pre-outage payment still has one ledger entry.
5. Put a `payment.refunded` event for the same payment into the outage window after `payment.succeeded`, backfill, and assert both the ledger and the final status (see the ordering test in the webhook note).

## Sources
- [Stripe: Process undelivered events](https://docs.stripe.com/webhooks/process-undelivered-events) (List Events parameters, chronological order with `ending_before`, guarding against double processing, answering automatic retries with 200)
- [Stripe API: List all events](https://docs.stripe.com/api/events/list) (events going back up to 30 days)
- [Stripe: Receive Stripe events in your webhook endpoint](https://docs.stripe.com/webhooks) (automatic retries for up to three days in live mode; manual resend)
- [Playwright: APIRequestContext](https://playwright.dev/docs/api/class-apirequestcontext)
- [Playwright: web server](https://playwright.dev/docs/test-webserver)
- Related note: [Testing payment webhooks: duplicates, out-of-order events and signatures](Testing%20payment%20webhooks%20-%20duplicates%2C%20out-of-order%20events%20and%20signatures.md)
