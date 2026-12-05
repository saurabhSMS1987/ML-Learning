# Classification vs Regression in Machine Learning (Audit Context)

## 1. ML Training

Training is the stage where a model learns from historical data. You give it past examples with known answers, and it adjusts itself until its predictions match those answers as closely as possible.

**Audit example:** Feed the model 50,000 past journal entries, each marked "error" or "clean" after the audit was completed. The model learns which features (amount, posting time, user, account) go with errors.

## 2. ML Inference

Inference is the stage where the trained model is used on new data it has never seen. No more learning happens; the model just makes a prediction.

**Audit example:** This year's journal entries arrive. The trained model scores each one, and the high-risk entries go to the audit team for review.

## 3. Model

A model is the learned pattern produced by training. It is the thing that takes inputs and returns a prediction.

**Audit example:** A model that takes an entry's amount, timing, and user, and outputs a risk score between 0 and 1.

## 4. Classification

Classification predicts a **category** (a label or class). The output is one of a fixed set of options.

### 4.1 Binary Classification

Two possible outcomes, such as yes/no, true/false, or fraud/not fraud.

**Audit example:** For each journal entry, predict **"misstatement" or "no misstatement."**

### 4.2 Multiclass Classification

More than two possible outcomes, where each item belongs to exactly one category.

**Audit example:** Classify each bank transaction into one of several categories, such as "payroll," "supplier payment," "tax," "customer receipt," or "intercompany," so the auditor can check each group against the right evidence.

## 5. Regression

Regression predicts a **number** (a continuous value) rather than a category.

### 5.1 Stock Price Prediction (Linear Regression)

Linear regression finds a straight-line relationship between inputs and a numeric output. For example, it might estimate a stock's price from interest rates, earnings, and market index movement.

**Audit example:** Stock prices are not normally an audit balance, but the same idea applies to valuing investments. An auditor can use a linear regression of revenue against economic indicators to estimate expected revenue, then compare it with the reported figure. A large gap is a signal to investigate.

### 5.2 Salary Prediction (Regression)

Regression predicts a salary amount from factors such as years of experience, role, and location.

**Audit example:** Predict the expected payroll cost for each employee grade. If an employee's recorded salary is far above the predicted range, it may indicate a payroll error or a ghost employee, and it is worth checking.

## 6. Classification vs Regression in ML

| | Classification | Regression |
|---|---|---|
| **Question it answers** | *Which category?* | *How much or how many?* |
| **Output** | A label (e.g., "fraud" or "not fraud") | A number (e.g., $48,250) |
| **Common algorithms** | Logistic regression, decision trees, random forest | Linear regression, decision trees, random forest |
| **Audit example** | Is this entry a misstatement? | What should the allowance for doubtful accounts be? |
| **How it is judged** | Accuracy, precision, recall | Error size, e.g., mean absolute error |

**Simple rule:** If the answer is a *category*, use classification. If the answer is a *number on a scale*, use regression.

**Note:** Logistic regression is named "regression" but is used for classification. Check the output type, not the name.

## One-sentence summary

Classification sorts items into categories, regression predicts amounts, and both are built during training and then applied to new data during inference.
