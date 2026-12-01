# 🏡 House Price Prediction using Machine Learning

A Machine Learning project that predicts house prices based on different property features such as area, bedrooms, bathrooms, stories, location-related facilities, parking and furnishing status.

The project uses Linear Regression and SGD Regressor to understand how different house features influence property prices.

## 🤖 Algorithm Used

### Multiple Linear Regression

Linear Regression is a Supervised Machine Learning algorithm used to predict continuous numerical values.

This project uses **Multiple Linear Regression** because it considers multiple independent variables to predict one dependent variable.

- **Independent Variables (X):** Area, bedrooms, bathrooms, stories, parking and other features.
- **Dependent Variable (Y):** House Price.

### Mathematical Formula

\[
Y=b_0+b_1X_1+b_2X_2+......+b_nX_n
\]

## 📊 Dataset

The project uses `Housing.csv`.

**Dataset Features:**

- Area
- Bedrooms
- Bathrooms
- Main Road
- Guest Room
- Stories
- Basement
- Hot Water Heating
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status
- Price (Target Variable)

## ⚙️ Project Workflow

1. Imported required libraries: Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.
2. Loaded the housing dataset using Pandas.
3. Explored data using `head()`, `shape()`, `info()` and `describe()`.
4. Checked missing values and duplicate records.
5. Performed Exploratory Data Analysis (EDA).
6. Created visualizations using Histogram, Scatter Plot, Box Plot and Correlation Heatmap.
7. Separated independent features (X) and target variable (y).
8. Split the dataset into 80% training and 20% testing.
9. Identified numerical and categorical features.
10. Applied StandardScaler to numerical features.
11. Applied OneHotEncoder to categorical features.
12. Used ColumnTransformer to automate preprocessing.
13. Created a Machine Learning Pipeline.
14. Trained the Multiple Linear Regression model.
15. Predicted house prices using `predict()`.
16. Compared actual and predicted prices.
17. Evaluated the model using MAE, MSE, RMSE and R² Score.
18. Extracted regression coefficients and intercept.
19. Implemented SGD Regressor with TransformedTargetRegressor.
20. Predicted the price of a new house using custom input features.

## 📈 Models Used

**1. Linear Regression**
- Multiple Linear Regression.
- Uses the least squares approach to fit the regression model.

**2. SGD Regressor**
- Uses Stochastic Gradient Descent for model optimization.
- Uses squared error loss.
- Applies StandardScaler to the target variable.

## 📉 Model Evaluation

The models are evaluated using:

| Metric | Purpose |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Model Performance |

## 🔧 Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 🚀 How to Run

**1. Clone the repository**

```bash
https://github.com/talesh06/HousePricePrediction/blob/main/Housing.csv
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

**3. Keep the dataset**

Place `Housing.csv` in the project folder.

**4. Run the project**

```bash
python housepriceprediction.py
```

## 🎯 Project Goal

To build a Machine Learning model that predicts house prices using multiple numerical and categorical features while understanding data preprocessing, feature engineering and regression techniques.

## 📚 Learning Outcomes

- Multiple Linear Regression.
- Exploratory Data Analysis (EDA).
- Numerical and Categorical Data Handling.
- StandardScaler and OneHotEncoder.
- ColumnTransformer and Pipeline.
- Linear Regression vs SGD Regressor.
- Model Evaluation Metrics.
- Regression Coefficients and Intercept.
- Predicting prices for new data.
