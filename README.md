# WaferGuard – Intelligent Loan Approval Prediction System

## Project Overview
WaferGuard is a Machine Learning-based loan approval prediction system that predicts whether a loan application is likely to be approved or rejected based on applicant details and financial information.

## Objectives
- Analyze loan application data.
- Perform data preprocessing and feature engineering.
- Train and evaluate multiple Machine Learning models.
- Predict loan approval status.
- Provide a user-friendly web application for single and batch predictions.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Flask
- HTML and CSS

## Machine Learning Models
- Random Forest
- XGBoost
- Calibrated XGBoost

## Model Performance

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Random Forest | 86.99% | 90.80% |
| XGBoost | 87.80% | 91.43% |
| Calibrated XGBoost | 83.74% | 89.13% |

XGBoost achieved the highest test accuracy and F1 score among the evaluated models.

## Project Structure
- `dataset/` – Dataset and processed data
- `models/` – Trained Machine Learning models
- `notebooks/` – Experimentation notebooks
- `reports/` – Analysis charts and final report
- `src/` – Python source code
- `templates/` – Flask web application templates

## Application Features
- Single loan approval prediction
- Batch CSV prediction
- Approval probability display
- Machine Learning-based predictions

## How to Run

1. Clone the repository.
2. Install the required dependencies.
3. Run the Flask application.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost flask joblib
python src/app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Disclaimer
This project is developed for educational and internship purposes. Predictions are experimental and should not be used as the sole basis for real financial or lending decisions.

## Author
Senthuri m

## Institution
Sri Shakthi Institute of Engineering and Technology,Coimbatore
