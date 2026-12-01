# Body Measurement Gender Classification

End-to-end classification project using k-Nearest Neighbors to predict biological sex from anthropometric measurements.

## Overview

| Aspect | Details |
|---|---|
| **Problem** | Binary classification: predict Male/Female from 25 body measurements |
| **Dataset** | 507 physically active individuals (247 M, 260 F) from Heinz et al. (2003) via OpenIntro |
| **Method** | k-NN with 5-fold cross-validation for hyperparameter tuning |
| **Best Result** | k = 3, 91.3% CV accuracy, 92.1% holdout accuracy (n = 127) |
| **Tools** | R, tidyverse, tidymodels, GGally, cowplot |

## Predictive Question

> How accurately can we predict someone's biological sex using height, weight, and body girth/diameter measurements?

## Repository Structure

```
body-measurement-gender-classification/
├── Final Report.ipynb          # Complete analysis: EDA → modeling → validation
├── Project Proposal.ipynb      # Initial project plan and research question
├── Project Report.ipynb        # Intermediate milestone report
├── data/
│   └── bdims.txt               # Local copy of the OpenIntro dataset (tab-delimited)
└── README.md                   # This file
```

## Methodology

1. **Data Wrangling**: Selected 7 key predictors (shoulder/chest/waist girth, age, weight, height) + target (sex). Converted numeric sex coding (0/1) to factor labels (Female/Male).

2. **Exploratory Data Analysis**: Pairwise correlation plots, distribution comparisons by sex, missingness checks. All 25 original measurements examined; 7 retained for modeling to avoid multicollinearity.

3. **Model Training**: k-NN classification via `tidymodels`/`parsnip`. Preprocessing recipe: center/scale all predictors. Tuned k over 1–20 using 5-fold CV.

4. **Validation**: Final model (k = 3) evaluated on 25% holdout set (n = 127). Confusion matrix and class-wise metrics computed.

## Key Results

| Metric | Value |
|---|---|
| Optimal k (5-fold CV) | 3 |
| Cross-validation accuracy | 91.3% |
| Holdout accuracy | 92.1% |
| Sensitivity (Male) | 90.2% |
| Specificity (Female) | 93.8% |

**Top predictive features**: Weight, chest girth, waist girth, and height showed the strongest separation between classes.

## Reproducibility

```r
# Install dependencies
install.packages(c("tidyverse", "tidymodels", "GGally", "cowplot", "gridExtra", "repr"))

# Run the full analysis
# Open Final Report.ipynb in Jupyter with R kernel, or render via Quarto
```

The analysis is fully reproducible from raw data (downloaded from OpenIntro) to final metrics. Random seeds are set at each stochastic step.

## Academic Context

Course project for **DSCI 100 (Introduction to Data Science)** at UBC, Winter 2023-24. Group 002-34 (3-person team). My contributions: data wrangling pipeline, model tuning workflow, cross-validation implementation, and final report write-up.

## References

- Heinz, G., Peterson, L. J., Johnson, R. W., & Kerk, C. J. (2003). *Exploring relationships in body dimensions*. Journal of Statistics Education, 11(2).
- Dataset source: [OpenIntro bdims](https://www.openintro.org/data/index.php?data=bdims)
- Original Kaggle mirror: [mexwell/body-measurements](https://www.kaggle.com/datasets/mexwell/body-measurements)

## License

Educational use. Course project materials; not intended for production deployment.