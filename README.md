# Telecom Customer Churn Analysis

Predictive modelling of customer churn for a telecommunications provider, using Python and scikit-learn. The project covers exploratory data analysis, preprocessing, a comparison of six classification algorithms, and a written report of the findings.

**Research question:** How do different machine learning algorithms perform in predicting customer churn in the telecommunications industry, and to what extent can preprocessing and visualisation help explain churn behaviour and select the best model for deployment?

📄 **Full report (19 pages):** [`report/Telecom_Churn_Report.pdf`](report/Telecom_Churn_Report.pdf) (Word version: [`.docx`](report/Telecom_Churn_Report.docx)). It contains the abstract, objectives, data description, factor-by-factor analysis, correlation matrix, model interpretation, conclusion and future research.
📓 **Notebook:** [`notebooks/telecom_churn_analysis.ipynb`](notebooks/telecom_churn_analysis.ipynb)

---

## Key findings

The exploratory analysis points to a consistent churn profile:

| Factor | What the analysis shows |
|---|---|
| **Contract type** | Month-to-month customers churn the most; churn on one-year and two-year contracts is almost negligible |
| **Tenure** | Churn is concentrated in the first 30 months, peaking between 13 and 17 months ("early churn") |
| **Monthly charges** | Above roughly $70 a month, churn overtakes retention |
| **Total charges** | Churn is more common among customers with low total charges ($0–$2,000) |
| **Support and protection services** | Customers without tech support, online security or device protection churn more |
| **Household** | Customers without a partner or without dependents churn more |
| **Correlations** | Tenure and total charges are strongly correlated (0.85), total and monthly charges moderately (0.64), monthly charges and tenure weakly (0.25) |

<p align="center">
  <img src="images/contract_vs_churn.png" width="48%" alt="Contract type and churn"/>
  <img src="images/tenure_vs_churn.png" width="48%" alt="Tenure distribution by churn status"/>
</p>
<p align="center">
  <img src="images/monthly_charges_vs_churn.png" width="48%" alt="Monthly charges distribution by churn status"/>
  <img src="images/correlation_matrix.png" width="40%" alt="Correlation matrix of tenure, monthly charges and total charges"/>
</p>

**Business implication:** retention effort is best focused on new, month-to-month, higher-priced customers who lack support and protection add-ons. Practical levers include onboarding in the first year, incentives to move to longer contracts, and bundling tech support and security services.

---

## Model comparison

Six classifiers were trained through the same preprocessing pipeline and evaluated on a held-out 20% test set (`random_state=42`).

| Model | Accuracy |
|---|---|
| Support Vector Machine | **0.80** |
| Random Forest | 0.75 |
| Logistic Regression | 0.75 |
| K-Nearest Neighbors | 0.75 |
| Neural Network (MLP) | 0.75 |
| Decision Tree | 0.70 |

> ⚠️ **Read these numbers with care.** As described in the report, the models were trained on a convenience sample of the **first 100 records** of the dataset (76 retained, 24 churned), which leaves only **20 customers in the test set**. One customer is therefore worth 5 percentage points of accuracy. Always predicting "No churn" would score 70% on this test set, so the differences between models here are not statistically meaningful. The comparison shows the workflow; it is not a ranking of the algorithms. See *Limitations and next steps* below.

---

## Methodology

1. **Data inspection:** checked missing values and duplicates (none in the sample), dropped `customerID`.
2. **Exploratory analysis:** count plots of every categorical feature against churn, distribution and KDE plots for tenure, monthly charges and total charges, a correlation matrix, an IQR outlier check and a target balance check.
3. **Preprocessing:** label encoding of categorical features and the target, then a scikit-learn `ColumnTransformer` pipeline:
   - numeric features (`tenure`, `MonthlyCharges`, `TotalCharges`): median imputation and standard scaling
   - categorical features: most-frequent imputation and one-hot encoding
4. **Modelling:** Random Forest, Support Vector Machine, Logistic Regression, Decision Tree, K-Nearest Neighbors and a Neural Network (MLP), each wrapped in the same pipeline.
5. **Evaluation:** accuracy on an 80/20 train/test split.

---

## Repository structure

```
Telecom-churn-analysis/
├── README.md
├── requirements.txt
├── data/
│   └── telcom_churn_project.csv        # full dataset (7,043 customers)
├── notebooks/
│   └── telecom_churn_analysis.ipynb    # EDA, preprocessing, modelling
├── report/
│   ├── Telecom_Churn_Report.pdf
│   ├── Telecom_Churn_Report.docx
│   ├── Telecom_Churn_Presentation.pdf
│   └── Telecom_Churn_Presentation.pptx
└── images/                             # charts used in this README
```

## How to run

```bash
git clone https://github.com/Statwriter22/Telecom-churn-analysis.git
cd Telecom-churn-analysis
pip install -r requirements.txt
jupyter notebook notebooks/telecom_churn_analysis.ipynb
```

The notebook reads the first 100 rows of the CSV, matching the sample used in the report.

## Data

The Telco Customer Churn dataset, sourced from Kaggle: 7,043 customers and 20 features covering demographics (gender, senior citizen, partner, dependents), account information (tenure, contract, billing, payment method, monthly and total charges) and subscribed services (phone, internet, security, backup, protection, tech support, streaming). The target is `Churn` (Yes/No).

---

## Limitations and next steps

- **Use the full dataset.** Re-train on all 7,043 customers instead of the 100-record sample.
- **Stratified cross-validation** in place of a single 20-row test split, to get stable estimates and confidence intervals.
- **Better metrics.** Churn is an imbalanced problem (about 26% churn in the full data), so report precision, recall, F1 and ROC-AUC alongside accuracy, and compare against a majority-class baseline.
- **Tune and explain.** Hyperparameter search, class-imbalance handling (class weights or resampling), and feature importance or SHAP values to turn the model into retention actions.
- **Fit preprocessing inside the training folds only,** so no information from the test data leaks into encoding or scaling.

## References

- Coussement, K., & Van den Poel, D. (2008). Churn prediction in subscription services: an application of support vector machines while comparing two parameter-selection techniques. *Expert Systems with Applications, 34*(1), 313–327.
- Hu, X. (2005). A data mining approach for retailing bank customer attrition analysis. *Applied Intelligence, 22*(1), 47–60.
- Amin, A., Anwar, S., Adnan, A., Nawaz, M., Alawfi, K., Hussain, A., & Huang, K. (2017). Customer churn prediction in the telecommunication sector using a rough set approach. *Neurocomputing, 237*, 242–254.

## Author

**Daivin Nganga Njoroge**: Statistician (BSc Statistics, Jomo Kenyatta University) · [LinkedIn](https://www.linkedin.com/in/daivin-nganga-247512261/) · GitHub: [@Statwriter22](https://github.com/Statwriter22)
