# CricketPredict ML — Probabilistic Forecasting of Cricket Match Outcomes

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Overview

CricketPredict ML is an independent educational and quantitative research project investigating statistical learning and probabilistic forecasting under uncertainty. Cricket serves as a real-world experimental domain for studying predictive accuracy, calibration, temporal generalization, and model robustness.

The project aims to estimate team winning probabilities immediately after the toss and before the first ball, using only information available at that prediction cutoff. It initially focuses on the Indian Premier League (IPL), with potential expansion to international T20, ODI, and Test cricket.

**Current status:** Match-level data exploration and preprocessing are complete. Data warehouse development, feature engineering, and model experiments are planned next. No predictive performance results are available yet.

## Objectives

- Improve out-of-sample predictive accuracy and probability quality relative to simple baselines.
- Generate reliable and well-calibrated winning probabilities.
- Minimize overfitting and prevent data leakage.
- Develop meaningful features from historical cricket data.
- Compare statistical and machine learning algorithms.
- Evaluate model performance using chronological validation.
- Test predictions against real-world upcoming cricket matches.
- Build a reproducible, reusable forecasting pipeline across cricket formats.
- Investigate Bayesian statistical models, feature contributions, uncertainty, and distribution shifts.
- Publish a quantitative research report documenting methods, results, and limitations.

## Project Scope

| Parameter | Description |
|---|---|
| Initial competition | Indian Premier League (IPL) |
| Match format | T20 |
| Prediction stage | After toss, before the first ball |
| Learning type | Supervised learning |
| Problem type | Binary classification for decisive matches |
| Output | Team winning probabilities |
| Primary dataset | Cricsheet |
| Development environment | VS Code and Jupyter Notebook |

## Dataset

