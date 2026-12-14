# Task 1 — Local Fund Transfer: Test Design and Risk Coverage

## How I approached this

My goal is to protect the customer's money. Three rules guide every choice:

- No one pays twice.
- No transfer goes over a limit.
- No money moves without the customer's approval.

The acceptance criteria describe the happy path well. The gaps are in limits, fees and failures, so that is where my questions and tests focus. Money rules are tested at the API, because the server must block a bad request even if the app is bypassed. No currency is given, so amounts are in local currency with 2 decimals.

**Test setup I need**

| What I need | Used by |
| --- | --- |
| Test environment with a core banking sandbox and access to the ledger | All cases |
| A stub (for example WireMock) to make core banking or SMS fail or time out on purpose | TC10, TC11, TC12 |
| A test hook to read OTPs without a real phone | Automation |
| Fee configuration I can change | TC05, TC06 |
| Control of the server clock | TC03 |
| Two devices logged in as the same customer | TC04 |
| A proxy tool (Burp Suite or Charles) to change requests | TC08 |
| Test customers with known balances and used limits | All cases |

**Tools:** RestAssured (API tests), Postman with Newman (smoke checks), Appium (mobile app).

## 1.1 Questions and assumptions

These 8 questions cover the gaps that can cost money or break security. If I get no answer, I test against my assumption and ask the Product Owner to confirm it in writing.

| # | Question | Why it matters | My assumption |
| --- | --- | --- | --- |
| Q1 | Does "local" mean our bank only, or other local banks too? | A transfer to another bank can fail after we debit the customer. That needs a reversal. | Both. Other-bank transfers can fail later and must be reversed. |
| Q2 | Is the fee added on top of the amount or taken from it? Does it count toward the limits? Is it shown before the OTP? | A 10,000 transfer plus a fee may pass or fail depending on this. The customer must see the fee before paying. | Fee is added on top. Limits use the amount only. Balance must cover amount + fee. Fee is shown before the OTP. |
| Q3 | Is exactly 10,000 allowed? What is the minimum? How many decimals? | All boundary tests depend on this. | 10,000.00 is allowed. Minimum 1.00. Two decimals only. |
| Q4 | What does "daily" mean: calendar day or last 24 hours? Which time zone? Per customer or per account? Do failed transfers count? | This is the most unclear rule. A wrong reset lets people go over the limit, or blocks them wrongly. | Calendar day, bank time zone, per customer. Failed and reversed transfers do not count. |
| Q5 | How long is the OTP valid? How many wrong tries? Is it tied to this exact transfer? | Weak OTP rules allow fraud. If the OTP is not tied to the details, someone can change the transfer after approval. | Valid 3 minutes, 3 tries, used once, tied to amount, beneficiary and source account. |
| Q6 | If the app times out or the customer taps twice, what stops a second debit? | This is the highest risk: the money may already be gone, and the customer pays again. | Each transfer has a unique request ID. A repeat returns the first result. The customer sees "processing", not "failed". |
| Q7 | If a transfer fails or is reversed after the debit, are the amount and the fee both returned? Is the daily limit given back, and for which day if the reversal arrives after midnight? Can the customer cancel a pending transfer? What does the error say? | AC6 only says "an error message". A reversal that misses the fee or the limit costs the customer money or blocks their next transfer. | Full automatic refund of amount and fee. The limit is given back to the day of the original transfer, so a next-day reversal does not add to today's limit. A pending transfer cannot be cancelled by the customer. The message says the money was returned. |
| Q8 | If the SMS fails, is the transfer still successful? | The SMS must never undo a real transfer. | Transfer stands. SMS is retried. Account numbers in the SMS are masked. |

**Lower-priority questions:** which source accounts are allowed (frozen, dormant, joint), rules for the purpose note, and cut-off times for other-bank transfers.

## 1.2 Risk assessment

The highest risk is paying twice, because the customer loses real money and it is hard to notice. The 5 risks below are ranked by money at risk and how hard the problem is to detect.

