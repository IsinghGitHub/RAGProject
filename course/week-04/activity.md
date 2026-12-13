# Week 4 · Your activity

Everything you do this week, in order, with the commands. By Friday your answer has a
shape, a real price and a versioning rule — and your Week 3 `curl` still works.

---

## Before you start · the files you touch this week

Four files. Three you edit, one you must leave alone.

| File | What it is | This week |
|---|---|---|
| `api/main.py` | your public API — the contract locked in ADR 0002 | **edit** — all of Day 1 lands here |
| `src/pipeline/cost.py` | — | **create** on Day 2 |
| `src/pipeline/store.py` | the SQLite writer | **edit** on Day 2 — three new columns |
| `src/pipeline/pipeline.py` | the Week 2 engine | **leave alone** — see the warning below |

Where they sit:

```
your-capstone/
├── api/
│   └── main.py          ← beats 1a–1e all land in this one file
├── src/
│   └── pipeline/
│       ├── __init__.py  ← already exists, so cost.py needs no setup
│       ├── pipeline.py   ← do NOT edit this week
│       ├── store.py      ← Day 2, three new columns
│       └── cost.py       ← Day 2 creates this
├── docs/
│   └── adr/
│       └── 0002-api-contract.md   ← Day 2, after class, appends one section
└── tests/                ← untouched; they must still pass
```

> **There are two `Answer` classes in your repo, and they are not the same.**
> The one you widen is in `api/main.py` — the public shape, with `content`.
> There is another in `src/pipeline/pipeline.py` with `question` and `text`. That one is
> internal, and ADR 0002 says the two stay separate. **If you edit the pipeline's `Answer`
> you have broken the contract**, and the Week 3 tests will tell you so.

> **If your app lives somewhere else.** This guide writes `api/main.py` and runs
> `uvicorn api.main:app`, matching the lab commands. If your repo has the app at
> `src/api/main.py`, substitute `uvicorn src.api.main:app` throughout. Keep whichever you
> already have — moving it is not this week's work.

---

## Getting started on the lab VM

Every lab session hands you a clean machine, so Day 1 begins by bringing your own repo onto
it. It takes about a minute, and **there is nothing to install and nothing to configure.**

### 1 · Get the code onto the machine

Two ways in. Pick one — both end with you working in **your own repo**.

**Option A · you already have your repo.** The normal path from Week 1 onward.

```bash
cd ~
git clone https://github.com/<your-username>/<your-name>-capstone.git
cd <your-name>-capstone
```

**Option B · start from the course repo.** Use this if you have no repo yet, or yours has
drifted far enough that you want a clean Week 3 base. `main` on the course repo holds the
application at the week already taught, which is exactly where Week 4 begins.

```bash
cd ~
git clone https://github.com/IsinghGitHub/RAGProject.git <your-name>-capstone
cd <your-name>-capstone
```

Now **cut the link, before you write a line of code.** This is the step that matters:

```bash
git remote remove origin
git remote add origin https://github.com/<your-username>/<your-name>-capstone.git
git push -u origin main
```

Create the empty repo on GitHub first — no README, no `.gitignore`, no licence — or that
last line has nothing to push to.

Check it took:

```bash
git remote -v
```

Expected: **your own repo, and only yours**, on both lines.

```
origin  https://github.com/<your-username>/<your-name>-capstone.git (fetch)
origin  https://github.com/<your-username>/<your-name>-capstone.git (push)
```

If `IsinghGitHub/RAGProject` still appears, the two `git remote` lines did not run — do
them again before going on.

> **Why cutting the link matters.** The course repo stays one week behind you on purpose,
> and it holds the same files you edit — `api/main.py`, `src/pipeline/store.py`. Clone it
> once as a starting point and you are fine. Leave it wired up as a remote and a later
> `git pull` drops last week's `api/main.py` straight onto the work you just did, with the
> conflict landing in the exact file where your API contract lives. After this step the
> course reaches you as a web page you read, never as code you merge. See
> [the one rule](../WORKFLOW.md).

GitHub stopped accepting account passwords over HTTPS. If you are prompted and your
password is rejected, paste a personal access token instead of the password.

