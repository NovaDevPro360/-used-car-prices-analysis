# CarDekho Used-Car Price Prediction — Experiment Log

## 1. Objective

The objective of these experiments was to improve regression performance for predicting `selling_price` using the CarDekho used-car dataset. Experiments investigated target transformation, model families, hyperparameter search, feature contribution, feature selection, sample weighting, and train/test split sensitivity.

## 2. Model Benchmark

The following values were transcribed from the experiment screenshots. MAE, RMSE, and R² are reported on the original `selling_price` scale unless explicitly marked as log-scale R².

| Model / Experiment | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Linear Regression baseline | 167,533.95 | 353,894.03 | 0.7934 |
| Linear Regression + Log Target | 108,751.38 | 233,572.69 | 0.9100 |
| Huber Regressor + Log Target | 109,807.06 | 244,570.18 | 0.9013 |
| Random Forest + Log Target | 92,240.08 | 182,727.95 | 0.9449 |
| XGBoost + Log Target | 93,797.82 | 262,824.62 | 0.8866 |
| ExtraTrees + Log Target | 91,413.58 | 173,197.26 | **0.9505** |
| CatBoost + Log Target | **90,737.72** | 180,296.81 | 0.9464 |

**Interpretation:** ExtraTrees achieved the highest recorded test R² and the lowest RMSE. CatBoost achieved the lowest MAE, while Random Forest was also competitive. The XGBoost run shown had a noticeably higher RMSE and lower R² than the leading tree ensembles.

## 3. Target Transformation

A log transformation of the target was tested to reduce the influence of the highly skewed price distribution.

- Linear Regression baseline: test R² = 0.7934.
- Linear Regression with log-transformed target: original-scale test R² ≈ 0.9100.
- The log-scale R² for the transformed linear model was approximately 0.9245.

Predictions were converted back to the original price scale using the inverse exponential transformation before calculating MAE and RMSE. This made the error metrics interpretable in the original target units.

## 4. Hyperparameter Search and Model Tuning

### ExtraTrees

An ExtraTrees model was tuned using a search-based workflow. The recorded final test result was:

| Metric | Result |
|---|---:|
| Test MAE | 91,413.58 |
| Test RMSE | 173,197.26 |
| Test R² | **0.9505** |
| Train R² (log target) | 0.9580 |
| Test R² (log target) | 0.9370 |

The train/test scores suggest a relatively small gap in the recorded evaluation. The exact ExtraTrees search space and selected hyperparameters are not visible in the supplied screenshots, so they are intentionally not reconstructed here.

### CatBoost

The CatBoost experiment used hyperparameter search. The screenshot records:

- Best cross-validation R²: approximately **0.94199**.
- Visible selected parameters: `random_strength = 1`, `learning_rate = 0.05`, `l2_leaf_reg = 3`, and `iterations = 1500` (the parameter text is partially clipped in the screenshot).

Final held-out test performance:

| Metric | Result |
|---|---:|
| MAE | 90,737.72 |
| RMSE | 180,296.81 |
| R² | 0.9464 |

CatBoost achieved the lowest MAE in the displayed benchmark, but ExtraTrees had a better RMSE and R².

### Search Workload in Feature-Removal Runs

The feature-removal output shows **4-fold cross-validation with 25 candidates, totalling 100 fits** for each search run. The screenshots do not expose the complete parameter grids, so no unverified search ranges are reported.

## 5. Feature-Removal Experiments

Two controlled feature-removal experiments were recorded:

| Feature Set | Best CV R² | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| Baseline / all features | 0.953823 | 91,413.58 | 173,197.26 | 0.950525 |
| Without `engine` | 0.934894 | 93,368.31 | 185,170.75 | 0.943448 |
| Without `max_power` | 0.931014 | 97,120.06 | 208,161.67 | 0.928533 |

Both `engine` and `max_power` contributed useful predictive information. Removing either feature reduced performance, with removing `max_power` causing the larger decline.

## 6. Feature-Selection Experiment

The recorded comparison was:

| Version | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Before feature selection | 91,413.58 | 173,197.26 | 0.950525 |
| After feature selection | 93,096.56 | 177,916.33 | 0.947792 |

Feature selection did not improve the model. The full feature set performed better on all three reported test metrics.

## 7. Sample-Weighting Experiment

A sample-weight search evaluated combinations of `Alpha` and `Cap`. The best recorded combination was:

| Parameter / Metric | Result |
|---|---:|
| Alpha | 0.25 |
| Cap | 3.0 |
| Mean MAE | 101,871.34 |
| Mean RMSE | 334,618.14 |
| Mean R² | 0.863746 |

This experiment did not outperform the strongest model results. Under the tested configurations, sample weighting was not a beneficial strategy.

## 8. Train/Test Split Experiment

Five test sizes were compared:

| Test Size | Train Size | Train R² | Test R² | R² Gap |
|---:|---:|---:|---:|---:|
| 0.20 | 0.80 | 0.955213 | **0.950525** | 0.004688 |
| 0.19 | 0.81 | 0.957782 | 0.948469 | 0.009313 |
| 0.17 | 0.83 | 0.961902 | 0.946575 | 0.015327 |
| 0.21 | 0.79 | 0.952540 | 0.948384 | 0.004156 |
| 0.22 | 0.78 | 0.953012 | 0.948349 | 0.004663 |

The 80/20 split achieved the highest test R² among the five evaluated splits. The train/test R² gap was approximately 0.0047, indicating a close fit in this particular split comparison.

## 9. Overall Findings

1. Log transformation substantially improved the linear baseline.
2. Tree-based ensemble models provided the strongest results.
3. ExtraTrees achieved the highest test R² and lowest RMSE in the displayed benchmark.
4. CatBoost achieved the lowest MAE, showing that the best model can depend on the evaluation metric.
5. Removing `engine` or `max_power` reduced model performance.
6. Feature selection slightly worsened all reported test metrics.
7. The tested sample-weighting configurations did not improve performance.
8. The 80/20 split performed best among the five tested split ratios.

## 10. Final Conclusion

The experiment series shows that used-car price prediction in this dataset benefits from nonlinear ensemble methods and from retaining informative vehicle specifications. The strongest recorded overall result came from ExtraTrees, with a test R² of **0.9505**, MAE of approximately **91.4K**, and RMSE of approximately **173.2K** in the dataset's price units.

CatBoost remained a strong alternative and achieved a slightly lower MAE, but its RMSE and R² were weaker than ExtraTrees in the reported test evaluation. The feature-removal, feature-selection, and sample-weighting experiments were also valuable: they showed that several plausible modifications did not improve the model.

The results are specific to the recorded evaluation setup. A final reproducible run with a fixed split, documented search space, and saved best estimator is recommended before treating these scores as deployment-level performance.

---
*Source: experiment screenshots in `My Experiments.pdf`. Search spaces that were not visible in the screenshots have not been invented.*
