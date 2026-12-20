# Agora: a prediction-market forecast of the 2026 US House and Senate elections

Entry in the Yale PLSC 2219 2026 Election Forecast contest betting on the accuracy of prediction markets. Every race's Democratic two-party vote share is
forecast from Polymarket and Kalshi prices snapshotted on 2 November 2026, with past results used only to
calibrate the map from prices to vote shares.

The entry beat the class model (3.17) and the professional benchmarks Split Ticket (3.15) and ElectIt (3.35).

## Layout

- `forecast.csv`: the submitted forecast (predicted Democratic two-party share per race).
- `forecast_guard05.csv`, `forecast_guard15.csv`, `forecast_prev_pull.csv`: variants from the final evening.
- `market_model/`: the pipeline, raw market snapshots, calibration set and diagnostics.

