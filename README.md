# Real Estate Price Prediction

Predicting house price per unit area with Python.

## Data
`Real estate.csv`. Features: transaction date, house age, distance to the nearest MRT station, number of convenience stores, latitude, longitude. Target: house price of unit area.

## Approach
1. Data checks and exploratory analysis
2. Feature engineering: log of the distance to the MRT station
3. Comparison of Linear Regression and Random Forest
4. Evaluation with R², MAE, RMSE and 5-fold cross-validation

## Results
414 rows, no missing values.

| Model | R² (test) | MAE | RMSE | R² (5-fold CV) |
|---|---|---|---|---|
| Linear Regression | 0.721 | 4.392 | 6.845 | 0.637 |
| Random Forest | 0.813 | 3.862 | 5.604 | 0.707 |

## Key insight
Distance to the MRT station is the most important factor (about 57% of Random Forest importance, counting the raw and log versions together), followed by house age and location.

## Visualizations
### Correlation heatmap
![Correlation heatmap](images/real_estate_1.png)

### Price vs distance to MRT
![Price vs distance to MRT](images/real_estate_2.png)

### Feature importance
![Feature importance](images/real_estate_3.png)

## How to run
```bash
pip install numpy pandas seaborn matplotlib scikit-learn jupyter
jupyter notebook Real_Estate_Price_Prediction.ipynb
```
Place `Real estate.csv` in `/content/` (Google Colab), or change the path in the notebook.

## Author
Omar Elzawawy ([GitHub](https://github.com/Omar1564))
