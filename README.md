# comparison_of_lstm_and_arima
# Research Notes: LSTM vs. ARIMA vs. Moving Average

## 1. Why the forecast “repeats” the previous day

### Mathematical explanation

[
\hat{P}*t = P*{t-1} \cdot (1 + \hat{r}_t),
]

where (\hat{r}_t \approx 0) because daily returns are very small and the MAPE is approximately 0.6%.

Therefore:

[
\hat{P}*t \approx P*{t-1}
]

In other words, the predicted price is determined almost entirely by (P_{t-1}), rather than by the return forecast (\hat{r}_t) itself. Even if the model predicts returns as pure noise, the price chart may still look “perfect” because prices behave approximately like a random walk. The assumption that “tomorrow’s price will be close to today’s price” is already a very strong price forecast.

**Conclusion:** The close visual overlap between the actual and predicted price lines can be misleading. The model’s true performance can only be assessed in the return space and through directional accuracy.

## 2. Regarding the claim that “the model should not repeat the decline”

The model does not repeat the decline; it reacts to it with a one-day lag.

The forecast for day (t) is generated using the actual price from day (t-1), following a one-step-ahead forecasting approach.

On the day of a market crash, the model relies on the pre-crash price and therefore fails to predict the bottom. On the following day, it “catches up” because the anchor value, (P_{t-1}), has already been updated to reflect the lower post-crash price.

This represents a delayed reaction rather than genuine prediction. See `model_comparison_crash_zoom.png`, which shows the 3.94% decline on August 24, 2015. All models miss the bottom and catch up on the following day.

## 3. Evidence that the models are functioning correctly

### 3.1 Test-set metrics

Out-of-sample period: 805 days

| Model                     |   RMSE |    MAE | MAPE, % | Directional Accuracy, % |
| ------------------------- | -----: | -----: | ------: | ----------------------: |
| LSTM                      | 15.247 | 11.193 |   0.604 |                   46.96 |
| ARIMA(1,0,0)              | 15.222 | 11.069 |   0.598 |                   52.80 |
| MA-30                     | 40.657 | 32.576 |   1.781 |                   52.05 |
| Persistence (random walk) | 15.142 | 11.050 |   0.597 |                       — |

The naïve persistence model—“tomorrow’s price equals today’s price”—achieves the lowest RMSE.

Neither LSTM nor ARIMA outperforms it. Their relative improvements are approximately −0.7% and −0.5%, meaning that they perform slightly worse.

Directional accuracy ranges from 47% to 53%, which is approximately equivalent to random guessing.

**Note:** Directional accuracy is not defined for the persistence model because its forecast is equal to the previous day’s price. Therefore, there is no predicted direction relative to the previous day. In the code, this value is recorded as 0.0.

### 3.2 Return space

See `model_comparison_returns.png`.

The returns predicted by LSTM and ARIMA remain close to zero, while actual market returns fluctuate within a range of approximately ±4%.

In the scatter plot of predicted versus actual returns, the points form a flat cloud around zero rather than aligning along the diagonal. This indicates that the models have no meaningful predictive power for daily returns.

### 3.3 Close-up of the market crash

See `model_comparison_crash_zoom.png`.

This figure clearly demonstrates the one-day lag effect described above.

## 4. Final conclusion for the research paper

At the daily forecasting horizon for a highly liquid index such as the S&P 500, neither LSTM nor ARIMA outperforms the naïve random-walk forecast.

This result is consistent with the Efficient Market Hypothesis (EMH), according to which daily returns are largely unpredictable. The models behave primarily as price smoothers or price-repetition mechanisms. This is a valid and well-established result in the literature rather than an implementation error.

In contrast, consistently predicting market crashes in advance with high confidence would likely indicate data leakage.
