# Predictive Analytics Dashboard

Upload a CSV and get a full first-pass analysis in minutes: data quality checks, imputation, scaling, regression, PCA, trend tests and a downloadable PDF with plain-English interpretation.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-green)

## Business problem
Analysts spend hours repeating the same exploratory steps on every new dataset. This app automates the routine path and explains each result so non-technical stakeholders can read it.

## Features
- **Data preview and profiling:** shape, types, summary statistics.
- **Missing values:** simple and KNN imputation.
- **Scaling:** Standard, Min-Max and Robust scalers.
- **Outliers and EDA:** distribution and relationship plots.
- **Regression:** Linear and Theil-Sen (robust) with R² and RMSE.
- **PCA:** dimensionality reduction with explained variance.
- **Trend testing:** Mann-Kendall test for monotonic trends.
- **Automatic interpretation:** each result is explained in words.
- **PDF export** of the findings.

## Tools
Python · Streamlit · pandas · NumPy · scikit-learn · SciPy · pyMannKendall · matplotlib · ReportLab

## Run it
```bash
git clone https://github.com/SamiAheer786/Predictive-Analytics-Dashboard.git
cd Predictive-Analytics-Dashboard
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Structure
```
streamlit_app.py   the app
requirements.txt
LICENSE
```

## Next steps
Split `streamlit_app.py` into modules (`cleaning`, `models`, `report`), add sample data in `data/`, and add unit tests for the cleaning functions.
