# Chain Rule

## 1. What is the chain rule?

The chain rule is a shortcut for finding the derivative of one function inside another. It tells you how a change flows through a chain of steps.

If y depends on u, and u depends on x, then the total rate of change of y with respect to x is the rate of change of y with respect to u, multiplied by the rate of change of u with respect to x.

**In symbols:** if y = f(g(x)), then

**dy/dx = f′(g(x)) · g′(x)**

Think of gears in a bicycle. One turn of the pedals turns the front gear, which turns the back wheel. The overall speed multiplies the two gear effects together.

**Real-world example:** A car's fuel use depends on distance, and distance depends on time. To find how fast fuel is used per minute, multiply the fuel use per kilometre by the speed in kilometres per minute.

## 2. Composite Function

A composite function is a function built by putting one function inside another. The output of the inner function becomes the input of the outer function.

For example, f(g(x)) = sin(x²):
- The **inner** function is g(x) = x²
- The **outer** function is f(u) = sin(u)

You can read the composite left to right as a sequence of steps: square x first, then take the sine of the result.

**Real-world example:** A shop's total cost depends on the number of items, and the number of items depends on the budget. Cost is a composite of the two.

**Derivative example:** d/dx sin(x²) = 2x · cos(x²). The derivative of the outer part, cos, is applied to the inner expression, and then multiplied by the derivative of the inner part, 2x.

## 3. How It Is Used in Data Science

Machine learning models are composite functions. A prediction is built in steps, such as multiplying inputs by weights, adding a bias, and passing the result through another function. To train the model, we need the derivative of the cost with respect to each weight. The chain rule makes that possible.

**Example: simple linear regression**

Take a prediction ŷ = w·x + b and a squared-error cost L = (y − ŷ)².

To find how the cost changes with the weight w, apply the chain rule through ŷ:

**dL/dw = dL/dŷ · dŷ/dw = −2(y − ŷ) · x**

This is the exact quantity gradient descent uses to adjust w in each epoch.

**Why it matters in data science**
- **Gradient descent:** the chain rule gives the gradient of the cost for each parameter, which is how models learn.
- **Neural networks:** backpropagation is the chain rule applied repeatedly, layer by layer, from the output back to the inputs.
- **Feature transformations:** when a model uses a transformed input, such as log(price), the chain rule shows how the output responds to the original variable.

**Real-world example:** A loan model converts income into a risk score, and then converts the score into a probability. Changing income affects the probability through both steps, and the chain rule measures that combined effect.

**Python (only for checking the example):**

```python
import sympy as sp

x = sp.symbols("x")
print(sp.diff(sp.sin(x**2), x))   # 2*x*cos(x**2)
```

## One-sentence summary

The chain rule gives the derivative of a composite function by multiplying the derivatives of its steps, and data science relies on it to compute how each model weight affects the cost during training.

## Sources
- Math is Fun, *Derivative Rules*: https://www.mathsisfun.com/calculus/derivatives-rules.html