### 2 · There is nothing to install

The lab image already carries the packages this course uses, installed system-wide for
Python 3.10. **Do not create a virtual environment here, and do not run `pip install`** —
a fresh empty `.venv` only hides the packages that are already there.

```bash
python3 -c "import fastapi, uvicorn, pydantic; print('ready')"
```

Expected output:

```
ready
```

> **Your own laptop is the opposite.** There you do need `python3 -m venv .venv`,
> `source .venv/bin/activate` and the `pip install -r` line from Week 1. The lab VM needs
> none of it.

### 3 · There is no API key to set

Leave `OPENAI_API_KEY` unset. With no key the app runs on the **stand-in model**, and every
beat this week works on it: you will get real JSON, a real schema and a real `cost_usd` of
`0.0001`. Nothing in Day 1 or Day 2 requires a paid key.

```bash
echo "${OPENAI_API_KEY:-<unset, which is what we want>}"
```

### 4 · Start the week on a branch

```bash
git checkout main && git pull
git checkout -b week-04
```

That `git pull` is against **your** repo. On the lab VM there is no `.venv` to activate; on
your laptop, activate it now.

### 5 · Start the server so the browser can reach it

```bash
uvicorn api.main:app --reload --port 8000 --root-path /proxy/8000
```

Expected output, ending with:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Application startup complete.
```

**Leave this terminal open and visible.** It is where every error this week will appear,
and the one place that tells you whether a request reached your code at all. Open a second
terminal for git and `curl`.

> **What `--root-path` does, and why you need it here.** The lab reaches your server
> through a proxy that puts it under a path prefix, so the docs page opens at
> `.../proxy/8000/docs` rather than `/docs`. Your `openapi.json` does not mention that
> prefix, so without this flag the **Try it out** button builds its request from the page
> address with the prefix missing, the request never arrives, and you get back
> `405 Method Not Allowed`. The flag adds the prefix to the spec; it does **not** change
> the paths your server answers on.
>
> **Leave the flag off on your laptop** — there is no proxy there, and with it set the docs
> page would post to a path your server does not serve, giving you a 404 instead.
>
> If you would rather not retype it every week, `WORKFLOW.md` has a one-line setting you
> add once. The flag above needs no setup at all.

### 6 · Prove it works in the browser

Open the forwarded address for port 8000 and add `/docs`, so the bar reads
`.../proxy/8000/docs`. Then:

1. Check that a **Servers** box near the top shows `/proxy/8000`. If it is missing, the
   flag in step 5 did not take — stop and fix that before going on.
2. Expand **POST `/ask_batched`**, click **Try it out**, then **Execute**.

What a working setup gives you:

| Where | What you should see |
|---|---|
| Swagger's **Request URL** | ends in `/proxy/8000/ask_batched` — prefix present |
| **Server response** code | `200` |
| Response body | `content`, `cost_usd` of `0.0001`, `retries` |
| Your uvicorn terminal | a new line: `"POST /ask_batched HTTP/1.1" 200 OK` |

That last row is the one that matters. A result on screen with **no new line in the
terminal** means you are reading a cached page, not talking to your server.

Prefer the terminal? This proves the same thing without a browser, from a second terminal
on the VM:

```bash
curl -s -X POST localhost:8000/ask_batched \
     -H 'Content-Type: application/json' \
     -d '{"question":"What is RAG?"}'
