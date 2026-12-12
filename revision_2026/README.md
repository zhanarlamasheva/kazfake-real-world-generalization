# Revision experiments (2026)

Supplementary material for the article *Generalization of Fake News Detection Models from Synthetic to Real-World Data: The Role of Source Credibility in Kazakh and Russian*. Everything in this folder was produced from the data in `../data/` (the Core corpus and the real-world evaluation set) by one Colab notebook.

## Contents

| Path | What it is |
|---|---|
| `notebook/KazFake_revision_experiments.ipynb` | The notebook that runs all experiments, with the outputs of the run reported in the article (blocks 1–14). |
| `results/predictions.jsonl` | Predictions of every training run: experiment, model, seed, test set (`test`, `test_group`, `authentic`), text id and predicted labels. |
| `results/run_log.jsonl` | One line per training run: best development macro F1 and training time. |
| `results/split_indices.csv` | Random 70/15/15 split of the Core corpus, stratified by language and class (seed 42). |
| `results/group_split_indices.csv` | Split that keeps each REAL item and the FAKE item derived from it (same numeric id) in the same set. |
| `results/config.json`, `results/environment.json` | Hyperparameters, seeds and software/GPU versions. |
| `results/T_*.csv`, `results/results_tables.xlsx` | Result tables used in the article (per-seed scores, hierarchical bootstrap, significance tests, controls, results by language, surface statistics). |
| `results/extra_analyses.json`, `results/review2_analyses.json` | Baselines, REAL–FAKE pair statistics, language-detection check and refutation-wording counts. |
| `figures/figure1.png` … `figure5.png` | Figures of the article. |
| `data_checks/fakes_with_refutation_wording.csv` | The 35 FAKE texts of the real-world set that still contain refutation wording such as “фейк” or “опровергнут”, found by keyword search (may include false matches). |

## Reproducing the results

1. Open `notebook/KazFake_revision_experiments.ipynb` in Google Colab and select a GPU runtime (Tesla T4 was used).
2. Run all cells. The notebook downloads the data from this repository and writes its outputs to `MyDrive/kazfake_revision/`.
3. Training takes about 5.5 hours on a T4 (86 runs). Finished runs are skipped if the notebook is restarted.

## Notes

- The language of Core items is not stored in the data files; the notebook assigns Kazakh to texts with at least three Kazakh-specific letters (ә, ғ, қ, ң, ө, ұ, ү, һ, і).
- Source type and credibility of Core items are derived by rules from the annotated `source_type` field (block 3 of the notebook).
- Each `FAKE_k` item in the Core corpus is derived from `REAL_k`; in 711 of 1,053 pairs it consists of a framing paragraph followed by the full REAL text. Use `group_split_indices.csv` to avoid splitting pairs.
