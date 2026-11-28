# Heart Disease Prediction

An end-to-end machine learning project that explores heart disease data, compares classification models, saves the best-performing model, and serves predictions through an interactive Streamlit application.

> **Medical disclaimer:** This project is for educational and demonstration purposes only. It is not a validated clinical tool and must not be used for diagnosis, treatment, or healthcare decisions.

## Overview

The project uses the 918-row heart disease dataset to predict whether a patient is likely to have heart disease from clinical attributes. The analysis is contained in a Jupyter notebook, while a Streamlit app provides a simple interface for experimenting with model predictions.

## Features

- Exploratory data analysis and feature correlation visualization
- Data cleaning and categorical feature encoding
- Standardization of numeric features
- Comparison of five classification algorithms
- Saving and loading trained model artifacts with `joblib`
- Interactive prediction interface built with Streamlit
- Educational high-risk and low-risk prediction output

## App Preview

![Heart Disease Prediction Streamlit app](./resources/Heart%20Stroke%20Prediction%20App.png)

## Model Workflow

The notebook:

1. Loads `heart.csv`
2. Replaces zero values in `Cholesterol` and `RestingBP` with their calculated non-zero means
3. Encodes categorical variables with one-hot encoding
4. Creates stratified training and test sets using an 80/20 split
5. Scales the features with `StandardScaler`
6. Trains and compares five classifiers
7. Saves the selected KNN model, scaler, and encoded feature-column order

| Classifier | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 0.8750 | 0.8878 |
| **KNN - selected** | **0.8859** | **0.8986** |
| Naive Bayes | 0.8696 | 0.8788 |
| Decision Tree | 0.7663 | 0.7795 |
| SVM (RBF kernel) | 0.8641 | 0.8804 |

The metrics above come from the notebook's held-out test split, with `random_state=42`.

## Visualizations

![Heart disease exploratory analysis](./resources/Heart%20Disease%20Exploratory%20Analysis.png)

![Heart disease model to interactive app](./resources/Heart%20Disease%20model%20to%20interactive%20app.png)

## Dataset

The project uses [heart.csv](./heart.csv), which contains 918 rows and 12 columns.

| Feature | Description |
|---|---|
| `Age` | Age in years |
| `Sex` | M or F |
| `ChestPainType` | ATA, NAP, TA, or ASY |
| `RestingBP` | Resting blood pressure in mm Hg |
| `Cholesterol` | Serum cholesterol in mg/dL |
| `FastingBS` | 1 if fasting blood sugar is greater than 120 mg/dL, otherwise 0 |
| `RestingECG` | Normal, ST, or LVH |
| `MaxHR` | Maximum heart rate achieved |
| `ExerciseAngina` | Y or N |
| `Oldpeak` | ST depression induced by exercise |
| `ST_Slope` | Up, Flat, or Down |
| `HeartDisease` | Target: 1 for heart disease, 0 otherwise |

The dataset contains 508 positive and 410 negative target examples.


## Installation

### Prerequisites

- Python 3.9 or newer
- `pip`

### Set up the project

```bash
git clone <your-repository-url>
cd <your-repository-folder>
python -m pip install streamlit pandas joblib scikit-learn
```

## Run the App

Run Streamlit from the project directory:

```bash
streamlit run app.py
```

Open the local URL printed in the terminal, usually `http://localhost:8501`.

The app loads `KNN_heart.pkl`, `scaler.pkl`, and `columns.pkl` using relative file paths, so it must be started from the folder containing these files.

## Run the Notebook

Install Jupyter and launch it from the project directory:

```bash
python -m pip install jupyter matplotlib seaborn
jupyter notebook HeartDiseasePrediction.ipynb
```

## Using the Predictor

Enter the patient's:

- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol
- Fasting blood sugar status
- Resting ECG result
- Maximum heart rate
- Exercise-induced angina status
- Oldpeak value
- ST slope

Then select **Predict**. The app reports either a high-risk or low-risk prediction.

## Saved Artifacts

- `KNN_heart.pkl` contains the fitted K-nearest neighbors classifier.
- `scaler.pkl` contains the fitted `StandardScaler` used during training.
- `columns.pkl` contains the complete encoded feature-column order expected by the model.

## Limitations

- Model performance is reported for only one held-out 80/20 test split.
- The dataset may not represent all populations or clinical settings.
- Predictions do not account for a full medical assessment.
- No clinical validation or external population testing is included.
- Correlations found in exploratory analysis do not establish causation.

## Technologies

- Python
- pandas
- NumPy
- scikit-learn
- Streamlit
- Joblib
- Matplotlib
- Seaborn
- Jupyter Notebook

