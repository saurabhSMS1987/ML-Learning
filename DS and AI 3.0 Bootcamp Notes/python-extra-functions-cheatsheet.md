# Python Functions Cheatsheet

> An extra exercise for the DS and AI Bootcamp: every function idea in plain words, with a short code snippet for each. Builds on Day 6 (functions), Day 7 (arguments, `*args`, `**kwargs`) and Day 9 (variable scope).

## 1. What is a function?

A **function** is a named, reusable recipe. You write the steps once, then "call" it by name whenever you need it, instead of copying the same code again and again.

Think of a coffee machine: you put things in (beans, water), it does its job, and gives you something back (coffee).

## 2. `def` and `return`

- `def` creates the function.
- `return` hands a result back to whoever called it, and **stops the function right there**.

```python
def add_gst(price):
    total = price * 1.18
    return total

bill = add_gst(500)
print(bill)
```

```
590.0
```

A function with no `return` gives back `None`:

```python
def greet(name):
    print("Hello,", name)

result = greet("Asha")
print(result)
```

```
Hello, Asha
None
```

`return` ends the function early. Anything after it is skipped:

```python
def check_age(age):
    if age < 18:
        return "Minor"
    return "Adult"          # only reached if age >= 18

print(check_age(15))
print(check_age(30))
```

```
Minor
Adult
```

**`print` vs `return`:** `print` only shows a value on screen. `return` gives the value back so you can store it and use it later. Inside functions, you almost always want `return`.

## 3. Parameters vs arguments

| Word | Plain meaning | Where |
| --- | --- | --- |
| **Parameter** | The empty slot (placeholder name). | In the `def` line. |
| **Argument** | The real value you put in the slot. | In the call. |

```python
def area(length, width):      # length, width = parameters
    return length * width

print(area(5, 3))             # 5, 3 = arguments
```

```
15
```

## 4. Positional arguments

Values are matched to parameters **by position**: first to first, second to second. Order matters.

```python
def transfer(sender, receiver, amount):
    return f"{sender} sent ₹{amount} to {receiver}"

print(transfer("Ravi", "Meena", 1000))
print(transfer("Meena", "Ravi", 1000))   # swapped order, different meaning
```

```
Ravi sent ₹1000 to Meena
Meena sent ₹1000 to Ravi
```

## 5. Keyword arguments

Name the parameter in the call (`name=value`). Now the order doesn't matter, and the call is easier to read.

```python
def transfer(sender, receiver, amount):
    return f"{sender} sent ₹{amount} to {receiver}"

print(transfer(amount=1000, receiver="Meena", sender="Ravi"))
```

```
Ravi sent ₹1000 to Meena
```

You can mix them, but **positional ones must come first**:

```python
print(transfer("Ravi", amount=500, receiver="Meena"))   # OK
# transfer(sender="Ravi", "Meena", 500)  -> SyntaxError: positional argument follows keyword argument
```

```
Ravi sent ₹500 to Meena
```

## 6. Default values

Give a parameter a fallback value. If the caller skips it, the default is used.

```python
def order_coffee(size, sugar=1, milk="regular"):
    return f"{size} coffee, {sugar} sugar, {milk} milk"

print(order_coffee("Large"))
print(order_coffee("Small", sugar=0))
print(order_coffee("Medium", 2, "oat"))
```

```
Large coffee, 1 sugar, regular milk
Small coffee, 0 sugar, regular milk
Medium coffee, 2 sugar, oat milk
```

Rule: parameters **with** defaults go **after** those without.

```python
# def order_coffee(sugar=1, size):   -> SyntaxError: parameter without a default follows parameter with a default
```

## 7. `*args`: any number of positional values

`*args` collects all extra positional values into a **tuple**. Use it when you don't know how many values will come.

```python
def cart_total(*prices):
    print("Got:", prices)
    return sum(prices)

print(cart_total(199, 49, 350))
print(cart_total(10))
print(cart_total())
```

```
Got: (199, 49, 350)
598
Got: (10,)
10
Got: ()
0
```

The name `args` is just a habit. The `*` is what matters.

## 8. `**kwargs`: any number of named values

`**kwargs` collects all extra keyword arguments into a **dictionary**.

```python
def create_profile(name, **details):
    print("Name:", name)
    for key, value in details.items():
        print(f"  {key}: {value}")

create_profile("Asha", age=28, city="Pune", job="Data Analyst")
```

```
Name: Asha
  age: 28
  city: Pune
  job: Data Analyst
```

## 9. Argument order (the full rule)

When you mix everything, the `def` line must follow this order:

```
def f(positional, default=value, *args, keyword_only, **kwargs)
```

```python
def log_event(level, source="app", *messages, user, **extra):
    print("level:", level)
    print("source:", source)
    print("messages:", messages)
    print("user:", user)
    print("extra:", extra)

log_event("ERROR", "payments", "Card declined", "Retry failed",
          user="ravi01", order_id=991, amount=1499)
```

