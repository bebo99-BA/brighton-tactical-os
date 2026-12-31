# ⚽ Brighton Tactical OS

**Predictive and prescriptive analytics for team selection at Brighton & Hove Albion (2026/27)**

Who should start the next match, in which formation, and what are the risks? This project takes player statistics and workload logs through data quality checks, forecasting and optimisation to a recommended XI and an interactive dashboard.

Built as a group project for **BUA 305 Prescriptive Analytics**, Egyptian Russian University. It is an academic project and is not affiliated with Brighton & Hove Albion FC.

> ⚠️ **The GPS, wellness and injury data are not Brighton measurements.** 2026/27 logs are SoccerMon data (Norwegian elite women’s football, 2020–21) relabelled with Brighton player names. 2024/25 and 2025/26 logs are synthetic. Do not read any result as a statement about a real player’s health.

## Features

- **Data governance:** provenance, data dictionary, validity checks and issue log
- **Workload monitoring:** ACWR, training load and readiness trends, human-review shortlist
- **Injury-window classifier:** leave-one-season-out validation and a leakage audit
- **Forecasts:** next readiness score and daily workload
- **Lineup optimisation:** Hungarian algorithm across candidate formations
- **Planning:** scenarios, sensitivity analysis and a greedy rotation schedule
- **Dashboard:** single-file HTML app with pitch view, player radar and what-if controls

## Results

| Metric | Value |
|---|---|
| Selected model | Random forest |
| Test PR-AUC (baseline 0.009) | 0.116 |
| Test ROC-AUC | 0.806 |
| Injury windows caught by flagging the riskiest 10% of days | 54% |
| Recommended formation (vs Panathinaikos, 17 Dec 2026) | 3-4-3 |

## Tech stack

Python · pandas · NumPy · scikit-learn · SciPy · Matplotlib · openpyxl · React · Tailwind CSS

## Repository structure

```
├── notebooks/team_selection_analysis.ipynb
├── dashboard/index.html
├── data/
└── README.md
```

## Getting started

**Dashboard:** open `dashboard/index.html` in a browser (needs internet to load its libraries).

**Notebook:** open it in Google Colab or Jupyter, provide the three season workbooks, and run all cells.

```bash
pip install pandas numpy scikit-learn scipy matplotlib openpyxl jupyter
```

## Limitations

- The model trains on synthetic data derived from the 2026/27 source, so its scores do not show real-world injury prediction.
- Only 37 positive cases are in the test season.
- Attack and defence ratings and optimiser weights are modelling assumptions.
- 7 of the 11 recommended starters had no recorded load in the previous 7 days.
- The rotation plan is a heuristic, not a global optimum.
- Final selection belongs to coaching and medical staff.

## Data sources

- Match and player statistics: [FBref](https://fbref.com), 11v11.com and official club line-ups
- Workload and wellness: SoccerMon (Simula), CC BY 4.0

## Author

**Ahmed Mahmoud Ahmed (Bebo)** · [@bebo99-BA](https://github.com/bebo99-BA)
