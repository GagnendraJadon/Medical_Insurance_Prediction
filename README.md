# 🏥 Medical Insurance Cost Prediction

A machine learning regression project that predicts medical insurance charges from customer demographic and health-related attributes.

## 📌 Project Overview

This project demonstrates an end-to-end machine learning workflow for predicting medical insurance costs.

The notebook covers:

- Loading and inspecting the dataset
- Exploratory Data Analysis (EDA)
- Checking dataset structure and missing values
- Statistical analysis of the features
- Visualization of important variables
- Encoding categorical features
- Separating features and target values
- Splitting the data into training and testing sets
- Training a Linear Regression model
- Generating predictions
- Evaluating the model using R² Score
- Predicting insurance charges for a new customer

## 📊 Dataset

The project uses a medical insurance dataset containing information about individuals and their insurance charges.

### Features

| Feature | Description |
|---|---|
| `age` | Age of the individual |
| `sex` | Gender of the individual |
| `bmi` | Body Mass Index |
| `children` | Number of children/dependents |
| `smoker` | Smoking status |
| `region` | Residential region |
| `charges` | Medical insurance cost / target variable |

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 🤖 Machine Learning Model

The notebook uses **Linear Regression** to predict medical insurance charges.

### Workflow

```text
Medical Insurance Dataset
          ↓
     Data Loading
          ↓
    Data Exploration
          ↓
          EDA
          ↓
Categorical Encoding
          ↓
 Feature / Target Split
          ↓
    Train/Test Split
          ↓
   Linear Regression
          ↓
      Prediction
          ↓
    Model Evaluation
          ↓
 New Customer Prediction
```

## 📈 Model Evaluation

The model is evaluated using the **R² (R-squared) Score**.

R² measures how well the regression model explains the variation in the target insurance charges.

The exact score produced by the notebook is available in the notebook output.

## 🔍 Exploratory Data Analysis

The notebook explores relationships between insurance charges and important variables such as:

- Age
- BMI
- Smoking status
- Gender
- Number of children
- Region

Visualizations are created using Matplotlib and Seaborn to understand the dataset before model training.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/GagnendraJadon/Medical_Insurance_Prediction.git
cd Medical_Insurance_Prediction
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 3. Run the notebook

Open the `.ipynb` notebook using Jupyter Notebook, JupyterLab, or Google Colab and execute the cells sequentially.

## 📁 Repository Structure

```text
Medical_Insurance_Prediction/
│
├── Medical_Insurance_Cost_Prediction.ipynb
└── README.md
```

## 🔮 Future Improvements

The current project provides a solid introduction to regression-based prediction. Future improvements could include:

- Comparing Linear Regression with Random Forest and XGBoost
- Hyperparameter tuning
- Cross-validation
- More advanced feature engineering
- Using a Scikit-learn Pipeline for preprocessing and modeling
- Evaluating with MAE and RMSE in addition to R²
- Building a Streamlit prediction interface
- Deploying the model as an API using FastAPI

## 👨‍💻 Author

**Gagnendra Pratap Singh**

B.Tech | Machine Learning | Full Stack Development | C++ DSA

---

⭐ If you find this project useful, consider giving the repository a star.
