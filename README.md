# Toyota Stock Prices | Trend Analysis in Python

How well does a straight line describe Toyota’s closing price, and does the answer change when we look only at recent years? We analyzed **11,508 trading days** from March 18, 1980 through January 30, 2026. A linear trend explained **82.3%** of the variation in closing prices over the full history and **42.0%** over the final five years. Despite that difference, the two fits had nearly identical dollar errors.

## Results

| Period | Trading days | R² | Root mean squared error |
| --- | ---: | ---: | ---: |
| March 1980–January 2026 | 11,508 | 0.8233 | $21.46 |
| January 2021–January 2026 | 1,260 | 0.4205 | $21.12 |

We fitted each line separately using the trading-day index and daily closing price. R² measures fit relative to the variation within each period, while RMSE expresses the error in dollars. Both figures describe the historical observations used to fit each line.

## Inside the notebook

- **Price history and trends.** Two charts plot the closing price against the fitted lines. The shaded bands extend one standard deviation of closing prices on either side of each line.
- **One-year projection.** Extending the recent trend by 252 trading days gives an illustrative price of **$211.34**. The surrounding band uses historical price dispersion and has no calibrated forecast probability.
- **Above-trend classification.** A separate logistic regression exercise asks whether a day’s close falls above the trend line. The saved output reports **86.4% accuracy** across 250 trading days in 2025. The supplied notebook omits the classifier import and the code that constructs the features, labels and train/test split, so this result can be inspected in the export but cannot be independently reproduced from the supplied cells.

## Explore or reproduce

1. Download [the HTML report](toyota.html) and open it in a browser to see the saved charts and model outputs.
2. To reproduce the trend analysis, open [the Jupyter notebook](toyota(3).ipynb) and place [the CSV](Toyota_Stock_Prices_1980_2026(2).csv) in the same folder. Rename the CSV to `Toyota_Stock_Prices_1980_2026.csv` to match the filename in the first data-loading cell.
3. In a Python 3 environment, install the dependencies and launch Jupyter. Run sections 1–8 in order to recreate the regression charts, metrics and projection.

```bash
python -m pip install jupyter numpy pandas matplotlib seaborn "scikit-learn>=1.4"
jupyter notebook
```

## Data and credits

The dataset contains daily open, high, low and closing prices and trading volume. [Toyota Stock Prices 1980–2026 Historical Data on Kaggle](https://www.kaggle.com/datasets/omarshahrukh/toyota-stock-prices-1980-2026-historical-data)

Course project for **4IZ565** by **Keyur Girishbhai Vithlani and Cem Temel**.
