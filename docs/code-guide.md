# Code guide

How the analysis code is organised: the shared package in `src/gaitpdb/`, the scripts in `scripts/` that call it, and the tests in `tests/`. For how to run everything, see the [README](../README.md#reproducing-the-results); for which file each script writes, see the [outputs map](../README.md#where-each-output-comes-from).

## The package: `src/gaitpdb/`

Every script imports this package, so every model sees the same participants, the same cleaned strides, the same splits and the same metrics.

| Module | What it does |
| --- | --- |
| `io.py` | Reads gaitpdb's record files and `demographics.txt`. |
| `cohort.py` | The group's age rule (participants aged 50 or over, [D-006](../DECISIONS.md)); every analysis applies it through this module. |
| `events.py` | Finds heel strikes and toe-offs from each foot's total force and flags which strides to keep. |
| `clean_data.py` | Cleans the strides of both datasets (D-008, D-011, D-012). Turns are found from the walking rhythm in gaitpdb and from the video labels in WearGait-PD. Strides outside the stride limits, missed heel strikes and the first and last stride of each foot are removed, each with its reason, and each participant needs a minimum number of clean strides per foot. |
| `features.py` | Defines the gait features (stride, swing and stance timing, their variability and robust variability, left-right asymmetry) and computes them from one recording (the midterm) or from one participant's clean strides (the final analyses). [`results/feature_dictionary.md`](../results/feature_dictionary.md) explains every column. |
| `evaluation.py` | Fixes the model inputs, the participant-grouped and leave-one-study-out splits, the metrics and their intervals for all three models, and saves each model's results in the form the comparison reads. |
| `forest.py` | The random forest; its depth and features per split are tuned by out-of-bag log-loss. |
| `svm.py` | The support vector machine; its kernel (linear or RBF), C and gamma are chosen by the log-loss of Platt-scaled inner cross-validation distances, and its probabilities come from Platt scaling. |
| `crosscohort.py` | The evaluations across the two datasets (D-007): both combined in participant-grouped cross-validation; models trained on gaitpdb and tested once on WearGait-PD; the dataset-of-origin check; sensitivity at 90% specificity and the predictive values at a chosen prevalence; and the stride-matched resampling that checks the effect of stride count (D-011). |
| `weargait.py` | Reads WearGait-PD's two participant sheets (age, sex, site, weight, assistive device). |
| `walkway.py` | Matches the insole contacts found at a force threshold to the WearGait-PD walkway's own foot contacts: the check behind the choice of contact threshold (D-012). |

## The scripts: `scripts/`

Each script makes one output or one closely related set, and prints where it wrote them. `scripts/run_all.py` runs the pipeline scripts in the order below.

| Stage | Scripts |
| --- | --- |
| Data check | `verify_data.py` (every gaitpdb file against PhysioNet's checksums) |
| Description and quality checks | `make_table1.py`, `make_figure1.py`, `check_event_detection.py`, `check_data_quality.py`, `check_dual_task.py` |
| Cleaning and features | `make_clean_strides.py`, `make_features.py`, `check_features.py`, `make_figure2.py` |
| Models within gaitpdb | `run_logreg.py` (the logistic regression is defined here), `run_random_forest.py`, `run_svm.py`, `run_baselines.py`, `compare_models.py` |
| Across the two datasets | `run_cross_cohort.py`, `check_weargait_signal.py` (post hoc), `make_figure5.py` |
| WearGait-PD checks and tables | `check_weargait_participants.py`, `check_weargait_threshold.py`, `make_cohort_table.py`, `make_table_crosscohort.py` |
| Running everything | `run_all.py`; `run_all_in_parts.py` and `run_cross_cohort_cached.py` for machines where one command cannot run for three to four hours ([reproducibility record](reproducibility.md)) |
| Paper tooling | `assemble_paper.py`, `renumber_citations.py`, `renumber_docx_citations.py`, `check_submission.py` ([building the paper](paper.md)) |
| Exploration (not part of the pipeline) | `explore_stride_counts.py`, `explore_stride_rules.py`, `explore_turn_timing.py`, `explore_weargait_missing.py`, `explore_weargait_tasks.py`: how the cleaning rules were chosen (T-017), written up in [`report/T-017_stride_rule_exploration.md`](../report/T-017_stride_rule_exploration.md) |

The scripts that read the raw recordings accept `--data <folder>` if the data live somewhere other than `data/raw/`.

## The tests: `tests/`

150 unit tests, mostly on synthetic signals, so they need no dataset: `python -m pytest`. [`tests/README.md`](../tests/README.md) says what each file covers. GitHub Actions runs them, with ruff's lint and format checks, on every pull request and every push to `main`.

## Code style

Python 3.11 or newer, formatted and linted with [ruff](https://docs.astral.sh/ruff/) (settings in `pyproject.toml`, version pinned in `requirements-dev.txt`). A pre-commit hook in `.githooks/` runs the same checks locally; [CONTRIBUTING.md](../CONTRIBUTING.md) explains how the team works in the repository.
