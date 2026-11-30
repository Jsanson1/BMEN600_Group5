# Cross-Cohort Generalization for Parkinson's Gait

[![checks](https://github.com/Jsanson1/Parkinsons-Gait-Cross-Cohort_ML_Models/actions/workflows/checks.yml/badge.svg)](https://github.com/Jsanson1/Parkinsons-Gait-Cross-Cohort_ML_Models/actions/workflows/checks.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Do gait features that detect Parkinson's disease (PD) in one dataset still work on people from another? This repository holds the code, results and figures of a study that trains three classifiers (logistic regression, a support vector machine and a random forest) on five timing features computed from foot force alone, then tests them on unseen participants, on held-out sub-studies and, once, on an independent cohort.

**Paper:** A. Klygina, J. Sanson and Y. Tawfik, *Cross-Cohort Generalization for Parkinson's Gait*, University of Calgary, 2026 ([PDF](report/final/paper.pdf)). It describes commit [`735cc85`](https://github.com/Jsanson1/Parkinsons-Gait-Cross-Cohort_ML_Models/tree/735cc8557a895309673a5c195371ed80d1317035) of this repository ([submitted version](#submitted-version)).

**Main findings**

- **Within one cohort, the features separate the groups moderately.** On PhysioNet's gaitpdb, the models reach an AUC of 0.75 to 0.79 on unseen participants and 0.70 to 0.73 on a held-out sub-study. Swing-time asymmetry alone reaches 0.73, and no model is significantly better ([`results/model_comparison.txt`](results/model_comparison.txt)).
- **Across cohorts, the models do not transfer.** Trained on gaitpdb and tested once on WearGait-PD, they reach 0.53 to 0.57, and every 95% interval includes 0.5, the level of chance ([`results/crosscohort_summary.txt`](results/crosscohort_summary.txt)).
- **The two datasets differ in the features themselves.** From the five features alone, a model tells the datasets apart with an AUC of 0.94. Walking protocol, insoles, population and recruitment site all change at once, so two datasets cannot show which difference matters most ([`results/feature_checks.txt`](results/feature_checks.txt), [`results/crosscohort_summary.txt`](results/crosscohort_summary.txt)).

![AUC with 95% interval of each model, from unseen participants to an unseen cohort](figures/figure5_generalisation.png)

*Figure 5 (the paper's Fig. 2): how well each model separates PD from controls as the test moves further from the data it was fitted on. Made by `scripts/make_figure5.py`; every value drawn is in `results/figure5_values.csv`.*

**Contents:** [Research question](#research-question) · [Background](#background) · [Data](#data) · [Quick start](#quick-start) · [Repository map](#repository-map) · [Where each output comes from](#where-each-output-comes-from) · [Reproducing the results](#reproducing-the-results) · [Submitted version](#submitted-version) · [Design decisions](#design-decisions) · [Team, contributions and AI use](#team-contributions-and-ai-use) · [Citation and licence](#citation-and-licence) · [References](#references)

## Research question

Can a small set of interpretable gait timing features, computed from foot-force recordings alone and without clinical scores, separate people with Parkinson's disease (PD) from controls aged 50 and over when the classifier is tested on participants, recording protocols and cohorts it has never seen, and which features carry that separation?

The question and the plan to answer it come from the group's Midterm Research Plan (16 October 2026). The code and results that plan reported are at commit [`50a86e9`](https://github.com/Jsanson1/Parkinsons-Gait-Cross-Cohort_ML_Models/tree/50a86e91b76335a20e14ba26ddeeb757b44c8a1c), and its sections are kept in [`report/midterm/`](report/midterm/).

## Background

PD affects at least 1% of people over 60 and is the fastest-growing neurodegenerative disorder worldwide [1]. It is diagnosed on clinical grounds, and that diagnosis is wrong in roughly one case in five, with no improvement over 25 years and the poorest accuracy in early disease [2]. Gait is among the most common and disabling symptoms, it is rarely measured in routine care, and the gait changes of PD (shorter strides, higher stride-to-stride variability, left-right asymmetry) are well described at the group level [3], [4]. What is not settled is whether those changes separate an individual with PD from healthy ageing when a model is evaluated the way a screening tool would be used: on new people and new recording conditions. Published classifiers on gaitpdb report accuracies above 95%, but many evaluate on recordings rather than participants, so the same person appears in training and test [5], [6]. This project measures how much of that performance survives a participant-level, cross-protocol and cross-cohort evaluation, with three classical models on the same features.

## Data

| Dataset | Role in this study | Participants analysed | Access | Licence |
| --- | --- | --- | --- | --- |
| **gaitpdb**: PhysioNet "Gait in Parkinson's Disease" v1.0.0 [7], [8] | Development and training | 155 aged 50 or over (87 PD, 68 controls) | Open, no account: <https://physionet.org/content/gaitpdb/1.0.0/> (DOI 10.13026/C24H3N) | ODC-By 1.0 |
| **WearGait-PD** [9] | Independent test cohort | 169 aged 50 or over (94 PD, 75 controls) | [Synapse (syn52540892)](https://www.synapse.org/Synapse:syn52540892/wiki/623751): free account and acceptance of the data-use terms | CC BY 4.0 |

- **gaitpdb:** three sub-studies (Ga, Ju, Si); 8 force sensors under each foot at 100 Hz; about 2 minutes of self-paced walking per recording. Of the 162 participants aged 50 or over with a recording (91 PD, 71 controls; [D-006](DECISIONS.md)), one has no recorded walking speed, which locating the turns needs (D-008), and six have fewer than 40 clean strides on a foot in their usual walk (D-011).
- **WearGait-PD:** recorded by a different group with pressure insoles and an instrumented walkway; the analyses use the total insole force of three self-paced walking tasks (Version 1), pooled with the turns removed. Of the 181 participants aged 50 or over, 11 have no insole data and one has fewer than 10 clean strides on a foot (D-011).
- The plan's main analysis also combines the two datasets in one cross-validation (D-007).
- The data are never committed. Download steps, checksums and the files' known quirks are in [`data/raw/README.md`](data/raw/README.md).

## Quick start

Plain Python scripts run from a terminal (no notebooks or MATLAB). Python 3.11 or newer with numpy, pandas, scipy, scikit-learn, matplotlib and tabulate; python-docx and pillow are only needed to build the paper ([`requirements.txt`](requirements.txt)). Tested on Linux and rerun on Windows 11; nothing in the code is platform-specific.

```bash
git clone https://github.com/Jsanson1/Parkinsons-Gait-Cross-Cohort_ML_Models.git
cd Parkinsons-Gait-Cross-Cohort_ML_Models
python -m pip install -r requirements.txt

# Put gaitpdb in data/raw/gaitpdb/ (and, optionally, WearGait-PD in data/raw/weargait_pd/);
# data/raw/README.md gives the steps.
python scripts/verify_data.py    # every gaitpdb file against PhysioNet's checksums
python scripts/run_all.py        # every step in order: three to four hours on two cores

# Unit tests (150, on synthetic signals, no data needed):
python -m pip install -r requirements-dev.txt
python -m pytest
```

Without WearGait-PD, `run_all.py` runs only the steps that need gaitpdb, including all three models within gaitpdb and their comparison, says which steps it skipped, and keeps the committed outputs that need WearGait-PD.

## Repository map

```text
├── src/gaitpdb/      the analysis package: gait events, cleaning, features, models, evaluation
├── scripts/          one script per output; run_all.py runs the pipeline in order
├── results/          every table and number the paper reports, as written by the scripts
├── figures/          every figure, as PNG and PDF
├── tests/            150 unit tests on synthetic signals
├── data/             download instructions only; the data are never committed
├── docs/             code guide, detailed results, reproducibility record, building the paper
├── report/           the submitted paper and its section drafts (final/), the midterm
│                     sections (midterm/), and how the cleaning rules were chosen
├── members/          each member's handoff and log: who did what, and how AI use was checked
├── TASKS.md          the task board
├── DECISIONS.md      the group's recorded decisions
├── CONTRIBUTING.md   how the team works here (CLAUDE.md, AGENTS.md: the same for AI assistants)
├── requirements.txt  the analysis packages (requirements-dev.txt: ruff and pytest)
├── pyproject.toml    ruff settings
├── CITATION.cff
└── LICENSE
```

[`docs/code-guide.md`](docs/code-guide.md) describes every module and script.

## Where each output comes from

Every number, table and figure in the paper is written by a script in `scripts/`.

| In the paper | File | Made by |
| --- | --- | --- |
| Fig. 1: the two datasets compared without WearGait-PD's diagnosis labels | [`figures/figure4_feature_checks.png`](figures/figure4_feature_checks.png) | `scripts/check_features.py` |
| Fig. 2: the main results, from unseen participants to an unseen cohort | [`figures/figure5_generalisation.png`](figures/figure5_generalisation.png) (values in `results/figure5_values.csv`) | `scripts/make_figure5.py` |
| Table I: the participants of the final analysis, by dataset and group | [`results/cohort_table.md`](results/cohort_table.md) | `scripts/make_cohort_table.py` |
| Table II: the cross-cohort test and each of its checks | [`results/crosscohort_table.md`](results/crosscohort_table.md) | `scripts/make_table_crosscohort.py` |
| The models within gaitpdb, side by side, with paired tests | [`results/model_comparison.txt`](results/model_comparison.txt) | `scripts/compare_models.py` |
| The analyses across the two datasets | [`results/crosscohort_summary.txt`](results/crosscohort_summary.txt) | `scripts/run_cross_cohort.py` |

<details>
<summary><b>Every script, in the order <code>run_all.py</code> runs them, with the files each writes</b></summary>

| Script | Writes |
| --- | --- |
| `verify_data.py` | nothing; checks every gaitpdb file against PhysioNet's `SHA256SUMS.txt` |
| `make_table1.py` | `results/table1_participants.{csv,md}`, `results/table1_notes.txt` |
| `make_figure1.py` | Figure 1 in `figures/`; `results/features_usual_walk*.csv`, `results/figure1_summary.txt` |
| `check_event_detection.py` | `results/event_detection_checks.{csv,txt}` (contact threshold and stride-rule sensitivity) |
| `check_data_quality.py` | `results/data_quality.{txt,csv}` |
| `check_dual_task.py` | `results/dual_task_check.txt` (does the pipeline reproduce the published dual-task effect?) |
| `make_clean_strides.py` | every stride of both datasets, marked clean or not, in `data/interim/` (not committed); `results/clean_strides_summary.txt` |
| `make_features.py` | `results/features_{gaitpdb,weargait}.csv`, `results/feature_dictionary.md`, `results/features_summary.txt` |
| `check_features.py` | `results/feature_checks.txt`; Figure 4 in `figures/` |
| `make_figure2.py` | Figure 2 (the evaluation design) in `figures/` |
| `run_logreg.py` | `results/logreg_*.{txt,csv}` |
| `run_random_forest.py` | `results/rf_*.{txt,csv}`, with the feature importances in `results/rf_importances.csv` |
| `run_svm.py` | `results/svm_*.{txt,csv}` |
| `run_baselines.py` | `results/baselines_*.{txt,csv}` (chance, and each feature alone) |
| `compare_models.py` | `results/model_comparison.{txt,md,csv}`; Figure 3 in `figures/` |
| `run_cross_cohort.py` | `results/crosscohort_summary.txt`, `results/crosscohort_results.csv`, `results/crosscohort_pooled_folds.csv`, `results/crosscohort_predictions.csv` |
| `check_weargait_signal.py` | `results/weargait_signal_check.txt` (post hoc) |
| `make_figure5.py` | Figure 5 in `figures/`; `results/figure5_values.csv` |
| `check_weargait_participants.py` | `results/weargait_participants.txt` |
| `check_weargait_threshold.py` | `results/weargait_threshold_check.{txt,csv}`, `results/weargait_threshold_participants.csv` |
| `make_cohort_table.py` | `results/cohort_table.{csv,md}` |
| the 20 N sensitivity analysis (five steps) | `results/fixed_20N/`, `figures/fixed_20N/` |
| `make_table_crosscohort.py` | `results/crosscohort_table.{csv,md}` |

Not rewritten by `run_all.py`: the outputs of the exploration scripts behind the cleaning rules (`scripts/explore_*.py`, which write `results/explore_*` and `figures/explore_stride_rules/`) and `results/weargait_files_downloaded.csv`, written when WearGait-PD was downloaded.

</details>

## Reproducing the results

- **Full run:** `python scripts/run_all.py`, three to four hours on a two-core machine. For machines that stop long commands, `scripts/run_all_in_parts.py` runs the same steps in resumable parts.
- **What has been reproduced:** a final rerun of every step from a clean checkout of `02e69c9` (16 November 2026) rewrote 83 committed outputs byte for byte, apart from one line in each `features_summary.txt` that names the commit. A teammate's rerun on Windows 11 reproduced every reported number.
- **Analysis fixed in advance:** the cross-dataset analysis and its inputs were committed before any model was scored against WearGait-PD's diagnoses (D-012, D-013).
- **Details:** every rerun, the environment and the library versions are in [`docs/reproducibility.md`](docs/reproducibility.md); every result with its number and source file is in [`docs/results.md`](docs/results.md); how the paper was built from the drafts is in [`docs/paper.md`](docs/paper.md).

## Submitted version

The submitted paper ([`report/final/paper.pdf`](report/final/paper.pdf)) names commit [`735cc85`](https://github.com/Jsanson1/Parkinsons-Gait-Cross-Cohort_ML_Models/tree/735cc8557a895309673a5c195371ed80d1317035) as the version it describes. Later commits change only documentation and the group's records, and add the licence, the citation file, a test job in CI and the paper's PDF. The analysis code, results and figures are identical to that commit's: `git diff 735cc85 -- src scripts tests results figures` prints nothing.

## Design decisions

The analysis follows the Midterm Research Plan, with the decisions the group has recorded since in [`DECISIONS.md`](DECISIONS.md):

- participants under 50 are left out (D-006);
- turns in gaitpdb are found from walking-path timing (D-008), and its Si sub-study's usual walk is treated as overground (D-009);
- each participant needs a minimum number of clean strides per foot (D-011);
- one contact threshold serves both datasets: 5% of each recording's force level, chosen on agreement with WearGait-PD's walkway, with 20 N as a sensitivity analysis (D-012);
- the models take five gait features; stride-time asymmetry was dropped after the checks that compare the datasets without their diagnosis labels (D-013).

Owners and dates are on the task board ([`TASKS.md`](TASKS.md)) and in the group's [Project Plan sheet](https://docs.google.com/spreadsheets/d/1qsDRWUfYqdONmI8UFPvRK-xRhOAi-h_beDHfc5vx1Co/edit?usp=sharing).

## Team, contributions and AI use

Anna Klygina, Jamie Sanson and Yassien Tawfik, University of Calgary. This was the group's project for BMEN 600 (Fall 2026).

- **Who did what:** each member's log ([`members/<name>/log.md`](members/)) records their work, CRediT roles, AI use and how it was checked. The paper's Author Contributions statement is written from these logs.
- **AI use:** Claude (Anthropic) wrote most of the code and the first drafts of the text. The members set the direction, made every processing decision and checked every reference. The full account, with how each part was verified, is in [`report/final/ai_use.md`](report/final/ai_use.md).
- **Working on the repository:** [`CONTRIBUTING.md`](CONTRIBUTING.md) explains the workflow (tasks, branches, pull requests and checks).

## Citation and licence

To cite this work, use [`CITATION.cff`](CITATION.cff) or GitHub's "Cite this repository" button. The code is released under the [MIT licence](LICENSE). The datasets are not included and keep their own licences (ODC-By 1.0 for gaitpdb, CC BY 4.0 for WearGait-PD); results and figures derived from them should credit the datasets [7]–[9].

## References

[1] S. Zafar, F. Lui, and S. S. Yaddanapudi, "Parkinson disease," in *StatPearls* [Internet]. Treasure Island, FL, USA: StatPearls Publishing, updated Sep. 15, 2025. [Online]. Available: <https://www.ncbi.nlm.nih.gov/books/NBK470193/> (accessed Oct. 5, 2026).

[2] G. Rizzo, M. Copetti, S. Arcuti, D. Martino, A. Fontana, and G. Logroscino, "Accuracy of clinical diagnosis of Parkinson disease: A systematic review and meta-analysis," *Neurology*, vol. 86, no. 6, pp. 566–576, Feb. 2016, doi: 10.1212/WNL.0000000000002350.

[3] A. Mirelman et al., "Gait impairments in Parkinson's disease," *Lancet Neurol.*, vol. 18, no. 7, pp. 697–708, Jul. 2019, doi: 10.1016/S1474-4422(19)30044-4.

[4] J. M. Hausdorff, J. Lowenthal, T. Herman, L. Gruendlinger, C. Peretz, and N. Giladi, "Rhythmic auditory stimulation modulates gait variability in Parkinson's disease," *Eur. J. Neurosci.*, vol. 26, no. 8, pp. 2369–2375, Oct. 2007, doi: 10.1111/j.1460-9568.2007.05810.x.

[5] S. Saeb, L. Lonini, A. Jayaraman, D. C. Mohr, and K. P. Kording, "The need to approximate the use-case in clinical machine learning," *GigaScience*, vol. 6, no. 5, pp. 1–9, May 2017, doi: 10.1093/gigascience/gix019.

[6] R. Mittal et al., "Machine learning approach to gait analysis for Parkinson's disease detection and severity classification," *Front. Robot. AI*, vol. 12, Art. no. 1623529, Dec. 2025, doi: 10.3389/frobt.2025.1623529.

[7] J. M. Hausdorff, "Gait in Parkinson's Disease (version 1.0.0)," PhysioNet, Feb. 2008, doi: 10.13026/C24H3N. [Online]. Available: <https://physionet.org/content/gaitpdb/1.0.0/>

[8] T. Pollard et al., "PhysioNet as a global platform for biomedical research," *Nature Health*, vol. 1, pp. 792–795, 2026, doi: 10.1038/s44360-026-00096-z.

[9] A. J. Anderson et al., "WearGait-PD: An open-access wearables dataset for gait in Parkinson's disease and age-matched controls," *Sci. Data*, vol. 13, Art. no. 440, Feb. 2026, doi: 10.1038/s41597-026-06806-2.

All references were checked against their publisher or PubMed records on 5 October 2026; the full verification table is [`report/midterm/sources.md`](report/midterm/sources.md).
