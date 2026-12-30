# QSAR Three-Target Benchmark

End-to-end ligand-based QSAR regression notebooks predicting **pIC50** across three ChEMBL targets, progressing from a random-split baseline to data-hygiene filtering and scaffold-split validation.

## Notebooks
- **`01_AChE_Baseline.ipynb`** — Acetylcholinesterase baseline (`VarianceThreshold` filtering, 80/20 split, `RandomForestRegressor`, Experimental vs. Predicted plot).
- **`02_Random_Split_and_PAINS.ipynb`** — Random-split evaluation and PAINS substructure filtering workflow.
- **`03_BACE1_Benchmark.ipynb`** — BACE1 (`CHEMBL4822`, 8,271 clean molecules) evaluated on a **Bemis–Murcko scaffold split** comparing Ridge, Random Forest, and XGBoost.
- **`04_EGFR_Stress_Test.ipynb`** — EGFR (`CHEMBL203`) stress test.

## Key Result — BACE1 Scaffold Split (`03_BACE1_Benchmark.ipynb`)
| Model | R² | RMSE | MAE |
|---|---:|---:|---:|
| Ridge Regression | 0.513 | 0.968 | 0.739 |
| Random Forest | 0.603 | 0.874 | *[add MAE]* |
| XGBoost | 0.605 | 0.872 | 0.659 |

- Tree models outperformed Ridge on unseen scaffolds, cutting typical error from **~5.5×** to **~4.6×** in IC50.
- Actual vs. Predicted inspection shows reliable ranking across pIC50 **4.5–8.8**, prediction compression at rare extremes (tree non-extrapolation), and a flat floor near **pIC50 ≈ 4.0** (likely censored inactive measurements).

## Other Target Metrics
- **AChE (`01`) / PAINS (`02`) / EGFR (`04`):** *[add headline scores after final check]*

## Setup
Run `conda env create -f environment.yml` and then `conda activate qsar-benchmark`.

## Notes
- Raw CSV datasets are excluded to keep the repository lightweight; bioactivity data was curated from ChEMBL.
