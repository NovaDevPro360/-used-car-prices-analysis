# CarDekho Used-Car Price Prediction

## Project Overview

This project focuses on analyzing used car data and building Machine Learning regression models to predict vehicle selling prices using the CarDekho dataset.

The main objective is to understand the factors influencing used car prices, explore relationships between vehicle specifications and pricing, and develop predictive models with strong generalization performance.

The project covers the complete practical workflow, from data understanding and exploratory analysis to model development, hyperparameter tuning, and experimental evaluation.

## Objectives

- Understand the dataset structure and vehicle characteristics.
- Perform data cleaning and exploratory data analysis (EDA).
- Investigate relationships between vehicle features and selling prices.
- Evaluate feature importance and predictive contributions.
- Develop and compare multiple regression models.
- Apply target transformation and hyperparameter optimization.
- Evaluate model performance using MAE, RMSE, and R².
- Identify the most effective modeling approach through controlled experiments.

## Dataset

The project uses the **CarDekho Used Car Dataset**.

The target variable is:

- `selling_price`: The selling price of a used vehicle.

Selected input features include:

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
- Jupyter Notebook
- Google Colab

## Machine Learning Experiments

Several regression algorithms and optimization strategies were evaluated:

- Linear Regression
- Huber Regressor
- Random Forest
- XGBoost
- ExtraTrees
- CatBoost

Additional experiments included:

- Log transformation of the target variable.
- Hyperparameter tuning using search-based optimization.
- Feature importance analysis.
- Feature removal experiments.
- Feature selection.
- Sample weighting.
- Train/test split comparison.

## Model Performance

The following table summarizes the recorded test results. All metrics are reported on the original selling-price scale.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 167,533.95 | 353,894.03 | 0.7934 |
| Linear Regression + Log Target | 108,751.38 | 233,572.69 | 0.9100 |
| Huber Regressor + Log Target | 109,807.06 | 244,570.18 | 0.9013 |
| Random Forest + Log Target | 92,240.08 | 182,727.95 | 0.9449 |
| XGBoost + Log Target | 93,797.82 | 262,824.62 | 0.8866 |
| ExtraTrees + Log Target | 91,413.58 | **173,197.26** | **0.9505** |
| CatBoost + Log Target | **90,737.72** | 180,296.81 | 0.9464 |

### Best Recorded Results

**ExtraTrees**
- R²: 0.9505
- MAE: 91,413.58
- RMSE: 173,197.26

**CatBoost**
- R²: 0.9464
- MAE: 90,737.72
- RMSE: 180,296.81

ExtraTrees achieved the highest R² and lowest RMSE, while CatBoost achieved the lowest MAE.

## Key Findings

1. Log transformation significantly improved the Linear Regression baseline.
2. Tree-based ensemble models outperformed the initial linear models.
3. ExtraTrees achieved the strongest overall recorded performance.
4. CatBoost provided the lowest absolute prediction error (MAE).
5. Removing `engine` and `max_power` reduced predictive performance.
6. Feature selection did not improve the recorded results.
7. The tested sample-weighting strategy did not provide better performance.
8. The 80/20 train/test split achieved the highest R² among the evaluated split configurations.

## Project Structure

```text
-used-car-prices-analysis/
│
├── notebooks/
│   ├── Data Understanding & Preparation
│   ├── Exploratory Data Analysis
│   └── Machine Learning Experiments
│
├── reports/
│   └── experiment_log_detailed.md
│
├── data/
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

Open the notebooks and run the experiments.

## Detailed Experiment Report

For a more detailed breakdown of the experiments, model comparisons, feature-removal tests, and optimization results, see:

[Detailed Experiment Log](reports/experiment_log_detailed.md)

## Project Status

**Machine Learning experiments completed; further improvements and reproducibility work are ongoing.**

---

*This project is part of my practical journey in Machine Learning and AI Engineering.*