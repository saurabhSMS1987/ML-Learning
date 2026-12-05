# Simple Linear Regression

## 1. What is simple linear regression?

Simple linear regression is the most basic regression method. It draws the best straight line through a set of points, so that one input variable can be used to predict one numeric output.

Think of plotting monthly sales orders on the horizontal axis and monthly revenue on the vertical axis. If the points roughly form a rising line, the regression line gives a good estimate of revenue for any number of orders.

It is "simple" because it uses only one input variable. Adding more inputs gives multiple linear regression.

## 2. Explaining the equation

The model is written as:

**y = b₀ + b₁ · x**

| Symbol | Name | Meaning |
|---|---|---|
| **y** | Dependent variable | The value you want to predict, such as revenue |
| **x** | Independent variable | The input used to make the prediction, such as sales orders |
| **b₁** | Slope (coefficient) | How much y changes for each one-unit increase in x |
| **b₀** | Intercept | The predicted value of y when x is zero |

### 2.1 Slope
The slope shows the rate of change. A slope of 1,558 means that each extra sales order is associated with about $1,558 more revenue, on average.

### 2.2 Intercept
The intercept is the starting point of the line. Here it is about $219,153, which is the expected revenue with zero orders. It is a mathematical anchor and may not be meaningful on its own, because a month with zero orders is unlikely.

### 2.3 Dependent variable
The variable being explained or predicted. It is always on the vertical axis. In the sample data it is `Net_Revenue_USD`.

### 2.4 Independent variable
The variable used to explain or predict. It is on the horizontal axis. In the sample data it is `Sales_Orders`.

**How the line is found:** The method, called *ordinary least squares*, picks the line that makes the sum of squared vertical gaps between the actual points and the line as small as possible.

## 3. Application of simple linear regression

Simple linear regression is useful whenever one factor is believed to drive a numeric result.

**Business and finance**
- Forecasting revenue from sales volume or advertising spend.
- Estimating the cost of a service from the number of units used.

**Audit (financial statements)**
- **Analytical procedures:** Build an expected revenue figure from sales orders, then compare it with the reported revenue. A large unexplained gap points to where the auditor should look.
- **Reasonableness checks:** Estimate expected payroll or utility costs from headcount or usage, and investigate large differences.
- **Accrual testing:** Predict the expected year-end accrual from a driver such as volume, and compare it with the recorded balance.

**Other examples**
- Predicting house prices from area, as in the notebook example (price from square feet).
- Predicting salary from years of experience.

## 4. Worked example: monthly revenue from sales orders

The data is `sap_revenue_sample.csv`, with 24 months (2024–2025) for company code 1000. `Sales_Orders` is the independent variable and `Net_Revenue_USD` is the dependent variable.

### 4.1 scikit-learn (same style as the notebook)

```python
import pandas as pd
from sklearn.linear_model import LinearRegression

df = pd.read_csv("sap_revenue_sample.csv")

model = LinearRegression()
model.fit(df[["Sales_Orders"]], df["Net_Revenue_USD"])

print(model.coef_, model.intercept_)                          # slope, intercept
print(model.predict(pd.DataFrame({"Sales_Orders": [250, 350]})))
```

**Results:**
- Slope: **1,557.66**
- Intercept: **219,153.05**
- R²: **0.908**
- Mean absolute error: **about 15,391**
- Predicted revenue: about **608,568** for 250 orders, and about **764,334** for 350 orders

### 4.2 statsmodels (full statistical output)

```python
import pandas as pd
import statsmodels.api as sm

df = pd.read_csv("sap_revenue_sample.csv")

X = sm.add_constant(df["Sales_Orders"])   # adds the intercept column
ols = sm.OLS(df["Net_Revenue_USD"], X).fit()
print(ols.summary())
```

**Key results:**

| Term | Coefficient | Std error | p-value | 95% CI |
|---|---|---|---|---|
| Intercept (const) | 219,153 | 26,903 | 0.000 | 163,000 to 275,000 |
| Sales_Orders | 1,557.66 | 105.81 | 0.000 | 1,338 to 1,777 |

- **R² = 0.908:** about 91% of the variation in monthly revenue is explained by sales orders.
- **p-value of 0.000 for Sales_Orders:** the relationship is statistically significant.
- **95% CI for the slope (1,338 to 1,777):** the true effect of one extra order is very likely within this range.
- **Warnings:** the condition number is high (1.6e+03), which is normal when the input values are large numbers (orders are around 200–300 while the intercept is large). Scaling the data would remove the warning but would not change the fit.

### 4.3 Interpreting the two results

Both libraries give the same slope, intercept, R², and predictions. The difference is in the output:
- **scikit-learn** is best for prediction and building pipelines.
- **statsmodels** is best for explaining the model, because it reports standard errors, p-values, and confidence intervals.

## 5. Cautions

- **Association, not causation:** orders and revenue move together, but a regression does not prove that one causes the other.
- **Straight-line assumption:** check a scatter plot first. A curved pattern needs a different model.
- **Outliers:** a single unusual month can pull the line. Check the residuals.
- **Small samples:** 24 months is enough for a demonstration, but confidence in the results grows with more data.
- **Extrapolation:** predictions far outside the range of observed orders are unreliable.

## One-sentence summary

Simple linear regression fits a straight line, y = b₀ + b₁x, that predicts a numeric outcome from one input, and in audit it is a practical way to set an expectation and test whether reported figures are reasonable.
