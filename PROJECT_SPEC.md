# **Devoyage: Project Spec (Source of Truth)**

Group 2, CSC 317. This doc started as our group's feature brainstorming and kept growing as we figured out the app. It also records the MVC and AI-service contracts we agreed on: function names, data shapes, and who owns each part. Some ideas and functions were plans and may not have made it into the app; the phase notes and Decision Log show what changed. If we want to change a contract, we bring it to the team before changing the code.

## **Team**

| Person | Role |
| ----- | ----- |
| Tami | Team lead \+ Frontend (Kivy views, Figma design doc) |
| Arnav | Backend Lead (controllers, application logic, backend architecture \+ integration) |
| Sugam | AI Integration / Service — current responsibility: Anthropic integration, prompting, AI-response handling, validation, and AI-service prototyping  |
| Sadia | Database (Models) \+ config/settings file |
| Testing / QA | Rotates by phase (see Decision Log); the tester for each phase is named at the start of that phase |

### **Who is handling what now**

These are the current responsibilities. They apply to work going forward; earlier work was done under the roles in place at the time.

* Tami owns the View layer.  
* Arnav is Backend Lead and owns the Controller/application layer, backend architecture, controller integration, and backend-facing contracts.  
* Sugam owns the AI Service domain: Anthropic-specific research, prototypes, prompting, response handling, AI validation, AI-specific failure handling, and the eventual production AI-service implementation.  
* Sadia owns the Model/database layer and config/settings persistence.  

Sugam is handling the AI service for roadmap generation. If a later feature needs AI, we'll decide who owns that work when we plan the feature.

## **Decision Log**

Decided:

