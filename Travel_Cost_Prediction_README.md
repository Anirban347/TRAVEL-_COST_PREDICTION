# Travel Cost Prediction using Machine Learning

## Project Overview
This project analyzes ride-sharing fares and develops machine-learning regression models to predict travel costs based on ride characteristics, transportation details, distance, duration, and other relevant factors. It also explores Uber and Lyft pricing and ride patterns.

## Objectives
- Explore and visualize ride-sharing data to understand pricing patterns.
- Clean and preprocess data for modeling.
- Engineer and select relevant features.
- Build and compare regression models for fare prediction.
- Evaluate models with regression metrics and diagnostic plots.
- Examine potential mean price differences between Uber and Lyft using a statistical t-test.

## Dataset
The notebook uses the ride-sharing dataset (`rideshare_kaggle.csv`).

**Note:** The dataset is loaded from a local path in the notebook. Update that path to your local dataset location before running the notebook.

## Project Workflow

### 1. Data Cleaning and Preprocessing
- Inspect the dataset and descriptive statistics.
- Check and remove duplicate records.
- Prepare data for exploratory analysis and modeling.

### 2. Exploratory Data Analysis (EDA)
Visual analysis includes:
- Fare distribution and boxplots to inspect price spread and potential outliers.
- Histograms and count plots to examine price and cab-type distributions.
- Uber vs. Lyft fare comparisons.
- Distance vs. price relationships.
- Fare and ride-volume patterns by hour.
- Price comparisons across service/vehicle categories and destinations.
- Correlation analysis.

### 3. Feature Engineering and Selection
Prepare and select model features from the cleaned data, including ride and trip-related information. The feature-engineering section in the notebook is used to create the inputs for regression.

### 4. Model Training and Evaluation
The notebook compares:
- Linear Regression
- Ridge Regression
- Lasso Regression
- ElasticNet Regression

Evaluation metrics:
- **MAE** — Mean Absolute Error
- **MSE** — Mean Squared Error
- **RMSE** — Root Mean Squared Error
- **MAPE** — Mean Absolute Percentage Error
- **R²** — Coefficient of Determination

Visual evaluation includes actual vs. predicted plots, residual diagnostics, and Q-Q plots.

### 5. Hyperparameter Tuning
GridSearchCV and RandomizedSearchCV are used to tune the following regression models:
- Linear Regression
- Ridge
- Lasso
- ElasticNet

Tuned model results are compared using scores, residual plots, Q-Q plots, and actual-vs-predicted visualizations.

### 6. Statistical Hypothesis Testing (Uber vs. Lyft)
The notebook uses a t-test to investigate whether the mean ride prices differ between Uber and Lyft.

- **Null hypothesis (H₀):** There is no statistically significant difference in mean ride price between Uber and Lyft.
- **Alternative hypothesis (H₁):** There is a statistically significant difference in mean ride price between Uber and Lyft.

The test result is interpreted using the chosen significance level and the calculated p-value.

## Key Questions Explored
- How do Uber and Lyft ride prices compare?
- How does ride distance relate to fare?
- How do ride counts and fare patterns vary throughout the day?
- How do service/vehicle categories and destinations relate to price?
- Which regression model performs best on the evaluation data?
- Is the observed difference in average Uber and Lyft prices statistically significant?

## Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- SciPy

## How to Run
1. Clone or download this repository.
2. Install dependencies (see below).
3. Download/place `rideshare_kaggle.csv` and update the dataset path in the notebook.
4. Open `Travel_Cost_prediction.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells in order.

Install common dependencies:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy jupyter
```

## Repository Structure
```text
.
├── Travel_Cost_prediction.ipynb
├── rideshare_kaggle.csv        # Add the dataset if its license permits redistribution
└── README.md
```

## Conclusion
This project applies exploratory data analysis, statistical testing, and regression modeling to study ride-sharing fare patterns and predict travel costs. Linear Regression and its regularized variants (Ridge, Lasso, and ElasticNet) are trained and compared using multiple evaluation metrics and diagnostic plots. The analysis provides insights into pricing differences and ride patterns between Uber and Lyft. Future work could include incorporating real-time traffic, demand, weather, and additional trip-specific variables to improve prediction accuracy.

## Disclaimer
Predicted fares are estimates based on the dataset and model features. Actual ride prices may vary with traffic, demand, surge pricing, location, and real-time service conditions.
