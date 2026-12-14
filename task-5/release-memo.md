# Task 5 — Release Memo: International Transfers Go-Live

**To:** Delivery Manager · **From:** QA Lead · **Subject:** International transfers — release readiness (go-live in 3 working days)

## 5.1 Recommendation

**No-go today; conditional go, decided at a checkpoint at the end of day 2.** I cannot confirm "QA is green". A 68% pass rate with about 30 uninvestigated failures means we don't know what is broken. FX, the newest money-critical part, has had one happy-path round. And the client has not accepted the release. If any condition below is unmet at the checkpoint, we launch to a pilot group behind the feature flag, or move the date.

1. **Regression:** every failure explained; the release-scope suite passes at 98% or more, with zero unexplained failures in money paths. "Flaky" needs 3 reruns and a named cause.
2. **KYC defects:** the dev lead confirms in writing that neither defect nor its fix touches the profile data that transfers use, and targeted tests pass. Otherwise, fix first and rerun.
3. **FX:** stale rate, provider timeout, rate change between quote and confirm, rounding and unsupported currency are tested; amounts are reconciled for the top 5 currency pairs.
4. **UAT:** the client signs off the international-transfer scripts, with no open severity 1 or 2 defects.
5. **Safe launch:** feature flag and rollback rehearsed, alerts on failed and pending transfers live, hypercare agreed.

## 5.2 The next 72 hours, in priority order

1. **Today:** answer the "QA is green" request in writing (5.3), and book the day-2 checkpoint.
2. **Day 1 — triage every failure:** product defect, test defect, environment or truly flaky. Money-path failures count as product defects until proven otherwise. The two experienced QAs lead, with two developers.
3. **Day 1 — FX negative and failure tests**, the biggest new risk, with the integration developer.
4. **Day 1 — KYC impact analysis** with the dev lead, plus targeted transfer tests.
5. **Days 1–2 — UAT:** a daily 15-minute check-in with the client; transfer scripts first; same-day fixes.
6. **Day 2:** retest fixes, run the full release-scope regression on the release candidate, and reconcile test transfers end to end (debit, fee, converted amount, credit). Checkpoint with an evidence pack.
7. **Day 3:** production smoke, rollback rehearsal, hypercare plan.

**The new engineers** pair with the experienced two on scripted work (reruns, retests, UAT support), not on FX exploration.

**I drop, openly:** fixing flaky test code (we only classify this week); failures outside the release scope (logged as known issues); new automation; cosmetic defects; the full device matrix (top 5 devices only); load testing beyond an FX smoke (the client accepts this risk in writing).

## 5.3 Communication

**(a) Delivery manager: in writing, today, because the request came in writing.** "I can't confirm green yet. Here are the facts, five conditions, the plan to meet them, and a day-2 checkpoint. Fallback: a pilot behind the flag. I need two developers on triage today."

**(b) Client: together with the delivery manager, not around them.** Business risk and options (full go, pilot, short delay), and what we need from them: UAT priority and a named person to sign off. Marketing can keep its date if the switch-on is controlled by the flag.

- **May differ:** the level of detail. The delivery manager gets internal detail (triage, staffing, test debt); the client gets impact, options and the decisions only they can make.
- **Must not differ:** the facts, numbers, risks and recommendation. The client never hears "green" while the team knows it is not. The KYC defects are not hidden. Any risk we launch with is accepted by the client in writing.

## 5.4 So we are not here again

1. **Flaky-test quarantine with a 24-hour rule:** every failure has an owner within 24 hours; a flaky test moves to quarantine with a ticket, and is fixed in 5 days or deleted. The main suite stays at 98% or higher.
2. **Integration freeze 10 working days before go-live:** every external integration runs in staging, with negative tests done, by then.
3. **Consumer contract tests** (for example Pact) on the shared customer profile service, so a defect there is linked to every journey it affects.
4. **UAT inside each sprint,** with entry and exit criteria agreed at kick-off.
5. **A written definition of "green"** agreed with the client, checked at readiness reviews 10 and 3 days before go-live.

**Metrics shown to the client weekly**

| Metric | Target |
| --- | --- |
| Release-scope regression: pass rate and unexplained failures | 98% or more; 0 unexplained in money paths |
| High-risk journeys with passing tests on the latest build, and UAT burn-up against plan | 100%; UAT on plan every sprint |
| Defect escape rate: defects found in UAT or production as a share of all defects | Below 10%, falling each release |

**What I would not measure:** test case counts, total number of automated tests, or defects found per tester. They are easy to inflate, reward activity over risk reduction, and push people to write many shallow tests or split one bug into five. A raw pass rate without the "unexplained failures" number is also out, because 68% "mostly flaky" is exactly how it hides problems.
