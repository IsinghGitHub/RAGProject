# The build ledger — visual system for this course

Every week this course adds one layer to the same system. The visuals exist to make that
legible: where you are in the build, what kind of moment you are in (idea, demo, lab,
hazard), and exactly what "it worked" looks like. Nothing here is decoration.

Two surfaces, two toolkits — and the reason matters.

| Surface | Toolkit | Why |
|---|---|---|
| `notebooks/*.ipynb` | Inline-styled HTML + inline SVG | Jupyter, VS Code and Colab all render it |
| `course/**/*.md` | Markdown tables, blockquotes, Mermaid | GitHub strips `style=` attributes; Mermaid it renders natively |

Do not put styled HTML in the markdown files. It will be silently flattened on GitHub,
which is where participants read them.

---

## Palette

Four base tones carry the structure, three accents carry meaning.

| Name | Hex | Job |
|---|---|---|
| ink | `#1A1F2B` | body text inside any styled block |
| indigo | `#2B3A67` | structural rules, banners, concept blocks |
| slate | `#5A6478` | secondary text, future weeks, cost notes |
| paper | `#F4F6FA` | the cool ground every insert sits on |
| amber | `#E8A33D` | **this week**, lab work, checkpoints |
| teal | `#2F6F6A` | verified — demos and expected output |
| clay | `#A8453A` | hazard — the thing that bites people |

Grounds that pair with the accents: `#FDF6E9` amber, `#EEF5F4` teal, `#FAEFEE` clay,
`#F1F2F5` slate, `#E7EBF3` inline code.

## Type

- **Headings in blocks:** `ui-serif, Charter, 'Iowan Old Style', Georgia, serif`
- **Literal values** — endpoints, paths, status codes, field names:
  `ui-monospace, SFMono-Regular, Menlo, monospace`. Monospace is this subject's own
  vernacular; use it for things that are literally typed, never as a label style.
- **Body text:** inherit. Do not set a font on prose — let Jupyter and Colab win.
- Sentence case everywhere. No tracked-out capital eyebrows.
- `max-width:52em` on every block, so lines stay under ~80 characters.

## Four rules that keep it working everywhere

1. **Inline `style=` only.** No `<style>` blocks, no CSS classes — Colab strips them.
2. **Colour is never the only signal.** Every block names its kind in words, so when
   styling is stripped the meaning survives.
3. **Always set `background` and `color` together.** Under a dark Jupyter or VS Code theme
   the block then reads as a deliberate paper insert instead of black-on-black.
4. **No external requests.** No webfonts, no remote images inside notebooks — they must run
   offline on the lab VM.

---

## The seven devices

### 1 · Week banner

Opens every notebook. Week number and title in serif, the phase above it, and one line
saying what state the build is in today.

```html
<div style="max-width:52em;border:1px solid #2B3A67;border-left:6px solid #E8A33D;background:#F4F6FA;color:#1A1F2B;padding:18px 22px;margin:0;">
  <div style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px;color:#5A6478;">Phase 1 · Foundations and eval literacy</div>
  <div style="font-family:ui-serif,Charter,'Iowan Old Style',Georgia,serif;font-size:32px;line-height:1.15;margin:6px 0 4px 0;">Week 4 · Day 1 — Open the body</div>
  <div style="font-size:15px;color:#2B3A67;">You have an API. Today you replace the guesswork inside it with a tool-calling <code style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;background:#E7EBF3;padding:1px 4px;">Answer</code> and a real cost number.</div>
</div>
```

### 2 · Build-stack strip

Sits directly under the banner. The sequence of layers the capstone gains; shipped ones
solid, this week in amber, what is coming in slate. This is the deck's "where we are",
carried into the notebook.

