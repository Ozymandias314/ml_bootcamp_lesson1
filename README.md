# ML in Python — with a Coding Agent (Lesson 1)

A single-lesson intro to machine learning in Python that doubles as an intro to
working with a **terminal coding agent** (Codex CLI or Claude Code). We build a
text sentiment classifier with `scikit-learn`, then hand the notebook to an agent
to extend it.

## What's here

| Notebook | Task | You drive / Agent drives |
| --- | --- | --- |
| [`notebooks/01_sentiment_analysis_beer.ipynb`](notebooks/01_sentiment_analysis_beer.ipynb) | Beer review sentiment (3-class) | Manual build + two agentic demos |
| [`notebooks/02_nli_exercise.ipynb`](notebooks/02_nli_exercise.ipynb) | Natural language inference (binary) | Exercise |
| [`notebooks/03_sentiment_analysis_wine.ipynb`](notebooks/03_sentiment_analysis_wine.ipynb) | Wine review sentiment (3-class) | Exercise |

Slides: [`slides/Tutorial1_Slides-ML_in_Python.pdf`](slides/Tutorial1_Slides-ML_in_Python.pdf)

The **beer notebook** is the main lesson:
1. **Part 0** — get a coding agent running against Python in this repo.
2. **Part 1** — Python / NumPy / scikit-learn warm-up (follow the slides).
3. **Part 2** — *manually* build a bag-of-words sentiment classifier.
4. **Part 3** — *agent demo A*: ask the agent to plot learning curves that show overfitting.
5. **Part 4** — *agent demo B*: ask the agent to iteratively improve the model (an "auto-research" loop) without touching the test set.

The **NLI** and **wine** notebooks are exercises that reuse the same workflow.

## Setup

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/ml_bootcamp_lesson1.git
cd ml_bootcamp_lesson1

python -m venv .venv && source .venv/bin/activate    # or conda
pip install -r requirements.txt

jupyter notebook        # or open the notebooks in VS Code / Colab
```

> **Before sharing:** replace `YOUR_GITHUB_USERNAME` with your GitHub handle in
> this README and in the `GITHUB_USER = ...` line at the top of each notebook's
> data-loading cell. The data also lives in `data/`, so the notebooks run fully
> offline from a local clone even before you do that — the GitHub URL is only a
> fallback (e.g. on Colab).

## Using a coding agent

Launch `claude` or `codex` **from the repo root** so the agent can read
[`AGENTS.md`](AGENTS.md) and run the notebooks. See that file for conventions.

## Data

- `data/beer/` — beer reviews, 3-class (20k / 5k / 5k).
- `data/nli/`  — MNLI subset, binary entailment vs. contradiction.
- `data/wine/` — *Wine Enthusiast* reviews, 80–100 points bucketed to 3 classes
  (20k / 5k / 5k). See [`data/wine/README.md`](data/wine/README.md) for provenance.
