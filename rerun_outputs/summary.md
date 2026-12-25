# Re-run results

Data: GlobalFindexDatabase2025.csv, raw 8564 rows x 437 columns

## Data documentation
- Rows per survey year (raw): {2011: 1516, 2014: 1686, 2017: 1734, 2021: 1483, 2022: 176, 2024: 1969}
- Aggregate rows without a region (dropped): 684
- Analysis sample (complete cases, no imputation): 878 rows, 77 economies
- Rows per year in analysis sample: {2024: 878}
- Rows removed: invalid shares 0, duplicates 0
- Correlation of equal-weight FII with first principal component: 0.996 (PC1 explains 62.3% of variance)
- dig_acc median used by the original imputation: 0.452996
- fiaccount_t_d equals account_t_d in 58.0% of rows
- z-score outliers (|z|>3): original imputed data 579, analysis sample 0
- Rows of the original index with at least one median-imputed component: 88.4%

Rows with observed index components, by year (aggregates excluded):

| Year | rows (no aggregates) | 4 components observed | 3 components (no dig_acc) |
|---|---|---|---|
| 2011 | 1384 | 0 | 0 |
| 2014 | 1554 | 0 | 224 |
| 2017 | 1602 | 0 | 458 |
| 2021 | 1351 | 0 | 536 |
| 2022 | 176 | 0 | 104 |
| 2024 | 1813 | 878 | 878 |

Missing values in the raw file (% of rows):

| Variable | % missing |
|---|---|
| year | 0.0 |
| pop_adult | 7.99 |
| regionwb24_hi | 7.99 |
| incomegroupwb24 | 7.99 |
| group | 0.0 |
| group2 | 0.0 |
| account_t_d | 1.05 |
| mobileaccount_t_d | 70.64 |
| borrow_any_t_d | 25.13 |
| dig_acc | 83.94 |
| fiaccount_t_d | 2.13 |

## Table 4 - model performance

| Set | Model | Inputs | Validation | MAE | RMSE | R2 (95% CI) |
|---|---|---|---|---|---|---|
| A | Random Forest | Index components + codes (leakage) | Random 80/20, seed 42 | 0.0031 | 0.0064 | 0.9959 |
| A | SVR | Index components + codes (leakage) | Random 80/20, seed 42 | 0.0379 | 0.0439 | 0.8060 |
| A | Linear regression | Index components + codes (leakage) | Random 80/20, seed 42 | 0.0000 | 0.0000 | 1.0000 |
| C | Mean baseline | Leakage-free | Grouped 5-fold CV | 0.1244 | 0.1515 | -0.0468 (-0.1127 to -0.0255) |
| C | Linear regression | Leakage-free | Grouped 5-fold CV | 0.1082 | 0.1390 | 0.1180 (-0.1579 to 0.3285) |
| B | Random Forest | Leakage-free | Grouped 5-fold CV | 0.1084 | 0.1359 | 0.1574 (0.0119 to 0.2645) |
| B | SVR | Leakage-free | Grouped 5-fold CV | 0.1127 | 0.1434 | 0.0613 (-0.2006 to 0.2532) |
| B | Random Forest | Leakage-free | Temporal check not possible: complete-case sample contains only [2024] | - | - | - |

Robustness, RF without z-score outliers (n=878): R2 0.1448, RMSE 0.1369

Fold mean +/- SD of R2: Mean baseline -0.156 +/- 0.216; Linear regression 0.006 +/- 0.184; Random Forest 0.068 +/- 0.173; SVR -0.058 +/- 0.213

Selected hyperparameters per outer fold:

- Random Forest: [{'max_depth': None, 'max_features': 'sqrt', 'min_samples_leaf': 5}, {'max_depth': None, 'max_features': 'sqrt', 'min_samples_leaf': 10}, {'max_depth': 10, 'max_features': 'sqrt', 'min_samples_leaf': 10}, {'max_depth': None, 'max_features': 'sqrt', 'min_samples_leaf': 5}, {'max_depth': 10, 'max_features': 'sqrt', 'min_samples_leaf': 10}]
- SVR: [{'C': 1, 'epsilon': 0.05, 'gamma': 0.01}, {'C': 1, 'epsilon': 0.05, 'gamma': 0.01}, {'C': 0.1, 'epsilon': 0.05, 'gamma': 0.01}, {'C': 1, 'epsilon': 0.01, 'gamma': 0.01}, {'C': 0.1, 'epsilon': 0.01, 'gamma': 0.01}]

## Permutation importance (RF, held-out folds, increase in RMSE)

| Feature | Mean | SD |
|---|---|---|
| group2 | 0.01308 | 0.00280 |
| regionwb24_hi | 0.01188 | 0.00546 |
| incomegroupwb24 | 0.00212 | 0.00331 |
| group | 0.00174 | 0.00056 |
| log_pop_adult | 0.00116 | 0.00527 |
| year | -0.00000 | 0.00000 |

## Table 5 - cluster validation

