# Derivatives and Partial Derivatives

## 1. Slope Calculation

Slope measures how steeply a line rises or falls. It is the change in the output divided by the change in the input.

**Slope = Δy / Δx** (rise over run)

For two points, (1, 2) and (3, 8):

**Slope = (8 − 2) / (3 − 1) = 6 / 2 = 3**

For every 1 unit moved to the right, the line goes up 3 units.

**Real-world example:** A road that rises 30 metres over 1,000 metres has a slope of 30 / 1,000 = 0.03, or a 3% grade.

## 2. Derivative Function

A straight line has the same slope everywhere. Most curves do not. The derivative is a function that gives the slope at any point on a curve.

To find it, shrink the distance between two points toward zero, so the average slope becomes the slope at a single point. The derivative of f(x) is written f′(x), and it is the slope of the curve at each value of x.

For example, the derivative of f(x) = x² is f′(x) = 2x. At x = 3, the slope is 6.

**Real-world example:** If distance travelled is a function of time, its derivative is speed. Speed tells you how fast distance changes at any moment, not just on average over a trip.

## 3. Derivative Rules

Using the limit method every time is slow, so these rules give shortcuts. They are taken from the Math is Fun derivative rules page.

| Rule | Formula | Example |
|---|---|---|
| **Power rule** | d/dx (xⁿ) = n·xⁿ⁻¹ | d/dx (x³) = 3x² |
| **Constant multiple** | d/dx (c·f) = c·f′ | d/dx (5x³) = 15x² |
| **Sum rule** | (f + g)′ = f′ + g′ | d/dx (x² + x³) = 2x + 3x² |
| **Difference rule** | (f − g)′ = f′ − g′ | d/dv (v³ − v⁴) = 3v² − 4v³ |
| **Product rule** | (f·g)′ = f·g′ + f′·g | d/dx (cos x · sin x) = cos²x − sin²x |
| **Quotient rule** | (f/g)′ = (f′·g − f·g′) / g² | Use when one function divides another |
| **Chain rule** | (f(g(x)))′ = f′(g(x)) · g′(x) | d/dx (sin x²) = 2x · cos x² |

**Key point:** the derivative of the product of two functions is not simply the product of their derivatives. Use the product rule.

## 4. Difference Between Slope and Derivative

| | Slope | Derivative |
|---|---|---|
| **Describes** | A straight line | A curve, at any point |
| **Value** | One fixed number | A function, which can change with x |
| **How it is found** | Δy / Δx between two points | Limit of Δy / Δx as Δx shrinks to zero |
| **Question it answers** | How steep is this line? | How steep is this curve right here? |

**Simple rule:** slope is the steepness of a line between two points, and the derivative is the steepness of a curve at one point.

## 5. Partial Derivative

A partial derivative applies when a function has several inputs. It measures how the output changes when one input changes and all the other inputs are held fixed.

For f(x, y) = x²y:
- **∂f/∂x = 2xy** (treat y as a constant)
- **∂f/∂y = x²** (treat x as a constant)

The symbol ∂ (the "partial" sign) reminds you that only one input is moving.

**Real-world example:** A house price depends on area and bedrooms:

**Price = 100 × area + 20,000 × bedrooms**

- ∂Price/∂area = 100: each extra square foot adds $100, with bedrooms unchanged.
- ∂Price/∂bedrooms = 20,000: each extra bedroom adds $20,000, with area unchanged.

This is the same idea used in machine learning. The gradient descent process in training uses partial derivatives of the cost function with respect to each model coefficient, to decide how to adjust each one.

**Python (only for checking the example):**

```python
import sympy as sp

x, y = sp.symbols("x y")
f = x**2 * y

print(sp.diff(f, x))   # 2*x*y
print(sp.diff(f, y))   # x**2
```

## One-sentence summary

Slope measures steepness between two points, the derivative gives the slope of a curve at any point using rules such as the power, product, and chain rules, and a partial derivative measures how the output changes with one input while holding the others fixed.

## Sources
- Math is Fun, *Derivatives Introduction*: https://www.mathsisfun.com/calculus/derivatives-introduction.html
- Math is Fun, *Derivative Rules*: https://www.mathsisfun.com/calculus/derivatives-rules.html
