# Data Generation using Modelling and Simulation for Machine Learning

## Methodology

The project uses SimPy, a discrete-event simulation framework, to model a hospital emergency room system. Random parameters such as patient arrival rate, service time, number of doctors, and simulation duration are generated within predefined bounds.
1000 simulation runs were executed to generate a dataset containing system parameters and corresponding average waiting times.

The generated dataset was used to train multiple machine learning regression models to predict waiting time.

## Models Compared

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor
- K-Nearest Neighbors

## Evaluation Metric

Mean Squared Error (MSE) was used to compare model performance.

## Result + Graph
<img width="669" height="625" alt="image" src="https://github.com/user-attachments/assets/45af2cfe-d7e4-4380-81c2-66c152c0b949" />
<img width="631" height="352" alt="image" src="https://github.com/user-attachments/assets/13a6992a-734b-4038-85a1-4a8ca0f47ec9" />
