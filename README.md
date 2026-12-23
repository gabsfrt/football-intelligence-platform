# Football Intelligence Platform

A football analytics portfolio project built around [StatsBomb Open Data](https://github.com/statsbomb/open-data). The first notebook traces a shot back to its match, season and competition. Future work includes a custom expected goals model, scouting, tactical analysis and a dashboard. See [the roadmap](ROADMAP.md).

## Run locally

Tested on Ubuntu with Python 3.12.3 and uv. From the repository , create the environment once and install the pinned dependencies.

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv pip check
```

For later sessions, run `source .venv/bin/activate`. In Vscode with Jupyter support, open [the notebook](notebooks/01_data_understanding.ipynb), select `.venv/bin/python` as the kernel and run all cells. Alternatively, execute a copy from the terminal after activation.

```bash
jupyter-nbconvert --execute --to notebook notebooks/01_data_understanding.ipynb --output /tmp/football-check.ipynb
```

[StatsBombPy](https://github.com/statsbomb/statsbombpy) needs internet access. A NoAuthWarning is expected for public data. Pandas handles tables, ipykernel runs the notebook and nbconvert supports command-line verification. The requirements file pins their dependencies too. Upstream data can change independently of these versions.

## First walkthrough

The men's 2022 FIFA World Cup (competition 43, season 106) returned 64 fixtures. Only the Argentina–France final (match 3869685) and Portugal-Switzerland was loaded at event level. Its 4,407 events included 30 shots through extra time and 8 shootout attempts. Filtering by period preserves penalties taken during play.

- `notebooks/` contains reproducible walkthroughs.
- `data/raw/` is reserved for local source files. The notebook reads into memory.
- `src/` is reserved for code shared across analyses.

## Data attribution

Data provided by StatsBomb. Review the [Open Data terms and media pack](https://github.com/statsbomb/open-data#readme) before sharing work. Credit StatsBomb and include its logo when publishing or sharing analysis. Raw data is excluded from Git.
