# Efe-ICU DIC Framework: analysis code

Analysis code for the study **"Reducing the Implementation Gap in Disseminated Intravascular Coagulation Diagnosis: Development and External Validation of the Efe-ICU DIC Framework"** (Efe S, Özgür A; submitted to the *American Journal of Hematology*, 2026).

The study quantifies how often the established disseminated intravascular coagulation (DIC) scoring systems (ISTH overt DIC, SIC, JAAM) can be computed automatically from routinely recorded intensive care laboratory data, and validates a D-dimer-independent three-component fallback (platelet count, INR, fibrinogen) across three databases:

| Database | Version | Admissions |
|---|---|---|
| MIMIC-IV | 3.1 | 68,939 |
| eICU-CRD | 2.0 | 53,570 |
| HiRID | 1.1 | 23,498 |

## Contents

This repository will hold the cohort-extraction and analysis pipeline used for the manuscript:

- `sql/` cohort extraction queries (DuckDB) for each database, with the exclusion-criteria registry
- `scoring/` implementation of the ISTH, SIC, JAAM and three-component fallback algorithms (thresholds as in Table S1 of the Supporting Information)
- `analysis/` discrimination, calibration, nested models, transported calibration, decision curve analysis and guideline-concordance analyses
- `figures/` scripts that produce the manuscript figures

Code is being added ahead of publication, as required by the PhysioNet data use agreements.

## Data

No patient-level data are included or redistributed. MIMIC-IV, eICU-CRD and HiRID are available to credentialed users through [PhysioNet](https://physionet.org/) under their respective data use agreements. HiRID additionally requires review of the individual study by the data contributors.

## Environment

Python 3.13 with pandas, NumPy, DuckDB, scikit-learn, statsmodels, SciPy and Matplotlib; exact versions are listed in the manuscript Methods and will be pinned in `requirements.txt`.

## Citation

If you use this code, please cite the manuscript (citation to be added on publication) and the source databases:

- Johnson A, Bulgarelli L, Pollard T, et al. MIMIC-IV (version 3.1). PhysioNet; 2024. https://doi.org/10.13026/kpb9-mt58
- Pollard T, Johnson A, Raffa J, et al. eICU Collaborative Research Database (version 2.0). PhysioNet; 2019. https://doi.org/10.13026/C2WM1R
- Faltys M, Zimmermann M, Lyu X, et al. HiRID, a high time-resolution ICU dataset (version 1.1). PhysioNet; 2021. https://doi.org/10.13026/mn2d-nq25
- Pollard T, Moody BE, Lehman L, et al. PhysioNet as a global platform for biomedical research. Nature Health 2026;1:792-795. https://doi.org/10.1038/s44360-026-00096-z

## Contact

Serdar Efe, MD, Department of Internal Medicine, Division of Intensive Care, Bursa Uludağ University Faculty of Medicine, Bursa, Türkiye. serdarefe@uludag.edu.tr
