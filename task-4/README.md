# Task 4 — Automation Design: Bank Operations Console

## Design in one view

Every field on the console has the same shape: a stable wrapper with a label, and one control inside it. So I treat the console as **data, not code**. Tests say *which* fields to change and *what* to check; a small set of reusable commands knows how to work any field.

- **Built in Cypress with TypeScript**, using custom commands for every reusable action and thin page files for console-specific flows.
- **Everything that changes is kept out of the code:** URLs, text strings, locators, environment settings and test data each live in their own config or fixture file.
- **Locators come from a locator config** with a primary selector and fallbacks. A fallback that gets used is reported, so locator drift is fixed instead of hidden.
- **Tabs and fields are fixture data**, not classes. A new tab is a new JSON file, with no new code.
- **Every test snapshots the config before it starts and restores it after**, because the environment is shared.

> The tab and field names below (KYC, Transfer Limits, `limits.daily_transfer_limit`, …) are illustrative. In a real project they come from the console itself.

### Assumptions and questions for the team

| # | Question | Why it matters | My assumption |
| --- | --- | --- | --- |
| A1 | Is there a read and restore API for configuration? | Snapshot and restore through the API (`cy.request`) are faster and more reliable than through the UI | Yes: `GET` and `PUT /api/v1/config` for the test scope |
| A2 | Can config be scoped (per test tenant, branch or product), or is it global? | Global config changed by a test affects every team in the shared environment | A test-only scope exists. If not, write tests run one at a time (section 5) |
| A3 | Is Save per tab or for the whole console? Is there an "unsaved changes" warning on tab switch? | Decides when to click Save in the flow | One Save for the whole console; edits survive a tab switch |
| A4 | Do config changes need maker–checker approval (a second person approves)? | Common in banks. If yes, "saved" is not "live" until approved | A test approver user exists, or approval is off in test |
| A5 | Can the team add a stable attribute such as `data-config-key` to each wrapper? | Makes locators independent of label wording and language | Requested; the label text is the fallback |
| A6 | Does login go through a separate single sign-on site? | Cypress needs `cy.origin` for another domain, which is slower | Log in through the API and cache it with `cy.session` |

## 1. Project structure and Page Object Model

The project has **4 areas**, and each one holds one kind of thing. A test never contains a selector, URL, label or value; it gets them from the areas above it.

```
ops-console-e2e/
│
├── cypress.config.ts                → chooses the environment (sit, uat)
│
├── config/                          ① SETTINGS: change these without touching code
│   ├── env/
│   │   ├── sit.json                 → server address, timeouts, flags
│   │   └── uat.json
│   ├── urls.json                    → page and API paths
│   ├── strings.json                 → tab names, field labels, messages
│   └── locators.json                → selectors: primary + fallback
│
├── cypress/fixtures/                ② TEST DATA
│   ├── catalog/                     → one file per tab, listing its fields
│   │   ├── kyc.json
│   │   ├── transfer-limits.json
│   │   └── ... (one per tab)
│   ├── scenarios/                   → which fields a test changes
│   │   └── persist-12-fields-4-tabs.json
│   └── users/                       → which test user to log in as, per environment
│       ├── sit.json
│       └── uat.json
│
├── cypress/support/                 ③ REUSABLE CODE
│   ├── commands/                    → custom commands used by every test
│   │   ├── auth.ts                  → cy.loginAsOps
│   │   ├── fields.ts                → cy.setField, cy.readField
│   │   ├── locators.ts              → cy.resolveField (primary, then fallback)
│   │   └── configApi.ts             → cy.snapshotConfig, cy.restoreConfig
│   ├── pages/
│   │   └── ConsolePage.ts           → open, openTab, save, reloadAndWait
│   ├── fields/                      → how to set and read each control type
│   │   ├── text.ts
│   │   ├── checkbox.ts
│   │   └── dropdown.ts
│   └── utils/
│       ├── dataLoader.ts            → loads the files for the chosen environment
│       └── valueGenerator.ts        → makes a new, valid, unique value
│
└── cypress/e2e/                     ④ TESTS: short, readable, no selectors
    ├── catalog-health.cy.ts         → runs first: every field still exists
    ├── smoke.cy.ts
    └── config-persistence.cy.ts     → the required scenario
```

