**California Housing Price Prediction**

**Project Overview**

This project explores the use of machine learning regression techniques to predict median house values in California using demographic, housing and geographical features.

The objective was to develop and evaluate regression models, identify the features that contribute most to predictive performance, and determine which model provides the best results on unseen data.

**Research Question**

How accurately can machine learning regression models predict median house values in California using household, demographic and geographical characteristics?

**Dataset**

The dataset contains aggregated housing and demographic information at the census block-group level.

The target variable is MedHouseVal, representing the median house value.

The predictor variables include:

- MedInc – Median household income
- HouseAge – Median house age
- AveRooms – Average number of rooms per household
- AveBedrms – Average number of bedrooms per household
- Population – Total population
- AveOccup – Average household occupancy
- Latitude – Geographical latitude
- Longitude – Geographical longitude
  
**Methodology**

The project followed a structured machine learning workflow:

1. **Data inspection and cleaning:** Examined the dataset structure, identified missing values and assessed data quality.
2. **Preprocessing:** Applied imputation to missing values and prepared the predictor variables for modelling.
3. **Exploratory data analysis:** Investigated distributions, relationships and patterns within the data.
4. **Correlation analysis:** Examined relationships between numerical features and the target variable. Both Latitude and Longitude were retained because they represent distinct geographical dimensions and provide useful predictive information, despite their correlation.
5. **Model development:** Trained and evaluated multiple regression algorithms.
6. **Hyperparameter tuning:** Used GridSearchCV to optimise model parameters.
7. **Model evaluation:** Compared model performance using cross-validation and held-out test data.
8. **Model interpretation:** Examined feature importance and residuals to better understand model behaviour.
   
**Machine Learning Models**

The following regression algorithms were evaluated:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- HistGradientBoosting Regressor
  
HistGradientBoosting achieved the strongest overall performance and was selected as the final model.

**Final Model Performance**

The tuned HistGradientBoosting model achieved the following results on the test set:

|Evaluation Metric  |     Result |
|---|---:|
|R² Score |                 0.6709|
|MAE  |                  0.3319 |
|MSE  |                       0.5322|
|RMSE |                     0.7295|
|Cross-validation R²    |   0.7250 |

The test-set R² indicates that the model explains approximately 67.09% of the variation in median house values.

**Key Findings**

- Geographical location, represented by Latitude and Longitude, was highly influential in predicting median house values.
- Median household income was another important predictor.
- Average household occupancy also contributed to model performance.
- HistGradientBoosting outperformed the other evaluated models.
- Residual analysis highlighted that the model struggled to predict some of the highest-value observations, indicating limitations in capturing extreme housing values.
  
**Limitations**

- The dataset represents aggregated census block-group observations rather than individual properties.
- The model’s predictive performance is limited by the features available in the dataset.
- The model was less accurate when predicting certain extreme high-value observations.
- Correlation between geographical variables may influence the interpretation of individual feature importance.

**Technologies and Libraries**

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

**Project Files**

- [california_housing_price_prediction.ipynb](california_housing_price_prediction.ipynb) – Contains the complete data analysis, preprocessing, model development, evaluation and interpretation workflow.

**Conclusion**

This project demonstrates the application of supervised machine learning techniques to a regression problem involving housing data. HistGradientBoosting provided the strongest predictive performance among the evaluated models, with geographical location and median household income emerging as particularly influential predictors.

The project strengthened my practical experience in data preprocessing, exploratory data analysis, regression modelling, hyperparameter optimisation and model evaluation.


