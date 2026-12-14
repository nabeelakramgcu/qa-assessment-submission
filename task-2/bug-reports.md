# Task 2 — Exploratory Testing & Bug Reporting (ParaBank)

| | |
|---|---|
| **Site used** | https://parabank.parasoft.com/parabank/index.htm (primary site; it was reachable on the test date) |
| **Test date** | 08 Dec 2026 |
| **Browser / OS** | Chrome [fill in version] on macOS [fill in version] |
| **Time spent** | About 25 minutes |

**Summary**

| ID | Title | Severity | Priority |
|---|---|---|---|
| BUG-01 | Negative amount in Transfer Funds moves money in the reverse direction | High | P1 |
| BUG-02 | Transfer Funds lets an account send more than its available balance | Critical | P1 |

---

## 2.1 Bug reports

### BUG-01 — Transfer Funds accepts a negative amount and moves money in the reverse direction (out of the "To" account, into the "From" account)

| Field | Detail |
|---|---|
| **Module** | Transfer Funds |
| **Environment** | See the table at the top |
| **Preconditions** | 1. Register a new user and log in. The new user gets one CHECKING account; call it **A**. 2. Click **Open New Account**, choose CHECKING, fund it from A, and click **Open New Account**. Call the new account **B**. |
| **Test data in my run** | A = `13677`, balance $485.50. B = `13788`, balance $30.00. |

**Steps to reproduce**
1. Click **Accounts Overview**. Write down the balances of A and B.
2. Click **Transfer Funds**.
3. In **Amount**, enter `-20`.
4. In **From account #**, select A. In **to account #**, select B.
5. Click **Transfer**.
6. Click **Accounts Overview** and compare the balances with step 1.
7. Click account A, then account B, to see each **Account Activity**.

**Actual result**
- The page says: "Transfer Complete! -$20.00 has been transferred from account #13677 to account #13788."
- A (From) goes **up** by $20: $485.50 → $505.50.
- B (To) goes **down** by $20: $30.00 → $10.00.
- A's activity shows "Funds Transfer Sent" with **-$20.00** in the **Debit** column. B's activity shows "Funds Transfer Received" with **-$20.00** in the **Credit** column. The history says money went A → B, but the balances show it went B → A.
- I saw the same result 3 times (-$50, -$20, -$20).

**Screenshots of the actual result**

![Before: 13677 = $485.50, 13788 = $30.00](evidence/bug01-1-balances-before.png)
*Before: account 13677 = $485.50, account 13788 = $30.00*

![The app accepts -$20.00 and reports success](evidence/bug01-2-transfer-complete-minus20.png)
*The app accepts -$20.00 and reports "Transfer Complete!"*

![After: 13677 up to $505.50, 13788 down to $10.00](evidence/bug01-3-balances-after.png)
*After: the "From" account 13677 went UP to $505.50; the "To" account 13788 went DOWN to $10.00*

![From account activity](evidence/bug01-4-from-account-activity.png)
*Account 13677 (From): "Funds Transfer Sent" with negative amounts in the Debit column*

![To account activity](evidence/bug01-5-to-account-activity.png)
*Account 13788 (To): "Funds Transfer Received" with negative amounts in the Credit column*

**Expected result**
- The transfer is rejected with a message such as "Amount must be greater than 0".
- No balance changes. No transaction is recorded.

**Where my expectation comes from**
1. **The screen itself:** the fields are labelled "From" and "To". "From" is the account the customer chose to take money from. The customer never chose to debit B.
2. **The app contradicts itself:** A has a "Sent" row in the Debit column, but A's balance went up.
3. **Banking rule:** a transfer amount is always positive. The direction comes from the debit and credit accounts, not from a minus sign.
4. **Existing validation:** the app already rejects an empty amount, so amount validation exists but does not check for negative numbers.

**Severity: High** — Money is taken from an account the customer did not choose to debit, and the account history records the opposite of what happened, so statements and reconciliation are wrong. Not Critical, because on this screen both accounts belong to the same customer, so their total does not change.

**Priority: P1** — One typed minus sign on the main transfer screen triggers it. The server processes it and records it in Account Activity, so the fix must be on the server, not only in the form.

**Evidence** (`evidence/` folder)

| File | What it shows |
|---|---|
| `bug01-1-balances-before.png` | Before: 13677 = $485.50, 13788 = $30.00, total $515.50 |
| `bug01-2-transfer-complete-minus20.png` | "Transfer Complete! -$20.00 has been transferred from account #13677 to account #13788." |
| `bug01-3-balances-after.png` | After: 13677 = $505.50 (up), 13788 = $10.00 (down), total still $515.50 |
| `bug01-4-from-account-activity.png` | 13677: "Funds Transfer Sent" rows with -$50.00, -$20.00, -$20.00 in the Debit column |
| `bug01-5-to-account-activity.png` | 13788: "Funds Transfer Received" rows with -$50.00, -$20.00, -$20.00 in the Credit column |

---

### BUG-02 — Transfer Funds lets an account send more than its available balance, leaving it negative (no insufficient-funds check)

