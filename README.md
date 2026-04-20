# ATP Match Prediction Model

This project builds and evaluates machine learning models to predict ATP tennis match outcomes using historical match data.

## Overview

- Data source: TennisMyLife ATP dataset (GitHub)
- Training data: 2000–2025
- Test data: 2026
- Goal: Predict match winner given input of two players, the surface, and indoor/outdoor conditions.

## Models Used

Three models were trained and compared:

- Logistic Regression  
- Random Forest  
- XGBoost  

Final model selected: **XGBoost** based on overall performance.

## Features

The model uses engineered features based on player comparison and match conditions.

### Match Conditions
- Surface (Hard, Grass, Clay, Carpet) — one-hot encoded
- Indoor/Outdoor — encoded

### Player Comparison Features
- `f_rank_diff` — ranking difference
- `f_form_diff` — recent form difference
- `f_upset_diff` — upset tendency
- `f_ht_diff` — height difference
- `f_age_diff` — age difference
- `f_h2h_diff` — head-to-head difference

## Installation

This project is designed to run in a Jupyter Notebook environment.

1. Download the .ipynb notebook file.
2. Download and extract the dataset.
3. Place the extracted data folder in the same directory as the notebook.
