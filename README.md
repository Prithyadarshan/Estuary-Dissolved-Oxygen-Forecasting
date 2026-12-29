
# Dissolved Oxygen Forecasting in an Estuary Using a Hybrid RF-CNN-BiLSTM Model

## Project Overview

Dissolved Oxygen (DO) is an important indicator of water quality and aquatic ecosystem health. Accurate DO forecasting helps understand changes in aquatic environments and supports water-quality monitoring.

This project develops a hybrid machine learning and deep learning approach for forecasting dissolved oxygen levels in an estuarine environment at three forecasting horizons: **1 hour, 6 hours, and 24 hours ahead**.

The proposed approach combines Random Forest-based feature selection with a Convolutional Neural Network (CNN) and Bidirectional Long Short-Term Memory (BiLSTM) network. SHAP is used to interpret the contribution of environmental variables to model predictions.

## Objectives

- Forecast dissolved oxygen concentrations at 1-hour, 6-hour, and 24-hour horizons.
- Analyze the influence of environmental parameters on dissolved oxygen levels.
- Develop a hybrid RF-CNN-BiLSTM forecasting approach.
- Compare the proposed model with machine learning, deep learning, and baseline forecasting methods.
- Apply SHAP explainability to identify important environmental predictors.

## Methodology

1. Data preprocessing and cleaning.
2. Hourly resampling and missing-value handling.
3. Feature engineering and temporal feature extraction.
4. Sequence generation using a 48-hour lookback window.
5. Random Forest-based feature selection.
6. CNN-BiLSTM model development and training.
7. Multi-horizon forecasting at 1h, 6h, and 24h.
8. Performance evaluation and baseline comparison.
9. SHAP-based model explainability.

## Dataset

The project uses the Pumicestone estuary water-quality dataset.

### Input Features

- Average Water Speed
- Average Water Direction
- Chlorophyll
- Temperature
- Dissolved Oxygen
- pH
- Salinity
- Specific Conductance
- Turbidity

### Preprocessing Configuration

- Temporal Resolution: Hourly
- Lookback Window: 48 Hours
- Forecasting Horizons: 1, 6, and 24 Hours
- Data Splitting: Chronological Training, Validation, and Testing

## Model Architecture

The proposed hybrid model consists of:

- **Random Forest:** Feature selection and identification of relevant environmental variables.
- **CNN:** Extraction of local temporal patterns.
- **BiLSTM:** Learning temporal dependencies from sequential data.
- **Dense Layer:** Prediction of future dissolved oxygen concentrations.

## Experimental Results

Model performance is evaluated using RMSE, MAE, and R².

### Best Model at Each Forecasting Horizon

| Forecast Horizon | Best Model | RMSE | MAE | R² |
|---|---|---:|---:|---:|
| 1 Hour | RF-CNN-BiLSTM | 0.1366 | 0.1009 | 0.9302 |
| 6 Hours | LSTM | 0.2318 | 0.1645 | 0.7976 |
| 24 Hours | Persistence / Same Time Yesterday | 0.2432 | 0.1751 | 0.7827 |

### Proposed RF-CNN-BiLSTM Performance

| Forecast Horizon | RMSE | MAE | R² |
|---|---:|---:|---:|
| 1 Hour | 0.1366 | 0.1009 | 0.9302 |
| 6 Hours | 0.2325 | 0.1661 | 0.7964 |
| 24 Hours | 0.2553 | 0.1943 | 0.7606 |

*RMSE and MAE are expressed in mg/L.*

### Key Observations

- The proposed model achieved its best performance at the 1-hour forecasting horizon.
- LSTM slightly outperformed the proposed model at the 6-hour horizon.
- Persistence and Same Time Yesterday achieved better performance at the 24-hour horizon.
- Forecasting accuracy varies across different prediction horizons.

## Explainable AI Using SHAP

SHAP (SHapley Additive exPlanations) is used to understand the contribution of environmental variables to model predictions.

### Important Features

| Forecast Horizon | Important Features |
|---|---|
| 1 Hour | DO, pH, Specific Conductance, hCos |
| 6 Hours | Specific Conductance, Turbidity, Speed, pH |
| 24 Hours | DO, dCos, Salinity, pH |

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- PyTorch
- SHAP
- Matplotlib
- Google Colab
- Jupyter Notebook
- Git and GitHub

## Repository Structure

```text
Dissolved-Oxygen-Forecasting/
│
├── README.md
├── notebooks/
│   └── RF_CNN_BiLSTM_DO_forecasting.ipynb
│
├── outputs/
│   ├── forecast_1h.png
│   ├── forecast_6h.png
│   ├── forecast_24h.png
│   ├── scatter_1h.png
│   ├── scatter_6h.png
│   ├── scatter_24h.png
│   ├── shap_1h.png
│   ├── shap_6h.png
│   └── shap_24h.png
│
└── requirements.txt
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Dissolved-Oxygen-Forecasting.git
cd Dissolved-Oxygen-Forecasting
```

### 2. Install Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib torch shap
```

### 3. Dataset Setup

Place the `pumicestone-v3.csv` dataset in the notebook's working directory.

### 4. Run the Notebook

Open the notebook in Google Colab or Jupyter Notebook and execute the cells sequentially.

## Future Improvements

- Hyperparameter optimization.
- Improved long-term forecasting performance.
- Evaluation across multiple estuarine datasets.
- Uncertainty-aware forecasting.
- Interactive water-quality monitoring dashboard.

## Conclusion

This project investigates a hybrid machine learning and deep learning approach for multi-horizon dissolved oxygen forecasting in an estuarine environment.

The proposed RF-CNN-BiLSTM model demonstrates strong short-term forecasting performance. The comparison with baseline models also highlights the challenges associated with longer-term prediction.

SHAP-based explainability provides insights into the environmental variables influencing dissolved oxygen predictions.

---

**Project Domain:** Machine Learning | Deep Learning | Time-Series Forecasting | Explainable AI | Water Quality Monitoring

**Research Internship:** National Institute of Technology Tiruchirappalli (NIT Trichy)