| Risk | What can go wrong | Impact on customer | Impact on bank | Impact on us (delivery partner) | Tested by |
| --- | --- | --- | --- | --- | --- |
| R1 Paying twice | A timeout or double tap makes the server process the same transfer twice. | Loses money; other payments may bounce. | Refunds, manual checks, complaints to the regulator. | Critical incident, urgent hotfix, possible contract penalties. | TC09, TC10 |
| R2 Going over the limits | Two transfers sent at the same moment both pass the limit check. The limit is checked only in the app. The daily reset uses the wrong time. | A stolen account can be emptied faster. | Fraud losses; breaks the bank's risk controls. | Seen as a basic design failure; audit findings. | TC02, TC03, TC04 |
| R3 Transfer without real approval | The OTP is skipped, reused or guessed. The amount or beneficiary is changed after the OTP. Another customer's account is used. | Money sent without consent. | Fraud liability; security incident. | Security finding; loss of trust. | TC07, TC08 |
| R4 Money stuck after a failure or reversal | The customer is debited but the beneficiary is not credited, and no refund happens. A reversal returns the amount but not the fee, or does not give back the daily limit. Or the SMS fails and the transfer is wrongly rolled back. | Money missing; cannot prove payment; blocked from sending again today. | Daily ledger does not balance; support costs. | Escalation to the client's management. | TC07, TC10, TC11, TC12 |
| R5 Wrong or hidden fee | The fee is wrong for some amounts, not shown before the OTP, or pushes the balance below zero. | Pays more than agreed, or goes overdrawn. | Small errors add up over many transfers; regulator complaints. | Rework on a very visible feature. | TC05, TC06 |

## 1.3 Test cases

One case covers the normal journey; the other 11 protect money, limits and security. Unless a case says otherwise, the fee is a flat 10.00.

| ID | What we test | Preconditions | Steps | Expected result |
| --- | --- | --- | --- | --- |
| TC01 | Successful transfer (happy path) | Balance 5,000.00. Beneficiary registered and active. | Send 1,000.00 with a note. Enter the correct OTP. | Fee 10.00 and total 1,010.00 shown before the OTP. Balance becomes 3,990.00. Beneficiary gets 1,000.00. One reference number. Confirmation screen shows all details. One SMS with the account number masked. |
| TC02 | Amount checks and the 10,000 limit | A new customer for each amount. Balance 25,000.00. | Send through the API: 0.99, 1.00, 10,000.00, 10,000.01, 0, -50, 100.555. | 1.00 and 10,000.00 are accepted. All others are rejected by the server. No OTP sent, nothing debited. |
| TC03 | Daily limit: total and reset | Already sent 15,000.00 today. One failed and refunded transfer of 3,000.00. | Send 5,000.00, then 1.00. Then try 1.00 at 23:59:59 and again at 00:00:01. | 5,000.00 passes (used = 20,000.00; the failed one does not count). 1.00 is rejected: "daily limit reached". At 23:59:59 rejected; at 00:00:01 accepted. |
| TC04 | Two transfers at the same time | Used today: 12,000.00. Same customer on two devices. | Confirm 6,000.00 on both at the same moment. Repeat 20 times. | Every time, only one passes. Used never goes above 20,000.00. |
| TC05 | Balance must cover amount + fee | Run 1: balance 1,009.99. Run 2: balance 1,010.00. | Send 1,000.00 in each run. | Run 1: rejected before the OTP, nothing debited. Run 2: passes, balance 0.00. |
| TC06 | Fee is correct | Fee rules loaded (flat, percentage, slabs). | Send amounts at each fee edge. Change the fee rules in the middle of a transfer. | Fee shown = fee charged = fee rule. The customer never pays a fee they did not see. |
| TC07 | Wrong, expired or reused OTP, and cancelling before confirming | A 500.00 transfer waiting for the OTP. Balance 2,000.00, used today 0.00. | Try: wrong OTP 3 times; expired OTP; an old OTP; an OTP from another transfer. Then start a new 500.00 transfer and press **Cancel** on the OTP screen. | All rejected, nothing debited. After 3 wrong tries the transfer is cancelled. After Cancel: balance still 2,000.00, no hold on the available balance, used limit still 0.00, no SMS, and the cancelled attempt is not shown as a transfer in history. |
| TC08 | Request changed after the OTP (security) | Valid OTP for 500.00 to beneficiary B1. Another customer's account exists. | Use a proxy to change the amount, the beneficiary, or the source to another customer's account. | All rejected. Nothing debited. Logged as a security event. The error shows no private data. |
| TC09 | Double tap / same request twice | A 500.00 transfer at the OTP step. | Double tap Confirm. Send the same request twice through the API. | One debit of 510.00, one reference, one SMS. |
| TC10 | Timeout after the debit | Core banking stub replies too late. | Confirm 500.00. The app times out. The customer tries again. | App shows "processing" with a reference, not "failed". No second debit. Final status shown later. Balance matches the ledger. |
| TC11 | Reversal after debit: same day and next day | Beneficiary's bank rejects the credit (or the account is frozen). Balance 2,000.00, used today 5,000.00. | (a) Send 500.00; the reject comes back the same day. (b) Send 500.00 at 23:50; the reject comes back after midnight. | (a) 500.00 + 10.00 fee returned; balance 2,000.00; used limit back to 5,000.00; history shows the debit and the reversal under one reference; clear message "transfer failed, money returned"; no success SMS. (b) Amount and fee returned; yesterday's usage is corrected, and **today's limit is unchanged** (the reversal does not give extra limit today). |
| TC12 | SMS service down | SMS stub returns an error. OTP read through the test hook. | Send 500.00. Then restore the SMS service. | Transfer succeeds and is not rolled back. SMS is sent when the service is back. |

