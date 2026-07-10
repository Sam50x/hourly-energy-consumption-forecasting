# Hourly Energy Consumption Forecasting

A deep learning time-series forecasting project built on the PJM hourly energy consumption dataset (PJME). The pipeline covers everything from exploratory analysis and seasonality visualization to training and comparing multiple RNN-based architectures.

---

## Results

| Model | Selected |
|---|---|
| Simple RNN | |
| Deep RNN | ✓ Best |
| LSTM | |
| GRU | |
| GRU + Conv1D | |

**Final test MAPE: 0.23%** (Deep RNN retrained on full train+val set)

---

## Approach

**1. Exploratory Analysis**
Built a Power BI dashboard to inspect seasonality patterns in the PJME data before any modelling. Then ran ACF and PACF analysis to understand autocorrelation structure and guide sequence length selection.

**2. Data Preparation**
- 80/20 train-test split, with a further 80/20 train-validation split
- StandardScaler normalization
- 24-hour sequence windows using `timeseries_dataset_from_array`

**3. Modelling**
Trained and compared five architectures, all compiled with Huber loss and Adam optimizer, evaluated on MAE and MAPE:
- Linear baseline
- Simple RNN
- Deep RNN (3 stacked layers)
- LSTM
- GRU
- GRU + Conv1D

**4. Final Evaluation**
Deep RNN outperformed all other architectures. Retrained on the full training set (train + val) and evaluated on the held-out test set — achieving a final MAPE of 0.23%.

---

## Tech Stack

- Python, TensorFlow/Keras
- Pandas, NumPy, Scikit-learn, Scikit-time
- Matplotlib, Power BI
- PJM Hourly Energy Consumption Dataset

---

## Project Structure

```
├── pjm_forecaster.ipynb   # Full pipeline: EDA → modelling → evaluation
└── README.md
```

---

## References

- [PJM Dataset on Kaggle](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption)
- [GitHub Repository](https://github.com/Sam50x/hourly-energy-consumption-forecasting)
