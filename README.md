```markdown
# Credit Risk Prediction 🏦

Predict whether a loan applicant will default using machine learning classification models.

## 📊 Project Overview

This project builds and compares two classification models (Logistic Regression and Decision Tree) to predict loan approval status based on applicant financial and personal data.

**Skills Covered:**
- Data cleaning and handling missing values
- Exploratory Data Analysis (EDA) with visualizations
- Binary classification using machine learning
- Model evaluation using confusion matrices and accuracy metrics

## 📁 Dataset

- **Source:** Kaggle Loan Prediction Dataset
- **Training samples:** 614 records
- **Features:** 12 (Gender, Marital Status, Income, Loan Amount, Credit History, etc.)
- **Target:** Loan_Status (Approved/Rejected)

## 🔧 Installation

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## 📖 How to Run

1. Open `Credit_Risk_Prediction.ipynb` in Jupyter Notebook or VS Code
2. Ensure `archive.zip` is in the same folder
3. Click **Run All** — the notebook automatically unzips and loads the data

## 📈 Results

| Model | Accuracy | 
|-------|----------|
| Logistic Regression | 86.18% |
| Decision Tree | 82.11% | 

**Best Model:** Logistic Regression (86.18% accuracy)

## 📊 Key Findings

- Strong recall on approved loans (96%) — captures most valid applicants
- Moderate precision on rejections (67%) — some false rejections
- Credit history is the strongest predictor
- Income and loan amount show positive correlation with approval

## 📁 Project Structure

```
credit-risk-prediction/
├── Credit_Risk_Prediction.ipynb # Main notebook
├── archive.zip # Raw dataset (train.csv + test.csv)
└── README.md # This file
```

## 🛠️ Technologies Used

- Python 3.x
- pandas — data manipulation
- scikit-learn — machine learning models
- matplotlib & seaborn — data visualization

## 👤 Author

**Muhammad Azan** 



Open source — feel free to use and modify
```