```

If that works but the browser does not, the problem is the prefix, not your code.

### First commit of the week fails? Set your git identity

A fresh lab VM has no git identity, so your first `git commit` stops with:

```
*** Please tell me who you are.
fatal: unable to auto-detect email address (got 'labsuser@vscode.(none)')
```

Nothing is lost — the commit simply did not happen, and everything you staged is still
staged. Set the identity once, scoped to this repo:

```bash
git config user.name  "Your Name"
git config user.email "you@example.com"
```

Leave `--global` off. On a shared VM the global config belongs to whoever logs in next;
repo-scoped keeps your name on your own commits. Confirm it took, then re-run the commit
that failed — nothing needs re-staging:

```bash
git config --get user.name
git config --get user.email
git commit -m "feat(w4): tool-calling ask_llm with confidence and sources"
```

Use the same email as your GitHub account, or your commits will not link to your profile
when you open Friday's pull request. If the VM is rebuilt, set it again — it does not
survive a fresh machine.

---

## Day 1 · in class — Lab Step 1, beats 1a–1e

Tool calling replaces hope-it-is-JSON. Every beat below edits `api/main.py`.

### 1a — find your place, and add the imports

Open `api/main.py`. **You will not find a function called `ask_llm` in it** — that is
expected. Week 3 imports the pipeline's one and calls it straight from the handler. Find
this line near the top (**around line 24**):

```python
from src.pipeline.pipeline import ask_llm as _pipeline_ask_llm
```

That import stays. What you are about to write is a **new** `ask_llm`, local to
`api/main.py`, which the handler will call instead.

Two beats from now you need `Field` and `json`, and Week 3 imports neither. Add them now,
or you will get a `NameError` in the middle of 1c:

```diff
 import asyncio
+import json
 import logging

 from fastapi import FastAPI
 from fastapi.openapi.docs import get_redoc_html, get_swagger_ui_html
 from fastapi.responses import StreamingResponse
-from pydantic import BaseModel
+from pydantic import BaseModel, Field
```

> **Reading the diff blocks in this guide.** A leading `+` means add the line, `-` means
> remove it, and a leading space means the line is only there to show you where you are.
> **Those first characters are markers, not code** — paste them and Python will fail with
> an `IndentationError` or `SyntaxError`. Every diff below is followed by a copy-pastable
> version with the markers stripped.

**Copy-pastable — your import block should end up exactly like this:**

```python
import asyncio
import json
import logging

from fastapi import FastAPI
from fastapi.openapi.docs import get_redoc_html, get_swagger_ui_html
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field
```

**You also need a model name and a client.** Week 3's `api/main.py` has neither. The
pipeline keeps its own, and it builds its OpenAI client *only* when a real API key is
present. Add this directly below the import block:

```python
from src.pipeline.settings import Settings

settings = Settings()
MODEL = settings.model
if not settings.use_fake:               # the real client exists only with a key
    from src.pipeline.pipeline import _client as client
```

> **Why the `if` matters.** `src/pipeline/pipeline.py` creates its client inside an `else:`
> branch that runs only when `OPENAI_API_KEY` is set. Importing it unconditionally would
> stop `uvicorn` from starting whenever you work offline. The guard is what keeps the
> stand-in model working, and 1d is where you use it.

### 1b — declare the tool schema

Find the end of the `Answer` class (**around line 46**) and add the `TOOLS` block directly
below it:

```python
TOOLS = [{
    "type": "function",
    "function": {
        "name": "answer_question",
        "description": "Answer the user's question using the provided context.",
        "parameters": {
            "type": "object",
            "properties": {
                "content":    {"type": "string",  "description": "The answer itself."},
                "confidence": {"type": "number",  "description": "0.0 to 1.0."},
                "sources":    {"type": "array", "items": {"type": "string"},
                               "description": "Document ids the answer came from."},
            },
            "required": ["content", "confidence", "sources"],
        },
    },
}]
```

### 1c — widen `Answer`. Add only; remove nothing

This is the `Answer` in **`api/main.py`** (around line 42), the one whose first field is
`content`. Not the pipeline's.

```diff
 class Answer(BaseModel):
     """Public response shape — locked in ADR 0002."""
     content: str
     cost_usd: float
     retries: int
+    confidence: float = Field(default=0.5, ge=0.0, le=1.0)
+    sources: list[str] = []
+    schema_version: str = "v1"
```

**Copy-pastable — replace your whole `Answer` class with this:**

```python
class Answer(BaseModel):
    """Public response shape — locked in ADR 0002."""
    content: str
    cost_usd: float
    retries: int
    confidence: float = Field(default=0.5, ge=0.0, le=1.0)
    sources: list[str] = []
    schema_version: str = "v1"
