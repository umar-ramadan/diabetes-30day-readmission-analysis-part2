# 🏥 Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 2)

**Post-Hoc Pairwise Comparisons & Holm Multiple-Testing Correction | Python & Clinical Analytics**  
*By Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse*

> **Disclaimer:** Builds on [Part 1](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1) using 100,114 de-identified inpatient encounters across 130 US hospitals (UCI Machine Learning Repository, 1999–2008). Demonstrates post-hoc statistical analysis; does not establish causality or constitute medical advice.

---

## 📌 Executive Summary & Business Problem

Unplanned 30-day hospital readmissions strain bed capacity, increase operational costs, and erode patient satisfaction—damaging a hospital's community reputation, weakening trust, and hurting its ability to attract and retain new patients. While Part 1 identified 26 factors associated with 30-day readmission (**11.34%** overall rate across **100,114 encounters**), an overall Chi-square test on multi-category variables cannot pinpoint *which specific patient groups* drive the difference—and running hundreds of unadjusted comparisons risks false alarms.

Using **Python (pandas, NumPy, SciPy, Matplotlib)**, I conducted **481 pairwise $2 \times 2$ Chi-square comparisons** across **16 multi-group categorical factors** and applied the **Holm correction** ($\alpha = 0.05$) within each factor:
* **36% False-Alarm Reduction:** Only **164 of 481 pairs** remained statistically significant after Holm correction, filtering out **94 apparent differences** (out of 258 unadjusted) that were likely false positives.
* **Clear Operational Targets:** Specific high-risk discharge pathways, insulin dose adjustments, neoplasm comorbidities, and age cohorts emerged as robust drivers, while apparent differences in **race**, **admission type**, and **repaglinide** proved fragile or non-clinical.

---

## 📊 Key Pairwise Findings (After Holm Correction)

| Factor | Part 1 $V$ | Groups | Pairs (Sig. / Total) | Key Post-Hoc Findings (Holm-Adjusted $\alpha = 0.05$) |
|---|---|---|---|---|
| **Discharge destination** | 0.114 | 15 | **62 / 105** (78 unadj.) | **Psychiatric hospital (36.7%)** and **rehabilitation (27.7%)** highest; **other inpatient (20.9%)**, **short-term hospital (16.1%)**, and **SNF (14.7%)** all significantly above **home (9.3%)**. |
| **Insulin regimen** | 0.044 | 4 | **5 / 6** (5 unadj.) | **Decreased (14.1%)** and **increased (13.3%)** doses significantly above **steady (11.3%)** and **no insulin (10.2%)**; up vs. down did not differ. |
| **Age group** | 0.036 | 10 | **26 / 45** (34 unadj.) | **20–30 years (14.3%)** and **70–100 years (11.6%–12.4%)** highest; **50–60 years (9.8%)** lowest among adults; under 20 lowest (1.9%–5.8%). |
| **Additional diagnosis (`diag_3`)** | 0.035 | 10 | **19 / 45** (29 unadj.) | **Neoplasms (14.9%)** highest; `"Not recorded"` (no 3rd diagnosis, **6.4%**) significantly below all 9 clinical categories. |
| **Payer (insurance)** | 0.032 | 14 | **13 / 91** (44 unadj.) | **OG (13.3%)** and **Medicare (12.0%)** significantly above Blue Cross/Blue Shield (9.2%), CP (8.6%), and PO (7.5%). |
| **Primary diagnosis (`diag_1`)** | 0.030 | 9 | **14 / 36** (23 unadj.) | **Diabetes (13.1%)** significantly above all 7 other groups except **injury (12.4%)**; **musculoskeletal (9.5%)** lowest. |
| **Metformin** | 0.026 | 4 | **2 / 6** (3 unadj.) | **No metformin (11.7%)** significantly higher than **steady (9.8%)** and **increased dose (8.2%)**. |
| **Secondary diagnosis (`diag_2`)** | 0.025 | 10 | **9 / 45** (14 unadj.) | **Neoplasms (15.5%)** significantly higher than *every* other diagnosis group (all 9 significant pairs involved neoplasms). |
| **Admission source** | 0.024 | 10 | **3 / 45** (11 unadj.) | **Emergency room (11.9%)** significantly higher than physician referral (10.7%), hospital transfer (9.9%), and other health facility transfer (9.4%). |
| **A1C result** | 0.020 | 4 | **3 / 6** (3 unadj.) | **"Not recorded" (11.6%)** significantly above all recorded results (**9.8%–10.1%**); recorded groups did not differ from each other. |
| **Glucose serum result** | 0.014 | 4 | **2 / 6** (2 unadj.) | **>300 mg/dL (14.9%)** significantly above **normal (11.5%)** and **"Not recorded" (11.3%)**. |
| **Glipizide** | 0.010 | 4 | **2 / 6** (2 unadj.) | **Decreased dose (15.3%)** significantly higher than **no glipizide (11.3%)** and **steady (11.2%)**. |
| **Glimepiride** | 0.009 | 4 | **1 / 6** (1 unadj.) | Only **no glimepiride (11.4%)** vs. **steady (10.1%)** differed ($p_{\text{adj}} = 0.043$, borderline). |
| **Admission type** | 0.018 | 6 | **1 / 15** (3 unadj.) | Only **emergency (11.8%)** vs. **elective (10.5%)** differed (+1.3 percentage points). |
| **Race** | 0.016 | 6 | **2 / 15** (4 unadj.) | Named racial groups did **not** differ; significance came solely from **"Not recorded" (8.4%)** vs. Caucasian (11.5%) and African American (11.4%). |
| **Repaglinide** | 0.011 | 3 | **0 / 3** (2 unadj.) | **No pair survived Holm correction** (fragile Part 1 signal). |

