# Python Day 7: Function Arguments, *args, **kwargs, pip and the OS Library

> Study notes from the DS and AI Bootcamp, Python Day 7 class (Saturday, 3 Oct 2026). Follows [Day 6: while Loops and Functions](python-day-6-while-loops-functions.md).

## Overview

This class finished **functions**. It opened with a recap: the function syntax, the four kinds of function, **parameters vs arguments**, and a long look at **why `return` matters** (a messaging app, a payment app, a phone camera and a formula built from smaller functions). Then came **why we write functions at all** (the car factory), **empty functions with `pass`**, and the main topic of the day, **function arguments**: matching the number of arguments, **default arguments**, **`*args`**, **positional vs keyword arguments**, **`**kwargs`**, the order rules that tie them together, and how `print()` itself uses keyword arguments (`sep` and `end`). It closed with a flexible calculator that uses `*values` and `**action`.

The last part of the class started **libraries**: what a library is, **pip** and **PyPI**, and a first look at the **OS library** (`import os`, `os.listdir()`, `os.getcwd()`).

The agenda also listed **variable scope** and **file operations**. Neither was reached: the instructor moved variable scope to the next class, and the OS library and file operations will be covered in full then.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell or `.py` file and run it. Blocks that list folder contents show a sample output, because yours depends on your files.

## Contents

