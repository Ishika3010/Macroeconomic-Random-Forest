# Macroeconomic Modeling using Random Forest

## Overview

This repository presents a research-oriented implementation of **Random Forest-based macroeconomic forecasting**, inspired by the paper **"The Macroeconomy as a Random Forest."**

The project develops forecasting models for three key macroeconomic indicators:

- Gross Domestic Product (GDP)
- Inflation Rate
- Unemployment Rate

The predictive performance of Random Forest is evaluated against several traditional econometric and machine learning benchmark models to assess its effectiveness in capturing nonlinear relationships in macroeconomic data.

---

## Objectives

- Replicate the methodology proposed in *The Macroeconomy as a Random Forest*.
- Forecast major macroeconomic indicators using Random Forest.
- Compare Random Forest with conventional forecasting models.
- Evaluate forecasting performance using RMSE and related metrics.
- Demonstrate the usefulness of machine learning in macroeconomic forecasting.

---

## Repository Structure

```
Macroeconomic-Random-Forest/

├── data/
├── docs/
├── models/
│   ├── GDP_Forecasting/
│   ├── Inflation_Forecasting/
│   └── Unemployment_Forecasting/
│
├── benchmark_models/
├── results/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Models Implemented

### Random Forest

Forecasting models developed for:

- GDP
- Inflation
- Unemployment

### Benchmark Models

The Random Forest model is compared against:

- ARRF
- FAAR
- Ridge Regression
- LASSO Regression
- SETAR
- TVAR
- TVFAAR

---

## Dataset

The project uses macroeconomic time-series data obtained from publicly available sources including:

- Federal Reserve Economic Data (FRED)
- Other publicly available macroeconomic databases used in the replicated study

The dataset is included in the `data` directory.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Statsmodels
- Matplotlib
- SciPy

---

## Performance Evaluation

Model performance is evaluated using:

- Root Mean Squared Error (RMSE)
The complete comparison tables are available in the `results` directory.

---

## How to Run

Clone the repository

```bash
git clone https://github.com/Ishika3010/Macroeconomic-Random-Forest.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Navigate to the required forecasting model.

Example:

```bash
cd models/GDP_Forecasting
python main.py
```

The same procedure can be followed for Inflation and Unemployment forecasting models.

---

## Research Paper

This work is based on the methodology proposed in:

**The Macroeconomy as a Random Forest**

The original paper is available in the `docs` directory.

---

## Future Improvements

- Hyperparameter optimization using Bayesian Optimization
- Feature importance analysis using SHAP values
- Additional macroeconomic variables
- Cross-country forecasting
- Interactive dashboard for forecasting

---

## Author

**Ishika Singh**

M.Sc. Economics  
Indian Institute of Technology Kanpur

---

## License

This project is released under the MIT License.