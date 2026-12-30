# CarDekho Used-Car Price Prediction

## Project Overview

This project focuses on analyzing used car data and developing Machine Learning regression models to predict vehicle selling prices using the CarDekho dataset.

The main objective is to understand the factors influencing used car prices, explore relationships between vehicle specifications and pricing, and evaluate different regression algorithms through systematic experimentation.

The project covers the complete practical workflow, including data understanding, data preparation, exploratory data analysis, feature analysis, model development, hyperparameter tuning, and performance evaluation.

## Objectives

- Understand the dataset structure and vehicle characteristics.
- Perform data cleaning and exploratory data analysis (EDA).
- Investigate relationships between vehicle features and selling prices.
- Analyze feature importance and predictive contributions.
- Develop and compare multiple regression algorithms.
- Apply target transformation to improve prediction performance.
- Optimize model hyperparameters using search-based methods.
- Evaluate models using MAE, RMSE, and R².
- Investigate the effects of feature removal, feature selection, and outlier handling.

## Dataset

The project uses the **CarDekho Used Car Dataset**.

**Target variable:**

- `selling_price`: The selling price of a used vehicle.

**Selected input features:**

- `car_name`
- `brand`
- `model`
- `vehicle_age`
- `km_driven`
- `seller_type`
- `fuel_type`
- `transmission_type`
- `mileage`
- `engine`
- `max_power`
- `seats`

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- CatBoost
- LightGBM
- Jupyter Notebook
- Google Colab

## Machine Learning Experiments

Several regression algorithms and modeling strategies were evaluated.

### Linear Models

- Linear Regression baseline
- Linear Regression with log-transformed target
- Linear Regression with RobustScaler
- Huber Regressor with log-transformed target

### Tree-Based Ensemble Models

- Random Forest Regressor
- ExtraTrees Regressor
- XGBoost Regressor
- CatBoost Regressor
- Gradient Boosting Regressor
- HistGradientBoosting Regressor
- LightGBM Regressor

### Distance-Based and Kernel-Based Models

- K-Neighbors Regressor (KNN)
- Support Vector Regression (SVR) with RBF kernel

### Additional Experiments

- Target transformation using `log1p()`
- Hyperparameter tuning using RandomizedSearchCV
- Correlation analysis
- Mutual Information
- Permutation Importance
- Feature removal experiments
- Embedded feature selection
- Outlier and small-sample analysis
- Train/test split comparison
- Hyperparameter optimization across multiple regression model families

## Model Performance Comparison

The following table summarizes the recorded test results. MAE, RMSE, and R² are reported on the original `selling_price` scale. For log-target experiments, predictions were inverse-transformed before calculating these metrics.

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Linear Regression Baseline | 167,533.95 | 353,894.03 | 0.7934 |
| Linear Regression + Log Target | 108,751.38 | 233,572.69 | 0.9100 |
| Huber Regressor + Log Target | 109,807.06 | 244,570.18 | 0.9013 |
| Random Forest + Log Target | 92,240.08 | 182,727.95 | 0.9449 |
| XGBoost + Log Target | 93,797.82 | 262,824.62 | 0.8866 |
| ExtraTrees + Log Target | 91,413.58 | **173,197.26** | **0.9505** |
| CatBoost + Log Target | **90,737.72** | 180,296.81 | 0.9464 |
| Gradient Boosting + Log Target + Random Search | 95,447.45 | 269,827.75 | 0.8799 |
| HistGradientBoosting + Log Target + Random Search | 93,526.82 | 192,207.34 | 0.9391 |
| LightGBM + Log Target + Random Search | 96,111.26 | 322,964.20 | 0.8280 |
| KNN + Log Target + Random Search | 100,788.43 | 214,270.11 | 0.9243 |
| SVR (RBF) + Log Target + Random Search | 97,722.90 | 181,563.89 | 0.9456 |

### Best Recorded Models

**ExtraTrees Regressor**

- Test R²: **0.9505**
- Test MAE: 91,413.58
- Test RMSE: 173,197.26

ExtraTrees achieved the highest recorded test R² and the lowest RMSE among the compared models.

**CatBoost Regressor**

- Test R²: 0.9464
- Test MAE: **90,737.72**
- Test RMSE: 180,296.81

CatBoost achieved the lowest MAE, making it a strong alternative when minimizing average absolute prediction error is the main priority.

**SVR with RBF Kernel**

- Test R²: 0.9456
- Test MAE: 97,722.90
- Test RMSE: 181,563.89

SVR achieved competitive R² and RMSE results, placing it close to the leading ensemble models. Its MAE was higher than ExtraTrees and CatBoost.

### Log-Scale Evaluation

The following R² scores were calculated on the transformed target scale. They are reported separately from the original-scale metrics above and should not be directly compared with original-scale MAE or RMSE.

| Model | Train R² (Log) | Test R² (Log) |
|---|---:|---:|
| Gradient Boosting | 0.9589 | 0.9395 |
| HistGradientBoosting | 0.9523 | 0.9385 |
| LightGBM | 0.9606 | 0.9400 |
| KNN | 0.9526 | 0.9259 |
| SVR (RBF) | 0.9407 | 0.9338 |

### Model Comparison and Key Findings

1. Log transformation substantially improved the Linear Regression baseline.
2. Tree-based ensemble models generally outperformed the initial linear models.
3. ExtraTrees achieved the strongest overall recorded performance based on R² and RMSE.
4. CatBoost achieved the lowest MAE.
5. SVR with an RBF kernel produced competitive results, with an original-scale R² of 0.9456 and RMSE of 181,563.89.
6. KNN achieved an original-scale R² of 0.9243, but its MAE and RMSE were higher than those of the leading ensemble models and SVR.
7. HistGradientBoosting performed best among Gradient Boosting, HistGradientBoosting, and LightGBM on the original target scale.
8. The recorded XGBoost, Gradient Boosting, and LightGBM experiments did not outperform the leading models.
9. Removing `engine` and `max_power` reduced predictive performance.
10. Feature selection did not improve the recorded ExtraTrees results.
11. The 80/20 train/test split achieved the highest R² among the evaluated split configurations.
12. Outlier and small-sample behavior was investigated as part of the ExtraTrees experiments.

## Project Structure

```text
-used-car-prices-analysis/
│
├── data/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   └── experiments/
│       ├── linear_models/
│       ├── random_forest/
│       ├── xgboost/
│       ├── catboost/
│       ├── extratrees/
│       └── feature_analysis/
│
├── reports/
│   ├── experiment_log_detailed.md
│   ├── extratrees_experiment_log.md
│   └── figures/
│       └── cardekho_project_overview.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation & Usage

Clone the repository:

```bash
git clone https://github.com/NovaDevPro360/-used-car-prices-analysis.git
cd -used-car-prices-analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the Jupyter notebooks and run the experiments.

## Detailed Experiment Reports

For a more detailed breakdown of the experiments and model comparisons, see:

- [Complete Experiment Log](reports/experiment_log_detailed.md)
- [ExtraTrees Experiment Log](reports/extratrees_experiment_log.md)

## Project Status

**Machine Learning experiments completed.**

The project includes multiple regression models, hyperparameter optimization, feature analysis, and comparative performance evaluation.

---

*This project is part of my practical journey in Machine Learning and AI Engineering.*
