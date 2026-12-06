# Car Mileage Prediction using Polynomial Regression

## Project Overview
This project uses Polynomial Regression to model the relationship between vehicle speed and mileage. The input feature is `speed_kmph`, and the target is `mileage_kmpl`.

The notebook covers data loading, data checks, exploratory visualisation, train-test splitting, polynomial feature creation, model training, evaluation, and a sample prediction.

## Dataset
- File: `car_mileage_dataset.csv`
- Records: 60
- Features: `speed_kmph`, `mileage_kmpl`
- Missing values: none in the supplied dataset
- Duplicate rows: 1 (reported during data inspection; not silently removed)

## Model
- Algorithm: Polynomial Regression
- Polynomial degree: 2
- Train/test split: 80% / 20%
- Random state: 42

## Test-set Results
The saved notebook reports:
- MAE: 0.4995 km/l
- RMSE: 0.6718 km/l
- R²: 0.9729

These values are based on one train/test split and should not be treated as a guarantee of real-world performance.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## How to Run
1. Download or clone this repository.
2. Keep `Car_Mileage_Prediction_Polynomial_Regression.ipynb` and `car_mileage_dataset.csv` in the same folder.
3. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```
4. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open the notebook and run all cells.

## Project Limitations
The dataset contains only 60 observations and uses speed as its only predictor. Actual vehicle mileage can also depend on vehicle type, engine capacity, road and traffic conditions, vehicle load, maintenance, and driving behaviour. The model demonstrates a regression workflow; it is not a production fuel-efficiency estimator.
