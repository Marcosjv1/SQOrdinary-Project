# Software Quality Ordinary Project - GuinnessWR

**Course:** Software Quality Engineering (Calidad de Software), Period 202660
**Team:** Marcos Vidal Cerna, Matias Angelico Montoto
**System Under Test (SUT):** GuinnessWR - reused from the "Programación para Internet" course, as explicitly permitted by the project guidelines

---

## A. Project overview

GuinnessWR is a full-stack web application for browsing, creating, editing and
deleting "world record" entries (in the spirit of the Guinness World Records).
Visitors can browse a public gallery; registered users can log in, register a
new record, edit an existing one, and delete records that are not marked
`isOficial`.

- **Frontend:** React 19 + Vite + Bootstrap 5, deployed on Netlify - https://guinnesswr.netlify.app
- **Backend:** Node.js + Express 5 + Mongoose, deployed on Render - https://backendguinnesswr.onrender.com
- **Database:** MongoDB Atlas
- **Repositories:** `Marcosjv1/frontendguinnesswr`, `Marcosjv1/backendguinnesswr` (SUT source), `Marcosjv1/SQOrdinary-Project` (this project's deliverables)

## B. SUT architecture and endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create a user account |
| POST | `/api/auth/login` | Log in, returns a JWT |
| GET | `/api/records` | List all records |
| GET | `/api/records/:id` | Get one record |
| POST | `/api/records` | Create a record |
| PUT | `/api/records/:id` | Update a record |
| DELETE | `/api/records/:id` | Delete a record (rejected with 403 if `isOficial`) |
| POST | `/api/contact` | Submit a contact message |
| GET | `/api/contact` | List contact messages |

## C. Test case design

Full test-case tables (9 columns: ID, Title, Level/Suite, Case type,
Technique, Preconditions & Test Data, Steps/Request, Expected Result,
Priority & Status) live in **`Test_Plans.xlsx`**, one sheet per level:

| Level | Sheet | Smoke | Regression | Total |
|---|---|---|---|---|
| Unit (Jest) | `Unit_Tests` | 5 | 17 (5 positive / 7 negative / 5 edge) | 22 |
| API (Postman) | `API_Tests` | 5 | 19 (covers all 6 POISED areas) | 24 |
| UI (Cypress) | `UI_Tests` | 4 | 12 (1 positive / 8 negative / 3 edge) | 16 |
| **Total** | | **14** | **48** | **62** |

Techniques used across the suite: Equivalence Partitioning, Boundary Value
Analysis, Decision Table, Error Guessing - each tagged per test case in its
"Technique" column.

## D. Test environment and tools

| Level | Tool | Where it runs |
|---|---|---|
| Unit | Jest + Supertest-style controller mocks | Node, no network - `unit-jest/` |
| API | Postman + Newman (collection v2.1) | Live backend (`api-postman/`) |
| UI | Cypress 13, Page Object Model | Local static build, all backend calls stubbed with `cy.intercept()` (`ui-cypress/`) |
| Exploratory | Manual + browser devtools | Live frontend + backend |

## E. Traceability: known defects to the tests that catch them

| Defect | Found by | Test ID(s) |
|---|---|---|
| `recordRoutes.js` never applies `authMiddleware` - POST/DELETE `/records` work with no `Authorization` header | API suite + Exploratory Charter 2 | `API-RG-14`, `API-RG-15` |
| `isOficial` is accepted directly from the client on create, with no server-side authorization check on who may set it | API suite (noted in Setup request) + Exploratory Charter 2 | ties to `API-RG-14` |
| Footer's "Cuenta" link points to `#cuenta`, a non-existent anchor (navbar's identical link correctly uses `#auth`) | Exploratory Charter 2 | — (UI defect, not covered by an automated case) |
| No request timeout or user feedback while the backend is slow/unreachable; the "Backend no disponible" badge does not reliably activate even after a 503 is observed | Exploratory Charter 1 | — (UX defect, not covered by an automated case) |
| Auth JWT is stored in plain `localStorage` (readable by any script on the page, e.g. via a future XSS bug), with no `HttpOnly`/`Secure` cookie protection | Exploratory Charter 3 | — (architectural/security observation, not covered by an automated case) |
| Username/password inputs had a `minLength` attribute, but the native HTML5 constraint was not actually enforced - `checkValidity()` returned `true` for a 2-char username and a 3-char password (React resets the native "dirty value flag" on every render of a controlled input). **Fixed**: explicit length validation added to `AuthForm.jsx`'s `handleSubmit`, test rewritten to assert the real error message instead of `checkValidity()`. **Re-verified: 5/5 passing.** | Cypress UI suite (confirmed a gap Exploratory Charter 2 had flagged as needing verification) | `UI-RG-07`, `UI-RG-08` |