**Note on TC12:** if the OTP and the confirmation SMS use the same SMS service, an outage blocks the OTP first. I would raise this with the team.

## 1.4 Coverage decisions

### What I chose not to cover

I left these out because they carry little money risk, belong to another feature, or need a different kind of testing.

- **Screen design, device list, accessibility:** low money risk; covered in a separate UI and device test round.
- **Adding beneficiaries:** a separate feature; AC1 says the beneficiary is already registered.
- **Purpose note rules:** optional field, low risk; one quick exploratory check is enough.
- **Performance and load:** needs its own test plan. I would still raise it, because limit checks under heavy load link to R2.
- **Foreign currency, scheduled transfers, biometrics:** not in the requirement.
- **Back-office fraud and regulatory reports:** not part of the customer-facing feature.

### Automated or manual

My rule: money rules go into automated API tests, because they are fast, stable and run on every build. Mobile UI tests stay few, because they are slow and break easily. Manual testing is for things that need a person, a real phone or a real network.

| How | Tool | Cases | Why |
| --- | --- | --- | --- |
| Automated API tests (every build) | RestAssured | TC02–TC07, TC09–TC12 | Clear pass or fail, many data rows, and TC04 needs parallel requests |
| Automated smoke check (after each deployment) | Postman + Newman | TC01 (API flow), TC02 (10,000.00 and 10,000.01) | Quick proof that the main flow and limit work |
| Automated mobile test (nightly) | Appium | TC01 on Android and iOS | Proves the real journey works, without many slow UI tests |
| Manual | — | TC08 first run; double tap on a real phone (TC09); airplane mode at the moment of Confirm (TC10); SMS text (TC12); first look at TC01 screens | Needs human judgement, a real phone or a real network. TC08 moves to the API suite after the first run. |

### Safe to release when

1. All 12 cases pass in a production-like environment, and the API tests are green.
2. Every question in 1.1 is answered, or the Product Owner has accepted my assumption in writing.
3. No open critical or high defects (money lost, limit bypass, security gap, wrong fee).
4. The money adds up for all test transfers: total debited = total credited + fees + refunds.
5. Monitoring and alerts are live for failed, pending and refunded transfers.
6. The feature is behind a feature flag, starts with a small pilot group (for example bank staff), and can be switched off quickly.

In the first week after go-live, I would check the daily money totals and pending transfers before opening the feature to all customers.
