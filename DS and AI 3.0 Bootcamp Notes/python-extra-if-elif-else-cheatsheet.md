# Python if / elif / else Cheatsheet

> An extra exercise for the DS and AI Bootcamp: every decision-making idea in plain words, with a short code snippet and its output for each. Builds on Day 3 (`if`-`else`), Day 1 (operators) and Day 4 (lists, dicts, sets).

## 1. What is an `if` statement?

An `if` statement lets your program **make a decision**: "if this is true, do that".

Think of a traffic signal: "if the light is green, go. Otherwise, stop."

| Keyword | Plain meaning |
| --- | --- |
| `if` | "If this is True, do this." |
| `elif` | "Otherwise, if **this other thing** is True, do this." (short for *else if*) |
| `else` | "If nothing above was True, do this." |

Every condition boils down to `True` or `False`. Python runs the block under the **first** condition that is True and skips the rest.

## 2. Plain `if`

If the condition is True, the indented block runs. If False, Python simply skips it.

```python
temperature = 38

if temperature > 37.5:
    print("You have a fever")

print("Check-up done")
```

```
You have a fever
Check-up done
```

- The line ends with a **colon** `:`.
- The lines **inside** the `if` are indented (4 spaces). `print("Check-up done")` is not indented, so it always runs.

## 3. `if` - `else`: two roads

`else` is the "otherwise" road. Exactly **one** of the two blocks runs, never both, never neither.

```python
balance = 500
price = 799

if balance >= price:
    print("Payment successful")
else:
    print("Insufficient balance")
```

```
Insufficient balance
```

`else` has **no condition**. It just catches everything the `if` didn't.

## 4. `if` - `elif` - `else`: many roads

Use `elif` when there are more than two choices. Python checks from **top to bottom** and stops at the first True one.

```python
marks = 72

if marks >= 90:
    grade = "A"
elif marks >= 75:
    grade = "B"
elif marks >= 60:
    grade = "C"
elif marks >= 40:
    grade = "D"
else:
    grade = "F"

print("Grade:", grade)
```

```
Grade: C
```

- You can have **as many** `elif`s as you like.
- `else` at the end is **optional**. Without it, it's possible that nothing runs.

```python
day = "Sunday"

if day == "Saturday":
    print("Half day")
elif day == "Sunday":
    print("Holiday")
```

```
Holiday
```

## 5. Order of `elif` checks matters

Because Python stops at the **first** True condition, put the **strictest** check first.

Wrong order (every high score gets caught by the first check):

```python
marks = 95

if marks >= 40:
    print("Pass")
elif marks >= 90:
    print("Distinction")      # never reached!
```

```
Pass
```

Right order (strictest first):

```python
marks = 95

if marks >= 90:
    print("Distinction")
elif marks >= 40:
    print("Pass")
```

```
Distinction
```

`elif` vs many separate `if`s: separate `if`s are **all** checked, so more than one can run.

```python
amount = 6000

print("With elif:")
if amount > 5000:
    print("  Free delivery")
elif amount > 1000:
    print("  10% off")

print("With separate ifs:")
if amount > 5000:
    print("  Free delivery")
if amount > 1000:
    print("  10% off")
```

```
With elif:
  Free delivery
With separate ifs:
  Free delivery
  10% off
```

Use `elif` when only **one** outcome should happen. Use separate `if`s when **several** can apply.

## 6. Comparison operators

These compare two values and give back `True` or `False`.

| Operator | Plain meaning | Example | Result |
| --- | --- | --- | --- |
| `==` | equal to | `5 == 5` | `True` |
| `!=` | not equal to | `5 != 3` | `True` |
| `>` | greater than | `7 > 9` | `False` |
| `<` | less than | `2 < 3` | `True` |
| `>=` | greater than or equal | `18 >= 18` | `True` |
| `<=` | less than or equal | `4 <= 3` | `False` |

```python
age = 18
print(age == 18)
print(age != 18)
print(age >= 18)
print(age < 18)
print("apple" == "Apple")     # case matters
```

```
True
False
True
False
False
```

`=` **stores** a value; `==` **compares** two values. Mixing them up is the #1 beginner error (see section 15).

## 7. Logical operators: `and`, `or`, `not`

Combine several conditions into one.

