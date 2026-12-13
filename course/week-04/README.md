# Week 4 · LLM app foundations and the model landscape

> **Phase 1 · Foundations, eval literacy and system design** — you have an API. This week
> you open its body, without breaking the surface.

## Where we are

Week 3 gave you a stable surface: `/ask`, `/ask_batched` and `/health`, Pydantic validating
every request at the door, a streaming endpoint, and ADR 0002 locking the contract. The
surface is honest. The inside is not yet: the answer is free text, the streaming is a
`sleep` in a loop, and `cost_usd` is the number `0.0001` typed by hand.

All three get fixed this week — and the contract you locked in Week 3 survives all of it.

| By the end of Week 3 | By the end of Week 4 |
|---|---|
| `/ask`, `/ask_batched`, `/health` working | Tool-calling answers with `confidence` and `sources` |
| Pydantic validation at the boundary | Real streaming — the provider's chunks, not a sleep |
| Streaming simulated word by word | Real `cost_usd`, computed from `response.usage` |
| `Answer = {content, cost_usd: 0.0001, retries}` | Two models compared on your own questions |
| ADR 0002 locks the contract | `schema_version = 'v1'` and a rule for changing it |

## What you build

A richer `Answer` that costs nothing extra to produce, arrives faster, and tells you what
it cost.

- `api/main.py` — `ask_llm` calls the model with a **tool schema** instead of hoping for JSON
- `src/pipeline/cost.py` — a `RATES` table and `cost_from_usage()`
- `src/pipeline/store.py` — `answers` gains `cost_usd`, `model` and `schema_version` columns
- `docs/lab4-model-comparison.md` — ten questions through two models, and your verdict
- `docs/adr/0002-api-contract.md` — the schema-versioning rule and your cost budget

## The two classes

| | Day 1 — open the body | Day 2 — stream it, switch it, defend it |
|---|---|---|
| **Concepts** | Tokens, cost, latency · 20 min<br>`tiktoken` · 10 min<br>Three ways to structure output · 30 min | Real streaming · 20 min<br>Production timeouts · 15 min<br>Model landscape · 25 min<br>Schema versioning · 15 min |
| **Demos** | Tokenizer and cost estimate · 10 min<br>Parse vs JSON mode vs tool calling · 30 min<br>Tool calling into `ask_llm` · 25 min | Streaming from the provider · 15 min<br>Switching providers, sidebar · 5 min<br>Cost from `response.usage` · 15 min |
| **Lab** | Step 1 — tool-calling `ask_llm` | Steps 2–4 — streaming and cost, model comparison, ADR |
| **Notebook** | [`wk04_day1_structured_answers.ipynb`](../../notebooks/wk04_day1_structured_answers.ipynb) | [`wk04_day2_streaming_and_cost.ipynb`](../../notebooks/wk04_day2_streaming_and_cost.ipynb) |

Full run sheets: **[day1.md](day1.md)** · **[day2.md](day2.md)**

## Definition of done

Every line is a command you can run.

- [ ] `curl -X POST localhost:8000/ask_batched -H 'Content-Type: application/json' -d '{"question":"What is RAG?"}'` returns `content`, `confidence`, `sources` **and** `schema_version`
- [ ] `schema_version` is the string `v1`
- [ ] `cost_usd` and `retries` are still in the response — additive change, nothing removed
- [ ] `cost_usd` is a real number from `response.usage`, not `0.0001`
- [ ] `curl -N -X POST localhost:8000/ask -d '{"question":"..."}'` shows words appearing before the answer is finished
- [ ] `/docs` shows the new `Answer` shape under `POST /ask_batched`
- [ ] `pytest` is green — the Week 3 tests still pass unchanged
- [ ] `docs/lab4-model-comparison.md` holds both result sets and two paragraphs of verdict
- [ ] `docs/adr/0002-api-contract.md` carries the schema-versioning rule and the cost budget, with no placeholders left

## Deliverables

| What | Where | When |
|---|---|---|
| Tool-calling `ask_llm`, richer `Answer` | `api/main.py` | Day 1 · after class |
| Real streaming + real cost + widened SQLite | `api/main.py`, `src/pipeline/` | Day 2 · in class |
| Schema-versioning rule + cost budget | `docs/adr/0002-api-contract.md` | Day 2 · after class |
| Branch pushed, PR opened | `week-04` | Day 2 · after class, by Friday |
| Two-model comparison | `docs/lab4-model-comparison.md` | optional, needs a key |

## The sentence to remember

> Your Week 3 `curl` command still works.

Three fields were added to the answer, the streaming was replaced wholesale, and the model
behind it changed — and a client written last week needs no edit. That is what *additive*
means, and the rest of the programme depends on it.

## Your week

Day-by-day tasks and the exact commands: **[activity.md](activity.md)**

## Going deeper

**[resources.md](resources.md)**
