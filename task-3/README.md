# Task 3 — API Testing

## Part A — FX rates collection

### Provider used
**https://open.er-api.com/v6/latest/{BASE}** (ExchangeRate-API, open access, no key). I did not use the backup. The two providers return different shapes and errors, so this collection is written only for this one.

What I saw from this API before writing the tests:

| Request | What comes back |
|---|---|
| `/latest/USD` | `result: "success"`, `base_code: "USD"`, 166 currencies in `rates`, `time_last_update_unix`, `time_next_update_unix`, `time_eol_unix: 0`. USD→SAR = 3.75, USD→AED = 3.6725 |
| `/latest/usd` (lowercase) | Accepted. `base_code` comes back as `"USD"` |
| `/latest/XYZ` (unknown code) | **HTTP 200** with JSON body `{"result":"error","error-type":"unsupported-code"}` |
| `/latest/US1` (malformed code) | **HTTP 404** with the web server's HTML page (`404 Not Found` / nginx), not JSON |

**How I found the real error behaviour.** My first version of request 04 expected a 4xx status for `XYZ`, because that is what a well-designed API would return. The first real run failed on exactly those 2 assertions: the API returned **200**. I then changed the tests to assert what the API really does, and kept my view on it for the section "Is this provider's behaviour good enough for a banking app?" below. The two error statuses are environment variables (`expectedErrorStatus` = 200, `malformedExpectedStatus` = 404), so they can change if the provider changes.

**Real run (10 Dec 2026, Newman 6.2.3, final version):** 6 iterations, 15 requests, 99 assertions, 0 failed. Average response time 192 ms (148–753 ms). Full output: `newman-final-run.txt`.

### Files

| File | What it is |
|---|---|
| `fx-rates.postman_collection.json` | The collection (5 requests) |
| `fx-rates.postman_environment.json` | Environment: URL, time limit, tolerances, negative codes |
| `rates-data.csv` | 6 base currencies: USD, EUR, GBP, SAR, AED, PKR |
| `newman-first-run.txt` | My first real run: 98 checks, 2 failed (the `XYZ` status) |
| `newman-final-run.txt` | Final run after fixing the tests: 99 passed, 0 failed |

### How to run
```
newman run fx-rates.postman_collection.json \
  -e fx-rates.postman_environment.json \
  -d rates-data.csv
```
In the Postman app: import all three files, open the Collection Runner, and select `rates-data.csv` as the data file. Requests 03–05 are skipped after the first iteration, which needs Postman 10+ or Newman 6.1+.

### How the collection is built
- **Data-driven:** each CSV row gives `baseCurrency`, the `targetCurrencies` that must be present, and one `pairCurrency` with a sane range (`pairMin`, `pairMax`). Requests 01–02 run once per row. No request is copied.
- **No hard-coded values:** the URL, response time limit, freshness limit, tolerance and negative codes are environment variables. Collection variables hold defaults, so a single request also works without the data file.
- **Negative and input cases run once:** they don't depend on the base currency.

### What the assertions check, and why

| Request | Assertion | Why it matters for a banking app |
|---|---|---|
| 01 | Status 200, Content-Type JSON | Basic contract |
| 01 | Response time below `maxResponseTimeMs` (2000 ms) | The rate is shown while the customer waits on the transfer screen |
| 01 | JSON schema: required fields, `result` = "success", 3-letter upper-case codes, every rate a number > 0, at least 100 currencies | Catches a changed or partial response before it reaches the app |
| 01 | `base_code` equals the base we asked for | We must never show a EUR rate on a USD quote |
| 01 | Base-to-itself rate is exactly 1 | A simple sign that the table is internally correct |
| 01 | All target currencies from the data file are present | The currencies our customers send to must always be quotable |
| 01 | Every rate is positive and finite | A 0, negative or missing rate would produce a wrong amount |
| 01 | Base→pair rate is inside a sane range | Catches a wrong or swapped rate. SAR and AED are pegged to USD (3.75 and 3.6725), so their ranges are narrow |
| 01 | Last update less than `maxRateAgeHours` (48 h) ago, and next update is after last update | A stale rate means a wrong indicative quote |
| 01 | `time_eol_unix` = 0 | The provider has not marked the endpoint for shutdown |
| 02 | Round trip: (base→pair) × (pair→base) = 1 within 0.5% | See "captured value" below |
| 03 | Lowercase `usd` returns 200 with `base_code` "USD" | Documents real behaviour; our app should still send upper case |
| 04 | `XYZ` returns HTTP 200 (observed); body is JSON with `result` = "error" and `error-type` = "unsupported-code"; no `rates` or `base_code` | Proves the error is only in the body. Any client must check `result`, not just the status code |
| 05 | `US1` returns HTTP 404 (observed); body is HTML, not JSON; no rates | Proves a second, different error format exists that the client must also handle |

