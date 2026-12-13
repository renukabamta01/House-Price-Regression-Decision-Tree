## California Housing Price Prediction using Decision Tree Regression

## Project Overview

This project uses a Decision Tree Regression algorithm to predict median house values in California based on various housing and geographical features.

The main objective is to build a regression model, evaluate its performance, reduce overfitting, and identify the most important features influencing predictions.

## Dataset

- **Dataset:** California Housing Dataset
- **Source:** Scikit-learn (`fetch_california_housing`)
- **Total Records:** 20,640
- **Input Features:** 8
- **Target Variable:** `MedHouseVal`

### Features Used

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | Block population |
| AveOccup | Average household occupancy |
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |

**Target:** `MedHouseVal` represents median house value in units of $100,000.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Loaded the California Housing dataset.
2. Performed data inspection and exploratory data analysis (EDA).
3. Checked missing values, duplicate records, and data types.
4. Analyzed feature relationships using visualizations and correlation analysis.
5. Split the dataset into training and testing sets (80:20).
6. Built an initial Decision Tree Regressor.
7. Evaluated model performance using MAE, MSE, RMSE, and R² Score.
8. Identified overfitting in the initial model.
9. Applied hyperparameter tuning using GridSearchCV with 3-fold cross-validation.
10. Evaluated the tuned model using actual vs predicted visualization and residual analysis.
11. Analyzed feature importance.

## Model and Hyperparameter Tuning

**Algorithm:** Decision Tree Regressor

Best parameters obtained using GridSearchCV:

```python
{
    'max_depth': 12,
    'min_samples_leaf': 10,
    'min_samples_split': 2
}
```

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Training R² Score | 0.8380 |
| Testing R² Score | 0.7229 |
| MAE | 0.4048 |
| MSE | 0.3631 |
| RMSE | 0.6026 |
| Best CV R² Score | 0.7217 |

The tuned model achieved a testing R² score of approximately **72.29%**.

## Feature Importance

The most important features identified by the model were:

| Feature | Importance |
|---|---:|
| MedInc | 60.76% |
| AveOccup | 13.27% |
| Latitude | 8.41% |
| Longitude | 6.97% |
| HouseAge | 4.66% |
| AveRooms | 3.87% |
| AveBedrms | 1.13% |
| Population | 0.95% |

`MedInc` was the most influential feature in the model's predictions.

## Visualizations

The project includes:

- Target variable distribution
- Correlation heatmap
- Median income vs. median house value
- Actual vs. predicted values
- Residual distribution
- Feature importance
- Decision Tree visualization

## Key Learnings

- Understood how Decision Tree Regression works.
- Learned how to identify and reduce overfitting.
- Practiced hyperparameter tuning using GridSearchCV.
- Evaluated regression models using multiple metrics.
- Learned how to interpret residual distributions and feature importance.

## Conclusion

The initial Decision Tree model showed significant overfitting. After hyperparameter tuning using GridSearchCV, the model's testing R² score improved from approximately 62.21% to 72.29%.

The final model provides reasonably good predictions, with median income being the most important feature.

**Note:** This dataset predicts area-level median house values, not the prices of individual houses.

## Future Improvements

- Experiment with Random Forest Regression.
- Compare performance with Gradient Boosting and other regression algorithms.
- Explore further model optimization.
- Deploy the trained model using Streamlit or Gradio.
