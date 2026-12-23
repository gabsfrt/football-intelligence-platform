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

Run notebook 01 from the notebooks directory to inspect Portugal vs Switzerland and audit all 64 fixtures of the men's 2022 World Cup (competition 43, season 106). It writes shot origins from periods 1–4 to the ignored local file `data/wc2022_shot_origins.csv`. It also saves own goal event indices in `data/wc2022_own_goals.csv`. Run notebook 02 next to explore opening goals and shot locations on training fixtures only.

- `notebooks/` contains reproducible walkthroughs.
- `data/raw/` is reserved for local source files. The notebook reads into memory.
- `src/` is reserved for code shared across analyses.

## Data attribution

Data provided by StatsBomb. Review the [Open Data terms and media pack](https://github.com/statsbomb/open-data#readme) before sharing work. Credit StatsBomb and include its logo when publishing or sharing analysis. Raw data is excluded from Git.
