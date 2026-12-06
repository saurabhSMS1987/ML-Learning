# Linear Regression on Healthcare Insurance Data

This exercise follows the same steps as the weather assignment solution, applied to a synthetic healthcare insurance dataset. The goal is to predict annual insurance charges from patient characteristics.

**Files**
- `insurance_data.csv`: 60 synthetic patient records
- `healthcare_insurance_regression.py`: the code for both tasks

## Dataset

| Column | Description |
|---|---|
| `patient_id` | Patient identifier |
| `age` | Age in years |
| `bmi` | Body mass index |
| `prior_claims` | Number of prior insurance claims |
| `annual_charges_usd` | Annual charges in USD (target variable) |

## Steps

1. Import the data into `df`.
2. Display the number of rows and columns (60 × 5).
3. Display the first few rows.
4. **Task 1:** fit a single-variable model using `age` to predict `annual_charges_usd`.
5. Print the coefficient and intercept.
6. Predict charges for ages 25, 40, and 60.
7. **Task 2:** fit a multiple-variable model using `age`, `bmi`, and `prior_claims`.
8. Print the coefficients and intercept.
9. Predict charges for three patient profiles.

## Results

| Model | Coefficients | R² |
|---|---|---|
| Single variable (age) | $204.05 per year of age | 0.609 |
| Multiple variables | age $194.73, BMI $232.68, prior claims $1,342.45 | 0.834 |

**Predictions**

| Model | Profile | Predicted charges |
|---|---|---|
| Single variable | Age 25 | $16,407.35 |
| Single variable | Age 40 | $19,468.03 |
| Single variable | Age 60 | $23,548.93 |
| Multiple variables | Age 25, BMI 22.0, 0 prior claims | $13,540.12 |
| Multiple variables | Age 40, BMI 30.5, 1 prior claim | $19,781.23 |
| Multiple variables | Age 60, BMI 35.0, 3 prior claims | $27,407.71 |

## Code

```python
import warnings
warnings.filterwarnings("ignore")

import pandas as pd
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score

# ---- Step 1: Import the data ----
df = pd.read_csv("insurance_data.csv")

# ---- Step 2: Number of rows and columns ----
print("Number of rows and columns:", df.shape)

# ---- Step 3: First few rows ----
print("First few rows of the dataset:")
print(df.head())

# ---- Task 1, Step 4: single variable (age) -> annual charges ----
model_single = LinearRegression()
model_single.fit(df[["age"]], df["annual_charges_usd"])

# ---- Task 1, Step 5: coefficient and intercept ----
print("\nSingle-variable coefficient:", model_single.coef_)
print("Single-variable intercept:", model_single.intercept_)
print("Single-variable R2:", round(r2_score(df["annual_charges_usd"], model_single.predict(df[["age"]])), 4))

# ---- Task 1, Step 6: predict for ages 25, 40, 60 ----
ages = pd.DataFrame({"age": [25, 40, 60]})
for age, charge in zip(ages["age"], model_single.predict(ages)):
    print(f"Predicted annual charges for age {age}: ${charge:,.2f}")

# ---- Task 2, Step 1: multiple variables ----
features = ["age", "bmi", "prior_claims"]
model_multi = LinearRegression()
model_multi.fit(df[features], df["annual_charges_usd"])

# ---- Task 2, Step 2: coefficients and intercept ----
print("\nMultiple-variable coefficients:", model_multi.coef_)
print("Multiple-variable intercept:", model_multi.intercept_)
print("Multiple-variable R2:", round(r2_score(df["annual_charges_usd"], model_multi.predict(df[features])), 4))

# ---- Task 2, Step 3: predict for three patient profiles ----
test_patients = pd.DataFrame({
    "age": [25, 40, 60],
    "bmi": [22.0, 30.5, 35.0],
    "prior_claims": [0, 1, 3],
})
for (_, p), charge in zip(test_patients.iterrows(), model_multi.predict(test_patients)):
    print(f"Age {int(p.age)}, BMI {p.bmi}, prior claims {int(p.prior_claims)}: ${charge:,.2f}")
```

## Key Takeaways

1. **Inspect the data first.** Check the shape and the first rows before modelling.
2. **A single variable is easy to read but limited.** The age coefficient is the change in charges per year of age, but it ignores other drivers, so the fit is weaker (R² of 0.61).
3. **Relevant variables improve the model.** Adding BMI and prior claims raises R² to 0.83 and gives more realistic predictions for higher-risk patients.
4. **Coefficients assume other inputs are held constant.** Check that the signs and sizes match domain knowledge. Here, more claims should mean higher charges, and the model shows that.
5. **Be careful with extrapolation.** Predictions outside the observed range, such as age 80 or BMI 50, are unreliable.
6. **Test on unseen data.** This example reports fit on the training data. Use a held-out test set or cross-validation before relying on predictions for pricing.
7. **The data is synthetic.** It illustrates the method and should not be used for real insurance decisions.
