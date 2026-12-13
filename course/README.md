# The course

One assistant, built one layer at a time, over thirty weeks.

**New here, or want the workflow in one page?** Read [WORKFLOW.md](WORKFLOW.md) — how your
repo is set up, where each week's material comes from, and the five moves you repeat every
week.

## Where each week's material lives

Weekly material is **not** on this branch. Each week is published on the morning of its
first class as a frozen tag, at a link of this shape:

```
https://github.com/IsinghGitHub/RAGProject/tree/wNN/course/week-NN
```

The link you are given in class is permanent — it cannot move or change under you
mid-week. A link that 404s is a week that has not been released yet.

## How a week works

Two classes, 10:00–13:00, and the after-class work each one sets. The week closes with a
push by Friday.

| Day | What happens | Where |
|---|---|---|
| **Day 1** · in class | Concepts, live demos, Lab Step 1 started in class | `day1.md` + the Day 1 notebook |
| **Day 1** · after class | Finish Day 1's steps against your own corpus | `activity.md` |
| **Day 2** · in class | Remaining concepts, demos, the rest of the lab steps | `day2.md` + the Day 2 notebook |
| **Day 2** · after class | Measure, update the ADR, then definition-of-done, push and PR | `activity.md` |

Each week folder holds the same five files:

| File | For | What it is |
|---|---|---|
| `README.md` | everyone | Where we are, what you build, both agendas, definition of done |
| `day1.md` | class | The 10:00–13:00 run sheet — talk, demo, lab, break, wrap |
| `day2.md` | class | The same, for Day 2 |
| `activity.md` | participants | Day-by-day tasks with the exact git commands |
| `resources.md` | participants | Links, videos, diagrams, and one gif worth the click |

## The thirty weeks

### Phase 1 · Foundations, eval literacy and system design

| Wk | Theme | What your assistant gains |
|----|-------|---------------------------|
| 01 | Hello LLM, repo discipline, ADR | a repo, a first API call, ADR-0001 |
| 02 | Async pipeline | typed settings, JSON logs, retries, SQLite |
| 03 | FastAPI, UI, testing | `/ask`, `/ask_batched`, `/health`, Streamlit, pytest |
| 04 | LLM app foundations, model landscape | structured `Answer`, real streaming, real cost |
| 05 | Prompting and eval literacy | golden set, LLM-as-judge · **M1 · Design Review 1** |

### Phase 2 · RAG engineering core

| Wk | Theme | What your assistant gains |
|----|-------|---------------------------|
| 06 | Naive RAG from scratch | chunk, embed, retrieve, ground — in ~100 lines |
| 07 | Embedding and chunking experiments | Qdrant, a measured grid, a defended choice |
| 08 | Ingestion and PII | real parsers, metadata, PII scrub, filters |
| 09 | Advanced retrieval *(danger zone)* | hybrid search, reranking, query rewriting |
| 10 | Optimisation, caching, KB lifecycle *(danger zone)* | caching, tombstones, your first runbook |
| 11 | RAG evaluation, applied | RAGAS, an 8-KPI dashboard, thresholds you can defend |
| 12 | RAG debugging lab | trace reading · **M2 · Design Review 2** |

### Phase 3 · Agent foundations

| Wk | Theme | What your assistant gains |
|----|-------|---------------------------|
| 13 | Tool calling and API agents | decide → act → observe; RAG becomes one tool |
| 14 | Raw agent loop, failure-oriented design *(peak density)* | a hand-built loop that survives failure |
| 15 | Agent memory | memory that helps, proven before adopted |
| 16 | LangGraph workflows | the loop, re-expressed as named graph nodes |
| 17 | Planning, streaming UX, human-in-the-loop *(danger zone)* | plans, reflection, approval gates |
| 18 | Agents + RAG + injection defense | grounded, tool-using, injection-resistant · **M3 · Design Review 3** |

### Phase 4 · Weeks 19–30

Not yet released.

## The rule that runs through all of it

Your `/ask` contract was locked in Week 3. Weeks 4 to 18 change almost everything behind
it — tool calling, retrieval, reranking, caching, an agent loop — and the `curl` command
you wrote in Week 3 still works in Week 18. Additive change only. That is the single
engineering habit this programme is built to give you.

## Danger zones and calm weeks

The decks mark some weeks heavy and some deliberately light. Plan your lab time with it.

| Heavy | Calm |
|---|---|
| W6 first RAG · W9 retrieval · W10 ops · W14 agent loop · W17 planning · W18 integration | W5 eval · W11 measurement · W15 memory · W16 framework |

W14 is the densest week of the programme. W15 is calm by design, immediately after it.

## For the instructor

The build order for any week, start to finish:

1. Read the deck: `pdftotext -layout "<deck path>" -` — both day outlines, the "where we
   are" bridge, every lab step and its sub-beats, the wrap slide.
2. `course/week-NN/README.md` — the bridge, what the week adds, both agendas, the DoD.
3. `day1.md`, `day2.md` — the 3-hour run sheets, timings taken from the deck's own minutes.
4. `notebooks/wkNN_dayN_<slug>.ipynb` — house style, runs with no API key. Day 1 always;
   Day 2 when the deck has live demos.
5. `activity.md` — days 1 to 5, with the exact git commands and a testable DoD.
6. `resources.md` — four to eight links, a video or two, a diagram, one good gif.
7. `instructor/weeks/week-NN/` — teaching notes, prep checklist, and working solutions.
8. Release it as a tag on the morning of Day 1 — the material never lands on `main`:

   ```bash
   bash instructor/tools/release_week.sh NN   # checks, then builds the tag locally
   git push origin wNN                        # publishes it
   ```

   The script prints the participant link and the command to withdraw the week again.

Style rules are in [STYLE.md](STYLE.md) and are binding. The weekly link library is in
[resources/](resources/). Release tooling lives with the instructor material.