---

## 💡 Recommendations (For Quality Improvement & Further Study)

* **Prioritise High-Risk Post-Acute Discharge Hand-Offs:** Focus discharge coordination on patients leaving for **psychiatric hospitals (36.7%)**, **rehabilitation facilities (27.7%)**, and **other inpatient institutions (20.9%)**, as well as **short-term hospitals (16.1%)** and **skilled nursing facilities (14.7%)**, compared with home discharges (**9.3%**).
* **Review Follow-Up for Any Insulin Dose Adjustment:** Monitor patients whose insulin dose was **decreased (14.1%)** or **increased (13.3%)**—both directions carried significantly higher risk than steady dosing (**11.3%**) or no insulin (**10.2%**).
* **Target Young Adults (20–30) and Older Adults (70+):** Focus transitional support on adults aged **20–30 (14.3%)** and **70–100 (11.6%–12.4%)**, who had the highest readmission rates among adults.
* **Flag Patients with Neoplasm Comorbidities:** Pay closer post-discharge attention to patients with **neoplasms** as a secondary (**15.5%**) or additional (**14.9%**) diagnosis, alongside primary **diabetes (13.1%)** and **injury (12.4%)** admissions.
* **Improve A1C & Glucose Recording and Avoid Fragile Signals:** Encounters without a recorded A1C had higher readmission rates (**11.6%**) than recorded tests (**9.8%–10.1%**). Do not target care using differences that failed correction or reflect missing-data artefacts (**race**, **admission type**, **repaglinide**, **glimepiride**).

---

## 🛠️ Methodology & Reproducibility

* **Input Cohort:** Re-verified the Part 1 cleaned dataset (`cleaned_diabetic_data.csv`: **100,114 rows × 48 columns**, **70,439 unique patients**, zero missing values/duplicates, mortality encounters removed).
* **Factor & Group Filtering:** Selected all **16 categorical factors** from Part 1 with $\ge 3$ categories, reliable expected cell counts, and overall $p < 0.05$. Excluded `"Other (small groups)"` and categories with $< 100$ encounters to avoid unstable percentages.
* **Pairwise Testing & Multiplicity Control:** Computed $2 \times 2$ Chi-square tests (`scipy.stats.chi2_contingency`) for all **481 pairs**, measured percentage-point gaps, and applied a custom **Holm step-down correction** within each factor at $\alpha = 0.05$.

---

## 📂 Repository Deliverables

* 📄 **[Full Technical Report (20-Page PDF)](Diabetes_Readmission_Part2_Report.pdf)** — Complete pairwise tables, rate charts, difference heatmaps, and interpretations.
* 📓 **[Jupyter Analysis Notebook](Diabetes_Readmission_Part2.ipynb)** — Reproducible Python pipeline for data verification, pairwise Chi-square testing, Holm adjustment, and visualisation.
* 🔗 **Prerequisite Dataset & Part 1 Analysis:** Available in [diabetes-30day-readmission-analysis-part1](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1).

---

## 🚀 Limitations & Next Steps

* **Key Limitations:** Observational US data (1999–2008); Holm correction applied within each factor rather than across all 481 tests simultaneously; bivariate tests do not adjust for confounding (e.g., age vs. discharge facility); 16,483 patients have repeat encounters.
* **Next Steps (Part 3 & 4):**
  1. Build multivariable **Logistic Regression** (and repeated-measures) models to evaluate independent predictors simultaneously ([Part 3](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part3)).
  2. Develop an interactive **Power BI dashboard** to communicate Part 1 and Part 2 insights to clinical and operational stakeholders.

---

## ⚡ Quick Start

```bash
git clone [https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part2.git](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part2.git)
cd diabetes-30day-readmission-analysis-part2
pip install pandas numpy scipy matplotlib jupyter
jupyter notebook Diabetes_Readmission_Part2.ipynb
