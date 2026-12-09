# Interpretability Research

Mini research lab for reproducing and testing interpretability and mechanistic interpretability (MI) papers on small models.

Each study is a self-contained folder with its own `pyproject.toml`, notebooks, and README.

## Studies

| Study | Paper | Model | Question | Status |
|---|---|---|---|---|
| [structural-probe](structural-probe/) | [Hewitt & Manning, 2019](https://aclanthology.org/N19-1419/) | GPT-2 | Does a linear map of hidden states recover the dependency tree (UUAS)? | 🟡 toy run |

Status: 🔲 planned · 🟡 in progress · ✅ reproduced

## Add a study

1. Create `<study-name>/` (kebab-case) with `README.md`, notebooks, and `pyproject.toml`.
2. Record the paper, the claim being tested, and measured results in the study README.
3. Add a row to the table above.

## Run a study

```bash
cd <study-name>
uv sync
source .venv/bin/activate
jupyter lab
```
