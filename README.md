# Bitcoin-Market-Sentiment-and-Historical-Trader-data-Hyperliquid-
Data Science internship Project- Internshala
# Trader Behavior Analysis Using Market Sentiment

## Project Overview
This project analyzes how cryptocurrency traders behave under different market sentiment conditions using the Fear & Greed Index.

The analysis explores whether trader performance and behavior change during Fear vs Greed market conditions.

Dataset includes:
- 211,224 trading records
- 2,644 sentiment records from the Fear & Greed Index

---

## Features of the Project

The project includes:

- Data cleaning and preprocessing
- Sentiment alignment with trading data
- Key trader metrics:
  - Daily PnL
  - Win rate
  - Trade frequency
  - Long vs Short ratio
- Trader segmentation
- Sentiment vs performance analysis
- Simple predictive model
- Interactive Streamlit dashboard

---

## Project Structure

```
project-folder
│
├── fear_greed_index.csv
├── historical_data.csv
├── merged_data.csv
├── analysis.ipynb
├── app.py
└── README.md
```

---

## Installation

Install the required libraries:

```
pip install pandas matplotlib scikit-learn streamlit
```

---

## How to Run the Analysis

Run the Jupyter notebook:

```
jupyter notebook
```

Open:

```
analysis.ipynb
```

This notebook performs:

- data loading
- preprocessing
- sentiment merging
- behavioral analysis
- trader segmentation

---

## Running the Dashboard

Start the Streamlit dashboard:

```
streamlit run app.py
```

The dashboard will open in your browser and allow exploration of:

- trader profitability
- sentiment distribution
- PnL visualization

---

## Key Insights

- Traders show a slight bearish bias (Long/Short ratio ≈ 0.95).
- Trading activity spikes during volatile market periods.
- Trade sizes vary significantly, ranging from small retail trades to large institutional trades.
- Most traders have win rates below 50%, indicating inconsistent profitability.

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Streamlit
