# AI-Based Forecast Bust Detection for Medium-Range Weather Forecasts

## Live Project

**Live Website:** https://ai-forecast-bust-detection-fyadvhnpnt29pmeahcmov6.streamlit.app/

**GitHub Repository:** https://github.com/kaviya-1208/Ai-forecast-bust-detection

---

## 1. Project Overview

AI-Based Forecast Bust Detection for Medium-Range Weather Forecasts is a machine learning-based project designed to identify unusual errors in medium-range weather forecasts.

Weather forecasts may sometimes differ from actual atmospheric conditions. These significant forecast errors are commonly referred to as forecast busts.

This project compares TIGGE forecast data with ERA5 reanalysis data, calculates forecast errors, and applies the Isolation Forest machine learning algorithm to detect possible forecast bust anomalies.

The results are displayed through an interactive Streamlit web application.

## 2. Problem Statement

Traditional weather forecast evaluation mainly focuses on calculating average forecast errors. However, unusual and significant forecast errors may not be easily identified through basic statistical methods.

Therefore, an automated system is needed to:
- Compare forecast data with reference weather data.
- Calculate forecast errors.
- Identify unusual forecast error patterns.
- Detect possible forecast bust anomalies.
- Display results through an interactive dashboard.

## 3. Objectives

- To process medium-range weather forecast datasets.
- To compare TIGGE forecast data with ERA5 reanalysis data.
- To calculate Mean Absolute Error (MAE), Root Mean Square Error (RMSE), and Bias.
- To apply machine learning for anomaly detection.
- To identify possible forecast bust cases.
- To visualize weather data and evaluation results.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data processing |
| NumPy | Numerical calculations |
| Scikit-learn | Machine learning |
| Isolation Forest | Anomaly detection |
| Matplotlib | Data visualization |
| Streamlit | Web application |
| Git & GitHub | Version control |
| TIGGE | Forecast dataset |
| ERA5 | Reanalysis dataset |

## 5. Dataset Description

### TIGGE Dataset
TIGGE (THORPEX Interactive Grand Global Ensemble) provides medium-range ensemble weather forecast data.

Selected weather variables:
- 10 metre U-component of wind
- 10 metre V-component of wind
- 2 metre temperature
- Mean sea-level pressure

### ERA5 Dataset
ERA5 is a global atmospheric reanalysis dataset used as the reference dataset for forecast comparison.

Selected variables:
- 10 metre U-component of wind
- 10 metre V-component of wind
- 2 metre temperature
- Mean sea-level pressure

The datasets were processed and matched using valid time and the nearest available grid point.

## 6. System Modules

### Module 1 – Data Preprocessing
- Reads the weather datasets.
- Handles missing values.
- Converts temperature from Kelvin to Celsius.
- Converts pressure from Pascal to hPa.
- Calculates wind speed.

### Module 2 – Weather Data Analysis
- Analyses temperature.
- Analyses atmospheric pressure.
- Analyses wind speed.
- Prepares processed weather records.

### Module 3 – Forecast and ERA5 Matching
- Matches forecast records with ERA5 records.
- Uses valid time and nearest grid point.
- Generates matched weather data.

### Module 4 – Forecast Error Calculation
Calculates the difference between forecast values and ERA5 reference values for:
- Temperature
- Pressure
- Wind speed

### Module 5 – AI-Based Forecast Bust Detection
- Uses the Isolation Forest algorithm.
- Analyses forecast error patterns.
- Identifies unusual error records.
- Classifies records as Normal Forecast or Possible Forecast Bust.

### Module 6 – Performance Evaluation and Visualization
- Calculates MAE, RMSE and Bias.
- Displays evaluation metrics.
- Generates charts and interactive dashboards.

## 7. Machine Learning Algorithm

**Isolation Forest**

Isolation Forest is an unsupervised machine learning algorithm used for anomaly detection.

In this project, it analyses forecast error values and identifies records that differ from normal error patterns.