* Project: CS Roadmap Generator, repo/team name Devoyage (features and tiers per the Feature Document)  
* Tier 1 scope: accounts, structured intake, AI roadmap with reasoning, "not now" list, progress tracking  
* (09/10) LLM provider: Anthropic  
* (09/15) CONFIRMED BY PROFESSOR: Python \+ Kivy is required as the primary language/UI framework. Automatic zero otherwise. This reverses the 09/10 React/FastAPI/Supabase decision.  
* (09/15) CONFIRMED BY PROFESSOR: API calls to an AI agent are permitted, so the Anthropic SDK is approved.  
* (09/15) Stack: one Python application, MVC pattern (course requirement). UI: Kivy \+ KV language, multi-page via ScreenManager. Validation: Pydantic. Database: SQLite via built-in sqlite3. Settings: .ini file via built-in configparser (course requirement). AI: Anthropic Python SDK. Tests: pytest.  
* (09/15) Leadership: Sadia handed team lead to Tami.  
* No hosting/deployment: this is a desktop app, submitted with run instructions per the course outline.  
* (09/28) PROPOSED ROLE UPDATE: Arnav becomes Backend Lead going forward and owns controllers, backend architecture, application orchestration, and final backend integration.  
* (09/28) PROPOSED ROLE UPDATE: Sugam owns the AI Service domain going forward instead of general controller work or project-wide QA.  
* (09/28) Sugam's AI domain includes Anthropic SDK research/integration, prompt development, AI-response parsing and validation, retry/error behavior, AI-specific experiments, and AI-service prototypes.  
* (09/28) Sugam develops AI-service prototypes independently. Arnav reviews the backend-facing interface and integration requirements before the prototype becomes part of the production application.  
* (09/28) Sugam retains implementation ownership of the AI Service after review. Review does not transfer the subsystem to Arnav.  
* (09/28) Sugam's AI work may run ahead of the current implementation phase as research/prototyping so his learning schedule does not block the core MVC implementation.  
* (09/28) Tami's Frontend role and Sadia's Database/Models role remain unchanged.  
* (09/28) The new responsibility boundaries are forward-looking only. They do not reassign credit for work performed before this decision.
* (10/01) Settings Page scope decided: three persistent, per-user settings — theme (light/dark), editable weekly-hours (reuses intakes.weekly_hours), and account management (change password, change email) — persisted in a new settings table plus an update to the user's latest intake row, not config.ini, per the Phase 3 rule that app preferences stay in .ini and user data stays in the DB. Also added two roadmap actions reachable from Settings: Regenerate Roadmap (reuses existing generate_roadmap(user_id) — for when circumstances change) and Clear Roadmap Data (new clear_roadmap_data(user_id) — full reset; does not touch intake history).
* (10/06) Weekly Focus Panel (Milestone 2 dashboard feature) deferred: stays in the submitted features doc, built only after Phases 1-3 are done.
* (10/06) Milestone 2 pages declared in the submitted features doc: Intake, Career Paths, Resources Hub, Portfolio Log. AI Chat and Friends stay "if we have time."
* (10/13) Names: the Module Contract names are the source of truth (`log_out`, `AuthError`, `ValidationError`). Code is renamed to match the spec, not the other way around.
* (10/13) Errors: `AuthError`, `ValidationError`, and `AIServiceError` live in one shared errors file. Arnav names and places it, then adds the path under Errors in the Module Contract.
* (10/13) Login routing: after a successful `log_in`, the app calls `has_completed_intake(user_id)`. Users with no intake go to the intake screen; everyone else goes to the dashboard.
* (10/13) `generate_roadmap(user_id)` saves the roadmap and returns the full roadmap, in the same shape as `get_current_roadmap`.
* (10/13) Intake: the "If yes, link(s)" box is removed (`deployed` stays `yes | no`). `none` can't be combined with other answers in coursework or carrying. The screen enforces it and the controller rejects it with `ValidationError`.
* (10/13) Theme: each user's theme is saved in the `settings` table. `config.ini` holds only app-wide defaults (default theme, database path), because it's committed to the public repo.
* (10/13) Startup: `main.py` calls `init_db` once at startup so the tables exist before any screen runs.
* (10/13) Session: one `get_current_user_id()` in the controller layer will replace screens passing user_id to each other. Planned for after the Phase 1 switch.
* (10/13) Testing/QA: the tester role rotates. The tester for each phase is named at the start of that phase, runs that phase's gate checklist, and records the results.
* (10/19) Theme changed: each user's theme is saved in config.ini (sections like `[user_3]`), because the course requires the settings page's settings to persist in a .ini file. No settings table, and sign_up does not create a settings row. config.ini is generated on first run from the defaults in config.py and is not committed. Weekly hours and account changes still save to the database. Replaces the theme parts of the 10/01 and 10/13 decisions.
* (10/19) Shared errors: `AuthError`, `ValidationError`, and `AIServiceError` live in `exceptions.py` at the project root. Every layer imports them from there.
* (10/19) AI service contract agreed: `generate_roadmap_from_intake(intake_data: dict) -> dict` in services/ai.py, raising `AIServiceError` on failure. Details in the AI-service contract.
* (10/19) Model-layer function names agreed, including the Settings ones (update_latest_weekly_hours, update_email, update_password_hash, clear_roadmap_data) and config.get_user_theme / set_user_theme. Full list in the Model-layer contract.
* (11/03) Final UI adopted from the Milestone 3 UX/UI Design Document: white background; palette ink #34113F, blue #166088, mint #D4F2D2, crimson #931621; Inter for text and Lora for the Landing and Log in headlines; Lucide icons. Every signed-in page has a left sidebar (Dashboard, Career Paths, Resources Hub, Portfolio Log, Settings, Log out), replacing the top bar from the 10/27 wireframes. All colors live in views/theme.py.
* (11/03) Sign Up adds a Confirm password field. It's checked on the screen only; `sign_up(email, password)` doesn't change.
* (11/03) Intake is shown as 6 steps with Back and Next instead of one long form. Same `intake_data` shape and the same `save_intake(user_id, intake_data)` call.
* (11/16) Session done (completes the 10/13 Session item): views get the logged-in user from `get_current_user_id()` through views/controllers_api.py. Screens no longer pass user_id to each other.
* (11/16) Weekly Focus built (replaces the 10/06 deferral): `get_weekly_focus(user_id)` returns the next pending steps, 1 for under_5, 2 for 5_10, 3 for 10_15 and 15_plus.
* (11/16) Dark mode: views/theme.py has light and dark palettes with the same color names. The user's saved theme is applied when they log in, and the app goes back to light at log out. Switching theme rebuilds the screens, since Kivy widgets read their colors when they're created.
* (11/16) Project deadline moved to 11/26.
* (11/17) Final sprint scope: Career Paths, Resources Hub, and Portfolio Log are built as Phase 4 (specced under "Phase 4: Tier 2 pages"). AI Chat and Friends are cut. Portfolio Log is add, list, edit, and delete, with an optional link to a roadmap step; no status field. Feature freeze 11/23; final version on main 11/25.
* (11/17) Phase status: Phases 1-3 are implemented and merged (Settings controller in #17; step checkboxes and the Settings screen in #18). Their gates were never signed off one by one, so one Final QA gate (11/23 to 11/25, run by Sugam) covers Phases 1-4 instead. Phase 4 is open for building now.
* (11/17) Stubs: Tami owns views/controllers_api.py and dev_stubs/. When a controller function is added to this spec, Tami adds its export to controllers_api.py (real and stub blocks) and a matching stub in dev_stubs/, in the same PR as the screen that first uses it. Controller and model owners don't edit views/ or dev_stubs/.

Open (fill in as decided, with date):
* Whether the `users` model needs a username or display-name field in addition to the currently specified fields  
* Who writes Activity 4 (Testing & QA plan)

## **How the project covers the course requirements**

The app must have: a dashboard homepage with 3+ features; 4 additional pages each focused on a feature set; a settings page whose settings persist in a .ini/config file; a local or remote database; MVC architecture; Python/Kivy only.

This is the mapping from our submitted features:

* Dashboard (3+ features): roadmap steps with reasoning, the "not now" list, progress tracking, and the Weekly Focus panel (added 11/16). Four features on one screen.  
* Additional page 1: Intake questionnaire  
* Additional page 2: Career paths  
* Additional page 3: Resources hub  
* Additional page 4: Portfolio log
* Settings page: three persistent per-user preferences — theme (light/dark), editable weekly-hours, and account management (change password, change email) — plus two roadmap actions: Regenerate Roadmap (for when life changes and the current plan no longer fits) and Clear Roadmap Data (a full reset to start over). Theme persists per user in config.ini, which covers the .ini requirement; weekly-hours and account changes persist in the database (see 10/19 Decision Log). Regenerate reuses the existing generate_roadmap(user_id); Clear is a new function (below).

## **Shared Vocabulary**

Use these words to mean exactly this, in code and docs:

* **Intake**: the structured questionnaire a user fills once (or refills later). NOT called "survey," "quiz," or "onboarding" anywhere in code.  
* **Roadmap**: the generated plan. One active roadmap per user in Tier 1\.  
* **Step**: one item in a roadmap. Has reasoning attached. NOT called "task," "milestone," or "card."  
* **Not-now item**: one item on the not-now list, with reasoning. Part of the same generation as the roadmap.  
* **Status**: a step is either `pending` or `done`. Exactly these two strings in Tier 1\.  
* **Screen**: one Kivy page. Screen names (ScreenManager ids): `landing`, `login`, `signup`, `intake`, `dashboard`, `settings`, `career_paths`, `resources`, `portfolio`.

## **Architecture (MVC, one Python app)**

The app is one Python/Kivy application. The main pieces are:

* `main.py` starts the app and sets up the ScreenManager.
* `views/` contains Tami's Kivy screens and KV layouts.
* `controllers/` contains Arnav's application logic and connects views to services and models.
* `services/ai.py` contains Sugam's Anthropic calls, prompt, and response handling.
* `models/` contains Sadia's database code, split by table group.
* `config.py` reads and writes `config.ini`; `exceptions.py` holds the shared errors.
* `tests/` contains the pytest suites and manual checks.

`config.ini` is created from `config.py` on first run. It stores app defaults and each user's theme, and is not committed.

The basic flow is View -> Controller -> Service or Model. Views don't access the database, and models don't import Kivy. For roadmap generation, the controller sends intake data to the AI service, gets back a validated result, and asks the model layer to save it. The AI service never writes to SQLite itself.

## **Data Models (Database source of truth)**

Sadia owns the implementation in SQLite; everyone conforms to these names. All names snake\_case.

**users**

* id (primary key)  
* email (unique, required)  
* password\_hash (required; NEVER a plain password anywhere, including logs)  
* created\_at

> Open question: whether a username or display-name field should be added. Until the team decides and updates this section, the model remains exactly as listed above.

**intakes**

* id (primary key)  
* user\_id (foreign key \-\> users.id)  
* year: one of `freshman | sophomore | junior | senior`  
* major\_status: `declared | intending | deciding`  
* has\_pipeline: `yes | no | unsure`  
* coursework: list from `intro | oop | dsa | none`  
* skills: list of objects `{ language: python|cpp|java|js|other, level: class_only|small_solo|multi_file }`  
* project\_count: `0 | 1 | 2_3 | 4_plus`  
* biggest\_project\_type: `solo | team | tutorial | ai_generated | none`  
* deployed: `yes | no`  
* carrying: list from `online_course | leetcode | hackathons | club_leadership | research | certifications | none`  
* weekly\_hours: `under_5 | 5_10 | 10_15 | 15_plus`  
* credit\_load: `12_15 | 16_18 | 19_plus`  
* goal: `internship | first_project | explore_cs | fundamentals`  
* free\_text (optional, max \~500 chars)  
* created\_at

(List/object fields are stored as JSON strings in SQLite; models handle the json.dumps/loads so nobody else does.)

**roadmaps**

* id (primary key)  
* user\_id (foreign key \-\> users.id)  
* intake\_id (foreign key \-\> intakes.id)  
* generated\_at

**roadmap\_steps**

* id (primary key)  
* roadmap\_id (foreign key \-\> roadmaps.id)  
* position (integer, display order)  
* title  
* description (what it is)  
* reasoning (why this, why now, for this user)  
* est\_time (human string, e.g. "2-3 weeks")  
* status: `pending | done`

**not\_now\_items**

* id (primary key)  
* roadmap\_id (foreign key \-\> roadmaps.id)  
* title  
* reasoning (why to skip it for now)

Theme has no table: it's saved per user in config.ini (see 10/19 Decision Log). weekly_hours is updated in place on the user's latest intakes row; email and password are updated in place on users.

Tier 2 tables (career_paths, resources, portfolio_entries) are specced under "Phase 4: Tier 2 pages" in the Phase plan. Chat is cut.

## **Module Contract (how views, controllers, services, and models connect)**

Replaces the old HTTP endpoint contract: same names and shapes, now Python function signatures.

The contracts below describe how the parts connect. Tami's views call controller functions through `views/controllers_api.py`; switching between real controllers and `dev_stubs/` should only require changing that file (see the 11/17 Decision Log).

Arnav owns controller/application orchestration going forward.

Sadia owns model/database functions.

Sugam's AI service is called through the controller layer.

### **Auth (controllers/auth.py)**

Forward owner: Arnav.

* `sign_up(email, password) -> user_id` (hashes password, creates user, raises on duplicate email)  
* `log_in(email, password) -> user_id` (raises on bad credentials)  
* `log_out()` (clears current session state)  
* `get_current_user_id() -> user_id or None` (the session: the one place the logged-in user is tracked; set by `sign_up` and `log_in`, cleared by `log_out`). Views never pass identity around themselves.

> Routing (decided 10/13): after `log_in` succeeds, the app calls `has_completed_intake(user_id)` (in controllers/intake.py) to pick `intake` or `dashboard`. `log_in` itself still just returns user_id.

### **Intake and roadmap (controllers/intake.py, controllers/roadmap.py)**

Forward owner: Arnav.

Existing controller contract:

* `save_intake(user_id, intake_data) -> intake_id` (intake_data validated by Pydantic against the intakes shape; raises `ValidationError` if `none` is combined with other answers in coursework or carrying)
* `has_completed_intake(user_id) -> bool` (True if the user has at least one saved intake; used for login routing)
* `generate_roadmap(user_id) -> roadmap` (gets the latest intake, uses the AI service, validates, saves through Sadia's models, and returns the full roadmap in the same shape as `get_current_roadmap`)
* `get_current_roadmap(user_id) -> roadmap with steps ordered by position + not_now_items`
* `set_step_status(step_id, status) -> None` (status must be `pending` or `done`)
* `get_weekly_focus(user_id) -> list of steps` (the next pending steps in position order: 1 for under_5, 2 for 5_10, 3 for 10_15 or 15_plus; `[]` if there's no roadmap yet; raises `ValidationError` if there's no intake)

### **Settings (controllers/settings.py)**

Forward owner: Arnav.

* `get_settings(user_id) -> settings_data` (combines the theme from config.ini via config.get_user_theme with weekly_hours from the user's latest intake, for the Settings screen to display)
* `update_theme(user_id, theme) -> None` (saves through config.set_user_theme; only `light` or `dark`)
* `update_weekly_hours(user_id, weekly_hours) -> None` (updates weekly_hours on the user's latest intake row; does not create a new intake)
* `change_password(user_id, current_password, new_password) -> None` (raises AuthError if current_password is wrong; reuses the hashing logic from sign_up)
* `change_email(user_id, new_email) -> None` (raises on duplicate email, same as sign_up)
* `regenerate_roadmap(user_id) -> roadmap` (calls `generate_roadmap(user_id)`)
* `clear_roadmap_data(user_id) -> None` (deletes all of the user's roadmaps, including history, along with their steps and not-now items, for a full reset; does not touch intake history, so the user can regenerate from their existing intake or redo intake first)

### **Model-layer contract**

Owner: Sadia.

Agreed 10/19. Every function takes an open sqlite3 connection first; the controller opens and closes it.

`models/db.py`

* `get_connection(db_path=None) -> sqlite3.Connection`
* `init_db(conn) -> None` (creates every table if missing; called once at startup from main.py)

`models/users.py`

* `create_user(conn, email, password_hash) -> user_id` (raises sqlite3.IntegrityError if the email is taken; the controller turns it into AuthError)
* `get_user_by_email(conn, email) -> user dict or None`
* `get_user_by_id(conn, user_id) -> user dict or None`
* `update_email(conn, user_id, new_email) -> None` (raises sqlite3.IntegrityError if the email is taken)
* `update_password_hash(conn, user_id, password_hash) -> None`

`models/intakes.py`

* `save_intake(conn, user_id, intake_data) -> intake_id`
* `get_latest_intake(conn, user_id) -> intake dict or None` (list fields decoded back to lists)
* `update_latest_weekly_hours(conn, user_id, weekly_hours) -> bool` (False if the user has no intake)

`models/roadmaps.py`

* `create_roadmap(conn, user_id, intake_id, steps, not_now_items) -> roadmap_id` (one transaction; nothing is saved if any row fails)
* `get_current_roadmap(conn, user_id) -> roadmap dict or None` (latest roadmap, steps in position order, plus its not-now items)
* `set_step_status(conn, step_id, status, user_id) -> bool` (status must be `pending` or `done`, else ValueError; only updates a step this user owns; False if nothing matched)
* `clear_roadmap_data(conn, user_id) -> None` (deletes all of the user's roadmaps with their steps and not-now items; intakes are untouched)

`config.py` (not a model, but the Settings controller calls it)

* `get_user_theme(user_id, path=None) -> str` (falls back to the app default theme)
* `set_user_theme(user_id, theme, path=None) -> None` (raises ValueError unless `light` or `dark`)

Not built yet: clear_roadmap_data (Sadia, due 11/18). The others merged in #13.

### **AI-service contract**

Owner: Sugam.

The service is responsible for:

* Anthropic SDK interaction;  
* prompt construction;  
* raw AI response handling;  
* JSON parsing;  
* AI-output validation;  
* retry-once behavior;  
* AI-specific failure handling;  
* environment/API-key handling.

The service receives the structured information needed for generation from the controller and returns either:

* a validated result conforming to the LLM Output Contract; or  
* `AIServiceError`.

Agreed 10/19:

* `generate_roadmap_from_intake(intake_data: dict) -> dict`
* intake_data: the user's intake answers only, the same shape save_intake takes. No id, user_id, created_at, database connection, or session.
* Returns: the validated dict from the LLM Output Contract (`steps` and `not_now`). Never raw text, a JSON string, or an SDK response object.
* Raises: `AIServiceError` from exceptions.py when a valid result still can't be produced after the one retry.
* The controller saves `not_now` as not-now items; `get_current_roadmap` returns them as `not_now_items`.

The AI service does NOT:

* query SQLite;  
* save roadmap rows;  
* access Kivy views;  
* manage session state;  
* decide which user's intake should be used;  
* decide persistence policy.

### **Errors**

Controllers/services raise our own exception types (e.g. `AuthError`, `ValidationError`, `AIServiceError`) with a human-readable message.

All three live in `exceptions.py` at the project root (decided 10/19). Every layer imports them from there; no layer defines its own copy.

Views catch them and show the message; views never crash on an expected failure.

## **LLM Output Contract (AI integration source of truth)**

The generation prompt must instruct the model to return ONLY this JSON, no prose, no markdown fences:

* {  
*   "steps": \[  
*     { "title": "...", "description": "...", "reasoning": "...", "est\_time": "..." }  
*   \],  
*   "not\_now": \[  
*     { "title": "...", "reasoning": "..." }  
*   \]  
  }

Rules:

* 5 to 9 steps, 2 to 5 not\_now items.  
* `services/ai.py` validates every required field exists before anything is returned to the controller.  
* Malformed response: strip markdown fences if present, retry once, then raise `AIServiceError`.  
* Never save a partial roadmap.  
* The API key lives in a .env file (gitignored) or environment variable, NEVER in code, NEVER in config.ini (config.ini is a plain-text settings file; the key is a secret).
* reasoning fields must reference the user's actual intake (their hours, their carrying list, their level), not generic advice. This is the product's whole identity.

## **AI-service development**

Sugam owns the AI service. The plan is to try things in a small standalone prototype first, then connect it to the app once the output follows the contract. Research for later phases can happen while the rest of the app is being built.

Before the prototype becomes `services/ai.py`, Sugam should be able to explain it and Arnav should check the controller-facing interface, error flow, and integration. If the shared function or data shape needs to change, bring that to the team first. Sugam continues to own the AI-service implementation after review; a prototype does not become production code automatically.

## **Phase plan and research briefs**

The phases below are how we broke the work up. The original plan was to finish each phase's gate before starting the next. On 11/17, the team changed the final sprint plan: Phases 1-3 were already merged, Phase 4 could start, and one Final QA gate would cover all four (see the 11/17 Decision Log). Research for later work can still happen early.

### **Phase 1: Skeleton (Accounts \+ Intake, features F1 \+ F2)**

Phase 1 completion status: **implemented and merged; checked by the Final QA gate (11/17)**.

Phase 1 was built under the role split we had at the time. For the next phase, Tami handles the Kivy screens, Arnav the controller work, Sadia the database and config, and Sugam starts exploring the AI service.

  #### **Sugam — getting ready for Phase 2**

The first AI experiment can be a small script: pass in a sample intake, send a prompt to Anthropic, and see what comes back. That gives Sugam a place to try the SDK and JSON before connecting anything to the app.

#### **Phase 1 test checklist**

The Phase 1 tester (named at the start of the phase, see Decision Log) must verify:
* two users see only their own data;  
* every intake field round-trips;  
* password appears nowhere in plain text;  
* under-5-minute intake completion.

  ### **Gate to Phase 2**

Before moving to Phase 2, the team needs to agree Phase 1 is ready, pass the checklist, fix any blocking issues, and write down who signed off.

### **Phase 2: The Brain (Roadmap \+ Not-now, features F3 \+ F4)**

#### **Tami — Frontend**

Tami builds the dashboard: show the roadmap in order, keep the reasoning visible, make the not-now items easy to tell apart, and show that generation is in progress without freezing the screen. Views still go through the controller functions.

#### **Arnav — Backend Lead / Controllers**

The controller-to-AI-service contract was agreed on 10/19. Arnav handles `generate_roadmap` and `get_current_roadmap`: get the latest intake through Sadia's model, pass the agreed data to Sugam's service, then save the validated result through the model layer. He also handles app-level errors and the integration review. A stub AI service is fine while Sugam's prototype is still underway.

Arnav owns the connection between the pieces; Sugam owns the inside of the AI service.

#### **Sadia — Models / Database**

Sadia handles saving and reading roadmaps, steps, and not-now items. The current roadmap is the newest one, but older roadmaps stay in history. User data still needs to stay separate. The model function names were agreed on 10/19 and are listed in the Model-layer contract.

#### **Sugam — AI Service**

For Sugam's AI work, the main questions are: does the prompt give meaningfully different plans for an overloaded student (19+ credits, several commitments, few weekly hours) and someone new to CS (deciding their major, little experience, few commitments)? Does the reasoning use their intake? The service also needs to parse and check the response, handle bad JSON or API errors, retry malformed output once, and raise `AIServiceError` rather than return a partial roadmap. Once the prototype follows the contract, Sugam can walk Arnav through it and they can work out the integration together.

   #### **Gate to Phase 3**

Before moving on, we wanted to check:

* both standing AI profiles generate valid roadmaps;  
* outputs are meaningfully different where the intake differs;  
* reasoning references intake specifics;  
* malformed-response behavior fails cleanly;  
* invalid/partial roadmaps are never persisted;  
* roadmap generation/persistence works end to end;  
* View \-\> Controller \-\> AI Service \-\> Model boundaries are preserved;  
* blocking Phase 1/2 regression failures are resolved.

That phase's tester coordinates the cross-system gate. Component owners still test their own areas.

### **Phase 3: Alive (Progress \+ Settings, feature F5 \+ course-required settings page)**

#### **Tami — Frontend**

Tami adds the step checkboxes and Settings screen.

#### **Arnav — Backend**

Arnav handles settings through the controller layer, step updates, and any backend fixes needed to keep the MVC boundaries working.

#### **Sadia — Models / Database**

Sadia handles saving step status and the model/config pieces needed by Settings. The 10/19 decision is that each user's theme goes in `config.ini`; weekly hours stay on the latest intake, and there is no settings table.

#### **Sugam — AI Service**

Sugam stays on the AI service rather than taking on Settings or progress work. He can keep testing API failures, prompt regressions, unusual intake combinations, and response consistency, and fix issues that show up.

  #### **Gate**

* step status persists after closing/reopening;  
* settings persist correctly;  
* Phase 1 functionality still works;  
* Phase 2 roadmap generation still works;  
* AI-service errors still fail cleanly;  
* full end-to-end run passes on a fresh clone using only README run instructions.

### **Phase 4: Tier 2 pages (Career Paths, Resources Hub, Portfolio Log)**

For this phase, we planned three more pages: Career Paths, Resources Hub, and Portfolio Log. Tami handles the screens and navigation, Arnav the controllers and app flow, and Sadia the tables and persistence. The Decision Log lists Sugam for seed content and the Final QA gate. Any AI-backed work would need its own team decision.

AI Chat and Friends are cut for this semester (11/17 Decision Log).

#### **Tier 2 spec (11/17): Career Paths, Resources Hub, Portfolio Log**

These are the names the team agreed to build to: snake_case, models take an open connection first, controllers open and close it, and views call controllers through `views/controllers_api.py`. AI Chat and Friends were cut (11/17 Decision Log).

##### **Data models**

**career_paths** (seeded content, read-only in the app)

* id (primary key)
* slug (unique): `software_engineering | data | security | machine_learning`
* title (e.g. "Software Engineering")
* summary (1-2 sentences: what the work is)
* day_to_day (2-3 sentences: what a normal week looks like)
* skills: list of strings (stored as JSON)
* first_steps: list of strings, 3-5 things a beginner can do this semester (stored as JSON)
* position (integer, display order)

**resources** (seeded content, read-only in the app)

* id (primary key)
* title
* url (starts with `https://`)
* category: `learning | practice | tools | communities | career`
* why (one sentence: why it's on the list)
* is_free: `0 | 1`
* position (integer, display order within the whole list)

**portfolio_entries** (each user's own records)

* id (primary key)
* user_id (foreign key -> users.id)
* entry_type: `project | course | hackathon | application | other`
* title (required, 1-120 characters)
* start_date (required, `YYYY-MM-DD`)
* link (optional, starts with `http://` or `https://`)
* note (optional, max 500 characters: what you did, or what the course covered)
* step_id (optional, foreign key -> roadmap_steps.id: the step this entry completes)
* created_at

> `clear_roadmap_data` deletes roadmap steps, so before it deletes them it sets `step_id` to NULL on that user's portfolio entries. The entries themselves are kept.

##### **Seed content**

`models/seed_data.py` holds two plain lists, `CAREER_PATHS` and `RESOURCES`. Each item is a dict with exactly the fields above (minus `id`). Sugam writes the content; Sadia's seed functions load it. 4 career paths and about 15 resources, at least 2 per category.

##### **Model-layer additions (Sadia)**

`models/career_paths.py`

* `create_table(conn) -> None`
* `seed(conn) -> None` (inserts `CAREER_PATHS` only if the table is empty, so it's safe on every start)
* `list_career_paths(conn) -> list of dicts` (in position order; skills and first_steps decoded back to lists)

`models/resources.py`

* `create_table(conn) -> None`
* `seed(conn) -> None` (inserts `RESOURCES` only if the table is empty)
* `list_resources(conn, category=None) -> list of dicts` (in position order; filtered when category is given)

`models/portfolio.py`

* `create_table(conn) -> None`
* `add_entry(conn, user_id, entry) -> entry_id`
* `list_entries(conn, user_id, entry_type=None) -> list of dicts` (newest start_date first, then newest id; filtered when entry_type is given)
* `update_entry(conn, user_id, entry_id, entry) -> bool` (False if no entry with that id belongs to this user)
* `delete_entry(conn, user_id, entry_id) -> bool`

`models/db.py`: `init_db` also creates the three tables and runs both `seed` functions.

##### **Controller additions (Arnav)**

`controllers/content.py`

* `list_career_paths() -> list of career paths`
* `list_resources(category=None) -> list of resources` (raises `ValidationError` for an unknown category)

`controllers/portfolio.py`

* `add_portfolio_entry(user_id, entry_data) -> entry_id`
* `list_portfolio_entries(user_id, entry_type=None) -> list of entries`
* `update_portfolio_entry(user_id, entry_id, entry_data) -> None`
* `delete_portfolio_entry(user_id, entry_id) -> None`

`entry_data` is a dict: `entry_type`, `title`, `start_date`, and optionally `link`, `note`, `step_id`. The controller validates it with a Pydantic model (`PortfolioEntryData`) and raises `ValidationError` with a readable message for bad input. If `step_id` is given, it must be a step in the user's current roadmap. If the model returns False (no such entry for this user), the controller raises `ValidationError("Entry not found.")`.

##### **Screens (Tami)**

* `career_paths`: the four paths on the left, the selected path's details on the right. Calls `list_career_paths()`.
* `resources`: category chips and a search box (search filters titles on the screen), a grid of cards with "Why it's here" and an Open button that opens the url in the browser. Calls `list_resources(category)`.
* `portfolio`: a summary bar (count per type), a type filter, the entry list with edit and delete, and an Add entry form. Calls the four portfolio functions. "Link to a step" offers the steps from `get_current_roadmap`.

##### **Dates**

* Sugam: seed_data.py content by Wed 11/18
* Sadia: models and seeds by Fri 11/20
* Arnav: controllers by Sat 11/21
* Tami: screens by Sun 11/22 (built against dev_stubs first, then switched)

##### **Final QA gate (11/23 to 11/25)**

One gate for everything, replacing the separate Phase 1-3 sign-offs (11/17 Decision Log). Sugam runs it on a clean install (fresh clone, new venv, `pip install -r requirements.txt`, no devoyage.db or config.ini), records pass or fail for each line in the Testing section, and sends failures to the owner. The project is done when every line passes on main.

1. `python -m pytest` passes with no failures.
2. Sign up, finish the intake in under 5 minutes, and a roadmap with 5-9 steps and 2-5 not-now items appears.
3. Check off a step, log out, log back in: the step is still done and Progress and Weekly Focus match.
4. Settings: theme, weekly hours, email, and password changes still apply after closing and reopening the app. Weekly Focus shows 1, 2, or 3 steps to match the hours.
5. Clear roadmap data removes the roadmap and keeps the intake; Regenerate builds a new one.
6. Career Paths shows all 4 paths; Resources Hub filters by category and Open launches the browser.
7. Portfolio Log: add, edit, filter, and delete entries; they persist after restarting the app; a second account can't see the first account's entries.
8. Turning off the internet before generating shows the error card instead of crashing.

## **Backend and AI work**

Arnav handles controllers, app flow, and connecting the AI service to Sadia's models. Sugam handles Anthropic, prompts, response parsing, validation, and AI-service errors. The controller doesn't need to know Anthropic request details or raw response formats; the AI service doesn't use Kivy, manage sessions, or write to SQLite. Bring shared contract changes to the team before implementing them.

We can experiment separately while learning. Before code goes into `services/ai.py`, it needs to follow the LLM Output Contract, handle keys and expected errors properly, and use the agreed interface. Arnav reviews the integration, and Sugam should be able to explain the code. Prototype-only pieces should be removed.

## **Testing / QA**

We test each phase, with the tester rotating (see the Decision Log). Everyone checks their own part first:

* Tami: frontend behavior;  
* Arnav: controllers/backend orchestration;  
* Sadia: models/database/config;  
* Sugam: AI-service behavior.

The phase tester pulls together the checklists, cross-part tests, regression checks, QA notes, and sign-off.

The phase isn't ready to move on until the tester has run and recorded the gate checklist. For the final sprint, the 11/17 plan uses one gate for Phases 1-4.

## **How we're working**

We work on feature branches and open a PR before merging; at least one other person should review it. `main` should stay usable. Don't commit secrets: `.env` is gitignored, and `config.ini` doesn't hold secrets.

Each person should be able to explain their part, including AI-assisted code. Prototypes are for trying things out, not production code by default. Keep decisions and contract changes in this file, and ask in the group chat if you're stuck for more than an hour instead of changing someone else's work without checking.

The rubric also gives a lot of weight to process and documentation: meeting minutes every two weeks (15%, tracked by the lead), individual journals at each milestone, and time for the Figma design document (20%).