```

Every new field has a default. That is what makes the change additive: a caller who knows
nothing about Week 4 still gets a valid `Answer`.

### 1d — write the new `ask_llm`

This is a **new function** in `api/main.py`. Put it below `TOOLS`, above the route
handlers. The retry loop is what makes `attempt` available to the next beat:

```python
async def ask_llm(question: str, *, tries: int = 3) -> Answer:
    if settings.use_fake:                    # no API key -> the stand-in model
        stand_in = await _pipeline_ask_llm(_PipelineQuestion(text=question))
        return Answer(content  = stand_in.text,
                      cost_usd = stand_in.cost_usd,
                      retries  = stand_in.retries)
    for attempt in range(tries):
        try:
            resp = await client.chat.completions.create(
                model=MODEL,
                messages=[{"role": "user", "content": question}],
                tools=TOOLS,
                tool_choice={"type": "function",
                             "function": {"name": "answer_question"}},
            )
            ...                                  # 1e fills this in
        except Exception:
            if attempt == tries - 1:
                raise
            await asyncio.sleep(2 ** attempt)    # 1 s, 2 s, 4 s
    raise RuntimeError("unreachable")
```

`tool_choice` is not optional in practice. Without it the model is free to answer in prose,
and `resp.choices[0].message.tool_calls` comes back `None`.

The stand-in branch returns before any of that. Notice what it does **not** pass:
`confidence` and `sources` are left to the defaults you set in 1c, which is exactly why
every new field needed one. That is what makes the no-key run in 1f produce `0.5` and an
empty list rather than an error.

### 1e — read the tool call into `Answer`

Replace the `...` from 1d, still inside the `try`, so `attempt` is in scope:

```python
            call = resp.choices[0].message.tool_calls[0]
            args = json.loads(call.function.arguments)   # arguments is a JSON *string*
            return Answer(
                content        = args["content"],
                confidence     = args["confidence"],
                sources        = args["sources"],
                cost_usd       = 0.0,          # tomorrow this becomes real
                retries        = attempt,
                schema_version = "v1",
            )
```

Then point the handler at your new function:

```diff
 @app.post("/ask_batched", response_model=Answer)
 async def ask_batched(q: Question) -> Answer:
-    pipeline_q = _PipelineQuestion(text=q.question)
-    pipeline_ans = await _pipeline_ask_llm(pipeline_q)
-    return Answer(
-        content=pipeline_ans.text,
-        cost_usd=pipeline_ans.cost_usd,
-        retries=pipeline_ans.retries,
-    )
+    return await ask_llm(q.question)
```

**Copy-pastable — the whole handler, replacing the six lines above:**

```python
@app.post("/ask_batched", response_model=Answer)
async def ask_batched(q: Question) -> Answer:
    return await ask_llm(q.question)
```

**Done when:** the file imports without error and `pytest` still collects.

```bash
python -c "import api.main; print('imports ok')"
git add api/main.py
git commit -m "feat(w4): tool-calling ask_llm with confidence and sources"
```

---

## Day 1 · after class — beats 1f and 1g

**1f — smoke test.**

```bash
uvicorn api.main:app --reload --port 8000
```

**`ERROR: [Errno 98] Address already in use`?** A uvicorn from an earlier session is still
holding port 8000 — often a `--reload` child whose parent is gone, so it keeps the port
bound while serving nothing. Find it and stop it:

```bash
ss -ltnp | grep ':8000' || lsof -i :8000     # what is holding the port
pkill -f 'uvicorn api.main:app'              # stop it
ss -ltnp | grep ':8000' || echo "port 8000 is free"
```

Then start uvicorn again. In a hurry, use `--port 8001` instead and change the port in
every `curl` below to match. Either way, do not move on until the server prints
`Application startup complete.`

In a second terminal:

```bash
curl -s -X POST http://localhost:8000/ask_batched \
     -H 'Content-Type: application/json' \
     -d '{"question":"What is RAG?"}' | python -m json.tool
```

**`Expecting value: line 1 column 1 (char 0)`** is not a JSON bug. It means `curl` printed
nothing at all, so there was nothing for `json.tool` to parse — almost always because the
server never came up. `-s` hides curl's own error and the pipe turns that silence into a
misleading message. Check the server first, then drop the pipe to see the truth:

```bash
curl -s http://localhost:8000/health          # expect {"status":"ok"}
curl -i -X POST http://localhost:8000/ask_batched \
     -H 'Content-Type: application/json' \
     -d '{"question":"What is RAG?"}'
