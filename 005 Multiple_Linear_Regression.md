# Multiple Linear Regression

## 1. What is multiple linear regression?

Multiple linear regression predicts one numeric outcome from **two or more** input variables. It extends simple linear regression, which uses only one input.

Think of predicting monthly revenue. Sales orders matter, but so do marketing spend, discounts, and the number of working days. Multiple regression estimates how much each driver contributes, while holding the others constant.

Each input gets its own coefficient, so you can answer questions such as: "If discounts rise by one percentage point and orders stay the same, how much does revenue fall?"

## 2. The equation

With *k* independent variables, the model is:

**y = b₀ + b₁x₁ + b₂x₂ + … + bₖxₖ**

| Symbol | Name | Meaning |
|---|---|---|
| **y** | Dependent variable | The outcome to predict, such as `Net_Revenue_USD` |
| **x₁ … xₖ** | Independent variables | The inputs, such as orders, marketing spend, discount, working days |
| **b₁ … bₖ** | Coefficients (slopes) | Change in y for a one-unit change in that input, holding the other inputs fixed |
| **b₀** | Intercept | Predicted y when every input is zero |

For this data, the model is:

**Revenue = b₀ + b₁·Sales_Orders + b₂·Marketing_Spend_USD + b₃·Avg_Discount_Pct + b₄·Working_Days**

**Reading the coefficients:** a coefficient is the effect of its variable *after* accounting for the others. A negative coefficient means the variable pushes revenue down, such as a higher average discount.

## 3. Applications of multiple linear regression

Multiple regression is used whenever an outcome depends on several factors at once.

**Business and finance**
- Forecasting revenue from volume, price, marketing, and seasonality.
- Estimating operating costs from several drivers, such as headcount, usage, and production volume.

**Audit (financial statements)**
- **Expectation models for analytical procedures:** build an expected revenue or expense figure from several drivers, then compare it with the reported balance. Large unexplained gaps show where to look.
- **Accrual and provision reasonableness:** predict a year-end balance from its drivers, such as volume, days outstanding, and rate changes.
- **Identifying which drivers matter:** if reported revenue deviates from the model mainly in one period, the auditor can ask whether a driver such as discounting changed or was recorded incorrectly.

**Other examples**
- Predicting house prices from area and number of bedrooms, as in the notebook example.

## 4. Worked example: monthly revenue from four drivers

The data is `sap_revenue_multivariable.csv`: 36 months (2023–2025) for company code 1000. The independent variables are `Sales_Orders`, `Marketing_Spend_USD`, `Avg_Discount_Pct`, and `Working_Days`. The dependent variable is `Net_Revenue_USD`.

### 4.1 Checking the relationships first

Before fitting, look at the correlations:
- `Sales_Orders` has the strongest link to revenue (correlation about **0.86**).
- `Avg_Discount_Pct` is negatively related to revenue (about **−0.59**).
- `Marketing_Spend_USD` is moderately positive (about **0.53**).
- The inputs are only weakly related to each other. The largest is between orders and discount (about **−0.49**), and the variance inflation factors (VIF) are all below **1.4**, so multicollinearity is not a concern.

### 4.2 scikit-learn (same style as the notebook)

```python
import pandas as pd
from sklearn.linear_model import LinearRegression

df = pd.read_csv("sap_revenue_multivariable.csv")
features = ["Sales_Orders", "Marketing_Spend_USD", "Avg_Discount_Pct", "Working_Days"]

model = LinearRegression()
model.fit(df[features], df["Net_Revenue_USD"])

print(model.coef_, model.intercept_)
test = pd.DataFrame([[280, 50000, 5, 22], [200, 30000, 10, 21]], columns=features)
print(model.predict(test))
```

**Results:**

| Term | Coefficient |
|---|---|
| Sales_Orders | 1,418.84 |
| Marketing_Spend_USD | 2.80 |
| Avg_Discount_Pct | −9,350.67 |
| Working_Days | 5,437.51 |
| Intercept | 74,527.76 |

- **R²:** 0.974
- **Mean absolute error:** about 12,535
- **Predictions:** about **$684,493** for 280 orders, $50,000 marketing, 5% discount, and 22 working days. About **$462,868** for 200 orders, $30,000 marketing, 10% discount, and 21 working days.

### 4.3 statsmodels (full statistical output)

```python
import pandas as pd
import statsmodels.api as sm

df = pd.read_csv("sap_revenue_multivariable.csv")
features = ["Sales_Orders", "Marketing_Spend_USD", "Avg_Discount_Pct", "Working_Days"]

X = sm.add_constant(df[features])
ols = sm.OLS(df["Net_Revenue_USD"], X).fit()
print(ols.summary())
```

**Key results:**

| Term | Coefficient | Std error | p-value | 95% CI |
|---|---|---|---|---|
| Intercept | 74,527.76 | 65,600 | 0.265 | −59,300 to 208,000 |
| Sales_Orders | 1,418.84 | 69.39 | 0.000 | 1,277 to 1,560 |
| Marketing_Spend_USD | 2.80 | 0.18 | 0.000 | 2.43 to 3.16 |
| Avg_Discount_Pct | −9,350.67 | 1,180.49 | 0.000 | −11,800 to −6,943 |
| Working_Days | 5,437.51 | 2,671.06 | 0.050 | −10 to 10,900 |

- **Adjusted R²:** 0.971. This penalises extra variables, so it confirms that the four drivers add real explanatory power.
- **Significance:** Sales_Orders, Marketing_Spend_USD, and Avg_Discount_Pct are clearly significant. Working_Days is borderline (p ≈ 0.050), so its effect is uncertain.
- **Intercept:** not significant. It is a mathematical anchor, and a month with no orders and no spend has no real meaning.
- **Warning on condition number:** the large value (1.26e+06) comes from the very different scales of the inputs (dollars vs counts), not from multicollinearity. The VIFs confirm this.

### 4.4 Comparing the two outputs

Both libraries give identical coefficients, R², and predictions. Use **scikit-learn** to make predictions and build pipelines. Use **statsmodels** to explain the model, with standard errors, p-values, and confidence intervals.

**Compared with the built-in values:** the sample was generated with effects of about 1,500 per order, 2.5 per marketing dollar, −9,000 per discount point, and 6,000 per working day. The fitted values are close, which shows that the method recovers the pattern, but they are not exact because of random noise.

## 5. Cautions

- **Association, not causation:** the coefficients show association while holding other inputs fixed. They do not prove that discounts cause revenue to fall.
- **Linearity:** check that each relationship is roughly a straight line.
- **Omitted variables:** an important driver left out can bias the other coefficients.
- **Scale:** standardise variables before comparing coefficient sizes directly.
- **Sample size:** 36 months is adequate for four variables, but more data gives steadier estimates.
- **Extrapolation:** predictions outside the observed range of inputs are unreliable.

## One-sentence summary

Multiple linear regression predicts an outcome from several inputs with y = b₀ + b₁x₁ + … + bₖxₖ, and in audit it helps build expectations from several drivers and identify which ones explain the reported figures.
