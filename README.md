# Predicting HbA1c from Demographic and Body-Measurement Data (NHANES 2017–2018)

**Author:** Anil K Tiwari · **Course:** Data Mining

**Research question:** How accurately can demographic and body-measurement variables predict measured HbA1c among adults in NHANES 2017–2018?

## Contents

| Path | What it is |
|---|---|
| `hba1c_nhanes_analysis.ipynb` | The full analysis, executed, with all outputs visible |
| `data/` | The three CDC NHANES 2017–2018 files used (`DEMO_J.xpt`, `BMX_J.xpt`, `GHB_J.xpt`) |
| `figures/` | Figures written by the notebook (PDF for LaTeX, PNG for slides) |
| `results/` | Tables written by the notebook (CSV), including the data dictionary and inclusion flow |
| `report/` | IEEE-style report: `report.tex`, `references.bib`, `IEEEtran.cls`, `IEEEtran.bst`, `figures/` and the compiled `report.pdf` |
| `presentation/HbA1c_NHANES_presentation.pptx` | 11-slide deck for a 10-minute talk, with speaker notes |
| `requirements.txt` | Python package versions used |

## Re-running the analysis

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace hba1c_nhanes_analysis.ipynb
# or open it interactively:  jupyter notebook hba1c_nhanes_analysis.ipynb
```

Run it from this folder. It reads `data/*.xpt` and rewrites `figures/` and `results/`. It takes about 2 minutes on a 2-core laptop. Every random step uses the seed 42, so a rerun with the same package versions reproduces the numbers in the report and slides.

## Data

The data are public-use files from the CDC National Health and Nutrition Examination Survey (NHANES), 2017–2018 cycle:

- DEMO_J — demographics, sample weights, design variables: <https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm>
- BMX_J — body measures: <https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.htm>
- GHB_J — glycohemoglobin (HbA1c, `LBXGH`): <https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/GHB_J.htm>

Copies of the three `.xpt` files are in `data/`. They were checked against 30 counts from the CDC codebooks, for example 9,254 DEMO_J records and 6,045 valid HbA1c values. If `data/` is empty, the notebook downloads each file from `https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/<NAME>.xpt`. You can also download them manually from the links above ("Data File" link on each page) and place them in `data/`.

**Inclusion criteria:** age ≥ 20 years and a measured HbA1c (9,254 → 5,569 adults → 5,265 examined → 5,018 analytic sample). See `results/sample_flow.csv` and `results/data_dictionary.csv`.

## Method in brief

- 80/20 train/test split (seed 42); the test set is used once at the end.
- Three feature sets: demographics; + height, weight, BMI, waist; + principal components of the four body measurements (k = 1–3 tuned).
- Four models: mean baseline, linear regression, random forest, gradient boosting (scikit-learn's histogram-based implementation).
- Nested cross-validation: outer 5 folds estimate performance; inner 5-fold `GridSearchCV` tunes hyperparameters. All preprocessing (imputation, scaling, one-hot encoding, PCA) is inside the pipeline.
- Metrics: MAE, RMSE (HbA1c percentage points), R²; survey-weighted MAE/RMSE with MEC exam weights; weighted descriptive estimates with Taylor-linearized 95% CIs (strata + PSUs).
- Interpretation: permutation importance on the outer validation folds; errors by age group (20–39, 40–59, 60+).

## Rebuilding the report

```bash
cd report
latexmk -pdf report.tex          # or: pdflatex report && bibtex report && pdflatex report && pdflatex report
```

`IEEEtran.cls` and `IEEEtran.bst` are included, so only a standard TeX Live / MiKTeX installation is needed. The folder also uploads to Overleaf as-is. The figures in `report/figures/` are copies of the notebook's `figures/*.pdf`.

## Key result

The selected model was a random forest on demographics plus three body-measurement principal components. On the test set it reached MAE 0.632 and RMSE 1.146 percentage points (R² = 0.101). The mean baseline reached MAE 0.703 and RMSE 1.212. Body measurements improved every model, but only slightly. Age and waist circumference were the most informative predictors.
