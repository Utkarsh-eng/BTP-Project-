# BTP-Project-
Flow Prediction in a Vegetative Channel
📌 Overview

This project focuses on predicting the mean flow velocity in submerged vegetated channels using machine learning techniques.
Vegetation significantly alters flow behavior by increasing resistance and turbulence, making accurate prediction challenging using traditional empirical or CFD-based approaches.

To address this, a data-driven modeling approach is used to capture the complex nonlinear interactions between flow and vegetation parameters.

🎯 Objectives

Analyze the effect of key hydraulic and vegetation parameters on flow velocity.

Develop machine learning models for accurate velocity prediction.

Compare model performance with traditional empirical equations.

Identify the most reliable and generalized predictive model.

📊 Dataset

The dataset consists of 445 experimental samples obtained from laboratory flume studies.

Input Features:

Flow depth (h)

Vegetation height (k)

Channel slope (i)

Vegetation density (m)

Vegetation diameter (D)

Drag coefficient (Cd)

Output:

Mean flow velocity (u)

⚙️ Methodology
1. Data Preparation

Organized experimental dataset

Split into training, validation, and testing sets

2. Model Development

Implemented and compared multiple regression models:

Linear Regression

Decision Tree

Random Forest

XGBoost

Deep Neural Network (DNN)

3. Model Optimization

Hyperparameter tuning

Cross-validation to ensure model stability

4. Model Evaluation

Performance evaluated using:

RMSE (Root Mean Square Error)

MAE (Mean Absolute Error)

Correlation Coefficient (R)

Nash–Sutcliffe Efficiency (NSE)

📈 Results

The Deep Neural Network (DNN) achieved the best performance.

Demonstrated strong agreement between predicted and observed velocities.

Machine learning models significantly outperformed traditional empirical equations.

Key Insight:

ML models effectively capture nonlinear flow–vegetation interactions, which are difficult for empirical formulas to generalize.

📊 Visualization

The project includes:

Predicted vs observed plots

Model performance comparison

Error analysis

Statistical evaluation graphs

🔍 Comparison with Empirical Models

The ML models were benchmarked against traditional equations such as:

Stone & Shen

Huthoff

Baptist

Van Velzen

Results showed that empirical models have limited generalization, while ML models provide higher accuracy and adaptability.

🛠️ Technologies Used

Python

NumPy, Pandas

Scikit-learn

XGBoost

TensorFlow / Keras

Matplotlib

🚀 Key Contributions

Developed a generalized ML-based prediction model for vegetated channel flow.

Demonstrated superiority of data-driven models over classical hydraulic equations.

Provided a framework for integrating machine learning in hydraulic engineering problems.

📌 Future Scope

Extend the model to different vegetation types (flexible/emergent).

Incorporate physics-based constraints for improved realism.

Apply the model to real-world field datasets.

👤 Author

Utkarsh Kumar Yadav
B.Tech, Civil Engineering
IIT Guwahati

