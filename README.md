# Credit Risk EDA and Hypothesis Testing

## Project Overview

This project focuses on analyzing consumer lending data to identify patterns and factors associated with loan defaults. Using Exploratory Data Analysis (EDA) and statistical hypothesis testing, the analysis explores borrower characteristics, credit scores, loan history, and other variables that may help assess credit risk.

## Business Problem

Lenders need to assess the risk of borrowers defaulting on loans. The objective of this project is to understand which borrower characteristics are associated with higher default rates and derive meaningful insights that can support better credit risk assessment.

Refer to [Problem Statement](Problem%20Statement.docx) for the detailed problem description.

## Dataset Overview

The analysis uses two datasets:

- Current loan applicants: 307,511 records
- Previous loan applications: approximately 1.67 million records

The overall default rate in the current applicant dataset is approximately **8.07%**.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Project Workflow

1. Data loading and understanding
2. Data cleaning and preprocessing
3. Missing value analysis
4. Univariate and bivariate analysis
5. Identification of relationships between variables and loan defaults
6. Statistical hypothesis testing
7. Credit risk segmentation
8. Business insights and recommendations

## Key Findings

- Applicants in the weakest external credit score decile showed a default rate of 22.9%, compared with 2.0% in the strongest decile.
- Previous loan application refusals were associated with a higher current default rate.
- Employment duration, age, occupation, education, and housing characteristics showed differences in default patterns.
- Income and loan amount showed relatively weak standalone relationships with default risk.
- Risk segmentation identified groups with different observed default rates, supporting more differentiated risk assessment.

## Risk Segmentation

| Risk Category | Applicant Share | Default Rate |
|---|---:|---:|
| Fast-track | 48% | 3.7% |
| Standard | 23% | 7.3% |
| Enhanced | 14% | 10.9% |
| Restrict | 15% | 20.6% |

These segments are exploratory and should not be treated as a validated production credit-scoring model.

## Statistical Analysis

Hypothesis testing was used to examine selected relationships and differences in default rates.

**Important:** Statistical significance was assessed at the 5% level. The test against the 7% benchmark produced a p-value of 0.068 and therefore did not meet the conventional 5% significance threshold.

## Repository Contents

- `Credit_Risk_EDA.ipynb` – Jupyter Notebook containing the analysis.
- `Problem Statement.docx` – Project problem statement.

## Limitations

- The analysis identifies associations, not causal relationships.
- The risk segments are based on exploratory analysis and have not been independently validated.
- The findings should be evaluated for fairness and regulatory compliance before any real lending decision.

## Conclusion

The project demonstrates how Python-based exploratory data analysis and statistical hypothesis testing can be used to understand consumer credit risk, identify patterns in borrower behaviour, and develop data-driven insights for lending decisions.
