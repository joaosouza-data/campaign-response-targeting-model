# Campaign Response Targeting Model

Predicting which customers will respond to a marketing campaign — and translating that prediction into a targeting strategy that maximizes profit, not just accuracy.

## The business problem

A retail company runs marketing campaigns by contacting its customer base and offering a promotion. Contacting a customer costs money (€3 per contact); a response generates revenue (€11 per response). Contacting everyone is the default approach, but it is also the least profitable one: most customers never respond, so mass campaigning burns budget on people who were never going to buy.

The question this project answers is not "will this customer respond?" in isolation. It's: **given a fixed cost per contact and revenue per response, who should the Marketing Department actually contact to maximize net profit?**

## The result

At baseline, only 14.8% of customers respond to a campaign. Contacting the entire customer base loses money: **€913 in revenue against €1,680 in contact costs, a net loss of €767.**

The model ranks customers by predicted response probability. Targeting the **top 20%** of that ranked list captures 70% of all actual responders while contacting less than a quarter of the customer base — turning a €767 loss into a **€302 net profit**.

| Contact depth | Customers targeted | Responders found | Recall | Net profit |
|---|---|---|---|---|
| Top 10% | 56 | 37 | 44.6% | €239 |
| Top 15% | 84 | 50 | 60.2% | €298 |
| **Top 20%** | **112** | **58** | **69.9%** | **€302 (peak)** |
| Top 30% | 168 | 68 | 81.9% | €244 |
| Top 50% | 280 | 79 | 95.2% | €29 |
| 100% (no model) | 560 | 83 | 100% | **-€767** |

*(figures from the test set, 560 customers, 83 actual responders)*

![Profit and gain curves](reports/figures/07_profit_gain_curves.png)

The profit curve peaks and then declines — past a certain contact depth, every additional customer contacted is more likely to be a non-responder, so cost grows faster than revenue. The gain chart shows the same story from a different angle: with random targeting, capturing 70% of responders means contacting 70% of the list; with the model, it takes 20%.

## Approach

**1. Business & data understanding.** Defined the target (`Response`), the class imbalance problem (only 15% of customers respond, so accuracy alone is a misleading metric), and which columns to exclude before modeling (customer ID, and two zero-variance columns).

**2. Data cleaning.** Fixed missing values (median imputation, all under 2.5% of any column), implausible values (birth years implying 100+ year old customers, enrollment dates in the future, negative spending), and non-standard categories (`Marital_Status` values like "Absurd" and "YOLO" remapped to "Single"). Every decision is logged in a traceable issue table before any fix is applied — see the notebook, section 1.13.

**3. Feature engineering.** Aggregated 6 correlated spending columns into `TotalSpend`, 4 purchase-channel columns into `TotalPurchases`, and prior campaign flags into `Total_Accepted_Prev` — the single strongest predictor in the dataset (response rate jumps from ~8% with 0 prior acceptances to over 90% with 4).

![Key predictor analysis](reports/figures/03_key_predictor_analysis.png)

**4. Modeling.** Compared a Dummy baseline, Logistic Regression, Random Forest, and Gradient Boosting, each tuned via 5-fold stratified cross-validation (`GridSearchCV`, optimizing ROC-AUC). Class weights handle the imbalance; threshold selection is done via out-of-fold predictions on the training set only, to avoid leaking test-set information into the decision threshold.

| Model | ROC-AUC | F1 (responders) | False alarms | Missed responders |
|---|---|---|---|---|
| **Logistic Regression (tuned)** | **0.899** | **0.625** | 38 | **28** |
| Gradient Boosting (tuned) | 0.879 | 0.607 | **34** | 32 |
| Random Forest (tuned) | 0.863 | 0.534 | 57 | 32 |

![ROC curve comparison](reports/figures/06_roc_curves_comparison.png)

Logistic Regression was selected: highest ROC-AUC and F1, fewest missed responders (each a lost €11), and — unlike the ensemble models — its coefficients are directly interpretable, which matters when the output has to be explained to a non-technical marketing stakeholder rather than just deployed as a black box.

**5. Business translation.** Built a targeting simulation that converts predicted probabilities into the profit table above, plus a calibration check (reliability diagram) to confirm the probabilities themselves can be trusted for ranking, not just the classification labels.

## Why this isn't just another classification exercise

Most "predict customer response" projects stop at reporting AUC or accuracy. The number that actually matters to a marketing department is euros, not AUC — so this project's evaluation layer is a profit simulation, not just a confusion matrix. The threshold used for the final classification metrics was chosen on out-of-fold training predictions, not the test set, so the reported numbers reflect what would actually happen in production, not an optimistic best case picked in hindsight.

## Key drivers of response

1. **Prior campaign acceptance** — by far the strongest signal. A customer who accepted a previous campaign is far more likely to accept the next one.
2. **Customer tenure** — longer-standing customers respond at higher rates.
3. **Recency** — customers who haven't purchased recently are hard to re-engage.
4. **Education and income** — both correlate positively with response.
5. **Children at home** — a consistent negative predictor, likely reflecting competing spending priorities.

## Limitations

- Trained on a single historical campaign; response patterns may shift if the campaign type or customer base changes.
- The €3/€11 cost and revenue figures are fixed inputs from the business case. If they change, the optimal contact depth needs to be recalculated — it isn't a fixed 20% rule, it's a function of the cost-revenue ratio.
- The model would benefit from periodic recalibration in production, monitored via the same reliability-diagram approach used here.

## Repository structure

```
├── notebooks/
│   └── campaign-response-targeting-model.ipynb   # full analysis, EDA to business simulation
├── reports/
│   └── figures/                                   # key visualizations
├── data/
│   └── README.md                                  # data dictionary and source
├── requirements.txt
└── LICENSE
```

## Tech stack

Python, pandas, scikit-learn (Logistic Regression, Random Forest, Gradient Boosting, GridSearchCV), matplotlib, seaborn.

## Data source

[Marketing Campaign dataset](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign), Kaggle. See `data/README.md` for the full data dictionary.
