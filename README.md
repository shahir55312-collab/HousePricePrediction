House Price Prediction

Overview

This project predicts house prices using machine learning techniques based on various property features such as area, bedrooms, bathrooms, stories, parking availability, furnishing status, and other housing attributes.

The goal is to build a regression model capable of estimating house prices accurately and provide insights into the factors affecting housing costs.

---

Dataset

The dataset contains information about residential properties, including:

- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road Access
- Guest Room
- Basement
- Hot Water Heating
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status
- Price (Target Variable)

---

Data Preprocessing

The following preprocessing steps were performed:

- Handling missing values
- Encoding categorical features
- Feature scaling
- Feature engineering

Engineered Features

- total_rooms = bedrooms + bathrooms
- area_per_room = area / total_rooms

---

Exploratory Data Analysis

Performed:

- Distribution analysis
- Correlation heatmaps
- Feature importance analysis
- Actual vs Predicted visualization

---

Machine Learning Models

The project experiments with regression algorithms for house price prediction.

Example models:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

---

Evaluation Metrics

Model performance was evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

Project Structure

HousePred/
│
├── HousePricePrediction.ipynb
├── README.md
├── summary.pdf
├── images/
│
└── dataset/

---

Results

The model successfully learns the relationship between housing features and property prices.

Key findings:

- Area is one of the strongest predictors of price.
- Bathrooms and bedrooms contribute significantly to valuation.
- Engineered features help capture additional information about property size and layout.

---

Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

Future Improvements

- Hyperparameter tuning
- Advanced feature engineering
- Ensemble learning methods
- Deployment using Streamlit or Flask

---

Author

Shahir Ali

B.Tech CSIT Student
KIET Group of Institutions