```

`Connection refused` means nothing is listening — go back and start uvicorn.

What you should see — six fields, with the three Week 3 ones still present:

```json
{
    "content": "RAG combines retrieval over a document corpus with an LLM, so answers are grounded in real sources rather than the model's training data alone.",
    "cost_usd": 0.0001,
    "retries": 0,
    "confidence": 0.5,
    "sources": [],
    "schema_version": "v1"
}
```

> Running without an API key? Then you are on the stand-in model, and `confidence` will be
> `0.5`, `sources` empty and `cost_usd` exactly `0.0001` — the fallback values, not the
> model's. That is a correct result for beat 1f. Real values arrive when you set a key.

**1g — check `/docs`.** Open `http://localhost:8000/docs`. You should land on three
endpoints:

![The three endpoints on the Swagger page](images/docs-endpoints.png)

Open **Schemas → Answer** at the bottom of the page and expand it. All six fields, with
`confidence` carrying its `[0, 1]` bound:

![The Answer schema expanded, showing six fields](images/docs-answer-schema.png)

Now expand `POST /ask_batched`, click **Try it out**, put your question in the body and
press **Execute**. The response body is the proof:

![The Try it out response body, showing schema_version v1](images/docs-try-it-out.png)

> **On the lab environment, Try it out can come back `405 Method Not Allowed`.** Nothing is
> wrong with your code. The docs page there is served under a path prefix, and Swagger
> builds its request from the page's origin without that prefix — so the POST lands on the
> proxy's root instead of your server, and never reaches the app at all.
>
> The one-time fix is in [WORKFLOW.md](../WORKFLOW.md) — set `UVICORN_ROOT_PATH` once on the
> lab machine and every week's commands work unchanged. For this session only:
>
> ```bash
> uvicorn api.main:app --reload --port 8000 --root-path /proxy/8000
> ```
>
> Use the prefix your own address bar shows. This only corrects the URL the docs page
> builds; it does not change the paths your server answers on, and you do not need to change
> `--host`. **Leave it off on your laptop** — with it set there, Swagger posts to a path your
> local server does not serve and you get a 404 instead.
>
> To tell the two apart, look at who answered:
> `curl -i -X POST <your docs host>/ask_batched -H 'Content-Type: application/json' -d '{"question":"test"}'`.
> `server: uvicorn` with `allow: POST` means your app replied and the request arrived as a
> GET; anything else means it never got there.

**Done when** the response has all six fields and `schema_version` is `"v1"`, and `/docs`
shows the new shape under `POST /ask_batched`.

```bash
pytest
git add -A
git commit -m "feat(w4): Lab Step 1 green — richer Answer, same contract"
```

---

## Day 2 · in class — Lab Step 2, real streaming and real cost

**Streaming — edit `api/main.py`.** Replace the simulated generator. The shape stays; the
source changes. Note the first branch: it is the same stand-in guard you wrote in 1d, and it
keeps `/ask` working with no API key by streaming the stand-in answer word by word, exactly
as Week 3 did.

```python
async def stream_answer(question: str):
    if settings.use_fake:                    # no API key -> the stand-in model
        stand_in = await _pipeline_ask_llm(_PipelineQuestion(text=question))
        for word in stand_in.text.split(" "):
            yield word + " "
            await asyncio.sleep(0.05)
        return

    messages = [{"role": "user", "content": question}]
    stream = await client.chat.completions.create(
        model=MODEL, messages=messages, stream=True,
        stream_options={"include_usage": True},      # or usage comes back None
    )
    async for chunk in stream:
        if chunk.choices and chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content
```

**Do not skip the `messages` line.** The call needs a list to send, and nothing earlier in
`api/main.py` creates one — leave it out and you get
`NameError: name 'messages' is not defined`.

**Cost — create a new file, `src/pipeline/cost.py`.** It does not exist yet.
`src/pipeline/__init__.py` is already there, so there is no package wiring to do:

