# oud-emulator
#### Repository structure

```text
.
├─ DATA/
│  ├─ all_models_prediction_fod.csv
│  ├─ all_models_prediction.csv
│  ├─ DataCleaningFOD.R
│  ├─ fods-semesters-stratified.csv
│  ├─ group_id_mapping.csv
│  ├─ long_data_fod.csv
│  ├─ long_data_od.csv
│  ├─ long_data1.csv
│  ├─ smerf_data2_fod.csv
│  ├─ smerf_data2.csv
│  ├─ smerf_data3_fod.csv
│  ├─ smerf_data3.csv
│  ├─ smerf_data4_fod.csv
│  └─ smerf_data4.csv
│
├─ FOD_MODELS/
│  ├─ FOD_GEE/
│  │  ├─ final_results_GEE_fod.csv
│  │  ├─ GEE_fod.R
│  │  └─ GEE1.3_fod.rds
│  ├─ FOD_GLMM/
│  │  ├─ final_results_GLMM_fod.csv
│  │  ├─ GLMM_fod.R
│  │  └─ GLMM2.1_fod.rds
│  ├─ FOD_LSTM/
│  │  ├─ FOD_HP_2.keras
│  │  ├─ Step1_Hyperband_search.ipynb
│  │  └─ Step2_LSTM_prediction.ipynb
│  ├─ FOD_MERF/
│  │  ├─ final_results_MERF_fod.csv
│  │  ├─ MERF_fod.R
│  │  └─ MERF6.1_fod.rds
│  └─ FOD_VISUALIZATION/
│     ├─ box_plots_fod.png
│     ├─ combined_prediction_plot_fod.png
│     ├─ Step3_Plot_Distribution.ipynb
│     └─ Visualization_fod.R
│
├─ FOD_RESULTS/
│  ├─ box_plot_fod.png
│  ├─ combined_prediction_plot_fod.png
│  ├─ final_results_GEE_fod.csv
│  ├─ final_results_GLMM_fod.csv
│  ├─ final_results_MERF_fod.csv
│  └─ LSTM_overall_report_fod.pdf
│ 
├─ Appendix_Cohort_Size/
│  ├─ Appendix_1_Hyperband_search.ipynb
│  ├─ Appendix_2_LSTM_prediction.ipynb
│  ├─ Appendix_3_Plots_Distribution.ipynb
│  ├─ Appendix_box_plots_cohortsize.png
│  ├─ Appendix_combined_prediction_plot.png
│  ├─ Appendix_final_results_GEE.csv
│  ├─ Appendix_final_results_GLMM.csv
│  ├─ Appendix_final_results_MERF.csv
│  ├─ Appendix_GEE.R
│  ├─ Appendix_GLMM.R
│  ├─ Appendix_MERF.R
│  ├─ Appendix_Visualization.R
│  ├─ GLMM2.1.rds
│  └─ HP_LSTM_3.keras
│
└─ ReadMe/
   └─ ReadMe.md
```

#### Naming convention

- Files without the `_fod` suffix = cohort size datasets.
- Files with the `_fod` suffix = Fatal Overdose (FOD) count datasets.

#### Time grid and cohorts

- Semester grid (analysis): `time_step / timestep ∈ {1, 27, 53, 79, 105, 131, 157}` (derived from RESPOND checkpoints `{26, 52, 78, 104, 130, 156}` weeks using a one-week shift; 26 weeks correspond to one semester, so 26 weeks maps to the first semester checkpoint, 52 weeks to the second, etc.; step `1` has FOD targets = 0 by construction).
- Cohort factors: `treatment × agegrp × sex × oud` (1,296 combinations)
- The script also normalizes display order for:

  - `time_step`/`timestep` → `1 | 27 | 53 | 79 | 105 | 131 | 157`
  - `data_split` → `small | small_medium | medium | medium_large | large` (or `small | medium | large`)
  - `agegrp` → ascending (numeric codes or intervals like `10-14 | … | 95-99`)

------

#### What’s in `DATA/`