**Who uses what.** Each layer only calls the layer below it:

1. **Test** (`config-persistence.cy.ts`) says: "open the KYC tab, change this field, save, reload, check".
2. **Page file and commands** (`ConsolePage`, `cy.setField`) know *how* to do each action.
3. **Field handlers** (`text.ts`, `checkbox.ts`, `dropdown.ts`) know how each control type is set and read.
4. **Settings and test data** (`locators.json`, `strings.json`, `catalog/`) say *where* things are and *what* values to use.

**Where to make a change**

| If this changes… | …edit only this |
| --- | --- |
| A selector in the app | `config/locators.json` |
| A label or message text | `config/strings.json` |
| A server address | `config/env/<env>.json` |
| A new field or tab | `cypress/fixtures/catalog/` |
| What a test changes | `cypress/fixtures/scenarios/` |
| A new type of control | one new file in `cypress/support/fields/` |

**What is a page object here?** Only `ConsolePage`: the screen around the tabs. It does not know any field names. Tabs are not classes: every tab works the same way, so a tab is just a catalog file. I would add a tab class only for truly unique behaviour, such as an editable table.

**Page file or custom command?** Custom commands are for **generic actions** used everywhere (find, set and read a field; log in; call the config API). The page file is for **flows of this one screen** (open it, save and wait, reload and wait). This rule stops the same logic being written in two places.

**How this avoids a 900-line file:** commands are split into small files by area, field lists live in JSON, and each file stays under about 150 lines. Adding a field adds JSON lines, not code.

## 2. Locator strategy

I find a field in two steps: first the **stable wrapper**, then the **control inside it**. The dynamic `slot="field-145"` is never used to find anything. All selectors live in a **locator config**, not in code.

**The locator config: a primary selector and ordered fallbacks**

```json
// config/locators.json (the field part)
{
  "wrapper": {
    "primary":   "[data-config-key='{key}']",
    "fallbacks": [
      "[role=tabpanel][aria-hidden=false] [data-field-wrapper]:has(label)"
    ],
    "matchLabel": true
  },
  "control": {
    "text":     "input:not([type=checkbox]), textarea",
    "checkbox": "input[type=checkbox], [role=checkbox]",
    "dropdown": "select, [role=combobox]"
  }
}
```

- **Primary:** the unique descriptive attribute, for example `data-config-key="limits.daily_transfer_limit"`. It does not change when the label wording changes or the UI is translated.
- **Fallback:** the wrapper whose label text **exactly** equals the label in `config/strings.json`, searched **only inside the active tab panel**. Several tabs may have a field called "Enabled", so the search must be scoped. Exact match matters: a plain "contains" search for "Limit" would also match "Daily limit".

**The fallback logic, and its safety rule**

Cypress discourages "if the element exists, do this, else that" logic, because the page may still be loading when you check. So the fallback check runs only **after** a stable point (the tab panel is visible), and it gives back a **selector string**, not an element. Every later command uses `cy.get(selector)`, which queries again and keeps Cypress's automatic retrying.

```ts
// support/commands/locators.ts (shortened)
Cypress.Commands.add('resolveField', (spec: FieldSpec) => {
  cy.get(shell.activePanel).should('be.visible');           // stable point first
  return cy.get(shell.activePanel).then($panel => {
    const primary = fill(fields.wrapper.primary, { key: spec.key });
    if ($panel.find(primary).length === 1) return primary;

    const label = strings.labels[spec.key];
    const byLabel = findWrapperByExactLabel($panel, label);   // returns a selector or null
    if (byLabel) {
      reportFallback(spec.key, primary, label);                // logged + added to the report
      if (Cypress.env('strictLocators')) {
        throw new Error(`${spec.key}: primary locator missing, fallback used`);
      }
      return byLabel;
    }
    throw new Error(`${spec.key}: not found by key or by label "${label}"`);
  });
});
```

**Why the fallback is reported, not silent:** a silent fallback hides real problems. If `data-config-key` disappears in a release, the tests would keep passing on the label, and the team would never know. Every fallback use is listed in the report. In the pull-request pipeline, `strictLocators=true` turns it into a failure.

**Three control types behind one interface**

