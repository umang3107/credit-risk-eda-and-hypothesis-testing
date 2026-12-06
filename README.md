# Consumer Lending Risk Insights: EDA and Hypothesis Testing

Exploratory data analysis and statistical testing on a consumer loan portfolio, to find what separates applicants who default from those who repay, and to turn the findings into a practical credit policy.

**Dataset:** 307,511 loan applicants, 1.67 million previous loan applications, and a column dictionary.
**Headline:** 8.07% of applicants default (about 1 in 12). The external credit scores are by far the strongest signal. Income and loan size are weak.

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | External credit score is the dominant driver | Default rate falls from **22.9%** (weakest decile) to **2.0%** (strongest), an 11x gap |
| 2 | Income and loan size are weak signals | Only the top income quintile stands out (6.5% vs 8.1-8.7%); the largest loans default *least* (6.1%) |
| 3 | Youth and short job tenure add risk | Age 20-29: 11.4% vs 60+: 4.9%; under 2 years in job: about 11% vs 5.2% for 10+ years |
| 4 | Occupation matters | Low-skill laborers 17.2% vs accountants 4.8% |
| 5 | Past refusals predict default | 7.1% (none) rising to 12.6% (3+ refusals); relative risk 1.46x |
| 6 | All 8 hypothesis tests are significant, effect sizes differ | With ~300k rows, significance is cheap, so effect sizes are reported alongside p-values |
| 7 | Policy | A 4-tier scheme isolates a segment (15% of applicants) that produces 38% of defaults |

## Repository contents



```text
credit-risk-eda-and-hypothesis-testing/
│
├── Credit_Risk_EDA.ipynb
├── Credit_Risk_Presentation.pptx
├── Problem Statement.docx
├── README.md
├── DATASET_SETUP.md
├── requirements.txt
└── .gitignore
```

## Data

The raw CSV datasets are not included in this repository because of their large size.

### Download Dataset

The complete dataset is available on Google Drive:

[Download Credit Risk Datasets](https://drive.google.com/drive/folders/1R1s3ENLCHcu_5_Zwk40kV1_t2B0a6m1O?usp=drive_link)

Access: Anyone with the link can view.

To run the notebook:

1. Obtain the three required CSV files.
2. Create a folder named `Resources` in the project directory.
3. Place all three CSV files inside it.
4. Follow [DATASET_SETUP.md](DATASET_SETUP.md) for detailed instructions.

The previous-loans dataset is approximately 400 MB. The notebook processes it in chunks and may require approximately 2 GB of RAM.

## How to run

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook Credit_Risk_EDA.ipynb
```

Run all cells top to bottom. The previous-loans file is read in chunks and only the needed columns are loaded, but allow about **2 GB of RAM**. Runtime is a few minutes on a laptop.

## Methodology

### 1. Data cleaning
- **`DAYS_EMPLOYED = 365243`** (about 1,000 years) affects 18% of rows, almost all pensioners. It is a placeholder, so it was set to missing and a 0/1 flag was kept (these applicants default less).
- **Housing columns** exist in three near-identical versions (`_AVG`, `_MODE`, `_MEDI`) and are 40-70% empty. Duplicates were dropped; three representative columns kept.
- **Outliers** (for example an income of 117 million) were winsorised at the 99.9th percentile. Rows were kept.
- **External credit scores** were left missing, not imputed, because they are the strongest predictor.
- Junk categories (6 rows), 16 near-constant document flags, and one sparse column were dropped. Missing occupation became "Unknown".

### 2. Feature engineering
Age and tenure in years, credit-to-income and annuity-to-income ratios, average external score (`EXT_MEAN`), and banded versions (income and loan-size quintiles, age groups, score quartiles, previous-refusal groups).

### 3. Exploratory analysis
- **Univariate:** distributions of income, loan amount, annuity, age, education, tenure.
- **Bivariate:** default rate by segment against the 8.07% baseline.
- **Multivariate:** heatmaps for income x loan size, burden x income, age x occupation, housing quality x external score. Cells with fewer than 300 applicants are masked.
- **Correlation:** correlation with default and among key variables (redundant pairs such as loan amount and goods price, r = 0.99).
- **Previous loans:** summarised per customer (applications, refusals, approvals) and joined to applicants.

### 4. Hypothesis testing
Eight tests, each with H0/H1, the test chosen and why, assumption checks, statistic, p-value, effect size and a plain-language conclusion. A Bonferroni threshold of 0.05 / 8 = 0.0063 is used.

| Test | Question | Method |
|---|---|---|
| H1 | Do defaulters earn less? | Welch t-test on log income (Mann-Whitney as a check) |
| H2 | Does default rate differ by gender? | Two-proportion z-test (chi-square as a check) |
| H3 | Is education associated with default? | Chi-square test of independence, Cramer's V |
| H4 | Does the external score differ across education groups? | One-way ANOVA (Kruskal-Wallis as a check), eta-squared |
| H5 | Do past refusals raise default risk? | One-sided two-proportion z-test, relative risk |
| H6 | Is the portfolio default rate above a benchmark? | One-sample proportion z-test, sensitivity table |
| H7 | Is income spread equal across groups? | F-test (Brown-Forsythe as a check) |
| H8 | Do revolving loans default less than cash loans? | One-sided two-proportion z-test |

### 5. Credit policy strategy
A simple, explainable four-tier scheme built mainly on the external score:

| Tier | Rule | Share of applicants | Default rate |
|---|---|---|---|
| Fast-track | Score above 0.50 (or no score) and fewer than 2 past refusals | 48% | 3.7% |
| Standard | Score 0.35-0.50 with no flags, or higher score with 2+ refusals | 23% | 7.3% |
| Enhanced checks | Score 0.35-0.50 and (2+ refusals, or age under 30, or under 2 years in job) | 14% | 10.9% |
| Restrict | Score below 0.35 | 15% | 20.6% |

Declining the Restrict tier outright would lower the default rate from 8.07% to 5.85%, but would also turn away about 36,800 applicants who would have repaid (79% of the tier). The recommendation is to manage it with limits, tenor, guarantors and pricing instead. Recommendations also cover documentation, employment verification and a fairness guardrail (gender and age for profiling only, not as decision inputs).

## Limitations

- **The 7% benchmark in H6 is an assumption.** The brief gave none. At 8% the portfolio rate is not significantly above the benchmark (p = 0.068). Change `BENCHMARK` in the notebook to use your own figure.
- **Tiers rank slightly worse than the raw score** (AUC 0.694 vs 0.716). The refusal and thin-file modifiers do not improve ranking; they guide what action to take.
- **AUC is in-sample.** No hold-out set or time split was used.
- **Association, not causation.** For example, revolving loans may look safer because of who takes them.
- **One snapshot.** Stability across time or economic cycles is untested.
- **External scores are a black box.** If they already encode loan history, the effect of past refusals is partly double-counted.
- **Selection bias.** Outcomes are only observed for approved applicants.
- **`TARGET = 1` means payment difficulty**, not necessarily a write-off.

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn (AUC only), Matplotlib, Seaborn, Jupyter.

## Author

*Umang Kumar* 
