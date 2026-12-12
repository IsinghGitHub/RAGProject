# Week 4 · Your activity

Everything you do this week, in order, with the commands. By Friday your answer has a
shape, a real price and a versioning rule — and your Week 3 `curl` still works.

> **Paths.** This guide writes `api/main.py` and `uvicorn api.main:app`, matching the lab
> commands. If your repo has the app at `src/api/main.py`, substitute
> `uvicorn src.api.main:app` throughout. Keep whichever you already have — moving it is not
> this week's work.

Start the week on a branch:

```bash
cd ~/<your-name>-capstone
git checkout main && git pull
git checkout -b week-04
source .venv/bin/activate
```

---

## Day 1 · in class — Lab Step 1, beats 1a–1e

Tool calling replaces hope-it-is-JSON.

**1a — read what you already have.** Open `api/main.py`. Find `ask_llm` and the `Answer`
model. You are about to change both, additively.

**1b — declare the tool schema.** Near the top of the file:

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

**1c — widen `Answer`. Add only; remove nothing.**

```python
class Answer(BaseModel):
    content: str
    cost_usd: float = 0.0
    retries: int = 0
    confidence: float = Field(default=0.5, ge=0.0, le=1.0)   # new
    sources: list[str] = []                                   # new
    schema_version: str = "v1"                                # new
```

**1d — pass the tools.**

```python
resp = await client.chat.completions.create(
    model=MODEL,
    messages=messages,
    tools=TOOLS,
    tool_choice={"type": "function", "function": {"name": "answer_question"}},
)
```

**1e — read the tool call into `Answer`.**

```python
call = resp.choices[0].message.tool_calls[0]
args = json.loads(call.function.arguments)      # arguments is a JSON *string*
return Answer(
    content        = args["content"],
    confidence     = args["confidence"],
    sources        = args["sources"],
    cost_usd       = 0.0,            # tomorrow this becomes real
    retries        = attempt,
    schema_version = "v1",
)
```

**Done when:** the file imports without error and `pytest` still collects.

```bash
python -c "import api.main; print('imports ok')"
git add api/main.py
git commit -m "feat(w4): tool-calling ask_llm with confidence and sources"
```

---

## Day 1 · evening — beats 1f and 1g

```bash
uvicorn api.main:app --reload --port 8000
```

In a second terminal:

```bash
curl -s -X POST http://localhost:8000/ask_batched \
     -H 'Content-Type: application/json' \
     -d '{"question":"What is RAG?"}' | python -m json.tool
```

**Done when** the response has all six fields and `schema_version` is `"v1"`, and
`http://localhost:8000/docs` shows the new shape under `POST /ask_batched`.

```bash
pytest
git add -A
git commit -m "feat(w4): Lab Step 1 green — richer Answer, same contract"
```

---

## Day 2 · in class — Lab Step 2, real streaming and real cost

**Streaming.** Replace the simulated generator. The shape stays; the source changes:

```python
async def stream_answer(question: str):
    stream = await client.chat.completions.create(
        model=MODEL, messages=messages, stream=True,
        stream_options={"include_usage": True},      # or usage comes back None
    )
    async for chunk in stream:
        if chunk.choices and chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content
```

**Cost.** Create `src/pipeline/cost.py`:

```python
RATES = {                                  # USD per 1,000,000 tokens — confirm current rates
    "gpt-4o-mini": {"in": 0.15, "out": 0.60},
    "gpt-4o":      {"in": 2.50, "out": 10.00},
}

def cost_from_usage(model: str, usage) -> float:
    r = RATES[model]
    return round((usage.prompt_tokens * r["in"] + usage.completion_tokens * r["out"]) / 1_000_000, 8)
```

Use it in `ask_llm` instead of the hard-coded `0.0001`.

**Storage.** Widen the `answers` table with `cost_usd`, `model` and `schema_version`.

**Done when:**

```bash
curl -N -X POST http://localhost:8000/ask \
     -H 'Content-Type: application/json' \
     -d '{"question":"Explain async in two sentences."}'
```

prints words before the answer is finished, and `/ask_batched` returns a `cost_usd` that is
neither `0.0` nor `0.0001`.

```bash
git add api/main.py src/pipeline/
git commit -m "feat(w4): real streaming and real cost from response.usage"
```

---

## Day 3 · Lab Step 3 — two models, your questions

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

## Day 4 · Lab Step 4 — the ADR

Open `docs/adr/0002-api-contract.md` and add one section. In your own words:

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

---

## Day 5 · close the week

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
| `TypeError: string indices must be integers` on `args["content"]` | `function.arguments` is a JSON string | `json.loads(call.function.arguments)` first |
| `tool_calls` is `None` | the model answered in prose instead | add `tool_choice={"type":"function","function":{"name":"answer_question"}}` |
| `cost_usd` is always `0.0` when streaming | `usage` was not requested | `stream_options={"include_usage": True}`, read it from the final chunk |
| `AttributeError: 'NoneType' object has no attribute 'content'` | a metadata-only chunk | guard with `if chunk.choices and chunk.choices[0].delta.content:` |
| Old tests fail after the change | something was removed, not added | compare field names with Week 3 — the change must be additive |
| `/docs` shows the old shape | the server did not reload | restart `uvicorn`, hard-refresh the page |

Ask in the cohort channel with three lines: the command you ran, the full error, and what
you expected. That gets an answer in minutes.
