# Diabetes Patient Readmission Analysis

Exploratory analysis of hospital readmissions among diabetic patients, built with Python (pandas, matplotlib). Written by a **BHMS-trained clinician** moving into healthcare data science, so the questions asked come from the ward, not only from the dataset.

> **Key finding:** the risk of 30-day readmission **more than doubles** between patients with no prior inpatient stay (~8.5%) and patients with three prior stays (~21%).

## Why this matters
Hospital readmissions are costly, harm patients, and are a quality measure for hospitals. Knowing *which* patients return helps teams plan discharge, follow-up and resources.

## Dataset
- Diabetes 130-US Hospitals (UCI ML Repository): encounters of diabetic patients across 130 hospitals.
- Download `diabetic_data.csv` and place it in `data/` (not committed because of size).
- Missing race values: 2,273 encounters (treated as missing, not guessed).

## Questions explored
1. Does readmission differ by **age, gender, race**?
2. Do **prior inpatient visits** predict 30-day readmission?
3. Does a **change in diabetes medication** matter?

## Results

![Demographics](images/fig1_demographics.png)
![Clinical factors](images/fig2_clinical_factors.png)

| Finding | Result |
|---|---|
| Prior inpatient visits (30-day) | ~8.5% (0 visits) → ~13% (1) → ~18% (2) → ~21% (3) |
| Medication change (30-day) | ~11.8% (changed) vs ~11% (no change): small difference |
| Gender (any readmission) | Female ~46.9%, Male ~45.1%: nearly equal |
| Race (any readmission) | African American ~45.8%, Hispanic ~41.9%, Other ~39.2% |
| Age (any readmission) | Lowest in 0–10, rises through 70–90, dips at 90–100 |

### Clinical interpretation
- **Prior inpatient history is the strongest signal.** Frequent admissions suggest poorly controlled disease or unresolved social/medication-access problems, so these patients need structured discharge planning.
- **Medication change alone is a weak signal.** It may mark sicker patients rather than cause readmission.
- **Differences by gender and race are small** and should not be read as causal; they may reflect access to care and data quality.

## Limitations
- Descriptive analysis only: no causal claims, no adjustment for confounders.
- "Any readmission" (<30 or >30 days) and "30-day readmission" are different outcomes; each chart states which one it uses.
- Small groups (e.g. youngest age band) give unstable percentages.

## Run it
```bash
git clone https://github.com/Ajitson123/diabetes-readmission-analysis.git
cd diabetes-readmission-analysis
pip install -r requirements.txt
python analysis.py
```

## Next steps
- [ ] Power BI dashboard (readmission by age, prior visits, medication)
- [ ] Logistic regression / gradient boosting to predict 30-day readmission
- [ ] Add confidence intervals and statistical tests

## Author
**AJIT SONKAMBLE **: BHMS graduate and clinical intern moving into healthcare AI. [GitHub](https://github.com/Ajitson123)
