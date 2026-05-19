# Weather Trend Forecasting using Global Weather Repository Dataset

## Project Overview

This project analyzes the **Global Weather Repository** dataset to study global weather patterns and forecast future weather trends using data science and machine learning techniques. The dataset contains daily weather information for cities around the world, including temperature, precipitation, humidity, wind speed, pressure, air quality indicators, and geographical features.

The project includes both basic and advanced analysis, such as data cleaning, exploratory data analysis, time series forecasting, anomaly detection, feature importance analysis, environmental impact analysis, and spatial/geographical pattern analysis.

---

## Objective

The main objective of this project is to forecast daily average temperature and gain insights into global weather behavior.

The project focuses on:

- Cleaning and preprocessing the weather dataset
- Performing exploratory data analysis
- Visualizing temperature and precipitation trends
- Building forecasting models using time-based features
- Comparing multiple machine learning models
- Creating an ensemble forecasting model
- Detecting unusual weather patterns using anomaly detection
- Analyzing air quality relationships with weather parameters
- Studying geographical and spatial weather patterns

---

## Dataset

The dataset used in this project is the **Global Weather Repository** dataset from Kaggle.

Dataset link:  
[World Weather Repository on Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)

The dataset contains over 40 features, including:

- Temperature
- Feels-like temperature
- Humidity
- Pressure
- Wind speed
- Precipitation
- Cloud cover
- Visibility
- UV index
- Air quality indicators
- Latitude and longitude
- Country and location information
- Weather condition descriptions

---

## Project Structure

```text
weather-trend-forecasting/
│
├── weather.ipynb
├── TechAssessment_Report.pdf
├── README.md
├── figures/
│   ├── temperature_distribution.png
│   ├── monthly_temperature.png
│   ├── precipitation_distribution.png
│   ├── monthly_precipitation.png
│   ├── correlation_heatmap.png
│   ├── model_comparison_rmse.png
│   ├── ensemble_actual_vs_predicted.png
│   ├── temperature_anomalies.png
│   ├── precipitation_anomalies.png
│   ├── air_quality_correlation.png
│   ├── random_forest_feature_importance.png
│   ├── permutation_feature_importance.png
│   ├── spatial_temperature.png
│   └── spatial_precipitation.png
└── data/
    └── Global Weather Repository.csv
```

## Data Cleaning and Preprocessing

The dataset was first inspected for shape, data types, missing values, and duplicate records.

Key preprocessing steps included:

- Checked for missing values
- Checked for duplicate rows
- Converted `last_updated` from object type to datetime format
- Extracted a date-only column from `last_updated`
- Created time-based features:
  - `year`
  - `month`
  - `day`
  - `dayofweek`
- Handled outliers using the Interquartile Range method
- Normalized numerical features where required

The dataset contained:

| Item | Result |
|---|---:|
| Original Shape | 141,703 rows × 41 columns |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Final Cleaned Shape | 141,703 rows × 46 columns |

---

## Exploratory Data Analysis

Exploratory Data Analysis was performed to understand the distribution, trends, and relationships among weather variables.

EDA included:

- Temperature distribution
- Monthly average temperature
- Precipitation distribution
- Monthly average precipitation
- Correlation heatmap of numerical weather features
- Country-wise temperature and precipitation comparison

Key observations:

- Temperature showed a clear seasonal pattern.
- Average temperature increased toward the middle of the year and decreased toward the end of the year.
- Precipitation was highly right-skewed, meaning most observations had low rainfall.
- Temperature-related variables were strongly correlated with each other.
- Weather patterns varied across countries and geographical regions.

## Forecasting Models

The forecasting task focused on predicting **daily average temperature**.

The `last_updated` feature was used for time series analysis. Since it contained both date and time, a separate `date` column was created. The data was then grouped by `date` to create a daily time series dataset.

Features used for forecasting included:

- `year`
- `month`
- `day`
- `dayofweek`
- `humidity`
- `pressure_mb`
- `wind_kph`
- `precip_mm`
- `cloud`

The data was split chronologically:

- 80% training data
- 20% testing data

This split was used because forecasting should use past observations to predict future values.

---

## Model Evaluation Metrics

Models were evaluated using the following metrics:

### Mean Absolute Error

MAE measures the average absolute error between actual and predicted values.

### Root Mean Squared Error