| Field | Detail |
|---|---|
| **Module** | Transfer Funds (balance check) |
| **Environment** | See the table at the top |
| **Preconditions** | 1. Register a new user and log in (account **A**). 2. Open a new CHECKING account **B**, funded from A. 3. B's balance must be lower than the amount you will transfer. |
| **Test data in my run** | B = `13788`, balance $10.00, available $10.00. A = `13677`, balance $505.50. |

**Steps to reproduce**
1. Click **Accounts Overview**. Write down B's **Balance** and **Available Amount**.
2. Click **Transfer Funds**.
3. In **Amount**, enter `1000` (any amount above B's available amount).
4. In **From account #**, select B. In **to account #**, select A.
5. Click **Transfer**.
6. Click **Accounts Overview**.

**Actual result**
- The page says: "Transfer Complete! $1000.00 has been transferred from account #13788 to account #13677."
- B's balance becomes **-$990.00**, and its available amount shows **$0.00**.
- A's balance goes from $505.50 to **$1505.50**.

**Screenshots of the actual result**

![Before: 13788 = $10.00](evidence/bug02-1-balances-before.png)
*Before: account 13788 = $10.00, available $10.00*

![The app accepts a $1,000.00 transfer](evidence/bug02-2-transfer-complete-1000.png)
*The app accepts a $1,000.00 transfer from an account holding $10.00*

![After: 13788 = -$990.00](evidence/bug02-3-balances-after.png)
*After: account 13788 = -$990.00, shown as available $0.00*

**Expected result**
- The transfer is rejected with a message such as "Insufficient funds".
- No balance changes. No transaction is recorded.

**Where my expectation comes from**
1. **The app knows the limit:** Accounts Overview shows B's **Available Amount** as $10.00 before the transfer. After it, the app shows the available amount as $0.00, not negative. So the app itself treats a negative available amount as invalid, but it still let the transfer through.
2. **No overdraft exists:** Open New Account offers only CHECKING and SAVINGS. No overdraft or credit limit is offered or shown anywhere.
3. **Banking rule:** a debit above the available balance (plus any approved overdraft) must be declined.

**Why this is a separate bug from BUG-01:** BUG-01 is missing input validation (the sign of the amount). BUG-02 is a missing business rule (the balance check). BUG-02 happens with a normal positive amount. Fixing one does not fix the other.

**Same root cause seen in Bill Pay (not reported separately):** a Bill Pay of $1,000 from an account with $515.50 was accepted and left the account at -$484.50. In Bill Pay the money leaves the bank to an outside payee, so the loss is real. (Observed during exploration; no screenshot captured.)

**Severity: Critical** — The account goes into an overdraft nobody approved. Through Bill Pay, the bank pays out money the customer does not have, which is a direct financial loss.

**Priority: P1** — Any customer can trigger it on any transfer or bill payment with a normal positive amount. No special steps are needed.

**Evidence** (`evidence/` folder)

| File | What it shows |
|---|---|
| `bug02-1-balances-before.png` | Before: 13788 = $10.00 (available $10.00), 13677 = $505.50 |
| `bug02-2-transfer-complete-1000.png` | "Transfer Complete! $1000.00 has been transferred from account #13788 to account #13677." |
| `bug02-3-balances-after.png` | After: 13788 = -$990.00 (available $0.00), 13677 = $1505.50, total still $515.50 |

---

## 2.2 My approach

**Where I started, and why.** I treated ParaBank like a real bank and went first to where money moves: **Transfer Funds**, then **Bill Pay**. A display bug costs nothing, but a money bug costs real money. Before every action, I wrote down the balances in Accounts Overview. In banking, you prove a bug with the numbers, not with the success message.

**How I tested.**
- **Amount edges:** negative amounts, and amounts larger than the balance.
- **Did the money really move?** After every "Transfer Complete", I checked both accounts' balances and history. This is how I found that a negative amount moves money the wrong way.
- **Same rule, other screen:** I repeated the over-balance test in Bill Pay. It failed the same way, so I added it to BUG-02 instead of reporting a duplicate.
- **Where expectations come from:** there is no specification, so I used the app's own signals (field labels, the Available Amount column, existing validation) and standard banking rules.

**Noticed, but not reported as separate bugs:**
- Transfer Funds allows the same account as both From and To.
- In Account Activity, the **Type: Credit** filter still lists a "Funds Transfer Sent" row.

**If I had two more hours:**
1. **Bill Pay:** amount edges, and whether a mismatch between "Account #" and "Verify Account #" is really blocked.
2. **Request Loan:** is approval consistent (down payment above the balance, loan amount 0 or negative)?
3. **Find Transactions:** do searches by amount and date return the transfers I just made, including the negative ones? What happens when the "from" date is after the "to" date?
4. **Same transfer sent from two browser tabs:** is the account debited twice?
5. **Session expiry:** if the session times out on the transfer page and I then click Transfer, is the transfer blocked?
6. **Decimals:** does an amount like 0.005 round the same way on both sides of a transfer?