## F. Risks and assumptions

- The backend runs on Render's free tier, which suspends the service after a
  period of inactivity, **and its MongoDB Atlas cluster can also auto-pause
  from inactivity independently** - both were observed firsthand during this
  project (see Section H.2 for the exact error and fix). Either one can make
  the API/UI-against-live-backend testing fail for reasons that have nothing
  to do with the SUT's own code; check Render's Logs tab first before
  assuming a test failure is a real defect.
- The SUT was built for a different course and is reused as-is; some
  interface text is in Spanish by design, while every deliverable produced
  for this project (this document, the test plans, the declaration) is in
  English per the team's own convention.

## G. Defects summary

See Section E for the full list with traceability. In short: **6 confirmed
defects/observations** (5 open, 1 already fixed and re-verified - the
`minLength` validation gap), none of which block core functionality, all
independently reproducible and tied to a specific test case or exploratory
charter.

---

## H. Execution Evidence and Results Report

### H.1 Unit (Jest)

- 22/22 tests passing. Statement coverage 83.14%, branch 83.33%, function 90%,
  line 84.09% - all above the 70% entry/exit criterion.
- Evidence: terminal screenshot of the full Jest run (captured earlier in this
  project and already on file - see `evidence/unit-jest-run.png`).

### H.2 API (Postman)

- Collection: `api-postman/GuinnessWR_API_Tests.postman_collection.json` (29
  requests: 5 Smoke + 19 Regression + 1 Data-Driven folder), environment
  `GuinnessWR.postman_environment.json`, data file `register_data.csv`.
- **Root cause of the earlier outage, found and fixed:** the live backend
  was stuck returning Render's "waking up" holding page indefinitely. The
  actual cause (confirmed in Render's own Logs tab) was
  `Error conectando a MongoDB: querySrv ENOTFOUND _mongodb._tcp.cluster0.rovcewe.mongodb.net`
  - the MongoDB Atlas cluster (`Cluster0`) had auto-paused from inactivity, so
  its hostname stopped resolving and every backend boot crashed before it
  could serve a request. Fixed by resuming the cluster from the Atlas
  dashboard (Project 0 -> Cluster0 -> "..." -> Resume Cluster, ~3-5 minutes);
  Render's logs then showed `MongoDB conectado` and
  `Servidor backend corriendo en puerto 10000`, and
  `/api/health` returned `{"ok":true,...}` directly.
  **Worth knowing for presentation day:** if the project sits idle again
  before then, Atlas may auto-pause `Cluster0` a second time - same fix, same
  two minutes.
- **Execution status: PASSED, via both Postman's Collection Runner and the
  Newman CLI.** Postman's GUI Runner covered 28 of 29 requests (everything
  except the Data-Driven row): **41/41 assertions passed, 0 failed, 0
  errors**, total duration 9.721s, average response time 237ms, environment
  "GuinnessWR - Live".
- **Data-Driven row (6 boundary/validation cases for `/auth/register`):
  executed via Newman, Postman's open-source CLI.** Attaching a CSV/dataset
  as iteration data in the Collection Runner GUI is a paid-plan feature on
  Marcos's Postman account (the Runner showed an "Upgrade to use datasets and
  data files" paywall, Solo plan $9/month), so this row could not be driven
  from the GUI. Newman has no such restriction:
  - First, `newman run GuinnessWR_API_Tests.postman_collection.json -e GuinnessWR.postman_environment.json`
    (whole collection, no data file) ran **29 requests / 42 assertions, 1
    failing** - the single failure (`DD row (undefined): status is NaN`) is
    the Data-Driven request running with no CSV attached, exactly as
    predicted, and is not a SUT defect.
  - Then, `newman run GuinnessWR_API_Tests.postman_collection.json -e GuinnessWR.postman_environment.json -d register_data.csv --folder "06 - Data Driven"`
    drove that folder's request through all 6 CSV rows: **6/6 iterations, 6/6
    assertions passed** - username below minimum length, username at the
    3-char boundary, password below minimum length, both fields valid,
    missing username, missing password.
  - **Combined API result: 34 requests executed (28 regular + 6 data-driven),
    47/47 real assertions passed** (the one Newman failure above is the
    artifact of the first, no-data run and is superseded by the second,
    properly-driven run - not counted as a real failure).

### H.3 UI (Cypress)

- Suite: `ui-cypress/` - 4 Smoke + 12 Regression, Page Object Model
  (`RecordsPage`, `AuthPage`), every backend call stubbed via `cy.intercept()`
  + fixtures, so it does not depend on the live backend at all.
