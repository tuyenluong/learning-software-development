---
Creation_date: 2026-12-11 22:45
Modification_date: Friday 11th December 2026 22:45:00
Indexes:
  - "[[permanent_notes]]"
  - "[[QA_Automation]]"
  - "[[Playwright]]"
Source: docs (bhub seamless wallet API, Beexar FAQ, Hub88 wallet API; Playwright 1.66 release notes and test-retries docs)
---

----
# Wallet debits, retries and rollbacks: testing timeouts and partial failures

> **Source type: official docs**, checked 2026-12-11 against the [bhub seamless wallet API](https://bhubsystems.com/docs/api/seamless-wallet/), the [Beexar FAQ](https://docs.beexar.com/guides/faq/), the [Hub88 wallet API](https://docs.hub88.io/developer-docs/operator-api-reference/wallet-api) and **Playwright 1.66.0**. The tests below were run against a small local wallet service in two modes (unsafe: no transaction-id check, and a rollback of an unknown transaction is an error; safe: the transaction id is the idempotency key, and a rollback of an unknown transaction leaves a tombstone). Builds on [Concurrent debit tests with k6: lost updates and double spends](Concurrent%20debit%20tests%20with%20k6%20-%20lost%20updates%20and%20double%20spends.md) and [Recovering missed webhooks: backfill without double-processing](Recovering%20missed%20webhooks%20-%20backfill%20without%20double-processing.md).

## Why this matters

A game provider, payment partner or any upstream system calls a wallet to **debit** (bet), **credit** (win) and **roll back**. The hard case is a **timeout**: the caller gave up, but the wallet may already have committed the debit. The caller then either retries the debit or sends a rollback, and network timing can deliver the rollback **before** the original debit. Each path can move money twice or not at all.

Job postings now name these cases. One QC posting asks for automated tests of "wallet operations (debit, credit, rollback)", "idempotency and duplicate request handling", "concurrency and race-condition scenarios" and mocks with "timeouts, retries, partial failures, and network instability" ([QA job market 2026-12-11](../../job-market/qa-engineer/job-market-2026-12-11.md)).

What the wallet specs say:

| Fact from the docs | Consequence | What to test |
|---|---|---|
| "`tx_id` is the idempotency key"; "a repeat with the same `tx_id` and identical body MUST return the original outcome with the CURRENT balance" ([bhub](https://bhubsystems.com/docs/api/seamless-wallet/)); "an action with same `transaction_uuid` shouldn't be processed more than once" ([Hub88](https://docs.hub88.io/developer-docs/operator-api-reference/wallet-api)) | a retried debit must not debit again, and must still answer OK | debit times out after commit, retry with the same id → one debit |
| "The same `tx_id` with a different body MUST return `DUPLICATE_CONFLICT`" ([bhub](https://bhubsystems.com/docs/api/seamless-wallet/)) | an id reused with another amount is a bug upstream, not a new bet | same id, new amount → conflict, no movement |
| "`rollback` of a transaction the operator never saw MUST return `OK` and remember the target `ref_tx_id` (tombstone), so a late-arriving original is refused" ([bhub](https://bhubsystems.com/docs/api/seamless-wallet/)); "Create a tombstone … Return a successful response (HTTP 200), not an error" ([Beexar](https://docs.beexar.com/guides/faq/)) | a 404 for an unknown rollback looks correct, but the late debit then goes through and the player loses money | rollback first, debit second → balance unchanged, debit refused |
| A repeated rollback: "Return the original response" ([Beexar](https://docs.beexar.com/guides/faq/)) | rollbacks are retried too | rollback delivered twice → one refund |
| Debit "timeout ~3 s, NOT retried; bhub sends `rollback` instead"; win and rollback get retries for up to 72 h ([bhub](https://bhubsystems.com/docs/api/seamless-wallet/)); Hub88 retries a network failure "3 times with 1 sec of timeout", then "the bet may be rolled back" ([Hub88](https://docs.hub88.io/developer-docs/operator-api-reference/wallet-api)) | providers differ: some retry the debit, some roll it back, some do both | test both paths, and both at once |

## The service under test (excerpt)

`POST /wallet/debit|credit|rollback` take `{ player, txId, amount, refTxId }`. A test-only header `x-test-delay-ms` makes the **answer** slow after the write has committed, which is how a timeout after commit looks to the caller.

```javascript
// MODE=safe: check and record in one synchronous step, before any await
// (in a database: unique key on tx_id in the same transaction as the ledger row)
function handle(path, b) {
  const req = { type: path, player: b.player, amount: b.amount ?? 0, ref: b.refTxId };
  if (MODE === 'safe') {
    const seen = txs.get(b.txId);
    if (seen) {
      if (!same(seen, req)) return [409, { status: 'DUPLICATE_CONFLICT' }];
      return [200, { ...seen.response, balance: balances.get(b.player) }]; // original outcome, current balance
    }
    if (tombstones.has(b.txId)) return [200, { status: 'TRANSACTION_ROLLED_BACK' }];
  }
  if (path === 'rollback') {
    const target = txs.get(b.refTxId);
    if (!target) {
      if (MODE === 'unsafe') return [404, { status: 'TRANSACTION_NOT_FOUND' }];
      tombstones.add(b.refTxId);                 // a late original will be refused
    } else if (!(MODE === 'safe' && target.rolledBack)) {
      refund(target); target.rolledBack = true;
    }
  } else {
    move(b.player, path, b.txId, path === 'debit' ? -b.amount : b.amount);
  }
  txs.set(b.txId, { ...req, response: { status: 'OK' } });
  return [200, { status: 'OK', balance: balances.get(b.player) }];
}
// after handle(): if (header x-test-delay-ms) await sleep(ms); then send the answer
```

## The tests (Playwright Test, TypeScript)

```typescript
import { test, expect, APIRequestContext } from '@playwright/test';

const uid = (p: string) => `${p}_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`;

async function newPlayer(request: APIRequestContext, balance = 1000) {
  const player = uid('pl');
  await request.post('/test/player', { data: { player, balance } });
  return player;
}
const state = async (request: APIRequestContext, player: string) =>
  (await (await request.get(`/wallet/player/${player}`)).json()) as { balance: number; ledger: { type: string }[] };
const debit = (request: APIRequestContext, player: string, txId: string, amount = 100, opts = {}) =>
  request.post('/wallet/debit', { data: { player, txId, amount, roundId: 'r1' }, ...opts });
const rollback = (request: APIRequestContext, player: string, refTxId: string) =>
  request.post('/wallet/rollback', { data: { player, txId: uid('rb'), refTxId } });

// The caller gives up after 300 ms; the wallet commits first and answers after 1 s.
async function debitThatTimesOut(request: APIRequestContext, player: string, txId: string) {
  const err = await debit(request, player, txId, 100, { timeout: 300, headers: { 'x-test-delay-ms': '1000' } })
    .then(() => null, (e: Error) => e);
  expect(err?.message).toContain('Timeout');          // the caller really saw a timeout
}

test('a debit retried after a timeout moves money once', async ({ request }) => {
  const player = await newPlayer(request);
  const txId = uid('bet');
  await debitThatTimesOut(request, player, txId);
  const retry = await debit(request, player, txId);    // same tx id, same body
  expect((await retry.json()).status).toBe('OK');
  expect((await state(request, player)).balance).toBe(900);
});

test('a rollback after a timed-out debit returns the money', async ({ request }) => {
  const player = await newPlayer(request);
  const txId = uid('bet');
  await debitThatTimesOut(request, player, txId);
  expect((await rollback(request, player, txId)).status()).toBe(200);
  expect((await state(request, player)).balance).toBe(1000);
});

test('a rollback that arrives before its debit blocks the late debit', async ({ request }) => {
  const player = await newPlayer(request);
  const txId = uid('bet');
  const rb = await rollback(request, player, txId);      // the rollback overtakes the debit
  expect(rb.status()).toBe(200);
  await debit(request, player, txId);                     // the original debit finally arrives
  const s = await state(request, player);
  expect(s.balance).toBe(1000);
  expect(s.ledger.filter((e) => e.type === 'debit')).toHaveLength(0);
});

test('a rollback delivered twice refunds once', async ({ request }) => {
  const player = await newPlayer(request);
  const txId = uid('bet');
  await debit(request, player, txId);
  const body = { player, txId: uid('rb'), refTxId: txId };
  await request.post('/wallet/rollback', { data: body });
  await request.post('/wallet/rollback', { data: body });  // retry of the same rollback
  expect((await state(request, player)).balance).toBe(1000);
});

test('the same tx id with a different amount is refused', async ({ request }) => {
  const player = await newPlayer(request);
  const txId = uid('bet');
  await debit(request, player, txId, 100);
  const clash = await debit(request, player, txId, 250);
  expect(clash.status()).toBe(409);
  expect((await state(request, player)).balance).toBe(900);
});

test('retry and rollback at the same moment leave the balance whole', async ({ request }) => {
  const player = await newPlayer(request);
  const txId = uid('bet');
  await debitThatTimesOut(request, player, txId);
  await Promise.all([debit(request, player, txId), rollback(request, player, txId)]);
  for (let i = 0; i < 5; i++) {                           // "stays at", not "was at once"
    expect((await state(request, player)).balance).toBe(1000);
    await new Promise((r) => setTimeout(r, 50));
  }
});
```

`playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';
export default defineConfig({
  testDir: './tests',
  // Playwright 1.66: retry only when the error looks like infrastructure, never on a failed money assertion
  retries: [
    { count: 0 },
    { count: 2, condition: /ECONNRESET|ECONNREFUSED|socket hang up/ },
  ],
  use: { baseURL: 'http://localhost:3300' },
  webServer: { command: `MODE=${process.env.MODE || 'safe'} node server.mjs`, port: 3300 },
});
```

| Piece | Why | Doc |
|---|---|---|
| `{ timeout: 300 }` on one request + `x-test-delay-ms` | a timeout **after** commit: the write happened, the caller does not know | [APIRequestContext](https://playwright.dev/docs/api/class-apirequestcontext) |
| `expect(err?.message).toContain('Timeout')` | proves the test produced the timeout; without it the retry test might never exercise the retry path | – |
| rollback sent before the debit | the arrival order the tombstone rule exists for | [bhub](https://bhubsystems.com/docs/api/seamless-wallet/), [Beexar](https://docs.beexar.com/guides/faq/) |
| new player per test | each test owns its balance, so tests can run in parallel | – |
| `retries` as a list of rules | retries a crashed connection, not a wrong balance; a money test that "passes on retry" hides a double debit | [test retries](https://playwright.dev/docs/test-retries), [1.66 release](https://github.com/microsoft/playwright/releases/tag/v1.66.0) |

## Run results (11 Dec 2026, Playwright 1.66.0, Node 24)

| Test | unsafe service | safe service |
|---|---|---|
| debit retried after a timeout moves money once | **fails**: balance **800**, expected 900 | passes |
| rollback after a timed-out debit returns the money | passes | passes |
| rollback before its debit blocks the late debit | **fails**: rollback status **404**, expected 200 | passes |
| rollback delivered twice refunds once | **fails**: balance **1100**, expected 1000 | passes |
| same tx id with a different amount is refused | **fails**: status **200**, expected 409 | passes |
| retry and rollback at the same moment leave the balance whole | **fails**: balance **900**, expected 1000 | passes |

The safe service passed all six in three runs in a row. The unsafe service passes only the second test, the one most teams write first: "timeout, then rollback, money is back". In unsafe mode every failed test ran **once** (the JSON reporter shows one result per test), because the assertion errors do not match the retry rule. A test that throws `socket hang up` was retried twice, as configured.

## Design notes

- **The transaction id is the idempotency key; the request id is not.** Each retry may carry a new request id or a refreshed session token. Compare business fields only (player, amount, type, reference) when deciding "same request" or "conflict", as the bhub spec does.
- **Return the original outcome with the current balance.** A retry answered with an error makes the caller roll back a debit that actually succeeded, or retry forever.
- **Unknown rollback = 200 + tombstone.** The 404 is the bug that costs the most here: the rollback is "rejected", the late debit is accepted, and nobody refunds it. Keep tombstones at least as long as the caller can retry (bhub asks operators to keep transaction ids for at least 180 days).
- **Atomic check and record.** In this service the check and the record run in one synchronous step. In a database the same rule is a unique key on the transaction id, written in the same transaction as the ledger row; check-then-insert with a gap lets the retry and the rollback both pass.
- **Rollback of a win may make a balance negative.** Beexar says to process it anyway ("the financial integrity of the round takes priority"). If the wallet refuses with "insufficient funds", the round stays inconsistent. Worth a test.
- **Test-runner retries are part of the test design.** With a plain `retries: 2`, a race-dependent failure can pass on the second attempt and show up as "flaky" instead of failed. Playwright 1.66's conditional retries keep retries for infrastructure errors only.

## Exercise

1. Build the wallet service and run the six tests in unsafe mode. Confirm the five failures above.
2. Add the transaction-id check, the conflict rule and the tombstone; confirm all six pass three runs in a row.
3. Add a `credit` (win) for a round, roll it back with the player's balance below the win amount, and decide (and assert) what the wallet should do.
4. Replace the in-memory maps with PostgreSQL: a unique key on `tx_id`, the ledger row in the same transaction, and run the "retry and rollback at the same moment" test 50 times with `--repeat-each=50`.
5. Change the retry rule to `retries: 2` without a condition, break the safe service so the race test fails about half the time, and compare what the HTML report shows with and without the condition.

## Sources
- [bhub: Seamless Wallet API](https://bhubsystems.com/docs/api/seamless-wallet/) (idempotency contract, conflict on a different body, rollback of an unseen transaction with a tombstone, retry policy)
- [Beexar: FAQ](https://docs.beexar.com/guides/faq/) (rollback before the original action, duplicate rollbacks, rollback with insufficient funds)
- [Hub88: Wallet API](https://docs.hub88.io/developer-docs/operator-api-reference/wallet-api) (transaction ids processed once, retry on network failure, rollback by reference transaction)
- [Playwright 1.66.0 release notes](https://github.com/microsoft/playwright/releases/tag/v1.66.0) (conditional retries, deferred retry strategy)
- [Playwright: test retries](https://playwright.dev/docs/test-retries)
- [Playwright: APIRequestContext](https://playwright.dev/docs/api/class-apirequestcontext)
- Related notes: [Concurrent debit tests with k6: lost updates and double spends](Concurrent%20debit%20tests%20with%20k6%20-%20lost%20updates%20and%20double%20spends.md), [Recovering missed webhooks: backfill without double-processing](Recovering%20missed%20webhooks%20-%20backfill%20without%20double-processing.md)
