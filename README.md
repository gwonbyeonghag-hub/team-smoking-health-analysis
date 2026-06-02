# Smoking Status and Health Indicators — Team EDA Project

Team exploratory data analysis examining differences in health examination indicators between smokers and non-smokers.

---

## Project Overview

| Item | Detail |
|---|---|
| Type | Team project (Group 9, 4 members) |
| Duration | 2026-04-28 to 2026-04-29 (2 days) |
| Course | OZ Coding School AI Healthcare course |
| Dataset | `data/smoking_health_data.csv` |
| Tech stack | Python, pandas, NumPy, matplotlib, seaborn, SciPy, scikit-learn |

We explored whether health examination indicators show observable group differences between smokers and non-smokers using hypothesis-driven Exploratory Data Analysis (EDA) and statistical testing.

---

## Dataset

| Item | Detail |
|---|---|
| File | `data/smoking_health_data.csv` |
| Size | 7,000 rows × 18 columns |
| Target | smoking status (0 = non-smoker: 4,429 / 1 = smoker: 2,571) |
| Key variables | hemoglobin, blood pressure, cholesterol, HDL, LDL, triglycerides, BMI, fasting blood glucose, liver enzyme ratio, serum creatinine |

**Missing values:** 4 columns (vision, fasting blood glucose, blood pressure, triglycerides) each had 140 missing values (2.0%). A simple row drop would remove 540 rows (7.7%), so group-mean imputation by smoking status was applied to retain all 7,000 rows.

---

## Analysis Structure

| Hypothesis | Topic | Method | By |
|---|---|---|---|
| H1 | Health risk score distribution by smoking status | Mann-Whitney U test | Team members |
| H2 | Group differences in 6 blood circulation indicators | Welch's t-test, Cohen's d, point-biserial correlation, scatter plots | **Own work** |
| H3 | Obesity and lipid metabolism indicators | t-test, Mann-Whitney U test | Team members |

---

## Team Contributions

This is a team project. Analysis and code contributions were divided across four members.

**Own contribution (H2):**
- Full analysis code for Welch's t-test + Cohen's d effect size
- Point-biserial correlation analysis
- Paired scatter plots with trend line comparison
- Composite blood circulation risk score (standardized sum)
- H2 presentation

H1 and H3 analysis code was written by other team members.

---

## Key Findings

> The following results are observations from this dataset. They do not imply causation and are not intended for medical diagnosis or clinical use.

**H1 — Health Risk Score**

- Risk scores built from 4 indicators (triglycerides, fasting glucose, cholesterol, liver enzyme ratio) categorized using health guideline thresholds.
- Mann-Whitney U test: statistically significant difference in risk score distributions (p < 0.001).
- High-risk rate (score ≥ 5): non-smoker group ~9%, smoker group ~20%.

**H2 — Blood Circulation Indicators (own work)**

| Indicator | Direction | Significance |
|---|---|---|
| Hemoglobin | Higher in smoker group (Cohen's d = 0.91) | Significant |
| HDL cholesterol | Higher in non-smoker group | Significant |
| Triglycerides | Higher in smoker group | Significant |
| LDL cholesterol | Higher in smoker group | Significant |
| Blood pressure | Higher in smoker group | Significant |
| Total cholesterol | Minimal difference between groups | Not significant (Chol/HDL ratio difference was significant) |

5 of 6 indicators showed statistically significant group differences. Hemoglobin had the largest effect size (Cohen's d = 0.91); a higher hemoglobin value is not interpreted as a health improvement in this context.

**H3 — Obesity and Lipid Metabolism**

- Weight, BMI: higher in smoker group (t-test p < 0.05).
- Triglycerides: significant distribution difference (Mann-Whitney U).
- Total cholesterol: minimal group difference; Chol/HDL ratio was significantly higher in the smoker group (7.3% → 14.5%).

---

## Limitations

- This is exploratory analysis (EDA) and does not identify causes of observed differences.
- Potential confounders (age, sex, alcohol use, exercise habits, etc.) were not controlled.
- The three hypotheses were developed independently, leading to partial indicator overlap (triglycerides appears in H1, H2, and H3).
- With n = 7,000, even small practical differences may reach statistical significance.
- Results are not intended for medical diagnosis, clinical decision-making, or personal health decisions.

---

## Repository Structure

```
team-smoking-health-analysis/
├── data/
│   └── smoking_health_data.csv
├── notebook/
│   └── smoking_health_analysis_team.ipynb
└── README.md
```

---

## How to Run

```bash
git clone https://github.com/gwonbyeonghag-hub/team-smoking-health-analysis.git
cd team-smoking-health-analysis
pip install pandas numpy matplotlib seaborn scipy scikit-learn
jupyter notebook notebook/smoking_health_analysis_team.ipynb
```

The notebook is designed for a local Jupyter environment. Korean font rendering is handled automatically (macOS: AppleGothic, Windows: Malgun Gothic, Linux: DejaVu Sans fallback).
