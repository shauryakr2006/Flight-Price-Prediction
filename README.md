# Flight Price Prediction

Predicts flight ticket prices using machine learning trained on 10K+ historical flights from Indian airlines.

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run the web app
streamlit run app.py
```

Then open http://localhost:8501 and enter flight details to get a price prediction.

## Results

### Model Performance Comparison

| Model | Val MAE | Val RMSE | Val R² | Overfit Gap |
|-------|---------|----------|--------|-------------|
| Linear Regression | ₹1,746 | ₹2,483 | 0.7083 | 0.0217 |
| **Random Forest** | **₹756** | **₹1,565** | **0.8842** | **0.0806** |
| XGBoost | ₹922 | ₹1,482 | 0.8961 | 0.0250 |
| AdaBoost | ₹2,383 | ₹3,110 | 0.5425 | 0.3986 |

**Winner:** Random Forest has the lowest validation MAE (₹756), so its predictions are off by about ₹756 on average. XGBoost has the lowest RMSE and the highest R², and it overfits less than Random Forest, so it is a close alternative.

---

### Model Visualizations

#### 1. Actual vs. Predicted Prices (Linear Regression)
Shows how well the model's predictions align with real prices. Linear Regression captures the general trend but with more spread.

![Linear Regression Predictions](results/lr.png)

#### 2. Random Forest Analysis: Partial Dependence Plots
Shows how individual features influence predicted prices:
- **Duration (hours):** Sharp rise over the first 10 hours, then a plateau
- **Month:** Slight U-shape pattern
- **Total Stops:** Prices rise with each stop
- **Meal Service:** Flights with meal restrictions show lower predicted prices

![Random Forest Feature Analysis](results/rf.png)

#### 3. XGBoost Interpretability: SHAP Summary Plot
Shows which features contribute most to predictions:
- **Top contributors:** Flight duration, airline (Jet Airways), meal restrictions, month
- **Colors:** Red means a higher feature value pushes the price up; blue means it pushes the price down
- Example: longer duration pushes the price up (red dots on the right)

![XGBoost SHAP Analysis](results/xgb.png)

#### 4. AdaBoost Boosting Process
Shows how AdaBoost iteratively focuses on harder examples across 100 rounds. Its estimator weights decrease over the rounds, and it underperformed on this data compared with the tree ensembles.

![AdaBoost Boosting Progression](results/adab.png)

---

### Key Insights

1. **Duration is the strongest price driver:** longer flights cost more
2. **Airline matters:** Jet Airways and other carriers show different price levels
3. **Seasonal variation:** prices vary by month of travel
4. **Stops increase price:** direct flights tend to be cheaper than flights with stops
5. **Random Forest gives the lowest average error** on this dataset, while XGBoost fits the overall spread slightly better

## Files

- `app.py`: Streamlit web interface
- `src/data_pipeline.py`: data cleaning and feature engineering
- `src/train.py`: model training and comparison
- `src/predict.py`: inference module
- `models/flight_price_model.pkl`: trained Random Forest model
- `notebooks/Training.ipynb`: full training notebook with exploration

## Features

The model uses these inputs to predict price:

- **Date/Time:** departure date (day, month, year), departure time (hour, minute), arrival time (hour, minute)
- **Duration:** flight duration in minutes
- **Route:** source and destination cities
- **Stops:** number of stops (0, 1, 2, etc.)
- **Airline:** operating carrier
- **Additional Info:** presence of meal, baggage, or layover information

## Process

1. **Data Cleaning:** the main challenge. Handled mixed time formats (e.g. "10 22 Mar"), text stop values (e.g. "non-stop"), duration strings (e.g. "2h 50m"), and missing values, without dropping rows
2. **Feature Engineering:** extracted date and time components, one-hot encoded categories, created binary flags
3. **Model Selection:** trained Linear Regression, Random Forest, XGBoost, and AdaBoost; Random Forest had the lowest validation MAE
4. **Deployment:** built a Streamlit app for interactive predictions

## What I Learned

- **Data cleaning was the primary hurdle:** real-world data had mixed formats, text values in numeric fields, and missing entries. Handling them without dropping rows took more effort than any modeling step.
- **Model comparison matters:** Random Forest had the lowest average error, while XGBoost showed less overfitting (0.0250 vs 0.0806 gap).
- **Feature engineering shaped accuracy:** proper datetime parsing and categorical encoding were the foundation for every model.
- **Modular code pays off:** separating the data pipeline, training, and prediction made the project easier to maintain and test.

## Author

Built as a portfolio project to demonstrate:
- End-to-end ML pipeline (data → model → deployment)
- Clean, modular code
- Handling messy real-world data
- Model evaluation and comparison

---

Want to predict flight prices? Run `streamlit run app.py` and try it out!