| Operator | True when... | Real-world |
| --- | --- | --- |
| `and` | **both** sides are True | "Have ticket **and** ID" |
| `or` | **at least one** side is True | "Pay by cash **or** card" |
| `not` | flips True to False and back | "**not** raining" |

```python
has_ticket = True
has_id = False

if has_ticket and has_id:
    print("Enter the stadium")
else:
    print("Entry denied")

is_weekend = True
is_holiday = False
if is_weekend or is_holiday:
    print("No office today")

raining = False
if not raining:
    print("Go for a walk")
```

```
Entry denied
No office today
Go for a walk
```

Truth table in one go:

```python
for a in [True, False]:
    for b in [True, False]:
        print(a, b, "| and:", a and b, "| or:", a or b)
```

```
True True | and: True | or: True
True False | and: False | or: True
False True | and: False | or: True
False False | and: False | or: False
```

**Order of priority:** `not` first, then `and`, then `or`. Use brackets to make your meaning clear.

```python
age = 70
is_student = False
is_member = False

print(age > 60 or is_student and is_member)      # and runs first
print((age > 60 or is_student) and is_member)    # brackets change it
```

```
True
False
```

**Short-circuit:** Python stops as soon as it knows the answer. With `and`, if the left side is False, the right side is never checked. This protects you from errors:

```python
total = 0
count = 0

if count != 0 and total / count > 50:     # division never happens
    print("High average")
else:
    print("No data yet")
```

```
No data yet
```

## 8. Chained comparisons

Python lets you write a range check the way you'd say it in maths.

```python
age = 25

if 18 <= age <= 60:          # same as: age >= 18 and age <= 60
    print("Working age")

bmi = 31.2
if bmi < 18.5:
    print("Underweight")
elif 18.5 <= bmi < 25:
    print("Normal")
elif 25 <= bmi < 30:
    print("Overweight")
else:
    print("Obese")
```

```
Working age
Obese
```

## 9. Truthy and falsy values

`if` doesn't need a `True`/`False`. Any value works: Python asks "is this empty or zero?"

**Falsy** (treated as False): `False`, `None`, `0`, `0.0`, `""` (empty string), `[]`, `{}`, `()`, `set()`.
**Truthy**: everything else, including `"0"`, `" "`, `[0]` and `-1`.

```python
values = [0, 1, -5, "", "hi", " ", "0", [], [0], {}, None, 0.0]
for v in values:
    print(repr(v), "->", bool(v))
```

```
0 -> False
1 -> True
-5 -> True
'' -> False
'hi' -> True
' ' -> True
'0' -> True
[] -> False
[0] -> True
{} -> False
None -> False
0.0 -> False
```

Real-world use: check for empty input or an empty cart without writing `len(...) == 0`.

```python
cart = []
username = ""

if not cart:
    print("Your cart is empty")

if username:
    print("Welcome,", username)
else:
    print("Please enter your name")
```

```
Your cart is empty
Please enter your name
```

## 10. Membership checks: `in` / `not in`

`in` asks "is this item inside that collection?" Works on strings, lists, tuples, sets and dict **keys**.

```python
allowed_cities = ["Pune", "Mumbai", "Delhi"]
city = "Chennai"

if city in allowed_cities:
    print("We deliver to", city)
else:
    print("Sorry, no delivery to", city)

email = "asha@gmail"
if "@" in email and ".com" not in email:
    print("Email looks incomplete")

stock = {"apple": 50, "mango": 0}
print("apple" in stock)      # checks keys
print(50 in stock)           # values are NOT checked
print(50 in stock.values())  # check values like this
```

```
Sorry, no delivery to Chennai
Email looks incomplete
True
False
True
```

A neat replacement for long `or` chains:

```python
fruit = "mango"

# long way
if fruit == "apple" or fruit == "mango" or fruit == "banana":
    print("In season")

# short way
if fruit in ("apple", "mango", "banana"):
    print("In season")
```

```
In season
In season
```

## 11. Identity checks: `is` / `is not`

