# Time Series Forecasting: Prophet vs LSTM

Comparative study to learn **when to use each forecasting approach**.

## Objective

Learn to choose between two forecasting paradigms based on problem characteristics:

- **Prophet**: Statistical model (Facebook) - decomposes series into trend + seasonality + holidays
- **LSTM**: Deep learning model - learns complex temporal patterns through recurrent neural networks

**Main question**: Which model to use and when?

## Learning Outcomes

### Technical Skills
- Implement and compare statistical vs deep learning forecasting
- Apply **expanding window backtesting** (proper temporal validation)
- Evaluate models across multiple **forecast horizons** (1, 7, 14, 30 days)
- Calculate and interpret MAE/RMSE metrics

### Decision-Making
Learn when to use Prophet vs LSTM based on:
- **Data characteristics**: Seasonality clarity, noise level, data volume
- **Business constraints**: Interpretability needs, computational resources
- **Forecast horizon**: Short-term vs long-term predictions
- **Model complexity**: Quick prototyping vs production deployment

## Methodology

1. **Data**: Synthetic time series with trend + seasonal components
2. **Validation**: 5-fold expanding window cross-validation
3. **Metrics**: MAE/RMSE computed per horizon across all folds
4. **Comparison**: Statistical aggregation to determine overall winner

## Usage

```bash
pip install -r requirements.txt
```

Open `Prophet_vs_LSTM_Comparison.ipynb` and execute all cells.

## References

- Taylor, S.J. & Letham, B. (2018). *Forecasting at Scale*. The American Statistician.
- Hochreiter, S. & Schmidhuber, J. (1997). *Long Short-Term Memory*. Neural Computation.

## License

MIT License
