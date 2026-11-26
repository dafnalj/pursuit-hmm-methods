# Pursuit behaviour: egocentric target-only sticky HMM — methods notebook

`pursuit_ego_target_only_methods.ipynb` reproduces, end to end, the analysis behind the
*egocentric target-only* behavioural-state model (10-state sticky Gaussian HMM, Mice 21, 22, 25):

1. Feature extraction from the raw DeepLabCut / session h5 files (trial detection, 0.2 s windows,
   artifact removal).
2. The intermediate distance + alignment k=10 model (`models/pursuit_k10_distance_alignment.pkl`).
3. Egocentric target features and the final target-only HMM fit (k=10, stickiness 5000, 5 PCs).
4. Parameter sweeps, robustness checks, and every figure and table of the accompanying report
   (Figs 1–12, Table 1).

Every step is explained in markdown cells and commented in the code.

## Running it

Set `H5_PATH` in the configuration cell to the folder holding the session h5 files.
Environment used: Python 3.13, hmmlearn 0.3.3, scikit-learn 1.6.0, numpy 2.2.0, pandas 2.2.3,
scipy 1.14.1, matplotlib 3.9.3. A full run from raw data takes about an hour.
The notebook never overwrites existing result files; it stops with an error instead.

## Figures

`figures/` contains the 12 figures produced by a full from-scratch run of this notebook
(state counts identical to the report).

## Report

`pursuit_ego_target_only_report.pdf` is the written summary (21 Oct 2026) whose figures and tables the
notebook reproduces. One known difference: in Table 1 / Fig 8 the report gives state 8's capture rate as
2%; the exact value is 6/238 = 2.52% (a double-rounding artifact in the report), which the notebook shows as 2.5%.