RMSE penalizes larger errors more strongly and was used as the main comparison metric.

### R² Score

R² measures how much variation in the target variable is explained by the model.

---

## Model Results

Multiple forecasting models were trained and compared.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Hist Gradient Boosting | 3.808827 | 5.120271 | 0.543520 |
| Ensemble Model | 3.809309 | 5.125377 | 0.542609 |
| Gradient Boosting | 3.956875 | 5.235158 | 0.522805 |
| Random Forest | 3.873852 | 5.271796 | 0.516103 |
| Linear Regression | 4.555117 | 6.201929 | 0.330286 |
| Decision Tree | 5.210852 | 7.172682 | 0.104225 |

---

## Best Model

The **Hist Gradient Boosting Regressor** performed the best, achieving the lowest RMSE and highest R² score.

The ensemble model performed very close to Hist Gradient Boosting but did not outperform it. This suggests that ensemble averaging helped stabilize predictions, while Hist Gradient Boosting captured the temperature patterns slightly better.

## Advanced Analysis

### Anomaly Detection

Anomaly detection was performed using **Isolation Forest**.

Features used for anomaly detection included:

- `temperature_celsius`
- `humidity`
- `pressure_mb`
- `wind_kph`
- `precip_mm`
- `cloud`

The model detected:

| Observation Type | Count |
|---|---:|
| Normal Observations | 693 |
| Anomalies | 37 |

The detected anomalies may represent unusual weather patterns such as extreme temperature, abnormal rainfall, unusual pressure, or high wind conditions.

---

### Environmental Impact Analysis

Air quality indicators were analyzed against weather parameters.

Air quality features included:

- PM2.5
- PM10
- Carbon monoxide
- Ozone
- Nitrogen dioxide
- Sulphur dioxide

Key findings:

- PM2.5 and PM10 showed weak positive correlation with temperature and UV index.
- PM2.5 and PM10 showed negative correlation with humidity, precipitation, and cloud cover.
- Humidity had one of the strongest negative relationships with PM2.5 and PM10.

---

### Feature Importance

Feature importance analysis was performed using:

- Random Forest feature importance
- Permutation feature importance using Hist Gradient Boosting

Important predictors included:

- `pressure_mb`
- `humidity`
- `cloud`
- `wind_kph`
- `month`
- `precip_mm`

Pressure was the most influential feature in both feature importance methods.

## Spatial and Geographical Analysis

Spatial analysis was performed using **latitude** and **longitude**.

This helped visualize:

- Global temperature distribution
- Global precipitation distribution
- Geographical weather differences across countries

Country-level analysis showed that weather conditions vary significantly by region. Some countries had higher average temperatures, while others had higher precipitation or humidity.

---

## Key Insights

- The dataset had no missing values or duplicate rows.
- Temperature showed clearer seasonal trends compared to precipitation.
- Precipitation was more irregular and highly skewed.
- Tree-based and boosting models performed better than Linear Regression.
- Hist Gradient Boosting was the best-performing forecasting model.
- The ensemble model performed close to the best model but did not surpass it.
- Isolation Forest successfully identified unusual weather observations.
- Pressure, humidity, and cloud cover were important predictors of temperature.
- Air quality indicators showed relationships with weather parameters.
- Spatial and geographical analysis revealed clear regional differences in weather patterns.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- LaTeX

---

## Machine Learning Models Used

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Hist Gradient Boosting Regressor
- Ensemble Model
- Isolation Forest for anomaly detection

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/weather-trend-forecasting.git
```

2. Navigate to the project folder:

```bash
cd weather-trend-forecasting
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook weather.ipynb
```

5. Run the notebook cells step by step.

## Report

A report is included in the project. The report contains:

- PM Accelerator mission
- Project objective
- Dataset overview
- Data cleaning and preprocessing
- Exploratory data analysis
- Forecasting model building
- Advanced forecasting and ensemble modeling
- Anomaly detection
- Unique analyses
- Key insights and conclusion
- Conclusion

This project demonstrates how global weather data can be used to analyze climate patterns, detect unusual weather events, study environmental relationships, and forecast future weather trends. Among all tested models, Hist Gradient Boosting achieved the best forecasting performance for daily average temperature prediction.

The project combines traditional EDA, machine learning forecasting, anomaly detection, feature importance, and spatial analysis to provide a complete data science workflow for weather trend forecasting.