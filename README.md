# Tehran House Price Prediction

A beginner-friendly Machine Learning project that uses Regression algorithms to estimate apartment prices in Tehran, Iran.

**Author:** Mahan

## Project Overview

The goal of this project is to predict apartment prices using property features such as area, number of rooms, parking, warehouse, elevator, and location.

Three regression approaches are explored:

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression

Separate prediction models are developed for prices in Toman and US Dollars.

## Dataset

The dataset contains approximately 3,500 apartment records from Tehran.

| Feature | Description |
|---|---|
| `Area` | Apartment area in square meters |
| `Room` | Number of rooms |
| `Parking` | Parking availability |
| `Warehouse` | Warehouse availability |
| `Elevator` | Elevator availability |
| `Address` | Approximate apartment location |
| `Price` | Apartment price in Toman |
| `Price(USD)` | Apartment price in US Dollars |

Dataset file: `housePrice.csv`

## Project Workflow

1. Import the required Python libraries.
2. Load and inspect the dataset using Pandas.
3. Convert the `Area` column into numeric values.
4. Remove records with missing addresses.
5. Detect unusually large apartment areas using the IQR method.
6. Clean and explore the dataset.
7. Visualize apartment area distributions using Matplotlib.
8. Prepare numerical and categorical features.
9. Split the dataset into training and testing sets.
10. Train regression models.
11. Evaluate model performance.
12. Predict apartment prices in Toman and USD.

## Machine Learning Models

### 1. Simple Linear Regression

Uses apartment area as a single input feature to estimate price.

### 2. Multiple Linear Regression

Uses multiple apartment features, including area, rooms, amenities, and location.

### 3. Polynomial Regression

Uses polynomial features to model possible nonlinear relationships between apartment area and price.

## Libraries and Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Make sure `housePrice.csv` is in the project folder.
3. Install the required libraries.
4. Open Jupyter Notebook.
5. Open `Price-Prediction.ipynb`.
6. Run the notebook cells from top to bottom.

## Model Evaluation

The models are evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Penalizes larger prediction errors more heavily.
- **R² Score:** Measures how well the model explains variations in apartment prices.

Toman and USD predictions are evaluated separately.

## Future Improvements

- Improve data preprocessing.
- Experiment with additional regression algorithms.
- Compare model performance.
- Improve feature selection and model accuracy.
- Explore more advanced Machine Learning techniques.

## Project Type

Educational Machine Learning / Regression Project.
