
# Manufacturing Predictive Maintenance & Failure Intelligence

## Project Overview

This project develops a machine learning solution for predicting equipment failures in manufacturing environments using operational sensor data.

The objective is to identify potential machine failures before they occur, helping manufacturing businesses reduce unplanned downtime, improve equipment reliability, and make data-driven maintenance decisions.

The project uses the AI4I 2020 Predictive Maintenance dataset and applies exploratory data analysis, feature engineering, classification algorithms, hyperparameter optimisation, and classification threshold tuning.

## Business Problem

Unexpected equipment failures can lead to production interruptions, increased maintenance costs, and reduced operational efficiency.

Traditional maintenance approaches often rely on fixed schedules or reactive repairs.

This project explores how machine learning can identify failure patterns from machine operating conditions and support a predictive maintenance strategy.

## Project Objectives

- Analyse manufacturing sensor data and identify relevant patterns.
- Understand the distribution of machine failures.
- Prepare features for machine learning.
- Develop and compare baseline classification models.
- Optimise the Random Forest classifier using hyperparameter tuning.
- Evaluate model performance using classification metrics.
- Optimise the classification threshold to improve failure detection.
- Identify the most influential features associated with predicted failures.
- Translate model findings into actionable business recommendations.

## Dataset Information

**Dataset:** AI4I 2020 Predictive Maintenance Dataset

**Total Records:** 10,000

**Total Columns:** 14

### Dataset Features

| Feature | Description |
|---|---|
| UDI | Unique data identifier |
| Product ID | Product identification |
| Type | Product quality type |
| Air temperature [K] | Air temperature |
| Process temperature [K] | Process temperature |
| Rotational speed [rpm] | Machine rotational speed |
| Torque [Nm] | Machine torque |
| Tool wear [min] | Accumulated tool wear |
| Machine failure | Target variable |
| TWF | Tool Wear Failure |
| HDF | Heat Dissipation Failure |
| PWF | Power Failure |
| OSF | Overstrain Failure |
| RNF | Random Failure |

### Data Quality

- Missing values: 0
- Duplicate records: 0
- Total observations: 10,000

### Target Distribution

- Normal operation (0): 96.61%
- Machine failure (1): 3.39%

The dataset presents a class imbalance problem, making precision, recall, and F1-score particularly important evaluation metrics.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- VS Code
- Git & GitHub

## Project Workflow

### 1. Data Inspection & Exploratory Data Analysis

- Dataset structure and data type inspection
- Missing value and duplicate checks
- Statistical summaries
- Target variable distribution
- Exploratory analysis of machine operating conditions

### 2. Predictive Modelling

- Target variable preparation
- Feature selection and preprocessing
- Train-test split
- Baseline model comparison
- Random Forest classification
- Hyperparameter optimisation using RandomizedSearchCV
- Feature importance analysis
- Precision-recall analysis
- Classification threshold optimisation
- Final model evaluation

## Model Comparison

The baseline models were evaluated using accuracy, precision, recall, F1-score, and ROC-AUC.

The Random Forest classifier demonstrated the strongest overall ROC-AUC among the evaluated baseline models.

## Final Model Performance

**Optimised Model:** Random Forest Classifier

**Optimised Classification Threshold:** 0.6238

| Metric | Result |
|---|---:|
| Accuracy | 98.25% |
| Precision (Failure) | 0.79 |
| Recall (Failure) | 0.66 |
| F1-Score (Failure) | 0.72 |

### Confusion Matrix

| | Predicted Normal | Predicted Failure |
|---|---:|---:|
| Actual Normal | 1,920 | 12 |
| Actual Failure | 23 | 45 |

The model correctly identified 45 machine failures while producing 12 false alarms. However, 23 actual failures remained undetected.

## Feature Importance

The Random Forest model identified the following leading predictive features:

| Feature | Importance |
|---|---:|
| Torque [Nm] | 0.3251 |
| Rotational speed [rpm] | 0.2905 |
| Tool wear [min] | 0.2137 |
| Air temperature [K] | 0.0938 |
| Process temperature [K] | 0.0615 |
| Type_L | 0.0091 |
| Type_M | 0.0064 |

Torque, rotational speed, and tool wear collectively account for approximately 83% of the model's feature importance.

## Business Recommendations

1. Monitor torque and rotational speed to identify potentially abnormal operating conditions.
2. Establish preventive maintenance schedules based on accumulated tool wear.
3. Use predicted failure probabilities to prioritise equipment inspections.
4. Investigate false negatives to improve failure detection.
5. Integrate predictive alerts into maintenance monitoring workflows.

## Limitations

- The target variable is highly imbalanced.
- The model achieves 66% recall for machine failures, meaning some actual failures remain undetected.
- Accuracy alone does not adequately represent performance on the minority failure class.
- Feature importance indicates predictive contribution, not causation.
- Further validation is required before operational deployment.

## Project Structure

```text
Project-12-Manufacturing-Predictive-Maintenance/
│
├── Dataset/
│   └── ai4i2020.csv
│
├── 01_Data_Inspection.ipynb
│
├── 02_Predictive_Modeling.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

## Conclusion

This project demonstrates an end-to-end machine learning workflow for manufacturing predictive maintenance.

The optimised Random Forest classifier achieved 98.25% accuracy and a failure-class F1-score of 0.72 using an optimised classification threshold.

The findings highlight the potential of machine learning to support equipment failure detection, improve maintenance planning, and enable data-driven manufacturing operations.

**Project Status:** Predictive modelling and evaluation completed.
