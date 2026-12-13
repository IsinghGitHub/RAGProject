# Week 4 · Going deeper

## Before the class — 10 minutes

- [OpenAI tokenizer](https://platform.openai.com/tokenizer) — paste a paragraph, read the
  token count, then switch the text to Hindi and watch it jump. Two minutes, and the cost
  formula stops being abstract.
- [Pricing, current](https://platform.openai.com/docs/pricing) — the numbers in the deck are
  order-of-magnitude. These are today's.

## After the lab

- [Function calling guide](https://platform.openai.com/docs/guides/function-calling) — the
  reference for what you wired up in Lab Step 1, including `tool_choice` and parallel calls.
- [Structured outputs](https://platform.openai.com/docs/guides/structured-outputs) — the
  stricter cousin of tool calling, where the schema is enforced rather than requested.
- [Streaming responses](https://platform.openai.com/docs/api-reference/chat-streaming) —
  the chunk shape, and where `usage` hides when you stream.
- [Pydantic `Field` constraints](https://docs.pydantic.dev/latest/concepts/fields/) — how
  `ge=0.0, le=1.0` on `confidence` becomes a 422 rather than a bad row in your database.
- [Semantic versioning, applied to APIs](https://semver.org/) — the general form of the rule
  you wrote into your ADR today.

## Keep open while you build

- [FastAPI response models](https://fastapi.tiangolo.com/tutorial/response-model/) — why
  `/docs` updated itself when you changed a class
- [`asyncio.wait_for`](https://docs.python.org/3/library/asyncio-task.html#asyncio.wait_for) —
  the per-call timeout
- [curl `--no-buffer`](https://everything.curl.dev/usingcurl/downloads/buffering) — why
  `curl -N` is how you prove streaming works and plain `curl` is not
- [Artificial Analysis](https://artificialanalysis.ai/) — independent latency and price
  comparisons across providers, updated continuously

## Watch

| Length | What | Why |
|---|---|---|
| 8 min | [Function calling explained](https://www.youtube.com/watch?v=aqdWSYWC_LI) | the mental model behind the schema you declared |
| 12 min | [Tokens and tokenization](https://www.youtube.com/watch?v=zduSFxRajkE) | why code and non-Latin scripts tokenise so differently |
| 28 min | [Let's build the GPT tokenizer (Karpathy)](https://www.youtube.com/watch?v=zduSFxRajkE) | the long version, for the weekend |

## The diagram worth copying into your ADR

```mermaid
flowchart LR
    Q[question] --> LLM[model + tool schema]
    LLM -->|tool_calls arguments| P[Pydantic Answer]
    P --> R["/ask_batched response<br/>content · confidence · sources<br/>cost_usd · retries · schema_version"]
    U[response.usage] -.->|rates| P
```

Two guards, not one: the provider enforces the schema, Pydantic enforces the types.

## This week's gif

[The model returning "Here is your JSON:" before the JSON](https://giphy.com/gifs/season-3-the-simpsons-3x5-3o7TKsQ8UQ1Iv0C5Nu) —
helpful, friendly, and the reason `json.loads` raised on character zero.

---

The full library, organised by topic: [../resources/](../resources/)
