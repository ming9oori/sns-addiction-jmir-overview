# SNS Addiction · Digital Phenotyping Pipeline

> **Status:** Under review — *Journal of Medical Internet Research (JMIR)* submission  
> **Full repository (code + outputs):** private — contact for access

---

## Overview

This project investigates whether **passive smartphone sensing** (app usage, call logs, location) can predict **problematic social media use (PSMU)** and SNS addiction risk in Korean adults.

- **Cohort:** 326 survey–EMA matched participants (321 main cohort; 207 app-analysis cohort)  
- **Observation window:** 2024-11-25 – 2026-01-06 · 17,252 person-days  
- **Measures:** Bergen Social Media Addiction Scale (BSMAS), Social Media Disorder Scale (SMDS), passive EMA (app, call, location)  
- **Models:** ElasticNet regression/classification, Random Forest, HistGradientBoosting; participant-level repeated nested CV (M0–M8)

### Key Results (Pipeline run: 2026-06-27)

| Target | Model | Metric | Value |
|---|---|---|---|
| PSMU composite (regression) | M7 ElasticNet | R² / Spearman r | 0.247 / 0.472 |
| PSMU high-risk (classification) | M7 Logistic EN | ROC-AUC / Balanced Acc | 0.701 / 0.650 |
| SMDS risk (classification) | M7 Logistic EN | ROC-AUC / Balanced Acc | 0.748 / 0.699 |
| SMDS risk (classification) | M7 HistGradientBoosting | ROC-AUC / Balanced Acc | 0.768 / 0.716 |

---

## Repository Structure

```
sns-addiction-jmir/
│
├── scripts/                        # End-to-end analysis pipeline
│   ├── 00_make_manifest.py         # Data source manifest
│   ├── 01_build_ema_master.py      # EMA master dataset (17,402 person-days)
│   ├── 02_score_survey.py          # BSMAS / SMDS / CES-DR scoring
│   ├── 03_merge_survey_ema.py      # Survey–EMA linkage
│   ├── 04_make_features.py         # Passive sensing feature engineering
│   ├── 05_descriptive_tables.py    # Table 1 (participant characteristics)
│   ├── 06_main_statistical_models.py
│   ├── 07_mixed_effects_models.py  # Same-day & lagged mixed-effects
│   ├── 08_prediction_models.py     # Nested CV · M0–M8 model sets
│   ├── 09_make_figures.py          # Figures 1–7
│   ├── 10_export_manuscript_tables.py
│   ├── 11_sensitivity_analyses.py
│   ├── 12_prediction_diagnostics.py
│   ├── 13_prediction_threshold_elasticnet.py
│   ├── 14_acceptance_oriented_outputs.py
│   └── 99_run_all.py               # Full pipeline runner
│
├── src/
│   ├── __init__.py
│   └── jmir_pipeline.py            # Core pipeline module
│
├── tests/
│   ├── test_ema_preprocess.py
│   ├── test_feature_engineering.py
│   ├── test_prediction_no_leakage.py
│   ├── test_reliability_and_sensitivity_outputs.py
│   └── test_scoring.py
│
├── config/
│   └── analysis_config.yaml        # Cohort thresholds, feature definitions
│
├── outputs/
│   ├── figures/                    # Figures 1–7 + calibration plot
│   ├── tables/                     # Tables 1–6 + sensitivity analyses
│   ├── models/                     # OOF predictions, permutation importance,
│   │                               #   bootstrap CIs, coefficient stability
│   ├── manuscript_tables/          # Camera-ready Tables 1–6
│   ├── qc/                         # Data inventory, IRB renders, scoring QC
│   └── jmir_acceptance_package/    # STROBE / TRIPOD-AI / PROBAST checklists,
│                                   #   cover letter, administrative checklist
│
├── data/                           # ※ Not tracked — IRB-protected participant data
│   ├── raw/
│   ├── interim/                    # ema_master_daily, survey_scored, merged_day_level
│   └── processed/                  # day_features, person_features, prediction_dataset
│
├── analysis_EMA_comprehensive.ipynb
├── requirements_jmir_pipeline.txt
└── .gitignore
```

---

## Pipeline Flow

```
[Raw EMA xlsx]  [Survey .sav]
      │                │
  01_build_ema     02_score_survey
      │                │
      └────────────────┘
           03_merge
               │
          04_features  ←─ passive sensing (app / call / location)
               │
    ┌──────────┼──────────┐
    │          │          │
  05_desc   06_stats   07_lme
  (Table 1) (Table 3)  (Table 5)
               │
          08_predict   ←─ nested CV · M0–M8 · ElasticNet / RF / HGB
          (Table 6)
               │
     09_figures + 10_export + 11_sensitivity
```

---

## Scales & Features

**Outcome measures**
- BSMAS (Bergen Social Media Addiction Scale) — 6 items
- SMDS (Social Media Disorder Scale) — 9 items
- CES-DR (Depression) — covariate

**Passive sensing feature groups**
- App usage: daily SNS screen time, session count, diversity index
- Call logs: call frequency, duration, social network size
- Location: radius of gyration, entropy, home dwell time

---

## Ethics

IRB approved — 미래도전연구 용인세브란스병원 (계획변경 포함).  
Participant data not publicly shared per IRB agreement.

---

## Contact

Minjoo · Hanyang University · minjoo77@hanyang.ac.kr
