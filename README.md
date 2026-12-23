# Predicting Market Direction Using Logistic Regression

## Overview

In this project, I investigated whether historical price data and commonly used technical indicators could help me predict the direction of future returns in financial markets.

My objective was to determine whether a logistic regression model could identify patterns in historical market behavior that provide predictive information beyond a simple majority class baseline.

I examined three markets:

1. EUR/USD
2. Gold (XAU/USD)
3. S&P 500

I used daily historical data covering approximately 2006 to 2025, obtained through MetaTrader 5.

My results were generally weak and inconsistent. Most configurations demonstrated little predictive ability beyond the baseline. One S&P 500 configuration produced a more encouraging test result, but its validation performance did not provide sufficient support for concluding that I had identified a reliable predictive relationship.

I ultimately concluded the experiment without identifying a sufficiently robust model.

## Research Hypothesis

My main hypothesis was that recent price behavior and technical indicators contain information that could help predict whether a market's future return would be positive or negative.

More specifically, I wanted to investigate whether logistic regression could use historical price derived features to classify future returns into two categories:

1. Positive return (1)
2. Non positive return (0)

I also examined whether predictive performance differed depending on how frequently I made predictions and how long positions were held.

## Data and Markets

I collected daily OHLC data for three financial markets:

| Market | Instrument | Historical data begins |
|---|---|---|
| EUR/USD | EURUSD | January 2006 |
| Gold | XAUUSD | July 2006 |
| S&P 500 | SPX500 | January 2006 |

The datasets included daily opening, high, low, and closing prices, as well as tick volume, volume, and spread information.

For my initial modeling approach, I focused exclusively on price derived predictors. I did not include volume or spread as model predictors.

## Predictors

I calculated eleven features using historical closing prices:

| Predictor | Description |
|---|---|
| Return_1D | Return over the previous 1 trading day |
| Return_2D | Return over the previous 2 trading days |
| Return_3D | Return over the previous 3 trading days |
| Return_5D | Return over the previous 5 trading days |
| Return_10D | Return over the previous 10 trading days |
| Return_20D | Return over the previous 20 trading days |
| Volatility_5D | Rolling standard deviation of daily returns over 5 days |
| Volatility_20D | Rolling standard deviation of daily returns over 20 days |
| Price_vs_SMA20 | Percentage difference between closing price and its 20 day moving average |
| Price_vs_SMA50 | Percentage difference between closing price and its 50 day moving average |
| RSI_14 | Relative Strength Index calculated over 14 days |

I used the same predictors across all three markets to maintain consistency and comparability.

No external macroeconomic variables, sentiment data, or additional technical indicators were included.

## Prediction and Trading Framework

I investigated three prediction schedules:

1. Every 2 trading days
2. Every 3 trading days
3. Every 5 trading days

For each schedule, I evaluated two different prediction targets:

1. **One day holding period:** Predict whether the return from the next trading day's opening price to its closing price would be positive.
2. **Full horizon holding period:** Predict whether the return from the next trading day's opening price to the closing price at the end of the prediction horizon would be positive.

I calculated future returns using:

\[
R_{nD} = \frac{Close_{t+n}}{Open_{t+1}} - 1
\]

Where:

* \(t\) represents the prediction date.
* \(n\) represents the prediction horizon.
* Entry occurs at the next trading day's open.
* Exit occurs at the closing price after the specified holding period.

I generated predictions at non overlapping intervals corresponding to each schedule.

This gave me six model configurations per market.

## Methodology

### Data Preparation

I cleaned and sorted the historical data chronologically.

I calculated the eleven predictors and future return targets for each market. I excluded observations with missing predictor or target values from the modeling datasets.

### Model

I selected logistic regression as my initial classification algorithm.

Each model used:

* StandardScaler for feature standardization.
* LogisticRegression from scikit learn.
* The same eleven predictors across all markets and configurations.

I maintained the same methodology and model settings across all three markets to ensure comparability.

### Training, Validation and Testing

I divided the data chronologically:

| Dataset | Proportion |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

I initially fitted each model using the training data and evaluated its performance on the validation data.

After validation, I refitted the models using the combined training and validation datasets. I then evaluated their final performance on the previously unseen test datasets.

I did not use the test datasets for model fitting.

### Evaluation Metrics

I used four evaluation metrics:

* **Accuracy:** Percentage of correctly classified observations.
* **ROC AUC:** Measures the model's ability to distinguish positive from negative outcomes across classification thresholds.
* **Log Loss:** Evaluates the quality of predicted probabilities, penalizing confident incorrect predictions.
* **Brier Score:** Measures the mean squared error of predicted probabilities.

