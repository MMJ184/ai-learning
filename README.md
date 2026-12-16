# AI learning: month 1

My AI practice, twice a day (9:30–10:30 AM and 9:00–10:00 PM IST), from 17 December 2026 to 13 January 2027:
Python, NumPy and pandas, the math behind machine learning, and scikit-learn.

The day-by-day plan with a checklist is in [PLAN.md](PLAN.md).

Study guide with every night's lesson: [AI Learning Plan](https://claude.ai/artifact/5MJxvaW9sNxjp7rjmPWuCu)

## What's here

| Path | What it is |
| --- | --- |
| `notebooks/` | One practice notebook per week. Run each exercise cell; its checks print ✅ Correct when it works. |
| `solutions/` | Worked answers. Open only after 20 minutes of being stuck. |
| `data/` | `penguins.csv`, `tips.csv` and `titanic.csv`, used all month. |
| `scripts/` | Small Python scripts, starting with `github_stars.py` on Day 6. |
| `check_setup.py` | Day 1 check that Python, the libraries and the data are ready. |
| `notes.md` | Three lines of notes each night. |

## Every day

**Morning, 9:30–10:30 AM: learn**
1. `git pull` (in case you worked on the other laptop)
2. Read the day's lesson in the study guide and watch its video
3. Try the lesson's small examples in a scratch cell

**Night, 9:00–10:00 PM: practice**
1. Do the day's exercises in the week's notebook until every check prints ✅
2. Write three lines in `notes.md` and tick the day in `PLAN.md`
3. `git add .`, `git commit -m "Day N: topic"`, `git push`

## Commands

| Task | Command |
| --- | --- |
| Install Python and every library | `uv sync` |
| Check the setup | `uv run python check_setup.py` |
| Add a library | `uv add <name>` |
| Run a script | `uv run python scripts/github_stars.py` |

In VS Code, pick the `.venv` kernel (Python 3.13) at the top right of a notebook.

## Month 1 results

Paste your Day 28 results table here.

## Data sources

- Penguins: Palmer Penguins by Allison Horst, Alison Hill and Kristen Gorman (CC0), via the seaborn-data repository
- Tips and Titanic: the seaborn-data example datasets