```bash
touch src/pipeline/cost.py
```

```python
RATES = {                                  # USD per 1,000,000 tokens — confirm current rates
    "gpt-4o-mini": {"in": 0.15, "out": 0.60},
    "gpt-4o":      {"in": 2.50, "out": 10.00},
}

def cost_from_usage(model: str, usage) -> float:
    r = RATES[model]
    return round((usage.prompt_tokens * r["in"] + usage.completion_tokens * r["out"]) / 1_000_000, 8)
```

Import it at the top of `api/main.py` and use it in `ask_llm` instead of the hard-coded
`0.0`:

```python
from src.pipeline.cost import cost_from_usage
```

Then swap the hard-coded cost for the real one. **Mind the indentation** — this line lives
inside `return Answer(` inside the `try`, so it sits at 16 spaces, not the 4 a diff makes it
look like. Here is the whole `return` as it should end up:

```python
            return Answer(
                content        = args["content"],
                confidence     = args["confidence"],
                sources        = args["sources"],
                cost_usd       = cost_from_usage(MODEL, resp.usage),
                retries        = attempt,
                schema_version = "v1",
            )
```

**Storage — edit `src/pipeline/store.py`.** Widen the `answers` table with `cost_usd`,
`model` and `schema_version`.

**Done when:**

```bash
curl -N -X POST http://localhost:8000/ask \
     -H 'Content-Type: application/json' \
     -d '{"question":"Explain async in two sentences."}'
```

prints words before the answer is finished.

**With a real API key**, `/ask_batched` then returns a `cost_usd` that is neither `0.0` nor
`0.0001`. Those two numbers are the tells: `0.0` means you never called `cost_from_usage`,
`0.0001` means you are still on the stand-in model.

**Without a key you are on the stand-in model, and `0.0001` is the correct answer** — the
streaming half of this step is still fully testable, and `cost_from_usage` is exercised in
class on a real key. Do not chase a number you cannot produce.

```bash
git add api/main.py src/pipeline/
git commit -m "feat(w4): real streaming and real cost from response.usage"
```

---

## Day 2 · after class — the ADR, then close the week

Two things remain, and you have the rest of the week for them. **Finish by Friday**, so
next week starts from a merged `main`.

### The ADR

Open `docs/adr/0002-api-contract.md` — the file you wrote in Week 3.

```bash
ls docs/adr/
```

Nothing there? Create it, and open with one line saying the public shape is
`Question.question` in and `Answer.content` out, fixed in Week 3. Then add this week's
section either way. In your own words:

- Every `Answer` carries `schema_version`. Today's shape is `v1`.
- Additive changes — a new optional field with a default, a new endpoint on a different
  path, an internal model swap — ship under `v1` with no bump.
- Breaking changes — a removed field, a renamed field, a type change — ship as `v2` and run
  in parallel with `v1` for at least two weeks.
- Consumers may request a version via a header or query parameter; the default is the
  oldest still supported.
- **Cost budget:** capstone answers stay at or under **$0.01 each on average**.
- One sentence recording that this week's changes were additive, and the Week 3 contract
  held.

```bash
grep -c '<' docs/adr/0002-api-contract.md      # 0 means no placeholders left
git add docs/adr/
git commit -m "docs(adr): schema versioning rule and cost budget"
```

### Close the week

Run the definition of done in [README.md](README.md), top to bottom. Then:

```bash
pytest
git add -A
git commit -m "chore(w4): week 4 complete"
git push -u origin week-04
```

Open a pull request into `main`, titled `Week 4 — structured answers, real streaming, real cost`.
Paste the definition-of-done checklist into the description and tick it. Merge it yourself
once every box is ticked, then submit the PR link.

---

## Optional · two models on your own questions

Not required, and it needs a real API key — the stand-in model answers both models
identically, so there is nothing to compare without one. Worth doing if you have a key.

Pick ten questions **from your own corpus** — not generic ones. Include at least two you
expect to be hard.

```bash
python scripts/compare_models.py --questions data/questions.csv \
    --models gpt-4o-mini,gpt-4o --out docs/lab4-model-comparison.md
```

