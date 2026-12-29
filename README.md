# Used Car Price Prediction Using Random Forest Regressor
**Author:** Sohely Das | The Manhattan Project — Data Science Masterclass | Project 3

## Problem statement
Estimate historical used-car listing prices from vehicle specifications, usage, brand and seller attributes.

## Approach
Inspect and clean data; parse numeric units; explore price associations; fit train-only imputation, scaling and one-hot encoding; train a baseline Random Forest; tune tree parameters with three-fold randomized search; select by CV RMSE; compare held-out metrics and residuals; inspect feature importance and perform raw-car sample inference.

The supplied pre-fitted pickle files are not required. A new end-to-end pipeline is fitted from the original dataset to preserve reproducibility and prevent leakage.

## Model performance
| Model | MAE (INR) | RMSE (INR) | R² |
|---|---:|---:|---:|
| Baseline Random Forest | 100,593.75 | 274,056.83 | 0.8765 |
| Tuned Random Forest | 101,245.60 | 311,421.97 | 0.8405 |
| Training median baseline | 394,827.48 | 811,751.35 | -0.0837 |

## Key findings
- Original records: 15,411; cleaned records: 15,244; training/test: 12,195/3,049.
- Selected Random Forest configuration by training CV: Baseline Random Forest.
- Baseline CV RMSE: INR 308,876.07; tuned CV RMSE: INR 325,125.28.
- Selected model test MAE: INR 100,593.75; RMSE: INR 274,056.83; R²: 0.8765.
- Lowest observed holdout RMSE: Baseline Random Forest (INR 274,056.83); retrospective comparison only.
- Leading original predictors: max_power, vehicle_age, mileage, km_driven, engine.
- Illustrative Swift estimate: INR 369,593.33.


## Recommendations and limitations
Use estimates as analytical benchmarks, compare with current verified transactions, consider vehicle condition and service history, and avoid interpreting feature importance as causation. A compact parameter search cannot guarantee optimality.

## Reproduce
Open Used_Car_Price_Random_Forest_Regressor.ipynb in Google Colab, upload cardekho_imputated.csv and run all cells. The notebook generates this README, results and figures.

## Author
Sohely Das, B.Tech CSE, Government College of Engineering and Ceramic Technology, Kolkata.
GitHub: https://github.com/SohelyDas
