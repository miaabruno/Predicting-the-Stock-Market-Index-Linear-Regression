# Quantitative Stock Market Analysis & Prediction Pipeline

An end-to-end financial data pipeline using machine learning to analyze macroeconomic relationships and predict short-term stock market directions using Yahoo Finance data.

## 🚀 Features

### Part 1: Macroeconomic Linear Regression
* **Data Synthesis:** Automatically extracts and aligns historical S&P 500 (`^GSPC`) and 10-Year Treasury Yield (`^TNX`) data.
* **Economic Modeling:** Trains a linear regression model to map the quantitative impact of bond yield shifts on broader stock market closing prices.
* **Performance Analysis:** Tracks Mean Absolute Error (MAE) and $R^2$ scores, alongside a visual scatter plot with a mapped regression trend line.

### Part 2: S&P 500 Directional Movement Classifier
* **Financial Feature Engineering:** Computes financial indicators including daily percent returns, 50-day moving averages (50 MA), and 20-day rolling volatility metrics.
* **Advanced Scaling & Modeling:** Implements robust Scikit-Learn `StandardScaler` transformations before training a high-regularization Logistic Regression classifier.
* **Granular Metrics Evaluation:** Outputs precise classification reports and visualizes performance via a Seaborn confusion matrix heatmap.

## 🛠️ Tech Stack
* **Financial API:** `yfinance`
* **Core Libraries:** Python, Pandas, NumPy
* **Machine Learning:** Scikit-Learn (LinearRegression, LogisticRegression, StandardScaler)
* **Data Visualization:** Matplotlib, Seaborn


## 📝 Key Portfolio Takeaways
* **Rolling Volatility:** Successfully managed MultiIndex column structures from live financial APIs while engineering complex rolling window statistics.
* **Data Integrity:** Used inner merges to preserve strict timeline alignment between distinct asset classes while completely removing NaN outliers.
* **Statistical Interpretation:** Evaluated model constraints, noting how a simple macroeconomic factor yields a 22% $R^2$ score, while multi-feature engineered classification yields high directional accuracy.
