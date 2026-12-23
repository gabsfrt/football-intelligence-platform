# Project roadmap

| Phase | Scope | Status |
| --- | --- | --- |
| 1 | Project setup | Complete |
| 2 | Data understanding | Complete |
| 3 | Exploratory data analysis | In progress |
| 4 | Feature engineering | Planned |
| 5 | Expected Goals modelling | Planned |
| 6 | Model evaluation and calibration | Planned |
| 7 | Player scouting | Planned |
| 8 | Tactical analysis | Planned |
| 9 | Interactive dashboard | Planned |
| 10 | Testing and deployment | Planned |

## Phase 1 verification

- Created the Python 3.12 environment and checked dependency compatibility.
- Executed [the first notebook](notebooks/01_data_understanding.ipynb) from a fresh kernel against StatsBomb Open Data.
- Inspected the competition catalogue, all 2022 World Cup fixtures and the final's events and shots.

Tournament-wide event inspection and data quality checks remain for Phase 2.

## Phase 2 verification

A fresh kernel checked all 64 fixtures (43/106) and 234,637 events. Event IDs were unique. Of 2,125 events without coordinates, none were shots. All shot origins were within bounds. The local export includes 1,453 shots from periods 1–4 and excludes 41 shootout attempts.

## Phase 3 progress

[Question 2](notebooks/02_eda.ipynb) ran in a fresh kernel. The grid accounts for all 1,176 eligible training shots in 51 matches. Keep the 13 held-out matches separate using the notebook split (seed 2022). The opening goal exercise also ran in a fresh kernel. It includes 45 scoring matches and excludes six scoreless matches from the mean. Other questions remain open.
