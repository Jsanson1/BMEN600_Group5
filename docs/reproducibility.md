# Reproducibility record

How to rerun the analysis, and what each rerun so far has reproduced. Every number, table and figure in the paper is written by a script in `scripts/`; the [README](../README.md#where-each-output-comes-from) maps each output to its script.

## Running everything

```bash
python scripts/run_all.py            # every step in order, then the 20 N sensitivity analysis
python scripts/run_all.py --data <folder>   # if the gaitpdb files are not in data/raw/gaitpdb/
```

- `run_all.py` runs each script as a separate process, in the order of the README's outputs map, and stops at the first failure. It then repeats the cleaning, the features, the logistic regression within gaitpdb, the feature checks and the cross-cohort test at a fixed 20 N contact threshold ([D-012](../DECISIONS.md)), into `results/fixed_20N/` and `figures/fixed_20N/`.
- The whole plan takes three to four hours on a two-core machine (about 3.4 hours of computing for the rerun of 13 November), most of it the support vector machine and the cross-dataset analyses.
- Without WearGait-PD's files, which need a free Synapse account ([data/raw/README.md](../data/raw/README.md)), it runs only the steps that need gaitpdb, says which it skipped, and leaves every output that needs WearGait-PD as committed.
- Two kinds of committed output are not rewritten by `run_all.py`: those of the exploration scripts behind the cleaning rules (`scripts/explore_*.py`, each run on its own, which write `results/explore_*` and `figures/explore_stride_rules/`), and `results/weargait_files_downloaded.csv`, written when WearGait-PD was downloaded.

## Running in parts

Where one command cannot run for that long (the cloud session that made the final outputs stops a command after two hours), `python scripts/run_all_in_parts.py <state folder> <minutes>` runs the same steps, built the same way, and stops before a step that might not finish in the time given (exit code 75). Run it again and it carries on from the first unfinished step. Its cross-dataset step goes through `scripts/run_cross_cohort_cached.py`, which keeps each model's results between commands; every random draw there starts from a seed fixed inside each call, so the outputs equal those of one uninterrupted run.

## Unit tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest        # 150 tests on synthetic signals, about 30 seconds, no dataset needed
```

## Reruns and what they reproduced

| Date (2026) | Commit | Machine | Result |
| --- | --- | --- | --- |
| 2 November | `085c0cf` | Linux, gaitpdb only | Changed no committed file. |
| 6 November | `aff8778` | Linux, two cores, 91 minutes, clean checkout | Reproduced every output it wrote byte for byte, except one line in each of the two `features_summary.txt` files, which names the commit the clean strides were made at. |
| 8 November | `87b45f5` | Windows 11, 24 cores, 45 minutes (Yassien; Python 3.13, NumPy 2.5.4, pandas 3.1.1) | Reproduced every reported number. The files differed in line endings, in the last digits of floating-point values in 21 CSV files (by at most 1e-13), and in the PNG files' bytes but not their pixels ([members/yassien/log.md](../members/yassien/log.md), 8 November). |
| 13 November | `79228fa` | Linux, two cores, about 3.4 hours, clean checkout | The first full rerun with the support vector machine; the committed outputs come from it, with Figure 5 then redrawn after its legend change in `e30209a`. A second machine reproduced the support vector machine's results within gaitpdb the same day. |
| 16 November | `02e69c9` | Linux, clean checkout | The final rerun of every step, after #22 was merged; the paper's submitted version keeps this analysis code and adds only the paper's tooling. It rewrote 83 of the 106 committed outputs, every one byte for byte, the support vector machine's included, apart from the line in each `features_summary.txt` that names the commit. The other 23 are the outputs `run_all.py` leaves alone (above). |

The reruns of 13 and 16 November ran in parts, because a command in the cloud session stops after two hours, using the scratch versions of `scripts/run_all_in_parts.py` and `scripts/run_cross_cohort_cached.py`. Run on the same kept results, the committed `run_cross_cohort_cached.py` rewrote the cross-dataset outputs identically.

## Environment

- The committed outputs were made on Linux with Python 3.13, NumPy 2.5.3, pandas 3.0.5, SciPy 1.18.1, scikit-learn 1.9.1 and Matplotlib 3.11.2. `requirements.txt` gives the ranges the code supports (Python 3.11 or newer).
- The support vector machine's outputs have been made on this one setup, and reproduced within gaitpdb on a second machine.
- Other operating systems and library versions have not been checked.
