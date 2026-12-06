# Week 3 — Participant Guide and Exercise

FastAPI + Streamlit UI + Testing · repository: `https://github.com/IsinghGitHub/RAGProject`

| Section | Use it for |
|---|---|
| [1. What we built](#1-what-we-built) | The big picture |
| [2. Setup](#2-setup) | Getting the project on your machine |
| [3. Run it](#3-run-it) | Starting the API and the UI |
| [4. The code, explained](#4-the-code-explained) | Reading `api/main.py` |
| [5. Tests](#5-tests) | Running and reading pytest |
| [6. Concepts in one line each](#6-concepts-in-one-line-each) | Quick revision |
| [7. When something goes wrong](#7-when-something-goes-wrong) | Error messages and fixes |
| [8. Exercise (60 min)](#8-exercise-60-min) | Your Week 3 hands-on |
| [9. References](#9-references) | Further reading |

---

## 1. What we built

```
Browser (Streamlit, port 8501)      curl / any other caller
            │                               │
            └───────────── HTTP ────────────┘
                            ▼
                 FastAPI app (port 8000)          api/main.py
                 /ask   /ask_batched   /health
                            ▼
                 Week 2 pipeline                  src/pipeline/
                 ask_llm, retry, fake LLM
                            ▼
                 LLM (real, or fake if no key)
```

| Folder | Contains |
|---|---|
| `api/` | The FastAPI app |
| `ui/` | The Streamlit page |
| `src/pipeline/` | Week 2 pipeline: settings, fake LLM, `ask_llm`, retry |
| `tests/` | pytest tests |
| `scripts/` | `stress_test.py` |
| `reference/` | Reference copies and the ADR template |

| Endpoint | Method | Returns |
|---|---|---|
| `/health` | GET | `{"status": "ok"}` |
| `/ask_batched` | POST | The whole answer as JSON |
| `/ask` | POST | The answer streamed word by word |

---

## 2. Setup

Do this once.

```bash
git clone https://github.com/IsinghGitHub/RAGProject.git
cd RAGProject
git checkout -b week3-fastapi

python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements_w2.txt -r requirements.txt
```

**Every new terminal:** `cd RAGProject` and `source .venv/bin/activate` first.

**LLM mode**

| Situation | What the project does |
|---|---|
| No `OPENAI_API_KEY` set | Uses the fake LLM: canned answers, no network, no cost |
| Key set (in `.env` or the environment) | Calls the real LLM |
| `USE_FAKE=true` | Forces the fake LLM even with a key |

Never commit the `.env` file.

---

## 3. Run it

All commands run from the `RAGProject` folder.

### Terminal 1 — the API

```bash
uvicorn api.main:app --reload --port 8000
```

Wait for `Application startup complete.` Leave it running.

### Terminal 2 — call it

**Health**

```bash
curl http://localhost:8000/health
# {"status":"ok"}
```

**Batched (full JSON answer)**

```bash
curl -X POST http://127.0.0.1:8000/ask_batched \
  -H "Content-Type: application/json" \
  -d '{"question": "What is RAG?"}'
# {"content":"RAG combines retrieval ...","cost_usd":0.0001,"retries":0}
```

**Streaming (words arrive one at a time)**

```bash
curl -N -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is RAG?"}'
```

`-N` turns off curl's buffering so you see each word arrive.

**In the browser:** `http://localhost:8000/docs` → pick an endpoint → **Try it out** → **Execute**.

### Terminal 3 — the Streamlit UI

```bash
streamlit run ui/app_streamlit.py --server.port 8501
```

Open `http://localhost:8501`, type a question, press **Ask**. The API in terminal 1 must be running.

### Stop anything

`Ctrl+C` in its terminal.

---

## 4. The code, explained

`api/main.py` in five parts.

**1. The public models — the API contract**

```python
class Question(BaseModel):      # what callers must send
    question: str

class Answer(BaseModel):        # what the service promises to return
    content: str
    cost_usd: float
    retries: int
```

A request that does not match `Question` is rejected with `422` before your code runs.

**2. The app object**

```python
app = FastAPI(title="Capstone API", version="1.0.0")
```

This is what `uvicorn api.main:app` runs: file `api/main.py`, variable `app`.

**3. The JSON endpoint**

```python
@app.post("/ask_batched", response_model=Answer)
async def ask_batched(q: Question) -> Answer:
    pipeline_q = _PipelineQuestion(text=q.question)        # public name -> internal name
    pipeline_ans = await _pipeline_ask_llm(pipeline_q)     # call the Week 2 pipeline
    return Answer(content=pipeline_ans.text,
                  cost_usd=pipeline_ans.cost_usd,
                  retries=pipeline_ans.retries)
```

| Piece | Meaning |
|---|---|
| `@app.post("/ask_batched")` | Register this function for `POST /ask_batched` |
| `q: Question` | Parse and validate the JSON body |
| `await` | Wait for the LLM without blocking other requests |
| `response_model=Answer` | The reply must match `Answer` |

The public field is `question`; the pipeline's internal field is `text`. The endpoint translates, so the inside can change without callers noticing.

**4. The streaming endpoint**

```python
async def stream_answer(question_text: str):
    pipeline_ans = await _pipeline_ask_llm(_PipelineQuestion(text=question_text))
    for word in pipeline_ans.text.split(" "):
        yield word + " "              # hand one word to the client
        await asyncio.sleep(0.05)     # imitates the gap between tokens

@app.post("/ask")
async def ask(q: Question):
    return StreamingResponse(stream_answer(q.question), media_type="text/plain")
```

`return` sends everything once. `yield` sends one piece, pauses, and continues.

**5. Health**

```python
@app.get("/health")
async def health():
    return {"status": "ok"}
```

---

## 5. Tests

### Run them

Always from the `RAGProject` folder, not from inside `tests/`.

```bash
python -m pytest tests/ -v
```

Expected:

```
tests/test_api.py::test_ask_rejects_missing_question PASSED        [ 25%]
tests/test_api.py::test_health_returns_ok PASSED                   [ 50%]
tests/test_pipeline.py::test_ask_llm_calls_fake_once PASSED        [ 75%]
tests/test_pipeline.py::test_retry_three_times_on_failure PASSED   [100%]

================== 4 passed in 1.47s ==================
```

| Command | Use |
|---|---|
| `python -m pytest` | Run everything |
| `python -m pytest tests/test_api.py` | One file |
| `python -m pytest -k retry` | Only tests with "retry" in the name |
| `python -m pytest -x` | Stop at the first failure |

### What the four tests check

| Test | Promise it guards |
|---|---|
| `test_health_returns_ok` | `/health` answers 200 with `{"status": "ok"}` |
| `test_ask_rejects_missing_question` | A request without `question` gets 422 |
| `test_ask_llm_calls_fake_once` | One question causes exactly one LLM call |
| `test_retry_three_times_on_failure` | A failing LLM is tried 3 times, then the error is raised |

### How to read a test

```python
def test_health_returns_ok():
    response = client.get("/health")                  # Act
    assert response.status_code == 200                # Assert
    assert response.json() == {"status": "ok"}        # Assert
```

Every test is **Arrange** (set up), **Act** (call the code), **Assert** (check the result).
No test calls a real LLM: the LLM is replaced by a fake so results are the same on every run.

### How to read a failure

Read from the bottom up. Lines starting with `E` show what was expected and what arrived:

```
E   AssertionError: assert {'status': 'down'} == {'status': 'ok'}
```

---

## 6. Concepts in one line each

| Term | Meaning | You may know it as |
|---|---|---|
| FastAPI | Framework that turns Python functions into HTTP endpoints | Spring Boot, ASP.NET Core, Express |
| uvicorn | The web server that runs the app | Tomcat, Kestrel |
| Pydantic model | A class that validates data when it is created | DTO with validation |
| Decorator (`@app.post`) | A line that registers or wraps the function below it | Annotation, attribute |
| `async` / `await` | Wait for slow work without blocking other requests | Same keywords in C# and JavaScript |
| `yield` | Hand back one value, pause, continue later | `yield return`, generator |
| StreamingResponse | Sends each yielded piece to the client as it is produced | Chunked response |
| Streamlit | A web page written in plain Python | — |
| pytest | Finds and runs functions named `test_...` | JUnit, NUnit, Jest |
| `assert` | Fails the test if the condition is false | `assertEquals` |
| `AsyncMock` | A fake async function that records its calls | Mockito mock |
| `patch` | Swap the real function for a fake during a test | `when(...).thenReturn(...)` |
| API contract | The promised request and response shapes | OpenAPI spec, WSDL |
| ADR | One page recording a decision and why | Design decision record |
| 422 | The request did not match the contract (the caller's mistake) | 400-class error |

**Testing is not evaluation.** Tests check that *your code* behaves; they say nothing about whether the answer is good. Answer quality is evaluation, in Week 5.

**Breaking or not?** Adding a field is safe. Removing, renaming or retyping a field, or tightening what you accept, breaks callers.

---

## 7. When something goes wrong

| Message | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'src'` | Started with `python api/main.py` | Use `uvicorn api.main:app --reload --port 8000` |
| `ModuleNotFoundError: No module named 'api'` | Terminal is in the wrong folder | `cd` to `RAGProject` (the folder containing `api/`) |
| `PytestConfigWarning: Unknown config option: asyncio_mode` | `pytest-asyncio` is not installed | `pip install pytest-asyncio` |
| Only some tests found | Ran pytest from inside `tests/` or on one file | Run `python -m pytest tests/ -v` from `RAGProject` |
| `address already in use` | Port 8000 or 8501 is taken | Stop the old process, or change `--port` |
| `command not found: uvicorn` | Virtual environment not active | `source .venv/bin/activate` |
| UI: "Cannot reach the API" | API is not running | Start terminal 1 |
| `IndentationError` | Tabs mixed with spaces, or wrong indent | Use four spaces per level |
| `coroutine ... was never awaited` | Missing `await` | Add `await` before the async call |
| curl prints nothing | Server not running, or wrong port | Check terminal 1 |

---

## 8. Exercise (60 min)

### Change the service without breaking it

Work in pairs. No real LLM is called.

**Scenario.** Your service is live. You will attack it, find a weakness, fix it, and then add a feature that Product asked for: a word count in every answer. Tests must prove nothing broke.

**You will hand in**

| # | Deliverable | File |
|---|---|---|
| 1 | Six new tests, all green | `tests/test_exercise.py` |
| 2 | Stress findings | `docs/wk3-stress-notes.md` |
| 3 | Two code changes | `api/main.py` |
| 4 | The contract, updated | `docs/adr/0002-api-contract.md` |

Fill in every `____`. If you are stuck for more than 3 minutes, ask.

### Part 0 — Check your starting point (5 min)

```bash
python -m pytest tests/ -v
```

**Checkpoint:** `4 passed`.

Start the API in a second terminal and leave it running:

```bash
uvicorn api.main:app --reload --port 8000
```

### Part 1 — Your first test (8 min)

Create `tests/test_exercise.py` and paste this header:

```python
"""My Week 3 exercise tests."""
from unittest.mock import AsyncMock, patch

from fastapi.testclient import TestClient

from api.main import app
from src.pipeline.pipeline import Answer as PipelineAnswer
from src.pipeline.pipeline import Question as PipelineQuestion
from src.pipeline.pipeline import ask_llm_with_retry

client = TestClient(app)


def fake_llm_returning(text):
    """A stand-in for the LLM that always answers `text`."""
    return AsyncMock(return_value=PipelineAnswer(question="q", text=text, cost_usd=0.0001))
```

**Task 1.** A caller sends the wrong field name. Prove the service rejects it.

```python
def test_ask_rejects_wrong_field_name():
    response = client.post("/ask", json={"q": "hi"})
    assert response.status_code == ____
```

```bash
python -m pytest tests/test_exercise.py
```

**Checkpoint:** `1 passed`.

### Part 2 — Tests with a fake LLM (12 min)

**Task 2a.** Make the LLM always answer `"42"`. Check the whole response.

```python
def test_batched_returns_the_full_contract():
    with patch("api.main._pipeline_ask_llm", fake_llm_returning(____)):
        response = client.post("/ask_batched", json={"question": "Answer?"})
    assert response.status_code == 200
    assert response.json() == {"content": ____, "cost_usd": 0.0001, "retries": 0}
```

**Task 2b.** The LLM fails once, then works. Prove the retry recovers.

```python
async def test_retry_recovers_on_second_attempt():
    good = PipelineAnswer(question="Hi", text="Recovered.", cost_usd=0.0001)
    flaky = AsyncMock(side_effect=[RuntimeError("blip"), good])
    with patch("src.pipeline.pipeline.ask_llm", flaky), \
         patch("src.pipeline.pipeline.asyncio.sleep", AsyncMock()):
        result = await ask_llm_with_retry(PipelineQuestion(text="Hi"))
    assert flaky.call_count == ____
    assert result.retries == ____
    assert result.text == "Recovered."
```

> Hint: `side_effect=[A, B]` means the first call does A and the second does B. How many calls in total? How many were retries?

**Checkpoint:** `python -m pytest` → `7 passed`.

**Prove your test is real.** In `src/pipeline/pipeline.py`, inside `ask_llm_with_retry`, change `range(tries)` to `range(1)`. Run pytest. Tests that fail: `____`. **Change it back.**

### Part 3 — Attack it (12 min)

The API must be running. Run each attack and note what happens.

```bash
# 1. Bad requests
curl -X POST http://localhost:8000/ask_batched -H "Content-Type: application/json" -d '{"question": "hi"'
curl -X POST http://localhost:8000/ask_batched -H "Content-Type: application/json" -d '{"question": ""}'

# 2. A 5,000-character question
python -c "import json; print(json.dumps({'question': 'Explain RAG. ' * 385}))" > /tmp/long.json
curl -s -o /dev/null -w 'status %{http_code}, %{time_total}s\n' \
  -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d @/tmp/long.json

# 3. A disconnect mid-stream (curl gives up after 1.5 seconds)
curl -N --max-time 1.5 -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" -d '{"question": "What is RAG?"}'
curl http://localhost:8000/health

# 4. 20 requests, 5 at a time
python scripts/stress_test.py --requests 20 --concurrent 5
```

Record it in `docs/wk3-stress-notes.md` (create the `docs` folder if needed):

```markdown
# Week 3 stress notes

## 1. Bad requests
- What I sent:
- What happened:
- What I'd change:

## 2. A 5,000-character question
- What I sent:
- What happened (status, seconds, cost, compared with a one-line question):
- What I'd change:

## 3. A disconnect mid-stream
- What I sent:
- What happened (curl, terminal 1, /health afterwards):
- What I'd change:

## 4. 20 requests, 5 at a time
- What I sent:
- What happened (succeeded, p50, p95, anything else):
- What I'd change:
```

**Look closely at attacks 1 and 2.** Two requests were accepted that probably should not be. Which? `____` and `____`

### Part 4 — Fix it and extend it (16 min)

**Task 4a — Fix the weakness, test first.** Add both tests to `tests/test_exercise.py`:

```python
def test_rejects_empty_question():
    with patch("api.main._pipeline_ask_llm", fake_llm_returning("x")):
        response = client.post("/ask_batched", json={"question": ""})
    assert response.status_code == 422


def test_rejects_too_long_question():
    with patch("api.main._pipeline_ask_llm", fake_llm_returning("x")):
        response = client.post("/ask_batched", json={"question": "x" * 2001})
    assert response.status_code == 422
```

Run pytest. **Both must fail.** That red result is the weakness, proven.

Now fix `api/main.py`. Change the import and the `Question` class:

```python
from pydantic import BaseModel, Field

class Question(BaseModel):
    question: str = Field(..., min_length=____, max_length=____)
```

**Checkpoint:** `9 passed`.

**Task 4b — Add the word count.** In `api/main.py`, add a field to `Answer`:

```python
word_count: int = 0
```

and fill it in inside `ask_batched`, in the `return Answer(...)`:

```python
word_count=len(pipeline_ans.text.split()),
```

Run pytest. **One of your own tests now fails.** Which one? `____`

Did you break a caller, or was the test too strict? `____`

Fix the test so it checks what the contract promises without forbidding new fields:

```python
body = response.json()
assert body["content"] == "42"
assert body["cost_usd"] == 0.0001
assert body["retries"] == 0
```

Add a test for the new field:

```python
def test_answer_includes_word_count():
    with patch("api.main._pipeline_ask_llm", fake_llm_returning("one two three")):
        response = client.post("/ask_batched", json={"question": "Count?"})
    assert response.json()["word_count"] == ____
```

**Checkpoint:** `10 passed`.

**Task 4c — See a breaking change (do not keep it).** In the `Answer` class only, rename `content` to `text`. Run pytest. Tests that fail: `____`. **Undo it** and confirm `10 passed`.

**Decide**

| Change | Breaks callers? | New version needed? |
|---|---|---|
| Reject empty and over-2000-character questions | `____` | `____` |
| New `word_count` field | `____` | `____` |
| Rename `content` to `text` | `____` | `____` |

### Part 5 — Update the contract (7 min)

```bash
mkdir -p docs/adr
cp reference/adr_0002_api_contract_template.md docs/adr/0002-api-contract.md
```

In `docs/adr/0002-api-contract.md`:

1. Fill in **Owners** and **Date**.
2. State that `question` must be 1 to 2000 characters.
3. Add `word_count` (integer) to the response.
4. Re-run attack 2 from Part 3 and add the new result to your stress notes.

Commit:

```bash
python -m pytest
git add .
git commit -m "Week 3 exercise: tests, stress notes, input limits, word_count, ADR 0002"
```

**Done when:** `10 passed`, the ADR matches the code, and the stress notes have no blanks.

### Debrief questions

1. In Task 4a, why write the tests before the fix?
2. In Task 4b the code was correct and a test still failed. What was wrong with the test?
3. Is the new length limit a breaking change? Who could it break?
4. No test called a real LLM. What did the tests prove, and what did they not prove?

### If you finish early

- Test that a question of exactly 2000 characters is accepted.
- Test that the streamed `/ask` returns the words the fake LLM provides.
- Open `http://localhost:8000/openapi.json` and find `maxLength` and `word_count`.

---

## 9. References

**Start here**

1. Python tutorial, chapters 3–5 — https://docs.python.org/3/tutorial/
2. FastAPI tutorial — https://fastapi.tiangolo.com/tutorial/
3. FastAPI testing — https://fastapi.tiangolo.com/tutorial/testing/
4. pytest "Get Started" — https://docs.pytest.org/en/stable/getting-started.html

**When you need depth**

- Async explained (FastAPI docs) — https://fastapi.tiangolo.com/async/
- StreamingResponse — https://fastapi.tiangolo.com/advanced/custom-response/
- Pydantic — https://docs.pydantic.dev/latest/
- `unittest.mock` (`patch`, `AsyncMock`) — https://docs.python.org/3/library/unittest.mock.html
- pytest-asyncio — https://pytest-asyncio.readthedocs.io/en/stable/
- Streamlit — https://docs.streamlit.io/get-started
- curl, free book — https://everything.curl.dev/
- Architecture Decision Records — https://adr.github.io/
- Semantic Versioning — https://semver.org/
