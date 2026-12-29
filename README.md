# 🏥 30-Day Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 2)

## A Multivariable GEE Analysis of Patient and Encounter Characteristics Across 100,114 Inpatient Encounters from 130 US Hospitals

This project builds on [Part 1](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1), which tested each factor on its own. Part 2 puts them into one model to see which still matter.

- **Overall 30-Day Readmission Rate:** `11.34%`
- **Factors in the Model:** `30`
- **Still Significant After Adjustment:** `14` (`Holm-adjusted`)
- **Part 1 Findings:** `11 supported`, `3 partly supported`, `9 not supported`
- **Encounters Modelled:** `100,111` from `70,436` patients (3 rows with missing gender removed)
- **Tools:** Python (`pandas`, `NumPy`, `Matplotlib`, `Statsmodels`) in Jupyter Notebook
- **Data Source:** [UCI Machine Learning Repository — Diabetes 130-US Hospitals (1999–2008)](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

<img width="1021" height="551" alt="part2_inpatient_before_after" src="https://github.com/user-attachments/assets/a781d41b-8052-4d47-b685-a791cafd6e03" />

## Business Problem
Factors linked to 30-day readmission often overlap. A patient with many previous admissions may also have more emergency visits and diagnoses. Looking at one factor at a time cannot show which of them still matter once the others are considered.

## Project Objective
To find which clinical, demographic and healthcare-use factors remain associated with 30-day readmission after adjusting for each other, using multivariable Generalized Estimating Equations (GEE) to account for repeat visits.

### What the Labels Mean
All three apply to factors that were significant in Part 1.

| Label | Meaning in Part 2 |
|---|---|
| **Supported** | Still significant, and the category highlighted in Part 1 still clearly differs in the same direction |
| **Partly supported** | Still significant, but that category no longer clearly differs |
| **Not supported** | The factor is no longer significant |

### Key Findings
1. **Previous Inpatient Admissions (Supported):** `5 or more` versus `none` went from **OR 6.25** to **5.01** (95% CI 4.47–5.62) after adjustment.
2. **Discharge Destination (Supported):** Compared with `home`, `psychiatric units` (**OR 5.88**) and `rehabilitation facilities` (**OR 3.79**) remain much higher, almost unchanged from Part 1.
3. **Previous Emergency Visits (Supported, but weaker):** `4 visits` versus `none` fell from **OR 3.77** to **2.10**.
4. **Number of Diagnoses (Supported):** `7–8` and `9 or more` versus `1–3` have **OR 1.35** and **1.34**.
5. **Number of Medications (Not supported):** A Part 1 top-five factor that was no longer significant after adjustment (Holm `p = 0.203`).

- **Also supported (7):** `insulin`, `secondary diagnosis`, `additional diagnosis`, `diabetes medication prescribed`, `A1C result`, `metformin` and `age group`.
- **Partly supported (3):** `primary diagnosis`, `admission source` and `payer`.
- **Not supported (9):** `number of medications`, `length of stay`, `outpatient visits`, `max glucose serum result`, `lab procedures`, `change in diabetes medication`, `number of procedures`, `race` and `admission type`.
- **Not significant in either part (7):** `gender`, `repaglinide`, `glipizide`, `pioglitazone`, `glimepiride`, `rosiglitazone` and `glyburide`.

<img width="1381" height="819" alt="part2_adjusted_odds_ranking" src="https://github.com/user-attachments/assets/694fb9ad-4c76-4862-8bd7-dfae58d8605d" />
*Note: only significant factors and categories with at least 100 encounters and a 95% CI excluding 1 are ranked. Each OR uses its own reference group, so comparisons across factors are a guide only.*

## Project Files
1. **Full Project Report (PDF):** 40-page report with tables and charts — [View File](Diabetes_Readmission_Analysis_Report_Part2.pdf)
2. **Jupyter Notebook (`.ipynb`):** Multivariable GEE code and results — [View File](Diabetes_Readmission_Analysis_Code_Part2.ipynb)
3. **Cleaned Data (`.csv`):** Prepared in Part 1 — [View File](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1/blob/main/cleaned_diabetic_data.csv)

<details>
<summary>Methodology</summary>

- **Data:** Used the cleaned dataset from Part 1, where all cleaning steps are documented.
- **Variables:** The same 30 categorical factors and reference categories as Part 1.
- **Model:** One multivariable GEE (binomial family, logit link), grouped by `patient_nbr`, with an independence working correlation and robust standard errors.
- **Testing:** One Wald test per factor, then **Holm correction** across the 30 factors.
- **Interpretation:** Results are associations at the encounter level, not the risk for an individual patient.

</details>

<details>
<summary>Recommendations</summary>

These follow the Part 1 recommendations and show whether each still holds.

1. **Previous Inpatient Admissions (keep):** Record admissions in the past year. Start discharge planning early, consider a case manager, and book follow-up before discharge.
2. **Discharge Destination (keep):** Use a written hand-over to each receiving service and review returns from rehabilitation, psychiatric and other inpatient settings.
3. **Previous Emergency Visits (keep):** Flag repeat emergency users, find out why they return, and link them to outpatient care.
4. **Number of Diagnoses (keep):** Coordinate care across conditions with one discharge plan.
5. **Number of Medications (not carried forward as a risk flag):** Medication reconciliation remains good routine care.

For all recommendations, see the [PDF report](Diabetes_Readmission_Analysis_Report_Part2.pdf), pages 33–37.

</details>

<details>
<summary>Limitations</summary>

- **Association only:** Adjustment does not prove cause and effect.
- **Unmeasured factors:** Illness severity and social support, for example, cannot be adjusted for.
- **Overlapping factors:** The diabetes medication variables share information, so read their odds ratios together.
- **Not significant is not proof of no link.**
- **No interactions** between factors were tested.
- **Old, US data:** 1999–2008 data may not reflect current care or other countries, including Nigeria.

</details>

<details>
<summary>Next Steps</summary>

- **Readmission prediction:** Build and test a model, such as logistic regression, on unseen patients.
- **Sensitivity checks:** Test sensible interactions and another working correlation structure.
- **Power BI dashboard:** Put readmission rates, adjusted findings and recommendations on one screen.

</details>

## Contact
**Nrs Umar Ramadan** — Healthcare Data Analyst | Registered Nurse
- **Email:** [umarramadan206@gmail.com](mailto:umarramadan206@gmail.com)
- **LinkedIn:** [Umar Ramadan](https://www.linkedin.com/in/umar-ramadan-b11a1a445)
