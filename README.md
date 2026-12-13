# Stock and Cryptocurrency Price Forecasting Using Hybrid Machine Learning

## 📌 Project Overview

This project explores the application of Machine Learning and Deep Learning techniques for forecasting stock and cryptocurrency prices using historical financial market data. 

The study investigates whether combining traditional machine learning algorithms with deep learning architectures can improve forecasting performance compared with individual models.

Using historical daily market data for **Apple Inc. (AAPL)** and **Bitcoin (BTC-USD)**, multiple predictive models are developed, trained and evaluated. A hybrid **Random Forest–Long Short-Term Memory (RF–LSTM)** approach is also implemented and compared against traditional machine learning and deep learning models.

This project was completed as part of my **MSc in Big Data Analytics at Sheffield Hallam University**.

## 🎯 Project Objectives

- Collect and prepare historical stock and cryptocurrency market data.
- Perform Exploratory Data Analysis (EDA) to understand financial market trends and patterns.
- Engineer relevant technical indicators and statistical features.
- Develop and compare traditional machine learning and deep learning models.
- Implement a hybrid Random Forest–LSTM forecasting approach.
- Evaluate model performance using regression and directional classification metrics.
- Investigate model behaviour across different financial market conditions.

## 📊 Dataset

Historical daily market data was collected using the Yahoo Finance API through the `yfinance` Python library.

| Asset | Ticker | Data |
|---|---|---|
| Apple Inc. | AAPL | Daily OHLCV |
| Bitcoin | BTC-USD | Daily OHLCV |

**Study Period:** 2018–2024

The datasets contain the following financial attributes:

- Open
- High
- Low
- Close
- Adjusted Close
- Volume

## ⚙️ Methodology

The project follows a structured machine learning workflow:

1. **Data Collection:** Retrieved historical financial data using Yahoo Finance and Python.
2. **Data Preparation:** Cleaned, organised and prepared the time-series datasets.
3. **Exploratory Data Analysis:** Examined price movements, distributions, trends and market behaviour.
4. **Feature Engineering:** Generated technical indicators, including:
   - Simple Moving Average (SMA)
   - Exponential Moving Average (EMA)
   - Relative Strength Index (RSI)
   - Moving Average Convergence Divergence (MACD)
   - Bollinger Bands
   - Log Returns
5. **Model Development:** Trained and evaluated individual machine learning and deep learning models.
6. **Hybrid Modelling:** Implemented a hybrid Random Forest–LSTM forecasting approach.
7. **Model Evaluation:** Compared forecasting performance using error metrics and assessed directional prediction performance.
8. **Validation:** Used chronological train-test splitting and walk-forward validation to evaluate performance on unseen time periods.

## 🤖 Machine Learning Models

The following models were implemented and compared:

| Model Category | Algorithms |
|---|---|
| Baseline | Naive Persistence |
| Linear Models | Linear Regression, Ridge Regression |
| Machine Learning | Support Vector Regression (SVR), Random Forest, XGBoost |
| Deep Learning | Long Short-Term Memory (LSTM) |
| Hybrid Model | Random Forest–LSTM |

## 📈 Results and Model Evaluation

The hybrid Random Forest–LSTM model was evaluated using the following regression metrics:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **MAPE:** Mean Absolute Percentage Error

### Hybrid Model Performance

| Asset | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| AAPL | 5.0264 | 6.2937 | 2.45% |
| BTC-USD | 4,386.96 | 6,267.08 | 6.32% |

### Improvement Compared with Random Forest Baseline

| Asset | MAE Improvement | RMSE Improvement |
|---|---:|---:|
| AAPL | 70.55% | 74.87% |
| BTC-USD | 26.44% | 44.83% |

The experimental results demonstrated that the hybrid approach reduced forecasting errors compared with the Random Forest baseline for both assets.

## 🔍 Key Findings and Limitations

- The hybrid model demonstrated improved regression forecasting performance over the Random Forest baseline in the reported experiments.
- Forecasting performance varied between stock and cryptocurrency datasets, reflecting differences in their price behaviour and volatility.
- Directional classification performance remained limited, showing that lower regression error does not necessarily translate into reliable predictions of future price direction.
- In the experimental regression-based trading backtest, the strategy returned **1.78%**, compared with **41.20%** for the buy-and-hold benchmark.
- Model performance depends on the selected assets, historical period, features and validation methodology.

**Note:** This project is intended for academic research and experimentation. Model predictions should not be interpreted as financial advice or guaranteed investment performance.

## 🛠️ Technologies and Libraries

**Programming Language**
- Python

**Data Collection and Processing**
- yfinance
- Pandas
- NumPy

**Machine Learning and Deep Learning**
- Scikit-learn
- XGBoost
- TensorFlow / Keras

**Data Visualisation**
- Matplotlib
- Seaborn

**Development Environment**
- Jupyter Notebook

## 📁 Repository Structure

```text
Stock-and-Cryptocurrency-Forecasting/
│
├── data/
│   └── Historical financial datasets
│
├── figures/
│   └── Analysis and model visualisations
│
├── Stock_Crypto.ipynb
│   └── Data analysis, feature engineering,
│       model development and evaluation
│
└── README.md
```

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Abarna-2001/Stock-and-Cryptocurrency-Forecasting.git
```

### 2. Navigate to the Project Directory

```bash
cd Stock-and-Cryptocurrency-Forecasting
```

### 3. Install Required Libraries

```bash
pip install numpy pandas yfinance matplotlib seaborn scikit-learn xgboost tensorflow
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open `Stock_Crypto.ipynb` and execute the cells in sequence.

**Note:** Check the notebook's data-loading paths and any additional dependencies before running. Historical data retrieval through Yahoo Finance requires an internet connection.

## 👩‍💻 Author

**Abarna Annadurai**

MSc Big Data Analytics  
Sheffield Hallam University, United Kingdom

- **GitHub:** [Abarna-2001](https://github.com/Abarna-2001)
- **LinkedIn:** [Abarna Annadurai](https://www.linkedin.com/in/abarna-annadurai-600191186/)

## 🙏 Acknowledgements

This project was completed as part of the MSc Big Data Analytics programme at Sheffield Hallam University.

Historical financial market data was sourced using Yahoo Finance through the `yfinance` Python library.
