# Global Climate Vulnerability and Socioeconomic Impact Prediction Model
This repository contains the training script and a Streamlit web application for the Climate Vulnerability Prediction Project. The system classifies global regions as having 'High' or 'Low' vulnerability based on a set of core socioeconomic and climate indicators.
# 1. Project Structure
The project requires the following files to be present in the root directory:
File Name
# Description
# data.csv
The raw input dataset containing all 38 global indicators and the pre-calculated vulnerability score.
# Model-G4.py
Model Training Script. This script cleans the data, performs the segmentation, trains the RandomForestClassifier, and saves all necessary components (model, imputer, features) as .pkl files.
# Prediction_app.py
Streamlit Web Application. This app loads the saved components from Model-G4.py and provides an interactive interface for users to input custom values and receive real-time vulnerability predictions.
# requirements.txt
Lists all necessary Python packages and their required versions.

# 2. Setup and Installation
# A. Prerequisites
Ensure you have Python 3.8+ installed on your system.
# B. Installing Dependencies
All required libraries can be installed using pip and the provided requirements.txt file.
pip install -r requirements.txt



The key libraries installed include pandas, numpy, scikit-learn, and streamlit.
# 3. Running the Project
The project is executed in two critical phases: Training (to create the model components) and Running the App (to use the components).
# Phase 1: Training and Saving the Model Components
The model.py script must be run first. It handles data preprocessing, training, and saves the final model and tools necessary for the prediction app.
Action: Run the training script from your terminal:
python run model.py
Note: its already executed you can just run the streamlit Prediction_app.py


# Output: Upon successful completion, the script will generate the following files in your directory:
best_model.pkl (The trained Logistic Regression Classifier model/pipeline)
imputer.pkl (The fitted SimpleImputer)
all_features.pkl (List of all feature names for the imputer)
selected_features.pkl (List of the core features used by the model)
# Phase 2: Running the Prediction Web Application
The Prediction_app.py is a Streamlit application that provides a user interface to interact with your trained model.
Action: Run the Streamlit application from your terminal:
streamlit run Prediction_app.py


This command will open a web browser tab displaying the application. You can then:
Input custom values for the selected features (e.g., gdp, hdi).
Leave any field blank to have the model use the statistically imputed (mean/median) value for that feature.
Click "Predict Vulnerability" to get the classification (High/Low) and model confidence.
