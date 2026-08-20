# 🚜 Bulldozer Price Prediction

## 📌 Project Overview

This project is a machine learning solution for the **Blue Book for Bulldozers** Kaggle competition.

The goal is to predict the auction sale price of bulldozers based on historical auction data and machine characteristics.

The project covers the complete machine learning workflow, including:

* Exploratory Data Analysis (EDA)
* Data cleaning and preprocessing
* Feature engineering
* Handling missing values
* Time-based validation
* Model training
* Model evaluation
* Prediction generation

## 🎯 Objective

Given information about a bulldozer, predict its future sale price.

The target variable is:

`SalePrice`

The project focuses on building a model that can accurately estimate bulldozer auction prices while handling the large number of missing values and categorical/time-related features present in the dataset.

## 📊 Dataset

The dataset comes from the Kaggle **Blue Book for Bulldozers** competition.

The data contains historical auction records with information such as:

* Machine type
* Year manufactured
* Model
* Usage hours
* Product size
* Auction date
* Machine age
* Various equipment specifications

The dataset is split into training and validation/test data based on time. This is important because the goal is to predict future auction prices from historical bulldozer prices.

## 🔍 Exploratory Data Analysis

The analysis investigates:

* Distribution of bulldozer sale prices
* Missing values
* Numerical and categorical features
* Relationship between machine age and sale price
* Relationship between usage hours and sale price
* Trends in sale prices over time
* Important features for prediction

## 🛠️ Data Preprocessing

Several preprocessing steps were performed, including:

1. Converting date-related columns into useful features.
2. Handling missing values.
3. Converting categorical variables into numerical representations.
4. Creating additional features where appropriate.
5. Removing unnecessary or redundant columns.
6. Preparing the data for machine learning models.

## 🤖 Model

The project uses a tree-based machine learning approach suitable for tabular data.

The model was trained using historical bulldozer auction data and evaluated using a **time-based validation strategy** to better simulate the competition's real-world prediction scenario.

## 📏 Evaluation Metrics

The main competition metric is **Root Mean Squared Logarithmic Error (RMSLE)**:

```text
RMSLE = sqrt(1/n * Σ(log(prediction + 1) - log(actual + 1))²)
```

RMSLE is particularly useful for this problem because it focuses on relative differences between predicted and actual prices and reduces the impact of extremely expensive bulldozers.

Additional evaluation metrics used in this project include:

* Mean Absolute Error (MAE)
* R² Score
* RMSLE

## 📈 Results

The model was evaluated on both the training and validation datasets.

| Metric |   Training |   Validation |
| ------ | ---------: | -----------: |
| MAE    | **0.0266** | **5,935.74** |
| RMSLE  | **0.1632** |   **0.2439** |
| R²     | **0.9459** |   **0.8811** |

### 🏆 Validation Performance

The model achieved:

* **Validation RMSLE:** `0.243866`
* **Validation R²:** `0.881052`
* **Validation MAE:** `5,935.74`

The validation RMSLE of **0.2439** indicates that the model is able to make reasonably accurate predictions while focusing on relative differences between predicted and actual bulldozer prices.

The validation R² of **0.8811** means that the model explains approximately **88.1% of the variance** in the validation target values.

### Training vs. Validation

The training performance was:

* **MAE:** 0.0266
* **RMSLE:** 0.1632
* **R²:** 0.9459

The validation performance was:

* **MAE:** 5,935.74
* **RMSLE:** 0.2439
* **R²:** 0.8811

The difference between training and validation performance is expected because the validation data represents previously unseen auction records. The validation metrics therefore provide a better indication of how the model is likely to perform on future bulldozer prices.

> **Note:** The MAE values should be interpreted according to the target scale used when calculating them. The large difference between training and validation MAE suggests that the MAE values may have been calculated on differently transformed target values. RMSLE and R² provide a more directly useful comparison of model performance in this case.

## 💡 Key Takeaways

Some of the main lessons from this project were:

* Time-based validation is important for datasets involving historical events.
* Missing values require careful treatment rather than simply removing rows.
* Date features can contain valuable predictive information.
* Tree-based models are powerful for structured/tabular datasets.
* Feature engineering can significantly improve model performance.
* RMSLE changes how model errors should be interpreted compared with RMSE or MAE.
* Validation performance is more representative of real-world model generalization than training performance.

## 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* Kaggle

## 📚 What I Learned

This project helped me practice building an end-to-end machine learning solution for a real-world tabular dataset.

In particular, I gained experience with:

* Working with large datasets
* Exploratory data analysis
* Feature engineering
* Missing-value handling
* Time-series-aware validation
* Tree-based machine learning
* Model evaluation
* Kaggle competitions

## 🔗 Competition

[Blue Book for Bulldozers — Kaggle](https://www.kaggle.com/c/bluebook-for-bulldozers)

## 👤 Author

Marven
