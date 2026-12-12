# Week 4 · Day 1 — Open the body

**10:00 – 13:00** · Your answer stops being a string and becomes a typed object the model
cannot drift away from.

| Time | Block | Mode | What happens |
|---|---|---|---|
| 10:00 | Where we are | Talk | Week 3's green checks; the three things still fake inside |
| 10:10 | Tokens, cost, latency | Talk | 1 token ≈ 4 chars · the cost formula · TTFT vs total |
| 10:30 | `tiktoken` | Talk | Count before the call, read `usage` after it |
| 10:40 | Tokenizer and cost estimate | Demo | Notebook §1 — the 15× gap, in rupees per 10k answers |
| 10:50 | Three ways to force a shape | Talk | Parse · JSON mode · tool calling, and the decision rule |
| 11:20 | — | Break | 15 minutes |
| 11:35 | Three demos, three outcomes | Demo | Notebook §2 — watch parse fail, JSON mode half-fix, tools succeed |
| 12:00 | Tool calling into `ask_llm` | Demo | Notebook §3 — the seven beats of Lab Step 1 |
| 12:15 | Lab Step 1 | Lab | Beats 1a–1e in your own repo, in pairs |
| 12:50 | Wrap | Talk | What green looks like tonight; what Day 2 opens with |

## Before the room

- Notebook: [`wk04_day1_structured_answers.ipynb`](../../notebooks/wk04_day1_structured_answers.ipynb) — runs with no API key
- Your repo at end of Week 3, `pytest` green, `uvicorn` able to start

## 10:00 · Where we are

Open last week's `curl` and run it. It works. That is the surface.

Now say what is behind it, honestly: the answer is a string the model wrote and nobody
checked; the streaming is a `for` loop over `.split(' ')` with a `sleep` in it, so nothing
arrives earlier than it would have anyway; and `cost_usd` is `0.0001` because somebody had
to type something.

Three fakes. All three go today and tomorrow. And the promise is that the command on screen
will still work on Friday.

## 10:10 · Tokens, cost, latency

**They leave with:**

1. A token is roughly four characters of English — and you confirm with the real tokenizer,
   because other scripts and code tokenise differently.
2. Cost is `(input tokens × in-rate) + (output tokens × out-rate)`. **Both halves are
   billed.** Long prompts cost as much as long answers, and Week 6 makes prompts long.
3. Latency is two numbers. TTFT is what the user feels. Total is TTFT plus roughly 10–50 ms
   per token after it.

Order of magnitude per million tokens — confirm before quoting:

| Model | Input | Output | Reach for it |
|---|---|---|---|
| `gpt-4o-mini` | ≈ $0.15 | ≈ $0.60 | the default all programme |
| `gpt-4o` | ≈ $2.50 | ≈ $10.00 | harder reasoning, long context |

> **Pitfall.** People hear "15× cheaper" and reach for quality arguments. Run the numbers
> first: at the lengths in this lab both models cost well under a cent per answer. The
> decision is about quality, with cost as the tiebreak — not the reverse.

## 10:30 · `tiktoken` — two counters, two jobs

`tiktoken` counts **before** the call: that is your guardrail against an oversized prompt,
and you reject or truncate on it. `response.usage` reports **after** the call: that is what
you were billed, and it is the only number allowed near a cost column.

## 10:40 · Demo — the cost of a paragraph

Notebook §1. Change the question length, watch the per-10k figure move. The point of the
cell is the last column, not the first.

## 10:50 · Three ways to force a shape

Models talk in free text. Your code wants typed objects, and everything downstream —
validation, storage, evaluation, retrieval, tools — assumes a shape.

| | Free text | JSON mode | Tool calling |
|---|---|---|---|
| Setup | a line in the prompt | one parameter | a schema |
| Output guarantee | none | valid JSON | arguments matching the schema |
| Field validation | yours, afterwards | yours, afterwards | provider, then yours |
| Several shapes | prompt gymnastics | one shape only | one tool each |
| Breakage risk | highest | low | lowest |

**The decision rule, in three sentences.** Reach for tool calling — it is what the lab
uses. JSON mode is fine when you need one fixed shape. Parse free text only when the model
offers neither, and expect defensive code.

## 11:35 · Demo — three approaches, three outcomes

Notebook §2. Ten minutes each, same question throughout.

1. **Free text fails.** The model returns `Here is your JSON answer:` before the brace and
   `json.loads` raises on character zero. Let the traceback sit on screen for a moment.
2. **JSON mode half-fixes it.** The body parses — guaranteed. Then Pydantic rejects
   `"confidence": "high"`. Say the summary out loud: *valid JSON, unvalidated fields.*
3. **Tool calling succeeds.** No parse step at all. The required fields were required at the
   provider, and Pydantic is now a second guard rather than the only one.

**What the room should see:**

```
JSONDecodeError: Expecting value: line 1 column 1 (char 0)
but Pydantic says: confidence · float_parsing
{'content': '…', 'confidence': 0.9, 'sources': ['handbook.md#leave'], 'schema_version': 'v1'}
```

## 12:00 · Demo — wiring it into `ask_llm`

Notebook §3, then §4. Two things to land:

- The new `Answer` keeps `cost_usd` and `retries`. Nothing was removed. Point at it.
- `/docs` changed by itself, because the types *are* the contract.

## 12:15 · Lab Step 1

A new tool-calling `ask_llm` in `api/main.py` and a richer `Answer`, same contract.
Week 3 called the pipeline's `ask_llm` straight from the handler — today that call
moves behind a local function. Seven beats:

| | |
|---|---|
| 1a | Find your place in `api/main.py`, add the `json` and `Field` imports |
| 1b | Define the `answer_question` tool schema |
| 1c | Add `confidence`, `sources`, `schema_version` to the **API's** `Answer` |
| 1d | Write the new `ask_llm`, passing `tools=[...]` to the create call |
| 1e | Parse the tool call into `Answer`, repoint the handler |
| 1f | Smoke test — `curl /ask_batched` |
| 1g | Check `/docs` shows the new shape |

Beats 1a–1e in class. 1f and 1g tonight. Steps are in [activity.md](activity.md).

Green looks like:

- [ ] `/ask_batched` returns `content`, `confidence`, `sources`, `schema_version`
- [ ] `cost_usd` and `retries` are still there
- [ ] `/docs` shows the new response shape
- [ ] `pytest` is green

## 12:50 · Wrap

Three things learned: cost is a number you compute; there are three ways to force a shape
and one default; and the contract held — `Answer` gained three fields and `/ask` is
unchanged.

Tomorrow: the sleep comes out of the streaming, `0.0001` comes out of the cost, and the
same ten questions go through two models so you can defend the one you picked.
