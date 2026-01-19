# Stock Price Prediction using Machine Learning

A machine learning project that predicts Apple (AAPL) stock prices using historical data and compares the performance of three different models: Linear Regression, Random Forest, and XGBoost.

## Overview

This project downloads historical stock data, engineers technical indicators as features, trains multiple ML models, and evaluates their prediction accuracy. The analysis covers stock data from January 2020 to October 2024.

## Features

- **Data Collection**: Automated download of historical stock data using yfinance
- **Feature Engineering**: Creation of technical indicators including:
  - Moving averages (7-day and 30-day)
  - Price momentum
  - Volatility metrics
  - Daily returns
- **Multiple Models**: Comparison of three machine learning approaches:
  - Linear Regression
  - Random Forest Regressor
  - XGBoost Regressor
- **Comprehensive Evaluation**: 
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R² Score
  - Directional Accuracy
- **Visualizations**: Charts comparing model predictions against actual prices

## Key Findings

- **Best Model**: Linear Regression (MAE: $2.18)
- **Most Important Features**: Close, Low, High
- **Directional Accuracy**: 53.6%

## Requirements

- Python 3.8+
- See `requirements.txt` for package dependencies

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/stock-analysis.git
cd stock-analysis
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook stock_analysis.ipynb
```

2. Run all cells to:
   - Download the latest AAPL stock data
   - Process and engineer features
   - Train all three models
   - View predictions and performance metrics

## Model Performance

| Model | MAE | RMSE | R² Score |
|-------|-----|------|----------|
| Linear Regression | $2.18 | $3.08 | 0.997 |
| Random Forest | $2.92 | $4.09 | 0.994 |
| XGBoost | $2.48 | $3.44 | 0.996 |

## Project Structure

```
stock-analysis/
│
├── stock_analysis.ipynb    # Main Jupyter notebook with full analysis
├── requirements.txt        # Python package dependencies
└── README.md              # Project documentation
```

## Notes

- The data range in the current notebook is from 2020-01-01 to 2024-10-01
- You can modify the `ticker` variable to analyze different stocks
- The `start` and `end` dates can be adjusted for different time periods

## Disclaimer

This project is for educational purposes only. The predictions should not be used as financial advice or for actual trading decisions. Past performance does not guarantee future results.

## License

This project is open source and available under the MIT License.

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.