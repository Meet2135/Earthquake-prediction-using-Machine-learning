# Earthquake Prediction using Machine Learning

## Project Overview
This project focuses on predicting the magnitude of earthquakes using historical seismic data. It employs machine learning techniques to analyze patterns in seismic attributes and build predictive models. The goal is to develop a reliable model that can estimate earthquake magnitude based on geographical and depth information.

## Dataset
The dataset used in this project consists of high-density seismic data. It includes key features such as:
- **Date & Time**: Timestamp of the seismic event.
- **Latitude & Longitude**: Geographical location of the epicenter.
- **Depth**: Depth of the earthquake in kilometers.
- **Magnitude**: The target variable to be predicted.
- **Nst**: Number of stations used for solution.
- **Gap**: Azimuthal gap.
- **Clo**, **RMS**, **SRC**, **EventID**: Other seismic attributes.

## Models Implemented
The following machine learning models were implemented and evaluated in this project:

### 1. Linear Regression
A fundamental regression algorithm used to establish a baseline for prediction. It models the relationship between the independent variables (Latitude, Longitude, Depth, etc.) and the dependent variable (Magnitude) as a linear equation.

### 2. Random Forest Regressor
An ensemble learning method that constructs a multitude of decision trees at training time and outputs the mean prediction of the individual trees. This model captures complex non-linear relationships in the data.


## Visualizations
Here represents the plot for SVM model:
![SVM Plot](SVM_plot.png)

## Key Findings
- The **Random Forest Regressor** outperformed the Linear Regression model in terms of accuracy.
- Important features contributing to the prediction included the depth and geographical coordinates of the seismic events.
- (Based on notebook analysis): The Random Forest model achieved a lower Mean Squared Error (MSE) and a higher R-squared score compared to Linear Regression, making it the recommended model for this dataset.

## Prerequisites
To run this project, you need the following libraries installed:
- Python 3.x
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## How to Run
1. Clone this repository.
2. Install the required dependencies.
3. Open `EDA_J_Component.ipynb` in Jupyter Notebook or Google Colab.
4. Run the cells sequentially to reproduce the analysis and model training.
