# Entropy-Augmented Transformer IDPS for SDN

An intrusion detection and prevention system (IDPS) for Software-Defined Networks. It pairs a lightweight
Shannon-entropy pre-filter with a Transformer classifier, and adds a Merkle-tree IP reputation system,
smart-contract blacklist sharing across autonomous systems (ASes), and federated learning.

The whole pipeline is in **[`sdn_idps_pipeline.ipynb`](sdn_idps_pipeline.ipynb)**.

## Pipeline

| # | Stage | What it does |
|---|-------|--------------|
| 1 | Preprocessing | Merges the 3 InSDN CSVs, normalises 8 class labels, selects 6 flow features, two-stage SMOTE + class weights |
| 2 | Entropy pre-filter | Windowed Shannon entropy of byte rate, packet size and flow duration; σ-threshold sweep (best σ = 2.0) |
| 3 | Merkle reputation | Tamper-evident IP blacklist with Merkle-proof verification |
| 4 | Transformer (6 feat) | Transformer encoder + Conv1D head, 8-class |
| 5 | Transformer (9 feat) | Same model with 3 entropy features added |
| 6 | Integrated IDPS | Blacklist check → entropy pre-check → Transformer → confidence gate → simulated SDN rules |
| 7 | Results | Comparison with prior work and per-class F1 |
| 8 | Smart contract | Cross-AS blacklist sharing with 2-of-3 endorsement and a confidence gate |
| 9 | Federated learning | FedAvg across 3 AS nodes, sharing weights only |
| A | Appendix | Dynamic (EWMA) entropy threshold experiment |

## Results (from the original run)

| Method | Classes | Accuracy |
|---|---|---|
| RNN (48 features)¹ | 2 | 91.11% |
| LSTM (48 features)¹ | 2 | 92.57% |
| CNN-LSTM (48 features)¹ | 2 | 96.82% |
| Transformer, 6 features | 8 | 98.69% |
| **Transformer + entropy, 9 features** | **8** | **99.94%** |

¹ Values reported in prior work.

* Entropy pre-filter at σ = 2.0: 95.20% window accuracy, 2.56% false-positive rate, 4.80% of windows sent to the Transformer
* Federated learning: after 5 FedAvg rounds, every AS node reaches 99.61% accuracy

## Repository layout

```
.
├── sdn_idps_pipeline.ipynb      # cleaned, ordered notebook (main entry point)
├── data/                        # InSDN dataset CSVs
│   ├── Normal_data.csv
│   ├── OVS.csv
│   └── metasploitable-2.csv
├── archive/
│   └── Untitled1_original.ipynb # original notebook, kept for reference
├── requirements.txt
└── outputs/                     # created at runtime: figures, .h5 models, .pkl artifacts (git-ignored)
```

## Running

```bash
git clone <this-repo-url>
cd sdn-entropy-transformer-idps
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook sdn_idps_pipeline.ipynb
```

Run the cells top to bottom; later sections depend on variables defined earlier. Training both
Transformers takes a while on CPU, so a GPU (or Google Colab) is recommended.

**On Google Colab:** upload the repo (or `!git clone` it), `%cd` into it, run
`!pip install -r requirements.txt`, and the relative `data/` paths will work as-is.

## Dataset

[InSDN](https://aseados.ucd.ie/datasets/SDN/): M. S. Elsayed, N.-A. Le-Khac and A. D. Jurcut,
"InSDN: A Novel SDN Intrusion Dataset," *IEEE Access*, vol. 8, 2020.
