# Python Day 6: while Loops and Functions

> Study notes from the DS and AI Bootcamp, Python Day 6 class (Wednesday, 30 Sep 2026). Follows [Day 5: String Methods, f-strings, for Loops and range()](python-day-5-string-methods-fstrings-for-loops-range.md).

## Overview

This class had two halves. The first finished **loops** with the **`while` loop**: what it is and how its condition works, a recap of the `for` loop with a list, a `while` loop that counts like `range()`, a calculator that combines `input()` with `while`, and an infinite `for` loop.

The second half started **functions**: where they fit in **control flow**, why they exist, the `def` syntax, building an **add function** step by step, **function parameters** and `return`, and a function that **loops over the values in a list**. Functions continue next class.

Topics already covered in earlier notes are not repeated; where this class extends one, the notes link back. Every code block is self-contained: you can paste it into its own notebook cell or `.py` file and run it. Blocks that call `input()` show a sample session instead of a fixed output.

## Contents

1. [While loop in Python](#1-while-loop-in-python)
2. [For loop with a list](#2-for-loop-with-a-list)
3. [While loop with range](#3-while-loop-with-range)
4. [Input plus while loop: the calculator](#4-input-plus-while-loop-the-calculator)
5. [Infinite for loop](#5-infinite-for-loop)
6. [What is control flow?](#6-what-is-control-flow)
7. [Functions in Python](#7-functions-in-python)
8. [Create an add function](#8-create-an-add-function)
9. [Function parameters](#9-function-parameters)
10. [Loop over values in a list function](#10-loop-over-values-in-a-list-function)
11. [Real-world applications](#11-real-world-applications)
12. [Important interview questions](#12-important-interview-questions)
13. [Q&A highlights](#13-qa-highlights)
14. [Key takeaways](#14-key-takeaways)

---

## 1. While loop in Python

**`while` loop:** repeatedly executes a block of code **as long as a condition remains `True`**. When the condition becomes `False`, it stops.

```text
while condition:
    code to repeat
```

It looks exactly like `if` ([Day 3](python-day-3-notebooks-keywords-strings-if-else.md#9-what-is-control-flow)), with one difference: `if` checks once; `while` goes back and checks **again** after every run of the block.

Notice what is missing: nothing says *how many times* to run. No list, no range, no counter. **You** must write the code that eventually makes the condition `False`.

| | `for` loop | `while` loop |
| --- | --- | --- |
| Runs | once per value in the iterable | as long as the condition is `True` |
| Stops when | values run out (automatic) | the condition becomes `False` (your job) |
| Moving forward | automatic: the next value | you must change a variable inside the loop |

### Every condition becomes True or False

What we have used so far to write a condition: `if` / `elif` / `else` and comparison operators (`3 > 5`). Whatever the condition, Python resolves it to a **boolean**: `True` or `False`.

So what does `if 2:` do? There is no comparison. Python treats a number as "present", so it is true:

```python
if 2:
    print("2 is treated as True")
if -100:
    print("-100 is treated as True")     # negative numbers count too
if 0:
    print("you will not see this")
if None:
    print("you will not see this either")
print("done")
```

```
2 is treated as True
-100 is treated as True
done
```

**Why?** In binary, `True` is `1` and `False` is `0`. `1` and `0` are integers, not booleans, but wherever Python expects a condition it treats `0` as false and **any other number** as true. `None` means "nothing", so it is false too.

```python
print(bool(2), bool(-100), bool(0), bool(None))   # True True False False
```

### Infinite loop

```python
# Infinite loop: DO NOT RUN
# while True:
#     print("hello")
```

The condition is the fixed value `True`. It can never become `False`, so this prints `hello` forever, using up CPU and RAM. In a notebook, press the **stop** button; in a terminal, press **Ctrl + C**.

**Rule:** when you use `while`, you must write something inside the loop that will eventually make the condition `False`. Otherwise the loop never stops.

## 2. For loop with a list

A `for` loop works with an **iterable** ([Day 5, section 17](python-day-5-string-methods-fstrings-for-loops-range.md#17-what-is-a-sequence)): a list, tuple, dictionary, set, `range()` or string.

```text
for variable in iterable:
    code to repeat
```

**Writing the list inline or in a variable is the same thing.** Python replaces the variable name with the list it refers to:

```python
for i in [1, 2, 3]:
    print(i)

list_a = [1, 2, 3]
for i in list_a:     # exactly the same as above
    print(i)
```

```
1
2
3
1
2
3
```

**You do not have to use the loop variable.** The loop only cares how many values there are:

```python
for i in [1, 2, 3]:
    print("hello")
```

```
hello
hello
hello
```

The only "condition" in a `for` loop is: *are there values left?*

### Variables must exist first

For a loop or a condition to work, every variable it uses must already **exist** (be initialised). Otherwise Python stops with a `NameError`:

```python
list_a = [1, 2, 3]
try:
    for i in list_a:
        print(b)        # b was never created
except NameError as e:
    print("NameError:", e)
```

```
NameError: name 'b' is not defined
```

The same applies to `if a > b:` and to `while a > b:`.

## 3. While loop with range

The same trap as `while True`, with a variable:

```python
# Also infinite: DO NOT RUN
# start = 0
# while start < 10:
#     print("hello")
```

Dry run: `start` is 0. Is `0 < 10`? `True`, so print. Back to `while`: `start` is still 0, so `True` again... forever. Nothing inside changes `start`.

Add one line that moves the variable towards making the condition false:

```python
start = 0
while start < 10:
    print("hello", start)
    start += 1
print("while loop end")
```

```
hello 0
hello 1
hello 2
hello 3
hello 4
hello 5
hello 6
hello 7
hello 8
hello 9
while loop end
```

**Dry run:**

| `start` before check | `start < 10` | What happens |
| --- | --- | --- |
| 0 | True | print `hello 0`, `start` becomes 1 |
| 1 | True | print `hello 1`, `start` becomes 2 |
| ... | ... | ... |
| 9 | True | print `hello 9`, `start` becomes 10 |
| 10 | **False** | do not go inside; leave the loop |

`print("while loop end")` is **not** part of the loop (not indented), so it runs once, after the loop.

### Why does a for loop not need an increment?

The `for` loop has a built-in increment: it takes the next value each time. With `range()` you choose the step size; with a list, values simply come one by one. In a `while` loop you write the increment yourself. These print the same numbers:

```python
for i in range(2, 11, 2):
    print(i, end=" ")
print()

i = 2                 # start
while i < 11:         # end (excluded, like range)
    print(i, end=" ")
    i += 2            # step
print()
```

```
2 4 6 8 10 
2 4 6 8 10 
```

The `while` version spells out the three parts of `range(start, end, step)`: initialise before the loop, check in the condition, step inside the loop.

## 4. Input plus while loop: the calculator

**Idea:** a phone calculator. You type `12 + 2`, see `14`, then type `+ 2` and it adds onto the answer, until you stop. You do not know in advance how many numbers the user will add, so this is a job for `while`.

```python
stop = True       # the loop runs while this is True
start = 0         # the running total (the "bucket")

while stop:
    value = float(input("Enter value you want to add: "))
    user_continue = input("Do you wish to continue? Type y for yes, n for no: ").lower()
    if user_continue == "n":
        stop = False
    start += value
    print("Total so far:", start)
```

Sample session (what you type is after each colon):

```
Enter value you want to add: 100
Do you wish to continue? Type y for yes, n for no: y
Total so far: 100.0
Enter value you want to add: 300
Do you wish to continue? Type y for yes, n for no: Y
Total so far: 400.0
Enter value you want to add: -1000
Do you wish to continue? Type y for yes, n for no: n
Total so far: -600.0
```

After the final `n` the program ends: no more questions.

### Line by line

1. **`stop = True`**. Why a variable and not `while True:`? A literal `True` can never change. A **variable** holding `True` can be set to `False` later, inside the loop. It starts as `True` because if it were `False` the loop would never start.
2. **`start = 0`**. The running total, created **before** the loop.
3. **`value = float(input(...))`**. `input()` returns a string ([Day 2](python-day-2-assignment-identity-input-typecasting.md#12-typecasting)). `float` rather than `int`, because the user may type `12` or `12.5`.
4. **`input(...).lower()`**. Method chaining ([Day 5](python-day-5-string-methods-fstrings-for-loops-range.md#6-count-how-many-times)): `Y` becomes `y`, `N` becomes `n`, so both cases work.
5. **`if user_continue == "n": stop = False`**. When the user types `y`, `"y" == "n"` is `False`, so `stop` stays `True` and the loop runs again. Only `n` or `N` ends it. Anything else also keeps the loop running, so it is not fully robust, but it always gives the user a clear way out.
6. **`start += value`** means `start = start + value`: old total plus the new number.
7. **`print(...)`**, then back to `while stop:` to check again.

### The bucket

Addition needs **two** values, but the user gives one number per iteration. The second comes from `start`, created **outside** the loop:

- `value` is temporary: new input overwrites it every iteration.
- `start` keeps its value between iterations, so it holds the total so far.

**Analogy:** you collect one marble from each player in a game, into a bucket that is never emptied. 0, then 10, then 12, then 212. Without a bucket before you start, there is nothing to add to. Starting at `0` is safe because `0 + 12 = 12`.

Dry run with inputs 12, 10, 2: `start` goes 0 → 12 → 22 → 24.

Note: `value += 12` would be wrong. If the user types 12, they should see 12, not 24.

### Assignment: the menu calculator

Upgrade the calculator:

1. Ask the user for a number.
2. Ask what to do with it: `1` add, `2` multiply, `3` subtract, `4` divide.
3. Use `if` / `elif` to apply that operation to the running result.
4. Ask whether they wish to continue.

Do not post solutions in the class chat. If you are stuck, ask ChatGPT or Claude to explain the *task*, not to solve it.

## 5. Infinite for loop

Can a `for` loop run forever, like `while True`? Normally no: it stops when the list runs out. But if the list never runs out...

```python
# Infinite for loop: DO NOT RUN
# list_b = [1]
# for i in list_b:
#     print("hello")
#     list_b.append(1)    # every pass adds a value, so the list never ends
```

Each iteration appends one more element, so there is always "one more value left". It works, but **nobody does this**; do not use it in an interview. The point is that once you understand the rules, you can bend them.

A version that stops, to see the mechanism:

```python
list_b = [1]
for i in list_b:
    print("hello", len(list_b))
    if len(list_b) < 3:
        list_b.append(1)
```

```
hello 1
hello 2
hello 3
```

---

## 6. What is control flow?

Everything so far controls which line runs next:

| Kind | What it does | Tools |
| --- | --- | --- |
| **Sequence** | run lines top to bottom | the default |
| **Conditional** | break the flow: run a block only if a condition is true | `if` / `elif` / `else` |
| **Loops** | run a block again and again | `for`, `while` |

Functions add a new idea: **write a block of code once, give it a name, and run it whenever you call that name.** Described in class as "50% of Python".

## 7. Functions in Python

### Why functions?

At the top of a program you add two numbers. Later you change the values and add again:

```python
a = 1
b = 1
print(a + b)

a = 10
b = 20
print(a + b)    # the exact same line, written again
```

```
2
30
```

Here it is one line, but in real programs the repeated part can be dozens of lines.

**The Chrome print example:** Chrome has print on every tab. Without functions, each of 100 open tabs would need its own copy of the print code. Instead, it is written **once**, given a name, and every tab **uses** it.

You have been doing this from day one: `print()`, `type()`, `len()`, `input()` are **built-in functions**. Their code lives inside Python; you call them by name. Now you make your own: **custom functions**.

**A function is a block of code that runs only when it is called.** It helps avoid code repetition and makes code reusable.

### Syntax

```text
def function_name():
    code block
```

- **`def`** means *define*. It is a keyword, like `if` and `for`.
- **Function name:** same rules as variable names, but it should say **what the function does**.
- **Brackets `()`** are required, even when empty.
- **Colon**, then an **indented** block. It can contain anything learned so far: `if` / `else`, `for`, `while`, arithmetic.

```python
def say_hello_5():
    for i in range(0, 5):
        print("hello")

say_hello_5()      # calling the function: name + brackets
```

```
hello
hello
hello
hello
hello
```

**Calling** a function means writing its name with brackets, just like `print()`. Call it again in another cell and it runs again; you never rewrite the loop.

### Define first, then call

Python reads code top to bottom. Until the `def` has **run**, Python does not know the name:

```python
try:
    greet_twice()          # called before it is defined
except NameError as e:
    print("NameError:", e)

def greet_twice():
    print("hi")
    print("hi")

greet_twice()              # works now
```

```
NameError: name 'greet_twice' is not defined
hi
hi
```

- **Notebook:** run the cell with the `def` first; then any later cell can call it.
- **`.py` file:** write the `def` at the top, call it below (not indented), run with `python func.py`.
- `print` works without a `def` because Python defines it for you.

## 8. Create an add function

Without a function, every addition repeats the same lines:

```python
a = 10
b = 20
print(a + b)

a = 5
b = 7
print(a + b)
```

```
30
12
```

With a function, each new pair is a **single-line call**:

```python
def add(a, b):
    print(a + b)

add(10, 20)
add(5, 7)
add(100, 1)
```

```
30
12
101
```

### The robot analogy

Think of a function as a **robot**. Task: *catch a ball, do something with it, throw it back.*

| Robot | Python term | Where it goes |
| --- | --- | --- |
| Hands (to catch) | **parameters / arguments** | inside the brackets: `def add(a, b):` |
| Body (does something) | **code block** | the indented lines |
| Throwing back | **`return`** | `return something` |

A robot with only a body can do its own job, but cannot catch anything you throw. A robot with hands can catch, but if it never throws back, you get nothing.

### The four kinds of add function

The body is always there. Parameters and `return` are each optional:

| Case | Parameters (hands) | Body | `return` |
| --- | --- | --- | --- |
| `add_v1` | no | yes | no |
| `add_v2` | yes | yes | no |
| `add_v3` | yes | yes | yes |
| `add_v4` | no | yes | yes |

**`add_v1`: body only.** The values are fixed inside the robot; you have no control over them.

```python
def add_v1():
    a = 10
    b = 20
    print("Addition:", a + b)

add_v1()
```

```
Addition: 30
```

**`add_v2`: hands, no return.** Now you control the values.

```python
def add_v2(a, b):
    print("Addition:", a + b)

add_v2(10, 1)
```

```
Addition: 11
```

**`add_v3`: hands and return.**

```python
def add_v3(a, b):
    c = 100                     # a fixed constant inside the function
    print("Inside, with constant:", a + b + c)
    return a + b                # throw back the result of a + b

answer = add_v3(10, 20)        # catch it
print("Caught:", answer)
```

```
Inside, with constant: 130
Caught: 30
```

`return` can be followed by a variable, a value or an expression; Python evaluates it and throws back the result.

**`add_v4`: no hands, but a return.**

```python
def add_v4():
    return "hello"

value = add_v4()
print(value)
```

```
hello
```

## 9. Function parameters

The hands are **parameters**: variables in the brackets of the `def` line that receive the values you pass in a call (the **arguments**). Values go in **in order**: in `add_v2(10, 1)`, `10` goes to `a` and `1` goes to `b`.

### The number of arguments must match

```python
def add_v1():
    print("no hands")

def add_v2(a, b):
    print("Addition:", a + b)

try:
    add_v1(12, 10)              # 0 hands, 2 values
except TypeError as e:
    print("TypeError:", e)

try:
    add_v2(10)                  # 2 hands, 1 value
except TypeError as e:
    print("TypeError:", e)
```

```
TypeError: add_v1() takes 0 positional arguments but 2 were given
TypeError: add_v2() missing 1 required positional argument: 'b'
```

### No return means None

```python
def add_v2(a, b):
    print("Addition:", a + b)

value = add_v2(10, 1)
print(value)
```

```
Addition: 11
None
```

The function ran, but threw nothing back. In Python, **nothing** is `None`. Analogy from class: if I do not ask for your assignment, you complete it but send nothing back.

### return vs print

`print` **shows** a value. `return` **gives** it back to the code that called the function, so it can be stored and used.

A notebook cell automatically displays the value of its **last expression**, so a bare `add_v3(10, 20)` at the end of a cell shows `30`. In a `.py` file, nothing appears unless you print:

```python
# add.py
def add_v3(a, b):
    return a + b

add_v3(10, 20)            # thrown back, but not caught or printed: no output
value = add_v3(10, 20)    # caught, but not printed: no output
print(value)              # caught and printed: 30
```

```
30
```

**If the function throws, you catch; to see what you caught, print it.** If you do not save the returned value, it is gone.

### Why return makes a function reusable

A call is replaced by the value it returns, so you can use it anywhere a value fits:

```python
def add(a, b):
    return a + b

print(add(1, 2) + add(3, 4))    # becomes 3 + 7, which becomes 10
```

```
10
```

With a `print`-only version, each call returns `None`, and `None + None` fails:

```python
def add_print(a, b):
    print(a + b)

try:
    add_print(1, 2) + add_print(3, 4)
except TypeError as e:
    print("TypeError:", e)
```

```
3
7
TypeError: unsupported operand type(s) for +: 'NoneType' and 'NoneType'
```

## 10. Loop over values in a list function

A parameter is just a variable, so it can hold **any** Python value: a list, tuple, dictionary. A function can return any of them too. There is no limit on the number of parameters.

```python
def loop_over_values(list_a):
    for i in list_a:
        print(i)
    return ["done", "done", "done"]

value5 = loop_over_values([5, 6, 6, 7])
print(value5)
print(type(value5))
```

```
5
6
6
7
['done', 'done', 'done']
<class 'list'>
```

**Dry run:** the list `[5, 6, 6, 7]` goes into one hand, `list_a`. The body loops and prints each item. At the end, the function throws back a list, caught in `value5`. Outside the function, we print what we caught and its type.

---

## 11. Real-world applications

| Concept | Where it is used |
| --- | --- |
| `while` with a flag | Menus and chatbots that keep asking until the user quits; game loops ("while the game is not over"). |
| `while True` + stop condition | Phone video recording (keep storing sensor data until *stop recording* is pressed, then save), security cameras, servers waiting for requests. |
| `while` + `input()` | Calculators and forms that keep asking until the user is done. |
| Running total (bucket) | Shopping cart total, bank balance, sum of sales, counting items. |
| Functions | Any repeated logic: cleaning text, calculating tax, loading a file. Chrome's print on every tab. Libraries like pandas are collections of functions. |
| Parameters | One function, many inputs: `clean_text(review)` for each of a million reviews. |
| `return` | Building pipelines where one function's output feeds the next. |
| Functions taking lists | Processing a whole batch of values in one call. |

## 12. Important interview questions

**1. What is the difference between a `for` loop and a `while` loop?**
`for` iterates over an iterable and stops automatically when values run out. `while` repeats as long as a condition is `True`; you must change something inside the loop so it becomes `False`. Use `while` when you do not know the number of repetitions in advance.

**2. What is an infinite loop? How do you avoid one?**
A loop whose condition never becomes `False`: `while True:` with no exit, or `while i < 10:` without changing `i`. Avoid it by updating the variable or flag inside the loop. Stop one with Ctrl + C or the notebook's stop button.

**3. What does `if 0:` do? What about `if -5:` and `if None:`?**
`0` and `None` count as `False`, so the block does not run. Any non-zero number, including negatives, counts as `True`.

**4. Rewrite `for i in range(1, 6): print(i)` as a `while` loop.**

```python
i = 1
while i < 6:
    print(i)
    i += 1
```

```
1
2
3
4
5
```

**5. Why does a `for` loop not need an increment?**
It takes the next value from the iterable automatically. With `range()` you can set a step.

**6. What is a function? Why use one?**
A named block of code that runs only when called. It avoids repetition and makes code reusable.

**7. What is the difference between a parameter and an argument?**
Parameters are the names in the `def` line (`def add(a, b)`). Arguments are the values passed when calling (`add(10, 20)`).

**8. What does a function return if it has no `return` statement?**
`None`.

**9. What is the difference between `return` and `print`?**
`print` displays a value; the caller gets `None`. `return` hands the value back so it can be stored or combined: `add(1, 2) + add(3, 4)` works only with `return`.

**10. What happens if you call a function before defining it?**
`NameError: name '...' is not defined`.

**11. What happens if you pass the wrong number of arguments?**
`TypeError`: "takes 0 positional arguments but 2 were given" or "missing 1 required positional argument".

**12. Write a function that takes a list of numbers and returns their sum.**

```python
def total_of(numbers):
    total = 0
    for n in numbers:
        total += n
    return total

print(total_of([12, 10, 2]))   # 24
```

**13. Write a function that returns whether a number is even.**

```python
def is_even(n):
    return n % 2 == 0

print(is_even(10))   # True
print(is_even(7))    # False
```

## 13. Q&A highlights

**Can you explain the second for loop example again (list in a variable)?** There is no difference: `for i in list_a:` and `for i in [1, 2, 3]:` do the same thing. Python replaces the variable with the list it refers to.

**Why is no increment needed in a `for` loop?** The `for` loop takes the next value automatically. With `range()` you choose the step size.

**Do we need `else` to continue the calculator loop?** No. If the user does not type `n`, the `if` block is skipped and `stop` stays `True`, so the loop runs again.

**Will the add function work after the hello function in the same file?** Yes. Any number of functions can be defined; each just has to be defined before it is called.

**What gets saved when I assign a function call to a variable?** Only what the function **returns**. If you do not assign it, it is not saved anywhere.

**Do lists, sets and tuples need another class?** No. They will keep appearing inside functions and bigger programs.

---

## 14. Key takeaways

1. `while condition:` repeats its block as long as the condition is `True`, checking again before each run.
2. Every condition resolves to `True` or `False`. `0` and `None` are false; every other number, including negatives, is true.
3. You must change something inside a `while` loop so the condition eventually becomes `False`. Otherwise it is an infinite loop (stop with Ctrl + C).
4. A `for` loop over a list takes one value at a time and stops by itself. Inline list or variable: no difference. The loop variable does not have to be used.
5. Every variable used in a loop or condition must exist first, or you get a `NameError`.
6. A `while` loop can count like `range()`: initialise before, check in the condition, step inside.
7. Use a **flag variable** (`stop = True`) when you need to end a `while` loop from inside. Keep a running total in a variable created **before** the loop.
8. An infinite `for` loop is possible by appending to the list being looped over, but nobody uses it.
9. Control flow so far: sequence, conditionals, loops. Functions let you write code once and call it by name.
10. A function is a block of code that runs only when called. Syntax: `def name(parameters):` then an indented block. Define (run) it before calling it.
11. Robot analogy: parameters are the hands, the code block is the body, `return` throws the result back.
12. The number of arguments must match the parameters. A function without `return` gives back `None`.
13. `print` shows; `return` gives back. To see a returned value, catch it and print it.
14. Parameters and return values can be any type, including lists.

**Before the next class:** do the menu calculator assignment (section 4). Revise all the loops: ask ChatGPT or Gemini for more loop exercises, and practise looping over dictionaries with `.keys()`, `.values()` and `.items()` ([Day 4](python-day-4-lists-dictionaries-sets-tuples.md)). Revise the parts of a function (parameters, code block, return) and relate them to built-ins like `print`. Next class: the rest of functions.
