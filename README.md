# Multitarget-Clinical-Trial-Demographic-Predictor-Pipeline-v2
Predicting demographic enrollment gaps in US cardiovascular clinical trials from protocol design features.
Women, older adults, and racial and ethnic minority groups remain underrepresented in cardiovascular trials. This pipeline estimates, for a given protocol, the expected enrollment share of each group, so sponsors and investigators can spot likely representation gaps at the design stage and test which design choices are associated with broader enrollment.

Part of the H.A.R.R.Y. (Human Digital Twin for Predicting Recruitment Gaps in Clinical Trials) project, funded by the Robert Wood Johnson Foundation (Exploring Equitable Futures, Grant #84189), University of North Dakota.

What it predicts

Per-group enrollment share (one model per group):

Sex: female, male
Race: White, Black or African American, Asian, American Indian or Alaska Native, Native Hawaiian or Other Pacific Islander, multiracial
Ethnicity: Hispanic or Latino
Age: 65 and older

Groups without demonstrable test-set skill are not displayed as percentages. Depending on validation results, a group is reported as a calibrated percentage, a percentile rank, or the probability of reaching at least 1% of enrollment (see Stage 7B).

Approach
Data: US trials with posted results from ClinicalTrials.gov (baseline demographics), patched with AACT where AACT counts agree better with enrollment. Site geography is linked to ACS ZIP and state population shares.
Features: structured protocol fields, site-geography features, and sentence-transformer embeddings of the summary, inclusion criteria, exclusion criteria, and design text (PCA-reduced).
Models: per-group CatBoost models, pretrained on all conditions and fine-tuned on cardiovascular trials (warm start). Fractional-logit objective weighted by group total.
Leakage control: CVD validation and test trials are held out of pretraining entirely (cvd_holdout), with an assertion check in Stage 4. Post-hoc fields (status, early stopping, duration, anticipated enrollment) are excluded.
Evaluation: CVD test set with bootstrap 95% CIs, external baselines (Ridge, random forest, LightGBM, XGBoost), text-encoding ablation, calibration, noise-floor analysis, out-of-distribution flag, and SHAP explanations.
Notebook structure

Run top to bottom in one kernel session. Cells marked standalone can be rerun on their own.

Stage	Purpose
Pooling	Combine extraction batches, dedupe on NCT ID, drop near-empty columns
Config	Paths, category harmonization rules, model families. Run first every session
1	Cleaning, category harmonization, AACT patches, per-target subsets
2	Feature engineering, text embeddings, site-geography features
2B	Site and sponsor enrollment-history features from AACT (standalone, test only)
3	Pretraining with leakage-safe splits
3B	Text-encoding ablation
4	CVD fine-tuning, compared with pretrain-only and CVD-only models
4B	External baselines vs CatBoost (standalone)
5	Test performance, SHAP, case studies, fairness, figures (standalone)
5B	Design drivers: association of changeable protocol choices with predicted share (standalone)
7 / 7B	Calibration and final display settings for the app (standalone)
8	Out-of-distribution flag for new protocols (standalone)
9	Export frozen app bundle and harry_predict.py (standalone)
10	Recruitment strategy simulation with a fuzzy policy layer (standalone)
Checks	AACT patch effect, CVD robustness, noise floor
Requirements

Python 3.10+ with:

pandas numpy scipy scikit-learn catboost lightgbm xgboost
sentence-transformers matplotlib joblib psycopg2-binary

LightGBM and XGBoost are optional (Stage 4B skips them if missing). psycopg2-binary and a free AACT account are needed only for the AACT patch and history cells; the password is requested at runtime and is not stored.

Data and paths

Data files and trained models are not included in this repository. Paths in the notebook point to a local Windows directory (BASE_DIR in Config and at the top of each standalone cell); update them before running. Source data are public: ClinicalTrials.gov, AACT, and the US Census ACS.

Interpretation

Predictions and design-driver effects are associations learned from past trials, not causal effects. Predictions for protocols flagged as out-of-distribution (Stage 8) should be treated with extra caution.

Status

Active research code. A manuscript describing this work is in preparation.

License

MIT. See LICENSE.

Contact

Abigail Tubbs, PhD, abigailtubbs996@gmail.com PI: Enrique Alvarez Vazquez, PhD, University of North Dakota
