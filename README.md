# Precision Betting: ML-Driven Sports Arbitrage & EV Maximization

![Python](https://img.shields.io/badge/Language-Python-3776AB.svg)
![Topic](https://img.shields.io/badge/Domain-FinTech_/_Quant-green.svg)
![Method](https://img.shields.io/badge/Method-Ensemble_Learning-orange.svg)

## 📌 Project Overview
This project applies machine learning to the sports betting market to identify "Edges"—scenarios where the statistical probability of an outcome is higher than the implied probability offered by bookmakers. By calculating Expected Value (EV) and detecting arbitrage opportunities, the system aims to treat sports betting as a disciplined investment asset class.

## 📊 Business Problem
Sports betting markets are often influenced by public sentiment rather than pure statistics, creating price discrepancies. This project seeks to automate the detection of these inefficiencies to ensure long-term profitability through mathematical superiority rather than "luck."



## 🛠️ Technical Stack
- **Language:** Python
- **Libraries:** `Scikit-learn`, `XGBoost`, `Pandas`, `NumPy`, `Matplotlib`
- **Models:** Random Forest Regressor, Gradient Boosting (XGBoost)
- **Evaluation:** Brier Score, Log-Loss, ROI Tracking

## 🚀 Key Features
- **Probability Modeling:** Built ensemble models to predict game outcomes based on historical performance metrics and situational variables.
- **Expected Value (EV) Calculation:** Automated comparison engine that flags bets where $P(win) \times Odds > 1$.
- **Arbitrage Detection:** Scans multiple "bookmaker" data points to identify guaranteed profit margins through offsetting bets.
- **Market Sensitivity Analysis:** Evaluates how odds move in response to public betting volume vs. sharp money indicators.



## 📈 Key Insights & Results
- **Model Accuracy:** Achieving Confidence (60% Precision): We saw in the evaluation that the Random Forest can deliver 60% Precision. What that means for our app is huge: when we tell a user there's a profitable edge, we're right 60% of the time. That level of confidence is more than enough to beat the bookmaker's "vig" and reliably grow a bankroll. The PR Curve shows we can achieve this without sacrificing too much Recall.


## 📂 Project Structure
```text
├── models/             # Trained Random Forest and XGBoost models
├── notebooks/          # Exploratory Data Analysis and Backtesting logic
└── README.md           # Project documentation