```html
<div style="max-width:52em;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11.5px;line-height:2.2;margin:6px 0 20px 0;">
<span style="background:#2B3A67;color:#FFFFFF;padding:3px 8px;">w2 async pipeline</span>
<span style="color:#5A6478;"> → </span>
<span style="background:#2B3A67;color:#FFFFFF;padding:3px 8px;">w3 http contract</span>
<span style="color:#5A6478;"> → </span>
<span style="background:#E8A33D;color:#1A1F2B;padding:3px 8px;font-weight:600;">w4 structured answer · you are here</span>
<span style="color:#5A6478;"> → </span>
<span style="background:#E7EBF3;color:#5A6478;padding:3px 8px;">w5 golden set</span>
<span style="color:#5A6478;"> → </span>
<span style="background:#E7EBF3;color:#5A6478;padding:3px 8px;">w6 retrieval</span>
</div>
```

### 3 · Section rule

Opens each `§` section. Carries the section number, the title, and what it costs you in
minutes — so the clock is always visible during a 3-hour class.

```html
<div style="max-width:52em;border-top:1px solid #2B3A67;margin:30px 0 12px 0;padding-top:8px;">
  <span style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px;color:#E8A33D;">§2</span>
  <span style="font-family:ui-serif,Charter,'Iowan Old Style',Georgia,serif;font-size:21px;color:#1A1F2B;margin-left:10px;">Three ways to force a shape</span>
  <span style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11.5px;color:#5A6478;margin-left:10px;">30 min · slides 11–19</span>
</div>
```

### 4 · Callout

Five kinds, one pattern. Swap the rule colour, the ground, and the opening word.

| Kind | Rule | Ground | Opens with |
|---|---|---|---|
| Concept | `#2B3A67` | `#F4F6FA` | `Concept.` |
| Demo | `#2F6F6A` | `#EEF5F4` | `Demo.` |
| Lab | `#E8A33D` | `#FDF6E9` | `Lab.` |
| Pitfall | `#A8453A` | `#FAEFEE` | `Pitfall.` |
| Cost | `#5A6478` | `#F1F2F5` | `Cost.` |

```html
<div style="max-width:52em;border-left:3px solid #A8453A;background:#FAEFEE;color:#1A1F2B;padding:10px 14px;margin:14px 0;">
<strong style="font-family:ui-serif,Charter,'Iowan Old Style',Georgia,serif;">Pitfall.</strong> A model that answers in prose when you asked for JSON will still parse 9 times out of 10. The tenth takes production down at 2 a.m.
</div>
```

Cost blocks stay deliberately quiet in slate — an accounting note, not an alarm. Clay is
reserved for things that actually bite.

### 5 · Expected output

Follows every code cell whose result is checkable. The existing house convention, kept.

```html
<div style="max-width:52em;border-left:3px solid #2F6F6A;background:#EEF5F4;color:#1A1F2B;padding:9px 14px;margin:10px 0;">
<div style="font-size:13px;margin-bottom:5px;">What you should see <span style="color:#5A6478;">(exact)</span></div>
<pre style="margin:0;padding:0;border:0;background:transparent;color:#1A1F2B;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12.5px;white-space:pre-wrap;">200 {'status': 'ok'}
200 {'content': '…', 'cost_usd': 0.0, 'retries': 0}</pre>
</div>
```

Mark it `(exact)` when the output is deterministic and `(example)` when it is not. People
debug against this line, so the distinction is not cosmetic.

### 6 · Checkpoint

Closes each section with one testable claim. Not "you learned about streaming" — something
a person can check in ten seconds.

```html
<div style="max-width:52em;border:1px solid #E8A33D;background:#FDF6E9;color:#1A1F2B;padding:10px 14px;margin:16px 0;">
<span style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;">☐ Checkpoint</span> — you can point at the line that makes <code style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;background:#E7EBF3;padding:1px 4px;">/ask_batched</code> return <code style="font-family:ui-monospace,SFMono-Regular,Menlo,monospace;background:#E7EBF3;padding:1px 4px;">confidence</code>.
</div>
```

### 7 · Clock strip

Only in notebooks, at the top, under the stack strip. Shows how the three hours are spent,
proportionally — the widths are the minutes.