### The captured value, and why I chose it
Request 01 captures the **base→pair rate** (for example USD→SAR = 3.75). Request 02 then asks for rates with the pair as the base (SAR) and checks that **USD→SAR × SAR→USD ≈ 1**.

I chose this because a quote must be the same in both directions. If the two directions disagree, a customer gets a different price depending on which way the quote is calculated. That is a direct money error that a single-response test cannot find. The check also proves the two responses agree with each other, not only that each one looks valid.

### Is this provider's behaviour good enough for a banking app?
**Good:**
- Errors are clear and machine-readable (`result` and `error-type`), and an error carries no `rates`.
- Every response includes timestamps, so the app can check how old the rate is.

**Not good enough for production banking:**
- **An error comes back as HTTP 200.** A client that only checks the status code would treat "unsupported currency" as success and could show an empty or missing rate to the customer. Our integration layer must check `result` == "success" on every response. I would ask for a contract test on that adapter.
- **Two different error formats.** An unknown code gives a 200 with a JSON error; a malformed code gives a 404 HTML page from the web server. The client must handle both, and must never try to read rates from an HTML page.
- **Rates update once a day.** That is fine as a rough guide but too stale for a quote the customer acts on.
- **One mid-market rate.** There is no buy/sell price, no spread and no quote ID, so a quote cannot be locked and later honoured.
- **Rates are JSON floats** (for example 276.555355). Money maths needs exact decimals; a bank would want rates as strings with fixed precision.
- **Lowercase input is accepted.** That is harmless, but our app should normalise codes itself and not rely on the provider.
- **Free open access is rate-limited and needs attribution.** A bank needs a contracted provider with an SLA.

---

## Part B — Testing `POST /api/v1/payments`

### 3.1 Highest-risk scenarios

What makes this a money endpoint: every call can move real money once, cannot simply be undone, and must match the ledger. So I test the amount, the limits and the "nothing happened" paths before ordinary field validation.

**The amount object**
- **value:** 0, negative, missing, `null`, a string (`"1500.75"`), and scientific notation (`1.5e3`) are all rejected with 400.
- **Precision:** more decimals than the currency allows (`1500.755` SAR) is **rejected, not rounded silently**. Test currencies with 0 decimals (JPY), 2 (SAR) and 3 (KWD, BHD).
- **Exactness:** the amount stored in the ledger equals the amount sent, to the last decimal. Check large values (for example 9,999,999.99) for floating-point errors.
- **currency:** unknown code, lowercase code, and a currency that differs from the source account → 400, unless a valid `fxQuoteId` is given.
- **fxQuoteId:** expired quote, a quote for a different amount or currency, a quote used twice, and another customer's quote → all rejected. On success, the rate applied equals the quoted rate.

**Insufficient funds (402)**
- Balance exactly equal to amount + fee → success. Balance 0.01 lower → 402. **The fee must be included in the check.**
- A 402 leaves no hold, no ledger entry and no used limit.
- A 402 must not reveal the balance of an account the caller does not own.

