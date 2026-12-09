# Structural Probes for GPT-2

Probing GPT-2 hidden states for syntactic structure using learned distance probes evaluated with UUAS.

- Paper: [A Structural Probe for Finding Syntax in Word Representations](https://aclanthology.org/N19-1419/) (Hewitt & Manning, NAACL 2019)
- Claim tested: squared distance ‖Bᵀ(hᵢ − hⱼ)‖² between projected word vectors approximates parse-tree distance; the MST over predicted distances recovers the dependency tree.

## Setup

```bash
uv sync
source .venv/bin/activate
```

## Notebooks

- `train.ipynb` — train probe (GPT-2 layer 8, rank 64) on 15 toy sentences, saves `probe_B.pt`
- `visualize.ipynb` — predicted vs. gold distances, parse tree, and UUAS per layer

## Results (toy run)

| Sentence | Layer | UUAS |
|---|---|---|
| The cat sat on the mat | 8 | 0.600 (3 / 5 edges) |

Evaluated on a training sentence; no held-out split yet.