```html
<div style="max-width:52em;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11px;margin:0 0 20px 0;">
  <div style="display:flex;width:100%;">
    <div style="flex:30;background:#2B3A67;color:#FFFFFF;padding:5px 7px;">30 concepts</div>
    <div style="flex:45;background:#2F6F6A;color:#FFFFFF;padding:5px 7px;">45 demos</div>
    <div style="flex:15;background:#E7EBF3;color:#5A6478;padding:5px 7px;">15 break</div>
    <div style="flex:70;background:#E8A33D;color:#1A1F2B;padding:5px 7px;">70 lab</div>
    <div style="flex:20;background:#F1F2F5;color:#5A6478;padding:5px 7px;">20 wrap</div>
  </div>
  <div style="color:#5A6478;padding-top:4px;">10:00 → 13:00</div>
</div>
```

In the markdown day sheets, the same information is a table — see below.

---

## Diagrams

**In notebooks: inline SVG.** 1px indigo strokes, mono labels, no gradients, no shadows,
`max-width:52em`. Amber marks the piece this week adds.

```html
<svg viewBox="0 0 520 70" style="max-width:52em;width:100%;" role="img" aria-label="Question flows through the API into the pipeline and back as a typed answer">
  <rect x="2"   y="20" width="104" height="30" fill="none" stroke="#2B3A67"/>
  <rect x="140" y="20" width="104" height="30" fill="none" stroke="#2B3A67"/>
  <rect x="278" y="20" width="104" height="30" fill="#FDF6E9" stroke="#E8A33D"/>
  <rect x="416" y="20" width="102" height="30" fill="none" stroke="#2B3A67"/>
  <path d="M106 35h34M244 35h34M382 35h34" stroke="#5A6478" fill="none"/>
  <g font-family="ui-monospace,Menlo,monospace" font-size="11" fill="#1A1F2B" text-anchor="middle">
    <text x="54"  y="39">question</text>
    <text x="192" y="39">/ask_batched</text>
    <text x="330" y="39">tool call</text>
    <text x="467" y="39">Answer</text>
  </g>
</svg>
```

Always give the `<svg>` an `aria-label` describing what it shows — it is the fallback when
the SVG is stripped, and it is what a screen reader gets.

**In markdown: Mermaid.** GitHub renders it; no styling to lose.

~~~
```mermaid
flowchart LR
    Q[question] --> API["/ask_batched"] --> T[tool call] --> A[Answer]
```
~~~

---

## Markdown devices for the week docs

### Agenda table — the day sheet's spine

| Time | Block | Mode | What happens |
|---|---|---|---|
| 10:00 | Where we are | Talk | Last week's green checks, today's one sentence |
| 10:10 | Tokens, cost, latency | Talk | 1 token ≈ 4 chars; the cost formula; TTFT vs total |
| 10:35 | Tokenizer walkthrough | Demo | Notebook §1 — paste a paragraph, switch language |
| 11:15 | — | Break | 15 min |
| 11:30 | Lab Step 1 | Lab | Tool-calling `ask_llm`, in pairs |
| 12:40 | Wrap | Talk | What is green tonight, what Day 2 opens with |

Mode is always one of **Talk**, **Demo**, **Lab**, **Break** — so a participant scanning the
table knows whether to have hands on the keyboard.

### Definition of done — always checkboxes, always testable

```markdown
- [ ] `curl -X POST .../ask_batched -d '{"question":"What is RAG?"}'` returns `confidence` and `sources`
- [ ] `schema_version` is the string `v1`
- [ ] Old fields `cost_usd` and `retries` are still there — additive, not breaking
- [ ] `pytest` is green
```

### Callouts in markdown — blockquote plus the word

```markdown
> **Pitfall.** `response.usage` is `None` when you stream without asking for it.
> Set `stream_options={"include_usage": True}` or your cost column fills up with zeros.
```

### File map — the first thing in every `activity.md`

