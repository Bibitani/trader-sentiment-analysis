# Trader Performance vs Market Sentiment Analysis

## 📌 Objective

This project analyzes how Bitcoin market sentiment (Fear/Greed Index) relates to trader behavior and performance on Hyperliquid. 

The objective is to determine whether sentiment regimes influence:
- Profitability
- Trading activity
- Risk-taking behavior

and to derive actionable trading strategy insights.

---

## 📊 Datasets

1. **Bitcoin Fear & Greed Index**
   - Daily sentiment classification (Fear / Greed / Neutral)

2. **Hyperliquid Historical Trader Data**
   - Trade-level execution data
   - Includes PnL, trade size, direction, timestamp, and account ID

---

## ⚙️ Methodology

1. Data cleaning and timestamp alignment  
2. Regime simplification (Extreme Fear → Fear, etc.)  
3. Daily trader-level aggregation:
   - Daily PnL
   - Trade count
   - Average trade size
   - Win rate
   - PnL volatility proxy
4. Regime-based performance comparison
5. Behavioral analysis (size, activity, bias)
6. Trader segmentation (High vs Low activity)

---

## 🔍 Key Insights

1. Preliminary evidence suggests higher average profitability during Fear regimes.
2. Profitability during Fear appears primarily driven by increased activity and exposure rather than improved win rate.
3. High-activity traders generate the majority of profits across regimes.
4. Neutral regimes show reduced profitability and weaker win rates.
5. Higher returns during active regimes are accompanied by elevated volatility.

---

## 🎯 Strategy Implications

- Implement regime-aware position sizing.
- Introduce activity-based risk tiering.
- Reduce participation during low-volatility (Neutral) regimes.
- Apply volatility-adjusted exposure controls.

---

## ⚠️ Limitations

- Analysis is based on a limited overlapping sample window.
- Results are descriptive and not statistically validated.
- Further analysis with extended data is recommended.

---

## 🚀 How to Run

1. Clone the repository
2. Install dependencies:
3. Open the notebook:

---

## 📦 Requirements

- pandas
- numpy
- matplotlib
- seaborn
- scipy (optional, if statistical tests included)



