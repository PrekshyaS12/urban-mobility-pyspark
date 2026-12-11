# Big Data Analytics of Synthetic Urban Traffic Data (PySpark)

Group coursework for the Big Data module, Herald College Kathmandu / University of Wolverhampton (2024).
Authors: Prekshya Siwakoti, Ayush Shakya.

## Overview
A PySpark analysis of a synthetic urban mobility dataset (32,903 rows, 10 columns: timestamp, congestion level, weather, road type, vehicle type, temperature, humidity, wind speed, precipitation, population density). The project covers data loading from HDFS, cleaning, exploratory analysis, a Spark ML preprocessing pipeline, and regression models for predicting congestion level.

## Pipeline
1. Load the CSV from HDFS with the Spark DataFrame API
2. Data understanding: schema, summary statistics, sample rows
3. Cleaning: duplicate and missing-value checks
4. Exploration with Spark DataFrame/SQL queries and visualizations (histograms, box plots, correlation heatmap, scatter plots)
5. Preprocessing: StringIndexer and OneHotEncoder for categorical columns, VectorAssembler, MinMaxScaler, Spark ML Pipeline
6. Modelling: Linear Regression and Random Forest Regressor (Spark ML), 80/20 split, evaluated with RMSE, MAE and R²

## Results as submitted
| Model | Test RMSE | Notes |
|---|---|---|
| Linear Regression | ~1.6e-14 | see known issue |
| Random Forest (10 trees) | 0.0748 | MAE 0.0605, R² 0.896 |

## Known issue (found after submission)
The feature vector in the modelling step was built from a column list that included the target (`congestion_level`), so these scores are inflated by target leakage and should not be read as predictive performance. The feature-importance table in the notebook is also mislabelled for the same reason. With the target excluded, no model beats a mean-prediction baseline (R² ≈ 0), which is expected because the congestion values in this synthetic dataset are uniformly random.
A corrected version is in `urban_mobility_corrected.ipynb`.

## Files
- `2227418_PrekshyaSiwakoti_Code.ipynb`: original coursework notebook
- `urban_mobility_corrected.ipynb`: corrected re-implementation (target excluded, baseline added)
- `urban_mobility.csv`: dataset

## Run
```bash
pip install pyspark pandas matplotlib seaborn scikit-learn
jupyter notebook
```
The original notebook reads from HDFS (`hdfs://localhost:9000/...`); change the path to the local CSV to run it elsewhere.