A week's lab steps are worthless if the participant cannot tell which file a snippet
belongs in. Name every file once, before the first instruction, and say what happens to it.

```markdown
| File | What it is | This week |
|---|---|---|
| `api/main.py` | your public API — the contract locked in ADR 0002 | **edit** — all of Day 1 lands here |
| `src/pipeline/cost.py` | — | **create** on Day 2 |
| `src/pipeline/pipeline.py` | the Week 2 engine | **leave alone** |
```

Follow it with a tree, pruned to the paths the week touches, with an arrow per entry:

```
your-capstone/
├── api/
│   └── main.py          ← beats 1a–1e all land in this one file
└── src/pipeline/
    ├── pipeline.py      ← do NOT edit this week
    └── cost.py          ← Day 2 creates this
```

**Always call out the look-alikes.** Week 4 has two `Answer` classes in two modules; a
participant who widens the wrong one breaks ADR 0002 and cannot see why the tests fail.
Say which one, and say what breaks if they pick the other.

### Anchor — turn "near the top of the file" into a search target

Before every snippet, give the exact line that is in their repo **today**, and its line
number. If the thing they are told to find does not exist yet, say that plainly — "find
`ask_llm`" and "you are writing a new `ask_llm`" are different instructions, and the first
one sends a participant hunting for something that is not there.

````markdown
Find this line near the top (**around line 24**):

```python
from src.pipeline.pipeline import ask_llm as _pipeline_ask_llm
```
````

Imports the week needs but the current file lacks are added in the **first** beat, never at
the point of use. A `NameError` three beats later teaches nothing.

### Before and after — a `diff` fence, not a prose instruction

GitHub colours `diff`, and the shape of the change is the lesson: a block of `+` with no
`-` is what "additive" looks like.

````markdown
```diff
 class Answer(BaseModel):
     content: str
     cost_usd: float
     retries: int
+    confidence: float = Field(default=0.5, ge=0.0, le=1.0)
+    schema_version: str = "v1"
```
````

### Screenshots — only where a picture is the point

`course/week-NN/images/`, referenced `![alt](images/<name>.png)`, with an `images/README.md`
recording what each shows and how to recapture it. A rendered page or a UI state earns one.
Terminal output, file layout and before/after do not — text costs nothing, survives a dark
theme, stays greppable, and cannot leak a hostname or a home directory.

Capture the **element**, never the window, and keep the address bar out of frame: a port
number in a picture goes stale and then contradicts the commands beside it.

> **The pre-commit hook greps paths and added lines. It cannot read pixels.** Every image
> is outside the brand guard, so looking at it before committing is the only gate.

---

## Notebook contract

Every notebook in this course must satisfy all six:

1. **Runs with no API key.** A stand-in model answers in fixed text so the demo is free and
   its output is exact. `src/pipeline/fake_llm.py` is the pattern.
2. **One flag to go real.** `RUN_REAL = False` near the top; the real-call cells are guarded
   by it and say what they will cost.
3. **No server needed for the API demos.** `httpx.ASGITransport` calls the FastAPI app
   in-process — see `notebooks/wk03_day1_fastapi_and_streaming.ipynb` §1.
4. **Every code cell is followed by its expected output block.**
5. **Every section ends with a checkpoint.**
6. **The last section talks to the participant's own running service**, behind a
   `RUN_CAPSTONE = False` flag. That is where the class work meets their capstone.
7. **Nothing is written into the repo.** A notebook that needs files uses
   `tempfile.mkdtemp()`. Notebooks run with the working directory set to `notebooks/`, so a
   relative path leaves litter behind in a tracked folder.

## Naming

```
notebooks/wkNN_dayN_<slug>.ipynb      wk04_day1_structured_answers.ipynb
course/week-NN/{README,day1,day2,activity,resources}.md
instructor/weeks/week-NN/{teaching-notes,prep}.md + solutions/
```

Slugs are lowercase, underscore-separated, and name the thing built — not the topic lectured.