```
level: ERROR
source: payments
messages: ('Card declined', 'Retry failed')
user: ravi01
extra: {'order_id': 991, 'amount': 1499}
```

Anything after `*args` (like `user` above) is **keyword-only**: it must be passed as `user=...`.

### Bonus: `/` and `*` markers

- Everything **before `/`** must be passed by position.
- Everything **after a bare `*`** must be passed by keyword.

```python
def emi(principal, /, rate, *, years):
    monthly_rate = rate / 12 / 100
    months = years * 12
    return round(principal * monthly_rate * (1 + monthly_rate) ** months
                 / ((1 + monthly_rate) ** months - 1))

print(emi(500000, 9, years=5))
print(emi(500000, rate=9, years=5))
# emi(principal=500000, rate=9, years=5)  -> TypeError (principal is positional-only)
# emi(500000, 9, 5)                       -> TypeError (years is keyword-only)
```

```
10379
10379
```

## 10. Unpacking when you call: `*` and `**`

The same stars work the other way: they **spread** a list or dict into separate arguments.

```python
def ship(name, city, pincode):
    return f"Shipping to {name}, {city} - {pincode}"

address_list = ["Meena", "Chennai", 600001]
address_dict = {"name": "Ravi", "city": "Delhi", "pincode": 110001}

print(ship(*address_list))     # spreads the list by position
print(ship(**address_dict))    # spreads the dict by keyword
```

```
Shipping to Meena, Chennai - 600001
Shipping to Ravi, Delhi - 110001
```

## 11. Returning multiple values

Separate them with commas. Python packs them into a **tuple**, and you can unpack them straight into variables.

```python
def marks_summary(marks):
    return min(marks), max(marks), sum(marks) / len(marks)

result = marks_summary([72, 88, 95, 60])
print(result)

lowest, highest, average = marks_summary([72, 88, 95, 60])
print(lowest, highest, average)
```

```
(60, 95, 78.75)
60 95 78.75
```

Don't need one of them? Use `_` as a "throwaway" name:

```python
_, top, _ = marks_summary([72, 88, 95, 60])
print(top)
```

```
95
```

## 12. Variable scope: who can see what

**Scope** = where a variable "lives" and can be used.

| Scope | Plain meaning |
| --- | --- |
| **Local** | Made inside a function. Only that function sees it. Gone when the function ends. |
| **Enclosing** | Made in an outer function, seen by an inner function. |
| **Global** | Made at the top of the file. Seen everywhere. |
| **Built-in** | Python's own names like `print`, `len`. |

Python searches in that order: **L → E → G → B** (the "LEGB rule").

```python
company = "Acme"                  # global

def show():
    team = "Data"                 # local
    print(company, team)          # can read the global

show()
try:
    print(team)
except NameError as e:
    print("Error:", e)
```

```
Acme Data
Error: name 'team' is not defined
```

### `global`: change a top-level variable from inside a function

Reading a global is fine. **Changing** it needs `global`, otherwise Python thinks you mean a new local variable.

```python
visitors = 0

def broken_visit():
    visitors = visitors + 1       # Python treats visitors as local here

try:
    broken_visit()
except UnboundLocalError as e:
    print("Error:", e)

def new_visit():
    global visitors
    visitors = visitors + 1

new_visit()
new_visit()
print(visitors)
```

```
Error: cannot access local variable 'visitors' where it is not associated with a value
2
```

### `nonlocal`: change the outer function's variable

Same idea, one level up: an inner function changing a variable of the function around it.

```python
def make_counter():
    count = 0
    def click():
        nonlocal count
        count += 1
        return count
    return click

counter = make_counter()
print(counter(), counter(), counter())
```

```
1 2 3
```

Tip: use `global` rarely. Passing values in and returning them out is cleaner and easier to test.

## 13. Docstrings: built-in instructions

