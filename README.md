# Module 4: Python Programming

Weeks 5–6 cover variables, calculations, input, loops, and dictionaries.

- `week5_lab.py`: purchase-request calculations and an interactive quantity prompt.
- `week6_lab.py`: pending-expense processing and `data/week6_summary.txt`.
- `tests/`: the Week 5 and Week 6 tests.

## Run

From this repository folder:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 week5_lab.py
python3 week6_lab.py
ruff format . && ruff check . && pytest -v
```

Weeks 7–8 are in [ism3232-module05](https://github.com/m1nhn9/ism3232-module05).

## Import history

Imported from the combined ISM3232 coursework repository. Relevant lab commits
retain their original messages and authors; commit IDs changed during extraction.
Imports and test paths were adjusted for this standalone repository.
The combined repository remains the original archive.
