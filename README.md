# Business-Analytics-Project
# Airline Delay Analytics & Prediction
Ragad Ziyada - 60301042

## Project Overview
This project analyzes airline delay patterns and builds a predictive model to forecast flight delays. The objective is to identify operational factors contributing to delays and provide actionable insights to improve airline efficiency. The project combines data preprocessing, machine learning, model explainability, bias evaluation, and dashboard visualization.

## Dataset
The dataset used in this project is the Flight Delays and Cancellations dataset obtained from Kaggle. It originates from the Bureau of Transportation Statistics (BTS) under the U.S. Department of Transportation. The dataset contains approximately 5.8 million flight records along with airline and airport information. It consists of three main tables:
- flights.csv
- airlines.csv
- airports.csv

Key features include:
- Airline
- Origin Airport
- Destination Airport
- Scheduled Departure Time
- Distance
- Delay indicators

These features are used to analyze delay behavior and build predictive models.

## Data Preprocessing
The preprocessing stage included:
- Handling missing values
- Removing irrelevant columns
- Encoding categorical variables
- Creating a delay target variable
- Feature engineering (departure time, distance groups)
- Train-test split preparation

These steps ensured clean and structured data for modeling.

## Model Development
A Random Forest classifier was used to predict flight delays. The dataset was split into training and testing sets. The model was trained using operational features such as airline, departure time, and distance. The model achieved approximately 70% accuracy in predicting delays.

## Explainability
Feature importance analysis was performed to identify the most influential factors. Scheduled departure time, airline, and distance were found to significantly impact delay predictions.

## Bias Analysis
Bias evaluation was conducted across airlines to ensure fairness. The model showed consistent performance across different airline groups.

## Model Packaging
The trained model was saved using joblib and a scoring function was created to predict delays for new flight data.

## Dashboard
An interactive Power BI dashboard was developed to visualize:
- Total flights
- Delay rate
- Airline comparison
- Delay trends
- Airport performance

The dashboard includes slicers for dynamic filtering and exploration.

## Tools & Technologies
- Python
- Pandas
- Scikit-learn
- Joblib
- Power BI
- Jupyter Notebook


## Conclusion
This project demonstrates how data analytics and machine learning can be used to predict airline delays and provide actionable insights to improve operational efficiency.