No such script yet? Write it, or run the ten questions through both models from the
notebook's §5 with `RUN_REAL = True`. Either way, **save both result sets**.

Then write two paragraphs into `docs/lab4-model-comparison.md`:

1. Where the answers actually differed — quote one pair side by side.
2. Whether the difference is worth roughly fifteen times the input price **for your
   corpus**, and which model you are choosing as the default.

**Done when:** the document holds both result sets, a quoted pair, and a decision with a
reason.

```bash
git add docs/lab4-model-comparison.md
git commit -m "docs(w4): two-model comparison on the capstone corpus"
```

---

## Optional take-home · a model that costs nothing

Not part of the lab, and it does not run on the lab VM — do it on your laptop.

```bash
# install Ollama from https://ollama.com, then:
ollama pull llama3.2:3b          # about 2 GB
ollama run llama3.2:3b "What is RAG in one sentence?"
```

Point your pipeline at it (`base_url="http://localhost:11434/v1"`, any string as the key)
and run your ten questions through it. Compare against `gpt-4o-mini` on both cost and
quality. The gap is the lesson; so is how small the gap is on easy questions.

---

## If you get stuck

| Symptom | Likely cause | Try |
|---|---|---|
| `NameError: name 'Field' is not defined` | beat 1a's import was skipped | `from pydantic import BaseModel, Field` |
| `NameError: name 'json' is not defined` | same | add `import json` at the top |
| `NameError: name 'client' is not defined` | 1a's `settings` / `MODEL` / `client` block was skipped | add it below the import block |
| `NameError: name 'messages' is not defined` | the Day 2 streaming beat's `messages` list was never created | add `messages = [{"role": "user", "content": question}]` above the call |
| `ModuleNotFoundError: No module named 'fastapi'` on the lab VM | you created and activated an empty `.venv` | `deactivate`; the lab image already has the packages |
| `405 Method Not Allowed` from **Try it out** | the server was started without `--root-path` | restart it as in step 5 |
| `fatal: repository not found` when cloning | wrong username, or a private repo over HTTPS | check the URL; sign in with a personal access token |
| `TypeError: string indices must be integers` on `args["content"]` | `function.arguments` is a JSON string | `json.loads(call.function.arguments)` first |
| `tool_calls` is `None` | the model answered in prose instead | add `tool_choice={"type":"function","function":{"name":"answer_question"}}` |
| Week 3 tests fail with a `text` / `content` error | you widened the pipeline's `Answer`, not the API's | revert `src/pipeline/pipeline.py`; edit `api/main.py` |
| `cost_usd` is always `0.0001` | no API key, so you are on the stand-in model | expected offline; set a key for real numbers |
| `cost_usd` is always `0.0` when streaming | `usage` was not requested | `stream_options={"include_usage": True}`, read it from the final chunk |
| `AttributeError: 'NoneType' object has no attribute 'content'` | a metadata-only chunk | guard with `if chunk.choices and chunk.choices[0].delta.content:` |
| Old tests fail after the change | something was removed, not added | compare field names with Week 3 — the change must be additive |
| `/docs` shows the old shape | the server did not reload | restart `uvicorn`, hard-refresh the page |
| `405 Method Not Allowed` from **Try it out** on the lab environment | the docs page sits behind a path prefix and Swagger drops it, so the POST never reaches your app | restart uvicorn with `--root-path /proxy/8000`, matching your address bar |
| `404` from **Try it out** on your laptop | `--root-path` left on when there is no proxy | drop `--root-path` for local runs |
| `*** Please tell me who you are.` on `git commit` | fresh lab VM, no git identity set | `git config user.name "..."` and `git config user.email "..."`, then re-run the commit |
| `[Errno 98] Address already in use` | a uvicorn from an earlier session still holds port 8000 | `pkill -f 'uvicorn api.main:app'`, or start on `--port 8001` |
| `Expecting value: line 1 column 1 (char 0)` from `json.tool` | `curl` returned nothing — the server is not up | check `curl -s localhost:8000/health`; drop `-s` and the pipe to see curl's real error |

Ask in the cohort channel with three lines: the command you ran, the full error, and what
you expected. That gets an answer in minutes.
