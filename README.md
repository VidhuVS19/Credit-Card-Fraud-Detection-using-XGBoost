# Credit Card Fraud Detection using XGBoost

Fraud detection system achieving **99.7% recall** and **0.9993 ROC-AUC** using engineered velocity, geographic, and behavioral features.

## Results
- Catches 2,667/2,675 frauds (only 8 missed)
- 1.4% false alarm rate
- 455K transactions, 5K users, 6 months

## Features
- **Velocity**: Transaction frequency, time gaps
- **Geographic**: Travel velocity, distance from home  
- **Behavioral**: Amount deviation, category anomalies

## Tech
Python • XGBoost • Pandas • Scikit-learn

## Fraud Types Detected
1. Account Takeover (velocity spikes)
2. Card Testing (small→large amounts)
3. Geographic Impossibility (impossible travel)
4. Category Anomaly (unusual purchases)

## Top Model Insights
- Behavioral deviation (61.7%) most important
- Travel velocity (12.6%) catches geo fraud
- Time-based validation prevents leakage

## Setup
```bash
pip install pandas numpy xgboost scikit-learn matplotlib seaborn
jupyter notebook fraud_detection.ipynb
```

---

Uses simulated data based on fraud research. Built for portfolio demonstration.