| Type in catalog | Set | Read back (always a string) |
| --- | --- | --- |
| `text` | clear, then type the value | `.invoke('val')` |
| `checkbox` | `.check()` or `.uncheck()` to the target state | `'true'` or `'false'` from `:checked` |
| `dropdown` | `.select(label)` for a native select; click and choose the option by text for a custom list | the selected option's text |

```ts
// support/commands/fields.ts
Cypress.Commands.add('setField', (spec, value) =>
  cy.resolveField(spec).then(wrapper => handlers[spec.type].set(wrapper, value)));

Cypress.Commands.add('readField', (spec) =>
  cy.resolveField(spec).then(wrapper => handlers[spec.type].read(wrapper)));
```

The test calls `cy.setField` and `cy.readField` for every field, whatever its type. **The type comes from the catalog, and the page must agree:** if the catalog says `dropdown` but the wrapper holds a text input, the test fails with a clear message instead of typing into the wrong control.

**What I never use:** the `slot` or any generated ID, position-based selectors (`eq(3)`, `nth-child`), long XPaths, and CSS classes used for styling.

## 3. Handling dynamic DOM

The main rule: **keep how to find an element, never the element itself.** My commands pass selector strings around, and every action starts with `cy.get(selector)`. Cypress re-runs the query until it finds a live element, and since Cypress 12 it also re-queries when an element is detached from the page. So when a tab switch replaces the fields, the next command simply finds the new ones.

**What breaks this, and is not allowed:** saving an element in a variable (`const input = cy.get(...)`), or holding the jQuery element from `.then($el => ...)` and using it after a tab switch. That element may no longer exist, which gives a "detached from the DOM" error.

**Waiting strategy: wait for something the user would see, never for time**

| Moment | What I wait for |
| --- | --- |
| After clicking a tab | The tab header has `aria-selected="true"`, and its panel is visible |
| Before using a field | `cy.get(wrapper).should('be.visible')`. Cypress retries until it is, or the timeout ends |
| Field below the fold, or a list that only renders visible rows | `scrollIntoView()` before acting. For a virtualised list, scroll in steps until the wrapper exists, with a fixed maximum |
| After setting a value | Read it back with a retrying assertion, for example `cy.readField(spec).should('eq', value)`. This catches a re-render that wiped the value |
| After Save | `cy.wait('@saveConfig')` on the intercepted request, status 200, **and** the success message is visible |
| After reload | `cy.wait('@loadConfig')` and the tab bar is visible |

```ts
// support/pages/ConsolePage.ts
save() {
  cy.intercept('PUT', urls.api.config).as('saveConfig');
  cy.resolve(shell.saveButton).then(sel => cy.get(sel).click());
  cy.wait('@saveConfig').its('response.statusCode').should('eq', 200);
  cy.contains(shell.message, strings.messages.saveSuccess).should('be.visible');
}
```

**What I do not do**

- No `cy.wait(5000)` or any fixed time wait. It is slow when the app is fast, and still fails when it is slow.
- No storing elements in variables across commands or tab switches.
- No `{ force: true }` on clicks or typing. It skips the checks a real user would hit, such as a covered or disabled field.
- No setting values with JavaScript (`.invoke('val', ...)` to write). It skips the app's own events and validation, so the test passes while a real user fails. Reading with `.invoke('val')` is fine.
- No "if exists" checks outside the one locator resolver, and only after a stable point.
- No hiding flaky tests behind retries. CI allows `retries: 1`, but every retried test is reported as flaky, not as passed.

## 4. Test data strategy

The shared environment shapes this design more than anything else. The console holds **live bank configuration**, and changing a transfer limit or KYC threshold can break other teams' tests or hide their bugs. So every test must leave the configuration exactly as it found it, even when the test fails.

**Where everything lives: one kind of thing per file**

| What | Where | Example |
| --- | --- | --- |
| Environment settings | `config/env/<env>.json` | `baseUrl`, `apiUrl`, timeouts, `strictLocators` |
| URLs (routes only) | `config/urls.json` | `"console": "/ops/console"`, `"api": { "config": "/api/v1/config" }` |
| Text the UI shows | `config/strings.json` | tab names, field labels, "Configuration saved" |
| Selectors | `config/locators.json` | primary + fallbacks (section 2) |
| Which fields exist, type and valid range | `fixtures/catalog/*.json` | `limits.daily_transfer_limit`: text, number, 1,000–100,000 |
| Which fields a test changes | `fixtures/scenarios/*.json` | 12 field keys across 4 tabs |
| Per-environment test data | `fixtures/users/<env>.json` | which user to log in as |
| Passwords and tokens | CI secret store only, read as `CYPRESS_*` variables | never in the repository |