The detected anomalies are classified as possible forecast busts. These labels indicate unusual errors and do not independently confirm actual forecast failures.

## 8. Project Results

The project successfully matched and evaluated 644 weather records.

| Result | Value |
|---|---:|
| Total Matched Records | 644 |
| Normal Forecast Records | 611 |
| Possible Forecast Bust Anomalies | 33 |
| Anomaly Percentage | 5.12% |

### Forecast Evaluation Metrics

| Weather Variable | MAE | RMSE | Bias |
|---|---:|---:|---:|
| Temperature | 1.204637 | 1.567087 | -0.329814 |
| Pressure | 0.891412 | 1.105132 | -0.885151 |
| Wind Speed | 0.449474 | 0.571982 | 0.132609 |

## 9. Web Application

The project is deployed using Streamlit Community Cloud.

The web application includes:
- Home page
- Project information
- Dataset explorer
- Weather analysis
- AI bust detection
- Performance evaluation
- Dashboard visualization

**Live Demo:** https://ai-forecast-bust-detection-fyadvhnpnt29pmeahcmov6.streamlit.app/

## 10. Project Workflow

1. Collect TIGGE forecast data.
2. Collect ERA5 reanalysis data.
3. Preprocess both datasets.
4. Match forecast and ERA5 records.
5. Calculate forecast errors.
6. Apply Isolation Forest.
7. Detect possible forecast bust anomalies.
8. Evaluate performance.
9. Visualize results through Streamlit.

## 11. Project Structure

```text
Ai-forecast-bust-detection/
│
├── backend/
│   ├── grib_to_csv.py
│   ├── process_tigge_data.py
│   ├── process_era5_data.py
│   ├── match_forecast_era5.py
│   ├── real_evaluation.py
│   └── check_dataset_match.py
│
├── models/
│   ├── bust_detection.py
│   └── real_bust_detection.py
│
├── dataset/
│   ├── matched_forecast_era5.csv
│   ├── real_evaluation_results.csv
│   └── real_bust_detection_results.csv
│
├── frontend/
│   ├── dashboard.py
│   └── weather_dashboard.png
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 12. How to Run the Project Locally

### Step 1: Clone the repository

```bash
git clone https://github.com/kaviya-1208/Ai-forecast-bust-detection.git
```

### Step 2: Open the project folder

```bash
cd Ai-forecast-bust-detection
```

### Step 3: Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Run the Streamlit application

```bash
python -m streamlit run app.py
```

### Step 5: Open the application

```text
http://localhost:8501
```

## 13. Advantages

- Automates forecast error analysis.
- Uses machine learning for anomaly detection.
- Supports multiple weather variables.
- Provides interactive data visualization.
- Helps identify unusual forecast error patterns.
- Makes forecast evaluation easier to understand.

## 14. Limitations

- ERA5 is a reanalysis dataset and not direct ground-truth observation.
- The evaluation uses a limited matched geographical region and time period.
- Nearest grid-point matching is used.
- Detected anomalies require further meteorological verification.
- Results are preliminary and depend on the available datasets and matching methodology.

## 15. Future Enhancements

- Use larger geographical regions and longer periods.
- Include additional weather variables.
- Improve spatial and temporal matching.
- Compare multiple machine learning algorithms.
- Validate detected anomalies using independent observations.
- Develop more advanced forecast bust prediction methods.

## 16. Conclusion

The AI-Based Forecast Bust Detection for Medium-Range Weather Forecasts project demonstrates how machine learning can support weather forecast evaluation.

By combining TIGGE forecast data, ERA5 reanalysis data, forecast error calculations and Isolation Forest anomaly detection, the system identifies unusual forecast error patterns.

The Streamlit web application provides an interactive platform to explore weather data, evaluate forecast performance and visualize possible forecast bust anomalies.

---

**Developed by:** Kaviya R. and Kalpana Sri S.  
**Institution:** V.S.B. Engineering College, Karur  
**Project Domain:** Artificial Intelligence, Machine Learning and Weather Forecast Analysis
