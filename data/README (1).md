# Data

## Source

[Marketing Campaign dataset](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign), publicly available on Kaggle. 2,240 customers, 29 columns, covering demographics, purchase history across product categories, and response to five prior campaigns plus the target campaign.

The raw data file is not included in this repository. Download it from the Kaggle link above (`marketing_campaign.csv`, tab-separated) to reproduce the notebook.

## Data dictionary

| Column | Description |
|---|---|
| `ID` | Customer identifier (dropped before modeling — not a predictor) |
| `Year_Birth` | Customer's birth year |
| `Education` | Customer's education level |
| `Marital_Status` | Customer's marital status |
| `Income` | Customer's yearly household income |
| `Kidhome` | Number of small children in household |
| `Teenhome` | Number of teenagers in household |
| `Dt_Customer` | Date of customer's enrollment with the company |
| `Recency` | Days since the customer's last purchase |
| `MntWines`, `MntFruits`, `MntMeatProducts`, `MntFishProducts`, `MntSweetProducts`, `MntGoldProds` | Amount spent on each product category in the last 2 years |
| `NumDealsPurchases` | Number of purchases made with a discount |
| `NumWebPurchases`, `NumCatalogPurchases`, `NumStorePurchases` | Number of purchases made through each channel |
| `NumWebVisitsMonth` | Number of website visits in the last month |
| `AcceptedCmp1`–`AcceptedCmp5` | Whether the customer accepted each of 5 prior campaigns |
| `Complain` | Whether the customer complained in the last 2 years |
| `Z_CostContact`, `Z_Revenue` | Constant columns (dropped — zero variance, no predictive value) |
| `Response` (target) | Whether the customer accepted the current campaign offer |

## Engineered features

| Feature | Built from | Purpose |
|---|---|---|
| `Age` | `2014 - Year_Birth` | Interpretable age instead of raw birth year |
| `Days_as_Customer` | Reference date - `Dt_Customer` | Customer tenure |
| `TotalSpend` | Sum of all 6 spending columns | Single measure of customer value, reduces multicollinearity |
| `TotalPurchases` | Sum of all 4 purchase-channel columns | Overall buying activity |
| `Total_Accepted_Prev` | Sum of `AcceptedCmp1`–`AcceptedCmp5` | Cumulative engagement history — the strongest single predictor |

## Data quality issues found and fixed

See the notebook (`notebooks/campaign-response-targeting-model.ipynb`, section 1.13) for the full traceable issue log. In summary: 82 missing values across 4 columns (median-imputed), implausible birth years and future enrollment dates (replaced with median), a small number of negative/extreme spending values (capped or zeroed), and 7 non-standard `Marital_Status` entries (remapped).
