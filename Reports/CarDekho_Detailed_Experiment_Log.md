# CarDekho Used-Car Price Prediction — Detailed Experiment Log

## 1. Experiment Objective

The objective of this experiment series was to improve regression performance when predicting `selling_price` using the CarDekho used-car dataset.

Multiple regression algorithms and optimization strategies were investigated to understand their predictive performance and identify the most effective modeling approach.

The experiments covered:

- Baseline model evaluation
- Target transformation
- Robust scaling
- Regression algorithm comparison
- Hyperparameter tuning
- Feature importance analysis
- Feature removal
- Feature selection
- Train/test split sensitivity
- Outlier and small-sample investigation

## 2. Initial Baseline Model

Linear Regression was used as the initial baseline to establish a reference performance before applying more advanced modeling strategies.

### Baseline Results

| Metric | Result |
|---|---:|
| Test MAE | 167,533.95 |
| Test RMSE | 353,894.03 |
| Test R² | 0.7934 |

The baseline provided a reference for evaluating subsequent experiments.

## 3. Target Transformation Experiment

The target variable `selling_price` was highly skewed. A logarithmic transformation using `log1p()` was investigated to reduce the influence of large target values.

The transformed target was converted back to the original scale using the inverse transformation before calculating the main error metrics.

### Results

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Linear Regression Baseline | 167,533.95 | 353,894.03 | 0.7934 |
| Linear Regression + Log Target | 108,751.38 | 233,572.69 | 0.9100 |

The log-scale R² of the transformed Linear Regression model was approximately 0.9245.

### Finding

Log transformation substantially improved the Linear Regression baseline.

The improvement was observed across MAE, RMSE, and R² on the original target scale.

## 4. Robust Scaling and Huber Regression

Robust scaling was investigated as a preprocessing strategy to reduce the influence of extreme feature values on feature scaling.

The RobustScaler experiment and the Huber Regressor experiment represent different approaches:

- `RobustScaler` changes the scaling of input features using the median and interquartile range.
- `HuberRegressor` uses a regression loss that is less sensitive to large residuals than ordinary squared-error regression.

### Huber Regressor Results

| Metric | Result |
|---|---:|
| Test MAE | 109,807.06 |
| Test RMSE | 244,570.18 |
| Test R² | 0.9013 |

### Finding

Huber Regressor with log-transformed target improved substantially over the original Linear Regression baseline, but did not outperform the log-transformed Linear Regression result in the recorded comparison.

The RobustScaler experiment was also investigated as a separate preprocessing approach.

## 5. Tree-Based Model Comparison

Tree-based ensemble algorithms were evaluated to capture nonlinear relationships between vehicle characteristics and selling prices.

The evaluated models included:

- Random Forest
- ExtraTrees
- XGBoost
- CatBoost
- Gradient Boosting
- HistGradientBoosting
- LightGBM
- K-Neighbors Regressor (KNN)
- Support Vector Regression (SVR) with an RBF kernel

Log transformation was used in the corresponding model experiments. Gradient Boosting, HistGradientBoosting, LightGBM, KNN, and SVR were evaluated with search-based hyperparameter tuning and a log-transformed target.

### Benchmark Results

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Random Forest + Log Target | 92,240.08 | 182,727.95 | 0.9449 |
| XGBoost + Log Target | 93,797.82 | 262,824.62 | 0.8866 |
| ExtraTrees + Log Target | 91,413.58 | **173,197.26** | **0.9505** |
| CatBoost + Log Target | **90,737.72** | 180,296.81 | 0.9464 |
| Gradient Boosting + Log Target + RandomizedSearch | 95,447.45 | 269,827.75 | 0.8799 |
| HistGradientBoosting + Log Target + RandomizedSearch | 93,526.82 | 192,207.34 | 0.9391 |
| LightGBM + Log Target + RandomizedSearch | 96,111.26 | 322,964.20 | 0.8280 |
| KNN + Log Target + RandomizedSearch | 100,788.43 | 214,270.11 | 0.9243 |
| SVR (RBF) + Log Target + RandomizedSearch | 97,722.90 | 181,563.89 | 0.9456 |

