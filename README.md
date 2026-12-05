# University Parking Risk Prediction using MLOps

## 1. Project Overview

The **University Parking Risk Prediction System** is a machine learning-based project that predicts whether parking demand at a university will exceed the available parking capacity during the next hour.

The system considers current parking occupancy, expected vehicle arrivals and departures, visitor arrivals, campus activity, and festival conditions.

The project follows an end-to-end MLOps approach, including dataset versioning, feature engineering, model training, experiment tracking, workflow automation, API deployment, and automated testing.

## 2. Problem Statement

University parking demand changes based on student arrivals, visitors, campus activities, and special events. During busy periods, parking demand may exceed the available capacity.

This project predicts the parking condition as:

- **0 – Normal:** Parking demand is within the available capacity.
- **1 – At Risk:** Parking demand is expected to reach or exceed the available capacity.

## 3. Project Objectives

- Generate synthetic parking datasets for regular and festival conditions.
- Maintain V1 and V2 dataset versions.
- Perform reusable data preprocessing and feature engineering.
- Train and compare machine learning models.
- Track and register models using MLflow.
- Automate the workflow using Prefect.
- Develop prediction endpoints using FastAPI.
- Validate input data and run automated tests.
- Implement CI using GitHub Actions.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas and NumPy | Data processing |
| Scikit-learn | Machine learning |
| MLflow | Experiment tracking and model registry |
| Prefect | Workflow automation |
| FastAPI | Model serving |
| Pytest | Automated testing |
| GitHub Actions | Continuous integration |
| Google Colab | Development environment |

## 5. Dataset Description

Two dataset versions were created using synthetic parking data.

| Dataset | Records | Description |
|---|---:|---|
| V1 | 400 | Regular parking conditions |
| Festival Data | 150 | Festival parking conditions |
| V2 | 550 | Regular and festival records combined |

### Input Features

- Current Occupancy
- Parking Capacity
- Expected Arrivals
- Expected Departures
- Visitor Arrivals
- Campus Activity
- Festival Indicator

### Engineered Features

1. Occupancy Rate
2. Net Vehicle Change
3. Projected Occupancy
4. Projected Utilization

## 6. Machine Learning Models

Two models were developed and evaluated:

- Logistic Regression – Baseline model trained using V1.
- Random Forest – Improved model trained using V2.

### Model Evaluation Results

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Precision | 0.8000 | 0.8462 |
| Recall | 0.6667 | 0.9167 |
| Positive-class F1-score | 0.7273 | 0.8800 |

**Result:** Random Forest achieved a higher positive-class F1-score on the combined held-out test dataset.

*Note: The regular-condition held-out test subset contained no At Risk examples. Therefore, its positive-class performance requires further evaluation using a more representative test dataset.*

## 7. MLOps Implementation

### Data Versioning
Created V1 and V2 datasets to represent regular and festival parking conditions.

### Feature Engineering
Implemented reusable preprocessing in `src/preprocessing.py`. The same feature function is used by the API.

### Model Tracking
Used MLflow to record experiments and register model versions.

### Workflow Automation
Used Prefect to execute data preparation, training, evaluation, and model registration tasks.

### Model Serving
Developed a FastAPI application with the following endpoints:

- `GET /health` – Checks API availability.
- `POST /predict` – Predicts parking risk.

### Input Validation
The API rejects:
- Negative vehicle counts.
- Current occupancy greater than parking capacity.
- Invalid capacity and campus activity values.

### Continuous Integration
GitHub Actions executes automated API tests when changes are pushed or pull requests are created.

## 8. Sample Predictions

| Scenario | Expected Result |
|---|---|
| Regular parking conditions | Normal |
| Festival parking conditions | At Risk |

The API was tested with both regular and festival input examples.

## 9. Project Structure

```text
University-Parking-MLOps/
│
├── data/
│   ├── parking_v1.csv
│   ├── parking_v2.csv
│   ├── festival_data.csv
│   ├── v1_train.csv
│   ├── v2_train.csv
│   └── heldout_test.csv
│
├── src/
│   ├── __init__.py
│   └── preprocessing.py
│
├── models/
│   ├── production_model.pkl
│   └── production_info.json
│
├── api/
│   └── main.py
│
├── tests/
│   └── test_api.py
│
├── workflows/
│
├── reports/
│   ├── final_model_comparison.csv
│   └── condition_wise_comparison.csv
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── requirements.txt
└── README.md
```

## 10. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd University-Parking-MLOps
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run API

```bash
uvicorn api.main:app --host 127.0.0.1 --port 8000
```

### Step 4: Check API Health

```bash
curl http://127.0.0.1:8000/health
```

### Step 5: Run Automated Tests

```bash
python -m pytest tests/test_api.py -v
```

## 11. Conclusion

The University Parking Risk Prediction project demonstrates an end-to-end MLOps workflow for predicting parking demand risk.

It combines machine learning, reusable feature engineering, MLflow experiment tracking, Prefect workflow automation, FastAPI model serving, automated testing, and GitHub Actions CI.

The project provides a foundation for improving university parking management and can be extended in the future using real-time parking sensor data.

## 12. Future Enhancements

- Integrate real-time parking sensor data.
- Improve the balance of regular-condition training and test data.
- Add model performance monitoring.
- Retrain models when new parking data becomes available.
- Develop a dashboard to display parking predictions.

---

**Project:** University Parking Risk Prediction using MLOps  
**Lab:** External Lab 11  
**Environment:** Google Colab  
**Language:** Python
