# Hospital Operations: What Drives Encounter Cost?
**AnalystLab Africa · Experience Lab Internship · Week 3 · Track B – Data Science**
*Statistical Investigation & Insight Discovery*

---

## 1. Project overview
A hospital holds records of patient encounters, procedures, payers and patients. It wants to understand **what makes an encounter expensive**, so it can decide where to focus cost reviews and which data problems to fix.

This project answers one research question using exploratory data analysis (EDA) and formal statistical tests:

> **How do total claim costs vary across encounter classes, and are cost differences also linked to encounter duration and to whether the patient has insurance?**

- **Intended users:** hospital finance and operations managers.
- **Decisions supported:** which encounter classes and payer groups to review first; which data fields need fixing before further analysis.
- **Scope:** operational analysis only. The project makes **no clinical claims or treatment recommendations**.

## 2. Project structure
```
Week3_TrackB_Project/
├── README.md                      <- this file
├── Hospital_Cost_Analysis.ipynb   <- the full analysis (already run, with outputs and charts)
├── REPORT.md                      <- written report (Markdown)
├── Hospital_Cost_Report.pdf       <- the same report as a PDF
├── requirements.txt               <- Python packages needed
└── outputs/
    ├── chart1_volume_by_year.png          ├── data_quality_summary.csv
    ├── chart2_cost_distribution.png       ├── summary_by_class.csv
    ├── chart3_cost_by_class.png           ├── h1_pairwise_tests.csv
    ├── chart4_duration_by_class.png       ├── h2_duration_cost_correlation.csv
    ├── chart5_duration_vs_cost.png        └── h3_insured_vs_uninsured.csv
    ├── chart6_cost_by_payer.png
    └── chart7_zero_coverage.png
```
**The 6 dataset files are not included** because they contain patient records. Keep them in your own folder (for example `Desktop/Projects/dataset01`) and **do not upload them to a public GitHub repository**.

## 3. Data used
The six CSV files supplied by AnalystLab Africa are read from one folder in a single step:

| File | Use in this project |
|---|---|
| `encounters.csv` | Main table: class, start/stop times, costs, payer coverage (17,239 rows) |
| `procedures.csv` | Number of procedures per encounter (15,819 rows) |
| `payers.csv` | Payer names; "NO_INSURANCE" identifies uninsured encounters |
| `patients.csv` | Only `Id`, `BIRTHDATE`, `GENDER` are kept – names and addresses are never used |
| `organizations.csv` | Loaded and checked; one organisation only, so not needed for the tests |
| `data_dictionary.csv` | Displayed in the notebook if present, to explain fields |

## 4. How to run it
1. **Install Python and Jupyter** (Anaconda includes both), then install packages:
   ```
   pip install -r requirements.txt
   ```
2. **Put the 6 CSV files in one folder**, e.g. `C:\Users\Computer\Desktop\Projects\dataset01`.
3. **Open** `Hospital_Cost_Analysis.ipynb` in Jupyter.
4. **Step 1 of the notebook** looks for the folder in the usual places. If yours is elsewhere, paste its path into the first line of the `candidates` list (keep the `r` before the quotes):
   ```python
   Path(r"C:\Users\Computer\Desktop\Projects\dataset01"),
   ```
5. Choose **Kernel → Restart & Run All**. Charts and tables are saved to an `outputs` folder.

**Troubleshooting**

| Message | Fix |
|---|---|
| `Data folder not found` | The path is wrong. Copy the folder address from File Explorer into Step 1. Your Desktop may be inside OneDrive. |
| `KeyError: 'encounters'` | File names must match exactly (`encounters.csv`, `procedures.csv`, `payers.csv`, `patients.csv`) and the files must be directly inside the folder. |
| `Path.home() takes 1 positional argument` | Use `Path(r"...")`, not `Path.home(r"...")`. |

No random numbers are used, so results are identical every time the notebook is run.

## 5. Methods
| Stage | What was done | Why |
|---|---|---|
| **Business understanding** | Defined the question, users, decision and four success criteria | Keeps the analysis focused |
| **Data loading** | All CSVs read into one dictionary; hidden BOM characters in headers removed | Simple, repeatable |
| **Data-quality assessment** | Row/column counts, duplicates, missing values, date validity, orphan keys, zero costs, extreme durations | Understand problems *before* changing anything. **Nothing was deleted or imputed.** |
| **Data preparation** | Joined procedure counts and payer names to encounters; created duration (hours), year, log-cost, insured/uninsured flag | Needed for the question |
| **EDA** | Summary table by class and 7 charts | Reveal distributions, outliers and relationships |
| **Hypothesis 1** | **Kruskal–Wallis** test, pairwise **Mann-Whitney** with Bonferroni correction, effect size ε² | Costs are skewed and groups unequal, so ANOVA is unsuitable |
| **Hypothesis 2** | **Spearman rank correlation** within each class | Robust to extreme durations; avoids mixing classes |
| **Hypothesis 3** | **Mann-Whitney U**, insured vs uninsured, overall and inside each class | Shows whether the gap is only a class-mix (confounding) effect |
| **Robustness checks** | H1 without zero-cost rows; H2 without the longest 1% of durations; H3 repeated per class | Ensure conclusions are not caused by odd records |
| **Validation** | Row count, total cost and zero-coverage count recomputed with plain Python `csv` and compared; privacy check | Independent confirmation of headline numbers |

## 6. Key findings
- **Class matters, but modestly.** Cost differs by encounter class (Kruskal–Wallis H = 1,432, p < 0.001), but class explains only about 8% of cost variation (ε² = 0.083). Inpatient is typically the most expensive (median 4,343 vs 143–1,222 elsewhere).
- **Averages mislead.** Costs are strongly right-skewed; urgent care has one of the lowest medians (143) but the second-highest mean (6,390).
- **Duration and cost.** Moderately related in ambulatory (ρ = 0.45) and outpatient (ρ = 0.41) encounters, weakly in emergency (0.18), and not detectably in inpatient, where durations barely vary.
- **Insurance status.** Uninsured encounters tend to cost more than insured ones in every encounter class (probability 0.56–0.75), so the gap is not just a class-mix effect. Inpatient is borderline after correction.
- **Data issues.** 49.65% of encounters show zero payer coverage; 70% have no procedure record; claim totals do not equal base cost plus listed procedures; a few durations exceed a year.

Full details, tables and recommendations are in `REPORT.md` / `Hospital_Cost_Report.pdf`.

## 7. Assumptions and limitations
- No rows were removed and no values were filled in.
- **Repeated patients:** 900 patients have about 19 encounters each, so rows are not independent and p-values are optimistic. Effect sizes are emphasised.
- `TOTAL_CLAIM_COST` includes charges not present in the supplied files; some field meanings are inferred where the data dictionary was unavailable.
- Observational data from one hospital; 2018 is a partial year; no diagnosis or severity information.
- **Results show associations, not causes.**

## 8. Privacy and responsible use
- Patient names, addresses and other direct identifiers are never loaded into the analysis table; the notebook includes an automatic privacy check.
- ID columns are hidden from the notebook previews.
- The raw data should stay private and out of public repositories.

## 9. Tools and attribution
Python 3, pandas, NumPy, SciPy, matplotlib, seaborn and Jupyter. Dataset supplied by AnalystLab Africa. Statistical methods (Kruskal–Wallis, Mann-Whitney U, Spearman, Bonferroni correction) are standard techniques implemented through SciPy.

---
*AnalystLab Africa Experience Lab · Week 3 · #AnalystLabAfrica*
