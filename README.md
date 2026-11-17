# DESTINATION 1: acute adverse events and quality of life analysis

R Markdown analysis scripts for the DESTINATION 1 trial of MR-guided adaptive radiotherapy for localised prostate cancer, evaluating dose de-escalation with a focal boost. The trial is federated across three centres: the Royal Marsden Hospital (RMH), Sunnybrook Health Sciences Centre (SB) and the Netherlands Cancer Institute (NKI).

The scripts take each centre's data through cleaning, summary tables and figures, and export tables to Word and CSV for manuscripts and conference abstracts.

## Scripts

| File | What it does |
|---|---|
| `D1-Acute-Tox-Analysis.Rmd` | Baseline characteristics by centre (`gtsummary`). Acute genitourinary (GU) and gastrointestinal (GI) toxicity (CTCAE v5) by timepoint and centre. Peak toxicity per patient across all timepoints. Exports to Word and CSV. |
| `D1-Cumulative-Tox.Rmd` | Time-to-event analysis of acute toxicity, measured in weeks from the start of treatment. Cumulative incidence curves for GU and GI toxicity, overall and by centre, with log-rank tests (`survival`, `survminer`). |
| `D1-QOL-Analysis.Rmd` | Patient-reported outcomes by centre and timepoint: IPSS total, storage and voiding subscales; EPIC-26 urinary, bowel and sexual domains; IIEF-5. Plotted as medians with interquartile ranges. |

## Requirements

R (4.x) with `tidyverse`, `readxl`, `gtsummary`, `survival`, `survminer`, `officer` and `flextable`.

## Data

**No patient data is included in this repository.** The scripts expect local Excel files. Set the file paths at the top of each script to point to your own copies.

## Running

Open a script in RStudio, update the data and output paths, then knit it or run the chunks in order.

## Author

Dr Sian Cooper, clinical oncologist and radiotherapy researcher. See also [What Patients Say](https://whatpatientssay.co.uk), a patient-facing summary of five-year outcomes after prostate radiotherapy.

## Licence

MIT. See `LICENSE`.