Keeping strings apart from locators means a label change is a one-line edit, and the same tests can run on a translated console with a second strings file.

**The environment data loader**

```ts
// cypress.config.ts
setupNodeEvents(on, config) {
  const target = config.env.target || 'sit';            // npx cypress run --env target=uat
  const envFile = require(`./config/env/${target}.json`);
  config.baseUrl = envFile.baseUrl;
  config.env = { ...config.env, ...envFile, target };    // CI secrets stay in CYPRESS_* vars
  return config;
}

// support/utils/dataLoader.ts
export const loadScenario = (name: string) =>
  cy.fixture(`scenarios/${name}`).then(scenario =>
    cy.fixture(`users/${Cypress.env('target')}`).then(users =>
      ({ ...scenario, users, catalog: loadCatalog(scenario.tabs) })));
```

One command switches the whole suite to another environment: `npx cypress run --env target=uat`. No test file changes.

**Catalog example**

```json
// fixtures/catalog/transfer-limits.json
{
  "tab": "transferLimits",
  "fields": [
    { "key": "limits.daily_transfer_limit", "type": "text",
      "rule": { "kind": "number", "min": 1000, "max": 100000, "step": 1000 } },
    { "key": "limits.require_otp_above_limit", "type": "checkbox" },
    { "key": "limits.limit_reset_time", "type": "dropdown",
      "rule": { "kind": "options", "values": ["00:00", "06:00", "12:00"] } }
  ]
}
```

**No hard-coded values: each value is generated at run time from the rule**

- The generator first **reads the current value**, then picks a **different valid value**. A checkbox is flipped; a dropdown takes another option; a number moves one step within its range. Writing a value that was already there would prove nothing.
- **Unique per run:** free-text fields get a value with a run ID, for example `QA-AUTO 20261210-1452-b731`. The run ID comes from the CI build number plus time. It keeps parallel runs and other teams' data apart, and shows which run made a change.
- **Safe values only:** never extreme values such as a limit of 0, or KYC switched off, even for a moment.

**Leaving the environment clean, without a database reset**

1. **Snapshot before:** in `beforeEach`, `cy.snapshotConfig(keys)` reads the current values through the config API (`cy.request`) and also saves them to a file with `cy.task`, tagged with the run ID.
2. **Restore after:** in `afterEach`, `cy.restoreConfig()` writes the snapshot back through the API, then reads it again to confirm. A failed restore is reported as a separate, loud failure.
3. **Cypress-specific safety:** `afterEach` does not run if the runner itself crashes or is stopped. So a `before` hook at the start of every run also checks for a leftover snapshot file from an earlier run and restores it first. Cleaning up at the start is the approach Cypress recommends.
4. **Nightly sweep:** a clean-up job restores any value still tagged `QA-AUTO` from a known baseline.
5. **Traceable:** tests log in as a dedicated `qa-automation` user, so the audit trail shows clearly that a change came from a test.
6. **Collisions:** if config is global (assumption A2), specs that write config take a CI resource lock, so two runs never edit the same settings at the same time.

**Restricted data:** configuration contains no customer data, so the tests need none.

## 5. Reusability and scalability

**What a new engineer writes**

| Change | What they write | Code needed? |
| --- | --- | --- |
| A 20th field of an existing type | 3–4 lines in the tab's catalog JSON, its label in `config/strings.json`, and the key in a scenario if a test should change it | No |
| A 5th (or 8th) tab | One catalog file (for example `catalog/sanctions.json`) and the tab name in `config/strings.json` | No |
| A label renamed in the app | One line in `config/strings.json` | No |
| A selector changed in the app | One line in `config/locators.json` | No |
| A new control type (for example a date picker) | One handler file with `set` and `read`, plus one line in the handler map | Yes, about 40 lines, once |
| A new environment | One file in `config/env/` and one file in `fixtures/users/` | No |