### Findings

- Random Forest achieved competitive performance.
- ExtraTrees achieved the highest R² and lowest RMSE in the recorded benchmark.
- CatBoost achieved the lowest MAE.
- The recorded XGBoost experiment did not outperform the leading models.
- HistGradientBoosting achieved the strongest original-scale R² among Gradient Boosting, HistGradientBoosting, and LightGBM, with R² 0.9391 and RMSE 192,207.34.
- Gradient Boosting achieved an original-scale R² of 0.8799, while LightGBM achieved 0.8280 in the recorded runs.
- SVR with an RBF kernel achieved an original-scale R² of 0.9456 and RMSE of 181,563.89, making it competitive with the leading ensemble models.
- KNN achieved an original-scale R² of 0.9243, with higher MAE and RMSE than the strongest recorded models.
- ExtraTrees and CatBoost remained ahead of these models in the overall benchmark.

These results demonstrate that model selection should consider multiple evaluation metrics rather than relying on R² alone.

## 6. Hyperparameter Tuning

Search-based hyperparameter optimization was applied to improve model performance.

### ExtraTrees

ExtraTrees was tuned using `RandomizedSearchCV`.

The main recorded search configuration included:

| Setting | Value |
|---|---:|
| Number of candidates | 25 |
| Cross-validation folds | 4 |
| Scoring | R² |
| Random state | 42 |

The best recorded test performance was:

- MAE: 91,413.58
- RMSE: 173,197.26
- R²: 0.9505

Additional ExtraTrees experiments are documented separately in `extratrees_experiment_log.md`.

### CatBoost

CatBoost was also tuned using search-based optimization.

Recorded results:

| Item | Result |
|---|---:|
| Best CV R² | Approximately 0.94199 |
| `random_strength` | 1 |
| `learning_rate` | 0.05 |
| `l2_leaf_reg` | 3 |
| `iterations` | 1500 |

Final test performance:

| Metric | Result |
|---|---:|
| MAE | 90,737.72 |
| RMSE | 180,296.81 |
| R² | 0.9464 |

CatBoost achieved the lowest MAE in the recorded model benchmark.

### Gradient Boosting, HistGradientBoosting, and LightGBM

Three additional tree-based boosting algorithms were evaluated using `RandomizedSearch` hyperparameter tuning with a log-transformed target.

#### Original-Scale Test Results

The following metrics were calculated after converting predictions back to the original `selling_price` scale.

| Model | Test MAE | Test MSE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| Gradient Boosting + Log Target | 95,447.45 | 72,807,015,507.53 | 269,827.75 | 0.8799 |
| HistGradientBoosting + Log Target | 93,526.82 | 36,943,662,800.88 | 192,207.34 | 0.9391 |
| LightGBM + Log Target | 96,111.26 | 104,305,876,680.39 | 322,964.20 | 0.8280 |

#### Log-Scale R² Results

The following scores were measured on the transformed target scale and are reported separately from the original-scale test metrics.

| Model | Train R² (Log) | Test R² (Log) |
|---|---:|---:|
| Gradient Boosting | 0.9589 | 0.9395 |
| HistGradientBoosting | 0.9523 | 0.9385 |
| LightGBM | 0.9606 | 0.9400 |

#### Findings

- HistGradientBoosting achieved the lowest RMSE and MAE among these three newly tested models on the original price scale.
- Gradient Boosting achieved a higher original-scale MAE than HistGradientBoosting and a substantially higher RMSE.
- LightGBM had the highest log-scale test R² among these three models, but its original-scale test R² was the lowest. This illustrates why transformed-scale scores should not be used as a substitute for evaluation on the original price scale.
- None of these three models surpassed the previously recorded ExtraTrees or CatBoost results in the overall benchmark.

