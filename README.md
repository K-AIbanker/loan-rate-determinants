# Bank Loan Rate Determinants Analysis

## Project Overview

This project analyzes the determinants of bank loan rates in Korea using monthly financial and economic data from January 2016 to June 2026.

The main objective is to identify which factors are most closely associated with changes in bank loan rates.

The analysis focuses on:

- Bank of Korea Base Rate
- Bank Deposit Rate
- CD 91-day Rate
- Leading Economic Indicator
- 3-Year Treasury Bond Rate

---

## Research Questions

1. How strongly are the Base Rate and Loan Rate related?
2. Does the change in bank deposit rates explain changes in loan rates?
3. Do interest rate changes affect loan rates with a time lag?
4. Does the economic cycle provide additional explanatory power?
5. Does the market interest rate represented by the 3-Year Treasury Rate provide additional explanatory power?

---

## Data

### Analysis Period

**2016-01 ~ 2026-06**

### Dependent Variable

- Bank Loan Rate

### Independent Variables

- Bank of Korea Base Rate
- Bank Deposit Rate
- CD 91-day Rate
- Leading Economic Indicator
- 3-Year Treasury Bond Rate

### Data Source

- Bank of Korea ECOS Open API

---

## Methodology

The analysis was conducted progressively to avoid relying on a single regression specification.

### 1. Correlation Analysis

The correlation between the Base Rate and Loan Rate was examined.

### 2. Simple Linear Regression

A simple regression was conducted using the Base Rate as the only explanatory variable.

### 3. Multiple Linear Regression

Additional financial variables were introduced to identify their independent relationships with loan rates.

### 4. Change-based Analysis

Because interest rate levels showed strong comovement and multicollinearity, monthly changes were used for the main short-term analysis.

### 5. Lag Analysis

1-month and 2-month lagged changes were introduced to examine delayed effects.

### 6. Economic Cycle Analysis

The Leading Economic Indicator was added to examine whether economic conditions provide additional explanatory power.

### 7. Market Rate Analysis

The 3-Year Treasury Bond Rate was added as a market interest rate variable.

### 8. Model Diagnostics

The following diagnostics were conducted:

- Variance Inflation Factor (VIF)
- Durbin-Watson Test
- Jarque-Bera Test
- Breusch-Pagan Test
- HC3 Robust Standard Errors

---

# Key Findings

## 1. Base Rate and Loan Rate showed a very strong long-term relationship

The correlation coefficient between the Base Rate and Loan Rate was:

**0.9685**

A simple regression using only the Base Rate produced:

**R-squared = 0.9381**

The estimated relationship was:

`Loan Rate = 2.3819 + 0.7600 × Policy Rate`

This indicates a very strong relationship in interest rate levels.

However, level-based models showed substantial multicollinearity when multiple market interest rate variables were introduced.

---

## 2. Multicollinearity was severe in level-based models

For example, when the Base Rate and CD 91-day Rate were included together:

**VIF = 54.19**

Similarly, the Base Rate and Deposit Rate showed a VIF of approximately:

**22.12**

Because of this, monthly changes were used for the main regression analysis.

---

## 3. Deposit Rate was the most consistent explanatory variable

After converting the variables into monthly changes and introducing lagged effects, changes in bank deposit rates consistently showed significant positive relationships with loan rate changes.

In the final model using HC3 Robust Standard Errors:

| Variable | Coefficient | Robust p-value |
|---|---:|---:|
| Δ Deposit Rate (t) | 0.4628 | < 0.001 |
| Δ Deposit Rate (t-1) | 0.1799 | 0.040 |
| Δ Deposit Rate (t-2) | 0.1603 | 0.048 |

This suggests that changes in bank funding costs were more consistently associated with short-term loan rate movements than the Base Rate itself.

---

## 4. Economic variables provided additional explanatory power

Adding the Leading Economic Indicator improved the model.

Adjusted R-squared increased from:

**0.750 → 0.765**

A nested model F-test showed:

**p-value = 0.0187**

indicating that the addition of the economic variables provided statistically significant additional explanatory power.

However, the coefficient direction did not support the simple hypothesis that weaker economic conditions necessarily lead to higher loan rates.

Therefore, the economic result should be interpreted as an observed statistical relationship rather than a causal conclusion.

---

## 5. The 3-Year Treasury Rate did not provide significant additional explanatory power

After adding the 3-Year Treasury Rate:

- Coefficient = **0.0671**
- HC3 Robust p-value = **0.2098**

The additional explanatory power of the Treasury rate was therefore not statistically significant in the final model.

---

## Model Comparison

| Model | Description | Adjusted R-squared |
|---|---|---:|
| Model 1 | Δ Policy Rate | 0.296 |
| Model 2 | + Δ Deposit Rate | 0.677 |
| Model 3 | + 1-month Lag | 0.729 |
| Model 4 | + 2-month Lag | 0.750 |
| Model 5 | + Economic Variables | 0.765 |
| Final Model | + 3-Year Treasury Rate | **0.768** |

### Model Comparison

![Model Comparison](figures/03_model_comparison.png)

---

# Key Visualizations

## Policy Rate and Loan Rate

![Policy Rate and Loan Rate](figures/01_policy_vs_loan.png)

## Policy Rate vs Loan Rate

![Policy Rate vs Loan Rate](figures/02_policy_loan_scatter.png)

## Actual vs Predicted Loan Rate Changes

![Actual vs Predicted](figures/04_actual_vs_predicted.png)

---

# Final Model Diagnostics

The final model produced:

- **R-squared:** 0.7876
- **Adjusted R-squared:** 0.7684
- **Durbin-Watson:** 2.30
- **Maximum VIF:** below 4

The Breusch-Pagan test indicated heteroskedasticity, so HC3 Robust Standard Errors were used for the final significance tests.

---

# Final Conclusion

The analysis suggests that bank loan rates and the Bank of Korea Base Rate move very closely together in the long run.

However, when focusing on monthly changes and controlling for lagged financial variables, changes in bank deposit rates showed the most consistent statistically significant relationship with changes in loan rates.

The results therefore suggest that short-term loan rate movements may be more closely associated with banks' funding costs than with changes in the Base Rate alone.

Economic variables provided additional explanatory power, while the 3-Year Treasury Rate did not show significant additional explanatory power in the final model.

These findings describe statistical relationships in the observed data and should not be interpreted as definitive causal effects.

---

# Limitations

This project has several limitations.

1. The analysis uses observational data and does not establish causal relationships.
2. The economic cycle is represented primarily by the Leading Economic Indicator.
3. Bank-specific factors such as borrower credit risk, bank-level pricing strategies, lending competition, and regulatory policies are not fully included.
4. The model does not capture all potential determinants of bank loan pricing.

---

# Project Structure

```text
loan-rate-determinants/
│
├── code/
│   ├── 01_data_collection.py
│   ├── 02_data_preprocessing.py
│   ├── 03_eda.py
│   └── 04_regression.py
│
├── data/
│   ├── actual_vs_predicted.csv
│   ├── breusch_pagan_results.csv
│   ├── final_regression_results.csv
│   ├── model_comparison.csv
│   └── vif_results.csv
│
├── figures/
│   ├── 01_policy_vs_loan.png
│   ├── 02_policy_loan_scatter.png
│   ├── 03_model_comparison.png
│   └── 04_actual_vs_predicted.png
│
├── .gitignore
├── README.md
└── requirements.txt
