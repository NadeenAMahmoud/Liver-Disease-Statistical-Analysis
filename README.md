# Liver Disease Statistical Analysis

*Exploring the relationship between clinical biomarkers and liver disease through statistical inference.*

![R](https://img.shields.io/badge/R-Statistical%20Computing-647F70?style=flat-square&logo=r&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-B28B79?style=flat-square&logo=jupyter&logoColor=white) ![Domain](https://img.shields.io/badge/Healthcare-Data%20Analysis-78889A?style=flat-square)

[View the executed notebook](./Liver_Analysis.ipynb) · [Dataset source](https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset) · [Open in Colab](https://colab.research.google.com/github/NadeenAMahmoud/Liver-Disease-Statistical-Analysis/blob/main/Liver_Analysis.ipynb)

## Overview

This project investigates how demographic characteristics and liver function biomarkers differ between patients with and without liver disease. Using R, the analysis combines exploratory statistics, correlation analysis, hypothesis testing and confidence interval simulations to better understand patterns in the data.

Developed as part of **DSAI 307 — Statistical Inference** at Zewail City.

## Dataset

The Indian Liver Patient Dataset (ILPD) is available through the UCI Machine Learning Repository.

| Patient records | Clinical and demographic features | Disease cases | Non-disease cases |
| :---: | :---: | :---: | :---: |
| 583 | 10 | 416 | 167 |

The dataset contains age, gender, total and direct bilirubin, alkaline phosphatase (ALP), ALT, AST, total protein, albumin, albumin-to-globulin ratio and disease status.

Four missing albumin-to-globulin ratios were excluded only from analyses requiring that variable. Repeated rows were retained because unique patient identifiers are unavailable.

## Methodology

| Stage | Approach |
| --- | --- |
| Data preparation | Missing-value checks, variable renaming and disease-status encoding |
| Exploratory analysis | Descriptive statistics, group comparisons, histograms and boxplots |
| Bivariate and multivariate analysis | Pearson and Spearman correlations, disease rates by group and median-based indicator profiles |
| Hypothesis testing | Two-sided Welch's t-tests at a 5% significance level |
| Confidence interval simulation | 70 Student's t confidence intervals across three sample sizes |

The notebook covers 25 analysis tasks, with statistical results, visualizations and brief interpretations.

## Key findings

| Measure | Liver disease | No liver disease |
| --- | ---: | ---: |
| Mean total bilirubin (mg/dL) | 4.16 | 1.14 |
| Mean age (years) | 46.2 | 41.2 |
| Mean ALT (U/L) | 99.6 | 33.7 |
| Mean albumin (g/dL) | 3.06 | 3.34 |

- Liver disease accounted for **71.4%** of the records in this dataset.
- ALT and AST were strongly positively correlated (Pearson's r = 0.79).
- The observed disease rate rose from 60.3% at total bilirubin levels of 1 mg/dL or less to 95.1% at levels above 3 mg/dL.
- Mean total bilirubin and albumin differed significantly between the two groups (p = 4.91 × 10⁻¹⁶ and p = 9.78 × 10⁻⁵, respectively).

### Confidence interval simulation

Albumin was used to investigate the effect of sample size on the precision of 95% confidence intervals.

| Sample size | Repetitions | Observed coverage | Average interval width (g/dL) |
| ---: | ---: | ---: | ---: |
| 10 | 20 | 90% | 1.101 |
| 15 | 25 | 92% | 0.876 |
| 100 | 25 | 96% | 0.313 |

Larger samples produced narrower intervals. The observed coverage varied across the simulations and is not guaranteed to increase with sample size.

## Repository structure

```text
Liver-Disease-Statistical-Analysis/
├── Liver_Analysis.ipynb       # Executed R notebook and visualizations
├── indian_liver_patient.csv  # Input dataset
└── README.md                 # Project overview
```

## Running the notebook

1. Clone or download this repository.
2. Open `Liver_Analysis.ipynb` in Jupyter with an R (IRkernel) kernel, or open it in Google Colab using the link above.
3. Keep `indian_liver_patient.csv` in the notebook's working directory (upload it to the Colab session if needed).
4. Run all cells in order using the R runtime.

The analysis uses base R for data manipulation, statistical tests and visualization.

## Limitations

This is an exploratory statistical study, not a clinical diagnostic tool. The findings describe associations in the available dataset and do not establish causation or population-wide disease prevalence. The median-based indicator profiles are exploratory, not validated clinical risk scores.

---
*Statistical inference · Healthcare analytics · R programming*
