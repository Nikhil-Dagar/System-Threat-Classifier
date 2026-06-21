# System Threat Classifier

A machine learning project to predict whether a system is infected by malware, using telemetry data collected by antivirus software (system specs, software info, security settings, and usage behavior).

## 📌 Project Overview

The goal is to build a binary classification model that predicts the `target` column for a given `test.csv`, based on patterns learned from `train.csv`. Predictions are exported in `id`, `target` format as shown in `sample_submission.csv`.

## 📂 Dataset Description

- `train.csv`: Training dataset with features and `target`.
- `test.csv`: Test dataset without `target`.
- `sample_submission.csv`: Shows the expected submission format.

### ✅ Target

- `target`: Binary value (1 = Malware detected, 0 = No malware detected).

### 🔑 Key Features

Examples of features in the dataset:
- System specs: `Processor`, `PrimaryDiskType`, `TotalPhysicalRAMMB`
- Software info: `ProductName`, `AppVersion`, `OSVersion`, `EngineVersion`
- Security settings: `IsBetaUser`, `IsSystemProtected`, `FirewallEnabled`, `IsSecureBootEnabled`
- Location/Region: `CountryID`, `CityID`, `GeoRegionID`
- User behavior/environment: `SMode`, `IsGamer`, `FlightRing`, `LicenseActivationChannel`

## 🧠 Model Overview

The notebook includes:
- Exploratory Data Analysis (EDA) — distributions, outliers, correlations
- Data cleaning and handling of missing values
- Encoding of categorical variables
- Feature preprocessing pipeline (imputation, scaling, one-hot encoding)
- Training and comparison of multiple classifiers: Decision Tree, Logistic Regression, AdaBoost, and XGBoost
- Hyperparameter tuning via GridSearchCV
- Final prediction on test data and submission file generation

## 🚀 How to Run

1. Clone this repository
2. Place `train.csv`, `test.csv`, and `sample_submission.csv` inside a `Dataset/` folder
3. Install dependencies: `pip install pandas numpy scikit-learn matplotlib seaborn xgboost`
4. Open `model.ipynb` in Jupyter Notebook and run all cells

## 📊 Results

| Model | Test Accuracy |
|--------|--------------|
| XGBoost | 0.6223 |
| AdaBoost | 0.6146 |
| Logistic Regression | 0.6132 |
| Decision Tree | 0.6012 |

XGBoost was selected as the final model based on test accuracy.