### K-Neighbors Regressor and Support Vector Regression

KNN and SVR were evaluated with `RandomizedSearchCV` and a log-transformed target. SVR used the RBF kernel.

#### Original-Scale Test Results

Predictions were inverse-transformed before calculating the following metrics on the original `selling_price` scale.

| Model | Test MAE | Test MSE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| KNN + Log Target | 100,788.43 | 45,911,678,461.25 | 214,270.11 | 0.9243 |
| SVR (RBF) + Log Target | 97,722.90 | 32,965,444,475.23 | 181,563.89 | 0.9456 |

#### Log-Scale R² Results

| Model | Train R² (Log) | Test R² (Log) |
|---|---:|---:|
| KNN | 0.9526 | 0.9259 |
| SVR (RBF) | 0.9407 | 0.9338 |

#### Findings

- SVR with the RBF kernel achieved stronger original-scale performance than KNN across MAE, RMSE, and R².
- SVR's original-scale R² of 0.9456 was close to Random Forest (0.9449), CatBoost (0.9464), and ExtraTrees (0.9505).
- KNN achieved a respectable R² of 0.9243, but its prediction errors were higher than those of the leading ensemble models and SVR.
- The log-scale scores are reported separately and should not be substituted for original-scale price prediction metrics.

## 7. Feature Importance Analysis

Feature contribution was investigated using multiple approaches, including:

- Correlation analysis
- Mutual Information
- Permutation Importance
- Embedded feature importance

These methods were used to investigate which vehicle characteristics contained useful predictive information.

The feature analysis indicated that variables such as `max_power`, `model`, `car_name`, `engine`, and `mileage` contained substantial information about used-car prices.

Feature importance results were used to guide subsequent feature-removal and feature-selection experiments.

## 8. Feature-Removal Experiments

Two vehicle specifications were investigated through controlled feature-removal experiments:

- `engine`
- `max_power`

### Results

| Feature Set | Best CV R² | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| All Features | 0.953823 | 91,413.58 | 173,197.26 | 0.950525 |
| Without `engine` | 0.934894 | 93,368.31 | 185,170.75 | 0.943448 |
| Without `max_power` | 0.931014 | 97,120.06 | 208,161.67 | 0.928533 |

Each feature-removal search used 4-fold cross-validation with 25 candidates, resulting in 100 fits per search.

### Finding

Removing either feature reduced predictive performance.

Removing `max_power` caused the larger decline in test R² and the larger increase in prediction errors.

Both features provided useful predictive information.

## 9. Feature-Selection Experiment

An embedded feature-selection experiment was conducted to investigate whether reducing the number of input features could improve model performance.

### Results

| Metric | Before Selection | After Selection |
|---|---:|---:|
| Test MAE | 91,413.58 | 93,096.56 |
| Test RMSE | 173,197.26 | 177,916.33 |
| Test R² | **0.950525** | 0.947792 |

### Finding

Feature selection did not improve the recorded results.

The original feature set performed better across all three evaluation metrics.

This suggests that some of the removed features contained useful predictive information.

## 10. Train/Test Split Experiment

Different test sizes were evaluated to investigate the sensitivity of ExtraTrees performance to the train/test split.

| Test Size | Train Size | Train R² | Test R² | R² Gap |
|---:|---:|---:|---:|---:|
| 0.20 | 0.80 | 0.955213 | **0.950525** | 0.004688 |
| 0.19 | 0.81 | 0.957782 | 0.948469 | 0.009313 |
| 0.17 | 0.83 | 0.961902 | 0.946575 | 0.015327 |
| 0.21 | 0.79 | 0.952540 | 0.948384 | 0.004156 |
| 0.22 | 0.78 | 0.953012 | 0.948349 | 0.004663 |

### Finding

