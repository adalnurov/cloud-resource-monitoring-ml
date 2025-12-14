# Cloud Resource Monitoring and Auto-Healing Using Machine Learning

## Project Overview
This project implements a machine learning-based approach to monitor cloud resource
usage and predict CPU overload conditions. The goal is to demonstrate how ML models
can support proactive cloud monitoring and auto-healing mechanisms.

The project follows a complete ML pipeline including data preprocessing, exploratory
data analysis (EDA), model training, evaluation, and result analysis.

---

## Dataset
The dataset contains system and server performance metrics, including CPU usage
statistics collected over time.

Key features used in this project:
- cpu_user
- cpu_system
- cpu_idle
- cpu_iowait
- cpu_total

A binary target variable `overload` was created:
- 1 — CPU overload (cpu_total > 80%)
- 0 — normal operation

The original dataset is stored in `data/raw/`, and the cleaned dataset is stored in
`data/cleaned/`.

---

## Machine Learning Models
Two machine learning models were implemented:

1. **Logistic Regression (Baseline Model)**
   - Simple and interpretable
   - Used as a performance baseline

2. **Random Forest (Improved Model)**
   - Captures non-linear relationships
   - Achieved better performance across all evaluation metrics

---

## Evaluation Metrics
Due to class imbalance, the following metrics were used:
- Accuracy
- F1-score
- ROC-AUC
- Confusion Matrix

Random Forest outperformed Logistic Regression, especially in terms of F1-score
and ROC-AUC.

---

## Project Structure
