# Tasks and deadlines

How this file works (full rules: CLAUDE.md sections 5 and 7):

- Edit it only on `main`, and push straight away so everyone sees the change.
- To claim a task, edit only its metadata line: your short name as `owner`, `status: doing`, your branch name, today's date. If your push is rejected, pull and check that nobody claimed it first.
- Statuses: `todo`, `doing`, `review` (finished, waiting for a pull request review), `done` (merged), `blocked` (reason in the owner's handoff), `decide` (a group decision; agents never start these).
- Task IDs are permanent. New tasks go at the end of the board with the next free number. Keep one blank line between tasks: it lets two people edit different tasks at the same time without a merge conflict.

## Deadlines

| When | What |
|---|---|
| Fri 2026-10-09, in class | Team Discussion 5: analysis workflow and GitHub repository |
| **Fri 2026-10-16, 11:59 pm** | **Midterm Research Plan** on D2L: one PDF, at most 6 pages excluding title page and references, including the repo link. 24 h grace period, then 20% per day. |
| Mon 2026-10-19 | Midterm ITP teamwork evaluation |
| Fri 2026-10-23, 10-30 and 11-06, in class | Team Discussions 6 to 8: working data analysis; results and evidence; data validation |
| 2026-11-09 to 11-13 | Reading week |
| Fri 2026-11-20 and Mon 11-23, in class | Team Discussions 9 and 10: oral communication and drafting; peer review |
| Mon 2026-11-30 or Fri 12-04 | Final presentation: 5 minutes plus about 5 minutes of questions; everyone speaks for at least 1 minute |
| **Fri 2026-12-04, 11:59 pm** | **Final Project** on D2L: one PDF, at most 10 pages excluding title page and references, including the repo link and the commit ID of the graded version. Final ITP evaluation the same day. |

Team contract: set internal due dates early enough for a team review before every real deadline. Put them in each task's `due` field. The group's higher-level project plan is the Google Sheet linked from README.md; this board is the day-to-day work list that the agents read.

## Board

### T-001 · Set up the collaboration system (board, handoffs, logs, agent protocol, checks)
owner: jamie | status: done | branch: bootstrap commit on main | due: 2026-10-02 | updated: 2026-10-02

### T-002 · Decide the final topic, research question and dataset
owner: group | status: done | branch: - | due: 2026-10-05 | updated: 2026-10-05

### T-003 · One-time repo setup and a first `/start` (CONTRIBUTING.md), then mark this done
owner: anna | status: done | branch: - | due: 2026-10-05 | updated: 2026-10-22

### T-004 · One-time repo setup and a first `/start` (CONTRIBUTING.md), then mark this done
owner: yassien | status: done | branch: - | due: 2026-10-05 | updated: 2026-10-16

### T-005 · Re-clone the repo outside OneDrive (CONTRIBUTING.md step 1; the old clone has no uncommitted work) and do the one-time setup
owner: jamie | status: done | branch: - | due: 2026-10-05 | updated: 2026-10-05

### T-006 · Confirm the repo workflow (D-002) and the pull request review rule (D-003)
owner: group | status: decide | branch: - | due: 2026-10-05 | updated: 2026-10-02

### T-007 · Set up the project structure: folders, requirements.txt, data/raw/README.md with the download steps (after T-002)
owner: jamie | status: done | branch: jamie/T-007-project-structure | due: 2026-10-09 | updated: 2026-10-13

### T-008 · README front page: research question, dataset access, file map, how to run (graded; after T-007)
owner: jamie | status: done | branch: jamie/T-008-readme-front-page | due: 2026-10-12 | updated: 2026-10-13

### T-009 · Midterm §2 Background and Research Gap: literature review, existing ML approaches and their limits, the gap (lead jamie, reviewer anna; mirrors the Project Timeline sheet)
owner: jamie | status: done | branch: jamie/T-010-preliminary-results | due: 2026-10-15 | updated: 2026-10-16

### T-010 · Midterm §5 Preliminary Results: at least one team-made table or figure from the dataset, what it shows, what it changes (lead jamie, reviewer anna)
owner: jamie | status: done | branch: jamie/T-010-preliminary-results | due: 2026-10-15 | updated: 2026-10-16

### T-011 · Midterm §1 Introduction and Motivation: the research question and its rationale (lead anna, reviewer jamie)
owner: anna | status: done | branch: - | due: 2026-10-09 | updated: 2026-10-23

### T-012 · Midterm §3 Dataset and Responsible Use: source, size, participants, recording type, licence, consent, privacy, bias (lead yassien, reviewer jamie)
owner: yassien | status: doing | branch: - | due: 2026-10-09 | updated: 2026-10-16

### T-013 · Midterm §4 Proposed Methods and Evaluation: pipeline, metrics, participant-level splits and cross-validation, choice of models (lead anna, reviewers all)
owner: anna | status: done | branch: - | due: 2026-10-09 | updated: 2026-10-23

### T-014 · Midterm §6 Teamwork and Project Plan: milestones, owners, check-in cadence, version control practices (lead yassien, reviewers all)
owner: yassien | status: doing | branch: - | due: 2026-10-09 | updated: 2026-10-16

### T-015 · Midterm: review and revise all sections, assemble the PDF (max 6 pages + references), add the repo link, submit on D2L (all)
owner: group | status: done | branch: - | due: 2026-10-16 | updated: 2026-10-23

### T-016 · Onboarding for teammates who use the Claude desktop app and no terminal: GitHub Desktop steps in CONTRIBUTING.md, plain-language paste-in message, git lock-file note in CLAUDE.md
owner: jamie | status: done | branch: jamie/T-016-cowork-onboarding | due: 2026-10-06 | updated: 2026-10-05

### T-017 · Project: pre-processing pipeline for the gait records: cleaning rules, missing values, outlier strides, documentation of every step (lead anna, collaborators yassien, jamie; mirrors the Project Timeline sheet; builds on src/gaitpdb/events.py from T-010)
owner: anna | status: review | branch: anna/T-017-preprocessing | due: - | updated: 2026-11-12

### T-018 · Project: spatiotemporal feature extraction: define the feature set, implement it, produce the feature table and a feature dictionary (lead yassien, collaborators anna, jamie; builds on src/gaitpdb/features.py from T-010)
owner: jamie | status: done | branch: jamie/T-018-feature-extraction | due: 2026-11-06 | updated: 2026-11-09

### T-019 · Project: random forest model: train, tune, report performance and feature importances under the agreed evaluation (lead yassien)
owner: jamie | status: done | branch: jamie/T-019-random-forest | due: 2026-11-13 | updated: 2026-11-09

### T-020 · Project: support vector machine: scaling, kernel and regularisation choice, train, evaluate, report (lead anna)
owner: anna | status: doing | branch: anna/T-020-support-vector-machine | due: - | updated: 2026-11-12

### T-021 · Project: logistic regression: fit, check assumptions, report coefficients and performance (lead jamie)
owner: jamie | status: done | branch: jamie/T-021-logistic-regression | due: 2026-10-23 | updated: 2026-10-13

### T-022 · Project: compare the three models: shared splits and metrics, comparison tables and figures, statistical comparison where appropriate (lead jamie, collaborators all; after T-019, T-020, T-021)
owner: jamie | status: done | branch: jamie/T-022-model-comparison | due: 2026-11-06 | updated: 2026-11-16

### T-023 · Project: discussion: interpret the results against the research question and the background, limitations, ethics, future work (lead jamie, collaborators all; after T-022)
owner: jamie | status: done | branch: jamie/T-023-discussion | due: 2026-11-23 | updated: 2026-11-16

### T-024 · Project: conclusion: key findings, direct answer to the research question, next steps (lead yassien, collaborators all; after T-023)
owner: jamie | status: done | branch: jamie/T-037-paper-assembly | due: - | updated: 2026-11-16

### T-025 · Project: WearGait-PD external test: Synapse account and data-use terms, loader for its insole or walkway timings, run the final models on it (owner to be agreed; after T-022)
owner: jamie | status: done | branch: jamie/T-025-weargait-access | due: 2026-11-06 | updated: 2026-11-13

### T-026 · Data-quality report on the PhysioNet records for §3: missing demographics, recording lengths, pauses and gaps in the force signals, class and study balance (Jamie's reviewer part of T-012 per the Project Timeline sheet; after T-010)
owner: jamie | status: done | branch: jamie/T-026-data-quality | due: 2026-10-08 | updated: 2026-10-13

### T-027 · Unit tests for the shared code (event detection, stride rules, demographics parsing, participant-grouped splits) so later changes by any member cannot silently break the pipeline (after T-010, T-021)
owner: jamie | status: done | branch: jamie/T-027-unit-tests | due: 2026-10-09 | updated: 2026-10-13

### T-028 · Assembly helper for the midterm PDF: renumber the S-citations into IEEE order of first citation and emit the reference list from sources.md (part of T-015; after T-009)
owner: jamie | status: done | branch: jamie/T-028-assembly-helper | due: 2026-10-14 | updated: 2026-10-13

### T-029 · Apply the group's age rule (D-006: participants under 50 excluded) once in the shared code, rerun every output, update the README and the §5 numbers
owner: jamie | status: done | branch: jamie/T-029-age-restriction | due: 2026-10-15 | updated: 2026-10-14

### T-030 · Decide the evaluation design and record it (supersedes D-005): the two datasets combined in participant-grouped cross-validation, plus training on one dataset and testing on the other, plus the dataset-of-origin check; §2, §4 and §5 of the midterm assume it
owner: group | status: done | branch: - | due: 2026-10-15 | updated: 2026-10-16

### T-031 · Sync the midterm snapshots in report/midterm/ with the submitted PDF (the AI-Assisted Work paragraph changed after commit 50a86e9; keep the submitted PDF's wording as the record)
owner: jamie | status: done | branch: jamie/T-031-midterm-snapshots | due: 2026-10-23 | updated: 2026-11-02

### T-032 · Project: Results section of the final paper: participants, dataset differences, each evaluation (within PhysioNet, across its protocols, combined, across cohorts), the 20 N sensitivity analysis, figures and tables, every number traced to a committed output
owner: jamie | status: done | branch: jamie/T-032-results-section | due: 2026-11-20 | updated: 2026-11-16

### T-033 · Project: Dataset and Methods section of the final paper: both datasets, responsible use, the computational workflow, the evaluation and comparisons, software, written from the repository (offered to the group first; hand over if a teammate has claimed it)
owner: jamie | status: done | branch: jamie/T-033-methods-section | due: 2026-11-20 | updated: 2026-11-16

### T-034 · Project: end statements of the final paper: Data and Code Availability, AI-Assisted Work, Author Contributions, drafted from members/*/log.md for every member to check their own
owner: jamie | status: done | branch: jamie/T-034-end-statements | due: 2026-11-20 | updated: 2026-11-16

### T-035 · Project: Introduction of the final paper (1.5 to 2 pages): the biomedical problem and who it affects, what is known and how it has been studied, the closest studies, the unresolved problem, the research question and our contribution; built from the midterm's Introduction (T-011, Anna) and Background (T-009), updated for the final result
owner: jamie | status: done | branch: jamie/T-035-introduction | due: 2026-11-20 | updated: 2026-11-16

### T-036 · Project: title page and abstract of the final paper (200 to 250 words: problem and question, datasets and population, approach, main result, interpretation, main limitation), written once the other sections are settled (after T-024, T-032, T-033, T-035)
owner: jamie | status: done | branch: jamie/T-037-paper-assembly | due: 2026-11-27 | updated: 2026-11-16

### T-037 · Project: assemble and submit the final paper: all sections into the Word template, figures and tables placed and numbered, citations renumbered in IEEE order, page count (at most 10 excluding title page and references), the repository link and the commit ID of the graded version, a final clean rerun at that commit, PDF on D2L (all; after T-036)
owner: jamie | status: doing | branch: jamie/T-037-paper-assembly | due: 2026-12-02 | updated: 2026-11-27

### T-038 · Project: final presentation (5 minutes plus questions; everyone speaks at least 1 minute): problem and question, datasets and independent case, workflow and comparison, results, limitations and next steps, interpretation (all)
owner: jamie | status: doing | branch: - | due: 2026-11-27 | updated: 2026-11-27

### T-039 · Paper: frame the abstract and Introduction around the evaluation problem the study tests (what within-database validation cannot show, the decision it informs, the evaluation built to answer it), without new results (jamie)
owner: jamie | status: done | branch: jamie/T-039-framing | due: 2026-11-27 | updated: 2026-11-23

### T-040 · Repository: make it presentable for submission: a shorter README that maps the paper's figures and tables to their scripts and names the submitted version, a licence (D-018), a citation file, the unit tests in CI, and the repository's name, description and topics (jamie)
owner: jamie | status: doing | branch: jamie/T-040-repo-polish | due: 2026-12-02 | updated: 2026-11-30
