# Your repo, every week

One repo. Thirty weeks. It is yours, and it only ever grows.

This page is the part that does not change. Each week's `activity.md` tells you *what* to
build; this tells you *where* it goes and how it gets there — the same five moves, week
after week, from Week 1 to Week 30.

---

## The one rule

**Your repo and the course repo never stay connected.** Cloning the course repo once, to
get a clean starting point, is fine — and Week 4's guide shows you how. What is not fine is
leaving it wired up: repoint `origin` at your own repo immediately, never fork it, and never
run `git pull` against it.

```bash
git remote -v     # must list your repo, and only yours
```

> **Why this matters more than it looks.** The course repo holds the application at the
> week *already taught* — deliberately one week behind you. It contains the same files you
> edit: `api/main.py`, `src/pipeline/store.py`. Pulling from it would drop last week's
> `api/main.py` straight on top of the work you just did, and the conflict would land in the
> exact file where your API contract lives. Everything you need from the course arrives as
> a **web page you read**, never as code you merge.

You type the code. That is the whole point of the lab.

---

## Where this week's material is

Each week is published as a permanent link, handed out on the morning of Day 1:

```
https://github.com/IsinghGitHub/RAGProject/tree/wNN/course/week-NN
```

Week 4 is at `.../tree/w04/course/week-04`. Bookmark the week's link when you get it — it
is frozen at release and will not move or change under you mid-week.

### The reference solution, after the week closes

Once a week's lab has closed, a second link appears with a worked solution:

```
https://github.com/IsinghGitHub/RAGProject/tree/wNN-solution/course/week-NN/solutions
```

It does not exist while the lab is running, so do not go looking for it mid-week. It is
there to check your own work against afterwards — read it once you have your version
working, not instead of writing one. Your repo is still the thing being built, and the code
you typed is the thing you will be able to explain.

Five files, every week, always the same five:

| File | For | What it is |
|---|---|---|
| `README.md` | everyone | Where we are, what you build, both agendas, definition of done |
| `day1.md` | class | The 10:00–13:00 run sheet for Day 1 |
| `day2.md` | class | The same, for Day 2 |
| `activity.md` | **you** | Day-by-day tasks with the exact commands — your main page |
| `resources.md` | you | Links, videos, diagrams |

`activity.md` is the one you work from. Open it on Day 1 and keep it open until Friday.

---

## Once, at the start

You created your repo in Week 1. It looks like this:

```
~/<your-name>-capstone/        your repo, your GitHub account, your history
├── api/                       the FastAPI service
├── src/pipeline/              settings, logging, the pipeline, the SQLite store
├── tests/                     pytest — these must stay green
├── docs/adr/                  your architecture decisions
└── .venv/                     not committed
```

If a lab machine is rebuilt and your git identity is gone, set it again — repo-scoped, not
global, because the next person to log in inherits a global config:

```bash
cd ~/<your-name>-capstone
git config user.name  "Your Name"
git config user.email "you@example.com"
```

> **Use the same email as your GitHub account.** Otherwise your commits will not link to
> your profile when you open Friday's pull request.

### On the lab environment, set the proxy prefix once

The lab serves your API through a proxy that puts your app under a path prefix. The Swagger
page at `/docs` does not know about that prefix, so **Try it out** builds its request
without it, the request never reaches your server, and you get `405 Method Not Allowed`
back from the proxy instead. Tell uvicorn the prefix once:

```bash
echo 'export UVICORN_ROOT_PATH=/proxy/8000' >> ~/.bashrc
source ~/.bashrc
```

Every week's `uvicorn` command then works exactly as written in that week's guide. Check
the value against your own address bar: if the docs page sits at `.../proxy/8000/docs`,
the line above is right.

> **Only on the lab machine.** Your laptop has no proxy in front of it, so leave the
> variable unset there. With it set locally, Swagger posts to a path your own server does
> not serve and you get a 404 instead.

---

## Every week, the same five moves

**1 · Monday — start the week on a branch.** Your `main` always holds finished weeks only.

```bash
cd ~/<your-name>-capstone
git checkout main && git pull
git checkout -b week-NN
source .venv/bin/activate
```

**2 · Edit the files yourself**, following that week's `activity.md`. It names every file
before the first instruction and says whether you edit it, create it, or leave it alone.

**3 · Test locally before every commit.** The two that matter:

```bash
pytest                                    # must stay green, every week
uvicorn api.main:app --reload --port 8000 # then curl it, per activity.md
```

**4 · Commit at each lab step**, not once at the end. `activity.md` gives you the message
to use. A week should end with four to six commits, not one.

**5 · Friday — close the week.**

```bash
pytest
git add -A
git commit -m "chore(wNN): week NN complete"
git push -u origin week-NN
```

Open a pull request into **your own** `main`, paste that week's definition-of-done
checklist into the description, tick every box, merge it yourself, and submit the PR link.

---

## How next week continues from this one

Merging Friday's PR is what makes the next week possible. Your `main` becomes the finished
state of week N, and week N+1 branches straight off it:

```mermaid
gitGraph
    commit id: "week 3 merged"
    branch week-04
    commit id: "lab step 1"
    commit id: "lab step 2"
    commit id: "week 4 complete"
    checkout main
    merge week-04
    branch week-05
    commit id: "..."
```

Nothing is ever copied between weeks and nothing is reset. The repo you push on Friday of
Week 30 still contains the first commit you made in Week 1.

> **The habit this builds.** Your `/ask` contract was locked in Week 3. Weeks 4 to 18
> change nearly everything behind it, and the `curl` you wrote in Week 3 still works in
> Week 18. Additive change only.

---

## If something goes wrong

| Symptom | Likely cause | Try |
|---|---|---|
| `*** Please tell me who you are.` | fresh lab machine, no git identity | set `user.name` and `user.email`, then re-run the commit |
| `Updates were rejected` on push | the branch moved on the remote | `git pull --rebase` then push again |
| Last week's tests now fail | something was removed, not added | compare field names with last week — change must be additive |
| The week's link 404s | that week is not released yet | it goes live on the morning of Day 1 |
| You pulled from the course repo | conflicts in `api/main.py` | `git merge --abort`, remove the remote, keep your own work |

Ask in the cohort channel with three lines: the command you ran, the full error, and what
you expected.
