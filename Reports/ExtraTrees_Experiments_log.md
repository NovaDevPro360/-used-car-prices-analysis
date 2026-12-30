# ExtraTrees Regressor — Detailed Experiment Log

## 1. Experiment Objective

This experiment series focused on improving and evaluating an ExtraTrees Regressor for used-car price prediction using the CarDekho dataset.

The target variable was transformed using `log1p()` during training. Predictions were converted back to the original price scale using `expm1()` before calculating the main evaluation metrics.

The experiments investigated:

- Hyperparameter tuning
- Train/test split sensitivity
- Parameter limits
- Feature removal
- Embedded feature selection
- Outlier and small-sample behavior

## 2. Main ExtraTrees Model and Hyperparameter Tuning

The main model used a preprocessing pipeline containing:

- `StandardScaler` for numerical features
- `OneHotEncoder` for categorical features
- `ExtraTreesRegressor`
- `RandomizedSearchCV` for hyperparameter optimization

### Search Configuration

| Setting | Value |
|---|---:|
| Search method | RandomizedSearchCV |
| Number of candidates | 25 |
| Cross-validation folds | 4 |
| Scoring | R² |
| Random state | 42 |

### Recorded Performance

| Metric | Result |
|---|---:|
| Test MAE | 91,413.58 |
| Test RMSE | 173,197.26 |
| Test R² | **0.9505** |
| Train R² (log scale) | 0.9580 |
| Test R² (log scale) | 0.9370 |

The model achieved a strong test R² of approximately 0.95 on the original price scale.

The exact selected hyperparameters are not reproduced because the complete parameter output is not available in the supplied experiment screenshots.

## 3. Train/Test Split Experiment

Different test sizes were evaluated to investigate the model's sensitivity to the data split.

| Test Size | Train Size | Train R² | Test R² | R² Gap |
|---:|---:|---:|---:|---:|
| 0.20 | 0.80 | 0.955213 | **0.950525** | 0.004688 |
| 0.19 | 0.81 | 0.957782 | 0.948469 | 0.009313 |
| 0.17 | 0.83 | 0.961902 | 0.946575 | 0.015327 |
| 0.21 | 0.79 | 0.952540 | 0.948384 | 0.004156 |
| 0.22 | 0.78 | 0.953012 | 0.948349 | 0.004663 |

### Finding

The 80/20 split achieved the highest test R² among the evaluated configurations.

The recorded train/test R² gap was approximately 0.0047, indicating a relatively small difference between training and test performance for this particular split.

## 4. Parameter-Limits Experiment

A separate experiment investigated ExtraTrees parameter limits and model configuration.

The purpose was to examine how restricting or modifying model parameters could affect the model's behavior and predictive performance.

This experiment is retained as a separate part of the modeling workflow.

The available experiment records do not expose a complete, independently readable comparison table or all final parameter values.

Therefore, no unverified numerical improvement or parameter conclusion is reported.

## 5. Feature-Removal Experiment

Two vehicle specifications were investigated:

- `engine`
- `max_power`

Each feature was removed separately, and the resulting model was compared with the baseline containing all features.

### Results

| Feature Set | Best CV R² | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| All Features | 0.953823 | 91,413.58 | 173,197.26 | 0.950525 |
| Without `engine` | 0.934894 | 93,368.31 | 185,170.75 | 0.943448 |
| Without `max_power` | 0.931014 | 97,120.06 | 208,161.67 | 0.928533 |

Each feature-removal search used 4-fold cross-validation with 25 candidates, totalling 100 fits per search.

### Finding

Removing either feature reduced predictive performance.

Removing `max_power` caused the larger decline in test R² and a more noticeable increase in prediction errors.

Both features provided useful predictive information for used-car price estimation.

## 6. Embedded Feature-Selection Experiment

An embedded feature-selection approach was evaluated to investigate whether reducing the feature set could improve model performance.

### Results

| Metric | Before Selection | After Selection |
|---|---:|---:|
| Test MAE | 91,413.58 | 93,096.56 |
| Test RMSE | 173,197.26 | 177,916.33 |
| Test R² | **0.950525** | 0.947792 |

### Finding

Feature selection did not improve the recorded test performance.

All three evaluation metrics became worse after feature selection.

This suggests that the removed features contained useful predictive information.

## 7. Outlier and Small-Sample Experiment

A separate experiment investigated the effect of outliers and limited observations on ExtraTrees performance.

The purpose was to explore whether unusual observations and small groups of samples influenced model behavior.

The available experiment records do not provide a complete before-and-after comparison that supports a reliable numerical conclusion about the effect of outlier handling.

The experiment is retained as part of the research history rather than being presented as a proven performance improvement.

## 8. Overall Findings

1. The tuned ExtraTrees model achieved a test R² of approximately 0.9505.
2. The 80/20 train/test split achieved the highest test R² among the evaluated split configurations.
3. Both `engine` and `max_power` contributed useful predictive information.
4. Removing `max_power` caused the largest performance decline in the feature-removal experiments.
5. Embedded feature selection did not improve the recorded test metrics.
6. Parameter-limit and outlier investigations were conducted as separate experiments.

## 9. Final Conclusion

The experiments demonstrate that ExtraTrees can provide strong predictive performance for used-car price estimation on the CarDekho dataset.

The strongest recorded configuration achieved:

- **R²: 0.9505**
- **MAE: 91,413.58**
- **RMSE: 173,197.26**

The feature-removal and feature-selection experiments showed that reducing the feature set did not improve the recorded results.

The tuned ExtraTrees model with the full feature set and the recorded 80/20 split remains the strongest documented ExtraTrees configuration in this experiment series.

---

