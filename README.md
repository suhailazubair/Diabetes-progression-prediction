# Diabetes-progression-prediction-using-ANN
Deep learning project for predicting diabetes progression using the Scikit-Learn Diabetes dataset. The workflow includes data preprocessing, feature normalization, exploratory data analysis, ANN model development with TensorFlow/Keras, performance evaluation using MSE and R² Score, and model improvement through architecture optimization.


# Diabetes Progression Prediction Using ANN

## Project Overview
This project uses an Artificial Neural Network (ANN) to predict diabetes progression based on medical measurements from patients. The model is built using TensorFlow and the Diabetes dataset provided by Scikit-Learn.

## Objective
To model the progression of diabetes and understand how different medical factors influence disease progression.

## Dataset
- Source: Scikit-Learn Diabetes Dataset
- Samples: 442
- Features: 10
- Target: Diabetes progression measure

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- TensorFlow/Keras

## Project Workflow

### 1. Data Loading and Preprocessing
- Loaded the Diabetes dataset.
- Checked for missing values.
- Normalized features using StandardScaler.

### 2. Exploratory Data Analysis
- Statistical summary.
- Target variable distribution.
- Correlation heatmap.
- Scatter plots between important features and target.

### 3. ANN Model Building
- Dense hidden layers with ReLU activation.
- Output layer for regression prediction.

### 4. Model Training
- 80-20 train-test split.
- Adam optimizer.
- Mean Squared Error loss function.

### 5. Evaluation Metrics
- Mean Squared Error (MSE)
- R² Score

### 6. Model Improvement
- Increased the number of hidden layers and neurons.
- Improved overall prediction performance.

## Results
The improved ANN model achieved better prediction accuracy and captured nonlinear relationships between patient attributes and diabetes progression.

## Future Enhancements
- Hyperparameter tuning.
- Early stopping.
- Dropout regularization.
- Comparison with Random Forest and XGBoost models.

## Author
Suhaila P T
