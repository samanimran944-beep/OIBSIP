# Project 3 — Iris Flower Classification

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![scikit--learn](https://img.shields.io/badge/scikit--learn-1.5-F7931E?logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A classic multi-class classification problem: predicting the species of
an Iris flower (Setosa, Versicolor, Virginica) from four physical
measurements, with a head-to-head comparison of four different
classification algorithms.

## 📌 Problem Statement

Given sepal length, sepal width, petal length, and petal width, predict
which of the three Iris species a flower belongs to. This project builds
and compares multiple classifiers, identifies the most discriminative
features, and selects a best-performing model with justification.

## 🎯 What This Notebook Does

1. Loads the Iris dataset directly from `sklearn.datasets.load_iris()`.
2. **EDA**: shape, dtypes, null-value check, descriptive statistics,
   class balance.
3. **Visualisations**: full pairplot (feature relationships by species)
   and per-feature box plots.
4. **Feature selection discussion**: identifies petal length and petal
   width as the most discriminative features, backed by correlation
   analysis and later confirmed by Random Forest feature importances.
5. **80/20 stratified train/test split**.
6. Trains **4 classifiers**: Logistic Regression, K-Nearest Neighbours,
   Decision Tree, and Random Forest.
7. **Evaluates** each with accuracy, confusion matrix, and a full
   precision/recall/F1 classification report.
8. **Declares the best model** with justification.

## 📂 Repository Structure

```
project-3-iris-flower-classification/
├── notebook.ipynb          # Full, executed, end-to-end walkthrough
├── data/
│   └── iris.csv             # Exported copy of sklearn's Iris dataset
├── requirements.txt
└── README.md
```

## 📊 Dataset

The classic **Iris dataset** (Fisher, 1936) — 150 samples, 3 perfectly
balanced classes (50 each), 4 numeric features, zero missing values.
Loaded directly via `sklearn.datasets.load_iris()`; also exported to
`data/iris.csv` for convenience/reproducibility.

## ✅ Results

| Model | Test Accuracy |
|---|---|
| Logistic Regression | 0.933 |
| K-Nearest Neighbours | 0.933 |
| Decision Tree | 0.933 |
| **Random Forest** | **0.967** |

**Best model: Random Forest** (96.7% test accuracy). Feature importance
analysis confirms **petal length** and **petal width** jointly account
for ~87% of the model's decision-making — consistent with the EDA, where
these two features showed near-perfect visual separation between
species. Note: given the dataset's simplicity and clean separability,
Logistic Regression is a strong practical alternative — same order of
accuracy, far more interpretable, and cheaper to run in production.

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/decodelabs_data_science.git
cd decodelabs_data_science/project-3-iris-flower-classification
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## 🛠️ Tech Stack

`Python` · `Pandas` · `scikit-learn` · `Matplotlib` · `Seaborn` · `Jupyter`

## 🔑 Key Skills Demonstrated

EDA and descriptive statistics, multi-class classification, feature
importance / discriminative-power analysis, model comparison
methodology, confusion matrix and classification report interpretation.

---
Part of the **DecodeLabs Data Science Industrial Training Kit — 2026 Batch**.
