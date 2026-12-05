# Disparities in Mortgage Approval Rates: 2025 HMDA, Arlington, Alexandria, Reston Division

Analysis of 2025 Home Mortgage Disclosure Act (HMDA) data for the Arlington, Alexandria, Reston metropolitan division (MSA/MD 11694), cleaned in Python and visualized in Tableau.

**Live dashboard:** [Tableau Public](https://public.tableau.com/app/profile/atklit.ejigu/viz/2025ApprovalDiparity)

![Dashboard: race and income](outputs/figures/dashboard_income.png)
![Dashboard: race and age](outputs/figures/dashboard_age.png)

**Write-up:** [Mortgage Approval Disparities: 2025 HMDA Evidence (PDF)](docs/HMDA_2025_Approval_Disparities_Writeup.pdf)

## Question

How do mortgage approval rates differ by race and ethnicity, and does the gap remain within the same income and age groups?

## Data

* Source: FFIEC HMDA Data Browser, 2025, MSA/MD 11694, action taken 1, 2 and 3 (originated, approved not accepted, denied)
* 89,928 applications
* Core sample: home purchase, first lien, principal residence (35,040 applications)

## Method

1. Downloaded the raw file and kept it unchanged
2. Inspected columns, HMDA special codes ("Exempt", "NA") and duplicates
3. Cleaned in pandas: readable labels, outcome flags, income in dollars, grouped income, debt to income, loan to value, race and ethnicity (Hispanic of any race shown as Hispanic or Latino) and county names
4. Checked row counts and saved summary tables
5. Built a two page Tableau dashboard (by income and by age) with a switch between all applications and the core sample

Approval rate = (originated + approved not accepted) / applications

## Key findings (core sample)

| Group | Approval rate | Denial rate |
|---|---|---|
| White | 95.5% | 4.5% |
| Asian | 91.5% | 8.5% |
| Hispanic or Latino | 87.8% | 12.2% |
| Black | 84.4% | 15.6% |

* Black applicants had the lowest approval rate in every income group and every age group.
* Applicants earning under $75K were approved 71.9% of the time, compared with about 95% above $150K.
* Black applicants earning over $250K were approved less often (88.3%) than White applicants earning $75K to $150K (95.3%).
* Age matters less than income: approval ranged from 89.0% (under 25) to 95.0% (75 and over).

## Limitations

Public HMDA data excludes credit scores and other underwriting details, so these results show differences in outcomes, not proof of discrimination. Cells with fewer than 30 applications are hidden in the age heatmap.

## Project structure

```
HMDA_2025_Tableau_Project/
  data/raw/          raw HMDA file (not tracked in Git)
  data/processed/    cleaned file (not tracked in Git)
  notebooks/         HMDA_2025_Data_Preparation.ipynb
  outputs/tables/    summary tables
  README.md
```

## How to reproduce

1. Download the data from the FFIEC HMDA Data Browser with the filters above, or run the download cell in the notebook
2. Run `notebooks/HMDA_2025_Data_Preparation.ipynb` from top to bottom
3. Connect Tableau to `data/processed/HMDA_2025_MSA_11694_Clean.csv`

## Tools

Python (pandas, NumPy), Jupyter, Tableau Public

## Related project

[How Much of the Mortgage Approval Gap Do Underwriting Factors Explain?](https://github.com/atklitejigu/hmda-2025-approval-model) fits logistic regression models to the same 2025 data and finds that income, debt to income, loan to value and loan type explain about 44% of the Black and White approval gap. [Live app](https://hmda-2025-approval-model.streamlit.app).
