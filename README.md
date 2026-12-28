# Schizophrenia EEG classification

Analysis code for the preprint **Research Square rs-10541633**.

Everything is in one notebook, `schizophrenia_eeg_analysis.ipynb`. Run its
cells in order; each one defines functions and constants and computes nothing
by itself. The final cell shows how to run the whole study with a single call.

## Install

```bash
pip install -r requirements.txt
```

Only `numpy`, `scipy`, `pandas`, `scikit-learn`, `matplotlib` and `joblib` are
required. The optional packages each enable one capability and the notebook
reports which are missing at startup:

| Package | Enables | Without it |
|---|---|---|
| `numba` | JIT for the entropy measures | same results, roughly 50x slower |
| `h5py` | MATLAB v7.3 `.mat` recordings | v7 and CSV still load |
| `PyWavelets` | wavelet features, wavelet-packet sub-bands | those features are skipped |
| `xgboost`, `lightgbm` | two of the classifiers | the other 17 still run |
| `shap` | SHAP attribution | permutation importance is used instead |

## Data

Point the notebook at your recordings and an output folder:

```bash
export SZ_EEG_DATA_ROOT=/path/to/recordings
export SZ_EEG_OUT_DIR=/path/to/output
```

or edit the two matching lines in Cell 2.

One file per recording, `.csv` or `.mat`, 19 channels at 128 Hz. The file name
carries the subject and the condition, for example `sz1_ec.csv`, `n3_eo.mat`.
Cell 4 builds the manifest and reports what it found; check that report before
going further.

## Run

```python
out = run_full_pipeline()
print(out["best_config"])
```

Resumable: windows and feature shards are cached, and the cross-validation
writes a checkpoint after every outer fold.

```python
out = run_full_pipeline(stop_after="features")      # extract features only
out = run_full_pipeline(scheme="loso")              # leave-one-subject-out
```

Then figures, report and inference:

```python
best = out["best_config"]
figs = make_all_figures(out["state"], best["classifier"], k=best["K"],
                        consensus=out["feature_consensus"])
write_report(out["state"], best["classifier"], k=best["K"], figures=figs,
             consensus=out["feature_consensus"])
result = predict_recording("new_recording.csv", out["final_model"])
```

### Run time

A forward selection over 1,748 features with 10-fold, 3-repeat subject-wise
cross-validation is a job of several hours. Extract the features once
(`stop_after="features"`), then start with a narrow `k_list` and a few
classifiers before running the full grid.

## What it computes

92 features per channel, 1,748 per window across 19 channels:

| Family | Count | Contents |
|---|---|---|
| Time | 12 | mean, median, variance, skewness, kurtosis, zero crossings, ... |
| Frequency | 55 | band powers and ratios, spectral entropy, edge and peak frequencies |
| Entropy | 8 | approximate, sample, fuzzy, distribution, permutation, SVD, Shannon, Renyi |
| Sample-entropy profile | 9 | sample entropy over a grid of tolerance values |
| Complexity | 8 | Lempel-Ziv, Hjorth mobility and complexity, Fisher information, fractal dimensions |

Cell 13 holds the inventory and asserts on every window that the count and the
names match it, so a feature that silently disappears stops the run instead of
shifting every column after it.

## How the evaluation works

**The data are split by person.** Feature selection, imputation and scaling are
fitted on the training subjects only, inside each fold. The held-out subject's
windows are reduced to one decision by majority vote. Every accuracy reported
is therefore the proportion of *people* classified correctly by a model that
had never seen them.

A window-level accuracy would be far higher and would mean nothing: one person
contributes dozens of windows, so a model that memorises a person scores well
without having learnt anything that transfers.

The same rule governs feature attribution (Cell 23): each fold is rebuilt, the
classifier is refitted on that fold's training subjects with that fold's
selected features, and only the held-out windows are explained.

Cell 20 refits one configuration on every subject so that new recordings can be
classified. That model's training accuracy is not an estimate of anything and
the notebook says so where it is produced: the number to report is the
cross-validated one from Cell 18.

## Repository layout

```
schizophrenia_eeg_analysis.ipynb   the whole analysis
requirements.txt
README.md
```

Running the notebook creates, under `SZ_EEG_OUT_DIR`:

```
segments/     windowed recordings (.npz) and the window manifest
features/     per-recording feature shards and the combined table
results/       tables, checkpoints, models, metadata, report.html
figures/       the figures
```

## Authors

The code in this repository was written by Amirhesam Ghasri,
Fatemeh Farokhshad and Sara Bagherzadeh, who hold its copyright.

It accompanies a study by Mohammadreza Norouzi, Fatemeh Farokhshad,
Amirhesam Ghasri, Sara Bagherzadeh, Pouya Tolou Kouroshi and Ahmad Shalbaf;
the full reference is below.

## Citing

If you use this code, please cite the preprint:

> Norouzi M, Farokhshad F, Ghasri A, Bagherzadeh S, Tolou Kouroshi P, Shalbaf A.
> *An explainable hierarchical machine learning framework for schizophrenia
> biomarker detection based on electroencephalogram signals.*
> Research Square, 1 September 2026.
> https://doi.org/10.21203/rs.3.rs-10541633/v1

```bibtex
@article{norouzi2026explainable,
  title   = {An explainable hierarchical machine learning framework for
             schizophrenia biomarker detection based on electroencephalogram
             signals},
  author  = {Norouzi, Mohammadreza and Farokhshad, Fatemeh and
             Ghasri, Amirhesam and Bagherzadeh, Sara and
             Tolou Kouroshi, Pouya and Shalbaf, Ahmad},
  journal = {Research Square},
  year    = {2026},
  doi     = {10.21203/rs.3.rs-10541633/v1}
}
```

This repository accompanies the preprint. The DOI above is permanent and will
keep resolving to the preprint; when the peer-reviewed version appears it will
receive a DOI of its own and this section will be updated to point to it.

## Licence

MIT - see [LICENSE](LICENSE).