**Limits (422)**
- Per-transaction and daily limits at the exact boundary (passes) and +0.01 (fails).
- For FX payments, the limit is checked on the converted amount, in the currency the limit is defined in.
- Failed and reversed payments do not use up the daily limit.
- **Which error wins** if a payment is both over the limit and over the balance? The order must be defined and tested.

**Concurrency**
- Parallel payments (different keys) that each fit, but together go over the balance or the limit → only the ones that fit succeed. No negative balance, no limit breach.

**Ownership and headers**
- `sourceAccountId` or `beneficiaryId` that belongs to another customer → rejected without data leakage. Note: the spec lists no 401, 403 or 404. **I would raise this gap.**
- `X-Channel` changed to a channel with higher limits → the server must not trust the header for limits or fees.
- `purposeCode` missing or invalid → 400. It is often needed for regulatory reporting.

**Response correctness**
- `fee` equals the fee configuration; `valueDate` respects cut-off times, weekends and holidays.
- `PENDING` always moves to a final state; the app must not show `PENDING` as "done".
- **503:** the caller must be able to find out whether anything happened (see 3.2).

### 3.2 Idempotency-Key

**What it is for:** the client sends a unique key with each payment. If the same request arrives again, the server returns the first result instead of making a second payment. This makes retries safe: a payment happens **at most once per key**.

**How I would test it**
1. **Same key, same body, twice** → one payment. The second call returns the same `paymentId` and `reference`. The ledger shows one debit.
2. **Same key, different body** (for example a new amount) → 409 Conflict. No new payment.
3. **Same key, two requests at the same moment** → exactly one payment. The other call gets 409 ("in progress") or the same result.
4. **Different keys, same body** → two payments. That is correct by design, but I would confirm the business wants no duplicate warning.
5. **Missing key** → 400. For a money endpoint the key should be required.
6. **Same key used by another customer** → treated as a new key, and never returns the first customer's payment.
7. **Key after its expiry time** (for example 24 h) → behaves as documented.
8. **First call failed with 400 or 402** → define whether a retry with the same key returns the stored error or is processed again, then test that rule.

**Retry after a network timeout:** the client does not know if the payment happened. It must retry with the **same key and same body**. If the first call completed, the server returns the original 201 with no second debit. If it is still running, the server returns 409, and the client checks the payment status. The client must never create a new key for a retry.

**Retry after a 503:** I would first ask whether 503 always means "nothing happened". If a 503 can come back after the debit (for example a downstream timeout), it must be treated like a timeout. In both cases the client retries with the same key and backs off, following `Retry-After` if present. The server must save the key before calling downstream systems.

**Test:** inject failures at three points — before the debit, after the debit but before core banking replies, and after success but before the response. Retry each with the same key. Every case must end with exactly one debit and one consistent final status.

### 3.3 Verifying that the money actually moved
*(The question was cut off; I read it as "verify that the money actually moved correctly".)*

A `201` only says the request was accepted. I would check the money itself:

1. **Ledger:** one debit on the source account for the amount plus one fee entry, and the matching credit (beneficiary, settlement or suspense account). In double-entry, debits = credits.
2. **Balances:** source balance before − after = amount + fee. For `PENDING`, the available balance drops (a hold) even if the booked balance has not yet.
3. **Destination:** an internal beneficiary is credited the right amount, or an outgoing payment message is created with the same amount, currency and reference.
4. **FX:** converted amount = value × the quoted rate, using the agreed rounding rule; the quote is marked as used.
5. **Final status:** `PENDING` becomes `COMPLETED` or `FAILED` within the agreed time. On failure, amount and fee are fully returned and the daily limit is restored.
6. **One reference everywhere:** API response, ledger, statement, SMS and outgoing message.
7. **Error paths leave nothing behind:** after 400, 402, 409 or 422 there are no ledger entries, no holds and no messages.
8. **Reconciliation:** end-of-day totals from the payments service = ledger = settlement report.

**How:** read-only ledger or account APIs (or database queries in test), plus checks on the message queue. I would build these as post-condition checks in the automated API suite, so every payment test checks the money, not just the status code.
