# Week 4 · Day 2 — Stream it, switch it, defend it

**10:00 – 13:00** · The last two fakes come out, and you write the rule that protects the
next fourteen weeks of changes.

| Time | Block | Mode | What happens |
|---|---|---|---|
| 10:00 | Where we are | Talk | Lab Step 1 green check, hands up, two-minute fix round |
| 10:10 | Real streaming | Talk | Delta chunks · the generator shape does not change |
| 10:30 | Streaming from the provider | Demo | Notebook §1–§2 — TTFT measured, not asserted |
| 10:50 | Production timeouts | Talk | 30 s per call · 5 min per batch · never retry mid-stream |
| 11:05 | — | Break | 15 minutes |
| 11:20 | Cost from `response.usage` | Demo | Notebook §4 — `0.0001` becomes a real price |
| 11:35 | Model landscape | Talk | Six models worth knowing · the two you compare today |
| 11:55 | Switching providers | Demo | Notebook sidebar — read it once, do not memorise it |
| 12:00 | Schema versioning | Talk | Three rules · additive vs breaking · the ADR paragraph |
| 12:15 | Lab Steps 2–4 | Lab | Streaming and cost, then the comparison |
| 12:50 | Wrap | Talk | Week 4 in five lines; what Week 5 asks you to defend |

## Before the room

- Notebook: [`wk04_day2_streaming_and_cost.ipynb`](../../notebooks/wk04_day2_streaming_and_cost.ipynb)
- Lab Step 1 green in everyone's repo — the first ten minutes exist to make that true

## 10:00 · Where we are

Ask for hands: whose `/ask_batched` returns `confidence`? Fix the two or three who are
stuck before starting — everything today assumes a working Step 1. The usual cause is that
`tool_calls[0].function.arguments` is a **JSON string**, not a dict, and needs one
`json.loads` before the model validate.

## 10:10 · Real streaming

**They leave with:**

1. `stream=True` returns an async iterator; each chunk's `delta.content` holds a text
   increment, and it is `None` on the chunks carrying only metadata.
2. The async generator you wrote in Week 3 does not change shape. Only its source changes.
3. Week 3's streaming was decoration — the full call had already finished. This one is real:
   the first word appears while the model is still writing the rest.

> **Pitfall.** `if chunk.content:` is not defensive programming. Real streams send chunks
> with no text — role announcements, finish reasons, usage. Without the guard you
> concatenate `None` and crash on the first one.

## 10:30 · Demo — TTFT, measured

Notebook §1 and §2. Run the timed cell. Both finish at the same moment; only the first
column differs. Say the conclusion plainly: *streaming does not make the answer faster, it
moves the first sign of life from the end of the wait to the beginning.*

**What the room should see:**

```
streaming    first word 0.45s   all 18 words 0.92s
batched      first word 0.92s   all 18 words 0.92s
```

## 10:50 · Production timeouts

| | Value | Catches |
|---|---|---|
| Per call | 30 s | a hung connection, a model stuck in a loop |
| Per batch | 5 min | a batch of questions that will never finish |
| Mid-stream retry | — | don't — retry the whole call from the start |

Half an answer plus half an answer is not an answer. The seam is always wrong. Throw the
partial away.

## 11:20 · Demo — cost from `response.usage`

Notebook §4. Four beats: read `usage`, multiply by the rates, surface a real `cost_usd`,
widen the SQLite `answers` table with `cost_usd` and `model`.

> **Pitfall.** When you stream, `usage` is `None` unless you ask for it. Pass
> `stream_options={"include_usage": True}` and read it from the final chunk. Miss this and
> your cost column fills with zeros, and nobody notices until the Week 11 dashboard.

## 11:35 · The model landscape

| Model | Kind | Rough strength | Rough cost | Reach for it |
|---|---|---|---|---|
| `gpt-4o-mini` | hosted | good, fast | cheapest cloud | the lab default |
| `gpt-4o` | hosted | strong reasoning | ≈ 15× mini on input | hard questions, long context |
| Claude Sonnet | hosted | excellent drafts, long context | comparable to `gpt-4o` | see the sidebar |
| Gemini Pro | hosted | very large context | mid-tier | very long documents |
| Llama 3 | open weights | solid baseline | hosting only | self-host for privacy |
| Llama via Ollama | local | modest but useful | $0 marginal | the take-home activity |

Published prices move. Confirm before you quote one in a document someone will read in six
months.

## 11:55 · Sidebar — switching providers

Read once, do not memorise. Three things change: the client and its create call; the
message shape, where the system prompt becomes a top-level parameter rather than a message;
and tool use, which arrives as content blocks that parse differently. It is a morning of
work, not a rewrite — which is the actual point of the sidebar.

## 12:00 · Schema versioning

`Answer` changes again in Week 6, Week 13 and Week 19. Three rules are enough:

1. **Stamp every output with `schema_version`.** A plain string. `v1` today.
2. **Add optional, never remove without a bump.** New fields with defaults are invisible to
   old consumers.
3. **Run both during a transition.** `v2` ships, `/ask` keeps returning `v1` by default, a
   header opts in. Two weeks minimum.

| Additive — stays `v1` | Breaking — bump to `v2` |
|---|---|
| a new optional field with a default | removing a required field |
| a new endpoint on a different path | renaming a public field |
| changing what happens internally | changing a field's type |
| retries, logging, performance | making an optional field required |
| a different prompt, same shape out | a field that means something new |

Notebook §6 demonstrates both halves on a Week 3 consumer: the additive change goes
unnoticed, the rename raises `KeyError` on the next line.

## 12:15 · Lab Steps 2–4

| | Time | What |
|---|---|---|
| Step 2 | 60 min | Real streaming and real cost; widen the SQLite `answers` table |
| Step 3 | 45 min | Ten questions through both models, both result sets saved |
| Step 4 | 15 min | The ADR paragraph: versioning rule, chosen model, cost budget |

Steps are in [activity.md](activity.md). Step 2 is started in class; Step 4's ADR finishes
after class, and Step 3 is optional.

## 12:50 · Wrap

Five things you can do now: estimate cost before writing code; force a shape three ways and
default to one; stream end to end with the timeouts that keep a hung call from becoming a
hung service; compare two models on your own questions; and version a schema so the next
fourteen weeks of changes break nobody.

Next week is prompting patterns, eval literacy and your first golden set — and it ends with
**M1 and Design Review 1**, where your capstone gets defended out loud for the first time.