I compared each model against a baseline.

For accuracy, the baseline always predicted the majority class in the training data. For Log Loss and Brier Score, I used the positive class frequency in the training data as a constant predicted probability.

## Results

### EUR/USD

My EUR/USD models generally demonstrated weak predictive performance.

The best validation AUC was 0.5653 for the 3 day schedule with a 3 day holding period.

However, the corresponding test AUC was 0.4727, indicating that the validation result did not carry over to the test period.

Other configurations also produced inconsistent results, with most test AUC scores close to or below 0.50.

### Gold (XAU/USD)

Gold produced similarly weak and inconsistent results.

The strongest validation AUC was 0.5676 for the 3 day schedule with a 3 day holding period. Its test AUC was 0.5524.

However, test accuracy was 53.62%, below the baseline accuracy of 57.61%.

I did not identify a configuration that demonstrated consistent improvements across the evaluation metrics.

### S&P 500

The S&P 500 produced my most interesting individual result.

The 5 day schedule with a 5 day holding period achieved 64.85% test accuracy, compared with a baseline accuracy of 61.82%.

It also outperformed the baseline on both probability metrics.

However, its validation performance was considerably weaker, and its validation accuracy was below the baseline.

### Test Results Summary

The following table summarizes the final test results for all 18 configurations.

| Market | Schedule | Target | Accuracy | Baseline Accuracy | AUC |
|---|---:|---:|---:|---:|---:|
| EUR/USD | 2D | 1D | 53.64% | 47.09% | 0.5323 |
| EUR/USD | 2D | 2D | 50.00% | 51.70% | 0.4954 |
| EUR/USD | 3D | 1D | 43.64% | 45.09% | 0.4811 |
| EUR/USD | 3D | 3D | 46.91% | 46.18% | 0.4727 |
| EUR/USD | 5D | 1D | 50.30% | 56.36% | 0.4462 |
| EUR/USD | 5D | 5D | 50.91% | 46.67% | 0.5664 |
| Gold | 2D | 1D | 50.36% | 54.96% | 0.4793 |
| Gold | 2D | 2D | 51.09% | 56.90% | 0.4800 |
| Gold | 3D | 1D | 48.19% | 52.17% | 0.4936 |
| Gold | 3D | 3D | 53.62% | 57.61% | 0.5524 |
| Gold | 5D | 1D | 53.61% | 53.01% | 0.4958 |
| Gold | 5D | 5D | 54.82% | 57.83% | 0.4856 |
| S&P 500 | 2D | 1D | 53.04% | 53.77% | 0.5656 |
| S&P 500 | 2D | 2D | 58.15% | 57.66% | 0.5142 |
| S&P 500 | 3D | 1D | 52.92% | 53.65% | 0.5009 |
| S&P 500 | 3D | 3D | 59.12% | 59.49% | 0.4653 |
| S&P 500 | 5D | 1D | 50.30% | 54.55% | 0.4683 |
| S&P 500 | 5D | 5D | **64.85%** | **61.82%** | **0.5534** |

*All figures are from the final test datasets. Accuracy baselines are based on the training set majority class. An AUC of 0.50 represents random ranking performance.*

## Conclusion

My results did not provide sufficient evidence that the selected price derived features could consistently predict future market direction using logistic regression.

Although a few configurations showed promising individual metrics, their performance was generally inconsistent between validation and testing.

The S&P 500 5 day configuration was my most interesting result, achieving 64.85% test accuracy against a 61.82% baseline. However, its weaker validation performance and relatively small test sample of 165 observations make it insufficient evidence of a robust predictive model.

I decided not to pursue further parameter tuning or indicator selection. Given the inconsistent results, additional optimization risked fitting historical noise rather than identifying a genuine predictive relationship.

I therefore concluded the experiment as an exploratory study with predominantly negative findings.

It is important to distinguish directional prediction from actual trading profitability. I did not conduct a complete trading backtest incorporating transaction costs, execution slippage, or position sizing rules. Consequently, I cannot conclude that any of the tested configurations would have generated profitable trades.

## Tools and Libraries

* Python
* Pandas
* NumPy
* Scikit learn
* MetaTrader 5
* Jupyter Notebook

## Acknowledgment

I used AI tools to assist with parts of the code development, debugging, and understanding of statistical and machine learning concepts.

The original research idea, hypothesis, analytical direction, and interpretation of the findings were my own.
