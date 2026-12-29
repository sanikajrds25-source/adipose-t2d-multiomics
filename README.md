# adipose-t2d-multiomics
Cross-cohort multi-omics analysis of adipose tissue in type 2 diabetes: candidate-gene replication, rotating-cohort DEG discovery, and leave-one-cohort-out machine learning (GEO data).
adipose-t2d-multiomics/
# Multi-omics adipose cohort: T2D signature

Cross-cohort analysis of adipose tissue gene expression in type 2 diabetes (T2D)
using public GEO data. The notebook tests a hypothesis-driven candidate axis
(Route A), discovers differentially expressed genes (DEGs) across independent
cohorts with a rotating hold-out design (Route B), and evaluates predictive
models with leave-one-cohort-out (LOCO) validation.

## Data (all from GEO)
| Role | Accession | Notes |
|---|---|---|
| Discovery (mRNA, 2 vs 2 pooled) | GSE161989 | direction/candidate genes only |
| Discovery (small RNA, 2 vs 2 pooled) | GSE162133 | descriptive only |
| Independent cohort | GSE166047 | NW vs OBT2D women (n=10) |
| Independent cohort | GSE104674 | 12 subjects, counts summed per subject |
| Independent cohort | GSE133099 | lean vs T2D, isolated adipocytes (n=12) |

Place the downloaded files in `data/source/` (see the "How to run" cell in the notebook).

## Methods in brief
- TMM normalisation, label-free expression filter, per-cohort gene centring
- Per-cohort DE with DESeq2 (pydeseq2); moderated t as sensitivity analysis
- Route A: Hedges' g per cohort + random-effects meta-analysis (Holm, HKSJ)
- Route B: DEGs chosen in two cohorts, tested in the held-out third; final list from 3-cohort meta-analysis
- Models: elastic-net logistic regression (primary), Random Forest, gradient boosting, linear SVM; LOCO validation; within-cohort permutation test
- Enrichr/GSEA pathway analysis; SHAP stability

## Key results
- 841 final Route B DEGs (459 up, 382 down); 150 reproduced in at least 2 held-out rotations
- Primary model (elastic net) mean LOCO AUC = 0.946, permutation p = 0.005 (200 permutations, so this is the smallest attainable p)
- Of the Route A axis genes, only ZMAT3 survives Holm correction in the meta-analysis

## Limitations
Each independent cohort has only 10-12 samples, so AUCs have wide confidence
intervals. Age and BMI are partly confounded with T2D in some cohorts, SHAP
rankings are unstable across folds, and GSE133099 labels come from sample
titles. See the "Deviations" section of the notebook.

## How to run
Python 3.13 with internet access (Colab works). Run all cells top to bottom;
the permutation test is the slowest step (`N_PERM_EACH`, `RUN_PERM`).
Results are written to `outputs/`. Seed is fixed (42).

## Reproducibility
`outputs/run_manifest.json` and `outputs/requirements_frozen.txt` record package versions and the config hash.

## Citation / data credit
Please cite the original GEO datasets and their publications.
