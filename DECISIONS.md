# Decisions

What the group has decided, so nobody, human or agent, re-argues it or quietly drifts away from it.

- **Agents:** follow every `Accepted` entry. Treat a `Proposed` entry as the default until the group confirms or changes it. Never edit or delete an entry, and record a new one only when your human says the group made that decision (team contract: decisions by majority).
- **Changing a decision:** append a new entry that names the one it supersedes. After that, and only then, the old entry's `Status` line may be changed to `Superseded by D-xxx`; nothing else in it.
- **Adding an entry:** edit on `main`, append at the bottom with the next free ID, push straight away. If two people add one at the same moment, the second push gets a conflict: keep both entries and renumber yours.

### D-001 · 2026-09-11 · Team working agreements (from our team contract)
Status: Accepted (team contract, signed 2026-09-11)
- Decisions are made as equals, by majority vote. There is no project manager.
- We meet in person after class: Mondays as an optional check-in, Fridays as a deliberate debrief. Google Meet when we cannot meet in person. WhatsApp for messages.
- A meeting log in Google Docs is filled in before each meeting (work done, questions) and after it (decisions, assignments for the coming week).
- Files are shared through this GitHub repository. Each member keeps to their own branches, and ruff checks keep everyone's code in one format.
- Everyone sets internal deadlines ahead of the real ones, so there is time for team review.

