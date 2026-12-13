# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this repo is

Two things in one working tree:

1. **A capstone application** that grows one layer per week across a 30-week Agentic AI &
   RAG Engineering programme — a question-answering assistant over a small document corpus.
2. **The teaching pack** that produces it: per-week notebooks, run sheets, participant
   activity plans, and instructor build scripts.

The application is deliberately **behind** the teaching pack. The code in `api/`, `src/`,
`ui/` and `tests/` reflects only the week that has already been taught. See the hard rules.

## Commands

```bash
# setup (once)
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements_w2.txt -r requirements.txt

# the service
uvicorn api.main:app --reload --port 8000        # docs at /docs
curl http://localhost:8000/health

# tests
pytest                                            # 4 tests, fully mocked, no network

# the UI (API must be running)
streamlit run ui/app_streamlit.py --server.port 8501

# the batch pipeline, no server needed
python -m src.pipeline.pipeline                   # writes results.json + results.db
python -m src.pipeline.query_results --runs

# load
python scripts/stress_test.py --requests 50 --concurrent 10

# full week-3 lab verification, 24 steps
bash RUN_W3.sh
```

Notebooks must execute with `OPENAI_API_KEY` unset:

```bash
jupyter nbconvert --to notebook --execute notebooks/wkNN_dayN_*.ipynb --stdout > /dev/null
```

## Layout

```
api/            FastAPI app — api.main:app
src/pipeline/   async pipeline, Pydantic settings, JSON logging, SQLite store, fake LLM
ui/             Streamlit front-end, talks to the API on port 8000
tests/          pytest, fully mocked
scripts/        stress_test.py
reference/      instructor reference copies; not imported by the app
data/           questions.csv
course/         participant-facing weekly material — see course/README.md
notebooks/      wkNN_dayN_<slug>.ipynb
instructor/     LOCAL ONLY — teaching notes, prep, forward solutions, release tooling
architecture.md the capstone's target architecture and the week → component matrix
```

### How the application is wired

`Settings` (`src/pipeline/settings.py`) is constructed at import time and decides
**fake or real LLM**: fake when there is no `OPENAI_API_KEY`, and `USE_FAKE=true` forces
fake either way. `src/pipeline/pipeline.py` branches on that flag at module load, so the
whole stack runs offline by default. `api/main.py` keeps a **separate public contract**
(`Question.question` / `Answer.content`) from the pipeline's internal models
(`.text`) and translates at the handler — that separation is locked in ADR 0002 and must
not be collapsed.

## Hard rules

### 1 · Never push, and never run git push

Material is released to participants one week at a time, on the morning of the class.
`scripts/release_week.sh` copies files into the participant paths and **prints** the git
commands — Indrajit runs them. Do not commit or push unless explicitly asked.

### 2 · Never let a brand name or a PDF into a commit

The GitHub remote is public. Never commit the names of the institution, the programme
provider or the lab platform vendor; write **"the lab VM"** or **"the lab environment"**.
Never commit a PDF unless Indrajit names that specific file. The forbidden names are
listed only in `.git/hooks/pre-commit`.

Ignore patterns for those names live in `.git/info/exclude`, never in `.gitignore` —
`.gitignore` is itself pushed, so listing the names there would publish the very words
being hidden. `.git/hooks/pre-commit` blocks staged PDFs and brand names in both paths
and added lines; `--no-verify` is the deliberate, explicitly-approved override.

Before any commit, grep the staged paths for the forbidden names. The list itself is not
written down in any tracked file — it lives in `.git/hooks/pre-commit`, which stays on this
machine. `instructor/tools/check_week.py` reads it from there for the same reason.

### 3 · Do not complete the project

The participant builds it. The working tree stays at the week currently being taught.
Working code for any later week goes in `instructor/weeks/week-NN/solutions/`, never into
`api/`, `src/`, `ui/` or `tests/`. If a change would make the repo able to do something the
class has not yet built, it is in the wrong place.

### 4 · `instructor/` is local only, with one named exception

It is excluded in `.git/info/exclude`. Teaching notes, prep, timings, grading guidance and
any week's forward material must never reach GitHub.

**The one exception is reference solutions.** `instructor/weeks/week-NN/solutions/` ships to
participants as the tag `wNN-solution`, built by `release_week.sh <NN> --solution`, and only
after that week's lab has closed. The script enforces the ordering: it refuses to build a
solution tag unless `wNN` is already on the remote, and refuses when the solutions directory
is empty. The files are hashed straight into the tag under `course/week-NN/solutions/`, so
they are never tracked in the working tree and no `instructor/` path appears in any
published tree. The plain `wNN` tag always excludes `solutions/`.

Nothing else in `instructor/` is publishable.

### 5 · Course decks are read, never copied

The source decks live outside this repo, under `~/Downloads/`. The exact folder is named
in `instructor/README.md`, which is local-only — it is not repeated here because this file
is pushed. Read a deck with `pdftotext -layout "<path>" -`. Do not copy a deck into the
repo, quote one at length, or reproduce its branding in anything written here.

When two decks disagree, the **later** week's "where we are" recap wins — the later decks
are the revised truth.

## Writing weekly material

`course/STYLE.md` is binding. The short version:

- **Notebooks** use inline-styled HTML and inline SVG. Inline `style=` attributes only —
  no `<style>` blocks or CSS classes, because Colab strips them. Always set `background`
  and `color` together so dark themes stay readable. Every block names its kind in words,
  so meaning survives when styling is stripped.
- **Markdown** uses tables, blockquotes and Mermaid. No styled HTML — GitHub removes it.
- Every notebook runs with no API key via the stand-in model, has one `RUN_REAL` flag,
  follows each code cell with an expected-output block, and ends each section with a
  testable checkpoint.

The per-week deliverable set and the order to build it in are in `course/README.md`.

## Class shape

Two 3-hour classes a week, 10:00–13:00, Day 1 and Day 2. Each class sets after-class work
that runs across the rest of the week; the week closes with a push by Friday.

Weekly material carries **only Day 1 and Day 2 sections**, each split into "in class" and
"after class". There are no Day 3, 4 or 5 sections — work that used to sit there either
folds into Day 2 · after class or becomes an explicitly optional section.

Agendas are built from the deck's own minute allocations.
