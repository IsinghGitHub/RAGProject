# Architecture

Two systems are described here. The **capstone** is what participants build — one
question-answering assistant that gains a layer every week. The **teaching repo** is the
machinery that delivers it. Both are written in the ADR format the course itself teaches,
because the first thing a participant is asked to produce in Week 1 is an ADR.

---

## Part 1 — The capstone

### Where it ends up

By the end of Week 18 the assistant is grounded, tool-using, measured, and
injection-resistant. Every box below is added by a specific week, and once added it is
never rewritten from scratch — only extended.

```mermaid
flowchart TB
    subgraph Ingest["Ingestion · W8"]
        P[parsers<br/>pdf · html · docx · md] --> CH[chunker] --> PII[PII scrub] --> MD[metadata]
    end
    subgraph Index["Index · W6 W7"]
        EMB[embedder + cache] --> VS[(Qdrant<br/>capstone_chunks)]
    end
    subgraph Retrieve["Retrieval · W6 W9 W10"]
        DEN[dense] --> HYB[hybrid merge]
        BM[BM25] --> HYB
        HYB --> RR[cross-encoder rerank] --> FLT[metadata filter] --> CA[(3-layer cache)]
    end
    subgraph Agent["Agent · W13–W18"]
        LOOP[decide → act → observe] --> TOOLS[tools]
        TOOLS --> RAGTOOL[retrieval as a tool]
        LOOP --> MEM[memory] --> PLAN[plan + reflect] --> HITL[approval gate] --> INJ[injection defense]
    end
    subgraph Gen["Generation · W4 W6"]
        GP[grounded prompt] --> TC[tool-calling Answer<br/>content · confidence · sources<br/>cost_usd · retries · schema_version]
    end
    subgraph Eval["Evaluation · W5 W11"]
        GOLD[golden set] --> JUDGE[LLM-as-judge] --> RAGAS[RAGAS] --> KPI[8-KPI dashboard]
    end
    subgraph Surface["Surface · W3"]
        API["FastAPI<br/>/ask · /ask_batched · /health"] --> UI[Streamlit]
    end

    MD --> EMB
    VS --> DEN
    CA --> RAGTOOL
    RAGTOOL --> GP
    TC --> API
    TC -.measured by.-> GOLD
```

### Week → component matrix

Read this as the contract: the left column is what the week adds, the right column is what
it must not break.

| Wk | Adds | Must not break |
|----|------|----------------|
| 1 | repo, `hello_llm.py`, ADR-0001 framing | — |
| 2 | async pipeline, typed `Settings`, JSON logs, retry + backoff, SQLite store | the CLI entry point |
| 3 | FastAPI `/ask` `/ask_batched` `/health`, Streamlit UI, pytest | the W2 pipeline's internals |
| 4 | tool-calling `Answer` with `confidence` + `sources`, real streaming, real `cost_usd` from `usage`, `schema_version` | **the W3 HTTP contract — additive only** |
| 5 | 20-entry golden set, LLM-as-judge, stakeholder map · **M1 + DR #1** | the `/ask` shape under test |
| 6 | chunk → embed → cosine → grounded answer, in ~100 lines, first KPI snapshot | the Answer contract |
| 7 | Qdrant, second embedder, fixed-window chunker, embedder × chunker grid, ADR-0003 | the retrieval call signature `ask_rag(q, store, k)` |
| 8 | real parsers, metadata, PII scrub, filter DSL, `capstone_chunks_v2` | existing retrieval results for Markdown docs |
| 9 | BM25 + dense hybrid, cross-encoder rerank, query rewriting *(stretch)* | precision measured at W8 |
| 10 | 3-layer cache, tombstones, `kb_version`, document-update runbook | eval reproducibility |
| 11 | RAGAS, 8-KPI dashboard, defensible thresholds | nothing — this week adds no behaviour |
| 12 | failure taxonomy, trace reading · **M2 + DR #2** | every KPI from W11 |
| 13 | tool calling, API agents, structured data; RAG becomes one tool | the RAG path as a fallback |
| 14 | hand-built ReAct loop, failure framework, test discipline | the W13 tool schemas |
| 15 | session and cross-session memory, proven before adopted | latency budget |
| 16 | the raw loop re-expressed as a LangGraph state machine | the W14 defenses — they become named nodes |
| 17 | planner/executor, reflection, streaming UX, HITL approval gates | TTFT the user feels |
| 18 | retrieval-as-a-tool, direct + indirect injection defense · **M3 + DR #3** | everything above |

Weeks 19–30 are not yet released. The matrix extends when they are.

### The one rule that holds it together