`catalog-health.cy.ts` runs first in every pipeline. It opens each tab and checks that every catalog field exists with the expected type, using the primary locator. A typo in a fixture, a renamed label or a missing `data-config-key` fails there with a clear message, before any real test runs.

**Run time as the suite grows from 7 tabs to 20**

- **One save per scenario, not per field.** Change all fields in a scenario, save once, reload once, then verify.
- **Use the UI only for what the test is about.** Setting values must use the UI. Login (`cy.session`), snapshot, restore and the backend check use `cy.request`, which takes milliseconds.
- **Spec files by tab group** (for example `limits-and-fees.cy.ts`), so the suite splits evenly across CI machines.
- **Two layers of runs:**
  - **On every pull request:** a smoke spec with one field of each type on each tab, about 5 minutes, with `strictLocators=true`.
  - **Nightly:** every field in the catalog.

**Parallel runs.** Cypress runs spec files in parallel across CI machines, not tests inside one spec. Configuration is shared state, so parallelism depends on assumption A2:

- **If test scopes exist** (a test tenant or branch per machine): each machine gets its own scope and runs its specs fully in parallel.
- **If config is global:** specs that **write** config run one at a time under the lock. Read-only specs (fields render, validation messages, catalog health) still run in parallel.
- **Splitting specs across machines:** with `cypress-split` (free, splits by spec count or past timings) or Cypress Cloud (paid, balances automatically and keeps a test history).

**CI integration**

- The official `cypress/included` Docker image with pinned Cypress and browser versions, so every run is the same.
- Electron or headless Chrome in CI. Firefox nightly only, because this is an internal tool on a known browser.
- Pipeline order: catalog health → smoke → (nightly) full suite → restore check → report.

**Reporting**

- Mochawesome HTML report (or Allure) with readable steps: "Transfer Limits → Daily transfer limit: 50,000 → 51,000".
- On failure: a screenshot, and the video of that spec.
- A summary per run: fields changed, fields verified, fields restored, and **locator fallbacks used**.
- History: pass rate, run time and flaky tests over time, with results posted to the team channel.

**Keeping it maintainable as more people contribute:** an ESLint setup with `eslint-plugin-cypress` blocks `cy.wait(<number>)`, `{ force: true }` and raw selectors in spec files.

## 6. Tooling

I would choose **Cypress with TypeScript**. Its automatic retrying and re-querying handle the console's changing elements well, `cy.intercept` gives reliable network waits for Save and reload, and it is the tool I know best, so the framework can be built and maintained quickly.

| Part | Choice | Why |
| --- | --- | --- |
| UI automation and runner | Cypress (TypeScript) | Retry-ability, re-query after re-render, time-travel debugging, `cy.intercept` |
| Language | TypeScript | Typed custom commands and typed catalog: a wrong field type or key shows in the editor, not at run time |
| Login | `cy.session` + API login | Logs in once per spec and reuses it; avoids the slow single sign-on screens |
| API (snapshot, restore, backend check) | `cy.request` | Same tool and report as the UI steps |
| Data | JSON fixtures + `config/` files | Native to Cypress; easy to read and edit |
| Reporting | Mochawesome (or Allure) | HTML report with screenshots and videos |
| Parallel runs | `cypress-split` in CI (Cypress Cloud if the budget allows) | Free spec splitting across machines |
| Lint | ESLint + `eslint-plugin-cypress` | Blocks fixed waits and forced clicks |
| CI | GitHub Actions or Jenkins with the `cypress/included` Docker image | Same versions everywhere |

**The trade-offs I accepted**

- **Team skill and speed over raw capability.** Playwright would give free parallel runs inside one machine, multiple tabs and windows, and built-in soft assertions. I chose Cypress because the team, me included, can build and fix it fastest, which matters more for a suite that must stay maintained.
- **Parallelism costs more.** Cypress parallelises by spec file across machines only. Good balancing needs Cypress Cloud (paid) or a plugin such as `cypress-split`, plus more CI machines. I accept that and design specs by tab group so they split evenly.
- **No soft assertions built in.** To report all 12 mismatches in one run, I collect them in a list and assert once at the end (see "The required scenario"). That read step gives up Cypress's automatic retry, so I wait for the page to be fully loaded first.
- **Conditional logic goes against Cypress's style.** The locator fallback is exactly the kind of "if it exists" check Cypress warns about. I keep it in one place, run it only after a stable point, report every use, and make it fail in strict mode.
- **Runs inside the browser, JavaScript only.** One tab at a time, extra work (`cy.origin`) for a different login domain, and no shared code with a Java RestAssured API suite. I accept this because this console is a single-page app in one domain.
- **JSON catalog over typed page classes.** Adding a field is very cheap, but a wrong key is found at run time. TypeScript types for the catalog and the catalog-health spec reduce that risk.