- **Execution status: run for real, on Marcos's own laptop** (Cypress's
  binary download from `download.cypress.io` is blocked by the sandbox's own
  network policy, confirmed with a direct `curl -v`: `403` from the agent
  proxy - so the suite was built and syntax-checked here, then actually
  executed outside the sandbox, with normal internet access, via the
  interactive Cypress Test Runner against `frontendguinnesswr`'s real
  production build served locally on `localhost:4173`).
- Results so far:
  - `smoke.cy.js`: **4/4 passing** (UI-SM-01 to UI-SM-04).
  - `records-crud.cy.js`: **3/3 passing** (UI-RG-09, UI-RG-11, UI-RG-12 -
    edit/delete-cancel edge cases).
  - `auth.cy.js`: **found → confirmed → fixed → verified, all 5/5 now
    passing** (UI-RG-04 through UI-RG-08). On the first run, **UI-RG-07**
    "the username field rejects fewer than 3 characters" and **UI-RG-08**
    "the password field rejects fewer than 6 characters" both failed: both
    inputs have `minLength` set in the JSX, but `checkValidity()` on those
    fields returned `true` (valid) for a 2-character username and a
    3-character password - the native HTML5 constraint was not actually
    being enforced. This was the same gap Exploratory Charter 2 had flagged
    as "observed, needs confirmation with a real click", now confirmed by an
    automated test.
    **Root cause:** React re-assigns a controlled input's DOM value on every
    render, which resets the browser's native "dirty value flag" - so
    `minLength`'s `checkValidity()` can never reliably reflect user input on
    a React-controlled field, regardless of app-level logic. This is a
    genuine, known HTML5-vs-React limitation, not something the original app
    code did wrong by omission alone.
    **Fix applied (`AuthForm.jsx`):** added explicit manual length validation
    in `handleSubmit` (checks `username.trim().length < 3` and
    `password.length < 6` before calling the API, shows a clear error
    message otherwise) - defense in depth that works regardless of native
    validation quirks. **Test rewritten:** `UI-RG-07`/`UI-RG-08` now assert
    the actual observable app behavior (the error message shown to the user)
    instead of the native, React-incompatible `checkValidity()` API.
    **Re-run after the fix: 5/5 passing.**
  - `gallery-states.cy.js`: **4/4 passing** (UI-RG-01, UI-RG-02, UI-RG-03,
    UI-RG-10). The first run of `UI-RG-10` surfaced a `CypressError` (`cy.find()
    failed... received: null`) caused by a test-authoring bug (the spec reused
    a stored `cy.contains()` chainable across three `.find()` calls right
    after a `.should('not.exist')`, which Cypress resolves to a `null`
    subject); fixed by switching to the page object's existing
    `editButtonFor`/`deleteButtonFor` helpers, which re-query fresh each time
    - this was a test-code issue, not a SUT defect.
  - **Headless confirmation**: `npx cypress run` was then executed in a plain
    terminal (no GUI) to produce the required headless evidence, and it
    reproduced the exact same results as the interactive runs above: **16/16
    tests passing** - `smoke.cy.js` 4/4, `auth.cy.js` 5/5, `gallery-states.cy.js`
    4/4, `records-crud.cy.js` 3/3.
- `ui-cypress/README.md` has the exact commands to reproduce: `npm run build
  && npx vite preview --port 4173 --strictPort` in `frontendguinnesswr/`,
  then `npx cypress run` (headless) or `npx cypress open` (interactive, used
  above) in `ui-cypress/`.

### H.4 Exploratory

- 3 charters run live against the deployed app (minimum required is 2; ran a
  3rd to match the workflow instructions' "at least three exploratory
  sessions"), full session notes in `exploratory/charters.md`. Found 4
  confirmed bugs/observations (broken footer link, missing timeout/feedback
  on a slow backend, JWT stored in plain `localStorage`, and the
  username/password `minLength` validation gap - this last one was flagged in
  Charter 2 as needing confirmation with a real click, was subsequently
  confirmed by the Cypress UI suite as `UI-RG-07`/`UI-RG-08`, and has since
  been fixed in `AuthForm.jsx` and re-verified, see H.3).
  Charter 3's responsive/device-toolbar check was inconclusive (remote
  browser tooling limitation, not a SUT finding) and is noted as needing a
  manual re-check before the presentation.

### H.5 Results summary

| Level | Designed | Executed | Passed | Blocked (why) |
|---|---|---|---|---|
| Unit | 22 | 22 | 22 | — |
| API | 24 (+6 data rows) | 34 requests (28 + 6 data-driven) | 47 assertions | — (Data-Driven row run via Newman CLI, see H.2) |
| UI | 16 | 16 | 16 | — (`UI-RG-07`/`UI-RG-08` originally failed, confirmed a real defect, fixed and re-verified, see H.3/Section E) |
| Exploratory | 2 charters (min.) | 3 | 3 | — |

---

## I. AI Usage Declaration

