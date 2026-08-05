# Project 4 — Unemployment in India: Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.2-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

An exploratory analysis of regional and temporal unemployment trends in
India, centered on quantifying the impact of the COVID-19 pandemic and
2020 lockdown on state-level unemployment rates.

## 📌 Problem Statement

Unemployment rate is one of the most closely watched macroeconomic
indicators, and the COVID-19 lockdown produced one of the sharpest labour
market shocks in recent Indian history. This project explores *where*
(which states/regions) and *when* (which months) that impact was
concentrated, and how the recovery unfolded.

## 🎯 What This Notebook Does

1. Loads and cleans the dataset — null checks, duplicate removal, date
   type conversion, group-wise median imputation for a small number of
   missing Labour Participation Rate values.
2. **Region-wise EDA**: average unemployment rate per state.
3. **Bar chart**: top 10 states by average unemployment rate.
4. **Month-wise trend**: all-India average unemployment rate over time,
   with the COVID-19 lockdown window highlighted.
5. **Time-series line chart**: unemployment rate over time for 5 major
   states (Maharashtra, Delhi, Uttar Pradesh, Tamil Nadu, Kerala).
6. **Correlation heatmap**: Unemployment Rate vs. Estimated Employed vs.
   Labour Participation Rate.
7. **Pre-COVID vs. COVID-shock vs. post-COVID recovery comparison**:
   the dataset is split into three time periods and mean rates are
   compared across all three.
8. Markdown observations after every chart, explaining what the data
   shows.

## 📂 Repository Structure

```
project-4-unemployment-in-india-eda/
├── notebook.ipynb          # Full, executed, end-to-end walkthrough
├── data/
│   └── unemployment_in_india.csv
├── requirements.txt
└── README.md
```

## 📊 Dataset

`data/unemployment_in_india.csv` is a **synthetically generated**,
monthly, state-wise dataset (Jan 2019 – Jun 2021) covering 20 major
Indian states/UTs across Rural and Urban areas — structured after the
public Kaggle
["Unemployment in India"](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)
dataset (`Region`, `Date`, `Area`, `Estimated Unemployment Rate (%)`,
`Estimated Employed`, `Estimated Labour Participation Rate (%)`), built
to carry the same well-documented real-world pattern: a sharp
unemployment spike during the Apr-Jun 2020 lockdown followed by a
gradual recovery.

**Want to run this against the real dataset?** Download it from Kaggle
(free account required), place the CSV in `data/`, and update the
`pd.read_csv(...)` path and column names in Section 1 if they differ
slightly from this version — the rest of the analysis pipeline works
unchanged.

## ✅ Key Findings

| Period | Avg Unemployment Rate |
|---|---|
| Pre-COVID (Jan 2019 – Feb 2020) | baseline |
| COVID Shock (Mar – Jun 2020) | **+192% vs. pre-COVID baseline** |
| Post-COVID Recovery (Jul 2020 – Jun 2021) | +38% vs. pre-COVID baseline (partial recovery) |

The all-India and per-state trends both show a sharp, unmistakable spike
starting March 2020, peaking around April–May 2020, with a gradual —
but incomplete — recovery over the following year.

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/decodelabs_data_science.git
cd decodelabs_data_science/project-4-unemployment-in-india-eda
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## 🛠️ Tech Stack

`Python` · `Pandas` · `Matplotlib` · `Seaborn` · `Jupyter`

## 🔑 Key Skills Demonstrated

Time-series EDA, region-wise aggregation, date/period-based data
segmentation, correlation analysis, before/after event-impact
comparison, narrative-driven (markdown + chart) notebook storytelling.

---
Part of the **DecodeLabs Data Science Industrial Training Kit — 2026 Batch**.
