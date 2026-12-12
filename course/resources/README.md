# Resource library

Everything worth a click, organised by what you are trying to understand. Each week's own
`resources.md` points here and adds what is specific to that week.

Three rules for what goes in: it is free to read or watch, it is still current, and it says
something the deck does not.

## Reading levels

| Marker | Means |
|---|---|
| **start here** | read before the class, 10 minutes |
| **go deeper** | read after the lab, when the idea has somewhere to land |
| **reference** | keep the tab open while you build |

---

## Phase 1 · Foundations

### Working with models

- **start here** — [OpenAI tokenizer](https://platform.openai.com/tokenizer) · paste a
  paragraph, switch it to Hindi, watch the count jump. Two minutes, and the cost formula
  stops being abstract.
- **reference** — [OpenAI API reference: chat completions](https://platform.openai.com/docs/api-reference/chat)
- **reference** — [Anthropic messages API](https://docs.claude.com/en/api/messages)
- **go deeper** — [What are embeddings? (Vicki Boykis, free book)](https://vickiboykis.com/what_are_embeddings/)

### Structured output

- **reference** — [OpenAI structured outputs guide](https://platform.openai.com/docs/guides/structured-outputs)
- **reference** — [Pydantic v2 docs](https://docs.pydantic.dev/latest/)
- **go deeper** — [Instructor — structured output patterns](https://python.useinstructor.com/)

### The service

- **reference** — [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)
- **go deeper** — [FastAPI async concurrency explained](https://fastapi.tiangolo.com/async/)
- **reference** — [Streamlit API cheat sheet](https://docs.streamlit.io/develop/quick-reference/cheat-sheet)
- **go deeper** — [Architecture Decision Records (Michael Nygard's original)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

### Evaluation

- **start here** — [Your AI product needs evals (Hamel Husain)](https://hamel.dev/blog/posts/evals/)
- **go deeper** — [Task-specific LLM evals](https://hamel.dev/blog/posts/llm-judge/)

---

## Phase 2 · RAG engineering

- **start here** — [Retrieval-augmented generation, the original paper](https://arxiv.org/abs/2005.11401)
- **reference** — [Qdrant documentation](https://qdrant.tech/documentation/)
- **go deeper** — [Chunking strategies for RAG (Pinecone)](https://www.pinecone.io/learn/chunking-strategies/)
- **go deeper** — [BM25 explained](https://www.elastic.co/blog/practical-bm25-part-2-the-bm25-algorithm-and-its-variables)
- **reference** — [sentence-transformers cross-encoders](https://sbert.net/examples/applications/cross-encoder/README.html)
- **reference** — [RAGAS documentation](https://docs.ragas.io/)
- **reference** — [Microsoft Presidio — PII detection](https://microsoft.github.io/presidio/)
- **go deeper** — [Seven failure points of RAG systems](https://arxiv.org/abs/2401.05856)

---

## Phase 3 · Agents

- **start here** — [Building effective agents (Anthropic)](https://www.anthropic.com/engineering/building-effective-agents)
- **go deeper** — [ReAct: synergising reasoning and acting](https://arxiv.org/abs/2210.03629)
- **reference** — [LangGraph documentation](https://langchain-ai.github.io/langgraph/)
- **reference** — [Model Context Protocol](https://modelcontextprotocol.io/)
- **go deeper** — [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/)
- **go deeper** — [Prompt injection explained (Simon Willison)](https://simonwillison.net/series/prompt-injection/)

---

## Watch

Short, and worth the minutes.

| Length | What | Why |
|---|---|---|
| 3 min | [What is RAG? (IBM Technology)](https://www.youtube.com/watch?v=T-D1OfcDW1M) | the clearest three-minute version of the idea |
| 60 min | [Let's build GPT from scratch (Karpathy)](https://www.youtube.com/watch?v=kCc8FmEb1nY) | what the model is actually doing when you call it |
| 25 min | [Intro to LLM agents (DeepLearning.AI short courses)](https://www.deeplearning.ai/short-courses/) | a second voice on the agent loop |

## Keep open while you build

- [HTTP status codes, honestly](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) — you will meet 422 a lot
- [curl cheat sheet](https://everything.curl.dev/http/post) — for testing without the UI
- [Conventional commits](https://www.conventionalcommits.org/) — the commit message shape used all programme
- [Mermaid live editor](https://mermaid.live/) — for the diagrams in your ADRs

## For the laugh

- [Hello World, the hard way](https://giphy.com/gifs/computer-programming-l0HlOBZcl7sbV6LnO) — every week 1, everywhere
- [It works on my machine](https://giphy.com/gifs/3o7TKDEqnOGlhLGmnm) — keep it for the week your lab VM disagrees with your laptop
- [Debugging, dramatised](https://giphy.com/gifs/season-11-the-simpsons-11x9-3orieS4jfHJaKfGf8c) — W12 and W14 will earn this

Each week's `resources.md` picks one gif that fits that week's particular pain.
