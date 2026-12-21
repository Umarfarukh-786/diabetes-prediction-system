# Diabetes Prediction System

A Machine Learning-based web application that predicts the possibility of diabetes based on user-provided medical parameters. The application uses a trained Random Forest model and provides real-time predictions through a Flask web interface.

## Project Overview

The Diabetes Prediction System allows users to enter health-related parameters and receive a machine learning-based prediction.

The application integrates a trained machine learning model with a Flask backend to process inputs and display prediction results through a web interface.

**Disclaimer:** This application is developed for educational purposes and is not a substitute for professional medical diagnosis or advice.

## Tech Stack

- **Programming Language:** Python
- **Backend Framework:** Flask
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Dataset:** PIMA Indians Diabetes Dataset
- **Frontend:** HTML, CSS
- **Deployment:** Render
- **Testing Documentation:** Microsoft Excel

## Machine Learning Model

- Algorithm: Random Forest Classifier
- Dataset: PIMA Indians Diabetes Dataset
- Input parameters: 8 medical attributes
- Output: Diabetic or Non-Diabetic prediction

## Input Parameters

The application accepts the following inputs:

1. Pregnancies
2. Glucose
3. Blood Pressure
4. Skin Thickness
5. Insulin
6. BMI
7. Diabetes Pedigree Function
8. Age

## Project Structure

```text
Diabetes-Prediction-System/
│
├── app.py
├── main.py
├── models/
├── static/
├── templates/
├── Manual-Testing/
│   ├── README.md
│   └── Diabetes_Prediction_Manual_Testing_Kit.xlsx
│
├── requirements.txt
└── README.md
```

## Manual Testing

Manual testing was performed to verify application functionality, input validation, prediction workflow, and browser compatibility.

### Testing Activities

- Functional Testing
- Positive Testing
- Negative Testing
- Boundary Value Analysis
- Regression Testing
- Input Validation Testing
- Cross-Browser Testing
- UI Testing

### Test Execution Summary

| Test Status | Count |
|---|---:|
| Total Test Cases | 25 |
| Passed | 24 |
| Failed | 1 |
| Not Run | 0 |

### Testing Tools

- Microsoft Excel
- Google Chrome
- Microsoft Edge

### Testing Observation

During boundary testing, the application accepted a Glucose value of 201. This was recorded for further verification against the configured input limits.

**Test Documentation:** Refer to `Diabetes_Prediction_Manual_Testing_Kit.xlsx` for detailed test cases, actual results, and execution summary.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Umarfarukh-786/Diabetes-Prediction-System.git
```

### 2. Navigate to the project directory

```bash
cd Diabetes-Prediction-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\
