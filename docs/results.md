# Results in detail

The README gives the main results in brief; this page gives every number behind them, each quoted from the output file named with it. The [outputs map](../README.md#where-each-output-comes-from) lists the script that writes each file.

The cross-dataset analysis and its inputs were committed before any model was scored against WearGait-PD's diagnoses (D-012, D-013); the check at the end of this section was written afterwards and is exploratory.

**Participants.** gaitpdb: 155 participants aged 50 or over (87 PD, 68 controls). WearGait-PD: 169 (94 PD, 75 controls), from three sites: Johns Hopkins Bayview contributed only controls (46), the Johns Hopkins Outpatient Center only patients (66), and VA Puget Sound both (29 controls, 28 PD) (`results/clean_strides_summary.txt`, `results/weargait_participants.txt`). `results/cohort_table.md` describes them by dataset and group; WearGait-PD's controls are older than its patients (median 75 against 68 years), the reverse of gaitpdb (64 against 68), and each WearGait-PD participant has fewer clean strides (median 31 to 33 on the foot with fewer, against 80 to 82).

Figure 5 sets the main results side by side, from unseen participants to an unseen cohort (values in `results/figure5_values.csv`); the paragraphs below give each with its source.

![Figure 5: AUC with 95% interval of each gait-feature model, from unseen participants to an unseen cohort](../figures/figure5_generalisation.png)

**The two datasets differ in the features themselves** (Figure 4; `results/feature_checks.txt`, from `scripts/check_features.py`, which never splits WearGait-PD by diagnosis). WearGait-PD's stride-time and swing-time variability are about twice gaitpdb's (median coefficient of variation 4.96% against 2.41%, and 8.19% against 3.67%). Its straight bouts are short (median 2 consecutive clean strides, against 18 in gaitpdb), so 62% of its clean strides open or close a bout (10% in gaitpdb), and in bouts of five strides or more the first stride is on average 6.7% longer than the participant's median (0.5% in gaitpdb). Stride-time asymmetry, which a continuous walk keeps near zero (median 0.05% in gaitpdb), is eleven times higher in WearGait-PD and does not separate the groups in gaitpdb (AUC 0.52), so it was dropped from the models (D-013). From the five remaining features, a model tells the two datasets apart with an AUC of 0.94 (`results/crosscohort_summary.txt`).

![Figure 4: each feature in both datasets relative to gaitpdb's median; stride time by position in a straight bout](../figures/figure4_feature_checks.png)

**Within gaitpdb** (Figure 3; `results/model_comparison.txt`, from `scripts/compare_models.py`), the logistic regression on the five gait features reaches an AUC of 0.79 (95% CI 0.70 to 0.88) within protocol and 0.73 (0.65 to 0.81) when each sub-study is held out in turn; the support vector machine reaches 0.78 (0.68 to 0.87) and 0.72 (0.64 to 0.79), and the random forest 0.75 (0.65 to 0.85) and 0.70 (0.62 to 0.78). Swing-time asymmetry alone gives 0.73 and 0.71, and no model is significantly better than it (paired tests in the same file). Age and sex alone give 0.60 and 0.58.

![Figure 3: AUC of each model and baseline within protocol and across protocols](../figures/figure3_model_comparison.png)

**Both datasets combined** (D-007's main analysis; `results/crosscohort_summary.txt`), under the shared participant-grouped cross-validation, the logistic regression on the five gait features reaches an AUC of 0.628 (95% CI 0.561 to 0.694), the support vector machine 0.632 (0.562 to 0.702) and the random forest 0.666 (0.605 to 0.726). Within those predictions, gaitpdb's participants are ranked at 0.714, 0.710 and 0.726 and WearGait-PD's at 0.583, 0.566 and 0.622. Adding age and sex raises the combined AUC to 0.680, 0.741 and 0.701, mostly through WearGait-PD's participants (0.737, 0.749 and 0.711), whose controls are older than its patients; gaitpdb's participants are ranked at 0.631, 0.742 and 0.706, lower than without age and sex for the logistic regression and the random forest and higher for the support vector machine. Age alone has an AUC of 0.261 in WearGait-PD and 0.607 in gaitpdb (`results/weargait_signal_check.txt`), so the gain follows how WearGait-PD's participants were recruited, not a difference in gait.

**Across cohorts** (`results/crosscohort_summary.txt`, from `scripts/run_cross_cohort.py`), fitted on gaitpdb and applied once to WearGait-PD, the logistic regression reaches an AUC of 0.532 (95% CI 0.449 to 0.621), the support vector machine 0.534 (0.451 to 0.620) and the random forest 0.573 (0.486 to 0.659).

Carried over, the threshold set in gaitpdb at a specificity of at least 90% (on the out-of-fold predictions of one cross-validation repeat) flags most WearGait-PD participants, patients and controls alike (sensitivity 0.93 and specificity 0.12 for the logistic regression, 0.90 and 0.12 for the support vector machine, 0.77 and 0.28 for the random forest).

Neither standardising each dataset's inputs (0.535, 0.537 and 0.538), nor leaving out the variability features (0.521, 0.526 and 0.576), nor the robust variability (0.519, 0.524 and 0.539) recovers the ranking, and stride count is not the cause: recomputing gaitpdb's features from WearGait-PD's stride counts costs at most 0.009 within gaitpdb.

At VA Puget Sound alone (57 participants) the AUC is 0.555, 0.550 and 0.554; in 56 pairs of a patient and a control of the same sex within three years of age it rises to 0.646 (0.539 to 0.750), 0.649 (0.544 to 0.751) and 0.670 (0.566 to 0.771).

The result is the same at a fixed 20 N, where 164 WearGait-PD participants qualify (0.534, 0.530 and 0.540; `results/fixed_20N/`).

Within gaitpdb, 20 N gives the logistic regression a higher AUC than D-012's threshold, 0.831 (0.762 to 0.899) within protocol and 0.803 across protocols against 0.789 and 0.734 (`results/fixed_20N/logreg_summary.txt`, `results/logreg_summary.txt`): the threshold chosen on WearGait-PD's walkway leaves gaitpdb with a numerically lower separation (the difference was not tested) and does not help the transfer.

A post hoc check (`results/weargait_signal_check.txt`) shows that the features barely separate the groups even inside WearGait-PD: each alone gives an AUC between 0.52 and 0.58, and a logistic regression trained and tested within WearGait-PD reaches 0.595 (95% CI 0.500 to 0.690).

Swing fraction, lower in PD in gaitpdb (AUC 0.28), is not lower in PD in WearGait-PD (0.53).

WearGait-PD's controls are also older than its patients (median 75 against 68 years), the reverse of gaitpdb (64 against 68), and within its controls all three models' predicted probability of PD rises with age (Spearman ρ 0.641, 0.623 and 0.556, against 0.210, 0.221 and 0.240 within its patients), so part of what the models learned in gaitpdb may be the gait of ageing. The age-matched analysis cannot settle this, because 49 of its 56 pairs join a patient and a control from different sites.
