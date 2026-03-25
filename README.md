![Graph](graph.png)
# 📊 Trader Behavior Analysis using Market Sentiment (Fear & Greed Index)

## 📌 Project Overview
In financial markets, trader behavior is heavily influenced by emotions such as fear and greed. This project aims to analyze how market sentiment (measured using the Fear & Greed Index) impacts trading performance.

The objective is to identify patterns in trader behavior under different market conditions and derive actionable insights that can help in better decision-making and risk management.

---

## 🎯 Problem Statement
Traders often make irrational decisions during extreme market conditions (panic selling during fear or overbuying during greed). 

This project answers:
- How does market sentiment affect trading performance?
- Do traders perform better in Greed or Fear conditions?
- What strategies can improve performance based on sentiment?

---

## 📂 Dataset Description

### 1. Fear & Greed Index Dataset
- `timestamp`
- `value` (0–100 sentiment score)
- `classification` (Fear, Greed, Extreme Fear, etc.)
- `date`

### 2. Historical Trading Data
- Account details
- Execution price
- Trade size (tokens & USD)
- Buy/Sell side
- Timestamp
- Profit & Loss (PnL)

---

## ⚙️ Data Processing Steps

1. Data Cleaning
   - Handled missing values
   - Removed duplicates
   - Converted timestamps into datetime format

2. Data Transformation
   - Standardized column formats
   - Extracted relevant features

3. Data Merging
   - Joined trading data with sentiment data using date

---

## 📊 Exploratory Data Analysis (EDA)

- Distribution of trades across sentiment categories
- Average PnL by sentiment type
- Trade volume analysis
- Time-based trading behavior

---

## 📈 Data Visualization

Used visualizations to understand trends:
- Bar charts (PnL vs Sentiment)
- Count plots (Trade frequency)
- Line plots (Sentiment over time)

Libraries used:
- Matplotlib
- Seaborn

---

## 🔍 Key Insights

- ✅ Traders perform significantly better during **Greed phases**
- ⚠️ **Extreme Fear conditions** often lead to losses
- ⚖️ Neutral markets show stable but moderate returns
- 📉 High volatility increases risk → proper risk management required

---

## 💡 Recommendations

- Avoid trading heavily during Extreme Fear
- Focus on trading during stable or Greed phases
- Use risk management strategies in volatile markets
- Combine sentiment analysis with technical indicators

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
 ---
## 🚀 Real-World Use Case

This analysis can be used by:
- Retail traders to improve decision-making
- Quant analysts for strategy building
- Fintech companies for sentiment-based trading systems

---
## 📌 Conclusion
Market sentiment has a direct impact on trading performance. Understanding emotional trends in the market can significantly improve trading strategies and reduce losses.
---
## 🙋‍♂️ Author
**Vishal Kumar**  
Aspiring Data Analyst / Data Scientist
---
## 📁 Project Structure
