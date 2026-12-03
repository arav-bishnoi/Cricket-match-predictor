# CricketPredict ML

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Overview

CricketPredict ML is a machine learning project designed to predict cricket match outcomes using historical match data, team performance, player statistics, venue characteristics, and toss information.

The system aims to generate reliable winning probabilities immediately after the toss and before the first ball is bowled.

The project initially focuses on the Indian Premier League (IPL), with plans to expand into international T20, ODI, and Test cricket.

## Objectives

- Maximize predictive accuracy on unseen matches.
- Generate reliable and well-calibrated winning probabilities.
- Minimize overfitting and prevent data leakage.
- Develop meaningful features from historical cricket data.
- Compare statistical and machine learning algorithms.
- Evaluate model performance using chronological validation.
- Test predictions against real-world upcoming cricket matches.
- Build a scalable and reusable prediction pipeline across cricket formats.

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

All predictive features must be constructed exclusively from information available at the prediction cutoff.

## Machine Learning Approach

The project will experiment with multiple statistical and machine learning algorithms.

### Baseline Models

- Random probability baseline
- Historical win-rate predictor
- Elo rating system
- Logistic Regression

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

The final test dataset will remain separate from model training, hyperparameter tuning, and probability calibration.

## Project Structure

    cricket-match-predictor/
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    │   ├── 01_data_exploration.ipynb
    │   ├── 02_data_preprocessing.ipynb
    │   ├── 03_feature_engineering.ipynb
    │   ├── 04_exploratory_analysis.ipynb
    │   ├── 05_baseline_model.ipynb
    │   ├── 06_advanced_models.ipynb
    │   ├── 07_model_optimization.ipynb
    │   └── 08_model_evaluation.ipynb
    ├── src/
    ├── models/
    ├── predictions/
    ├── .gitignore
    ├── requirements.txt
    └── README.md

## Installation

### 1. Clone the repository

    git clone https://github.com/YOUR_USERNAME/cricket-match-predictor.git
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

Download the IPL JSON dataset from Cricsheet and extract it into the `data/raw/` directory.

### 6. Start development

Open the repository in VS Code, select the virtual environment as the Python interpreter and Jupyter kernel, and open the notebooks in the `notebooks/` directory.

## Development Roadmap

- [x] Define project objectives and scope
- [x] Select primary data source
- [x] Dataset collection
- [x] Data exploration
- [ ] Data cleaning and preprocessing
- [ ] Feature engineering
- [ ] Exploratory data analysis
- [ ] Baseline model development
- [ ] Advanced model development
- [ ] Hyperparameter optimization
- [ ] Probability calibration
- [ ] Final model evaluation
- [ ] Historical match simulation
- [ ] Real-world match prediction
- [ ] Prediction interface development
- [ ] International cricket expansion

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

Predictions will be recorded before the match begins and subsequently compared against actual outcomes.

This will allow the system to be evaluated under genuine real-world conditions.

## Results

Model development is currently in progress. Performance metrics, experiment comparisons, calibration results, and real-world prediction records will be published as development progresses.

## Disclaimer

This project is developed for educational, research, and experimental purposes. Cricket outcomes are inherently uncertain, and model predictions do not guarantee actual match results. This project is not intended for betting or gambling purposes.

## Acknowledgements

- Cricsheet — Historical cricket datasets
- Scikit-learn — Machine learning tools
- The Python open-source community

---

**Project Status:** Under Development