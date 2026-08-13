# AFL Risk and Pricing Analysis

## Project Overview

This project investigates whether historical AFL team performance
provides additional information for predicting match outcomes beyond
the information contained in betting-market prices.

The analysis was developed as part of a data science case study
motivated by a Risk & Pricing Data Scientist role.

## Data Sources

Two public AFL data sources were used.

1. Historical AFL Results and Odds Data — AusSportsBetting
2. AFL Stats — Kaggle (stoney71)

The data includes historical AFL match results, team and player
information, match statistics and betting-market odds.

## Modelling

The target variable represents whether the home team won the match.

Three feature configurations were compared:

- Performance only
- Market only
- Performance + market

Two machine learning algorithms were evaluated:

- Logistic Regression
- Gradient Boosting

Matches from 2012–2022 were used for training and matches from
2023–2025 were used for testing.

## Evaluation

Models were evaluated using:

- Accuracy
- ROC-AUC
- Log Loss
- Brier Score
- Probability calibration

The results showed that betting-market information provided stronger
predictive performance than the recent-form variables alone. Combining
the two sources produced limited additional improvement across the
probability-based metrics.

## Notebook

The Jupyter Notebook contains the complete workflow, including:

- Data loading and validation
- Data cleaning
- Team-name harmonisation
- Feature engineering
- Market probability construction
- Dataset integration
- Time-based train/test splitting
- Logistic Regression
- Gradient Boosting
- Model evaluation
- Probability calibration

## Data Availability

The datasets are publicly available from AusSportsBetting and Kaggle.