`/ask` and `/ask_batched` were locked in ADR 0002 at Week 3 and are **only ever extended
additively**. Week 4 adds three fields; weeks 6 to 18 change everything behind them. A
participant's Week 3 `curl` command must still work in Week 18. That is the whole lesson
about contracts, taught by living with one for fifteen weeks.

---

### ADR-A: Application shape — modular monolith

**Status:** Accepted · **Date:** 2026-12-12 · **Deciders:** instructor

#### Context

The capstone runs on a shared lab VM with one Python environment, limited ports, and
participants whose deployment experience ranges from none to professional. It must stay
runnable on a laptop with no network, and it must be debuggable by someone in week 6 of
learning this material. It also has to carry fifteen more weeks of additions without a
rewrite.

#### Decision

A single FastAPI process with internal module boundaries — `src/pipeline/`, later
`src/rag/`, `src/agent/`, `src/eval/` — and one public HTTP contract.

#### Options considered

**Option A — modular monolith (chosen)**

| Dimension | Assessment |
|---|---|
| Complexity | Low — one process, one `uvicorn` command |
| Cost | Zero infrastructure beyond the VM |
| Scalability | Adequate; the course measures latency, it does not serve traffic |
| Team familiarity | Matches the decks and the existing W3 code exactly |

**Pros:** one thing to start, one log, one debugger; module boundaries still teach
separation; a participant who breaks retrieval sees the traceback immediately.
**Cons:** nothing teaches service boundaries directly; a slow embedder blocks the request
thread unless it is made async.

**Option B — split retrieval and generation services**

| Dimension | Assessment |
|---|---|
| Complexity | High — two processes, two ports, a contract between them |
| Cost | Two VM slots per participant |
| Scalability | Better in theory, irrelevant at this scale |
| Team familiarity | Low |

**Pros:** teaches real service boundaries and independent deployment.
**Cons:** doubles the surface where a participant can get stuck on plumbing rather than on
retrieval; the lab VM's port allocation makes it fragile; a dead service looks identical to
a bug.

**Option C — notebook-first, thin API at the end**

| Dimension | Assessment |
|---|---|
| Complexity | Lowest to start, highest to finish |
| Cost | Zero |
| Scalability | None |
| Team familiarity | High |

**Pros:** fastest path to a working RAG demo.
**Cons:** defeats the programme's purpose. Notebooks do not have a contract, cannot be
load-tested, and cannot be regression-tested; the W3→W18 "your curl still works" lesson
disappears entirely.

#### Trade-off analysis

B buys a lesson about service boundaries at the price of roughly a day per participant in
plumbing, in a programme whose scarce resource is lab minutes. C buys speed at the price of
every engineering lesson the programme exists to teach. A keeps the engineering discipline
and spends the lab minutes on retrieval quality, which is where the grade is.

#### Consequences

- Easier: starting, debugging, load-testing, and keeping fifteen weeks of additions coherent.
- Harder: teaching service decomposition — it is covered as discussion, not as lab work.
- Revisit: if a Phase 4 week (W19–30) requires an async worker, add a queue rather than a
  second service.

---

### ADR-B: Vector store — in-memory first, then Qdrant

**Status:** Accepted · **Date:** 2026-12-12

#### Context

Week 6 teaches RAG from scratch — no framework, no vector database, about a hundred lines
of Python. Week 7 needs a real store with persistence and metadata filtering. The choice
has to survive W8's payload indexes, W9's hybrid search, and W10's tombstones.

#### Decision

An in-memory list with cosine similarity for Week 6, replaced by Qdrant from Week 7.

#### Options considered

| | In-memory → Qdrant (chosen) | Chroma throughout | pgvector |
|---|---|---|---|
| Complexity | Low → Medium | Low | High |
| Cost | Free, local | Free, local | Needs Postgres on the VM |
| Hybrid + filtering | Native, first-class | Weaker filtering, no native BM25 | Strong SQL filtering, bolted-on vectors |
| Team familiarity | Taught from zero | Taught from zero | Assumes SQL fluency |

**Why not Chroma:** W9's hybrid search and W10's tombstone pattern both lean on payload
indexes and named vectors. Doing them on Chroma means working around the store rather than
with it.
**Why not pgvector:** it adds a database administration problem to a retrieval course.

#### Consequences

- Easier: W8 metadata filters, W9 hybrid, W10 soft deletes all map onto features that exist.
- Harder: one migration in week 7 — deliberate, and it is itself the lesson about why you
  build the naive version first.
- Revisit: never within W1–18. A Phase 4 scale week may revisit.

---