`is` asks "are these the **same object** in memory?", not "do they look the same?" (that's `==`). Use `is` mainly for `None`.

```python
discount = None

if discount is None:
    print("No discount applied")

a = [1, 2, 3]
b = [1, 2, 3]
c = a

print(a == b)    # same contents
print(a is b)    # different boxes in memory
print(a is c)    # c points to the same box as a
```

```
No discount applied
True
False
True
```

Rule of thumb: `is None` / `is not None`; `==` for everything else.

## 12. Nested `if`: a decision inside a decision

Put an `if` inside another `if` when the second question only makes sense after the first one passes.

```python
has_card = True
pin_correct = True
balance = 3000
withdraw = 5000

if has_card:
    if pin_correct:
        if balance >= withdraw:
            print("Collect your cash")
        else:
            print("Insufficient funds")
    else:
        print("Wrong PIN")
else:
    print("Insert your card")
```

```
Insufficient funds
```

Deep nesting is hard to read. Often you can flatten it with `and` or `elif`:

```python
has_card = True
pin_correct = True
balance = 3000
withdraw = 5000

if not has_card:
    print("Insert your card")
elif not pin_correct:
    print("Wrong PIN")
elif balance < withdraw:
    print("Insufficient funds")
else:
    print("Collect your cash")
```

```
Insufficient funds
```

## 13. One-line `if` (ternary / conditional expression)

When you just want to pick **one of two values**, write it in one line:
`value_if_true if condition else value_if_false`

```python
age = 16
status = "Adult" if age >= 18 else "Minor"
print(status)

stock = 0
print("In stock" if stock > 0 else "Out of stock")

price = 1200
shipping = 0 if price >= 999 else 49
print("Shipping:", shipping)
```

```
Minor
Out of stock
Shipping: 0
```

- The `else` part is **required** in a one-liner.
- Keep it for simple choices. For three or more outcomes, use a normal `if-elif-else`; nested ternaries are hard to read.

A short `if` body can also sit on the same line (fine, but not common style):

```python
x = 5
if x > 0: print("positive")
```

```
positive
```

## 14. `match` - `case` (Python 3.10+)

`match` compares one value against several **fixed options**. Think of it as a tidy menu instead of a long `elif` ladder of `==` checks.

```python
def order_status(code):
    match code:
        case "P":
            return "Placed"
        case "S":
            return "Shipped"
        case "D" | "DL":                # either one
            return "Delivered"
        case _:                         # _ means "anything else", like else
            return "Unknown code"

print(order_status("S"))
print(order_status("DL"))
print(order_status("X"))
```

```
Shipped
Delivered
Unknown code
```

`case` can also carry a condition with `if` (called a *guard*):

```python
temp = 42
match temp:
    case t if t >= 40:
        print("Heatwave alert")
    case t if t >= 30:
        print("Hot day")
    case _:
        print("Pleasant")
```

```
Heatwave alert
```

For bootcamp work, `if-elif-else` is the everyday tool. `match` is a nice-to-know.

## 15. Indentation rules

Python uses **indentation** (spaces at the start of a line) to know what's inside the `if`. Other languages use `{ }`; Python uses spaces.

- Use **4 spaces** per level (Jupyter and VS Code do this when you press Tab).
- Every line in the same block must line up exactly.
- `if`, `elif` and `else` of the same group line up with each other.
- An empty block is an error; use `pass` as a placeholder.

```python
score = 80
if score > 50:
    print("Line 1 inside if")
    print("Line 2 inside if")
print("Outside: always runs")

if score > 90:
    pass                 # TODO: decide later
else:
    print("Not above 90")
```

```
Line 1 inside if
Line 2 inside if
Outside: always runs
Not above 90
```

What a bad indent looks like:

```python
code = """
if True:
print("no indent")
"""
try:
    exec(code)
except IndentationError as e:
    print("IndentationError:", e.msg)
```

```
IndentationError: expected an indented block after 'if' statement on line 2
```

## 16. Common mistakes

### Mistake 1: `=` instead of `==`

```python
code = "x = 5\nif x = 5:\n    print('five')"
try:
    exec(code)
except SyntaxError as e:
    print("SyntaxError:", e.msg)
```

```
SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?
```

Fix: `if x == 5:`

### Mistake 2: forgetting the colon

```python
try:
    exec("if True\n    print('hi')")
except SyntaxError as e:
    print("SyntaxError:", e.msg)
```

```
SyntaxError: expected ':'
```

### Mistake 3: `or` with a bare value

`if city == "Pune" or "Mumbai"` is **always True**, because `"Mumbai"` on its own is a truthy string.

```python
city = "Delhi"

if city == "Pune" or "Mumbai":
    print("Wrong: this always runs")

if city == "Pune" or city == "Mumbai":
    print("Right: this won't print")
else:
    print("Right: Delhi is not Pune or Mumbai")
```

```
Wrong: this always runs
Right: Delhi is not Pune or Mumbai
```

Even better: `if city in ("Pune", "Mumbai"):`

### Mistake 4: comparing a string from `input()` to a number

`input()` always returns a string, so `"18" >= 18` fails. Convert first.

```python
age = "18"            # pretend this came from input()
try:
    if age >= 18:
        print("Adult")
except TypeError as e:
    print("TypeError:", e)

if int(age) >= 18:
    print("Adult")
```

```
TypeError: '>=' not supported between instances of 'str' and 'int'
Adult
```

### Mistake 5: case-sensitive text checks

```python
answer = "YES"

if answer == "yes":
    print("Matched")
else:
    print("No match: 'YES' is not 'yes'")

if answer.lower() == "yes":
    print("Matched after .lower()")
```

```
No match: 'YES' is not 'yes'
Matched after .lower()
```

### Mistake 6: `elif` / `else` without an `if`, or `else` with a condition

```python
for bad in ["else x > 5:\n    pass", "elif True:\n    pass"]:
    try:
        exec(bad)
    except SyntaxError as e:
        print("SyntaxError:", e.msg)
```

```
SyntaxError: invalid syntax
SyntaxError: invalid syntax
```

`else` never takes a condition, and `elif`/`else` must follow an `if`.

### Mistake 7: comparing floats with `==`

```python
total = 0.1 + 0.2
print(total)

if total == 0.3:
    print("Equal")
else:
    print("Not equal!")

if round(total, 2) == 0.3:
    print("Equal after rounding")
```

```
0.30000000000000004
Not equal!
Equal after rounding
```

## 17. Quick reference

| Concept | Syntax | Plain meaning |
| --- | --- | --- |
| If | `if cond:` | Run block when True. |
| If-else | `if cond: ... else: ...` | One of two blocks runs. |
| Elif ladder | `if ... elif ... elif ... else` | First True wins, rest skipped. |
| Nested if | `if a:` then `if b:` inside | Second check only after the first passes. |
| Equal / not equal | `==`, `!=` | Compare values. |
| Bigger / smaller | `>`, `<`, `>=`, `<=` | Compare sizes. |
| Both | `a and b` | True only if both are True. |
| Either | `a or b` | True if at least one is True. |
| Flip | `not a` | Opposite of `a`. |
| Range check | `18 <= age <= 60` | Chained comparison. |
| Inside? | `x in items`, `x not in items` | Membership. |
| None check | `x is None`, `x is not None` | Identity. |
| Empty check | `if not my_list:` | Empty means falsy. |
| One-liner | `a if cond else b` | Pick one of two values. |
| Placeholder | `pass` | Empty block. |
| Match | `match x: case 1: ... case _: ...` | Compare one value to fixed options. |

## 18. Interview one-liners

- **What does `elif` stand for?** "else if". It checks a new condition only if all earlier ones were False.
- **How many `elif`s can you have?** As many as you need. `else` is optional and at most one.
- **`if-elif` vs several `if`s?** With `elif`, at most one block runs; separate `if`s are all checked, so many can run.
- **Does `else` take a condition?** No. It catches everything not matched above.
- **`=` vs `==`?** `=` assigns a value; `==` compares two values.
- **`==` vs `is`?** `==` checks equal values; `is` checks the same object in memory. Use `is` for `None`.
- **Which values are falsy?** `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `()`, `set()`. Everything else is truthy.
- **Order of `not`, `and`, `or`?** `not` first, then `and`, then `or`.
- **What is short-circuit evaluation?** `and` stops at the first False, `or` stops at the first True, so the right side may never run.
- **What is the ternary operator in Python?** `a if condition else b`.
- **Why does `x == "a" or "b"` always pass?** `"b"` alone is truthy. Write `x in ("a", "b")`.
- **What does `in` check on a dictionary?** Its keys, not its values.
- **Why does the order of `elif` matter?** Python stops at the first True condition, so put the strictest check first.
- **How does Python know what's inside an `if`?** Indentation, usually 4 spaces.
- **What is `match-case`?** Python 3.10+ way to compare one value against fixed patterns; `case _` is the default.
