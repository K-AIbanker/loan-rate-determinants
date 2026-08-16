# Bank Loan Rate Determinants Analysis

## Project Overview

This project analyzes the determinants of bank loan rates in Korea using monthly financial and economic data from January 2016 to June 2026.

The analysis focuses on the relationship between bank loan rates and:

- Bank of Korea Base Rate
- Deposit Rates
- CD 91-day Rate
- 3-Year Treasury Bond Rate
- Leading Economic Indicator

## Research Questions

1. How strongly are loan rates related to the Base Rate?
2. Does the change in bank deposit rates explain loan rate changes?
3. Does the effect of interest rate changes appear with a time lag?
4. Does the economic cycle provide additional explanatory power?
5. What factors are most strongly associated with changes in loan rates?

## Methodology

- Correlation Analysis
- Simple Linear Regression
- Multiple Linear Regression
- Monthly Change Analysis
- Lagged Variable Analysis
- Variance Inflation Factor (VIF)
- Durbin-Watson Test
- Breusch-Pagan Test
- HC3 Robust Standard Errors

## Key Findings

### 1. Strong relationship between Base Rate and Loan Rate

The correlation coefficient between the Base Rate and Loan Rate was 0.9685.

A simple regression using only the Base Rate produced an R-squared of 0.9381.

### 2. Deposit Rate was consistently significant

In the change-based regression models, changes in bank deposit rates showed a significant positive relationship with changes in loan rates.

### 3. Lagged effects were observed

Changes in deposit rates remained significantly associated with loan rate changes with time lags.

### 4. Economic variables provided additional explanatory power

Adding the Leading Economic Indicator improved the model, although the direction of its coefficient did not support the simple hypothesis that weaker economic conditions necessarily lead to higher loan rates.

### 5. Treasury 3-Year Rate

The additional explanatory power of the 3-Year Treasury Bond Rate was not statistically significant in the final model.

## Model Diagnostics

The final model showed:

- Adjusted R-squared: 0.7684
- Durbin-Watson: 2.30
- Maximum VIF: below 4
- Breusch-Pagan test indicated heteroskedasticity
- HC3 robust standard errors were therefore used for final significance testing

## Limitations

This analysis uses observational data and therefore does not establish causal relationships.

The model also does not fully capture factors such as borrower credit risk, bank-specific pricing strategies, loan competition, regulatory policies, and individual bank spread policies.

## Data Source

- Bank of Korea ECOS Open API

## Tools

- Python
- Pandas
- Matplotlib
- Statsmodels
- REST API
- GitHub