- `fods-semesters-stratified.csv` — RESPOND simulation output (wide). Each cohort code is a column (`rXXYYYY`).
- `long_data1.csv` — cohort size (long table), decoded factors, and cohort-level population counts..
- `long_data_od.csv` — FOD counts (long table), decoded factors and fatal overdose counts, aligned to the analysis grid (t→t+1).
- `long_data_fod.csv` — modeling table for FOD: features + `fodcount` + `fodrates`.
- `group_id_mapping.csv` — lookup table mapping each group_id to its decoded cohort attributes (sex, age group, OUD status, treatment), with a human-readable label for plotting and faceting.
- `smerf_data{2,3,4}.csv` — MERF-ready variants for cohort size (different X/Z designs; `data4` uses GLMM-derived slope in `z2`).
- `smerf_data{2,3,4}_fod.csv` — MERF-ready variants for FOD (analogous to the cohort-size variants).
- `all_models_prediction.csv` — consolidated cohort-size predictions (GEE/GLMM/MERF/LSTM). Negative predictions are clamped to 0.
- `all_models_prediction_fod.csv` — consolidated FOD counts predictions (GEE/GLMM/MERF/LSTM). Negative predictions are clamped to 0.
- `DataCleaningFOD.R` — wide→long; create `fodcount` via t→t+1 shift; left-join cohort factors; fill structural zeros for non-active OUD statuses; compute `fodrates`.

> Structural zeros: for `oud ∈ {Nonactive_Noninjection, Nonactive_Injection}`, FOD counts are structurally zero; missing targets after the join are set to `0`.

------

#### Modeling code (`FOR_MODELS/`)

- **FOD_GEE**: GEE fits (`GEE_fod.R`) + selected model object (`GEE1.3_fod.rds`), results in `final_results_GEE_fod.csv`.
- **FOD_GLMM**: GLMM fits (`GLMM_fod.R`) + selected model object (`GLMM2.1_fod.rds`), results in `final_results_GLMM_fod.csv`.
- **FOD_LSTM**: LSTM hyperband search (`Step1_Hyperband_search.ipynb`) and model fits (`Step2_LSTM_prediction.ipynb`) + best model objected (`FOD_HP_2.keras`).
- **FOD_MERF**: MERF fits (`MERF_fod.R`) + selected model object (`MERF6.1_fod.rds`), results in `final_results_MERF_fod.csv`.
- **FOD_VISUALIZATION**: visualization scripts and notebooks (`Visualization_fod.R`, `Step3_Plot_Distribution.ipynb`) + distribution and box plots (`box_plots_fod.png`) + combined prediction figure (`combined_prediction_plot_fod.png`).

------

#### Results (`FOD_RESULTS/`)

- Summary tables of model performance: `final_results_*_fod.csv`, `LSTM_overall_report_fod.pdf`
- Figures: `box_plot_fod.png`, `combined_prediction_plot_fod.png`

------

#### Reproducibility notes

- Clamping: negative model predictions are set to `0` in the exported prediction files.
- FOD target: `fodcount` (constructed by shifting RESPOND outputs one week ahead and aligning to the analysis grid).
- Units: all `fodcount` represent numbers of people (expected values may be fractional). `fodrates` is a ratio in `[0,1]`.
- Random seeds: R scripts use `set.seed(9072)` where applicable; LSTM code uses `set.seed(42)`.

------

#### How to run

1. **Data preparation**

```R
# From R
source("DATA/DataCleaningFOD.R")
# Produces: long_data_od.csv, long_data_fod.csv (+ supporting tables)
```

2. **Fit models / reproduce tables & figures**

```R
# Run each R model script
source("FOR_MODELS/FOD_GEE/GEE_fod.R")
source("FOR_MODELS/FOD_GLMM/GLMM_fod.R")
source("FOR_MODELS/FOD_MERF/MERF_fod.R")
source("FOR_MODELS/FOD_VISUALIZATION/Visualization_fod.R")
```

```python
# Run LSTM notebooks (Python/Jupyter)
jupyter notebook Step1_Hyperband_search.ipynb
jupyter notebook Step2_LSTM_prediction.ipynb
jupyter notebook Step3_Plot_Distribution.ipynb
```

------

#### Software

- R (≥ 4.2 recommended)
- Key packages: `tidyverse`, `lme4`, `geepack`, `LongituRF`, `patchwork`, `readr`, `ggplot2`
- Install:

```R
install.packages(c("tidyverse","lme4","geepack","patchwork","readr","ggplot2"))
# If LongituRF is not available on CRAN
if (!requireNamespace("LongituRF", quietly = TRUE)) {
  install.packages("remotes")
  remotes::install_github("mbohmert/LongituRF")
}
```

- Python (≥ 3.9.15 recommended)
- Key packages: `numpy`, `pandas`, `sklearn.preprocessing`, `tensorflow.keras`, ` keras_tuner.tuners`
- Install:

```python
import numpy as np
import pandas as pd
import time
import tensorflow as tf
from sklearn.preprocessing import MinMaxScaler
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense
from keras_tuner.tuners import Hyperband
from tensorflow.keras import backend as K
```

