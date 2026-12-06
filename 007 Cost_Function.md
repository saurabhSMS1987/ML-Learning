# Cost Function in Machine Learning

## 1. Cost Function

A cost function is a single number that measures how wrong a model's predictions are. The training process tries to make this number as small as possible.

Think of it as a score where lower is better. A model that predicts well has a low cost, and one that predicts badly has a high cost.

**Real-world example:** A delivery app estimates arrival times. The cost function measures how far off those estimates are across thousands of deliveries, and the team adjusts the model until that gap shrinks.

## 2. Best Fit Line

For simple linear regression, the best fit line is the straight line that gives the lowest cost. Every other possible line would be a worse fit.

Imagine drawing a line through a scatter of points by eye. The best fit line is the one where the points sit closest to it overall.

**Real-world example:** Plotting a household's electricity use against the outside temperature. The best fit line shows the expected usage at each temperature.

## 3. Total Error

The error for one prediction is the gap between the actual value and the predicted value. The total error is all these gaps added together.

**Error = actual − predicted**

Positive and negative gaps can cancel out, so the raw total can look small even when predictions are poor. This is why methods like MAE and MSE turn each gap into a positive number first.

**Real-world example:** A weather app predicts five daily temperatures. If it is 2° too high on one day and 2° too low on another, the errors cancel, but the forecast is still wrong on both days.

## 4. Epoch

An epoch is one complete pass through the entire training dataset. Models usually need many epochs, because each pass lets the model adjust its line a little closer to the best fit.

**Real-world example:** Learning a language from a textbook. Reading the whole book once is one epoch. Reading it several times, and improving each time, is several epochs.

## 5. Mean Absolute Error (MAE)

MAE is the average of the absolute errors. It takes the size of each gap, ignores the sign, and then averages them.

**MAE = (1/n) × Σ |actual − predicted|**

MAE is easy to understand because it is in the same units as the target. An MAE of $5,000 means predictions are off by about $5,000 on average.

**Real-world example:** A property valuation model is off by $10,000, $5,000, and $15,000 on three homes. The MAE is $10,000, which tells buyers how far a typical estimate is from the sale price.

## 6. Mean Squared Error (MSE)

MSE is the average of the squared errors. Squaring makes every gap positive and punishes large errors much more heavily than small ones.

**MSE = (1/n) × Σ (actual − predicted)²**

Because of the squaring, MSE is in squared units, such as dollars squared, which is harder to read. Its main advantage is that it strongly penalises big misses, which is often what training needs.

**Real-world example:** A fraud model that is occasionally very wrong costs far more than one that is slightly off each time. MSE pushes the model to avoid those large misses.

## MAE vs MSE at a glance

| | MAE | MSE |
|---|---|---|
| **Calculation** | Average of absolute gaps | Average of squared gaps |
| **Units** | Same as the target | Squared units |
| **Large errors** | Treated proportionally | Penalised heavily |
| **Best when** | You want an easy-to-explain average miss | Big misses are especially costly |

## One-sentence summary

The cost function scores how wrong a model is, the best fit line is the one with the lowest score, and MAE and MSE are two common ways to measure the error that each training epoch tries to reduce.
