# MediBuddy Insurance Analysis

## Project Overview

This project focuses on analyzing MediBuddy insurance data using Exploratory Data Analysis (EDA) and Machine Learning.

The main objective is to understand how different factors such as age, gender, BMI, smoking status, number of children, and geographical region relate to insurance charges.

The project also develops machine learning regression models to predict insurance charges in INR.

## Project Objectives

- Analyze insurance data and identify important patterns.
- Study the relationship between demographic factors and insurance charges.
- Understand the impact of BMI and smoking status.
- Perform data cleaning and exploratory data analysis.
- Build regression models to predict insurance charges.
- Compare model performance and perform hyperparameter tuning.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code

## Machine Learning Algorithms

The following regression algorithms are evaluated:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Tuned Random Forest Regressor

## Project Structure

```text
MediBuddy_Insurance_Analysis/
│
├── .venv/
├── Data/
│   ├── Medibuddy Insurance Data Price.xlsx
│   └── Medibuddy insurance data personal details.xlsx
│
├── notebook/
│   └── MediBuddy_Analysis.ipynb
│
├── outputs/
│   ├── medibuddy_insurance_model.joblib
│   ├── medibuddy_master_dataset.csv
│   └── model_comparison.csv
│
├── requirements.txt
└── README.md
```

## Project Workflow

1. Data Collection
2. Data Inspection
3. Data Cleaning and Preprocessing
4. Data Merging
5. Exploratory Data Analysis
6. Feature Selection
7. Model Training
8. Model Evaluation
9. Cross-Validation
10. Hyperparameter Tuning
11. Final Model Saving

## Model Evaluation Metrics

The regression models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## How to Run the Project

### Step 1: Clone the repository

```bash
git clone [YOUR_GITHUB_REPOSITORY_URL]
```

### Step 2: Open the project folder

```bash
cd MediBuddy_Insurance_Analysis
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open Jupyter Notebook

Open the following file in VS Code:

`notebook/MediBuddy_Analysis.ipynb`

Run the notebook cells sequentially to perform the analysis and model training.

## Project Outputs

- Cleaned and merged insurance dataset.
- Exploratory data analysis visualizations.
- Model comparison results.
- Trained machine learning model.

## Conclusion

This project demonstrates how data analysis and machine learning can be applied to insurance-related datasets to identify patterns and predict insurance charges.

The analysis provides insights into demographic and health-related factors while comparing different regression algorithms.

---

**Project:** MediBuddy Insurance Analysis  
**Domain:** Data Analytics and Machine Learning  
**Language:** Python