### D-002 · 2026-10-02 · How we work in this repository
Status: Proposed by Jamie, who set it up on 2026-10-02. To be confirmed at the next meeting (T-006).
- Work is tracked on the board in `TASKS.md`, and a task is claimed before anyone starts it.
- Two lanes. Coordination files (`TASKS.md`, `DECISIONS.md`, `members/*/handoff.md`, `members/*/log.md`) are committed directly on `main`. Everything else is done on personal branches named `<short>/<task-id>-<slug>` and reaches `main` by pull request.
- Each member has `members/<short>/handoff.md` (current state, one section per active task) and `members/<short>/log.md` (history: work done, CRediT roles, AI use, verification).
- Guardrails: a pre-commit hook (two-lane rule, conflict markers, files over 10 MB, secret files, ruff) and a GitHub Actions workflow (ruff lint and format with a pinned version, the same repository checks, and the two-lane rule for pull requests).
- Python style: `ruff format` with line length 88; lint rules E4, E7, E9, F (ruff's defaults) plus I (import sorting).
- The full procedure for agents is `CLAUDE.md`; for people, `CONTRIBUTING.md`.

### D-003 · 2026-10-02 · Reviewing pull requests
Status: Proposed by Jamie. To be confirmed at the next meeting (T-006).
- Every pull request gets a look from one teammate before it is merged. Their AI can do a first-pass review, but a human approves. The checks must be green, then the author merges.
- Exception: tiny docs or typo fixes may be self-merged; say so in the pull request.
- Why: every member has to be able to explain the data, methods and results in the final presentation, and reviewing each other's work is the cheapest way to share that understanding.

### D-004 · 2026-10-02 · Project, models and section leads for the midterm
Status: Accepted (group decision at the Friday 2 October meeting, reported by Jamie on 5 October)
- Candidate Project 1 is the project: detecting Parkinson's disease from gait recordings.
- Three models, one owner each: random forest (Yassien), support vector machine (Anna), regression (Jamie). The earlier "four models" wording is superseded.
- Section leads and reviewers for the Midterm Research Plan are as in the Project Timeline sheet (linked from README.md) and mirrored on the board as T-009 to T-015.
- The writing happens in the shared Google Doc "BMEN 600 Group 5 – Midterm Research Plan (draft)"; the repository holds code, results, figures and the verified-sources ledger (`report/midterm/sources.md`).

### D-005 · 2026-10-05 · Which dataset the midterm analyses use
Status: Superseded by D-007
- All midterm analyses use the PhysioNet "Gait in Parkinson's Disease" database v1.0.0 (open access, no account, downloaded). One independent case is one participant; participants contribute 1 to 7 recordings and are never split across training and test folds.
- WearGait-PD (Synapse, account required) is named in the plan as an external test set "if time allows". Nobody starts on it before the midterm is submitted.
- The README's "GaitPDB" link points at a Nature Health comment about PhysioNet, not at the dataset; it is corrected under T-008.

### D-006 · 2026-10-13 · Participants under 50 are excluded from both datasets
Status: Accepted (group decision, reported by Jamie on 13 October)
- Every analysis uses only participants aged 50 or over, by the age in each dataset's demographic table, in the PhysioNet database and in WearGait-PD. The plan's intended use is screening people over 50 (Midterm Research Plan, section 1).
- PhysioNet: this removes JuPt25, SiPt24 and SiCo12 (aged 45, 36 and 37). The analysed cohort is the 162 participants aged 50 or over who have a usual-walk recording: 91 with PD and 71 controls. WearGait-PD: the counts are checked once its participant table is downloaded.
- The rule lives in one place in the shared code (T-029), so every model, table and figure uses the same participants.

### D-007 · 2026-10-16 · Evaluation design: the two datasets combined, plus a cross-cohort test (supersedes D-005)
Status: Accepted (proposed by Jamie in the group chat on 15 October, agreed by Yassien on 16 October; recorded by Jamie on 16 October)
- Main analysis: the PhysioNet "Gait in Parkinson's Disease" database v1.0.0 and WearGait-PD combined, with the models compared under the shared participant-grouped, stratified cross-validation (`src/gaitpdb/evaluation.py`).
- Cross-cohort test: models trained on PhysioNet and tested on WearGait-PD. The plan's title and research gap rest on this test.
- Also in the plan (Midterm Research Plan, Table III): within PhysioNet, each of its three sub-studies held out in turn, and a check of whether a model can tell which dataset a recording came from.
- Kept from D-005: one independent case is one participant, and a participant's recordings are never split between training and test folds.
- Supersedes D-005, under which WearGait-PD was an optional external test set and every midterm analysis used PhysioNet only. The midterm's preliminary results still use PhysioNet only.

### D-008 · 2026-10-25 · Turns in gaitpdb are found from walking-path timing
Status: Accepted (group decision, reported by Anna on 25 October)
- After comparing several algorithms (i.e. a frequency-based, a derivative-based, and a timing-based approach) to detect turns, timing-based was selected to avoid filtering out jitters in stride duration that may be characteristic of PD gait, and to avoid misclassifying a more variable stride duration as a turn.
- Thus, each sub-study of gaitpdb will estimate the expected turn location based on the distance of the walkway within its corresponding methodology, as well as the participant's average velocity.
- The strides immediately preceding and following a turn will also be removed.

### D-009 · 2026-10-23 · Si walk 01 is analysed as overground walking
Status: Accepted (group decision at the full-team discussion on 23 October, reported by Anna on 25 October)
- The Si sub-study's usual walk (walk 01) is treated as unassisted overground walking, so the methods' exclusion of treadmill walking does not remove the Si participants.
- Basis: walking speed matches the Si paper's unassisted condition in both groups, PhysioNet defines walk 01 as "a usual, normal walk", and the stride series show a turn rhythm matching a 35 m hallway (`members/anna/log.md`, 23 October). The dataset does not state the condition explicitly, so this is an assumption, and the methods say so.

### D-010 · 2026-10-23 · The team uses Jupyter notebooks alongside scripts
Status: Accepted (group decision at the full-team discussion on 23 October, reported by Anna on 25 October)
- The team will use Jupyter notebooks alongside the scripts, so that results and figures can be shared more easily within the team.
- This changes the README's statement that the project uses plain Python scripts and no notebooks.

### D-011 · 2026-10-26 · Minimum clean strides per foot: 40 in gaitpdb, 10 in WearGait-PD
Status: Accepted (group decision, reported by Anna on 26 October)
- Each dataset has its own minimum number of clean strides per foot, counted after turn removal and after trimming the first and last stride: N = 40 for gaitpdb, N = 10 for WearGait-PD. A participant with fewer on either foot is excluded from analyses that use stride features, and the number excluded is reported.
- N is a minimum, not a truncation: the features use all of a participant's clean strides.
- WearGait-PD: the three straight-walking tasks (SelfPace, SelfPace_mat and SelfPace_matTURN, Version 1) are pooled, and turns are removed using the video labels without the extra stride either side. D-008's one-stride margin applies to gaitpdb, where turn locations are estimated.
- Because N differs between the datasets, the dataset-of-origin check (D-007) is read with that in mind.

### D-012 · 2026-11-02 · Contact threshold: 5% of each recording's force level, in both datasets
Status: Accepted (proposed by Jamie in the group chat on 2 November with the walkway check, agreed by Anna the same day; recorded by Jamie on 2 November)
- A foot is in contact while its total force is above 5% of the recording's force level: the mean, over the two feet, of the 95th percentile of each foot's total force in that recording, ignoring samples without data. A recording is one gaitpdb walk or one WearGait-PD task file. The rest of the event rule is unchanged (`events.contact_events`: contact and swing phases shorter than 0.1 s are merged). This replaces the fixed 20 N of the Midterm Research Plan in both datasets.
- This follows the procedure the plan set out (Section IV): 20 N, shares of body weight and shares of each recording's force level compared with the WearGait-PD walkway's foot contacts; the threshold chosen on agreement with the walkway, not on classification results; the same threshold used for both datasets; cross-cohort results also reported at 20 N.
- The check (`scripts/check_weargait_threshold.py`, `results/weargait_threshold_check.txt`, pull request #15) covers 19,200 straight-walking footfalls of 170 participants. On the criterion used, footfalls matched one to one with a stance time within 30 ms of the walkway's, 5% of the force level and 30 N tie (46.8% each, against 39.9% at 20 N). This criterion replaced the first one (most footfalls matched one to one) after the first run, because detection keeps rising with the threshold while every stance gets shorter; the change is stated in the script and in commit `1e55db5`. 5% of the force level matches more footfalls one to one (83.4%, against 79.7% at 30 N and 75.4% at 20 N) and has narrower limits of agreement for stance time (-0.15 to +0.11 s, against -0.20 to +0.22 s at 30 N and -0.21 to +0.26 s at 20 N) and for stride time (+/-0.09 s, against +/-0.15 s at 20 N); the median stride-time difference is 0.00 s at every threshold. A share of the recording's own force also adapts to each insole's calibration and to body weight: for some WearGait-PD insoles the swing force never falls below 20 N (NLS056), which merges strides.
- In gaitpdb the threshold rises from 20 N to a median of 48 N (range 31 to 84 N, `results/event_detection_checks.txt`), so the stance and swing times, and the features built on them, change from the midterm's. An exploratory rerun of T-017's cleaning (commit `2fe20b2`) with this rule kept the same 155 gaitpdb participants under D-011 and included 169 WearGait-PD participants instead of 164 (HC109, NLS056, NLS172, NLS185 and WPD011 come back); the counts are confirmed when T-017 is rerun with the rule.
- Applied in T-017's cleaning (`src/gaitpdb/clean_data.py`) for both datasets. 20 N is kept as a sensitivity analysis.

### D-013 · 2026-11-02 · Model inputs and the checks of the cross-cohort test, fixed before any WearGait-PD result
Status: Accepted (proposed by Jamie in the group chat on 2 November with the label-free checks, agreed by Anna the same day; recorded by Jamie on 2 November)
- The models' gait inputs are five timing features: mean stride time, stride-time variability and swing-time variability (coefficients of variation), swing fraction of the stride, and swing-time asymmetry. Stride-time asymmetry is dropped from the Midterm Research Plan's six: in a continuous walk each foot's strides span the same stretch of time, so it is near zero in full gaitpdb walks (median 0.05%); it does not separate the groups in gaitpdb (AUC 0.52); and it mostly measures how many strides a participant has (0.33% from 30 random strides per foot, and 11 times gaitpdb's median in WearGait-PD).
- The cleaning stays as decided (D-011): no extra trimming at the ends of WearGait-PD's straight bouts. 62% of WearGait-PD's clean strides open or close a bout, against 10% in gaitpdb, and its variability is about twice gaitpdb's, but dropping one stride at each end would leave 91 of 169 participants below the minimum of 10 strides.
- Checks added to the cross-cohort test: a model without the two variability features; the cross-cohort test with every input standardised within its own dataset (no labels used), which separates a shift in level from a loss of ranking; and, as an extra check, the robust variability (scaled median absolute deviation) in place of the coefficients of variation. Already planned: 20 N (D-012), VA Puget Sound only (the one WearGait-PD site with both groups), age matching, the dataset-of-origin check and the stride-matched reference (D-011).
- Basis: `scripts/check_features.py` (T-018), which never splits WearGait-PD by diagnosis, run on T-017's tables with the D-012 threshold applied; the figures above are confirmed when the final tables are built. No model had been applied to WearGait-PD's diagnosis labels when this was decided. `scripts/run_cross_cohort.py` (committed before any such run) derives every check from `gaitpdb.evaluation.MODEL_FEATURES`.

### D-014 · 2026-11-16 · Correction to the evidence of D-012 (no change to the decision)
Status: Accepted (proposed by Jamie on 12 November after the bug fix in #15; agreed by Yassien in the group chat; recorded by Jamie on 16 November)
- The threshold check behind D-012 counted every walkway footfall, turns and stops included, because its script did not load the video labels (fixed in #15, `24037b8`).
- On the 12,397 straight-walking footfalls, 5% of the force level still ranks first (53.5% of footfalls within 30 ms, against 53.4% at 30 N), with more footfalls matched one to one (87.1% against 85.5%) and narrower stance limits (-0.13 to +0.09 s, against -0.21 to +0.23 s).
- D-012's decision stands. The figures quoted in D-012 are superseded by `results/weargait_threshold_check.txt`, written by `scripts/check_weargait_threshold.py`.

### D-015 · 2026-11-16 · AI-Assisted Work: the short statement in the paper, the full account in the repository
Status: Accepted (proposed by Jamie on 12 November; agreed by Yassien in the group chat and confirmed by Jamie on 16 November, a majority under the team contract; Anna not yet asked)
- The paper's AI-Assisted Work section is the short version (about 250 words) in `report/final/statements.md`, to fit the 10-page limit; the long version (about 770 words) would have cost about half a page.
- The detailed account moves, unchanged, to `report/final/ai_use.md`, which the paper's statement points to; each member checks the part about themselves there, and the members' logs remain the record behind both.

### D-016 · 2026-11-16 · Finishing the final paper and the presentation
Status: Accepted (proposed by Jamie's session on 16 November; approved by Jamie for the group the same afternoon, "keep working and assume we approve on all", then "you have permission from the team to do anything you need"; recorded by Jamie on 16 November)
- The evaluation-design figure (`figures/figure2_evaluation_design.png`) stays out of the paper, whose Section II-F describes the four levels of testing, and is used in the presentation: at a readable size it would push the paper past 10 pages.
- Page 1 counts toward the 10 pages until the brief's "excluding title page" is confirmed with the instructors: the paper's text before the References has to end on page 10.
- The abstract and keywords keep the IEEE template's "Abstract—" and "Keywords—".
- To finish on time, Jamie's AI drafts the title, abstract and keywords (T-036), the Conclusion (T-024, Yassien's task) and the presentation deck (T-038), for the group to check and change. This replaces the split proposed earlier the same day (abstract to Yassien, presentation led by Anna).
- Under the same go-ahead, pull request #22 was merged on 16 November with its checks green and an independent first-pass review, but without a teammate's approval on GitHub as D-003 asks; its description says so.

### D-017 · 2026-11-23 · Framing of the abstract and Introduction (T-039)
Status: Accepted (proposed by Jamie's session on 23 November after a slide shown in class; agreed by Anna and Yassien in person the same day, relayed by Jamie; recorded by Jamie on 23 November)
- The abstract and the Introduction's last paragraph lead with what the study tests: whether performance on unseen participants of one database tells a clinic that a model will work on its own patients, device and walking protocol. The abstract ends with what follows, that such models need validating where they will be used. No result changed.
- Pull request #24 was merged on this in-person approval, with the checks green, rather than an approval on GitHub as D-003 asks; its comment says so.

### D-018 · 2026-11-30 · The repository's code is released under the MIT licence (T-040)
Status: Superseded by D-019
- The code, documentation, results and figures in this repository are released under the MIT licence, with the three members as copyright holders. Until now the repository had no licence, which left others unable to reuse any of it.
- The datasets are not in the repository and keep their own licences: ODC-By 1.0 for PhysioNet's gaitpdb and CC BY 4.0 for WearGait-PD. The README says so next to the licence.

### D-019 · 2026-11-30 · The MIT licence is accepted (supersedes D-018; T-040)
Status: Accepted (approved in person by Anna and Yassien on 30 November, relayed by Jamie; recorded by Jamie's session on 30 November)
- D-018 stands as written: the code, documentation, results and figures in this repository are released under the MIT licence, with the three members as copyright holders, and the datasets keep their own licences (ODC-By 1.0 for gaitpdb, CC BY 4.0 for WearGait-PD).
- This entry records the group's confirmation that D-018 asked for.
