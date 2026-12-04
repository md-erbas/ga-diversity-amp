# GA-Diversity for antimicrobial peptide discovery

Code, models and result tables for the paper *Coverage-aware survivor selection for genetic-algorithm discovery of diverse antimicrobial peptide candidates*.

GA-Diversity replaces the survivor-selection step of a genetic algorithm (GA) with a coverage-aware greedy selection. A bonus for sparsely occupied cells of a physicochemical grid is added to the fitness, near-duplicate sequences are removed, and plain fitness is used as a fallback when too few candidates remain. The study compares it with an elitist GA (GA-Elitist), restricted tournament replacement (GA-RTR) and MAP-Elites under a matched budget of 5,100 evaluations per run.

## Repository contents

| Folder | Contents |
| --- | --- |
| `notebooks/` | `GA_Diversity_AMP_analysis.ipynb`: fitness model, search methods, metrics, statistics and screening analysis |
| `data/` | Cleaned, balanced AMP / non-AMP dataset (FASTA), CD-HIT cluster file, train/validation/test split, descriptor matrix, descriptors of the length-20 reference AMPs |
| `models/` | XGBoost classifiers (`xgboost_moderate_v2.json`: primary fitness model on ten descriptors; `xgboost_aac.json`: amino-acid-composition model), feature list and tuning results |
| `results/` | Per-run result tables and statistics (`stage*.csv`), `makale_tablolari_ozet.xlsx` (summary workbook behind the tables of the paper), held-out seeds, screening data |
| `figures/` | Figures 2–6 of the paper (PNG and PDF) |

### Result files and where they are used

| File(s) | Content |
| --- | --- |
| `stage3_*`, `stage4_*` | Pilot runs (seeds 100–109) for choosing λ, and λ comparison over 100 runs |
| `stage5_*` | MAP-Elites (k = 1, k = 5), random search and comparison with GA-Diversity |
| `stage6_*` | Alternative amino-acid-composition fitness model (30 runs) |
| `stage7_*`, `stage8_*` | Retained and evaluated peptide counts, coverage metrics and paired statistics for the main comparison (seeds 100–199) |
| `stage9_*` | Random Forest cross-model check |
| `stage10_*` | Novelty (Hamming and edit distance) |
| `stage11_*`, `stage15_*` | Generation curves (50 generations; 100-generation extension) |
| `stage12_*`, `heldout_seeds_200_299/` | Replication on held-out seeds 200–299 |
| `stage13_*` | Out-of-distribution analysis |
| `stage14_*`, `table6_screening/`, `table6_screening_old_methods/` | Computational screening (AIPAMPDS, ToxinPred 3.0) of 100 peptides per method and its statistics |

## Settings used in the paper

Peptide length 20; population 100; 50 generations; tournament size 3; crossover probability 0.85; per-residue mutation probability 0.05; 5,100 evaluations per run. GA-Diversity: bonus weight λ = 0.2, similarity threshold τ = 0.80. Main seeds 100–199, held-out seeds 200–299, pilot seeds 100–109. Grid: 10×10 over the first two principal components of seven descriptors (net charge, hydrophobic ratio, instability index, Boman index, isoelectric point, aromaticity, aliphatic index).

## Running the notebook

The notebook was run on Google Colab with the project stored on Google Drive and keeps the order in which the analyses were run. Set `BASE_DIR` in Section 2 to the project folder and run it from top to bottom.

Packages: `numpy`, `pandas`, `scipy`, `statsmodels`, `scikit-learn`, `xgboost`, `modlamp`, `edlib`, `matplotlib`, `openpyxl`, `joblib`.

Some sections read outputs of earlier experiments (per-seed population files of GA-Elitist and GA-RTR runs). These large intermediate files are not included in this repository; the per-run result tables in `results/` contain the metrics computed from them.

## Data sources

AMP sequences were collected from APD3, DRAMP and Peptipedia, and non-AMP sequences from UniProt. The raw database files are not redistributed here; please download them from the original sources and respect their terms of use. The cleaned dataset used for model training is provided in `data/`.

Candidate screening used AIPAMPDS (AMP score and hemolysis score, where the hemolysis score is the predicted probability of being non-hemolytic) and ToxinPred 3.0 (hybrid ET+MERCI method, threshold 0.38).

## Citation

[Full citation and DOI of the paper to be added after publication.]

## License

MIT License (see `LICENSE`).
