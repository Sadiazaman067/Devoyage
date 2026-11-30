# Devoyage

**A personalized roadmap generator for CS freshmen and sophomores. Built by CS students, for the freshmen we used to be.**

CS freshmen trying to break into tech face a flood of contradictory guidance: grind
LeetCode, get certifications, build projects, do research, use AI, avoid AI. There's
no way to tell what's true, what applies to them, or why. The problem isn't a lack
of information. Rather, it's the lack of trustworthy, personalized structure.

Devoyage turns the tech noise into a sequenced, semester-scale plan. A student answers a
short structured intake (under 5 minutes), and gets:

- **A roadmap** where every step carries plain-language reasoning: what it is, why it
  comes next *for them*, and roughly how long it takes
- **A "Not Now" list**: things this specific student should deliberately ignore for
  the moment, and why. Nobody online tells students what to drop. We do.
- **Weekly Focus and progress tracking** across the semester

Plus **Career Paths**, a **Resources Hub**, a **Portfolio Log**, and a **Settings** page.

CSC 317 group project (Group 2), Fall 2026.

## Requirements

| | Version |
|---|---|
| Python | **3.13** (tested on 3.13.7). Kivy 2.3.1 does not support Python 3.14, so use 3.13. |
| Kivy | 2.3.1 |
| Pydantic | 2.13.5 |
| Anthropic Python SDK | 1.16.0 |
| python-dotenv | 1.2.4 |
| passlib / bcrypt | 1.7.4 / 4.0.1 |
| pytest | 9.1.1 |

All of these install from `requirements.txt`. Runs on Windows and macOS.

You also need an **Anthropic API key** to generate roadmaps (see step 4 below).

## Setup and run

### 1. Get the code

Clone the repository, or unzip the submitted project folder, and open a terminal in
the project folder (the one that contains `main.py`).

```
git clone https://github.com/Sadiazaman067/Devoyage.git
cd Devoyage
```

### 2. Create and activate a virtual environment (Python 3.13)

**Windows (PowerShell):**

```
py -3.13 -m venv venv
.\venv\Scripts\Activate.ps1
```

If PowerShell says running scripts is disabled, run this once in the same window, then activate again:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

**macOS (Terminal):**

```
python3.13 -m venv venv
source venv/bin/activate
```

Your prompt should now start with `(venv)`.

### 3. Install the dependencies

```
pip install -r requirements.txt
```

### 4. Add the Anthropic API key

Create a file named `.env` in the project folder (next to `main.py`) containing one line:

```
ANTHROPIC_API_KEY=your-key-here
```

The quickest way to create it, with your key in place of `your-key-here`:

- **Windows (PowerShell):** `Set-Content -Path .env -Value "ANTHROPIC_API_KEY=your-key-here"`
- **macOS:** `echo "ANTHROPIC_API_KEY=your-key-here" > .env`

**For grading:** the team's key is in `API_KEY.docx`, submitted with the project.
It is not in the repository, and `.env` is in `.gitignore`. The key expires on
**December 20, 2026**. After that date, roadmap generation shows an error until a
new key is added to `.env`.

Without a key the app still opens and every page works, but generating a roadmap
shows an error message instead of a roadmap.

### 5. Run the app

```
python main.py
```

The window opens maximized. On the first run the app creates `devoyage.db` (the
SQLite database) and `config.ini` (app settings) in the project folder. Both are
generated files and are not in the repository.

### 6. Run the tests (optional)

```
python -m pytest
```

All tests should pass. The tests use their own temporary database and don't need an API key.

## Using the app

1. On the landing page, click **Get started** and create an account (any email, password of 8+ characters).
2. Answer the 6-step intake. Your roadmap generates afterward, which takes a few seconds.
3. Use the sidebar to move between **Dashboard**, **Career Paths**, **Resources Hub**,
   **Portfolio Log**, and **Settings**.

## Troubleshooting

| Problem | Fix |
|---|---|
| `pip install` fails while installing Kivy | Check `python --version` inside the venv. It must be 3.13. Delete the `venv` folder and repeat step 2 with Python 3.13. |
| The roadmap shows "ANTHROPIC_API_KEY is not configured" | The `.env` file is missing or in the wrong folder. It must sit next to `main.py`, be named exactly `.env` (not `.env.txt`), and contain `ANTHROPIC_API_KEY=...`. Restart the app after adding it. |
| PowerShell won't activate the venv | Run the `Set-ExecutionPolicy` line from step 2, then activate again. |

## Tech

Python 3.13 · Kivy 2.3.1 (KV language, ScreenManager) · SQLite · configparser (`config.ini`) ·
Pydantic · Anthropic Claude API · pytest

Desktop application, MVC architecture. Views call controllers only through
`views/controllers_api.py`; controllers call the models and the AI service.

## Repository layout

```
main.py              app entry point: window setup and ScreenManager
config.py            reads and writes config.ini (app settings, per-user theme)
models/              SQLite database access and seed content
views/               Kivy screens (.py) and their layouts (.kv)
controllers/         logic between the views and the models / AI service
services/ai.py       roadmap generation with the Anthropic API
dev_stubs/           in-memory stand-ins for controllers, for UI work without a key or database
tests/               pytest suite
PROJECT_SPEC.md      the team's spec: data models, function contracts, decisions
```

## Team

| | |
|---|---|
| Oluwatamilore (Tami) Bamidele-Sanni | Team lead · Frontend (Kivy views, UI design) |
| Arnav Karn | Backend lead (controllers) |
| Sadia Zaman | Database (models) · Config |
| Sugam Parajuli | AI service · QA |