### ADR-C: Frameworks arrive late, on purpose

**Status:** Accepted · **Date:** 2026-12-12

#### Context

LangChain and LlamaIndex would make Week 6 a twenty-line exercise. LangGraph would make
Week 14 trivial. Both would also make every later failure opaque.

#### Decision

Build raw first, adopt the framework after the hand-built version exists: naive RAG by hand
in W6, the ReAct loop by hand in W14, LangGraph in W16.

**Rejected — framework first:** faster to a demo, but when retrieval returns nothing in
week 9 the participant has no model of what is happening inside, and the W16 lesson
("informed adoption — we built it raw, now we name it") has nothing to stand on.

#### Consequences

- Easier: debugging in W9–W12, and the W16 adoption lands as a judgement rather than faith.
- Harder: W6 and W14 are the two densest weeks in their phases. Both are flagged in the
  decks as danger zones, and the run sheets split their hands-on blocks in two.

---

## Part 2 — The teaching repo

### ADR-D: One repo, instructor material excluded locally

**Status:** Accepted · **Date:** 2026-12-12

#### Context

Three constraints collide. Participant material must be released **just before** its week —
not earlier. Instructor material (timings, answers, forward solutions) must never be
visible. And the GitHub remote is public, so the programme, institution and lab vendor must
not be identifiable from anything pushed.

#### Options considered

**Option A — one repo, `instructor/` in `.git/info/exclude`, plus a release script (chosen)**

| Dimension | Assessment |
|---|---|
| Complexity | Low |
| Leak risk | Low — the exclusion file is never pushed, so it cannot leak the names it hides |
| Authoring friction | None — one working tree |

**Pros:** the mechanism already exists in this repo and is already guarded by a pre-commit
hook; one place to work; the release gesture is explicit and scriptable.
**Cons:** excluded files are unversioned by the outer repo — mitigated by an optional inner
`git init` inside `instructor/`, which the outer repo ignores and which has no remote to
push to.

**Option B — a branch per week, merged on class morning**

**Pros:** real version history for everything; the release is a merge.
**Cons:** eighteen long-lived branches that all touch `course/` and `notebooks/`; instructor
notes would live on a branch that must never be merged, which is one mis-click from public.

**Option C — a separate instructor repo**

**Pros:** the cleanest separation.
**Cons:** two trees to keep in step; every week's notebook exists twice; cross-references
break.

#### Trade-off analysis

B's failure mode is a wrong merge, which is silent and public. C's failure mode is drift,
which is constant. A's failure mode is losing unversioned work, which the inner repo fixes.
A also reuses machinery already in place and already tested by the brand guard.

#### Consequences

- Easier: authoring, releasing, and keeping names out of the remote.
- Harder: nothing in `instructor/` is backed up by the GitHub remote. Back it up another way.
- Revisit: if a co-instructor joins and needs the instructor material, Option C becomes
  worth its cost.

#### Action items

1. [x] `instructor/` added to `.git/info/exclude`
2. [x] `instructor/tools/release_week.sh` — stages one week, prints the git commands,
       never pushes
3. [x] `instructor/tools/check_week.py` — asserts a week folder is complete and brand-safe

---

### ADR-E: Notebooks run without an API key

**Status:** Accepted · **Date:** 2026-12-12

#### Context

Thirty participants running live demos against a real model costs real money, fails when
the VM's network does, and produces different output on every screen — which makes an
"expected output" block impossible, and those blocks are how people debug themselves.

#### Decision

Every notebook runs end to end with `OPENAI_API_KEY` unset, against a stand-in model that
returns fixed text after a fixed delay. A single `RUN_REAL = False` flag near the top guards
the cells that make real calls, and those cells state what they cost.

**Rejected — require a key:** demos stop when the network does, outputs cannot be asserted,
and a participant whose key is unset spends the class debugging their environment instead
of the topic.
**Rejected — recorded fixtures only:** exact, but it hides latency and streaming behaviour,
which are the point of several weeks.

#### Consequences

- Easier: exact expected-output blocks; zero cost for in-class demos; the notebook works on
  a laptop on a train.
- Harder: the stand-in model must be extended each time a week needs a new behaviour
  (streaming in W3, tool calls in W4, embeddings in W6).
- Revisit: never. This is a house rule.

---

### Release flow

```mermaid
flowchart LR
    A[write the week] --> B[check_week.py NN]
    B --> C[release_week.sh NN]
    C --> D[course/week-NN + notebooks/]
    D --> E[instructor runs the printed git commands]
    E --> F[participants pull on class morning]
```

The script never runs `git push`. It prints the commands and stops.