1. [Recap: function syntax and the four kinds of function](#1-recap-function-syntax-and-the-four-kinds-of-function)
2. [Parameters vs arguments](#2-parameters-vs-arguments)
3. [Why return? Real-world examples](#3-why-return-real-world-examples)
4. [Using returned values: the formula function](#4-using-returned-values-the-formula-function)
5. [Why write functions? The car factory](#5-why-write-functions-the-car-factory)
6. [Empty functions with pass](#6-empty-functions-with-pass)
7. [Function parameters: the number must match](#7-function-parameters-the-number-must-match)
8. [Default arguments](#8-default-arguments)
9. [Rule: non-default parameters come before default ones](#9-rule-non-default-parameters-come-before-default-ones)
10. [*args: any number of positional arguments](#10-args-any-number-of-positional-arguments)
11. [Mixing normal parameters with *args](#11-mixing-normal-parameters-with-args)
12. [Positional vs keyword arguments](#12-positional-vs-keyword-arguments)
13. [**kwargs: any number of keyword arguments](#13-kwargs-any-number-of-keyword-arguments)
14. [The full order and the errors it prevents](#14-the-full-order-and-the-errors-it-prevents)
15. [print() uses keyword arguments: sep, end, \n and \t](#15-print-uses-keyword-arguments-sep-end-n-and-t)
16. [A flexible calculator with *values and **action](#16-a-flexible-calculator-with-values-and-action)
17. [Libraries, pip and PyPI](#17-libraries-pip-and-pypi)
18. [The OS library: a first look](#18-the-os-library-a-first-look)
19. [Real-world applications](#19-real-world-applications)
20. [Important interview questions](#20-important-interview-questions)
21. [Q&A highlights](#21-qa-highlights)
22. [Key takeaways](#22-key-takeaways)

---

## 1. Recap: function syntax and the four kinds of function

A new analogy from class: a **variable** holds a **value**; a **function** holds **lines of code**. When you ask Python for the function (by calling it), it runs all those lines.

```text
def function_name(parameters):
    lines of code
```

- `def` starts the **definition** (also called the **declaration**).
- Defining only teaches Python the function. **Nothing runs** until you **call** it: `function_name()`.
- The body can be 1 line or 100 lines.

Recap of the robot analogy from [Day 6](python-day-6-while-loops-functions.md#8-create-an-add-function): parameters are the **hands**, the body does the work, `return` **throws the result back**. (Say "parameters", not "hands", in an interview.)

There are only **four combinations**:

| Kind | Inputs | Gives something back? | Example |
| --- | --- | --- | --- |
| Only body | none | no | `def add(): print(0)` |
| Body + return | none | yes | `def add(): return 0` |
| One or more input parameters | yes | no | `def add(a, b): print(a + b)` |
| Input parameters + return | yes | yes | `def add(a, b): return a + b` |

```python
def add_v1():
    print(0)

def add_v2():
    return 0

def add_v3(a, b):
    print(a + b)

def add_v4(a, b):
    return a + b          # Python works out a + b, then sends it back

add_v1()
print(add_v2())
add_v3(1, 2)
print(add_v4(1, 2))
```

```
0
0
3
3
```

Most real functions are the last two kinds, because we want them to be **dynamic**: do something based on what the user passes in.

## 2. Parameters vs arguments

- **Parameters** are **placeholders defined in the function declaration**: the `a` and `b` in `def add(a, b):`.
- **Arguments** are the **actual values passed** to those placeholders when you **call** the function: the `1` and `2` in `add(1, 2)`.

```python
def add(a, b):            # a, b are parameters
    return a + b

answer1 = add(1, 2)       # 1, 2 are arguments
print(answer1)
```

```
3
```

`add(1, 2)` returns `3`. If you do not catch it (`answer1 = ...`), the 3 is gone.

In practice people use the two words interchangeably and everyone understands. The precise difference: parameter in the definition, argument in the call.

## 3. Why return? Real-world examples

Question from class: *if we can `print` inside a function, why return at all?* Because **`print` is only for a human looking at a terminal**. Other code cannot use printed text. `return` hands the result to the code that called the function, so it can make the next decision.

**Sending a message.** `send_message(to, message)` has two parameters: who to send to, and what. Without `return`, the code runs and the message may go, but the app has no way to know whether it worked. If the function returns something (say `"sent"`), the app checks the result and shows the double tick.

```python
def send_message(to, message):
    # ... the real code that sends the message would go here ...
    return "sent"

status = send_message(140898, "hello")
if status == "sent":
    print("Show double tick")
```

```
Show double tick
```

**Sending money (Paytm, PayPal).** These apps do not hold your money; they ask your **bank** to send it. The bank knows whether the payment succeeded. If the bank's function only **printed** "success", the app would never see it, and would have to show "success" every time, even for failed payments. Apps like this can only be built because the bank's function **returns** success or failure.

```python
def bank_send_money(to, amount, balance):
    if amount <= balance:
        return "success"
    return "failed"

print("Notification:", bank_send_money(123, 100, balance=500))
print("Notification:", bank_send_money(123, 900, balance=500))
```

```
Notification: success
Notification: failed
```

**The phone camera.** The phone maker writes the camera code once (say 1,000 lines). The Camera app uses it, and so does WhatsApp. In WhatsApp, the photo appears straight away with a **send** button: the camera function **returned** the image to WhatsApp. If it only clicked the picture and returned nothing, WhatsApp would have nothing to show or send.

**The shutdown button.** Not every function needs `return`. A shutdown button needs no inputs and gives nothing back: press it, and it shuts down.

**Rule:** use `return` when **another piece of code needs the result**.

## 4. Using returned values: the formula function

Suppose a scientific calculation needs `a³ + b³` and then the **inverse** of that (`x⁻¹`, that is `1 / x`). Split it into small functions that each **return**:

```python
def cube_and_add(a, b):
    return a ** 3 + b ** 3        # ** is "to the power of"

def inverse(c):
    return c ** -1

def formula(a, b):
    answer = cube_and_add(a, b)
    result = inverse(answer)
    return result

print(formula(1, 2))
```

```
0.1111111111111111
```

`cube_and_add(1, 2)` is replaced by `9`, then `inverse(9)` by `0.111...`. That only works because each function **returns**.

All three versions below do the same thing:

```python
def cube_and_add(a, b):
    return a ** 3 + b ** 3

def inverse(c):
    return c ** -1

def formula(a, b):                      # catch each result in a variable
    answer = cube_and_add(a, b)
    result = inverse(answer)
    return result

def formula_v2(a, b):                   # pass one result straight into the next
    result = inverse(cube_and_add(a, b))
    return result

def formula_v3(a, b):                   # no variables at all
    return inverse(cube_and_add(a, b))

print(formula(1, 2), formula_v2(1, 2), formula_v3(1, 2))
print(formula_v3(100, 200))
```

```
0.1111111111111111 0.1111111111111111 0.1111111111111111
1.1111111111111111e-07
```

`e-07` is **scientific notation**: `1.11 × 10⁻⁷`, that is `0.000000111...`.

If `cube_and_add` only **printed**, it would hand back `None`, and `inverse(None)` fails. A print-only function is usable **alone**, but not as a building block:

```python
def cube_and_add_print(a, b):
    print(a ** 3 + b ** 3)

def inverse(c):
    return c ** -1

try:
    inverse(cube_and_add_print(1, 2))
except TypeError as e:
    print("TypeError:", e)
```

```
9
TypeError: unsupported operand type(s) for ** or pow(): 'NoneType' and 'int'
```

Also remember: after you change a function's code in a notebook, **re-run the cell with the `def`**, or Python keeps using the old version.

## 5. Why write functions? The car factory

Building a car: person A fits all four wheels, does the welding, fits the parts, in whatever order gets the job done.

A developer looks at that work and finds **reusable tasks**: "fit all wheels" becomes `def fit_all_wheels():` with every step written inside. This does not reduce person A's work: the same wheels still get fitted. But now persons B, C and D can call `fit_all_wheels()` **without knowing the exact steps**. The function is a robot holding the instructions.

**Write once, use always.** Python's developers spent days writing `print()`; we just call it.

**Practice habit (no fixed assignment):** whenever you write or see a long piece of code, split it into tasks and make each task a function, even if it takes longer. Functions, then classes and methods (OOP, coming soon) all build on this.

## 6. Empty functions with pass

In a real project, **planning and design come before code**. Example: your camera app from 2025 only takes photos; in 2026 you plan video. You decide that one file gets a `record` function, another a `stop` function, another landscape/portrait mode. You want the function names to exist, so other developers (or future you) know they must be written, but the code is not written yet.

An empty body is not allowed:

```text
def record():

IndentationError: expected an indented block after function definition on line 1
```

Writing `print()` or `return` inside as a filler is misleading: a new intern would think the function does something. Python's answer is **`pass`**:

```python
def record():
    pass

def stop():
    pass

record()           # runs, does nothing
print("record() returned:", record())
```

```
record() returned: None
```

**`pass` does nothing.** It is a placeholder that keeps the syntax valid. Its only use is to say "this exists, but is not written yet". The instructor will use it for assignments: "here is the function name, you write the code".

## 7. Function parameters: the number must match

```python
def add_v1():
    print("Addition function")

def add_v2(a):
    print(a + 10)

add_v1()           # 0 parameters, 0 arguments: fine
add_v2(10)         # 1 parameter, 1 argument: fine

for call in (lambda: add_v1(10), lambda: add_v2(10, 20), lambda: add_v2()):
    try:
        call()
    except TypeError as e:
        print("TypeError:", e)
```

```
Addition function
20
TypeError: add_v1() takes 0 positional arguments but 1 was given
TypeError: add_v2() takes 1 positional argument but 2 were given
TypeError: add_v2() missing 1 required positional argument: 'a'
```

(`lambda` is just a way to keep each bad call ready to run inside the loop; you do not need it yet.)

**A function accepts exactly the number of arguments in its definition.** A function with zero parameters is the hardest to misuse: there is nothing to get wrong.

## 8. Default arguments

Problem: the user forgets to pass a value, and we still want the function to work in some sensible default way.

Notice **where** the error comes from: `missing 1 required positional argument: 'a'` is raised at the **call**, before any line in the body runs. Setting `a = 0` inside the body cannot fix it. The fix goes in the **parameter itself**:

```python
def add(a=0):
    print("a is", a)
    print(a + 10)

add()          # nothing passed: a uses its default, 0
add(100)       # 100 passed: the default is ignored
```

```
a is 0
10
a is 100
110
```

**How Python handles `add()`:** Is there a function called `add`? Yes. Did the user pass anything? No. Does `a` have a default? Yes, `0`, so use it. Now `print(a + 10)` can run.

**How Python handles `add(100)`:** one argument, one parameter, so `a = 100`. The default is **only** used when nothing is passed.

`0` is a good default for addition because adding 0 changes nothing. The function is now **more robust**: less error-prone, and still correct.

A default can be any value, for example a string. A university assigns students to classes; if no class is given, the system puts the student in class A:

```python
def enroll_class(student, class_name="A"):
    print(student, "is enrolled in class", class_name)

enroll_class("Asha", "B")
enroll_class("Ravi", "C")
enroll_class("Meena")          # no class given: default behaviour
```

```
Asha is enrolled in class B
Ravi is enrolled in class C
Meena is enrolled in class A
```

That default behaviour does not come from Python; **the developer wrote it**. Built-ins work the same way: `print()` with no arguments works because its developers wrote what to do when nothing is passed.

You can give defaults to several parameters, whether or not the body uses them all:

```python
def add(a=0, b=0, c=0):
    return a + b

print(add(10, 20))
print(add(10))
print(add())
```

```
30
10
0
```

## 9. Rule: non-default parameters come before default ones

```text
def add(a=0, b):
    return a + b

SyntaxError: parameter without a default follows parameter with a default
```

Reading the error: "parameter without a default" is `b`; "parameter with a default" is `a`. In Python, **a default parameter cannot come before a non-default one**. Python refuses even to create the function.

**Why?** Values go in by position: the first value to the first parameter. With `def add(a=0, b)` and the call `add(10)`, should 10 go to `a` or to `b`? If it goes to `a`, `b` gets nothing. Python avoids the confusion by not allowing it.

Non-default first, then default, is fine: `add(10)` clearly means `a = 10`, `b` uses its default.

```python
def add(a, b=0):
    return a + b

print(add(10))
print(add(10, 5))
```

```
10
15
```

Everything in Python has a reason: its developers already tried these combinations.

## 10. *args: any number of positional arguments

Defaults solve "the user passed **nothing**". They do not solve "the user does not know **how many** values to pass": a function that takes three values breaks on two or four.

Could we pass a list? Partly, but the user has to build the list, and it might be empty or wrong. Better: let the function accept **any number of values**, so the call never fails. That is **`*args`**:

```python
def add(*values):
    print(type(values), values)

add()
add(1)
add(1, 2, 3)
add("hello", 1, 2, [5, 6])
```

```
<class 'tuple'> ()
<class 'tuple'> (1,)
<class 'tuple'> (1, 2, 3)
<class 'tuple'> ('hello', 1, 2, [5, 6])
```

- Write **one asterisk** followed by any variable name, with no space: `*values`. Tutorials and the industry call it `*args`, but the name is up to you.
- The asterisk goes **only in the definition**. Inside the body, use the name without it: `values`.
- **`*values` collects all the values into a tuple.** Always a tuple, never a list: that is how Python's developers built it. Think of the tuple as the bucket everything falls into.
- Why a tuple (which cannot be changed)? Arguments are **inputs**: you use them, you do not edit them, like a photo once it is clicked.

A tuple is iterable, so loop over it:

```python
def add_v3(*values):
    total = 0
    for i in values:
        total += i
    print(f"Sum of {values} is {total}")

add_v3()
add_v3(1)
add_v3(1, 2, 3)
add_v3(10, 20, 30, 40, 50)
```

```
Sum of () is 0
Sum of (1,) is 1
Sum of (1, 2, 3) is 6
Sum of (10, 20, 30, 40, 50) is 150
```

With no values the tuple is empty, the loop runs zero times, and nothing breaks. (The `f"..."` is an f-string from [Day 5](python-day-5-string-methods-fstrings-for-loops-range.md#12-string-formatting-concatenation-print-f-strings-format).)

**`print()` works this way.** You never tell `print` how many values you will pass. Internally it takes something like `*args`.

A function can have **only one** `*args`. Its job is to catch **all** remaining positional values, so a second one would never receive anything; Python does not allow it.

## 11. Mixing normal parameters with *args

```python
def add_v3(a, b, *values):
    print("a:", a)
    print("b:", b)
    print("values:", values)

add_v3(1, 2, 3, 4, 5, 6, 7, 8)
```

```
a: 1
b: 2
values: (3, 4, 5, 6, 7, 8)
```

**Dry run:** Is there a parameter for the first value? Yes, `a = 1`. For the second? Yes, `b = 2`. For the third? No named one left, so it goes into the tuple, and so does everything after it. **Matched values go to named parameters; whatever is left goes to `*values`.**

Avoid `def add(a, b=0, *values):`. It runs without error, but `b` can never actually use its default: as soon as there is a third value, the second one must go to `b`. You cannot control which value goes where, so the default is pointless. Python allows it; it is still not good code.

## 12. Positional vs keyword arguments

**Positional arguments** are matched by **position**: the first value to the first parameter, the second to the second.

**Keyword arguments** are matched by **name**: you write `name=value` in the call. Order no longer matters, but you must know the exact parameter names.

```python
def add_v4(a, b, c):
    print("a:", a, "b:", b, "c:", c)

add_v4(1, 2, 3)               # positional
add_v4(c=2, b=45, a=100)      # keyword: a gets 100 even though it is written last
add_v4(1, 2, c=4)             # positional first, then keyword
```

```
a: 1 b: 2 c: 3
a: 100 b: 45 c: 2
a: 1 b: 2 c: 4
```

**Keyword argument vs default argument** (a question from class): they look alike but are different.

| | Where `=` is written | Meaning |
| --- | --- | --- |
| Default argument | in the **definition**: `def add(a=0):` | "use this if nothing is passed" |
| Keyword argument | in the **call**: `add(a=10)` | "send this value to the parameter named `a`" |

### A parameter after *args must be passed by keyword

```python
def add_v4(a, b, *values, c):
    print("a:", a, "b:", b, "values:", values, "c:", c)

try:
    add_v4(1, 2, 3, 4, 5)
except TypeError as e:
    print("TypeError:", e)

add_v4(1, 2, 3, 4, 5, c=5)
```

```
TypeError: add_v4() missing 1 required keyword-only argument: 'c'
a: 1 b: 2 values: (3, 4, 5) c: 5
```

`*values` swallows **every** remaining positional value, so nothing positional can ever reach `c`. After `*args`, Python only looks for **keyword arguments**.

## 13. **kwargs: any number of keyword arguments

`*args` catches **extra positional** arguments. What about **extra keyword** arguments, ones the function has no parameter for? Without a catcher, you must know every keyword exactly:

```python
def add_v4(a, b, c):
    print(a, b, c)

try:
    add_v4(1, 2, c=3, batch="Ultimate Data Science 3.0")
except TypeError as e:
    print("TypeError:", e)
```

```
TypeError: add_v4() got an unexpected keyword argument 'batch'
```

**Two asterisks** fix this. `**new_value` collects the extra `key=value` pairs into a **dictionary**. The usual name is `**kwargs` (keyword arguments), but again the name is up to you.

| Syntax | Catches | Stored as |
| --- | --- | --- |
| `*values` (usually `*args`) | extra **positional** arguments | elements of a **tuple** |
| `**new_value` (usually `**kwargs`) | extra **keyword** arguments | key-value pairs of a **dictionary** |

```python
def add_v5(a, b, *values, **new_value):
    print("a:", a, "b:", b)
    print("values:", values)
    print("new_value:", new_value)

add_v5(1, 2, 3, 4, 5, 6, 7, 8)
print("---")
add_v5(1, 2, 3, 4, 5, 6, 7, 8, c=2, batch="Ultimate Data Science 3.0")
```

```
a: 1 b: 2
values: (3, 4, 5, 6, 7, 8)
new_value: {}
---
a: 1 b: 2
values: (3, 4, 5, 6, 7, 8)
new_value: {'c': 2, 'batch': 'Ultimate Data Science 3.0'}
```

**Dry run of the second call:**

| Argument | Positional or keyword? | Named parameter for it? | Goes to |
| --- | --- | --- | --- |
| `1` | positional | yes, `a` | `a` |
| `2` | positional | yes, `b` | `b` |
| `3` ... `8` | positional | no | the tuple `values` |
| `c=2` | keyword | no parameter called `c` | the dictionary `new_value`, key `'c'` |
| `batch=...` | keyword | no | the dictionary, key `'batch'` |

With no keyword arguments, the dictionary is simply empty.

## 14. The full order and the errors it prevents

The order in a definition:

```text
def f(normal, normal_with_default=0, *args, keyword_only, keyword_with_default=0, **kwargs):
```

1. normal parameters (non-default, then default)
2. `*args`, once
3. parameters after `*args`, which can only be passed by keyword (with or without defaults)
4. `**kwargs`, once, always **last**

And in a **call**: **positional arguments first, keyword arguments after**.

A "stable" function from class, combining everything:

```python
def add_v7(a, b, *values, c, d=0, **kwargs):
    print("a:", a, "b:", b, "values:", values)
    print("c:", c, "d:", d, "kwargs:", kwargs)

add_v7(1, 2, 3, 4, 5, c=10, batch="UDS")
```

```
a: 1 b: 2 values: (3, 4, 5)
c: 10 d: 0 kwargs: {'batch': 'UDS'}
```

### Errors to recognise

**Positional after keyword** is rejected before anything runs:

```text
add_v5(1, 2, 3, c=2, batch="UDS", 9)

SyntaxError: positional argument follows keyword argument
```

Once you start naming values, Python can no longer tell which position `9` belongs to.

**Nothing may come after `**kwargs`**, and you cannot have two `*args`. Both are a `SyntaxError` in the definition: a second catcher would never catch anything, so Python does not allow it.

**The same parameter twice:**

```python
def add_v7(a=0, b=0, *values):
    print(a, b, values)

try:
    add_v7(1, 2, a=2)
except TypeError as e:
    print("TypeError:", e)
```

```
TypeError: add_v7() got multiple values for argument 'a'
```

`1` already went to `a` by position, then `a=2` tries to fill it again.

**Do not name variables after Python's built-ins.** A student named a parameter `tuple`. It runs, but it hides the real `tuple` inside the function. Never use names like `tuple`, `list`, `print` or `type` for your own variables.

The instructor's advice: you do not need to memorise every permutation. Understand the reasons (match by position, then by name, then the catchers), and when unsure, **run the code and read the error**.

## 15. print() uses keyword arguments: sep, end, \n and \t

Now that keyword arguments make sense, look at `print` again.

### sep: the separator between values

```python
print(1, 2, 3, "hello")              # a space appears between values. Who adds it?
print(1, 2, 3, "hello", sep=" ")     # same output: sep=" " is the default
print(1, 2, 3, "hello", sep=",")
print(1, 2, 3, "hello", sep="#")
```

```
1 2 3 hello
1 2 3 hello
1,2,3,hello
1#2#3#hello
```

You never typed those spaces. `print` has a keyword argument **`sep`** whose default is `" "`. The separator goes **between the values of one `print` call**.

### end: what to print after the last value

In a text editor, to put the next word on a new line you press **Enter**. Who presses Enter for `print`? The **new line** character, written **`\n`** (backslash n). Every `print` adds `\n` at the end, so the cursor moves to the next line. That behaviour is the keyword argument **`end`**, whose default is `"\n"`:

```python
print("hello")
print("world", end="\n")    # same as the default: no change
print("one", end=" ")       # no new line: the next print continues here
print("two", end=",")
print("three")
```

```
hello
world
one two,three
```

### \n and \t inside a string

`\n` works inside any string. **`\t`** is a **tab**, the Tab key on your keyboard.

```python
print("hello\nworld")
print("hello\tworld")
print("hello", "world", sep=",", end="!\n")
print(1, 2, 3)
```

```
hello
world
hello	world
hello,world!
1 2 3
```

`print("hello", "world", sep=",", end="!\n")` uses **positional** arguments (the values) and **keyword** arguments (`sep`, `end`) in one call, exactly like the functions we wrote.

## 16. A flexible calculator with *values and **action

Where does all this flexibility help? A calculator that takes **any number of values** and **any actions** the caller asks for. The exact code was shared in the class zip; this version follows the same idea:

```python
def calculator(*values, **action):
    actions = list(action.keys())     # dict_keys turned into a plain list
    print("Values:", values, "| Actions:", actions)

    if "add" in actions:
        total = 0
        for v in values:
            total += v
        print("  add:", total)

    if "multiply" in actions:
        product = 1
        for v in values:
            product *= v
        print("  multiply:", product)

    if "subtract" in actions:
        result = values[0]
        for v in values[1:]:
            result -= v
        print("  subtract:", result)

calculator(10, 5, 2, add=True)
calculator(10, 5, 2, add=True, subtract=True)
calculator(2, 3, 4, multiply=True, power=True)   # power is unknown: ignored, no error
calculator(10, 5)                                # no action: nothing to do, no error
```

```
Values: (10, 5, 2) | Actions: ['add']
  add: 17
Values: (10, 5, 2) | Actions: ['add', 'subtract']
  add: 17
  subtract: 3
Values: (2, 3, 4) | Actions: ['multiply', 'power']
  multiply: 24
Values: (10, 5) | Actions: []
```

Points from class:

- **Separate `if`s, not `elif`.** With `elif`, only the first matching action would run. Separate `if`s let one call do several actions. (A good dry-run exercise: change them to `elif` and predict the output.)
- **`list(action.keys())`**: `.keys()` gives a `dict_keys` object, not a list ([Day 4](python-day-4-lists-dictionaries-sets-tuples.md)). Converting it to a list keeps the type predictable. `"add" in action.keys()` would also work.
- **Unknown keywords are caught, not crashed on.** `power=True` lands in the dictionary and is simply never used.
- People who know the function get the most out of it; people who do not still do not get an error. The code never breaks.

**Assignment:** dry-run this calculator yourself for each call, then try your own calls. Practise every `*args` / `**kwargs` combination from this class and read the errors.

---

## 17. Libraries, pip and PyPI

| Term | What it is | Analogy |
| --- | --- | --- |
| **PyPI** (pypi.org, the Python Package Index) | the online repository of Python software | the Play Store / App Store |
| **pip** | the installer that downloads from PyPI | the "Install" button |
| **library** (package) | a project on PyPI | an app |

On pypi.org you can search for a project, for example **LangChain**: the page shows the latest version, the release date and how to install it. `pip install langchain` installs the latest version. PyPI is only where projects are published; their development happens elsewhere.

```text
pip install langchain
```

### What is a library?

**Library = project = task-specific Python files** (one or more `.py` files) containing code someone else wrote for you to use. In the PyPI world, "project" and "library" mean the same thing; people say "library".

When you create an environment (with **uv**, a **venv** or **Conda**) you get Python, which runs `.py` files. Python also comes with some **default libraries** already installed. **`os`** is one of them, so you never need to install it.

Anyone can publish a library: if you write something other developers would find useful, you can upload it.

### Using a library: import

A fresh Python kernel knows its keywords and built-ins (`print`, `list`, `dict`...), but **not** your libraries:

```python
try:
    os.listdir()
except NameError as e:
    print("NameError:", e)
```

```
NameError: name 'os' is not defined
```

Two steps for any library:

1. It must be **installed** in your environment (`os` always is).
2. You must **import** it in your file: `import os`.

`import os` makes Python **link** the library's `.py` files to your current file. You use the developers' code without writing or copying it, the same way you call a function you defined earlier.

### Why Python for data science

The libraries this course will use:

| Library | Used for |
| --- | --- |
| pandas | data analysis |
| Matplotlib | data visualisation |
| scikit-learn | machine learning |
| PyTorch | deep learning |

Each is a large collection of **functions**. Without functions, none of this would exist. A big reason Python dominates data science, machine learning and agentic AI is this **rich ecosystem of libraries** built by a large community. You still need programming: libraries give you functions; you combine them into something useful.

With functions done, **the basic phase of programming is complete**.

## 18. The OS library: a first look

**`os`** lets your code **talk to the operating system**: list what is in a folder, move between folders, read files, and so on. Things you would otherwise do by double-clicking in a file explorer or typing in a terminal.

```python
import os

print(os.getcwd())      # get current working directory: where am I?
print(os.listdir())     # list everything in the current folder
```

Sample output, for a notebook in a folder called `03-10-2026` that holds one file:

```
C:\Users\you\Bootcamp\03-10-2026
['day7.ipynb']
```

In class, the folder held only the notebook. After creating a few more files (even an empty `a.mp3`), running `os.listdir()` again listed all of them.

`os.listdir()` also accepts a **path**, to list a different folder:

```python
import os

print(os.listdir("C:\\"))      # on Windows; on Mac or Linux try os.listdir("/")
```

Sample output (Windows):

```
['$Recycle.Bin', 'Program Files', 'Program Files (x86)', 'ProgramData', 'Users', 'Windows', ...]
```

It even shows hidden items: everything a terminal would show, from code.

Only this introduction was covered. **Next class:** the OS library properly (which parts you actually need for coding; you never learn a whole library), variable scope, and file operations.

---

## 19. Real-world applications

| Concept | Where it is used |
| --- | --- |
| `return` | Payment apps getting success/failure from the bank; WhatsApp receiving the photo from the camera function; any function whose result feeds the next step. |
| Small functions chained together | Scientific formulas, data pipelines (load, clean, transform, save), each step a function returning its result. |
| `pass` | Planning a feature before coding it: function names in place for the team; assignment templates. |
| Default arguments | Settings with sensible defaults: `print`'s `sep=" "` and `end="\n"`, a default class or role for new users, default page size in an app. |
| Keyword arguments | Calling functions with many options clearly: `print(..., sep=",")`, and almost every pandas / Matplotlib / scikit-learn function. |
| `*args` | Functions that take any number of inputs: `print()`, `max()`, `min()`, a sum or average function. |
| `**kwargs` | Passing optional settings or extra fields: API request options, configuration, plotting styles, user profile fields. |
| `sep`, `end`, `\n`, `\t` | Formatting terminal output, writing CSV-style lines, progress bars on one line. |
| pip / PyPI | Installing pandas, scikit-learn, LangChain and every other library a project needs. |
| `os` | Listing data files in a folder, building file paths, checking where a script is running, automating file organisation. |

## 20. Important interview questions

**1. What is the difference between a parameter and an argument?**
A parameter is a placeholder in the function definition (`def add(a, b)`). An argument is the actual value passed in the call (`add(1, 2)`).

**2. Why use `return` instead of `print` inside a function?**
`print` only displays text for a human. `return` hands the value back to the calling code, so it can be stored, checked or passed to another function. A function without `return` gives back `None`.

**3. What does `pass` do?**
Nothing. It is a placeholder that makes an empty block syntactically valid, used for functions (or loops, `if`s) that will be written later.

**4. What is a default argument? Give an example.**
A parameter with a value in the definition, used when the caller passes nothing: `def greet(name="Guest")`. `greet()` uses `"Guest"`; `greet("Asha")` uses `"Asha"`.

**5. Why is `def f(a=0, b):` invalid?**
A parameter without a default cannot follow one with a default. With `f(10)`, Python could not tell whether 10 is for `a` or `b`. Error: `SyntaxError: parameter without a default follows parameter with a default`.

**6. What are `*args` and `**kwargs`?**
`*args` collects any number of extra positional arguments into a **tuple**. `**kwargs` collects any number of extra keyword arguments into a **dictionary**. The names are conventions; the asterisks are what matter.

**7. What is the difference between positional and keyword arguments?**
Positional arguments are matched by order. Keyword arguments are matched by name (`f(c=3)`), so order does not matter, but you must know the parameter names.

**8. What is the difference between a keyword argument and a default argument?**
A default is written in the **definition** (`def f(a=0)`); a keyword argument is written in the **call** (`f(a=5)`).

**9. What is the correct order of parameters in a definition?**
Normal parameters, default parameters, `*args`, keyword-only parameters, `**kwargs`. In a call: positional arguments before keyword arguments.

**10. What does this print?**

```python
def f(a, b, *args, **kwargs):
    print(a, b, args, kwargs)

f(1, 2, 3, 4, x=5)
```

```
1 2 (3, 4) {'x': 5}
```

**11. Why must a parameter after `*args` be passed by keyword?**
`*args` takes every remaining positional value, so nothing positional can reach a parameter after it.

**12. What do `sep` and `end` do in `print()`?**
`sep` is placed between values (default `" "`); `end` is printed after the last value (default `"\n"`, a new line).

**13. Write a function that returns the average of any number of values.**

```python
def average(*values):
    if len(values) == 0:
        return 0
    total = 0
    for v in values:
        total += v
    return total / len(values)

print(average(10, 20, 30))   # 20.0
print(average())             # 0
```

**14. What is the difference between pip and PyPI?**
PyPI is the online index where Python packages are published. pip is the tool that downloads and installs them from PyPI.

**15. What is a library? How do you use one?**
A collection of task-specific Python files written by other developers. Install it (if it is not built in) with `pip install name`, then `import name` in your file.

**16. What do `os.getcwd()` and `os.listdir()` return?**
`os.getcwd()` returns the current working directory as a string. `os.listdir()` returns a list of the names in the current folder, or in the path you pass.

## 21. Q&A highlights

**If I change `a` and `b` (or the formula) inside the function, is it reflected?** Yes, but in a notebook you must **re-run the cell with the `def`** first; otherwise Python still uses the old version.

**Can we store the answer in a variable instead of returning it?** A variable inside the function is lost when the function ends. To use the answer outside, `return` it and **catch** it: `answer = formula(1, 2)`, or pass the call straight into another function.

**Is `*values` a pointer?** No. A variable already refers to a value in memory ([Day 1](python-day-1-variables-memory-operators.md)). `*values` just collects the values into a tuple.

**Why a tuple and not a list for `*args`?** That is how Python's developers built it, and you cannot change it. Arguments are inputs: you use them, you are not expected to modify them.

**Can I pass a list or a tuple as one of the `*args` values?** Yes. It becomes one element of the tuple (a tuple can hold a tuple or a list). But then a sum loop would fail, because you cannot add a list to a number.

**Can a function have two `*args`?** No. The first one already catches every extra positional value, so a second would be useless; Python does not allow it.

**Can `*values` be a dictionary?** No. One asterisk is always a tuple. Two asterisks (`**kwargs`) are a dictionary.

**Is a keyword argument the same as a default argument?** No. Default: value written in the definition. Keyword: value sent by name in the call.

**Must I name them `args` and `kwargs`?** No. Those are the conventions you will see everywhere, but any valid name works after the asterisks.

**How do I restrict the type of a parameter?** Later. For now you can check the type inside the function with an `if`.

**Can you show a function written in one file and imported into another?** Later in the course.

**C also has functions and libraries; why is Python used for data science?** C has libraries, but not the data-science ecosystem. Python itself is written in C, and heavy libraries like PyTorch are written in C/C++ for speed, while you use them from Python.

**Which is better for a beginner?** The instructor's advice: do not look for "beginner" versions. Learn what the industry uses, and go deep on everything you touch.

**Where do we submit assignments?** Nowhere. Do them for yourself and check them with ChatGPT or similar.

---

## 22. Key takeaways

1. A function holds lines of code the way a variable holds a value. `def` defines it; nothing runs until you call it.
2. There are four kinds of function: only body, body + return, parameters, parameters + return. Most useful functions take parameters.
3. **Parameters** are placeholders in the definition; **arguments** are the values passed in the call.
4. `print` is for humans; `return` is for code. Use `return` whenever other code needs the result (payment status, a photo, a step in a formula).
5. Functions that return can be chained: `inverse(cube_and_add(a, b))`. Print-only functions cannot.
6. Split long code into task-sized functions: write once, use always.
7. `pass` keeps an empty function valid: a placeholder for code still to be written.
8. A function needs exactly as many arguments as it has (non-default) parameters, or you get a `TypeError`.
9. **Default arguments** (`def f(a=0)`) are used only when nothing is passed. Non-default parameters must come before default ones.
10. **`*args`** catches any number of extra positional arguments as a **tuple**; **`**kwargs`** catches extra keyword arguments as a **dictionary**. Only one of each, and the names are up to you.
11. **Positional** arguments match by order; **keyword** arguments match by name. In a call, positional comes first.
12. Parameters after `*args` can only be passed by keyword. `**kwargs` is always last.
13. `print` itself uses these ideas: `*args` for the values, keyword arguments `sep` (default `" "`) and `end` (default `"\n"`). `\n` is a new line, `\t` is a tab.
14. **PyPI** is the store, **pip** is the installer, a **library** is a project of task-specific `.py` files. Install it, then `import` it.
15. `os` comes with Python and lets code work with the operating system: `os.getcwd()` (where am I?) and `os.listdir()` (what is here?).

**Before the next class:** dry-run every function from this class, especially the calculator (section 16), and try your own combinations of defaults, `*args`, keyword arguments and `**kwargs`; read each error and work out why. Practise turning long code into functions. Revise f-strings and dictionary `.keys()`. Next class: variable scope, the OS library in detail and file operations; OOP follows soon, and it is much easier if functions are solid.