A **docstring** is a string written as the first line inside a function. It explains what the function does. `help()` and editors (like VS Code or Jupyter's Shift+Tab) show it.

```python
def bmi(weight_kg, height_m):
    """Return Body Mass Index, rounded to 1 decimal.

    weight_kg: weight in kilograms
    height_m:  height in metres
    """
    return round(weight_kg / height_m ** 2, 1)

print(bmi(70, 1.75))
print(bmi.__doc__.splitlines()[0])
```

```
22.9
Return Body Mass Index, rounded to 1 decimal.
```

## 14. Type hints: labels for expected types

Type hints say what types a function **expects** and **returns**. They are notes for humans and tools. **Python does not enforce them.**

```python
def apply_discount(price: float, percent: int = 10) -> float:
    return price - price * percent / 100

print(apply_discount(1000.0, 20))
print(apply_discount.__annotations__)
```

```
800.0
{'price': <class 'float'>, 'percent': <class 'int'>, 'return': <class 'float'>}
```

More hint shapes you'll see in data science code:

```python
def average(scores: list[float]) -> float:
    return sum(scores) / len(scores)

def find_user(user_id: int) -> dict | None:      # "a dict, or None"
    users = {1: {"name": "Asha"}}
    return users.get(user_id)

print(average([80.0, 90.0]))
print(find_user(1), find_user(2))
```

```
85.0
{'name': 'Asha'} None
```

## 15. `lambda`: a tiny one-line function

`lambda` makes a small function without a name, for quick one-off jobs. It can hold only **one expression**, and that expression is returned automatically.

```python
square = lambda x: x ** 2
print(square(6))

# same as:
def square(x):
    return x ** 2
```

```
36
```

Where it really shines is as an input to other functions:

```python
products = [("Laptop", 55000), ("Mouse", 499), ("Phone", 18000)]

print(sorted(products, key=lambda p: p[1]))                  # sort by price
print(list(filter(lambda p: p[1] > 1000, products)))          # keep costly ones
print(list(map(lambda p: (p[0], p[1] * 1.18), products[:1]))) # add GST
```

```
[('Mouse', 499), ('Phone', 18000), ('Laptop', 55000)]
[('Laptop', 55000), ('Phone', 18000)]
[('Laptop', 64900.0)]
```

You'll use this a lot in pandas, for example `df["price"].apply(lambda x: x * 1.18)`.

Rule of thumb: if it needs more than one line or a name you'll reuse, write a normal `def`.

## 16. Functions are objects too

In Python a function is a value, just like a number or a list. You can store it in a variable, put it in a dict, pass it in, or return it.

Store it and call it by another name (note: **no brackets** = the function itself, **brackets** = run it):

```python
def shout(text):
    return text.upper() + "!"

yell = shout
print(yell("sale today"))
print(shout)            # the function itself, not its result
```

```
SALE TODAY!
<function shout at 0x...>
```

(The `0x...` part is a memory address and will be different on your computer.)

Pass a function into another function:

```python
def to_inr(usd):
    return usd * 83

def to_eur(usd):
    return usd * 0.92

def convert_all(amounts, converter):
    return [round(converter(a), 2) for a in amounts]

print(convert_all([10, 25], to_inr))
print(convert_all([10, 25], to_eur))
```

```
[830, 2075]
[9.2, 23.0]
```

Pick a function from a dictionary (a neat replacement for long `if/elif` chains):

```python
operations = {
    "add": lambda a, b: a + b,
    "sub": lambda a, b: a - b,
    "mul": lambda a, b: a * b,
}
print(operations["mul"](6, 7))
```

```
42
```

Return a function from a function (a **closure**: the inner function remembers the outer values):

```python
def make_tax(rate):
    def apply(price):
        return price + price * rate
    return apply

gst_18 = make_tax(0.18)
gst_5 = make_tax(0.05)
print(gst_18(100), gst_5(100))
```

```
118.0 105.0
```

### Decorators (a quick peek)

A **decorator** wraps a function to add extra behaviour, without changing its code. `@name` above a `def` is the shortcut.

```python
def log_call(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__} with {args}")
        return func(*args, **kwargs)
    return wrapper

@log_call
def add(a, b):
    return a + b

print(add(2, 3))
```

```
Calling add with (2, 3)
5
```

## 17. Recursion: a function that calls itself

A recursive function solves a big problem by calling itself on a smaller piece. It always needs a **base case** (when to stop), or it runs forever.

```python
def factorial(n):
    if n <= 1:              # base case
        return 1
    return n * factorial(n - 1)

print(factorial(5))         # 5 * 4 * 3 * 2 * 1
```

```
120
```

A real-world use: walking a nested folder or menu structure.

```python
folders = {
    "Projects": {
        "Bootcamp": {"day1.md": None, "day2.md": None},
        "resume.pdf": None,
    }
}

def count_files(tree):
    total = 0
    for name, inside in tree.items():
        if inside is None:              # a file
            total += 1
        else:                           # a folder: look inside it
            total += count_files(inside)
    return total

print(count_files(folders))
```

```
3
```

No base case means Python gives up after about 1000 calls:

```python
def forever(n):
    return forever(n + 1)

try:
    forever(1)
except RecursionError as e:
    print("Error:", e)
```

```
Error: maximum recursion depth exceeded
```

## 18. Common gotchas

### Gotcha 1: a list or dict as a default value

The default is created **once**, when the function is defined, and then **shared by every call**.

```python
def add_item(item, cart=[]):        # bad
    cart.append(item)
    return cart

print(add_item("milk"))
print(add_item("bread"))            # surprise: milk is still there
```

```
['milk']
['milk', 'bread']
```

Fix: use `None` as the default and make a fresh list inside.

```python
def add_item(item, cart=None):      # good
    if cart is None:
        cart = []
    cart.append(item)
    return cart

print(add_item("milk"))
print(add_item("bread"))
```

```
['milk']
['bread']
```

### Gotcha 2: forgetting the brackets

```python
def get_discount():
    return 15

print(get_discount() + 5)       # called: 20
try:
    print(get_discount + 5)     # not called: it's the function itself
except TypeError as e:
    print("Error:", e)
```

```
20
Error: unsupported operand type(s) for +: 'function' and 'int'
```

### Gotcha 3: using `print` instead of `return`

```python
def total_print(a, b):
    print(a + b)

def total_return(a, b):
    return a + b

x = total_print(2, 3)       # shows 5, but x gets None
y = total_return(2, 3)
print(x, y)
```

```
5
None 5
```

### Gotcha 4: the function changes your list

Lists and dicts are passed **by reference**: the function gets the same object, not a copy.

```python
def apply_bonus(salaries):
    for i in range(len(salaries)):
        salaries[i] += 5000

team = [40000, 50000]
apply_bonus(team)
print(team)                    # the original list changed
```

```
[45000, 55000]
```

If you don't want that, work on a copy (`salaries = salaries.copy()`) or return a new list.

### Gotcha 5: code after `return` never runs

```python
def login(ok):
    if ok:
        return "Welcome"
        print("This line never prints")
    return "Denied"

print(login(True))
```

```
Welcome
```

### Gotcha 6: naming a variable after a built-in

```python
list_backup = list
list = [1, 2, 3]                # hides Python's own list()
try:
    list("abc")
except TypeError as e:
    print("Error:", e)
list = list_backup              # put it back
print(list("abc"))
```

```
Error: 'list' object is not callable
['a', 'b', 'c']
```

Avoid names like `list`, `dict`, `str`, `sum`, `max`, `input` for your own variables.

### Gotcha 7: lambdas in a loop remember the variable, not the value

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])            # all see the final i

funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])            # default captures each value
```

```
[2, 2, 2]
[0, 1, 2]
```

## 19. Quick reference

| Concept | Syntax | Plain meaning |
| --- | --- | --- |
| Define | `def name(params):` | Create a function. |
| Return | `return value` | Send a result back and stop. |
| Positional | `f(1, 2)` | Matched by order. |
| Keyword | `f(a=1, b=2)` | Matched by name. |
| Default | `def f(a, b=10)` | Fallback if skipped. |
| `*args` | `def f(*args)` | Extra positional values → tuple. |
| `**kwargs` | `def f(**kwargs)` | Extra keyword values → dict. |
| Positional-only | `def f(a, /)` | Must pass `a` by position. |
| Keyword-only | `def f(*, a)` | Must pass `a=...`. |
| Unpack list | `f(*my_list)` | Spread list into arguments. |
| Unpack dict | `f(**my_dict)` | Spread dict into keyword arguments. |
| Multiple returns | `return a, b` | Returns a tuple. |
| `global` | `global x` | Change a top-level variable. |
| `nonlocal` | `nonlocal x` | Change the outer function's variable. |
| Docstring | `"""Explains it."""` | Built-in help text. |
| Type hints | `def f(x: int) -> str:` | Expected types (not enforced). |
| Lambda | `lambda x: x * 2` | Tiny one-line function. |
| Decorator | `@wrapper` | Add behaviour around a function. |
| Recursion | function calls itself | Needs a base case. |

## 20. Interview one-liners

- **Parameter vs argument?** Parameter is the name in `def`; argument is the value you pass in the call.
- **`print` vs `return`?** `print` shows a value; `return` hands it back so it can be used.
- **What does a function return with no `return`?** `None`.
- **`*args` vs `**kwargs`?** `*args` gathers extra positional values into a tuple; `**kwargs` gathers extra keyword values into a dict.
- **Correct order in `def`?** Positional, defaults, `*args`, keyword-only, `**kwargs`.
- **What is LEGB?** The order Python searches for a name: Local, Enclosing, Global, Built-in.
- **`global` vs `nonlocal`?** `global` changes a top-level variable; `nonlocal` changes a variable in the enclosing function.
- **Lambda vs `def`?** Lambda is a one-expression, nameless function for quick use; `def` is for anything bigger or reused.
- **Why avoid mutable default arguments?** The default is created once and shared between calls; use `None` instead.
- **Are type hints enforced?** No, Python ignores them at runtime. Tools like mypy check them.
- **What is a closure?** An inner function that remembers variables from the outer function after it has finished.
- **What does a recursive function need?** A base case to stop, and each call must move closer to it.
- **Are arguments passed by value or reference?** By object reference: changing a list inside a function changes the original; reassigning a name does not.
