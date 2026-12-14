# QA Technical Assessment — Senior QA Engineer

Candidate: Nabeel · Domain: retail banking

| Task | Folder | Main file |
| --- | --- | --- |
| 1 — Test Design & Risk Coverage | [`task-1/`](task-1/) | `README.md` |
| 2 — Exploratory Testing & Bug Reporting | [`task-2/`](task-2/) | `bug-reports.md` + `evidence/` |
| 3 — API Testing | [`task-3/`](task-3/) | `README.md` + Postman collection, environment, data file, Newman runs |
| 4 — Automation Design | [`task-4/`](task-4/) | `README.md` |
| 5 — Quality Strategy & Release Judgement (bonus for Senior) | [`task-5/`](task-5/) | `release-memo.md` |

AI usage for all tasks is in [`ai-usage.md`](ai-usage.md).

## Time spent

| Task | Time |
| --- | --- |
| Task 1 | [fill in] |
| Task 2 | [fill in] |
| Task 3 | [fill in] |
| Task 4 | [fill in] |
| Task 5 | [fill in] |
| Repository, evidence, README | [fill in] |

## Assumptions and questions

Each task lists its own questions and the assumption I tested against. The most important ones:

- **Task 1:** the meaning of the "daily" limit (calendar day or last 24 hours, time zone, whether failed transfers count) is the biggest gap in the requirement. Other key questions: whether the fee counts toward limits and balance, how a timeout is handled without a second debit, and whether a failed transfer refunds the fee and the used limit. No currency or country is given, so I kept all amounts general. See `task-1/README.md`, section 1.1.
- **Task 2:** there is no specification for ParaBank. My expected results come from the app's own signals (field labels, the Available Amount column, existing validation) and standard banking rules.
- **Task 3 Part A:** I used the primary provider, `open.er-api.com`. Part B 3.3 is answered as "verify the money actually moved, beyond a 201".
- **Task 4:** I did not automate against `Bank_Admin_Console_Demo.html`, as instructed. Tab and field names in the examples are illustrative. Key assumptions: a config read/restore API exists, and config can be scoped per test (or tests run one at a time).
- **Task 5:** the release-scope regression can be separated from the rest of the suite, and a feature flag exists for a pilot launch.

## What I deliberately left out, and why

- **Task 1:** UI layout, device matrix, accessibility, beneficiary registration and load testing. They carry less money risk or belong to another test type or feature (details in section 1.4).
- **Task 2:** no security, load or penetration testing, as the brief asks. Other things I noticed but did not report as separate bugs (same root cause or lower value) are listed in 2.2.
- **Task 3:** I did not use the backup provider. The collection is written only for the API I actually used, because the two providers have different shapes and errors.
- **Task 4:** no working framework, as the brief asks. Only design, structure and short illustrative snippets.

## Tools

Postman and Newman 6.2.3 (Task 3, run on macOS). Cypress with TypeScript is the proposed stack for Task 4. The design names RestAssured and Appium for the Task 1 automation split.

## How to run Task 3

```
cd task-3
newman run fx-rates.postman_collection.json -e fx-rates.postman_environment.json -d rates-data.csv
```

My final run: 6 iterations, 15 requests, 99 assertions, 0 failures (`task-3/newman-final-run.txt`).
