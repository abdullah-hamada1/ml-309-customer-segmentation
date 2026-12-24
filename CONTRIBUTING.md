# Contributing

This is the team project for the Machine Learning course: one notebook per member. Each member uploads their own part through a fork, a branch and a pull request. The teamwork mark comes from exactly that, so nobody uploads another member's work.

## Layout

- `notebooks/` — one notebook per member, named `part-N-<topic>.ipynb`.
- `docs/contributions.md` — the table of who wrote which part and which cover-sheet item they own.
- `README.md` — project overview and how the work is split.

## Steps

1. Fork this repository to your own account.
2. In your fork, create a branch named `part-N-<name>` — for example `part-6-mohamed-hussein`.
3. Add your notebook under `notebooks/`: **Add file → Upload files**, then choose **Create a new branch for this commit** and use the branch name from step 2.
4. Open a pull request against `main` in this repository. Title it `Part N — <topic>`, for example `Part 6 — Evaluation, GUI and MiniBatch K-Means`.
5. In the pull request description, say which cover-sheet item your part covers and which part number you are.

## Rules

- Do not edit another member's notebook. Only your own file, and your own row in `docs/contributions.md`.
- Keep the shared setup cells at the top of your notebook so it still runs on its own.
- Do not commit the dataset (`online_retail.csv`) or large output files.
- Do not push directly to `main`. Everything goes through a pull request.
