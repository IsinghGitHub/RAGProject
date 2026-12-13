# Week NN · Your activity

Everything you do this week, in order, with the commands. By Friday your capstone repo has
one more layer and the push is done.

---

## Before you start · the files you touch this week

> **Required.** Name every file before the first instruction. A participant who has to guess
> which file a snippet belongs in has already lost the thread.

| File | What it is | This week |
|---|---|---|
| `<path>` | <one line> | **edit** / **create** / **leave alone** |

Where they sit — prune this to the paths the week actually touches:

```
your-capstone/
├── api/
│   └── main.py          ← <which beats land here>
├── src/
│   └── pipeline/
│       └── <new>.py     ← <created on which day>
└── docs/
    └── adr/
        └── <adr>.md     ← <appended on which day>
```

> **Any file that must NOT be edited goes here, with the reason.** If two classes share a
> name across modules, say which one the week means and what breaks if they pick the other.

Start the week on a branch:

```bash
cd ~/<your-name>-capstone
git checkout main && git pull
git checkout -b week-NN
source .venv/bin/activate
```

---

## Day 1 · in class — <what>

<One line.> Every beat below edits `<file>`.

### Na — find your place

> **Anchor every snippet.** Give the exact existing line to search for and the line number
> it sits on today, so "near the top of the file" becomes a search target. If the thing they
> are told to find does not exist yet, say so — "you are creating this" is not the same
> instruction as "find this".

Find this line (**around line NN**):

```python
<the exact line that is in their repo today>
```

If the week's code needs an import their current file lacks, add it in this first beat,
not at the point of use — a `NameError` three beats later is a bad way to learn.

### Nb — <change>

> **Show before and after as a diff.** It makes additive-vs-breaking visible at a glance,
> and GitHub colours it.

```diff
 <unchanged context line>
+<the added line>
```

**Done when:** <testable>

```bash
git add <paths>
git commit -m "feat(wNN): <what changed>"
```

## Day 1 · after class — your corpus

<Apply Day 1's work to their own documents — the step that makes it theirs.>

**Done when:** <testable>

```bash
git add <paths>
git commit -m "feat(wNN): <what changed>"
```

---

## Day 2 · in class — <what>

<One line.>

**Done when:** <testable>

```bash
git add <paths>
git commit -m "feat(wNN): <what changed>"
```

## Day 2 · after class — measure it, write it down, then close the week

The rest of the week is for these. **Finish by Friday**, so next week starts from a merged
`main`.

### Measure and write it down

<The snapshot, the comparison, the ADR update. Numbers, not impressions.>

```bash
git add docs/
git commit -m "docs(wNN): <what was recorded>"
```

### Close the week

Run the definition of done from [README.md](README.md), top to bottom. Then:

```bash
pytest
git add -A
git commit -m "chore(wNN): week NN complete"
git push -u origin week-NN
```

Open a pull request into `main`, title `Week NN — <theme>`, and merge it yourself once the
checklist in the description is ticked. Submit the PR link.

---

## Screenshots

Put them in `course/week-NN/images/` with a `README.md` recording the capture rules, and
reference them `![alt](images/<name>.png)`. Only where a picture is the point — a rendered
page, a UI state. Terminal output, file layout and before/after belong in text, which costs
nothing, stays greppable and cannot leak a hostname.

**The pre-commit hook cannot read pixels.** Look at every image before committing it.

---

## If you get stuck

| Symptom | Likely cause | Try |
|---|---|---|
| `NameError: name '<x>' is not defined` | an import from beat Na was skipped | <the import line> |
| <error they get from editing the wrong file> | <the look-alike they edited> | <how to tell the two apart> |
| <error> | <cause> | <fix> |

Ask in the cohort channel with: the command you ran, the full error, and what you expected.
Those three lines get you an answer in minutes; "it does not work" does not.
