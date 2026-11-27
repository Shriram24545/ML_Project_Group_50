# ML_Project_Group_50
In this repository, our ML Project Group works on a Kaggle Competition on the topic "Fleet Maintenance Planning".

## Project Overview

This project focuses on optimizing vehicle maintenance decisions using machine learning. The objective is to predict vehicle failures, estimate repair costs and determine appropriate inspection and spare-parts budgets while minimizing total maintenance costs.

## Dataset

- Training dataset: 56,000 vehicles
- Test dataset: 20,000 vehicles
- Sensor features: 170
- Target variables: Failure and repair cost

## Methodology

1. Exploratory Data Analysis
2. Data preprocessing and missing-value analysis
3. Failure prediction using XGBoost
4. Repair-cost estimation using quantile regression
5. Feature selection and cross-validation
6. Inspection threshold optimization
7. Spare-parts budget estimation
8. Kaggle submission evaluation

## Best Model

The best-performing submitted configuration was Version 6.

| Parameter | Configuration |
|---|---|
| Classifier | XGBoost |
| Features | Original 13 selected sensors |
| Inspection threshold | 0.01 |
| Budget strategy | Quantile-based predicted budget |
| Kaggle score | 31,988.62 |

## Experiment Results

| Version | Kaggle Score |
|---|---:|
| V2 | 34,903.40 |
| V3 | 32,938.62 |
| V4 | 33,953.40 |
| V5 | 36,126.60 |
| V6 | *31,988.62* |
| V7 | 34,441.82 |

Lower scores indicate better performance.

## Repository Structure

- notebooks/: Analysis, model development and final pipeline
- submissions/: Generated Kaggle submission files
- reports/: Experiment comparisons and findings
- requirements.txt: Python dependencies

## Reproducibility

Run the final notebook from beginning to end to reproduce the model training and submission-generation pipeline.

## Limitations

The training and test datasets come from different depots, creating distribution shift. Validation results may therefore differ from Kaggle leaderboard performance.
