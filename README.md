# Wine Quality Prediction — End-to-End ML Pipeline

Predicts wine quality (0-10 scale) from 11 physicochemical properties 
(acidity, sulphates, alcohol content, etc.) using the UCI Red Wine 
Quality dataset (1,599 samples).

## Pipeline
Data Ingestion → Validation → Transformation → Model Training → Evaluation
Tracked with MLflow.

## Results
Initially trained with ElasticNet (R² = 0.28). Switched to a 
RandomForestRegressor, improving R² to 0.53 and reducing RMSE by ~19%.

## Run it
pip install -r requirements.txt
python main.py