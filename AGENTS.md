# Agent guide

This repo is a teaching lesson. A coding agent (Codex CLI or Claude Code) is used
*live, in front of students*, to extend the beer notebook.

## Environment

- Python 3.10+. Install deps with `pip install -r requirements.txt`.
- Verify the env before doing anything:
  `python -c "import sklearn, numpy, pandas, matplotlib; print('ok')"`

## Layout

- `notebooks/01_sentiment_analysis_beer.ipynb` — main lesson. The two
  `# Agent demo A/B` cells are where you add work; the task spec is in the
  markdown cell directly above each.
- `notebooks/02_nli_exercise.ipynb`, `notebooks/03_sentiment_analysis_wine.ipynb` — exercises.
- `data/{beer,nli,wine}/` — datasets ship with the repo; notebooks load them via
  local relative paths first and only fall back to a GitHub raw URL.

## Conventions (important)

- **Never touch the test set** until the very end. Tune on `dev` only, then report
  test accuracy exactly **once**. This is the core lesson; don't violate it.
- Prefer `scikit-learn` only — no deep learning unless asked.
- Keep additions in the notebook as small, runnable cells, and **run them** so the
  output (plots, numbers) is saved in the notebook.
- When iterating ("auto-research"), keep a short markdown log of what you tried and
  the resulting dev accuracy — treat it like a lab notebook.
- Don't reformat or rewrite the existing manual/exercise cells; only add below the
  designated agent cells.

`CLAUDE.md` points here so both agents read the same guidance.
