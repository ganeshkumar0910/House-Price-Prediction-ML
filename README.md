# 🏠 House Price Prediction using Machine Learning

An end-to-end Machine Learning project that predicts house prices based on various property features such as area, number of bedrooms, bathrooms, floors, construction year, location, condition, and garage availability.

This project demonstrates a complete supervised learning workflow including data preprocessing, feature engineering, model training, evaluation, and visualization using Python and Scikit-learn.

---

## 📌 Project Overview

House price estimation is one of the most common regression problems in Machine Learning.

This project builds a predictive model using **Linear Regression** to estimate housing prices from structured real-estate data.

The workflow includes:

- Data Loading
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Encoding Categorical Features
- Feature Scaling
- Train-Test Split
- Model Training
- Performance Evaluation
- Prediction

---

## 📂 Dataset

The dataset contains property-related information including:

| Feature | Description |
|----------|-------------|
| Area | Property area |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Floors | Number of floors |
| YearBuilt | Construction year |
| Location | Property location |
| Condition | Property condition |
| Garage | Garage availability |
| Price | Target variable |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📊 Machine Learning Pipeline

```
Dataset
    │
    ▼
Data Preprocessing
    │
    ▼
Categorical Encoding
    │
    ▼
Feature Scaling
    │
    ▼
Train-Test Split
    │
    ▼
Linear Regression Model
    │
    ▼
Prediction
    │
    ▼
Model Evaluation
```

---

## 🚀 Model Used

- Linear Regression

The model is trained using Scikit-learn's implementation of Linear Regression after preprocessing and scaling the dataset.

---

## 📈 Evaluation Metrics

The project evaluates model performance using:

- Mean Squared Error (MSE)
- R² Score

These metrics help assess prediction accuracy and model performance.

---

## 📁 Project Structure

```
House-Price-Prediction-ML/
│
├── House_price_prediction.ipynb
├── House Price Prediction.csv
├── README.md
└── requirements.txt
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/House-Price-Prediction-ML.git
```

Move into the project

```bash
cd House-Price-Prediction-ML
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 💡 Future Improvements

- Implement Random Forest Regressor
- XGBoost Regressor
- Gradient Boosting
- Hyperparameter Tuning
- Feature Importance Analysis
- Model Deployment using Streamlit
- REST API using Flask/FastAPI

---

## 🎯 Learning Outcomes

- Regression Modeling
- Data Preprocessing
- Feature Scaling
- Categorical Encoding
- Model Evaluation
- Machine Learning Pipeline Design

---

## 👨‍💻 Author

**Ganesh kumar Reddy Thugu**

Artificial Intelligence Undergraduate passionate about Machine Learning, Deep Learning, Computer Vision, and Generative AI.

If you found this project useful, consider giving it a ⭐ on GitHub!