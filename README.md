# Tehran House Price Prediction

A beginner-friendly regression project that uses apartment features to estimate house prices in Tehran in Toman and US dollars.

## Project Overview

This project explores a Tehran apartment dataset and builds regression models using:

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression (degree 2)

The notebook is written as a step-by-step learning project with code, explanations, data inspection, cleaning, visualization, model evaluation, and a sample prediction.

## Dataset

The dataset contains the following columns:

| Column | Description |
|---|---|
| `Area` | Apartment area in square meters |
| `Room` | Number of rooms |
| `Parking` | Whether the apartment has parking |
| `Warehouse` | Whether the apartment has a warehouse/storage room |
| `Elevator` | Whether the apartment has an elevator |
| `Address` | Approximate Tehran neighborhood/address |
| `Price` | Price in Toman |
| `Price(USD)` | Price in US dollars |

**Dataset file:** `housePrice.csv`

The CSV is not included in this repository by default. Add it to the repository root only if you have permission to redistribute it. Otherwise, obtain it from the dataset provider and place it next to the notebook before running the project.

## Workflow

1. Import the Python libraries.
2. Load and inspect the CSV file.
3. Convert the `Area` column to numeric values.
4. Remove rows without an address.
5. Identify unusually large area values using the IQR upper fence and remove values above that limit.
6. Explore the cleaned data and visualize the area distribution.
7. Convert Boolean features to numeric values and encode `Address` using one-hot encoding.
8. Split the data into training and testing sets.
9. Train Simple Linear, Multiple Linear, and Polynomial Regression models.
10. Evaluate predictions using MAE, RMSE, and R².
11. Make sample price predictions in Toman and USD.

## Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Installation

Create and activate a Python environment, then install the required packages:

```bash
pip install -r requirements.txt
```

## Run the Notebook

1. Clone or download this repository.
2. Place `housePrice.csv` in the same folder as the notebook.
3. Install the required libraries.
4. Open Jupyter Notebook or JupyterLab.
5. Open `Tehran_House_Price_Regression_Project.ipynb` and run the cells from top to bottom.

## Model Evaluation

The notebook reports three regression metrics:

- **MAE (Mean Absolute Error):** Average absolute difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Square root of the mean squared prediction error.
- **R² (Coefficient of Determination):** Indicates how well the model explains variation in the target.

Toman and USD targets are evaluated separately. Their MAE and RMSE values should not be compared directly because they use different currencies and scales.

## Important Notes and Limitations

- The IQR rule is a statistical method for flagging unusually large area values. It does not prove that every removed apartment is an incorrect record.
- The notebook uses a simple one-hot encoding approach for neighborhood names. A new prediction should use an address category represented in the training data.
- The models are intended as an educational baseline. Further work could include cross-validation, more careful preprocessing, model comparison, and additional feature engineering.
- The USD target may be closely related to the Toman target through a conversion rate. Check the relationship between the two columns before interpreting them as independent outcomes.

## Author

Mahan

## Project Type

Educational Machine Learning / Regression Project