## The required scenario: 12 fields, 4 tabs, save, reload, verify

The scenario fixture names the fields; the spec stays the same whatever fields it lists.

```json
// fixtures/scenarios/persist-12-fields-4-tabs.json
{
  "name": "Config persists after reload",
  "tabs": {
    "kyc":            ["kyc.risk_score_threshold", "kyc.edd_required", "kyc.document_expiry_alert"],
    "transferLimits": ["limits.daily_transfer_limit", "limits.require_otp_above_limit", "limits.limit_reset_time"],
    "fees":           ["fees.domestic_flat_fee", "fees.waive_for_premium", "fees.fee_currency"],
    "notifications":  ["notif.sender_name", "notif.sms_enabled", "notif.channel_priority"]
  }
}
```

The 12 fields cover all three control types on each of the 4 tabs: text, checkbox and dropdown.

```ts
// e2e/config-persistence.cy.ts
describe('Bank Operations Console - configuration persistence', () => {
  let scenario: Scenario;

  before(() => {
    cy.restoreLeftoverSnapshot();                       // clean up a crashed earlier run
    loadScenario('persist-12-fields-4-tabs').then(s => (scenario = s));
  });

  beforeEach(() => {
    cy.loginAsOps();                                    // API login + cy.session
    cy.snapshotConfig(scenario.keys);                   // cy.request + saved to file
  });

  afterEach(() => cy.restoreConfig());                  // restore, then confirm

  it('keeps 12 changed fields across 4 tabs after save and reload', () => {
    const expected: Record<string, string> = {};
    ConsolePage.open();

    // 1. Change every field, tab by tab
    scenario.tabs.forEach(tab => {
      ConsolePage.openTab(tab.name);                    // waits for aria-selected + panel
      tab.fields.forEach(spec => {
        cy.readField(spec).then(current => {
          const value = nextValue(spec, current);        // valid, different, unique if text
          expected[spec.key] = value;
          cy.setField(spec, value);
          cy.readField(spec).should('eq', value);        // retries; catches a lost value
        });
      });
    });

    // 2. Save once, wait for the real result
    ConsolePage.save();                                 // @saveConfig 200 + success message

    // 3. Reload, check every field, collect ALL mismatches
    ConsolePage.reloadAndWait();                        // cy.reload + @loadConfig
    const mismatches: string[] = [];
    scenario.tabs.forEach(tab => {
      ConsolePage.openTab(tab.name);
      tab.fields.forEach(spec => {
        cy.readField(spec).then(actual => {
          if (actual !== expected[spec.key]) {
            mismatches.push(`${tab.name} / ${spec.key}: expected "${expected[spec.key]}", got "${actual}"`);
          }
        });
      });
    });

    // 4. The backend agrees with the UI
    cy.readConfig(Object.keys(expected)).then(stored => {
      Object.entries(expected).forEach(([key, value]) => {
        if (stored[key] !== value) mismatches.push(`API / ${key}: expected "${value}", got "${stored[key]}"`);
      });
    });

    cy.then(() => expect(mismatches, mismatches.join('\n')).to.be.empty);
  });
});
```

**Why it is built this way**

- **Read back after each set, with a retrying assertion:** catches a value lost to a re-render before Save, so the failure points to the right step.
- **Collect all mismatches after reload, then assert once:** Cypress has no built-in soft assertions. If 3 of the 12 fields did not persist, the report lists all 3, not just the first.
- **Backend check:** proves the value was really stored, not only kept in the browser's memory or cache.
- **Clean-up in hooks, not in the test:** `afterEach` restores even when the test fails, and the `before` hook restores anything a crashed run left behind.
