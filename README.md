[README.md](https://github.com/user-attachments/files/36511514/README.md)
# Agricultural Commodity Price Prediction and Market Volatility Analysis in Bangladesh

An applied machine learning project for **EEE436(1): Introduction to Machine Learning**, Department of Electrical and Electronic Engineering, East West University.

## Project overview

Agricultural price fluctuations create uncertainty for farmers, traders and consumers in Bangladesh. This project investigates daily wholesale and retail price behaviour and evaluates whether machine learning can improve one-day-ahead retail price forecasts over a simple persistence benchmark.

The project combines data validation, exploratory data analysis, volatility analysis, feature engineering, time-series modelling and an interactive prediction demonstration. It is intended as an academic decision-support prototype, not a production market advisory system.

## Research objectives

- Examine price trends, distributions and wholesale–retail margins.
- Investigate volatility, price stickiness and wholesale-to-retail price transmission.
- Compare machine learning forecasts with simple benchmarks.
- Identify model drivers, forecast errors and limitations.

## Dataset

The supplied workbook contains daily agricultural commodity prices in BDT/kg. The notebook reads the original commodity worksheets and performs its own cleaning and feature engineering rather than relying on the workbook's precomputed model results.

| Attribute | Description |
| --- | --- |
| Commodities | Chickpea, Cucumber, Garlic, Green Chilli, Sweet Pumpkin |
| Study period | 9 August 2024 – 4 June 2025 |
| Modelling observations | 1,500 (300 per commodity) |
| Training period | 9 August 2024 – 5 April 2025 (1,200 observations) |
| Test period | 6 April – 4 June 2025 (300 observations) |
| Frequency | Daily |
| Forecast horizon | One day ahead |
| Engineered features | 31 |
| Target | Average retail price (BDT/kg) |

Average retail price is calculated as `(retail minimum + retail maximum) / 2`. The regression models learn relative daily price changes, which are converted back into price forecasts using the previous day's observed retail price.

### Original dataset and attribution

- **Dataset:** [AgriPriceBD: A Daily Market Price Dataset of Agricultural Commodities of Bangladesh](https://data.mendeley.com/datasets/bkmxnrn3hn/1)
- **Repository:** Mendeley Data, Version 1
- **Publication date:** 27 March 2026
- **DOI:** [10.17632/bkmxnrn3hn.1](https://doi.org/10.17632/bkmxnrn3hn.1)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Source page verified:** 17 December 2026 (original download date not recorded here).

The source dataset was digitised from daily government market-monitoring reports and covers five commodities over a five-year period. This project uses a selected period of the original data. The supplied Excel workbook is a processed derivative, and the notebook performs additional cleaning and feature engineering.

**Dataset citation:** Ahmed, T., Farzana, M., Hasan, Md. M., Eyasir, A., Khan, Md. E., Shawon, M. I., Mondol, F., Hasan, M., Muhammad, T., & Ibrahim, M. (2026). *AgriPriceBD: A Daily Market Price Dataset of Agricultural Commodities of Bangladesh* (Version 1). Mendeley Data. https://doi.org/10.17632/bkmxnrn3hn.1

The dataset and its adaptations must retain appropriate attribution, a license link and an indication of modifications. Any repository code license does not replace the dataset's CC BY 4.0 terms.

## Methodology

1. Load and validate the five original commodity worksheets; document corrections and data-quality issues.
2. Analyze price trends, distributions, margins, volatility and price-change frequency.
3. Construct lagged price features, moving-average deviations, volatility measures, wholesale information, commodity indicators, weekdays and crop seasons.
4. Split observations chronologically into 80% training and 20% testing.
5. Train and compare persistence, Linear Regression, Random Forest, XGBoost and Support Vector Regression (SVR).
6. Tune Random Forest, XGBoost and SVR using grid search on the training period only, with five expanding-window validation folds of 30 days each. All commodities for a given date stay together; no random shuffling is used. Grid search scores relative price-change MAE, while the main forecast evaluation reports price MAE.
7. Evaluate predictions using MAE, RMSE, MAPE, R² and skill relative to persistence. Examine commodity-specific errors, flat versus movement days and grouped permutation importance.
8. Demonstrate historical test-date predictions and generate a next-day forecast after refitting on all 300 study days.

## Results

The following values are the saved results of the supplied notebook. MAE and RMSE are in BDT/kg; R² is averaged across commodities rather than pooled across different price levels.

| Model | CV MAE | Test MAE | Test RMSE | Test MAPE (%) | Mean commodity R² |
| --- | ---: | ---: | ---: | ---: | ---: |
| Persistence (yesterday's price) | **1.946** | **1.038** | 3.205 | **1.698** | 0.541 |
| Linear Regression | 4.765 | 2.390 | 4.123 | 3.908 | 0.224 |
| Random Forest | 2.072 | 1.056 | 3.215 | 1.734 | 0.541 |
| XGBoost | 2.082 | 1.060 | 3.216 | 1.735 | 0.541 |
| SVR | 1.982 | 1.059 | **3.204** | 1.722 | **0.542** |

### Key findings

- Persistence achieves the lowest overall validation and test MAE. The advanced models do not meaningfully improve upon it.
- Green Chilli has the highest observed daily price-change volatility (29.3% standard deviation).
- Of the 300 test observations, 247 have unchanged prices and 53 have price movements. Sudden movements are the main forecasting challenge.
- SVR has the lowest validation MAE among the advanced models; Random Forest has the lowest test MAE among them and is used in the notebook's subsequent interpretation.
- The results suggest that additional information about supply, weather, imports and other market drivers may be needed to improve forecasts.

## Getting started

### 1. Download the project

Clone or download this repository using GitHub's **Code → Download ZIP** option. Keep the notebook and workbook in the same project directory (or place the workbook in a subdirectory). If the workbook is not distributed here, obtain it from the authorized source and retain its filename.

### 2. Install dependencies

Use a Python 3 environment with Jupyter. From a terminal in the project directory, run:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn xgboost joblib openpyxl ipywidgets notebook
```

### 3. Run the notebook

```bash
jupyter notebook
```

Open `Agri_Price_Prediction_Bangladesh_1.ipynb`, restart the kernel and run all cells in order. The notebook searches recursively for an Excel workbook matching `*Agricultural_Commodities*.xlsx`.

For Kaggle, attach the workbook using **Add Input** and run the notebook. Outputs are saved under `/kaggle/working` on Kaggle or `outputs/` locally. A fixed random seed of 42 is used where applicable.

## Interactive prediction demonstration

After running Section 11, select a commodity and a test date (6 April–4 June 2025) using the interactive controls, then click **Predict & compare**. The checker displays historical input information and compares each model's forecast with the actual price.

Alternatively, run these examples in a notebook cell:

```python
_ = check_price("Chickpea", "13-04-2025")
_ = check_price("Garlic", "16-04-2025")
```

| Example | Actual price | Persistence | Linear Regression | Random Forest | XGBoost | SVR |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Chickpea, 13 Apr 2025 | 107.50 | 107.50 | 108.00 | 107.50 | 107.48 | 107.44 |
| Garlic, 16 Apr 2025 | 115.00 | 105.00 | 110.28 | 105.01 | 105.01 | 105.05 |

The first example illustrates a stable-price day; the second illustrates a sudden price increase that the models underestimate. Section 12 also generates forecasts for 5 June 2025, for which actual prices are not available in the study dataset.

## Project files and generated outputs

```text
Agri-Price-Prediction-Bangladesh/
├── README.md
├── Agri_Price_Prediction_Bangladesh_1.ipynb
├── Bangladesh_Agricultural_Commodities_ML_Processed.xlsx
└── outputs/                         # Generated locally when the notebook runs
    ├── figures/                     # Nine analytical figures
    ├── results_tables.xlsx
    ├── model_dataset_features.csv
    ├── test_predictions.csv
    └── trained_models.joblib
```

## Limitations and responsible use

- Approximately ten months of data from a single source and market limit geographical and seasonal generalization.
- The test period is relatively calm; results may differ during turbulent market conditions.
- Possible weekend reporting artefacts and an uncertain wholesale price entry (`60,2`, interpreted as 60.2) should be considered when interpreting results.
- External drivers such as rainfall, harvests, fuel prices and import policy are not included.
- Full-period exploratory analysis and test-based selection of the interpreted ML candidate limit the independence of the evaluation. An explicit untuned-versus-tuned comparison is not included.
- Forecasts should be reviewed alongside current market information and expert judgment. Monitor errors against persistence on new data before considering operational use.

## Future work

Extend the historical and geographical coverage, incorporate external market drivers, investigate price-movement classification, evaluate longer forecast horizons and use additional chronological holdouts.

## Team and acknowledgements

### Team members

| Name | Student ID |
| --- | --- |
| Raiyan Rongon Arnob | 2023-3-80-040 |
| Md. Atik Shareya Shihab | 2023-3-80-007 |
| Md. Shiam Razin Khan | 2023-3-80-090 |

### Course instructor

**Dr. Fakir Mashuque Alamgir**  
Associate Professor  
Department of Electrical and Electronic Engineering  
East West University

**Course:** EEE436(1) — Introduction to Machine Learning

Acknowledgement is due to the original dataset provider and the developers of the Python libraries used in this project. The original dataset is cited in the Dataset section. Any additional external technical or code sources used by the team should also be acknowledged.

## License

Refer to the repository's LICENSE file, if provided, for the terms covering original project code. Third-party data and materials remain subject to their respective terms.