| k | Silhouette | Davies-Bouldin | Bootstrap ARI |
|---|---|---|---|
| 2 | 0.356 | 1.086 | 0.929 +/- 0.045 |
| 3 | 0.326 | 1.085 | 0.812 +/- 0.194 |
| 4 | 0.296 | 1.142 | 0.680 +/- 0.231 |
| 5 | 0.317 | 1.015 | 0.888 +/- 0.051 |
| 6 | 0.308 | 1.044 | 0.871 +/- 0.075 |
| 7 | 0.285 | 1.064 |  |
| 8 | 0.295 | 1.059 |  |
| 9 | 0.297 | 1.032 |  |
| 10 | 0.289 | 1.064 |  |

Best k by silhouette: 2. Original k=4 on imputed data: silhouette 0.361, sizes {0: 3637, 1: 677, 2: 3803, 3: 447}

## Cluster profiles, k = 2

| cluster | account_t_d | mobileaccount_t_d | borrow_any_t_d | dig_acc | n_rows | n_economies |
|---|---|---|---|---|---|---|
| 0 | 0.750 | 0.506 | 0.654 | 0.668 | 415.000 | 51.000 |
| 1 | 0.474 | 0.216 | 0.600 | 0.318 | 463.000 | 67.000 |

- Top regionwb24_hi by cluster: {0: {'Sub-Saharan Africa (excluding high income)': 0.583, 'Latin America & Caribbean (excluding high income)': 0.135, 'East Asia & Pacific (excluding high income)': 0.12}, 1: {'Sub-Saharan Africa (excluding high income)': 0.374, 'Latin America & Caribbean (excluding high income)': 0.222, 'East Asia & Pacific (excluding high income)': 0.117}}
- Top incomegroupwb24 by cluster: {0: {'Lower middle income': 0.41, 'Upper middle income': 0.373, 'Low income': 0.176}, 1: {'Lower middle income': 0.456, 'Upper middle income': 0.285, 'Low income': 0.24}}
- Top group by cluster: {0: {'urbanicity': 0.171, 'gender': 0.159, 'age_cat': 0.149}, 1: {'laborforce': 0.16, 'education': 0.158, 'age_cat': 0.156}}

## Cluster profiles, k = 4

| cluster | account_t_d | mobileaccount_t_d | borrow_any_t_d | dig_acc | n_rows | n_economies |
|---|---|---|---|---|---|---|
| 0 | 0.753 | 0.349 | 0.551 | 0.608 | 239.000 | 39.000 |
| 1 | 0.413 | 0.266 | 0.713 | 0.310 | 250.000 | 33.000 |
| 2 | 0.500 | 0.160 | 0.483 | 0.300 | 178.000 | 42.000 |
| 3 | 0.750 | 0.625 | 0.727 | 0.704 | 211.000 | 34.000 |

- Top regionwb24_hi by cluster: {0: {'Latin America & Caribbean (excluding high income)': 0.259, 'Sub-Saharan Africa (excluding high income)': 0.238, 'East Asia & Pacific (excluding high income)': 0.167}, 1: {'Sub-Saharan Africa (excluding high income)': 0.644, 'South Asia (excluding high income)': 0.152, 'Middle East & North Africa (excluding high income)': 0.108}, 2: {'Latin America & Caribbean (excluding high income)': 0.449, 'East Asia & Pacific (excluding high income)': 0.157, 'Sub-Saharan Africa (excluding high income)': 0.135}, 3: {'Sub-Saharan Africa (excluding high income)': 0.82, 'Latin America & Caribbean (excluding high income)': 0.071, 'East Asia & Pacific (excluding high income)': 0.066}}
- Top incomegroupwb24 by cluster: {0: {'Upper middle income': 0.611, 'Lower middle income': 0.289, 'High income': 0.092}, 1: {'Low income': 0.448, 'Lower middle income': 0.444, 'Upper middle income': 0.108}, 2: {'Lower middle income': 0.534, 'Upper middle income': 0.382, 'Low income': 0.062}, 3: {'Lower middle income': 0.502, 'Low income': 0.28, 'Upper middle income': 0.218}}
- Top group by cluster: {0: {'gender': 0.176, 'age_cat': 0.172, 'urbanicity': 0.172}, 1: {'income': 0.16, 'laborforce': 0.16, 'urbanicity': 0.16}, 2: {'laborforce': 0.191, 'education': 0.169, 'income': 0.146}, 3: {'education': 0.171, 'laborforce': 0.161, 'gender': 0.152}}

## Label-encoder codes used in the original notebook
- Region: {0: 'East Asia & Pacific (excluding high income)', 1: 'Europe & Central Asia (excluding high income)', 2: 'High income', 3: 'Latin America & Caribbean (excluding high income)', 4: 'Middle East & North Africa (excluding high income)', 5: 'South Asia (excluding high income)', 6: 'Sub-Saharan Africa (excluding high income)', 7: 'Unknown Region'}
- Income: {0: 'High income', 1: 'Low income', 2: 'Lower middle income', 3: 'Unknown Income Group', 4: 'Upper middle income'}