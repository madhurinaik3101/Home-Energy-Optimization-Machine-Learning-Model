# Home-Energy-Optimization-Machine-Learning-Model

## Overview

This project addresses the pressing need for energy optimization in smart homes through predictive analytics and machine learning, focusing on extensive smart home energy data, including appliance consumption and weather conditions, to create a sophisticated optimization model.

## Technologies & Concepts Used

LightGBM
VAR Regressor

Model Evaluation Metrics:

Mean Absolute Error
p-value

Libraries & Frameworks:
lightgbm: ML gradient-boosting framework 
changefinder: Identify moments of change in energy usage patterns
holoviews: heatmaps
statsmodel: For VAR model and Grangercausalitytests
shap: Feature Analysis
sqlite3: Create, query and manage sqlite3 databases
scikit-learn: Model training and evaluation
pandas: Data handling and manipulation
matplotlib and seaborn: Data visualization

## Dataset: 

The dataset includes information on energy consumption from various household appliances connected to and recorded by a smart meter. The appliances are as follows:

- Amount of house energy consumption
- Dishwasher
- Furnace
- Home office
- Fridge
- Wine cellar
- Garage door
- Kitchen
- Barn
- Well
- Microwave
- Living room
- Solar power generation


## Implementation Steps

1. Data Preprocessing
2. Exploratory Data Analysis
3. Time Series Analysis
4. Correlation Analysis
5. Data Analysis
6. Model Training and Evaluation: VAR (Vector Autoregressive)
7. Model Training and Evaluation: LightGBM Regressor
8. Performance Comparison
9. Data Visulization


## Requirements
Python 3.x

## Results & Observations

1. Light GBM models far outperform VAR models.
2. The problem with Light BGM model is that when you want to predict future energy consumption, you need to use the weather information that is predicted for convenience.

## Conclusion

1. Distinct patterns exist in the energy consumption of individual home appliances. 
2. The ChangeFinder model we developed effectively identified shifts in energy consumption trends early on. 
3. Furthermore, model constructed with LightGBM demonstrated the capability to forecast future energy consumption. Notably, the inclusion of weather and time information proved highly beneficial for accurate predictions.
