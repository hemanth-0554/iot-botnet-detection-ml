# Hybrid Machine Learning Model for IoT Botnet Attack Detection

A two-stage hybrid machine learning pipeline built in **Google Colab** to detect botnet attacks in IoT network traffic using the **N-BaIoT** dataset. It combines unsupervised anomaly detection (**Isolation Forest**) with supervised classification (**Random Forest**) to achieve high detection accuracy with zero false alarms.

## Overview
- **Dataset:** [N-BaIoT Dataset](https://www.kaggle.com/datasets/mkashifn/nbaiot-dataset) (`1.benign.csv` and `1.gafgyt.combo.csv`)
- **Total Records:** 109,266 (49,548 Normal | 59,718 Botnet Attack)
- **Features:** 115 network flow statistics + 1 engineered anomaly score
- **Train / Test Split:** 80% / 20% stratified split (21,854 test samples)

## Hybrid Architecture
1. **Preprocessing:** Standardised numeric traffic features using `StandardScaler` (fit only on training data).
2. **Stage 1 — Isolation Forest (Anomaly Detection):** Computes an anomaly score for each traffic record to capture unusual patterns.
3. **Feature Fusion:** Appends the anomaly score as an extra feature alongside the 115 scaled features.
4. **Stage 2 — Random Forest (Classification):** Classifies traffic as **Normal (`0`)** or **Botnet Attack (`1`)** with `class_weight="balanced"`.

## Results (Test Set: 21,854 Samples)

| Class | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| **0 (Normal)** | 1.00 | 1.00 | 1.00 | 9,910 |
| **1 (Botnet Attack)** | 1.00 | 1.00 | 1.00 | 11,944 |
| **Accuracy** | | | **1.00** | **21,854** |

### Confusion Matrix
- **True Negatives (Normal → Normal):** 9,910
- **False Positives (Normal → Attack):** 0
- **False Negatives (Attack → Normal):** 2
- **True Positives (Attack → Attack):** 11,942
- **Overall Accuracy:** **99.99%** (21,852 / 21,854 correctly classified)

## Tech Stack
- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Joblib
- **Environment:** Google Colab

## Saved Model
The complete pipeline (`scaler`, `isolation_forest`, and `random_forest`) is bundled and saved as:
- `iot_botnet_hybrid.pkl`

## Repository Files
- `IoT_Botnet_Hybrid_ML.ipynb` — Complete Colab notebook with training, evaluation, and model export
- `iot_botnet_hybrid.pkl` — Trained hybrid model bundle
- `README.md` — Project documentation