The 80/20 split achieved the highest test R² among the five evaluated configurations.

The train/test R² gap was approximately 0.0047.

These results describe the tested split configurations and do not establish that 80/20 will be optimal across every possible random split.

## 11. Outlier and Small-Sample Investigation

Outlier behavior and the effect of limited observations were investigated in a separate ExtraTrees experiment.

The investigation was intended to understand whether unusual observations and small groups of samples affected model behavior.

The available experiment records do not provide a complete numerical before-and-after comparison, so no specific performance improvement is claimed here.

## 12. Overall Model Comparison

The following table summarizes the main recorded model results.

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Linear Regression | 167,533.95 | 353,894.03 | 0.7934 |
| Linear Regression + Log Target | 108,751.38 | 233,572.69 | 0.9100 |
| Huber Regressor + Log Target | 109,807.06 | 244,570.18 | 0.9013 |
| Random Forest + Log Target | 92,240.08 | 182,727.95 | 0.9449 |
| XGBoost + Log Target | 93,797.82 | 262,824.62 | 0.8866 |
| ExtraTrees + Log Target | 91,413.58 | **173,197.26** | **0.9505** |
| CatBoost + Log Target | **90,737.72** | 180,296.81 | 0.9464 |
| Gradient Boosting + Log Target + RandomizedSearch | 95,447.45 | 269,827.75 | 0.8799 |
| HistGradientBoosting + Log Target + RandomizedSearch | 93,526.82 | 192,207.34 | 0.9391 |
| LightGBM + Log Target + RandomizedSearch | 96,111.26 | 322,964.20 | 0.8280 |
| KNN + Log Target + RandomizedSearch | 100,788.43 | 214,270.11 | 0.9243 |
| SVR (RBF) + Log Target + RandomizedSearch | 97,722.90 | 181,563.89 | 0.9456 |

## 13. Final Conclusion

The experiments demonstrate that nonlinear tree-based ensemble models provided stronger predictive performance than the initial linear models in this CarDekho regression task.

The strongest recorded overall result came from ExtraTrees, which achieved:

- **Test R²: 0.9505**
- **Test MAE: 91,413.58**
- **Test RMSE: 173,197.26**

CatBoost was also highly competitive and achieved the lowest MAE of 90,737.72.

Gradient Boosting, HistGradientBoosting, and LightGBM were evaluated alongside the other regression models using RandomizedSearch tuning and log target transformation. HistGradientBoosting achieved the strongest original-scale performance among these three, with R² 0.9391, MAE 93,526.82, and RMSE 192,207.34. Gradient Boosting and LightGBM produced weaker original-scale results.

KNN and SVR were also evaluated using search-based tuning and log target transformation. SVR with an RBF kernel achieved R² 0.9456 and RMSE 181,563.89 on the original price scale, placing it close to the leading ensemble models. KNN achieved R² 0.9243 and RMSE 214,270.11. Across these two models, SVR performed better on all three original-scale metrics.

The log-scale R² values are reported separately because they measure performance on the transformed target. Original-scale metrics remain the primary basis for comparing the accuracy of selling-price predictions.

The experiments further showed that:

- Log transformation substantially improved the linear baseline.
- Vehicle specifications such as `engine` and `max_power` contributed useful predictive information.
- Feature selection did not improve the recorded ExtraTrees results.
- SVR with an RBF kernel delivered competitive results, while KNN showed weaker prediction accuracy than SVR.
- HistGradientBoosting was the strongest of the Gradient Boosting, HistGradientBoosting, and LightGBM runs on the original target scale.
- The 80/20 split achieved the highest test R² among the evaluated split configurations.

Overall, the project demonstrates a practical Machine Learning workflow involving model comparison, hyperparameter optimization, feature investigation, and evidence-based model evaluation.

The reported results are specific to the recorded dataset and evaluation setup. Further reproducibility checks using a fixed evaluation protocol would be useful before deployment.

---

