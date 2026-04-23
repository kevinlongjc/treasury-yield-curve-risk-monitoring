# Treasury Yield Curve Risk Monitoring

A market-risk style analysis of the U.S. Treasury yield curve using factor analysis, regime clustering, and anomaly detection.

## Project Objective

This project builds a practical framework for monitoring Treasury market risk by:

1. extracting latent risk drivers from daily yield changes,
2. testing whether the factor structure remains stable out of sample,
3. segmenting the market into regimes, and
4. detecting tail events in factor-shock space.

## Data

- Source: FRED (Federal Reserve Economic Data)
- Instrument: U.S. Treasury Constant Maturity yields
- Frequency: Daily
- Maturities: 1M, 3M, 6M, 1Y, 2Y, 5Y, 10Y, 20Y, 30Y
- Sample: 2010-01-04 to 2024-12-31

## Methods

- Factor Analysis with Varimax rotation
- Agglomerative Clustering for market regime detection
- Isolation Forest for tail-event detection
- Time-based train/test split:
  - Train: 2010-2019
  - Test: 2020-2024

## Key Results

- A 3-factor model explains about 69.8% of common variation in daily yield changes.
- The extracted factors align with long-end, front-end/policy, and curvature dynamics.
- Out-of-sample reconstruction deteriorates materially after 2020:
  - Train RMSE: 0.5119
  - Test RMSE: 1.1818
- The largest instability is concentrated in short maturities, especially 1M, 3M, and 1Y.
- Regime clustering identifies 4 market regimes.
- Isolation Forest flags 75 anomaly days, concentrated in stress-like regimes.

## Repository Structure

```text
notebooks/   Jupyter notebook for full analysis
data/raw/    FRED yield data used in the notebook
figures/     Key static plots for quick preview