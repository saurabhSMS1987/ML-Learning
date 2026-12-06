# Python Day 1 (Booster): Variables, Memory and Operators

> Study notes from the DS and AI Bootcamp, Python Day 1 booster class.

## Overview

This booster class covered how Python stores values in memory (variables, `id()`, `type()`, `del`), how to name variables, dynamic typing and multiple assignment, and then the main families of operators: arithmetic, relational, logical and bitwise. Code was run in Google Colab; from the next weekend class the course moves to VS Code.

Where the transcript was garbled or the instructor misspoke, the notes give the corrected Python and say so in a **Note**.

## Contents

1. [Variables and data types](#1-variables-and-data-types)
2. [The print() function](#2-the-print-function)
3. [Naming conventions](#3-naming-conventions)
4. [Comments](#4-comments)
5. [Dynamic typing](#5-dynamic-typing)
6. [The type() function](#6-the-type-function)
7. [The id() function and the memory model](#7-the-id-function-and-the-memory-model)
8. [Deleting a variable with del](#8-deleting-a-variable-with-del)
9. [Operators: overview](#9-operators-overview)
10. [Arithmetic operators](#10-arithmetic-operators)
11. [Relational (comparison) operators](#11-relational-comparison-operators)
12. [Logical operators](#12-logical-operators)
13. [Bitwise operators](#13-bitwise-operators)
14. [Key takeaways](#14-key-takeaways)

---

## 1. Variables and data types

A variable is a name we use to store a value so we can use it later. Think of it as a labelled box: the label is the variable name, the content is the value.

So far we have seen these kinds of data:

| Kind of data | Python type | Example | Real-world use |
| --- | --- | --- | --- |
| Whole number | `int` | `age = 25` | Number of students, a game score |
| Decimal number | `float` | `temperature_c = 34.6` | Temperature, price, height in cm |
| Text | `str` | `name = "Soumya"` | A person's name, a city, a message |
| True / False | `bool` | `is_logged_in = True` | Is the light on? Has the user paid? |

```python
age = 25                 # int   (whole number)
temperature_c = 34.6     # float (decimal number)
name = "Soumya"          # str   (text, always inside quotes)
is_logged_in = True      # bool  (True or False)
```

Why `float` for temperature? Temperature is a continuous value that needs precision (34.6, not just 34), so a decimal type fits better than an integer.

### Booleans

- Only two values: `True` and `False`, written with a capital first letter.
- `true`, `false` or `TRUE` are not booleans in Python and raise a `NameError`.
- Internally `True` behaves like 1 and `False` like 0.

```python
print(type(True))    # <class 'bool'>
print(True + True)   # 2  (True acts like 1)
```

## 2. The print() function

`print()` shows a value on the screen (the terminal or the notebook output). Without it, a script runs silently and we cannot see what a variable holds.

Real-world example: in a game with hundreds of lines of code, `print(person_a_score)` is the quickest way to check a player's score at that point.

```python
print("Hello, World!")         # a single value

score_a, score_b = 10, 20
print(score_a, score_b)        # several values, separated by commas -> 10 20

print("Number:", 100)          # mix text and numbers -> Number: 100
print("Addition:", 100 + 4)    # Python calculates first, then print shows it -> Addition: 104
```

How `print()` works:

1. Python first resolves everything inside the brackets to a final value (looks up variables, does the maths).
2. `print()` then simply displays those values, separated by a space.
3. `print()` does not calculate or convert anything itself.

Functions seen so far: `print()`, `type()`, `id()`, and `exit()` (only for leaving the Python shell in a terminal; do not run it in Colab). A function is always called with round brackets `()`.

## 3. Naming conventions

Rules Python enforces (breaking these is an error):

1. Names can contain only letters, digits and underscores (`_`). No spaces or symbols like `-` or `@`.
2. The first character cannot be a digit.
3. Names are case sensitive: `name`, `Name` and `NAME` are three different variables.
4. Reserved keywords such as `if`, `else`, `for`, `and`, `True` cannot be used as names.

```python
# Valid
monal_0 = 5
data_0 = 0
_data = 1          # starting with an underscore is allowed
print_0 = 10       # allowed, because it is not exactly 'print'

# Invalid
# 0_data = 5       # SyntaxError: starts with a digit
# my data = 5      # SyntaxError: contains a space
# for = 3          # SyntaxError: 'for' is a keyword
```

> **Note:** the instructor grouped `print` with keywords. Strictly, `print` is a built-in function, not a keyword, so `print = 5` is allowed, but it hides the real `print()` and the next `print("hi")` fails with `TypeError`. Treat built-in names (`print`, `type`, `id`, `len`, `list`) as off-limits.

Good practice (not enforced, but expected in industry): a name should say what value it holds.

| Unclear | Clear | Why it is better |
| --- | --- | --- |
| `sh = 1000` | `height_cm = 1000` | Tells the reader the quantity and the unit |
| `a = 0` | `temp_0 = 0` | Shows it is a temporary helper value |
| `t = 34.6` | `temperature_c = 34.6` | Celsius, not Fahrenheit, is obvious |

Use lowercase words joined by underscores (snake_case), for example `person_a_score`. Single letters like `a`, `b`, `c` are fine in a 3-line demo but become unreadable in a 100-line program.

## 4. Comments

A comment is a note for humans; Python ignores it. Use comments to explain why a line exists. This topic was not taught directly in this class, so the basics are summarised here.

```python
# This is a single-line comment
height_cm = 172   # a comment can also follow code on the same line

# Python has no special multi-line comment.
# Put a # at the start of each line,
# or use a triple-quoted string that is not assigned to anything:
"""
This text is ignored when the program runs.
It is often used as documentation (a docstring).
"""
```

In a Jupyter or Colab **text cell** (not a code cell), `#` means something else: it is Markdown.

```markdown
# Heading 1 (biggest)
## Heading 2
### Heading 3
###### Heading 6 (smallest)
- a bullet point
```

This was used in class to turn the notebook into personal notes, for example a `# Python operators` heading.

## 5. Dynamic typing

In Python you never declare a variable's type. Python looks at the value you assign and decides the type itself, and the same variable can later hold a value of a different type. In Java or C you must write the type up front (`int x = 100;`) and cannot put text into `x` later.

Real-world example: a sticky note labelled `x`. First you stick it on a box holding the number 100. Later you peel it off and stick it on a box holding the text "hello world". The label stays the same; what it points to changes.

```python
x = 100
print(x, type(x), id(x))   # 100 <class 'int'> 1403...

x = "hello world"
print(x, type(x), id(x))   # hello world <class 'str'> 1403...  (a different id)
```

What happens step by step:

1. `x = 100` stores 100 in memory and points `x` at it. Type of `x` is `int`.
2. `x = "hello world"` stores the new text in a new memory location and points `x` there instead. Type of `x` is now `str`.
3. The old link to 100 is lost. Code runs top to bottom, so the final type of `x` is `str`.

The value is not overwritten in the same memory block; a new value means a new location (new `id`).

## 6. The type() function

`type()` tells you which data type a value or variable holds. It is the quickest way to check what Python decided under dynamic typing.

```python
print(type(25))          # <class 'int'>
print(type(34.6))        # <class 'float'>
print(type("Soumya"))    # <class 'str'>
print(type(True))        # <class 'bool'>

score = 100
print(type(score))       # <class 'int'>
```

## 7. The id() function and the memory model

A variable does not hold the value itself. It holds a reference (the location) of where the value is stored in RAM. `id()` returns a unique number that identifies that stored object.

**Disk vs RAM:** an installed app sits on the disk (storage). When you run it, for example `python a.py`, the program and its data are loaded into RAM.

What happens when you write `a = 3` (simplified model from class):

1. Python asks the operating system (OS) to store the number 3. Python cannot touch the hardware directly; the OS manages RAM.
2. The OS checks RAM for free space and stores 3 in a memory cell.
3. The OS hands back the address (location) of that cell.
4. Python keeps that address under the name `a`. Without it, Python could never find 3 among millions of cells used by Chrome, the GPU and other apps.

When you `print(a)`, Python follows the address, gets the value from RAM, and `print()` shows 3.

Real-world example: a plot of land has an official government survey number, and people also refer to it by a friendly street address. The variable name is the friendly name that leads you to the real location.

```python
a = 3
b = 30
print(id(a))   # e.g. 140712834567400
print(id(b))   # a different number: 30 lives somewhere else
```

> **Note:** in CPython (the standard Python), `id()` is the object's memory address, but treat it simply as a unique identity number. You rarely need it in day-to-day code; it is used here to see the memory model.

### Multiple assignment

Same value to many variables, in one line, using `=` chains. Example: four players all start a game with score 0.

```python
person_a = person_b = person_c = person_d = 0
print(person_a, person_b, person_c, person_d)                  # 0 0 0 0
print(id(person_a), id(person_b), id(person_c), id(person_d))  # all the same id
```

All four print the same `id` because 0 is stored once and each name receives the same address.

> **Note:** the instructor first typed `person_a, person_b, person_c, person_d = 0`, which raises `TypeError: cannot unpack non-iterable int object`. Use `=` between the names, not commas, when giving everyone the same value.

Different values to many variables, in one line, using commas ("comma means separate"):

```python
person_a, person_b, person_c, person_d = 0, 10, 20, 30
print(person_a, person_b, person_c, person_d)   # 0 10 20 30

# exactly the same as writing four lines:
person_a = 0
person_b = 10
person_c = 20
person_d = 30

# values can be of any type
name, age, city = "Soumya", 25, "Pune"
```

The number of names on the left must match the number of values on the right.

> **Note:** CPython stores small integers (-5 to 256) only once and reuses them. So `x, y = 0, 0` or `a = 3; b = 3` will also show the same `id`. This is an optimisation, not a rule to rely on.

## 8. Deleting a variable with del

`del` removes a variable name, which breaks the link between the name and the value in memory. Using the name afterwards raises `NameError`.

```python
a = 100
print(a)    # 100

del a
print(a)    # NameError: name 'a' is not defined
```

> **Note:** the class called it the "delete function". `del` is actually a keyword (a statement), so it is normally written `del a`.

`del` only removes the link. Python's **garbage collector** later notices memory that nothing points to any more and frees it with the help of the OS. This is an advanced topic and not needed yet.

---

## 9. Operators: overview

Operators perform operations on values and variables, like the buttons on a calculator. Where an operator sits matters: `2 + 2` is clear, `+ 22` is not. Most operators work on two values (`a + b`); a few work on one (`not a`).

| Family | Operators | Returns | Focus now? |
| --- | --- | --- | --- |
| Arithmetic | `+` `-` `*` `/` `//` `%` `**` | A number | Yes |
| Relational (comparison) | `<` `<=` `>` `>=` `==` `!=` | `True` / `False` | Yes |
| Logical | `and` `or` `not` | `True` / `False` | Yes |
| Assignment | `=` `+=` `-=` `*=` `/=` `%=` | (stores a value) | Yes |
| Bitwise | `&` `\|` `~` `^` `<<` `>>` | A number | Rarely used |
| Ternary (conditional) | `x if condition else y` | One of two values | Later, with if/else |
| Identity | `is` `is not` | `True` / `False` | Later |

The instructor's advice: interviews for ML roles will not quiz you on operators; they give a problem and watch you solve it. Know arithmetic, relational, logical and assignment well.

## 10. Arithmetic operators

```python
value_1 = 100
value_2 = 4

print("Addition:", value_1 + value_2)         # 104
print("Subtraction:", value_1 - value_2)      # 96
print("Multiplication:", value_1 * value_2)   # 400
print("Division:", value_1 / value_2)         # 25.0  (always a float)
print("Floor division:", value_1 // value_2)  # 25    (drops the decimal part)
print("Modulus:", value_1 % value_2)          # 0     (remainder)
print("Exponent:", value_1 ** value_2)        # 100000000  (100 to the power 4)
```

| Operator | Name | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition | `7 + 2` | `9` |
| `-` | Subtraction | `7 - 2` | `5` |
| `*` | Multiplication | `7 * 2` | `14` |
| `/` | Division | `7 / 10` | `0.7` |
| `//` | Floor division | `7 // 10` | `0` |
| `%` | Modulus (remainder) | `10 % 3` | `1` |
| `**` | Exponent (power) | `2 ** 3` | `8` |

- Multiplication is `*` (asterisk), never `x`.
- `/` always returns a float, even when the division is exact (`100 / 4` is `25.0`).
- `//` rounds down to the nearest whole number and returns an int when both inputs are ints.
- `%` gives what is left over: `9 % 3` is 0 (divides exactly), `10 % 3` is 1 (3 × 3 = 9, 1 left). Real-world use: `n % 2 == 0` checks if a number is even.
- Power is `**`, so `2 ** 3` = 2 × 2 × 2 = 8. The caret `^` is not power in Python; it is bitwise XOR (`2 ^ 3` is `1`).

### Assignment shortcuts

These update a variable using its own value. Real-world example: adding points to a game score.

```python
score = 10
score += 5    # same as score = score + 5  -> 15
score -= 3    # score = score - 3          -> 12
score *= 2    # score = score * 2          -> 24
score /= 4    # score = score / 4          -> 6.0
score %= 4    # score = score % 4          -> 2.0
```

## 11. Relational (comparison) operators

Relational operators compare two values and always return a boolean, `True` (yes) or `False` (no). Real-world example: "Is the customer's age at least 18?" is `age >= 18`.

```python
value_1 = 100
value_2 = 3

print(value_1 > value_2)    # True
print(value_1 < value_2)    # False
print(value_1 >= value_2)   # True  (greater OR equal; one is enough)
print(value_1 <= value_2)   # False
print(value_1 == value_2)   # False (is 100 equal to 3?)
print(value_1 != value_2)   # True  (100 is not equal to 3)
```

**`=` vs `==`** (a classic beginner mistake):

- `a = 3` is assignment: store 3 and point `a` at it.
- `a == 3` is comparison: is the value of `a` equal to 3? Returns `True` or `False`.

## 12. Logical operators

Logical operators combine `True`/`False` values, like the AND, OR and NOT gates in electronics. With two inputs there are only 4 combinations, which give these truth tables (0 = False, 1 = True).

| A | B | A and B | A or B |
| --- | --- | --- | --- |
| False | False | False | False |
| False | True | False | True |
| True | False | False | True |
| True | True | True | True |

| A | not A |
| --- | --- |
| False | True |
| True | False |

How to remember:

- **and**: True only if both are True, otherwise False.
- **or**: True if any one is True, otherwise False.
- **not**: works on one value and gives the opposite.

Real-world example: you can enter a cinema if you have a ticket **and** you are on time. You get a discount if you are a student **or** a senior citizen.

```python
logic_value_1 = True
logic_value_2 = False

print(logic_value_1 and logic_value_2)   # False
print(logic_value_1 or logic_value_2)    # True
print(not logic_value_1)                 # False

# combined with comparisons
age = 20
has_ticket = True
print(age >= 18 and has_ticket)          # True
```

Python keywords are case sensitive: `and`, `or`, `not` must be lowercase. `AND` or `And` is an error.

## 13. Bitwise operators

Bitwise operators apply the same AND/OR/NOT logic to the individual bits (0s and 1s) of whole numbers. You will rarely need them; they appear in low-level optimisation, processor programming (for example the 8086 microprocessor) and image masking in computer vision.

### Converting a number to binary

Each bit position is a power of 2: 2³ = 8, 2² = 4, 2¹ = 2, 2⁰ = 1. Pick the positions that add up to the number and mark them 1.

| Number | 8 | 4 | 2 | 1 | Binary |
| --- | --- | --- | --- | --- | --- |
| 10 = 8 + 2 | 1 | 0 | 1 | 0 | `1010` |
| 3 = 2 + 1 | 0 | 0 | 1 | 1 | `0011` |
| 15 = 8 + 4 + 2 + 1 | 1 | 1 | 1 | 1 | `1111` |

With 4 bits the largest number is 15. Bigger numbers need more bit positions (16, 32, ...). With n bits you can represent 2ⁿ values (2 bits give 4 values: 0, 1, 2, 3).

### Bitwise AND, worked example: `10 & 3`

```text
  1010   (10)
& 0011   (3)
  ----
  0010   (2)   each column: 1 only if both bits are 1
```

### Right shift, worked example: `10 >> 2`

Every bit moves two places right; bits that fall off the end are lost.

```text
1010 (10)  -> one shift ->  0101 (5)  -> two shifts ->  0010 (2)
```

```python
b1 = 10
b2 = 3

print(bin(b1), bin(b2))  # 0b1010 0b11  (bin() shows the binary form)
print(b1 & b2)           # 2   bitwise AND
print(b1 | b2)           # 11  bitwise OR   (1010 | 0011 = 1011)
print(b1 ^ b2)           # 9   bitwise XOR  (1 where bits differ: 1001)
print(~b1)               # -11 bitwise NOT  (equals -(n + 1))
print(b1 >> 2)           # 2   right shift by 2 (same as 10 // 4)
print(b1 << 2)           # 40  left shift by 2  (same as 10 * 4)
```

> **Note:** `~` on a Python int gives `-(n + 1)`, not just the flipped 4 bits, because Python integers are signed.

### Coming later

- **Ternary operator**: `result = "adult" if age >= 18 else "minor"` picks one of two values in one line. Covered with if/else.
- **Identity operators**: `is` and `is not` check whether two names point to the same object (same `id`), not just equal values. Use `x is None` for None checks; use `==` for comparing values.

---

## 14. Key takeaways

1. A variable is a name that points to a value stored in RAM; it holds the location, not the value itself.
2. Core types so far: `int`, `float`, `str` and `bool` (`True`/`False`, capitalised).
3. `print()` shows values; Python resolves variables and maths first, then `print()` displays the results, comma-separated.
4. Names use letters, digits and `_`, never start with a digit, are case sensitive, and cannot be keywords. Make them meaningful (`height_cm`, not `sh`).
5. Comments start with `#` and are ignored by Python; in notebook text cells `#` creates Markdown headings instead.
6. Python is dynamically typed: no type declarations, and a variable can switch type when reassigned.
7. `type()` shows a value's type; `id()` shows its unique identity in memory. A new value means a new `id`.
8. `a = b = c = 0` gives all names the same value (and same `id`); `a, b, c = 0, 10, 20` gives each its own value.
9. `del a` removes the name; the garbage collector frees the memory later.
10. Arithmetic: `/` always returns a float, `//` drops the decimal, `%` is the remainder, `**` is power (not `^`).
11. Relational operators return `True`/`False`. `=` assigns, `==` compares.
12. Logical: `and` needs both True, `or` needs any one True, `not` flips the value.
13. Bitwise operators work on binary digits (`10 & 3` is `2`, `10 >> 2` is `2`). Know they exist; you will rarely use them.

**Before the next class:** revise this session, and finish installing Python and VS Code, since lessons move from Colab to VS Code.