The primary dataset is sourced from [Cricsheet](https://cricsheet.org/), an open cricket data initiative providing structured historical ball-by-ball match data.

The project uses JSON-formatted match data containing information such as:

- Match dates and venues
- Participating teams
- Playing XI, where available
- Toss winners and decisions
- Match outcomes
- Batting and bowling statistics
- Innings, overs, and deliveries

### Current dataset snapshot

| Property | Value |
|---|---:|
| Historical coverage | 2008–2026 |
| Extracted matches | 1,243 |
| Decisive matches available for modelling | 1,234 |
| No-result matches retained separately | 9 |
| Recovered eliminator winners | 16 |
| Standardized franchises | 15 |
| Standardized venues | 37 |

Preprocessing includes date and season normalization, franchise and venue alias consolidation, deterministic city recovery, final-winner reconstruction, consistent team ordering, chronological sorting, and binary target creation. Saved notebook outputs confirm that integrity and export checks passed.

| Generated file | Purpose | Shape |
|---|---|---|
| `matches_extracted.csv` | Extracted match metadata | 1,243 × 12 |
| `matches_cleaned.csv` | Complete cleaned match history | 1,243 × 17 |
| `matches_model.csv` | Decisive matches with binary labels | 1,234 × 18 |
| `matches_no_result.csv` | Separately retained no-result matches | 9 × 17 |

Historical ball-by-ball information will be used to construct predictive features for subsequent matches.

Raw datasets are not included in this repository and can be downloaded from the official source.

**Dataset source:** https://cricsheet.org/downloads/

## Planned Feature Engineering

### Match Features

- Participating teams
- Match venue
- Toss winner
- Toss decision
- Home advantage
- Host country and neutral-venue indicators

### Historical Team Features

- Recent team form
- Historical win rates
- Head-to-head performance
- Venue-specific performance
- Team Elo ratings
- Recent batting and bowling performance

### Player Features

- Playing XI strength
- Individual player form
- Historical batting performance
- Historical bowling performance
- Batting depth
- Opposition-specific performance
- Player performance at specific venues

All predictive features must be constructed exclusively from information available at the prediction cutoff. Until reliable match timestamps are available, historical aggregates will use only matches from strictly earlier dates. Current-match outcomes and delivery statistics are excluded from the feature set.

## Machine Learning Approach

The project will experiment with multiple statistical and machine learning algorithms.

### Baseline Models

- Constant 50% probability baseline
- Historical win-rate predictor
- Elo rating system
- Logistic Regression

### Bayesian Statistical Models (Planned)

- Bayesian Bradley–Terry or hierarchical logistic models for relative team strength.
- Partial pooling and uncertainty estimates for teams with limited historical observations.
- Sequential or time-varying strength estimates, subject to empirical validation.
- Posterior predictive checks and comparisons with non-Bayesian baselines.

### Advanced Models

- Decision Tree
- Random Forest
- Support Vector Machine
- XGBoost
- LightGBM
- CatBoost
- Ensemble learning

Final model selection will be based on out-of-sample performance, probability calibration, and robustness rather than training accuracy alone.

## Model Evaluation

The following metrics will be used to evaluate model performance:

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Reliability of positive classifications |
| Recall | Positive classification coverage |
| F1 Score | Balance between precision and recall |
| ROC-AUC | Discriminative performance |
| Log Loss | Probability prediction quality |
| Brier Score | Probability prediction error |
| Calibration Curve | Probability reliability |

The project will use chronological dataset splitting and walk-forward validation to simulate real-world prediction conditions.

The final test dataset will remain separate from model training, hyperparameter tuning, and probability calibration. Log loss is the proposed primary selection metric, with Brier score and accuracy as complementary measures. The initial binary model estimates win probabilities conditional on a decisive outcome; it does not forecast abandonment.

### Probability Calibration and Statistical Validation (Planned)

- Compare uncalibrated probabilities with Platt (sigmoid) scaling and isotonic regression, fitted on temporally separate calibration data.
- Evaluate reliability diagrams, log loss, and Brier score before and after calibration.
- Conduct feature-group ablation studies using identical temporal evaluation splits.
- Estimate bootstrap confidence intervals and paired differences between models, accounting for temporal dependence where feasible.
- Examine performance across seasons, venues, and overseas tournaments, and test sensitivity to historical windows, rating assumptions, and hyperparameters.
- Report negative results and limitations alongside improvements; avoid selecting models using final test outcomes.

## Reproducible Research and Engineering (Planned)

The notebook-based workflow will gradually transition into reusable Python modules and a reproducible end-to-end system. Planned components include DuckDB and SQL for structured match and delivery data, pytest for validation and leakage checks, MLflow for experiment tracking, FastAPI for research inference, Docker for reproducible environments, and GitHub Actions for automated checks, where appropriate.

A quantitative research report will document the dataset, modelling assumptions, validation protocol, experiment comparisons, calibration, robustness, and limitations.

## Project Structure

Current core structure (generated datasets are local artifacts):

```text
cricket-match-predictor/
├── data/
│   ├── raw/
│   │   └── ipl/
│   └── processed/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   └── 02_data_preprocessing.ipynb
├── src/
├── models/
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

Additional pipeline modules, tests, configurations, experiment artifacts, and research reports will be introduced as development progresses.

## Installation

### 1. Clone the repository

    git clone https://github.com/arav-bishnoi/cricket-match-predictor.git
    cd cricket-match-predictor

### 2. Create a virtual environment

    python3 -m venv .venv

### 3. Activate the virtual environment

Linux/macOS:

    source .venv/bin/activate

Windows:

    .venv\Scripts\activate

### 4. Install dependencies

    pip install -r requirements.txt

### 5. Download the dataset

Download the IPL JSON dataset from Cricsheet and extract it into the `data/raw/ipl/` directory.

### 6. Start development

Open the repository in VS Code, select the virtual environment as the Python interpreter and Jupyter kernel, and open the notebooks in the `notebooks/` directory.

## Development Roadmap

- [x] Phase 1 — Dataset collection and exploration
- [x] Phase 2 — Data cleaning and preprocessing
- [ ] Phase 3 — Data warehouse and extraction pipeline
- [ ] Phase 4 — Exploratory statistical analysis
- [ ] Phase 5 — Advanced feature engineering
- [ ] Phase 6 — Statistical baseline models
- [ ] Phase 7 — Bayesian statistical modelling
- [ ] Phase 8 — Advanced machine learning
- [ ] Phase 9 — Hyperparameter optimization
- [ ] Phase 10 — Feature ablation studies
- [ ] Phase 11 — Probability calibration
- [ ] Phase 12 — Statistical model comparisons
- [ ] Phase 13 — Robustness and sensitivity analysis
- [ ] Phase 14 — Final model selection and held-out evaluation
- [ ] Phase 15 — Production engineering
- [ ] Phase 16 — Quantitative research report
- [ ] Phase 17 — Real-world forecasting

## Future Expansion

| Version | Scope |
|---|---|
| V1.0 | IPL match prediction |
| V1.5 | Advanced IPL prediction and model optimization |
| V2.0 | International T20 prediction |
| V3.0 | ODI match prediction |
| V4.0 | Test match prediction |
| V5.0 | Unified multi-format cricket prediction system |

## Real-World Validation

Once the initial model is developed and evaluated, predictions will be generated for upcoming cricket matches immediately after the toss.

Predictions will be recorded before the match begins and subsequently compared against actual outcomes. Forecasts will be timestamped and retained without retrospective editing to support prospective evaluation.

This will allow the system to be evaluated under genuine real-world conditions.

## Results

Data preparation is complete; model development and evaluation have not yet begun. Performance metrics, experiment comparisons, calibration results, and real-world prediction records will be published as development progresses.

## Research Purpose and Disclaimer

This project is developed solely for educational, scientific research, and experimental purposes. Cricket is used as a domain for studying statistical learning, probabilistic forecasting, and uncertainty. The project is not designed or intended for gambling, sports betting, or wagering. Cricket outcomes are inherently uncertain, and experimental forecasts do not guarantee actual results.

## Acknowledgements

- Cricsheet — Historical cricket datasets
- Scikit-learn — Machine learning tools
- The Python open-source community

---

**Project Status:** Under Development — Phase 2 complete; Phase 3 next.