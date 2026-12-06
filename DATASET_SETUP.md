# Dataset Setup

This project uses three CSV files:

1. `credit_risk_applicants.csv`
2. `credit_risk_previous_loans.csv`
3. `credit_risk_metadata.csv`

## Folder Structure

Place the downloaded CSV files inside a folder named `Resources`, alongside the Jupyter Notebook.

```text
credit-risk-eda-and-hypothesis-testing/
│
├── Resources/
│   ├── credit_risk_applicants.csv
│   ├── credit_risk_previous_loans.csv
│   └── credit_risk_metadata.csv
│
├── Credit_Risk_EDA.ipynb
├── Credit_Risk_Presentation.pptx
├── Problem Statement.docx
├── requirements.txt
└── README.md
```

## Important

- The raw datasets are not included in this repository.
- Ensure all three CSV files are present in the `Resources` folder before running the notebook.
- The notebook processes the previous-loans dataset in chunks and may require approximately 2 GB of RAM.
- The notebook uses `Resources` as its default dataset directory.
