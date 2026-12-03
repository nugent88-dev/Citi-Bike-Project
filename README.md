# NYC Citi Bike Analytics & Demand Prediction

An end-to-end data science project exploring New York City's Citi Bike system. It combines trip records, historical weather data, interactive geographic visualizations, and machine learning to understand cycling patterns and estimate hourly demand at bike stations.

## Project Objectives

- Identify when and where Citi Bike demand is highest.
- Compare trip durations and riding patterns for members and casual riders.
- Visualize popular stations, station-to-station routes, and geographic ride activity.
- Identify stations with imbalances between departures and arrivals.
- Build and evaluate a machine learning model for station-level bike demand.

## Data Sources

| Source | Data |
|---|---|
| [Citi Bike System Data](https://citibikenyc.com/system-data) | Trip timestamps, rider types, station IDs, station names, and geographic coordinates |
| [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Daily temperature, rainfall, snowfall, and wind speed |

The recorded analysis covers **965,092 trips from April 15–30, 2026**. Raw datasets are not included in this repository.

## Technologies

- **Python** — analysis and modeling
- **Pandas & NumPy** — data cleaning, aggregation, and feature engineering
- **Matplotlib & Seaborn** — exploratory data visualization
- **Folium** — interactive maps and route visualization
- **Scikit-learn** — Random Forest regression and model evaluation
- **Requests** — weather API integration
- **PyArrow & Joblib** — data and model exports
- **Jupyter Notebook** — reproducible workflow

## Project Workflow

1. **Data preparation:** Import trip records, remove duplicate ride IDs, handle missing essential values, convert timestamps, and calculate trip durations.
2. **Weather integration:** Retrieve historical weather data for New York City and join it to trips by date.
3. **Exploratory analysis:** Examine trip duration, hourly and daily demand, popular stations, and rider types.
4. **Geographic analysis:** Create interactive ride heatmaps, visualize popular routes, and calculate station imbalances.
5. **Demand modeling:** Aggregate rides by station and hour, engineer temporal and weather features, and train a Random Forest model.
6. **Evaluation and export:** Compare predictions with actual demand and a mean-demand baseline, then export the results and trained model.

## Key Findings

| Metric | Result |
|---|---:|
| Total trips analyzed | 965,092 |
| Average trip duration | 12.32 minutes |
| Median trip duration | 8.98 minutes |
| Busiest hour | 5:00 PM |
| Busiest day of the week | Thursday |
| Most popular start and end station | W 21 St & 6 Ave |
| Member trips | 814,917 |
| Casual trips | 150,175 |

Members accounted for approximately 84.4% of rides in the analyzed period. These findings describe the available April sample, not the entire year.

## Machine Learning Model

The Random Forest Regressor estimates the number of rides at a station during an hour. Input features include hour, day of the week, month, weekend status, station coordinates, temperature, rain, snow, and wind speed.

The model uses 50 trees with a maximum depth of 12. Training and testing are separated chronologically, using approximately the first 80% of unique hours for training and the remaining 20% for testing.

### Model Performance

| Evaluation metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 1.60 rides |
| Root Mean Squared Error (RMSE) | 2.66 rides |
| R² | 0.477 |
| Baseline MAE | 2.37 rides |

The model reduced mean absolute error by approximately 32% compared with the training-mean baseline in this evaluation.

## Getting Started

1. Download the desired trip-history CSV files from [Citi Bike](https://citibikenyc.com/system-data) and extract them into `Data/Raw/`.
2. Install the required Python libraries:

   ```bash
   pip install "pandas>=2.0" numpy requests matplotlib seaborn folium scikit-learn pyarrow joblib jupyter
   ```

3. Launch Jupyter from the project directory:

   ```bash
   jupyter notebook
   ```

4. Open [`citi_bike_corrected.ipynb`](citi_bike_corrected.ipynb) and run the cells in order. Internet access is required to retrieve weather data. Adjust the notebook's weather date range if analyzing trips outside the configured dates.

## Project Files and Outputs

| File or folder | Description |
|---|---|
| `citi_bike_corrected.ipynb` | Main analysis and modeling notebook |
| `Data/Raw/` | Input trip CSV files |
| `data/processed/citibike_test.parquet` | Cleaned trip data with weather features |
| `citibike_eda_summary.csv` | Summary of exploratory analysis |
| `traffic_map.html` | Interactive ride-density heatmap |
| `station_flows.html` | Interactive map of popular station-to-station routes |
| `data/demand_predictions.csv` | Actual and predicted demand |
| `citi_bike_model.pkl` | Trained Random Forest model |

The notebook generates these outputs when run successfully; generated files and raw data are not currently bundled with the notebook.

## Limitations and Future Improvements

- The current CSV-loading loop analyzes only the last CSV it reads. Combining all trip files would enable a more complete monthly or annual analysis.
- The model currently uses observed station-hours with recorded rides; including zero-ride hours would improve demand coverage.
- Historical daily weather measurements are used for retrospective modeling. A real-time forecasting system would need forecast weather inputs.
- Future work could compare additional models, incorporate holiday and event data, and develop an interactive demand dashboard.