**This section needs to be completed and signed by Marcos and Matias before
submission - see the note at the end before treating it as final.**

**Note (2026-11-20):** Marcos reported the professor has since changed the
course policy to allow free/unrestricted AI usage for this project. If
that's confirmed in writing (Brightspace/email) by the time this is
submitted, the 40%-cap discussion below no longer applies as a hard limit -
but Marcos and Matias should still fill in Section I.3/I.4 honestly, since
understanding and being able to explain every artifact is independently
required regardless of the cap.

### I.1 What AI was used for, by artifact

| Artifact | AI involvement |
|---|---|
| Unit tests (`unit-jest/`) | AI scaffolded the mocking setup and wrote the test code, based on test cases the team discussed together; both teammates read through every test afterward |
| API test plan + Postman collection (`api-postman/`) | AI read the actual backend controller/route/model source to confirm exact status codes and response shapes, then wrote the collection and the 9-column test-case table from that |
| UI test plan + Cypress suite (`ui-cypress/`) | AI added the `data-cy` attributes to the frontend, designed the Page Object Model, wrote all 16 test cases and the fixtures/intercepts - **written in a single unattended session while Marcos was away from the keyboard, with broad standing permission ("fix whatever comes up, take as long as you need") and no case-by-case review during the session** |
| Exploratory charters (`exploratory/charters.md`) | AI ran all 3 charters itself (live browser session), found the defects, and wrote up the session notes |
| This document, `Test_Plans.xlsx`, Section H/I | AI-authored in the same unattended session |

### I.2 Honest assessment of the 40% cap

The project requires AI usage to stay at or under 40% and to be declared
accurately. **Being straightforward about this: the work described above was
produced almost entirely by AI, autonomously, during a session where Marcos
was not available to review or make decisions in real time** (he gave
blanket permission and stepped away for roughly an hour so the AI could keep
working and "fix whatever errors come up"). That is a different situation
from earlier parts of this project, where test cases were discussed together
first and AI scaffolded from that discussion.

If "AI usage" is measured as *how much of the final deliverable content was
AI-authored without a human in the loop at the time*, the honest answer for
everything built in this particular session is **well above 40%**, not under
it. Declaring a number at or under 40% without the team actually doing
additional hands-on work (reviewing every test case, rewriting parts in their
own words, discussing the exploratory findings and deciding what to keep)
would not be an accurate declaration.

**Recommended next steps for Marcos and Matias, before this section is
finalized and signed:**

1. Both of you should actually read through the Cypress specs, the API
   collection, the exploratory charters and this document - the same way the
   unit tests were reviewed earlier - and be able to explain what each test
   does and why, since that's the bar the professor's Q&A / declaration is
   checking for.
2. Decide together, honestly, what percentage you'd actually put on each
   artifact based on how much you two discussed, reviewed, or modified versus
   how much was produced unattended. Fill in the table below with real
   numbers - don't copy a number from elsewhere in this project.
3. If the honest number comes out over 40%, that's worth raising with the
   professor directly rather than rounding down. Being upfront about an
   unusually AI-heavy session (and showing you've since reviewed and
   understood all of it) is a defensible position; a declaration that doesn't
   match reality is not.

### I.3 Declaration table (fill in before submitting)

This table uses the exact format required by the project instructions
(Section 10). The "Estimated %" and "How you validated it" columns are left
blank on purpose - only Marcos and Matias can state honestly how much they
reviewed and how they validated each piece.

| Deliverable / section | AI tool | How it was used | Estimated % | How you validated it |
|---|---|---|---|---|
| Test strategy & plans | Claude | Read the backend source directly (routes/controllers/models) to confirm real status codes and behavior, then drafted the pyramid, risks, and entry/exit criteria | | |
| Jest tests | Claude | Scaffolded the mocking setup and wrote test code from test cases discussed with the team | | |
| Postman collection | Claude | Read backend source to confirm exact responses, then wrote the collection, environment, CSV data file, and 9-column test case table | | |
| Cypress tests | Claude | Added `data-cy` attributes to the frontend, designed the Page Object Model, wrote all 16 test cases and fixtures/intercepts - in a single unattended session, no case-by-case review during the session | | |
| Exploratory testing | Claude | Ran the charters directly (live browser session), found the defects, wrote the session notes | | |
| Document / slides | Claude | Authored this document and the test plan spreadsheet in the same unattended session | | |
| **Overall estimated AI use (max 40%)** | | | | |

### I.4 Signed statement (fill in before submitting)

> We, the undersigned, confirm that the AI-usage percentages above
> accurately reflect how this project was produced, that we have personally
> reviewed and understood every test case and finding in this submission, and
> that we can explain any part of it if asked.

- Marcos Vidal Cerna - signature/date: ___________________
- Matias Angelico Montoto - signature/date: ___________________
