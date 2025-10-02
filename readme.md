# Heart Disease Prediction Web App

![alt text](image.png)

This project is a machine learning-powered web application for predicting the risk of heart disease based on user input. It uses a logistic regression model trained on a heart disease dataset.

## Features

- Interactive web interface built with Streamlit
- Predicts heart disease risk using user-provided health metrics
- Uses a trained logistic regression model and feature scaler
- Handles categorical and numerical inputs
- Displays prediction results clearly

## Files

- `app.py`: Main Streamlit application for prediction
- `Heart.csv`: Dataset used for training and analysis
- `Logistic_regression.pkl`: Trained logistic regression model
- `scaler.pkl`: Feature scaler for input normalization
- `columns.pkl`: List of expected input columns for the model
- `Heart.ipynb`: Jupyter notebook for data analysis, preprocessing, and model training

## How to Run

1. Install dependencies:
    ```sh
    pip install streamlit pandas scikit-learn joblib
    ```

2. Start the web app:
    ```sh
    streamlit run app.py
    ```

3. Enter your health details in the web interface to get a prediction.

## Data

The dataset (`Heart.csv`) contains anonymized patient data with features such as age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, max heart rate, exercise-induced angina, oldpeak, ST slope, and heart disease diagnosis.

## Model Training

Model training and preprocessing steps are documented in [`Heart.ipynb`](Heart.ipynb). The notebook covers:

- Data cleaning and exploration
- Feature engineering (one-hot encoding, scaling)
- Model selection and evaluation
- Saving the trained model and scaler

## Output

 - For Low risk of Heart Disease
![alt text](image-1.png)

- For High risk of Heart Disease
![alt text](image-2.png)



## License

This project is for educational purposes.

