# The-State-of-Drug-Overdoses-in-America
Machine learning project analyzing U.S. drug overdose trends using clustering, regression, and forecasting to study drug lethality, treatment access, and state-level overdose patterns.
# The State of Drug Overdoses in America

A machine learning and data analysis project examining overdose trends across the United States using fatal and nonfatal overdose data, treatment facility data, clustering, regression, and forecasting methods.

## Overview
This project analyzes drug overdose patterns in the United States to support policy-relevant decision making. The analysis focuses on three core questions:

1. Which substances are currently associated with the highest mortality burden?
2. How does treatment facility availability relate to overdose trends across states?
3. Based on historical patterns, what overdose trends are likely in the near future?

The project combines multiple public datasets and applies several analytical approaches to better understand overdose severity, geographic variation, and resource alignment.

## Methods
This project uses a multi-method workflow:

- **Clustering:** Groups drug categories based on lethality-related features such as death share, growth, and geographic spread.
- **Regression:** Examines the relationship between overdose outcomes and treatment facility availability.
- **Time-series / forecasting:** Uses historical overdose trends to estimate future overdose patterns.
- **Data cleaning and integration:** Merges multiple public health datasets into a consistent analytical structure.

## Data Sources
The project uses publicly available U.S. overdose and treatment data, including:

- **VSRR Provisional Drug Overdose Death Counts** for fatal overdose trends
- **DOSE-DIS Dashboard data** for nonfatal overdose events
- **National treatment facility data** for state-level treatment access comparisons
- **Population data** for rate standardization

## Repository Structure
- `Midterm Code.ipynb` — main notebook for the project
- `clustering_only_overdose_project_fixed.ipynb` — clustering analysis focused on drug lethality patterns
- `regression-code.ipynb` — regression analysis linking overdose trends and treatment capacity
- `Midterm_Paper_Final.docx` — final written report
- `ML midterm presentation.pptx` — presentation deck
- `Datasets/` — supporting datasets used in the analysis

## Key Contributions
- Cleaned and harmonized multiple overdose-related datasets
- Built an interpretable clustering workflow to compare drug lethality profiles
- Explored relationships between treatment infrastructure and overdose burden
- Developed a policy-oriented analytical framework for understanding overdose trends in the U.S.

## Tools Used
- Python
- Jupyter Notebook
- pandas
- scikit-learn
- Regression and forecasting workflows

## Potential Use Cases
This project is designed to inform stakeholders such as:

- Public health agencies
- State and federal policymakers
- Harm reduction organizations
- Healthcare and treatment providers

## Notes
Because the source datasets vary in reporting coverage and completeness, the analysis includes cleaning, filtering, and imputation steps to improve comparability across jurisdictions.

## Authors
This project was completed as part of a machine learning course and includes work by:

- Anastasia Harouse
- Abigail Torbatian
- Nancy Xiao
