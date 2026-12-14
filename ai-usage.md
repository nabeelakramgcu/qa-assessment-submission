# AI usage

## In short

I used two AI tools on this assessment: **Claude** (most of the work) and **Atlassian Rovo** (a second opinion on Tasks 1 and 2).

To be honest about the split: the AI wrote most of the first drafts of the documents. My part was the hands-on testing, the decisions, and checking every draft against the brief and against what I actually saw. Several AI drafts were wrong or did not fit, and I changed them. I have listed those below, because they are the most useful part of this note.

I can explain every decision in this repository. Where a choice came from the AI and I agreed with it, I say so.

## Who did what

| Task | What the AI did | What I did |
| --- | --- | --- |
| 1 — Test design | Claude and Rovo each drafted questions, risks and test cases. Claude merged the two drafts into the final version. | Told it to keep the answer general (the brief gives no country or currency). Compared the two drafts and chose what to keep. Named the tools I really use (Postman/Newman, RestAssured, Appium). Asked for a shorter, simpler final version. |
| 2 — Exploratory testing | Claude reviewed my report: wording, severity, and preconditions anyone can reproduce. Rovo produced its own two "bugs". | **Found and tested both bugs on ParaBank myself and took all the screenshots.** Wrote the first version of the report. Rejected Rovo's answer completely (see below). |
| 3 — API testing | Claude wrote the Postman collection, environment and data file, and checked the scripts against a local copy of the API. It also drafted the README and the Part B answers. | **Ran the collection against the real API with Newman.** My first run failed 2 checks and showed that the API returns HTTP 200 for an unsupported currency. Asked for the tests to be changed to match the real behaviour, then ran it again: 0 failures. |
| 4 — Automation design | Claude drafted the design. Its first version used Playwright for Java. | **Changed the tool to Cypress**, which I know best, and set the structure I use in real projects: custom commands, page files, a locator config with fallbacks, a data loader per environment, and separate files for URLs, strings and fixtures. Asked for a clearer project structure. |
| 5 — Release memo | Claude drafted the memo. | Checked it against the brief. Found that the draft missed "say what you would not measure" and had it added. Kept it within 1.5 pages. |
| Packaging | Claude built the folders, README and PDFs. | I review the result, fill in my own time and environment details, and push it to GitHub myself. |

## Prompts I used

These are the main prompts, in the order I used them. My messages were short and informal; I have tidied the spelling here but kept the meaning.

**Task 1**
1. Claude: "I'm applying for the Senior QA Engineer role at CoorB (banking). Let's discuss Task 1 and prepare an answer. Give your thoughts and ask me questions too." + the Task 1 text.
2. Rovo: "Act as a Principal / Lead QA Engineer with experience in retail banking, payment gateways and core banking…" + the requirement, asking for 5–7 questions, the top 4 risks, 12 test cases in a table, and coverage decisions.
3. Claude: "[Rovo's answer] Keep it general, as the assignment gives no country or currency. Make it professional. Add test environment details. I have used Postman/Newman, RestAssured and Appium. Is Rovo's answer clearer?"
4. Claude: "Give me a simpler, clearer answer that combines Rovo's input, mine and yours, whichever fits the task best."

**Task 2**
1. Claude: "Let's move to Task 2. [Task 2 text] We prepared this one before. Check it and prepare the answer." (with my report and screenshots)
2. Rovo: the Task 2 brief, asking for two ParaBank bug reports in the required format.
3. Claude: "Rovo gave these answers." (to compare the two)

**Task 3**
1. Claude: "Let's move to Task 3. Act as a senior QA engineer in banking. [Task 3 text]"
2. Claude: how to import the collection into Postman and run it with Newman.
3. Claude: "This is the response I got." (my first Newman run, with 2 failures), then my final run.

**Task 4**
1. Claude: "[Task 4 text]"
2. Claude: "Let's do it in Cypress, as I have strong hands-on experience: custom commands, page files, a stable locator config, a data loader per environment, fallback logic for locators, and separate URLs, strings and fixtures."
3. Claude: "The project structure is messy. Make it clear and easy to understand."

**Task 5**
1. Claude: "[Task 5 text]"

**Packaging**
1. Claude: "Create the assignment, put it on GitHub on a separate branch so I can review and merge it, and show AI usage in one file for all tasks."
2. Claude: "Convert all task outputs into easy-to-read PDFs, and make the AI usage note more realistic."

## Where the AI was wrong, and what I did about it

| Task | What the AI got wrong | How I found it | What I did |
| --- | --- | --- | --- |
| 2 | **Rovo invented its bug evidence:** account numbers, a browser version, network requests nobody captured, and an "Available: -$150.00" value. | My own screenshot shows the app displays $0.00 in that case. Rovo cannot use a website, so it could not have tested anything. | Rejected Rovo's Task 2 answer completely. Kept two of its ideas for my "two more hours" list. |
| 3 | Claude's tests expected a 4xx error for an unsupported currency. | My first real Newman run: the API returns **HTTP 200** with an error in the body, and a malformed code returns a 404 HTML page. | Changed the tests to assert the real behaviour, and wrote up why a 200-for-error is a risk in a banking app. Both runs are in `task-3/`. |
| 4 | Claude chose Playwright for Java. | It did not match my experience, so I could not defend it well in an interview. | Switched to Cypress and wrote down the trade-offs I accept. |
| 5 | The memo missed "say what you would not measure". | I re-read the full brief before packaging. | Added it. |
| 1 | Both first drafts were too long for "quality beats quantity" (Claude's had 10 questions and 6 risks). | Read them against the brief. | Cut to 8 questions, 5 risks and one test-case table. |

## What I kept, and why

- **Task 1:** Rovo's three impact columns (customer, bank, delivery partner), because the brief asks for exactly that; Claude's questions on the real gaps (the meaning of "daily", the fee shown before the OTP, refunds of the fee and limit).
- **Task 2:** Claude's review caught a mistake of mine: my first report said BUG-01 could move another customer's money, but I had no evidence (Transfer Funds lists only my own accounts). I removed the claim and lowered BUG-01 from Critical to High. I also kept its suggestions to write preconditions from a fresh registration, and to use "Available = $0.00" as a stronger expectation for BUG-02.
- **Task 3:** the round-trip check (USD→SAR × SAR→USD ≈ 1) as the captured value, because it tests a real money risk; narrow ranges for SAR and AED, which are pegged to USD.
- **Task 4:** the "data, not code" idea (tabs and fields in JSON files), and snapshot-and-restore for the shared environment.

## What I would do differently

- Run the real API **before** writing the tests, not after. The 200-for-error behaviour would have been in the first draft.
- Ask Rovo only for review, not for bug reports. It cannot open a website.
- Keep my exact prompts in a notes file as I go, rather than rebuilding them at the end.
